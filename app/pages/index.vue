<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & OG
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Dental Clinic'} | Medical clinic in Karachi`
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Medical clinic in Karachi`,
  description: `Professional dental services at ${b.value?.title || 'our clinic'} in Phase 7, Karachi. Book your appointment today.`,
  ogTitle: b.value?.title || 'NIOD Dental',
  ogDescription: 'Providing expert dental care and oral health solutions in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => b.value?.title || 'NIOD Dental')
const address = computed(() => b.value?.address || 'Phase 7, DHA, Karachi')
const phone = computed(() => b.value?.phone || '')

// Contact Form State
const isMobileMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@niod.dental'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #077894; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="font-bold text-lg text-(--brand-ink)">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <UButton :to="`tel:${phone.replace(/\s/g, '')}`" label="Call Now" color="cyan" variant="solid" />
      </nav>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge color="cyan" variant="subtle" class="mb-4">Medical Clinic</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-slate-950">{{ businessName }}</h1>
          <p class="text-lg text-slate-600 mb-8 max-w-lg">Expert dental solutions and comprehensive oral care in the heart of Karachi. Dedicated to your healthy smile.</p>
          <div class="flex gap-4">
            <UButton to="#contact" label="Book Appointment" size="lg" />
            <UButton to="#contact" label="Get Directions" variant="outline" size="lg" />
          </div>
        </div>
        <div class="h-64 md:h-96 rounded-2xl bg-slate-100 overflow-hidden shadow-xl">
          <img v-if="b?.thumbnail" :src="b.thumbnail" class="w-full h-full object-cover" alt="Clinic interior" referrerpolicy="no-referrer" />
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || '4.0' }}</div>
            <div class="text-sm text-slate-600">Average Rating</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || '8' }}</div>
            <div class="text-sm text-slate-600">Google Reviews</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">Open</div>
            <div class="text-sm text-slate-600">10AM - 7PM</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">DHA</div>
            <div class="text-sm text-slate-600">Phase 7, Karachi</div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-slate-600 mb-8">Schedule your visit or send us an enquiry. We're here to help you achieve a healthier smile.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ phone }}</p>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm">
            <div class="space-y-4">
              <input v-model="form.website" type="text" tabindex="-1" class="hidden" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32"></textarea>
              </div>
              <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
              <UButton type="submit" label="Send via Email" block />
              <p v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-12 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
