<template>
  <div class="max-w-2xl mx-auto">
    <h1 class="text-4xl font-bold text-gray-900 mb-4">About</h1>
    <p class="text-lg text-gray-600 mb-8">
      This project is a clean Vue 3 scaffold with a modern stack.
    </p>

    <div class="grid gap-4">
      <div
        v-for="tech in stack"
        :key="tech.name"
        class="bg-white rounded-xl border border-gray-200 p-5 flex items-start gap-4 shadow-sm"
      >
        <span class="text-2xl">{{ tech.icon }}</span>
        <div>
          <h3 class="font-semibold text-gray-900">{{ tech.name }}</h3>
          <p class="text-sm text-gray-500">{{ tech.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const stack = [
  { icon: '⚡', name: 'Vite', description: 'Next-generation frontend tooling with instant HMR.' },
  { icon: '💚', name: 'Vue 3', description: 'The progressive JavaScript framework with Composition API.' },
  { icon: '🔷', name: 'TypeScript', description: 'Typed superset of JavaScript for safer code.' },
  { icon: '🎨', name: 'Tailwind CSS v3', description: 'Utility-first CSS framework for rapid UI development.' },
  { icon: '🍍', name: 'Pinia', description: 'Intuitive, type-safe state management for Vue.' },
  { icon: '🗺️', name: 'Vue Router', description: 'Official router for Vue.js with nested routes support.' },
]
</script>
