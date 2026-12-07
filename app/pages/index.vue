<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Clinic'} | Medical & Dental Consultancy in Karachi`
})

useSeoMeta({
  title: `${b.value?.title || 'Clinic'} | Medical & Dental Consultancy in Karachi`,
  description: 'Providing expert medical and dental consultancy services in Karachi. Trusted by our community with professional care and consultation.',
  ogTitle: `${b.value?.title || 'Clinic'}`,
  ogDescription: 'Providing expert medical and dental consultancy services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Clinic'}`,
  twitterDescription: 'Providing expert medical and dental consultancy services in Karachi.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || '',
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || ''
  })
])

// Helpers
function clean(val: unknown) { return typeof val === 'string' ? val.trim() : '' }
const isMenuOpen = ref(false)

const reviews = computed(() => (Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []).filter(r => r.Description))
const today = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) {
    status.value = 'error'
    return
  }
  const body = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@aliclinic.com'}?subject=${encodeURIComponent('Enquiry via Website')}&body=${encodeURIComponent(body)}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #064e3b;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-lg text-(--brand-ink)">{{ b?.title }}</span>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about">About</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact">Contact</a>
        </div>
        <UButton to="tel:+923353200485" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">Call Now</UButton>
      </nav>
    </header>

    <main id="skip">
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl sm:text-5xl font-extrabold mb-6 text-(--brand-ink)">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Expert medical and dental consultancy services in the heart of Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" class="px-6 py-3 bg-(--brand) text-white rounded-md">Get in Touch</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
          <p class="text-lg leading-relaxed text-gray-700">Providing professional medical and dental care. Our consultancy focuses on patient health and personalized attention. We accept MasterCard and Visa for your convenience.</p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4">
        <div class="max-w-5xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="r in reviews.slice(0, 4)" :key="r.review_id" class="p-6 bg-white border border-gray-100 rounded-xl shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="r.ProfilePicture" :alt="r.Name" />
                <div>
                  <p class="font-semibold text-sm">{{ r.Name }}</p>
                  <p class="text-yellow-500 text-xs">{{ '★'.repeat(r.Rating) }}</p>
                </div>
              </div>
              <p class="text-gray-600 text-sm line-clamp-3">{{ r.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 bg-gray-50">
        <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street }}, Karachi</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="space-y-4 bg-white p-8 rounded-xl border border-gray-100">
            <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" v-model="form.website">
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
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md" rows="4"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md hover:bg-(--brand-dark)">Send Enquiry</button>
            <p v-if="status === 'success'" class="text-sm text-green-700">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+923353200485" class="flex-1 justify-center py-4 bg-(--brand) text-white rounded-none">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center py-4 bg-gray-100 text-gray-900 rounded-none">Message</UButton>
    </div>
  </div>
</template>

<style>
body { margin: 0; font-family: sans-serif; }
</style>
