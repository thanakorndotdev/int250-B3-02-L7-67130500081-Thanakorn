<script setup>
// Feature data array — drives v-for rendering below
const features = [
  {
    id: 1,
    image: '/images/mobile_phone.png',
    alt: 'Illustration of a mobile phone with notifications',
    title: 'Access your files from anywhere',
    description:
      'The ability to use a smartphone, tablet, or computer to access your account means your files follow you everywhere.'
  },
  {
    id: 2,
    image: '/images/authentication_two_color.png',
    alt: 'Illustration of a computer with a lock and security badge',
    title: 'Security you can trust',
    description:
      '2-factor authentication and user-controlled encryption are just a couple of the security features we allow to help secure your files.'
  },
  {
    id: 3,
    image: '/images/online_presentation.png',
    alt: 'Illustration of people collaborating on an online presentation',
    title: 'Real-time collaboration',
    description:
      'Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.'
  },
  {
    id: 4,
    image: '/images/user_group_two_color.png',
    alt: 'Illustration of users messaging on a mobile app',
    title: 'Any file, anywhere',
    description:
      'Upload any type of file. No matter the size and access it from any device at any time.'
  }
]
</script>

<template>
  <section
    id="features"
    class="bg-gray-100 dark:bg-[#181f2a] py-24 px-6"
    aria-labelledby="features-heading"
  >
    <h2 id="features-heading" class="sr-only">Features</h2>

    <div class="max-w-4xl mx-auto grid grid-cols-1 sm:grid-cols-2 gap-16 md:gap-20">
      <article
        v-for="feature in features"
        :key="feature.id"
        class="feature-card"
      >
        <!-- Illustration -->
        <div class="w-full flex items-center justify-center mb-6 h-44">
          <img
            :src="feature.image"
            :alt="feature.alt"
            class="max-h-full max-w-[220px] object-contain drop-shadow-sm"
          />
        </div>

        <!-- Text -->
        <h3 class="text-lg font-bold text-gray-900 dark:text-white mb-3">
          {{ feature.title }}
        </h3>
        <p class="section-body max-w-xs">
          {{ feature.description }}
        </p>
      </article>
    </div>
  </section>
</template>
