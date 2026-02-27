<template>
  <div>
    <section class="text-center py-16">
      <h1 class="text-4xl font-bold text-gray-900 mb-4">Welcome to Vue Claude Scaffold</h1>
      <p class="text-lg text-gray-600 mb-8">A Vue 3 starter with Vite, TypeScript, Tailwind CSS, Pinia, and Vue Router.</p>
    </section>

    <section class="bg-white rounded-xl shadow-sm border border-gray-200 p-8 max-w-md mx-auto">
      <h2 class="text-2xl font-semibold text-gray-800 mb-6 text-center">Counter Store Demo</h2>
      <div class="text-center mb-6">
        <span class="text-6xl font-bold text-indigo-600">{{ counter.count }}</span>
        <p class="text-sm text-gray-500 mt-2">Double: {{ counter.doubleCount }}</p>
      </div>
      <div class="flex gap-3 justify-center">
        <button
          @click="counter.decrement"
          class="px-5 py-2 bg-gray-100 hover:bg-gray-200 text-gray-800 font-medium rounded-lg transition-colors"
        >
          &minus;
        </button>
        <button
          @click="counter.reset"
          class="px-5 py-2 bg-red-100 hover:bg-red-200 text-red-700 font-medium rounded-lg transition-colors"
        >
          Reset
        </button>
        <button
          @click="counter.increment"
          class="px-5 py-2 bg-indigo-600 hover:bg-indigo-700 text-white font-medium rounded-lg transition-colors"
        >
          +
        </button>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { useCounterStore } from '../stores/counter'

const counter = useCounterStore()
</script>
