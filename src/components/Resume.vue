<script setup>
defineProps({
  animate: {
    type: Boolean,
    default: false,
  },
  closing: {
    type: Boolean,
    default: false,
  },
})

const title = 'Resume'
const pdfUrl = '/Resume.pdf'
</script>

<template>
  <main class="flex-1 flex items-center justify-center px-4 py-6 sm:px-6">
    <div class="w-full max-w-5xl">
      <article
        :class="{
          'resume-opening': animate && !closing,
          'resume-closing pointer-events-none': closing,
        }"
        class="relative overflow-hidden border border-black rounded-md p-4 sm:p-6 w-full flex flex-col gap-4 bg-white"
      >
        <div
          v-if="animate || closing"
          aria-hidden="true"
          :class="closing ? 'resume-closing-bar' : 'resume-opening-bar'"
          class="pointer-events-none absolute inset-x-0 top-0 h-0.5"
        />

        <header
          :class="{
            'resume-opening-header': animate && !closing,
            'resume-closing-header': closing,
          }"
          class="flex flex-wrap items-center justify-between gap-3"
        >
          <div>
            <h1 class="text-base sm:text-lg font-medium text-orange-600">
              {{ title }}
            </h1>
            <p class="text-xs sm:text-sm text-neutral-600">
              Kushagra Gupta
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-2 sm:gap-3">
            <a
              :href="pdfUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-block border border-black rounded-md px-2 py-1 text-xs sm:px-3 sm:py-1.5 sm:text-sm hover:border-orange-500 transition-colors"
            >
              Open PDF
            </a>

            <a
              :href="pdfUrl"
              download="Resume.pdf"
              class="inline-block border border-black rounded-md px-2 py-1 text-xs sm:px-3 sm:py-1.5 sm:text-sm hover:border-orange-500 transition-colors"
            >
              Download
            </a>
          </div>
        </header>

        <object
          :data="pdfUrl"
          type="application/pdf"
          aria-label="Kushagra Gupta Resume PDF"
          :class="{
            'resume-opening-pdf': animate && !closing,
            'resume-closing-pdf': closing,
          }"
          class="block w-full h-[70dvh] sm:h-[78dvh] min-h-96 border border-black rounded-md bg-neutral-50"
        >
          <div class="flex h-full flex-col items-center justify-center gap-3 p-6 text-center">
            <p class="text-xs sm:text-sm">
              Your browser cannot display embedded PDFs inline.
            </p>
            <a
              :href="pdfUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-block border border-black rounded-md px-3 py-1.5 text-xs sm:text-sm hover:border-orange-500 transition-colors"
            >
              View Resume.pdf
            </a>
          </div>
        </object>
      </article>
    </div>
  </main>
</template>

<style scoped>
.resume-opening {
  transform-origin: top center;
  animation: resume-card-open 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-bar {
  transform-origin: left center;
  animation: resume-bar-sweep 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-header {
  animation: resume-header-reveal 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-pdf {
  animation: resume-pdf-reveal 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-closing {
  transform-origin: top center;
  animation: resume-card-close 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

.resume-closing-bar {
  transform-origin: right center;
  animation: resume-bar-close 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

.resume-closing-header {
  animation: resume-header-close 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

.resume-closing-pdf {
  animation: resume-pdf-close 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

@keyframes resume-card-open {
  0% {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
    clip-path: inset(46% 0 46% 0 round 0.375rem);
  }
  45% {
    opacity: 1;
    transform: translateY(4px) scale(0.985);
    clip-path: inset(0% 0 0% 0 round 0.375rem);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
    clip-path: inset(0% 0 0% 0 round 0.375rem);
  }
}

@keyframes resume-bar-sweep {
  0% {
    opacity: 1;
    transform: scaleX(0);
  }
  70% {
    opacity: 1;
    transform: scaleX(1);
  }
  100% {
    opacity: 0;
    transform: scaleX(1);
  }
}

@keyframes resume-header-reveal {
  0%,
  20% {
    opacity: 0;
    transform: translateY(10px);
  }
  65%,
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes resume-pdf-reveal {
  0%,
  40% {
    opacity: 0;
    transform: translateY(12px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes resume-card-close {
  0% {
    opacity: 1;
    transform: translateY(0) scale(1);
    clip-path: inset(0% 0 0% 0 round 0.375rem);
  }
  45% {
    opacity: 1;
    transform: translateY(4px) scale(0.985);
    clip-path: inset(0% 0 0% 0 round 0.375rem);
  }
  100% {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
    clip-path: inset(46% 0 46% 0 round 0.375rem);
  }
}

@keyframes resume-bar-close {
  0% {
    opacity: 0;
    transform: scaleX(1);
  }
  25% {
    opacity: 1;
    transform: scaleX(1);
  }
  100% {
    opacity: 0;
    transform: scaleX(0);
  }
}

@keyframes resume-header-close {
  0%,
  25% {
    opacity: 1;
    transform: translateY(0);
  }
  75%,
  100% {
    opacity: 0;
    transform: translateY(10px);
  }
}

@keyframes resume-pdf-close {
  0% {
    opacity: 1;
    transform: translateY(0);
  }
  55%,
  100% {
    opacity: 0;
    transform: translateY(12px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .resume-opening,
  .resume-opening-bar,
  .resume-opening-header,
  .resume-opening-pdf,
  .resume-closing,
  .resume-closing-bar,
  .resume-closing-header,
  .resume-closing-pdf {
    animation: none;
  }
}
</style>
