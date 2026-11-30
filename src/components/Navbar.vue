<script setup>
defineProps({
  isResumePage: {
    type: Boolean,
    default: false,
  },
  isLeavingResume: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['navigate'])

const handleNavClick = (event, path, animateResume = false) => {
  if (
    event.defaultPrevented ||
    event.button !== 0 ||
    event.metaKey ||
    event.ctrlKey ||
    event.shiftKey ||
    event.altKey
  ) {
    return
  }

  event.preventDefault()
  emit('navigate', path, { animateResume })
}
</script>

<template>
    <nav class="w-full shrink-0 bg-white text-black">
        <div
            class="mx-auto flex max-w-5xl items-center px-4 sm:px-6 py-4"
            :class="isResumePage ? 'justify-between' : 'justify-end'"
        >
            <a
                v-if="isResumePage"
                href="/"
                @click="handleNavClick($event, '/')"
                :class="{ 'home-button-leave pointer-events-none': isLeavingResume }"
                class="inline-block border border-black rounded-md
                       px-2 py-1 text-xs
                       sm:px-3 sm:py-1.5 sm:text-sm
                       md:text-base
                       hover:border-orange-500 transition-colors"
            >
                &larr; Home
            </a>

            <ul class="flex items-center gap-4 sm:gap-7">
                <li><a href="https://github.com/KhushOS-hub"><img src="../assets/icons/github.svg" alt="github.com"
                        class="size-6 sm:size-8"></a>
                </li>

                <li><img src="../assets//icons/linkedin.svg" alt="linkedin" srcset="" class="size-8 sm:size-11">
                </li>

                <li>
                    <a
                        href="/resume"
                        @click="handleNavClick($event, '/resume', true)"
                        :aria-current="isResumePage ? 'page' : undefined"
                        class="inline-block border rounded-md
                               px-2 py-1 text-xs
                               sm:px-3 sm:py-1.5 sm:text-sm
                               md:text-base
                               hover:border-orange-500 transition-colors"
                        :class="isResumePage ? 'border-orange-500 text-orange-600' : 'border-black'"
                    >Resume</a>
                </li>
            </ul>
        </div>
    </nav>
</template>

<style scoped>
.home-button-leave {
  animation: home-vanish 0.4s cubic-bezier(0.4, 0, 1, 1) forwards;
}

@keyframes home-vanish {
  0% {
    opacity: 1;
    transform: translateX(0);
  }
  100% {
    opacity: 0;
    transform: translateX(-10px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .home-button-leave {
    animation: none;
  }
}
</style>
