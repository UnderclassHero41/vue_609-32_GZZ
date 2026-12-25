<script setup>
defineProps({
  imgUrl: String,
  title: String,
  category: String,
  price: String,
  isFavorite: Boolean,
  isAdded: Boolean,
})

const emit = defineEmits(['toggle-favorite', 'toggle-cart'])
</script>

<template>
  <article
    class="group bg-white border border-slate-200/80 rounded-2xl p-5 flex flex-col justify-between gap-5 hover:border-indigo-300 hover:shadow-lg hover:shadow-indigo-100/60 transition duration-300"
  >
    <div>
      <div class="relative aspect-square rounded-xl bg-slate-100 overflow-hidden mb-4 flex items-center justify-center p-4">
        <span
          v-if="category"
          class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-white/90 text-[11px] font-semibold text-slate-600 shadow-sm"
        >
          {{ category }}
        </span>
        <img
          :src="imgUrl"
          :alt="title"
          class="w-full h-full object-contain group-hover:scale-105 transition duration-300"
        />
      </div>

      <h3 class="text-base font-semibold text-slate-900 leading-snug line-clamp-2">
        {{ title }}
      </h3>
    </div>

    <div class="flex items-center justify-between gap-3 pt-3 border-t border-slate-100">
      <div>
        <p class="text-xs text-slate-400">Цена</p>
        <b class="text-lg font-extrabold text-slate-900 tracking-tight">
          {{ price }} ₽
        </b>
      </div>

      <div class="flex items-center gap-2">
        <button
          type="button"
          @click="emit('toggle-favorite')"
          :title="isFavorite ? 'Убрать из избранного' : 'В избранное'"
          :class="[
            'p-2.5 rounded-xl border transition cursor-pointer active:scale-95',
            isFavorite
              ? 'bg-rose-50 border-rose-200 text-rose-500'
              : 'bg-white border-slate-200 text-slate-500 hover:text-rose-500 hover:border-rose-200 hover:bg-rose-50/50',
          ]"
        >
          <svg
            class="w-5 h-5"
            :fill="isFavorite ? 'currentColor' : 'none'"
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
          @click="emit('toggle-cart')"
          :title="isAdded ? 'В корзине' : 'Добавить в корзину'"
          :class="[
            'p-2.5 rounded-xl border transition cursor-pointer active:scale-95',
            isAdded
              ? 'bg-indigo-600 border-indigo-600 text-white shadow-sm shadow-indigo-200'
              : 'bg-slate-900 border-slate-900 text-white hover:bg-indigo-600 hover:border-indigo-600',
          ]"
        >
          <svg
            v-if="!isAdded"
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M2.25 3h1.386c.51 0 .955.343 1.087.835l.383 1.437M7.5 14.25a3 3 0 00-3 3h15.75m-12.75-3h11.218c1.121-2.3 2.1-4.684 2.924-7.138a60.114 60.114 0 00-16.536-1.84M7.5 14.25L5.106 5.272M6 20.25a.75.75 0 11-1.5 0 .75.75 0 011.5 0zm12.75 0a.75.75 0 11-1.5 0 .75.75 0 011.5 0z"
            />
          </svg>
          <svg
            v-else
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-width="2.2"
            viewBox="0 0 24 24"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5" />
          </svg>
        </button>
      </div>
    </div>
  </article>
</template>