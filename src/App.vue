<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import ProductList from './components/ProductList.vue'

const items = ref([])

const favoriteCount = computed(() => items.value.filter((item) => item.isFavorite).length)
const cartCount = computed(() => items.value.filter((item) => item.isAdded).length)

const fetchItems = async () => {
  try {
    const { data } = await axios.get('https://3c1cb8a24e5fb2b1.mokky.dev/items')
    items.value = data.map((obj) => ({
      ...obj,
      isFavorite: false,
      isAdded: false,
    }))
  } catch (e) {
    console.log(e)
  }
}

const handleToggleFavorite = (item) => {
  item.isFavorite = !item.isFavorite
}

const handleToggleCart = (item) => {
  item.isAdded = !item.isAdded
}

onMounted(async () => {
  await fetchItems()
})
</script>

<template>
  <div class="min-h-screen flex flex-col justify-between bg-slate-50 text-slate-900">
    <header class="sticky top-0 z-20 bg-white/85 backdrop-blur-md border-b border-slate-200/80">
      <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between gap-6">
        <a href="#" class="flex items-center gap-4">
          <img src="/logo.svg" alt="Behoof" class="h-8 w-auto object-contain" />
          <p class="hidden sm:block text-xs text-slate-500 leading-tight border-l border-slate-200 pl-4">
            Лучшие цены<br />в интернет-магазинах
          </p>
        </a>

        <nav>
          <ul class="flex items-center gap-3 sm:gap-5">
            <li>
              <a
                href="#"
                class="flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-indigo-50 text-slate-700 hover:text-indigo-700 transition font-medium text-sm"
              >
                <span class="relative p-2 rounded-lg bg-slate-100 text-slate-700">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12Z"
                    />
                  </svg>
                  <span
                    v-if="favoriteCount > 0"
                    class="absolute -top-1.5 -right-1.5 min-w-5 h-5 px-1 rounded-full bg-rose-500 text-white text-[11px] font-bold flex items-center justify-center"
                  >
                    {{ favoriteCount }}
                  </span>
                </span>
                <span class="hidden sm:inline">Избранное</span>
              </a>
            </li>

            <li>
              <a
                href="#"
                class="flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-indigo-50 text-slate-700 hover:text-indigo-700 transition font-medium text-sm"
              >
                <span class="p-2 rounded-lg bg-slate-100 text-slate-700">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M20.25 7.5l-.625 10.632a2.25 2.25 0 01-2.247 2.118H6.622a2.25 2.25 0 01-2.247-2.118L3.75 7.5M10 11.25h4M3.375 7.5h17.25c.621 0 1.125-.504 1.125-1.125v-1.5c0-.621-.504-1.125-1.125-1.125H3.375c-.621 0-1.125.504-1.125 1.125v1.5c0 .621.504 1.125 1.125 1.125z"
                    />
                  </svg>
                </span>
                <span class="hidden sm:inline">Заказы</span>
              </a>
            </li>

            <li>
              <a
                href="#"
                class="flex items-center gap-2.5 px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white transition font-medium text-sm shadow-sm shadow-indigo-200"
              >
                <span class="relative p-1.5 rounded-lg bg-white/15">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M2.25 3h1.386c.51 0 .955.343 1.087.835l.383 1.437M7.5 14.25a3 3 0 00-3 3h15.75m-12.75-3h11.218c1.121-2.3 2.1-4.684 2.924-7.138a60.114 60.114 0 00-16.536-1.84M7.5 14.25L5.106 5.272M6 20.25a.75.75 0 11-1.5 0 .75.75 0 011.5 0zm12.75 0a.75.75 0 11-1.5 0 .75.75 0 011.5 0z"
                    />
                  </svg>
                  <span
                    v-if="cartCount > 0"
                    class="absolute -top-2 -right-2 min-w-5 h-5 px-1 rounded-full bg-amber-400 text-slate-900 text-[11px] font-bold flex items-center justify-center"
                  >
                    {{ cartCount }}
                  </span>
                </span>
                <span class="hidden sm:inline">Корзина</span>
              </a>
            </li>
          </ul>
        </nav>
      </div>
    </header>

    <main class="max-w-7xl w-full mx-auto px-6 py-10 flex-1">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
        <div>
          <span class="text-xs font-semibold uppercase tracking-widest text-indigo-600">
            Витрина электроники
          </span>
          <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-900 mt-1">
            Каталог
          </h1>
        </div>
        <p class="text-sm text-slate-500">
          Найдено товаров: <span class="font-semibold text-slate-800">{{ items.length }}</span>
        </p>
      </div>

      <ProductList
        :items="items"
        @toggle-favorite="handleToggleFavorite"
        @toggle-cart="handleToggleCart"
      />
    </main>

    <footer class="bg-white border-t border-slate-200 mt-12">
      <div class="max-w-7xl mx-auto px-6 py-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-sm text-slate-500">
        <p>© 2026 Behoof, Inc. Все права защищены.</p>
        <div class="flex items-center gap-5">
          <a href="#" class="hover:text-indigo-600 transition">Доставка</a>
          <a href="#" class="hover:text-indigo-600 transition">Гарантия</a>
          <a href="#" class="hover:text-indigo-600 transition">Контакты</a>
        </div>
      </div>
    </footer>
  </div>
</template>