<template>
  <section
    class="bg-white dark:bg-[#1c2431] py-24 px-6"
    aria-labelledby="productive-heading"
  >
    <div class="max-w-5xl mx-auto flex flex-col md:flex-row items-center gap-12 md:gap-16">

      <!-- Illustration -->
      <div class="flex-1 w-full flex justify-center">
        <img
          src="/images/brainstorming_.png"
          alt="Two people brainstorming and collaborating on a whiteboard"
          class="w-full max-w-sm md:max-w-md drop-shadow-md"
        />
      </div>

      <!-- Text -->
      <div class="flex-1">
        <h2
          id="productive-heading"
          class="text-2xl md:text-3xl lg:text-4xl font-bold text-gray-900 dark:text-white mb-6 leading-snug"
        >
          Stay productive,<br>wherever you are
        </h2>

        <p class="section-body mb-4">
          Never let location be an issue when accessing your files. Fylo has you covered for all of your file storage needs.
        </p>
        <p class="section-body mb-8">
          Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.
        </p>

        <!-- CTA link with underline + arrow icon -->
        <a
          href="#"
          class="inline-flex items-center gap-2 text-[#65e2d9] border-b border-[#65e2d9] pb-0.5
                 hover:text-[#8de8e0] hover:border-[#8de8e0] transition-colors text-sm"
          aria-label="See how Fylo works — learn more about features"
        >
          See how Fylo works
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24"
               fill="none" stroke="currentColor" stroke-width="2"
               stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10"/>
            <polyline points="12 16 16 12 12 8"/>
            <line x1="8" y1="12" x2="16" y2="12"/>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>
