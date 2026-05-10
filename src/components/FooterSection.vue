<template>
  <!-- Footer always dark navy regardless of mode -->
  <footer class="bg-[#0b1524] text-gray-300 pt-16 pb-10 px-6">
    <div class="max-w-5xl mx-auto">

      <!-- Logo (white — always visible on dark footer) -->
      <div class="mb-10">
        <img src="/images/logo.svg" alt="Fylo" class="h-10" />
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-10 mb-10">

        <!-- Contact -->
        <address class="not-italic text-sm space-y-4 sm:col-span-2 md:col-span-1">
          <div class="flex items-start gap-3">
            <img src="/images/icon-phone.svg" alt="" aria-hidden="true"
                 class="w-4 h-4 flex-shrink-0 mt-0.5" />
            <span>+1-543-123-4567</span>
          </div>
          <div class="flex items-start gap-3">
            <img src="/images/icon-email.svg" alt="" aria-hidden="true"
                 class="w-4 h-4 flex-shrink-0 mt-1" />
            <a href="mailto:example@fylo.com" class="footer-link">example@fylo.com</a>
          </div>
        </address>

        <!-- Site links col 1 -->
        <nav aria-label="Footer site links">
          <ul class="space-y-3 text-sm list-none p-0 m-0">
            <li><a href="#" class="footer-link">Home</a></li>
            <li><a href="#" class="footer-link">About</a></li>
            <li><a href="#" class="footer-link">Jobs</a></li>
            <li><a href="#" class="footer-link">Press</a></li>
            <li><a href="#" class="footer-link">Blog</a></li>
          </ul>
        </nav>

        <!-- Site links col 2 -->
        <nav aria-label="Footer company links">
          <ul class="space-y-3 text-sm list-none p-0 m-0">
            <li><a href="#" class="footer-link">Contact Us</a></li>
            <li><a href="#" class="footer-link">Terms</a></li>
            <li><a href="#" class="footer-link">Privacy</a></li>
          </ul>
        </nav>

        <!-- Social icons -->
        <div class="flex items-start gap-3">
          <a href="#" aria-label="Fylo on Facebook"
             class="w-9 h-9 rounded-full border border-gray-600 flex items-center justify-center
                    hover:border-[#65e2d9] hover:text-[#65e2d9] transition-colors">
            <img src="/images/icon-facebook.svg" alt="" aria-hidden="true" class="w-4 h-4" />
          </a>
          <a href="#" aria-label="Fylo on Twitter"
             class="w-9 h-9 rounded-full border border-gray-600 flex items-center justify-center
                    hover:border-[#65e2d9] hover:text-[#65e2d9] transition-colors">
            <img src="/images/icon-twitter.svg" alt="" aria-hidden="true" class="w-4 h-4" />
          </a>
          <a href="#" aria-label="Fylo on Instagram"
             class="w-9 h-9 rounded-full border border-gray-600 flex items-center justify-center
                    hover:border-[#65e2d9] hover:text-[#65e2d9] transition-colors">
            <img src="/images/icon-instagram.svg" alt="" aria-hidden="true" class="w-4 h-4" />
          </a>
        </div>

      </div>

      <p class="text-center text-gray-600 text-xs mt-4">
        &copy; 2026 Fylo. All rights reserved.
      </p>
    </div>
  </footer>
</template>
