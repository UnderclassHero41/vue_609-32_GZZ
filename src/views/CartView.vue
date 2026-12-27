<script setup>
import { useCartStore } from '@/stores/cart'
import { useRouter } from 'vue-router'
import CartProduct from '@/components/CartProduct.vue'

const cartStore = useCartStore()
const router = useRouter()

const checkout = () => {
  alert('Заказ успешно "оформлен"!')
  cartStore.clearCart()
  router.push({ name: 'orders' })
}
</script>

<template>
  <main class="max-w-7xl w-full mx-auto px-6 py-10 flex-1">
    <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-900 mb-8">
      Корзина
    </h1>

    <div
      v-if="cartStore.items.length === 0"
      class="bg-white border border-slate-200/80 rounded-2xl p-12 flex flex-col items-center gap-4 text-center"
    >
      <p class="text-lg font-semibold text-slate-800">Корзина пуста 🛒</p>
      <RouterLink
        to="/"
        class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition"
      >
        Перейти к покупкам
      </RouterLink>
    </div>

    <div v-else class="flex flex-col lg:flex-row gap-6 items-start">
      <div class="w-full lg:flex-2 flex flex-col gap-4">
        <CartProduct
          v-for="item in cartStore.items"
          :key="item.id"
          :product="item"
        />
      </div>

      <aside
        class="w-full lg:flex-1 bg-white border border-slate-200/80 rounded-2xl p-6 flex flex-col gap-4 sticky top-24"
      >
        <button
          type="button"
          @click="checkout"
          class="w-full py-3.5 px-5 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold rounded-xl cursor-pointer transition shadow-sm shadow-indigo-200"
        >
          Оформить заказ
        </button>

        <p class="text-slate-500 text-sm">
          Адрес и дополнительную информацию можно указать при оформлении заказа
        </p>

        <div class="flex justify-between items-end pt-4 border-t border-slate-100">
          <div>
            <h4 class="text-base font-bold text-slate-900">Итого:</h4>
            <p class="text-sm text-slate-500">Товаров ({{ cartStore.totalItems }})</p>
          </div>

          <b class="text-2xl font-extrabold text-slate-900">
            {{ cartStore.totalPrice.toLocaleString('ru-RU') }} ₽
          </b>
        </div>
      </aside>
    </div>
  </main>
</template>