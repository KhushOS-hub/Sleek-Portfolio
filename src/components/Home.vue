<script setup>
import ProfCard from './ProfCard.vue'
import About from './About.vue'
import Projects from './Projects.vue'
import TechStack from './TechStack.vue'
</script>

<template>
    <main class="flex-1 flex items-center justify-center px-4 py-6 sm:px-6">
        <div class="home-grid w-full max-w-5xl grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6">
            <ProfCard class="home-card home-card-1" />
            <About class="home-card home-card-2" />
            <Projects class="home-card home-card-3" />
            <TechStack class="home-card home-card-4" />
        </div>
    </main>
</template>

<style scoped>
.home-card {
  animation: home-card-enter 0.35s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.home-card-1 {
  animation-delay: 0ms;
}

.home-card-2 {
  animation-delay: 50ms;
}

.home-card-3 {
  animation-delay: 100ms;
}

.home-card-4 {
  animation-delay: 150ms;
}

@keyframes home-card-enter {
  0% {
    opacity: 0;
    transform: translateY(14px) scale(0.98);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@media (prefers-reduced-motion: reduce) {
  .home-card {
    animation: none;
  }
}
</style>
