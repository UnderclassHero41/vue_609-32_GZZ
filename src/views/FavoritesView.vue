<script setup>
import { useFavoritesStore } from '@/stores/favorites'
import VProduct from '@/components/VProduct.vue'

const favoritesStore = useFavoritesStore()
</script>

<template>
  <main class="max-w-7xl w-full mx-auto px-6 py-10 flex-1">
    <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-900 mb-8">
      Избранное
    </h1>

    <div
      v-if="favoritesStore.items.length === 0"
      class="bg-white border border-slate-200/80 rounded-2xl p-12 flex flex-col items-center gap-4 text-center"
    >
      <p class="text-lg font-semibold text-slate-800">В избранном пока ничего нет 🤍</p>
      <RouterLink
        to="/"
        class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition"
      >
        Перейти в каталог
      </RouterLink>
    </div>

    <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <VProduct
        v-for="item in favoritesStore.items"
        :key="item.id"
        :product="item"
      />
    </div>
  </main>
</template>