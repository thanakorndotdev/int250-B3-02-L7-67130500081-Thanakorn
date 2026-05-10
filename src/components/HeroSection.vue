<template>
  <!-- Hero: white in light, dark navy in dark with curvy wave bottom -->
  <section
    class="relative bg-white dark:bg-[#1c2431] overflow-hidden text-center"
    aria-labelledby="hero-heading"
  >
    <!-- Background wave (only in dark mode) -->
    <div class="absolute bottom-0 left-0 right-0 z-0 pointer-events-none dark:block hidden">
      <img src="/images/bg-curvy-desktop.svg" alt=""
           aria-hidden="true" class="hidden md:block w-full" />
      <img src="/images/bg-curvy-mobile.svg"  alt=""
           aria-hidden="true" class="md:hidden w-full" />
    </div>

    <!-- Light-mode soft wave -->
    <div class="absolute bottom-0 left-0 right-0 z-0 pointer-events-none dark:hidden">
      <svg viewBox="0 0 1440 90" xmlns="http://www.w3.org/2000/svg"
           preserveAspectRatio="none" class="w-full" aria-hidden="true">
        <path d="M0,60 C480,110 960,10 1440,60 L1440,90 L0,90 Z" fill="#f3f4f6"/>
      </svg>
    </div>

    <!-- Content -->
    <div class="relative z-10 max-w-3xl mx-auto px-6 pt-12 pb-32">
      <!-- Hero illustration -->
      <img
        src="/images/files_and_folder.png"
        alt="Person organising files and folders using Fylo cloud storage"
        class="mx-auto mb-10 w-full max-w-md md:max-w-lg drop-shadow-md"
      />

      <h1
        id="hero-heading"
        class="text-3xl md:text-4xl lg:text-5xl font-bold text-gray-900 dark:text-white mb-5 leading-tight"
      >
        All your files in one secure location,<br class="hidden md:block">
        accessible anywhere.
      </h1>

      <p class="section-body max-w-md mx-auto mb-8">
        Fylo stores all your most important files in one secure location. Access them wherever you need, share and collaborate with friends, family, and co-workers.
      </p>

      <a href="#" class="btn-primary" role="button">Get Started</a>
    </div>
  </section>
</template>
