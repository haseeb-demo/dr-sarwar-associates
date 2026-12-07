<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

// SEO
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care services provided by ${b.value?.title || 'Dr. Sarwar & Associates'} in Karachi. Quality oral health solutions in DHA Phase 5.`,
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: 'Expert dental care in DHA Phase 5, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

// State
const isMobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })

// Contact Form
function handleContactSubmit() {
  if (contactForm.value.website) return // Honeypot
  
  const { name, email, phone, message } = contactForm.value
  if (!name || !email || !message) return

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + name + ' via website')}&body=${encodeURIComponent('Name: ' + name + '\nEmail: ' + email + '\nPhone: ' + (phone || 'N/A') + '\n\nMessage:\n' + message)}`
  window.location.href = mailtoUrl
}
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-gray-900 bg-white" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-lg text-(--brand-ink)">{{ b?.title }}</div>
        
        <nav class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </nav>
        
        <UButton :to="`tel:${b?.phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </div>
    </header>

    <main id="main" class="flex-grow">
      <!-- Hero -->
      <section class="py-20 px-4 sm:px-6 text-center">
        <h1 class="text-4xl sm:text-5xl font-extrabold mb-6">{{ b?.title }}</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional dental care and oral health solutions in DHA Phase 5, Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand-ink)">{{ b?.review_rating || '4.5' }}</div>
            <div class="text-sm text-gray-600">Rating ({{ b?.review_count || 0 }}+ reviews)</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand-ink)">{{ b?.category }}</div>
            <div class="text-sm text-gray-600">Specialization</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand-ink)">{{ b?.complete_address?.city }}</div>
            <div class="text-sm text-gray-600">Location</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand-ink)">Verified</div>
            <div class="text-sm text-gray-600">Dental Clinic</div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 px-4 sm:px-6 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-12 text-center">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="text-xl font-semibold mb-4">Get in touch</h3>
            <p class="mb-6 text-gray-600">Have questions? Reach out to our team or book your appointment via phone.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.address }}</p>
            </div>
          </div>

          <form @submit.prevent="handleContactSubmit" class="bg-white p-6 border rounded-xl shadow-sm">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border rounded" placeholder="Your name" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded" placeholder="your@email.com" />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border rounded" rows="4"></textarea>
            </div>
            <input type="text" v-model="contactForm.website" class="hidden" tabindex="-1" aria-hidden="true" />
            <UButton type="submit" class="w-full bg-(--brand)">Send Enquiry</UButton>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-50 py-10 border-t">
      <div class="max-w-7xl mx-auto px-4 text-center text-sm text-gray-500">
        &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-2 flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" class="flex-1 bg-(--brand-soft) text-(--brand-ink)">Directions</UButton>
    </div>
  </div>
</template>
