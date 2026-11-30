<script setup>
defineProps({
  animate: {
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
        :class="{ 'resume-opening': animate }"
        class="relative overflow-hidden border border-black rounded-md p-4 sm:p-6 w-full flex flex-col gap-4 bg-white"
      >
        <div
          v-if="animate"
          aria-hidden="true"
          class="resume-opening-bar pointer-events-none absolute inset-x-0 top-0 h-0.5 bg-orange-600"
        />

        <header
          :class="{ 'resume-opening-header': animate }"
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
          :class="{ 'resume-opening-pdf': animate }"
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
  animation: resume-card-open 2s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-bar {
  transform-origin: left center;
  animation: resume-bar-sweep 2s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-header {
  animation: resume-header-reveal 2s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.resume-opening-pdf {
  animation: resume-pdf-reveal 2s cubic-bezier(0.22, 1, 0.36, 1) both;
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

@media (prefers-reduced-motion: reduce) {
  .resume-opening,
  .resume-opening-bar,
  .resume-opening-header,
  .resume-opening-pdf {
    animation: none;
  }
}
</style>
