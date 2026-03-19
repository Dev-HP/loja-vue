<template>
  <Card class="h-full flex flex-col shadow-lg overflow-hidden rounded-xl">
    <template #header>
      <div class="relative">
        <img
          :src="product.image"
          :alt="product.name"
          class="w-full h-48 object-cover"
        />
        <span
          class="absolute top-2 right-2 text-xs font-semibold px-2 py-1 rounded-full"
          :class="product.inStock ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'"
        >
          {{ product.inStock ? 'Em estoque' : 'Esgotado' }}
        </span>
      </div>
    </template>

    <template #title>
      <h3 class="text-base font-semibold">{{ product.name }}</h3>
    </template>

    <template #subtitle>
      <span class="text-xs text-gray-400">{{ product.category }}</span>
    </template>

    <template #content>
      <p class="text-sm text-gray-500 mb-3">{{ product.description }}</p>
      <div class="flex items-center gap-1 mb-2">
        <i
          v-for="star in 5"
          :key="star"
          :class="star <= Math.round(product.rating) ? 'pi pi-star-fill text-yellow-400' : 'pi pi-star text-gray-300'"
          class="text-xs"
        />
        <span class="text-xs text-gray-400 ml-1">{{ product.rating.toFixed(1) }}</span>
      </div>
      <p class="text-xl font-bold text-primary">
        {{ formatPrice(product.price) }}
      </p>
    </template>

    <template #footer>
      <Button
        label="Adicionar ao Carrinho"
        icon="pi pi-shopping-cart"
        class="w-full"
        :disabled="!product.inStock"
        @click="$emit('add-to-cart', product)"
      />
    </template>
  </Card>
</template>

<script lang="ts">
import { defineComponent, type PropType } from 'vue'
import Card from 'primevue/card'
import Button from 'primevue/button'
import type { Product } from '../types'

export default defineComponent({
  name: 'ProductCard',
  components: { Card, Button },

  props: {
    product: {
      type: Object as PropType<Product>,
      required: true,
    },
  },

  emits: ['add-to-cart'],

  methods: {
    formatPrice(value: number): string {
      return new Intl.NumberFormat('pt-BR', {
        style: 'currency',
        currency: 'BRL',
      }).format(value)
    },
  },
})
</script>
