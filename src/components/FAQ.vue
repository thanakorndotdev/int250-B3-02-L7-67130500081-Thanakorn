<script setup>
import { ref } from 'vue'

// FAQ data array — drives v-for below
const faqs = [
  {
    id: 1,
    question: 'What is Fylo?',
    answer:
      'Fylo is a cloud storage service that secures all your most important files in one place. Access them whenever you need, share and collaborate with friends, family, and co-workers. Our mission is to make file storage simple, accessible, and secure for everyone.'
  },
  {
    id: 2,
    question: 'How can I request a new feature?',
    answer:
      "We're always looking to improve Fylo based on user feedback. You can submit feature requests through our user portal or contact our support team directly. We review all requests and prioritize based on community interest and feasibility."
  },
  {
    id: 3,
    question: 'Is Fylo a mobile app?',
    answer:
      'Yes! Fylo is available as a native app on both iOS and Android platforms. You can download it from the Apple App Store or Google Play Store. Our mobile app provides full access to all your files and features, optimized for touch interfaces.'
  },
  {
    id: 4,
    question: 'What about other Chromium browsers?',
    answer:
      'Fylo works seamlessly with all modern browsers including Google Chrome, Mozilla Firefox, Safari, Microsoft Edge, and all other Chromium-based browsers. We test across all major platforms to ensure a consistent and reliable experience.'
  }
]

const openId = ref(null)

function toggle(id) {
  openId.value = openId.value === id ? null : id
}
</script>

<template>
  <section
    id="faq"
    class="bg-gray-100 dark:bg-[#181f2a] py-24 px-6"
    aria-labelledby="faq-heading"
  >
    <div class="max-w-2xl mx-auto">

      <h2 id="faq-heading" class="section-heading text-center mb-3">
        Frequently Asked Questions
      </h2>
      <p class="section-body text-center mb-12 max-w-lg mx-auto">
        Here are some of our FAQs. If you have any other questions you'd like answered please feel free to email us.
      </p>

      <!-- FAQ list — rendered from data array using v-for -->
      <div>
        <div
          v-for="faq in faqs"
          :key="faq.id"
          class="faq-item"
        >
          <!-- Toggle button -->
          <button
            :id="`faq-btn-${faq.id}`"
            class="w-full flex items-center justify-between text-left font-semibold
                   text-gray-800 dark:text-white text-sm md:text-base
                   hover:text-[#65e2d9] dark:hover:text-[#65e2d9] transition-colors
                   focus:outline-none focus:ring-2 focus:ring-[#65e2d9] focus:ring-offset-2"
            @click="toggle(faq.id)"
            :aria-expanded="openId === faq.id"
            :aria-controls="`faq-answer-${faq.id}`"
          >
            {{ faq.question }}
            <!-- Chevron rotates when open -->
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="w-4 h-4 flex-shrink-0 transition-transform duration-300 text-[#65e2d9]"
              :class="{ 'rotate-180': openId === faq.id }"
              fill="none" viewBox="0 0 24 24"
              stroke="currentColor" stroke-width="2.5"
              aria-hidden="true"
            >
              <polyline points="6 9 12 15 18 9"/>
            </svg>
          </button>

          <!-- Answer panel -->
          <div
            :id="`faq-answer-${faq.id}`"
            v-show="openId === faq.id"
            role="region"
            :aria-labelledby="`faq-btn-${faq.id}`"
            class="mt-4 section-body pr-6"
          >
            {{ faq.answer }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
