<script setup>
// Testimonial data array — rendered with v-for
const testimonials = [
  {
    id: 1,
    text: 'Fylo has improved our team productivity by an order of magnitudes. Since making the switch our team has become a well-oiled collaboration machine.',
    name: 'Satish Patel',
    title: 'Founder & CEO, Huddle',
    avatar: '/images/profile-1.jpg'
  },
  {
    id: 2,
    text: 'Fylo has improved our team productivity by an order of magnitudes. Since making the switch our team has become a well-oiled collaboration machine.',
    name: 'Bruce McKenzie',
    title: 'Founder & CEO, Huddle',
    avatar: '/images/profile-2.jpg'
  },
  {
    id: 3,
    text: 'Fylo has improved our team productivity by an order of magnitudes. Since making the switch our team has become a well-oiled collaboration machine.',
    name: 'Iva Boyd',
    title: 'Founder & CEO, Huddle',
    avatar: '/images/profile-3.jpg'
  }
]
</script>

<template>
  <section
    id="testimonials"
    class="bg-white dark:bg-[#1c2431] py-24 px-6"
    aria-labelledby="testimonials-heading"
  >
    <h2 id="testimonials-heading" class="sr-only">Testimonials</h2>

    <div class="max-w-5xl mx-auto relative">
      <!-- Decorative quotation mark image -->
      <img
        src="/images/bg-quotes.png"
        alt=""
        aria-hidden="true"
        class="absolute -top-6 left-0 w-10 md:w-12 select-none"
      />

      <!-- Three testimonial cards rendered via v-for -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pt-10">
        <article
          v-for="testimonial in testimonials"
          :key="testimonial.id"
          class="testimonial-card"
        >
          <p class="section-body mb-6 text-sm leading-7">
            {{ testimonial.text }}
          </p>

          <div class="flex items-center gap-3">
            <img
              :src="testimonial.avatar"
              :alt="`Profile photo of ${testimonial.name}`"
              class="w-10 h-10 rounded-full object-cover ring-2 ring-[#65e2d9]"
            />
            <div>
              <p class="font-bold text-gray-900 dark:text-white text-sm">{{ testimonial.name }}</p>
              <p class="text-gray-500 dark:text-gray-400 text-xs mt-0.5">{{ testimonial.title }}</p>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
