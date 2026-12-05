<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${b.value?.title || 'Beauty Salon'} | ${b.value?.category || 'Beauty Services'} in ${b.value?.complete_address?.city || 'Islamabad'}`
})

useSeoMeta({
  title: `${b.value?.title || 'Beauty Salon'} | ${b.value?.category || 'Beauty Services'} in ${b.value?.complete_address?.city || 'Islamabad'}`,
  description: `Professional beauty salon and parlour in ${b.value?.complete_address?.borough || b.value?.complete_address?.city || 'Islamabad'}. Offering hair, skin, and makeup services with a ${b.value?.review_rating || '4.9'} star rating.`,
  ogTitle: b.value?.title || 'Beauty Salon',
  ogDescription: `Visit ${b.value?.title || 'our salon'} for professional beauty treatments and makeovers. Highly rated salon in Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail,
    address: `${b.value?.complete_address?.street}, ${b.value?.complete_address?.city}`,
    telephone: b.value?.phone,
    geo: { latitude: b.value?.latitude, longitude: b.value?.longitude },
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

// Helpers
const cleanString = (v: unknown) => (typeof v === 'string' ? v.trim() : '')
const isMenu = computed(() => b.value?.category === 'Beauty salon')
const isMobileMenuOpen = ref(false)

// State
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submit = () => {
  if (form.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@noorsalon.example'}?subject=${encodeURIComponent(`Enquiry from ${form.name}`)}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #db2777; --brand-dark: #be185d; --brand-soft: #fce7f3; --brand-ink: #831843;">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#hero" class="font-bold text-lg text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact">Contact</a>
        </div>
        <UButton to="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Book Now</UButton>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden absolute w-full bg-white border-b p-4 space-y-4">
      <a href="#about" @click="isMobileMenuOpen = false" class="block">About</a>
      <a href="#services" @click="isMobileMenuOpen = false" class="block">Services</a>
      <a href="#reviews" @click="isMobileMenuOpen = false" class="block">Reviews</a>
      <a href="#contact" @click="isMobileMenuOpen = false" class="block">Contact</a>
    </div>

    <main>
      <!-- Hero -->
      <section id="hero" class="max-w-7xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div class="space-y-6">
          <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink)">{{ b?.category }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold text-pretty tracking-tight">{{ b?.title }}</h1>
          <p class="text-lg text-gray-600 text-balance">Professional beauty services in Islamabad. Providing expert hair, skin, and makeup artistry.</p>
          <div class="flex gap-4">
            <UButton to="https://wa.me/+923409449860" target="_blank" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-3 text-base">Book on WhatsApp</UButton>
            <UButton to="#contact" variant="outline" class="border-(--brand) text-(--brand-ink)">Send Enquiry</UButton>
          </div>
          <div class="flex items-center gap-2">
            <UIcon name="i-lucide-star" class="text-yellow-400 size-5" />
            <span class="font-bold">{{ b?.review_rating }}</span>
            <span class="text-gray-500">from {{ b?.review_count }} reviews</span>
          </div>
        </div>
        <div class="aspect-[4/3] rounded-2xl overflow-hidden bg-gray-100 shadow-xl">
          <img :src="b?.thumbnail" alt="Salon Preview" class="w-full h-full object-cover" loading="eager" fetchpriority="high" />
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="max-w-7xl mx-auto px-4 py-16">
        <h2 class="text-3xl font-bold mb-12">Our Services</h2>
        <div class="grid sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div v-for="cat in b?.categories?.slice(0, 6)" :key="cat" class="p-6 rounded-xl bg-(--brand-soft) border border-pink-100 space-y-2">
            <UIcon name="i-lucide-sparkles" class="text-(--brand-ink) size-6" />
            <h3 class="font-bold text-lg">{{ cat }}</h3>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="max-w-7xl mx-auto px-4 py-16">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="rev in b?.user_reviews?.slice(0, 4)" :key="rev.review_id" class="p-6 rounded-2xl border bg-gray-50 space-y-4">
            <div class="flex items-center gap-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <p class="font-bold">{{ rev.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'fill-current' : 'text-gray-300'" />
                </div>
              </div>
            </div>
            <p class="text-gray-700 italic text-pretty">"{{ rev.Description }}"</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-16">
        <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
              <p>{{ b?.phone }}</p>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              <p>{{ b?.address }}</p>
            </div>
            <div class="rounded-xl overflow-hidden h-64 bg-gray-100">
              <iframe 
                :src="`https://www.google.com/maps/embed/v1/place?key=AIzaSy...&q=${encodeURIComponent(b?.address || '')}`" 
                class="w-full h-full" loading="lazy" />
            </div>
          </div>
          <form @submit.prevent="submit" class="p-8 rounded-2xl border border-gray-100 shadow-sm space-y-4 bg-white">
            <input v-model="form.website" type="text" tabindex="-1" aria-hidden="true" class="hidden" autocomplete="off" />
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
              <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md" />
            </div>
            <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white font-bold py-3 rounded-md hover:bg-(--brand-dark)">
              {{ status === 'sending' ? 'Opening email...' : 'Send Message' }}
            </button>
            <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-50 border-t border-gray-100 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center space-y-4">
        <p class="font-bold text-(--brand-ink)">{{ b?.title }}</p>
        <p class="text-sm text-gray-500">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-(--brand-ink)">Book</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
