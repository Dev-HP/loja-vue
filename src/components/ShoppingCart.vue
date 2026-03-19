<template>
  <div class="flex flex-col h-full">
    <!-- Header -->
    <div class="flex items-center justify-between mb-4 pb-4 border-b border-gray-200">
      <h2 class="text-xl font-bold">
        <i class="pi pi-shopping-cart text-primary mr-2" />
        Carrinho ({{ totalItems }})
      </h2>
      <Button
        v-if="items.length > 0"
        icon="pi pi-trash"
        label="Limpar"
        severity="danger"
        size="small"
        text
        @click="confirmClear"
      />
    </div>

    <!-- Empty state -->
    <Card v-if="items.length === 0" class="text-center shadow-none border border-dashed border-gray-300">
      <template #content>
        <div class="py-6">
          <i class="pi pi-shopping-bag text-4xl text-gray-300 mb-3" />
          <p class="text-gray-500">Seu carrinho está vazio.</p>
        </div>
      </template>
    </Card>

    <!-- Lista de itens com DataView -->
    <DataView v-else :value="items">
      <template #list="{ items: cartItems }">
        <div class="flex flex-col gap-3">
          <div
            v-for="item in cartItems"
            :key="item.product.id"
            class="flex items-center gap-3 p-3 rounded-lg border border-gray-200"
          >
            <img
              :src="item.product.image"
              :alt="item.product.name"
              class="w-16 h-16 object-cover rounded"
            />
            <div class="flex-1">
              <p class="text-sm font-semibold">{{ item.product.name }}</p>
              <p class="text-xs text-gray-400 mb-2">{{ formatPrice(item.product.price) }} / un.</p>
              <InputNumber
                :model-value="item.quantity"
                :min="1"
                :max="99"
                show-buttons
                button-layout="horizontal"
                size="small"
                @update:model-value="(val) => updateQuantity(item.product.id, val)"
              />
            </div>
            <div class="text-right">
              <p class="text-sm font-bold text-primary mb-2">
                {{ formatPrice(item.product.price * item.quantity) }}
              </p>
              <Button
                icon="pi pi-times"
                severity="danger"
                text
                rounded
                size="small"
                @click="$emit('remove-item', item.product.id)"
              />
            </div>
          </div>
        </div>
      </template>
    </DataView>

    <!-- Rodapé com total -->
    <div v-if="items.length > 0" class="mt-4 pt-4 border-t border-gray-200">
      <div class="flex justify-between items-center mb-4">
        <span class="text-gray-500">Total ({{ totalItems }} itens)</span>
        <span class="text-xl font-bold text-primary">{{ formatPrice(totalPrice) }}</span>
      </div>
      <Button
        label="Finalizar Compra"
        icon="pi pi-check"
        class="w-full"
        severity="success"
      />
    </div>

    <ConfirmDialog />
  </div>
</template>

<script lang="ts">
import { defineComponent, type PropType } from 'vue'
import Card from 'primevue/card'
import Button from 'primevue/button'
import DataView from 'primevue/dataview'
import InputNumber from 'primevue/inputnumber'
import ConfirmDialog from 'primevue/confirmdialog'
import { useConfirm } from 'primevue/useconfirm'
import type { CartItem } from '../types'

export default defineComponent({
  name: 'ShoppingCart',
  components: { Card, Button, DataView, InputNumber, ConfirmDialog },

  props: {
    items: {
      type: Array as PropType<CartItem[]>,
      required: true,
    },
  },

  emits: ['remove-item', 'update-quantity', 'clear-cart'],

  setup(_, { emit }) {
    const confirm = useConfirm()

    function confirmClear() {
      confirm.require({
        message: 'Deseja realmente limpar o carrinho?',
        header: 'Confirmar',
        icon: 'pi pi-exclamation-triangle',
        accept: () => emit('clear-cart'),
      })
    }

    return { confirmClear }
  },

  computed: {
    totalItems(): number {
      return this.items.reduce((sum, item) => sum + item.quantity, 0)
    },
    totalPrice(): number {
      return this.items.reduce((sum, item) => sum + item.product.price * item.quantity, 0)
    },
  },

  methods: {
    formatPrice(value: number): string {
      return new Intl.NumberFormat('pt-BR', {
        style: 'currency',
        currency: 'BRL',
      }).format(value)
    },
    updateQuantity(productId: number, quantity: number) {
      if (quantity >= 1) {
        this.$emit('update-quantity', productId, quantity)
      }
    },
  },
})
</script>
