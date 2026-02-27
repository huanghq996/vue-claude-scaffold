<template>
  <header class="bg-white shadow-sm border-b border-gray-200">
    <div class="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between">
      <div class="text-xl font-bold text-indigo-600">Vue Claude Scaffold</div>
      <nav class="flex gap-6">
        <RouterLink
          to="/"
          class="text-gray-600 hover:text-indigo-600 font-medium transition-colors"
          active-class="text-indigo-600"
        >
          Home
        </RouterLink>
        <RouterLink
          to="/about"
          class="text-gray-600 hover:text-indigo-600 font-medium transition-colors"
          active-class="text-indigo-600"
        >
          About
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
