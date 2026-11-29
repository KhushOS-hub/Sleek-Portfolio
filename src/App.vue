<script setup>
import Home from './components/Home.vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div>
    <div class="min-h-dvh flex flex-col">
      <Navbar />
      <Home />
    </div>
    <Footer />
  </div>
</template>
