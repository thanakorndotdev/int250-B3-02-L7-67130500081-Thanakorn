<script setup>
import { ref } from 'vue'

const email     = ref('')
const submitted = ref(false)
const error     = ref('')

function handleSubmit() {
  if (!email.value.trim()) {
    error.value = 'Please enter your email address.'
    return
  }
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    error.value = 'Please enter a valid email address.'
    return
  }
  error.value  = ''
  submitted.value = true
}
</script>

<template>
  <section
    class="bg-gray-100 dark:bg-[#181f2a] py-24 px-6"
    aria-labelledby="cta-heading"
  >
    <!-- Centered card -->
    <div class="max-w-2xl mx-auto bg-white dark:bg-[#1c2431]
                rounded-2xl shadow-2xl px-8 py-12 md:px-14 md:py-14 text-center">

      <h2 id="cta-heading" class="section-heading mb-4">
        Get early access today
      </h2>
      <p class="section-body mb-8 max-w-md mx-auto">
        It only takes a minute to sign up and our free starter tier is completely free. If you have any questions, our support team would be happy to help you.
      </p>

      <!-- Success state -->
      <p v-if="submitted"
         class="text-[#65e2d9] font-semibold text-lg"
         role="status" aria-live="polite">
        Thank you! We'll be in touch soon. 🎉
      </p>

      <!-- Form -->
      <form v-else @submit.prevent="handleSubmit"
            class="flex flex-col md:flex-row gap-4"
            novalidate aria-label="Early access sign-up form">

        <div class="flex-1 text-left">
          <label for="cta-email" class="sr-only">Email address</label>
          <input
            id="cta-email"
            v-model="email"
            type="email"
            placeholder="email@example.com"
            class="w-full px-6 py-3 rounded-full border text-sm
                   border-gray-300 dark:border-gray-600
                   bg-white
                   text-gray-900 dark:text-white placeholder-gray-400
                   focus:outline-none focus:ring-2 focus:ring-[#65e2d9]"
            :aria-invalid="!!error"
            :aria-describedby="error ? 'cta-email-error' : undefined"
          />
          <p v-if="error" id="cta-email-error"
             class="text-red-500 text-xs mt-2 ml-4" role="alert">
            {{ error }}
          </p>
        </div>

        <button type="submit" class="btn-primary whitespace-nowrap">
          Get Started for Free
        </button>
      </form>
    </div>
  </section>
</template>
