<script setup>
import githubIcon from '../assets/icons/github.svg'
import linkedinIcon from '../assets/icons/linkedin.svg'
import gmailIcon from '../assets/icons/gmail.svg'

const links = [
  {
    label: 'GitHub',
    href: 'https://github.com/KhushOS-hub',
    icon: githubIcon,
    iconClass: 'size-5',
    external: true,
  },
  {
    label: 'LinkedIn',
    href: 'https://linkedin.com/',
    icon: linkedinIcon,
    iconClass: 'size-6',
    external: true,
  },
  {
    label: 'Email',
    href: 'mailto:dev.kushagra06@gmail.com',
    icon: gmailIcon,
    iconClass: 'size-5',
    external: false,
  },
]
</script>

<template>
  <footer class="w-full shrink-0 bg-black text-white">
    <div class="mx-auto flex max-w-5xl flex-wrap items-center justify-between gap-3 px-4 py-4 sm:px-6">
      <p class="text-xs sm:text-sm">made with 🤍 by Khush</p>

      <ul class="flex items-center gap-4 sm:gap-5">
        <li v-for="link in links" :key="link.label">
          <a
            :href="link.href"
            :target="link.external ? '_blank' : undefined"
            :rel="link.external ? 'noopener noreferrer' : undefined"
            :aria-label="link.label"
            class="flex items-center justify-center opacity-85 hover:opacity-100 transition-opacity"
          >
            <img :src="link.icon" alt="" :class="[link.iconClass, 'invert']" />
          </a>
        </li>
      </ul>
    </div>
  </footer>
</template>
