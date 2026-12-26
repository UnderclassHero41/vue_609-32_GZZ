<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  modelValue: { type: String, default: '' },
  placeholder: { type: String, default: 'Поиск...' },
})

const emit = defineEmits(['update:modelValue'])

const inputQuery = ref(props.modelValue)
let debounceTimeout = null

watch(inputQuery, (newVal) => {
  clearTimeout(debounceTimeout)

  if (!newVal.trim()) {
    emit('update:modelValue', '')
    return
  }

  debounceTimeout = setTimeout(() => {
    emit('update:modelValue', newVal)
  }, 300)
})

watch(
  () => props.modelValue,
  (newVal) => {
    inputQuery.value = newVal
  },
)

const clearSearch = () => {
  clearTimeout(debounceTimeout)
  inputQuery.value = ''
  emit('update:modelValue', '')
}
</script>

<template>
  <div
    class="flex items-center gap-2.5 bg-white border border-slate-200 rounded-xl px-3.5 h-12 w-full sm:w-72 focus-within:border-indigo-400 focus-within:ring-2 focus-within:ring-indigo-100 transition"
  >
    <svg
      class="w-4 h-4 text-slate-400 shrink-0"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      viewBox="0 0 24 24"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"
      />
    </svg>

    <input
      v-model="inputQuery"
      type="text"
      :placeholder="placeholder"
      class="w-full h-full bg-transparent outline-none text-sm text-slate-800 placeholder:text-slate-400"
    />

    <button
      v-if="inputQuery"
      type="button"
      @click="clearSearch"
      class="text-slate-400 hover:text-slate-700 text-lg leading-none px-1 cursor-pointer transition"
    >
      &times;
    </button>
  </div>
</template>