<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import Home from './components/Home.vue'
import Resume from './components/Resume.vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'

const currentPath = ref(window.location.pathname)
const animateResume = ref(false)
const resumeKey = ref(0)

const normalizePath = (path) => path.replace(/\/+$/, '') || '/'

const isResumeRoute = (path) => {
  const normalized = normalizePath(path)
  return normalized === '/resume' || normalized === '/resume.html'
}

const syncTitle = (path) => {
  document.title = isResumeRoute(path)
    ? 'Resume | Kushagra Gupta'
    : 'portfolio-project'
}

const updatePath = () => {
  currentPath.value = window.location.pathname
  animateResume.value = false
  syncTitle(currentPath.value)
}

const navigate = (path, options = {}) => {
  const targetNormalized = normalizePath(path)
  const currentNormalized = normalizePath(currentPath.value)

  if (targetNormalized !== currentNormalized) {
    window.history.pushState({}, '', path)
    currentPath.value = path
    syncTitle(path)
    window.scrollTo({ top: 0 })
  }

  if (options.animateResume) {
    animateResume.value = true
    resumeKey.value += 1
  } else {
    animateResume.value = false
  }
}

onMounted(() => {
  window.addEventListener('popstate', updatePath)
  syncTitle(currentPath.value)
})

onUnmounted(() => {
  window.removeEventListener('popstate', updatePath)
})

const isResumePage = computed(() => isResumeRoute(currentPath.value))
</script>

<template>
  <div>
    <div class="min-h-dvh flex flex-col">
      <Navbar :is-resume-page="isResumePage" @navigate="navigate" />
      <Resume
        v-if="isResumePage"
        :key="resumeKey"
        :animate="animateResume"
      />
      <Home v-else />
    </div>
    <Footer />
  </div>
</template>
