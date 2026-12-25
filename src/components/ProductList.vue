<script setup>
import VProduct from './VProduct.vue'

defineProps({
  items: Array,
})

const emit = defineEmits(['toggle-favorite', 'toggle-cart'])
</script>

<template>
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
    <VProduct
      v-for="item in items"
      :key="item.id"
      :img-url="item.imageUrl"
      :title="item.title"
      :category="item.category"
      :price="item.price.toLocaleString('ru-RU')"
      :is-favorite="item.isFavorite"
      :is-added="item.isAdded"
      @toggle-favorite="emit('toggle-favorite', item)"
      @toggle-cart="emit('toggle-cart', item)"
    />
  </div>
</template>