<template>
  <main class="max-w-7xl w-full mx-auto px-6 py-10 flex-1">
    <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-900 mb-8">
      Заказы
    </h1>

    <div class="bg-white border border-slate-200/80 rounded-2xl p-12 flex flex-col items-center gap-4 text-center">
      <p class="text-lg font-semibold text-slate-800">История заказов пока пуста</p>
      <RouterLink
        to="/"
        class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition"
      >
        Перейти в каталог
      </RouterLink>
    </div>
  </main>
</template>