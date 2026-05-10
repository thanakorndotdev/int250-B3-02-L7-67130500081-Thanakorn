<script setup>
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import ProductiveSection from './components/ProductiveSection.vue'
import FAQ from './components/FAQ.vue'
import TestimonialsSection from './components/TestimonialsSection.vue'
import EarlyAccessSection from './components/EarlyAccessSection.vue'
import FooterSection from './components/FooterSection.vue'

const isDark = ref(false)

function toggleDark() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
}
</script>

<template>
  <div class="min-h-screen bg-white dark:bg-[#1c2431] text-gray-800 dark:text-white transition-colors duration-300">
    <NavBar :isDark="isDark" @toggle-dark="toggleDark" />
    <main>
      <HeroSection />
      <FeaturesSection />
      <ProductiveSection />
      <FAQ />
      <TestimonialsSection />
      <EarlyAccessSection />
    </main>
    <FooterSection />
  </div>
</template>
