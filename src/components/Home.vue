<script setup>
import ProfCard from './ProfCard.vue'
import About from './About.vue'
import Projects from './Projects.vue'
import TechStack from './TechStack.vue';
</script>

<template>
    <main class="flex-1 flex items-center justify-center px-4 py-6 sm:px-6">

        <div class="w-full max-w-5xl grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6">
            <ProfCard />
            <About />
            <Projects />
            <TechStack />
        </div>
    </main>
</template>