<template>
  <div :class="['min-h-screen', isDark ? 'dark bg-surface-900 text-white' : 'bg-gray-100 text-gray-800']">
    <!-- Header -->
    <header class="bg-white dark:bg-surface-800 border-b border-gray-200 dark:border-surface-700 shadow-sm sticky top-0 z-50">
      <div class="px-6 py-4 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <img src="/favicon.svg" alt="VueLoja" class="w-8 h-8" />
          <h1 class="text-xl font-bold text-primary">VueLoja</h1>
        </div>
        <div class="flex items-center gap-2">
          <Button
            :icon="isDark ? 'pi pi-sun' : 'pi pi-moon'"
            rounded
            text
            @click="toggleDark"
          />
          <Button
            icon="pi pi-shopping-cart"
            rounded
            outlined
            :badge="cartBadge"
            badge-severity="danger"
            @click="showCart = true"
          />
        </div>
      </div>
    </header>

    <main class="px-6 py-8">
      <h2 class="text-2xl font-bold mb-6">Nossos Produtos</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-6 auto-rows-fr">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
          @add-to-cart="addToCart"
        />
      </div>
    </main>

    <!-- Carrinho lateral -->
    <Drawer
      v-model:visible="showCart"
      position="right"
      class="w-full! sm:w-96!"
    >
      <ShoppingCart
        :items="cartItems"
        @remove-item="removeItem"
        @update-quantity="updateQuantity"
        @clear-cart="clearCart"
      />
    </Drawer>

    <Toast />
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import Button from 'primevue/button'
import Drawer from 'primevue/drawer'
import Toast from 'primevue/toast'
import { useToast } from 'primevue/usetoast'
import ProductCard from './components/ProductCard.vue'
import ShoppingCart from './components/ShoppingCart.vue'
import type { Product, CartItem } from './types'

const SAMPLE_PRODUCTS: Product[] = [
  {
    id: 1,
    name: 'Tênis Runner Pro X3',
    description: 'Tênis leve e confortável para corridas de longa distância com amortecimento avançado.',
    price: 349.90,
    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&q=80',
    category: 'Calçados',
    rating: 4.7,
    inStock: true,
  },
  {
    id: 2,
    name: 'Mochila Urban Explorer',
    description: 'Mochila resistente à água com compartimento para laptop de até 15" e múltiplos bolsos.',
    price: 199.90,
    image: 'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&q=80',
    category: 'Acessórios',
    rating: 4.5,
    inStock: true,
  },
  {
    id: 3,
    name: 'Camiseta DryFit Performance',
    description: 'Camiseta com tecnologia de secagem rápida e proteção UV para atividades físicas.',
    price: 89.90,
    image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400&q=80',
    category: 'Vestuário',
    rating: 4.3,
    inStock: true,
  },
  {
    id: 4,
    name: 'Fone Bluetooth NoisePro',
    description: 'Fone com cancelamento ativo de ruído e 30 horas de bateria. Som premium.',
    price: 599.00,
    image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&q=80',
    category: 'Eletrônicos',
    rating: 4.8,
    inStock: true,
  },
  {
    id: 5,
    name: 'Smartwatch FitLife 360',
    description: 'Monitore sua saúde 24/7 com GPS integrado, frequência cardíaca e SpO2.',
    price: 899.00,
    image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&q=80',
    category: 'Eletrônicos',
    rating: 4.6,
    inStock: false,
  },
  {
    id: 6,
    name: 'Garrafa Térmica AquaMax',
    description: 'Mantém bebidas quentes por 12h e frias por 24h. Aço inox de alta qualidade.',
    price: 129.90,
    image: 'https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=400&q=80',
    category: 'Acessórios',
    rating: 4.4,
    inStock: true,
  },
  {
    id: 7,
    name: 'Óculos de Sol PolarView',
    description: 'Lentes polarizadas com proteção UV400 e armação ultraleve em titânio.',
    price: 279.90,
    image: 'https://images.unsplash.com/photo-1572635196237-14b3f281503f?w=400&q=80',
    category: 'Acessórios',
    rating: 4.2,
    inStock: true,
  },
  {
    id: 8,
    name: 'Bermuda Sport Flex',
    description: 'Bermuda com tecido respirável e bolsos laterais com zíper. Ideal para treinos.',
    price: 119.90,
    image: 'https://images.unsplash.com/photo-1506629082955-511b1aa562c8?w=400&q=80',
    category: 'Vestuário',
    rating: 4.1,
    inStock: true,
  },
]

export default defineComponent({
  name: 'App',
  components: { Button, Drawer, Toast, ProductCard, ShoppingCart },

  setup() {
    const toast = useToast()
    return { toast }
  },

  data() {
    return {
      products: SAMPLE_PRODUCTS as Product[],
      cartItems: [] as CartItem[],
      isDark: false,
      showCart: false,
    }
  },

  computed: {
    cartBadge(): string | undefined {
      const total = this.cartItems.reduce((sum, item) => sum + item.quantity, 0)
      return total > 0 ? String(total) : undefined
    },
  },

  methods: {
    addToCart(product: Product): void {
      const existing = this.cartItems.find(item => item.product.id === product.id)
      if (existing) {
        existing.quantity += 1
      } else {
        this.cartItems.push({ product, quantity: 1 })
      }
      this.toast.add({
        severity: 'success',
        summary: 'Produto adicionado!',
        detail: `${product.name} foi adicionado ao carrinho.`,
        life: 2500,
      })
    },

    removeItem(productId: number): void {
      const idx = this.cartItems.findIndex(item => item.product.id === productId)
      if (idx !== -1) this.cartItems.splice(idx, 1)
    },

    updateQuantity(productId: number, quantity: number): void {
      const item = this.cartItems.find(item => item.product.id === productId)
      if (item) item.quantity = quantity
    },

    clearCart(): void {
      this.cartItems = []
      this.toast.add({
        severity: 'info',
        summary: 'Carrinho limpo',
        detail: 'Todos os itens foram removidos.',
        life: 2500,
      })
    },

    toggleDark(): void {
      this.isDark = !this.isDark
      document.documentElement.classList.toggle('dark', this.isDark)
    },
  },
})
</script>

