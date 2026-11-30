<script setup>
import vueIcon from '../assets/icons/vuejs.svg'
import typescriptIcon from '../assets/icons/typescript.svg'
import gitIcon from '../assets/icons/git.svg'
import bunIcon from '../assets/icons/bun.svg'
import golangIcon from '../assets/icons/golang.svg'
import expressIcon from '../assets/icons/express.svg'

const title = 'Tech Stack'
const stack = [
  { name: 'Vue.js', icon: vueIcon },
  { name: 'TypeScript', icon: typescriptIcon },
  { name: 'Express.js', icon: expressIcon },
  { name: 'Bun', icon: bunIcon },
  { name: 'Git', icon: gitIcon },
  { name: 'Golang', icon: golangIcon },
]

const colAlignClass = (index) => {
  const col = index % 3
  if (col === 0) return 'justify-self-start'
  if (col === 1) return 'justify-self-center'
  return 'justify-self-end'
}
</script>

<template>
  <div class="border border-black rounded-md p-4 sm:p-6 w-full h-full flex flex-col justify-start">
    <div class="text-left min-w-0 flex flex-col justify-start">
      <h2 class="text-base sm:text-lg font-medium text-orange-600">
        {{ title }}
      </h2>

      <ul class="mt-4 w-full grid grid-cols-3 gap-y-4">
        <li
          v-for="(tech, index) in stack"
          :key="tech.name"
          :class="colAlignClass(index)"
          class="w-16 sm:w-20 flex flex-col items-center gap-1.5"
        >
          <div
            :title="tech.name"
            class="size-10 sm:size-11 shrink-0 rounded-full border border-black flex items-center justify-center hover:border-orange-500 transition-colors"
          >
            <img :src="tech.icon" :alt="tech.name" class="size-5 shrink-0" />
          </div>
          <span class="text-[11px] sm:text-xs text-center">{{ tech.name }}</span>
        </li>
      </ul>
    </div>
  </div>
</template>
