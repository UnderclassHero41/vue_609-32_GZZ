<script setup>
import { useFavoritesStore } from '@/stores/favorites'
import { useCartStore } from '@/stores/cart'

const favoritesStore = useFavoritesStore()
const cartStore = useCartStore()

defineProps({
  product: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <div
    class="bg-white border border-slate-200/80 rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-5"
  >
    <div class="flex items-center gap-4 flex-1">
      <div
        class="w-24 h-24 rounded-xl bg-slate-100/80 p-2.5 flex items-center justify-center shrink-0 overflow-hidden"
      >
        <img
          :src="product.imageUrl"
          :alt="product.title"
          class="max-w-full max-h-full object-contain"
        />
      </div>

      <div class="min-w-0">
        <span
          v-if="product.category"
          class="text-xs font-medium text-indigo-600"
        >
          {{ product.category }}
        </span>
        <h3 class="text-base sm:text-lg font-bold text-slate-900 mb-3">
          {{ product.title }}
        </h3>

        <div class="flex items-center gap-2">
          <button
            type="button"
            @click="favoritesStore.toggleFavorite(product)"
            :class="[
              'p-2 rounded-xl border transition cursor-pointer',
              favoritesStore.isFavorite(product.id)
                ? 'bg-rose-500 border-rose-500 text-white'
                : 'bg-slate-50 border-slate-200 text-slate-600 hover:border-rose-300 hover:text-rose-500',
            ]"
          >
            <svg
              class="w-4 h-4"
              :fill="favoritesStore.isFavorite(product.id) ? 'currentColor' : 'none'"
              stroke="currentColor"
              stroke-width="1.8"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12Z"
              />
            </svg>
          </button>

          <button
            type="button"
            @click="cartStore.removeFromCart(product.id)"
            class="p-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-600 hover:border-rose-300 hover:text-rose-600 transition cursor-pointer"
          >
            <svg
              class="w-4 h-4"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <div class="flex items-center justify-between sm:justify-end gap-6">
      <b class="text-lg font-extrabold text-slate-900 whitespace-nowrap">
        {{ product.price.toLocaleString('ru-RU') }} ₽
      </b>

      <div class="flex items-center bg-slate-100 rounded-xl p-1">
        <button
          type="button"
          @click="cartStore.updateQuantity(product.id, -1)"
          class="w-9 h-9 rounded-lg font-bold text-slate-700 hover:bg-white transition cursor-pointer flex items-center justify-center"
        >
          -
        </button>
        <span class="w-10 text-center font-semibold text-slate-900">
          {{ product.quantity }}
        </span>
        <button
          type="button"
          @click="cartStore.updateQuantity(product.id, 1)"
          class="w-9 h-9 rounded-lg font-bold text-slate-700 hover:bg-white transition cursor-pointer flex items-center justify-center"
        >
          +
        </button>
      </div>
    </div>
  </div>
</template>