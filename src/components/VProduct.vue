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
  <article
    class="group bg-white rounded-2xl border border-slate-200/80 p-5 flex flex-col justify-between gap-4 hover:shadow-xl hover:shadow-slate-200/70 hover:-translate-y-1 transition duration-200"
  >
    <div>
      <div
        class="relative bg-slate-100/80 rounded-xl h-52 flex items-center justify-center p-4 mb-4 overflow-hidden"
      >
        <span
          v-if="product.category"
          class="absolute top-3 left-3 text-xs font-medium text-slate-600 bg-white/90 backdrop-blur px-2.5 py-1 rounded-full shadow-xs"
        >
          {{ product.category }}
        </span>
        <img
          :src="product.imageUrl"
          :alt="product.title"
          class="max-h-full max-w-full object-contain group-hover:scale-105 transition duration-300"
        />
      </div>

      <h3 class="text-base font-bold text-slate-900 leading-snug line-clamp-2 min-h-11">
        {{ product.title }}
      </h3>
    </div>

    <div class="flex items-end justify-between gap-2 pt-3 border-t border-slate-100">
      <div>
        <p class="text-xs text-slate-400">Цена</p>
        <b class="text-lg font-extrabold text-slate-900">
          {{ product.price.toLocaleString('ru-RU') }} ₽
        </b>
      </div>

      <div class="flex items-center gap-2">
        <button
          type="button"
          @click="favoritesStore.toggleFavorite(product)"
          :class="[
            'p-2.5 rounded-xl border transition cursor-pointer',
            favoritesStore.isFavorite(product.id)
              ? 'bg-rose-500 border-rose-500 text-white shadow-sm shadow-rose-200'
              : 'bg-white border-slate-200 text-slate-500 hover:border-rose-300 hover:text-rose-500',
          ]"
        >
          <svg
            class="w-5 h-5"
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
          @click="
            cartStore.isAdded(product.id)
              ? cartStore.removeFromCart(product.id)
              : cartStore.addToCart(product)
          "
          :class="[
            'p-2.5 rounded-xl transition cursor-pointer',
            cartStore.isAdded(product.id)
              ? 'bg-rose-500 hover:bg-rose-600 text-white shadow-sm shadow-rose-200'
              : 'bg-slate-900 hover:bg-indigo-600 text-white',
          ]"
        >
          <svg
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <path
              v-show="cartStore.isAdded(product.id)"
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"
            />
            <path
              v-show="!cartStore.isAdded(product.id)"
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M2.25 3h1.386c.51 0 .955.343 1.087.835l.383 1.437M7.5 14.25a3 3 0 00-3 3h15.75m-12.75-3h11.218c1.121-2.3 2.1-4.684 2.924-7.138a60.114 60.114 0 00-16.536-1.84M7.5 14.25L5.106 5.272M6 20.25a.75.75 0 11-1.5 0 .75.75 0 011.5 0zm12.75 0a.75.75 0 11-1.5 0 .75.75 0 011.5 0z"
            />
          </svg>
        </button>
      </div>
    </div>
  </article>
</template>