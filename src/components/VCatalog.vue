<script setup>
import { onMounted, ref, computed, watch } from 'vue'
import axios from 'axios'
import VProduct from './VProduct.vue'
import SearchInput from './SearchInput.vue'
import SortSelect from './SortSelect.vue'

const items = ref([])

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

onMounted(async () => {
  await fetchItems()
})

const searchQuery = ref('')

const sortOptions = [
  { value: 'default', label: 'По умолчанию' },
  { value: 'price-asc', label: 'Сначала дешевые' },
  { value: 'price-desc', label: 'Сначала дорогие' },
  { value: 'name-asc', label: 'Название (А-Я)' },
  { value: 'name-desc', label: 'Название (Я-А)' },
]

const sortBy = ref(localStorage.getItem('shop_sort_by') || 'default')

watch(sortBy, (newValue) => {
  localStorage.setItem('shop_sort_by', newValue)
})

const filteredProducts = computed(() => {
  let result = [...items.value]

  if (searchQuery.value.trim() !== '') {
    const query = searchQuery.value.trim().toLowerCase()
    result = result.filter((product) =>
      product.title.toLowerCase().includes(query),
    )
  }

  if (sortBy.value === 'price-asc') {
    result.sort((a, b) => a.price - b.price)
  } else if (sortBy.value === 'price-desc') {
    result.sort((a, b) => b.price - a.price)
  } else if (sortBy.value === 'name-asc') {
    result.sort((a, b) =>
      a.title.localeCompare(b.title, ['ru', 'en'], {
        sensitivity: 'base',
      }),
    )
  } else if (sortBy.value === 'name-desc') {
    result.sort((a, b) =>
      b.title.localeCompare(a.title, ['ru', 'en'], {
        sensitivity: 'base',
      }),
    )
  }

  return result
})

const handleToggleFavorite = (item) => {
  item.isFavorite = !item.isFavorite
}

const handleToggleCart = (item) => {
  item.isAdded = !item.isAdded
}
</script>

<template>
  <main class="max-w-7xl w-full mx-auto px-6 py-10 flex-1">
    <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-5 mb-8">
      <div>
        <span class="text-xs font-semibold uppercase tracking-widest text-indigo-600">
          Витрина электроники
        </span>
        <div class="flex items-baseline gap-3 mt-1">
          <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-900">
            Каталог
          </h1>
          <span class="text-sm text-slate-500">
            Найдено: <b class="text-slate-800">{{ filteredProducts.length }}</b>
          </span>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
        <SearchInput
          v-model="searchQuery"
          placeholder="Поиск по названию..."
        />
        <SortSelect
          v-model="sortBy"
          :options="sortOptions"
        />
      </div>
    </div>

    <div
      v-if="filteredProducts.length > 0"
      class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"
    >
      <VProduct
        v-for="item in filteredProducts"
        :key="item.id"
        :img-url="item.imageUrl"
        :title="item.title"
        :category="item.category"
        :price="item.price.toLocaleString('ru-RU')"
        :is-favorite="item.isFavorite"
        :is-added="item.isAdded"
        @toggle-favorite="handleToggleFavorite(item)"
        @toggle-cart="handleToggleCart(item)"
      />
    </div>

    <div
      v-else
      class="bg-white border border-slate-200/80 rounded-2xl p-12 text-center"
    >
      <p class="text-lg font-semibold text-slate-800">Товары не найдены</p>
      <p class="text-sm text-slate-500 mt-1">
        Попробуйте изменить поисковый запрос
      </p>
    </div>
  </main>
</template>