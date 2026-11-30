<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import Home from './components/Home.vue'
import Resume from './components/Resume.vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'

const RESUME_RETURN_MS = 500

const currentPath = ref(window.location.pathname)
const animateResume = ref(false)
const isLeavingResume = ref(false)
const resumeKey = ref(0)
let leaveTimer = null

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

const clearLeaveTimer = () => {
  if (leaveTimer !== null) {
    clearTimeout(leaveTimer)
    leaveTimer = null
  }
}

const prefersReducedMotion = () =>
  window.matchMedia('(prefers-reduced-motion: reduce)').matches

const updatePath = () => {
  clearLeaveTimer()
  isLeavingResume.value = false
  currentPath.value = window.location.pathname
  animateResume.value = false
  syncTitle(currentPath.value)
}

const commitNavigation = (path) => {
  if (normalizePath(path) !== normalizePath(currentPath.value)) {
    window.history.pushState({}, '', path)
    currentPath.value = path
    syncTitle(path)
    window.scrollTo({ top: 0 })
  }
}

const navigate = (path, options = {}) => {
  const targetNormalized = normalizePath(path)
  const currentNormalized = normalizePath(currentPath.value)

  if (
    isResumeRoute(currentNormalized) &&
    !isResumeRoute(targetNormalized) &&
    !prefersReducedMotion()
  ) {
    if (isLeavingResume.value) return
    clearLeaveTimer()
    animateResume.value = false
    isLeavingResume.value = true

    leaveTimer = setTimeout(() => {
      leaveTimer = null
      isLeavingResume.value = false
      commitNavigation(path)
    }, RESUME_RETURN_MS)
    return
  }

  clearLeaveTimer()
  isLeavingResume.value = false
  commitNavigation(path)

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
  clearLeaveTimer()
  window.removeEventListener('popstate', updatePath)
})

const isResumePage = computed(() => isResumeRoute(currentPath.value))
</script>

<template>
  <div>
    <div class="min-h-dvh flex flex-col">
      <Navbar
        :is-resume-page="isResumePage"
        :is-leaving-resume="isLeavingResume"
        @navigate="navigate"
      />
      <Resume
        v-if="isResumePage"
        :key="resumeKey"
        :animate="animateResume"
        :closing="isLeavingResume"
      />
      <Home v-else />
    </div>
    <Footer />
  </div>
</template>
