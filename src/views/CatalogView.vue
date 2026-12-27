<script setup>
import { onMounted, ref, computed, watch } from 'vue'
import axios from 'axios'
import VProduct from '@/components/VProduct.vue'
import SearchInput from '@/components/SearchInput.vue'
import SortSelect from '@/components/SortSelect.vue'
import ProductSkeletonLoader from '@/components/ProductSkeletonLoader.vue'

const items = ref([])
const showSkeletonLoader = ref(true)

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
  showSkeletonLoader.value = false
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
          <span v-if="!showSkeletonLoader" class="text-sm text-slate-500">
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
      v-if="showSkeletonLoader"
      class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"
    >
      <ProductSkeletonLoader v-for="value in 8" :key="value" />
    </div>

    <div
      v-else-if="filteredProducts.length > 0"
      class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"
    >
      <VProduct
        v-for="item in filteredProducts"
        :key="item.id"
        :product="item"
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