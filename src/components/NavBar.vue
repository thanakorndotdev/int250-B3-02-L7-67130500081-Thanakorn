<script setup>
defineProps({ isDark: Boolean })
defineEmits(['toggle-dark'])
</script>

<template>
  <header class="bg-white dark:bg-[#1c2431] px-6 md:px-12 lg:px-20 py-6 shadow-sm dark:shadow-none">
    <nav class="max-w-6xl mx-auto flex items-center justify-between" aria-label="Main navigation">

      <!-- Logo: white SVG inverted to black in light mode -->
      <a href="/" aria-label="Fylo home page">
        <img
          src="/images/logo.svg"
          alt="Fylo"
          class="h-8 md:h-10 invert dark:invert-0"
        />
      </a>

      <!-- Right side: nav links + toggle -->
      <div class="flex items-center gap-8 md:gap-12">
        <ul class="flex items-center gap-6 md:gap-10 list-none m-0 p-0">
          <li><a href="#features"     class="nav-link">Features</a></li>
          <li><a href="#faq"          class="nav-link">FAQs</a></li>
          <li><a href="#testimonials" class="nav-link">Testimonials</a></li>
        </ul>

        <!-- Dark / light toggle -->
        <button
          @click="$emit('toggle-dark')"
          :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
          :aria-pressed="isDark"
          class="p-2 rounded-full transition-colors
                 hover:bg-gray-100 dark:hover:bg-white/10
                 focus:outline-none focus:ring-2 focus:ring-[#65e2d9]"
        >
          <!-- Moon (show in light mode) -->
          <svg v-if="!isDark" xmlns="http://www.w3.org/2000/svg"
               class="w-5 h-5 text-gray-700" fill="none"
               viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round"
                  d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/>
          </svg>
          <!-- Sun (show in dark mode) -->
          <svg v-else xmlns="http://www.w3.org/2000/svg"
               class="w-5 h-5 text-yellow-300" fill="none"
               viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round"
                  d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/>
          </svg>
        </button>
      </div>
    </nav>
  </header>
</template>
