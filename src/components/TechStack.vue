<script setup>
const title = 'Tech Stack'
const stack = [
  'Vue.js',
  'JavaScript',
  'TypeScript',
  'Tailwind CSS',
  'Node.js',
  'Git',
]
</script>

<template>
  <div class="border border-black rounded-md p-4 sm:p-6 w-full h-full flex flex-col justify-center">
    <div class="flex-1 text-left min-w-0 flex flex-col justify-center">
      <h2 class="text-base sm:text-lg font-medium text-orange-600">
        {{ title }}
      </h2>

      <ul class="mt-2 flex flex-wrap gap-2">
        <li
          v-for="tech in stack"
          :key="tech"
          class="border border-black rounded-md px-2 py-1 text-xs sm:text-sm"
        >
          {{ tech }}
        </li>
      </ul>
    </div>
  </div>
</template>
