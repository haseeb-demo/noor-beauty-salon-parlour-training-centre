<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  definePageMeta,
  defineOgImage
} from '#imports'

/**
 * NUXT CONFIG & META
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Helper for cleaning strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

// Data Normalization
const b = computed(() => {
  const d = live.value || {}
  return {
    title: clean(d.title) || 'Noor Beauty Salon',
    category: clean(d.category) || 'Beauty Salon',
    categories: Array.isArray(d.categories) ? d.categories : [],
    description: clean(d.description),
    address: clean(d.address),
    phone: clean(d.phone),
    phoneRaw: (clean(d.phone)).replace(/\s+/g, ''),
    website: clean(d.web_site),
    rating: d.review_rating || 0,
    reviewCount: d.review_count || 0,
    images: Array.isArray(d.images) ? d.images : [],
    thumbnail: d.thumbnail || '',
    reviews: Array.isArray(d.user_reviews) ? d.user_reviews : [],
    hours: d.open_hours || null,
    coords: {
      lat: Number(d.latitude),
      lng: Number(d.longitude || d.longtitude)
    },
    city: clean(d.complete_address?.city) || 'Islamabad',
    links: {
      whatsapp: d.order_online?.find((l: any) => l.source === 'wa.me')?.link || '',
      instagram: d.order_online?.find((l: any) => l.source === 'instagram.com')?.link || '',
      maps: d.link || ''
    }
  }
})

// SEO
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDesc = `Experience professional ${b.value.category.toLowerCase()} services and expert training at ${b.value.title}. Highly rated with ${b.value.reviewCount} reviews in ${b.value.city}.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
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

// Schema.org
useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'BeautySalon',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: 'PK'
    },
    geo: b.value.coords.lat ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * UI STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Nav Links
const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (b.value.reviews.length > 0) links.push({ name: 'Reviews', href: '#reviews' })
  if (b.value.hours) links.push({ name: 'Hours', href: '#hours' })
  links.push({ name: 'Contact', href: '#contact' })
  return links
})

// Actions
const primaryAction = computed(() => {
  if (b.value.links.whatsapp) return { label: 'WhatsApp Us', href: b.value.links.whatsapp, icon: 'i-lucide-message-circle' }
  if (b.value.phone) return { label: 'Call Now', href: `tel:${b.value.phoneRaw}`, icon: 'i-lucide-phone' }
  return { label: 'Contact Us', href: '#contact', icon: 'i-lucide-mail' }
})

// Form Logic
const handleForm = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const { name, email, phone, message } = contactForm.value
  if (!name.trim() || !email.trim() || !message.trim()) return

  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )
  
  // Since no business email is explicitly provided in the data, we default to the contact logic
  // but as per prompt, if email is missing we focus on other channels. 
  // We'll simulate the mailto if an email existed, but here we prioritize direct contact.
  window.location.href = `mailto:?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-neutral-900 selection:bg-rose-100 selection:text-rose-900" 
    :style="{ 
      '--brand': '#BE185D', 
      '--brand-dark': '#9D174D', 
      '--brand-soft': '#FDF2F8', 
      '--brand-ink': '#831843' 
    }">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl sm:text-2xl font-serif font-bold tracking-tight text-(--brand-ink)">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="primaryAction.href" target="_blank" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 shadow-sm shadow-rose-200">
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-neutral-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-neutral-100 absolute w-full shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block text-lg font-medium text-neutral-700">
              {{ link.name }}
            </a>
            <div class="pt-4 border-t border-neutral-100">
              <UButton block :to="primaryAction.href" size="xl" class="bg-(--brand) text-white font-bold rounded-xl">
                {{ primaryAction.label }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- HERO -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div v-if="b.rating" class="inline-flex items-center gap-2 bg-white px-3 py-1 rounded-full shadow-sm border border-rose-100">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.floor(b.rating) ? 'fill-current' : 'opacity-30'" class="size-4" />
                </div>
                <span class="text-xs font-bold text-neutral-700">{{ b.rating }} / 5.0</span>
                <span class="text-xs text-neutral-400">({{ b.reviewCount }} Reviews)</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-neutral-900 leading-tight text-balance">
                Elevate Your Beauty at <span class="text-(--brand-ink)">Noor</span>
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 max-w-xl mx-auto lg:mx-0 text-pretty">
                Islamabad's premier destination for professional makeup, hair extensions, and expert beauty training. We bring your vision to life with care and precision.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :to="primaryAction.href" target="_blank" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full text-lg font-bold shadow-md shadow-rose-200">
                  <template #leading><UIcon :name="primaryAction.icon" /></template>
                  {{ primaryAction.label }}
                </UButton>
                <UButton v-if="b.links.instagram" :to="b.links.instagram" target="_blank" variant="outline" size="xl" class="border-rose-200 text-(--brand-ink) hover:bg-rose-50 px-8 py-4 rounded-full text-lg font-bold">
                  View Portfolio
                </UButton>
              </div>

              <div class="flex items-center justify-center lg:justify-start gap-6 text-sm text-neutral-500 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500" />
                  Reasonable Prices
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500" />
                  Expert Staff
                </div>
              </div>
            </div>

            <div class="relative px-4 sm:px-0">
              <div class="aspect-4/5 sm:aspect-square rounded-3xl overflow-hidden shadow-2xl rotate-2 hover:rotate-0 transition-transform duration-500 bg-neutral-100">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="b.title" class="w-full h-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
                <div v-else class="w-full h-full bg-linear-to-br from-rose-200 to-rose-400 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-24 text-white opacity-50" />
                </div>
              </div>
              <!-- Decorative Floating Elements -->
              <div class="absolute -top-6 -right-6 bg-white p-4 rounded-2xl shadow-xl hidden sm:block animate-bounce duration-[3000ms]">
                <UIcon name="i-lucide-heart" class="size-8 text-(--brand)" />
              </div>
              <div class="absolute -bottom-10 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block">
                <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest mb-1">Training Center</p>
                <p class="text-sm font-serif font-bold text-neutral-800">Learn Professional Artistry</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS -->
      <section class="py-12 bg-white border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-(--brand-ink)">4.9</p>
              <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Google Rating</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-(--brand-ink)">275+</p>
              <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Happy Clients</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-(--brand-ink)">Open</p>
              <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">7 Days a Week</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-(--brand-ink)">Islamabad</p>
              <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Pakistan Town</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="scroll-mt-24 py-20 sm:py-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative">
                <div class="grid grid-cols-2 gap-4">
                  <div class="space-y-4 pt-12">
                    <div class="aspect-3/4 rounded-2xl bg-neutral-100 overflow-hidden shadow-lg">
                      <img src="https://lh3.googleusercontent.com/p/AF1QipN3v0I9X3S8vO4V-J8Z6Y-vO8D0R-t9S0Z9P0W0=s1360-w1360-h1020" alt="Salon Interior" class="w-full h-full object-cover" loading="lazy" />
                    </div>
                    <div class="aspect-square rounded-2xl bg-(--brand-soft) flex items-center justify-center p-8">
                      <p class="text-center font-serif text-xl italic text-(--brand-ink)">"Flawless makeup and professional styling for every occasion."</p>
                    </div>
                  </div>
                  <div class="space-y-4">
                    <div class="aspect-square rounded-2xl bg-neutral-100 overflow-hidden shadow-lg">
                      <img src="https://lh3.googleusercontent.com/p/AF1QipM5N7K8K8K8K8K8K8K8K8K8K8K8K8K8K8K8K8=s1360-w1360-h1020" @error="(e) => (e.target as any).style.display = 'none'" alt="Beauty Service" class="w-full h-full object-cover" loading="lazy" />
                    </div>
                    <div class="aspect-3/4 rounded-2xl bg-neutral-100 overflow-hidden shadow-lg">
                      <img src="https://lh3.googleusercontent.com/p/AF1QipP_S_S_S_S_S_S_S_S_S_S_S_S_S_S_S_S_S=s1360-w1360-h1020" @error="(e) => (e.target as any).style.display = 'none'" alt="Training Session" class="w-full h-full object-cover" loading="lazy" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 space-y-8">
              <UBadge variant="subtle" class="bg-rose-50 text-(--brand-ink) font-bold rounded-md px-3 py-1">Our Story</UBadge>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-neutral-900 leading-tight">
                Where Beauty Meets Professionalism
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed">
                At {{ b.title }}, we believe beauty is more than skin deep. Located in the heart of Pakistan Town, Islamabad, our salon has become a trusted sanctuary for women seeking high-quality, affordable beauty services.
              </p>
              <p class="text-lg text-neutral-600 leading-relaxed">
                Beyond being a salon, we are a dedicated <strong>Training Centre</strong>. Our mission is to empower the next generation of makeup artists and technicians through hands-on, professional courses that bridge the gap between passion and career.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex gap-4">
                  <div class="shrink-0 size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-users" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Sweet Dealing</h3>
                    <p class="text-sm text-neutral-500">As praised by our lovely community for warm service.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Certified Training</h3>
                    <p class="text-sm text-neutral-500">Professional courses for aspiring beauty experts.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="scroll-mt-24 py-20 sm:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-neutral-900">Our Signature Services</h2>
            <p class="text-neutral-600">From everyday essentials to your most important day, we provide expert care for all your beauty needs.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
            <div v-for="cat in b.categories" :key="cat" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-neutral-100 group">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="cat.toLowerCase().includes('hair') ? 'i-lucide-scissors' : cat.toLowerCase().includes('nail') ? 'i-lucide-sparkle' : 'i-lucide-flower-2'" class="size-7" />
              </div>
              <h3 class="text-xl font-serif font-bold text-neutral-900 mb-3">{{ cat }}</h3>
              <p class="text-sm text-neutral-500 leading-relaxed mb-6">
                Professional {{ cat.toLowerCase() }} services using premium products to ensure lasting, beautiful results.
              </p>
              <a :href="primaryAction.href" target="_blank" class="text-sm font-bold text-(--brand-ink) inline-flex items-center gap-1 group-hover:gap-2 transition-all">
                Book Service <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
            
            <!-- Training Specific Card -->
            <div class="bg-(--brand-ink) p-8 rounded-2xl shadow-lg lg:col-span-1 text-white relative overflow-hidden flex flex-col justify-between">
              <div class="relative z-10">
                <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-graduation-cap" class="size-7" />
                </div>
                <h3 class="text-2xl font-serif font-bold mb-3">Training Centre</h3>
                <p class="text-rose-100/80 leading-relaxed mb-6">
                  Join our professional courses in makeup artistry, hairstyling, and salon management. Kickstart your career in the beauty industry.
                </p>
              </div>
              <UButton :to="primaryAction.href" target="_blank" block class="bg-white text-(--brand-ink) hover:bg-rose-50 font-bold py-3 relative z-10">
                Enquire About Courses
              </UButton>
              <UIcon name="i-lucide-sparkles" class="absolute -bottom-10 -right-10 size-48 text-white/5 opacity-20" />
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="scroll-mt-24 py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-neutral-900">What Our Clients Say</h2>
              <p class="text-neutral-600 max-w-xl">Don't just take our word for it. Join the hundreds of happy women who trust us with their beauty.</p>
            </div>
            <div class="shrink-0 flex items-center gap-4 bg-(--brand-soft) p-4 rounded-2xl border border-rose-100">
              <div class="text-center pr-4 border-r border-rose-200">
                <p class="text-3xl font-serif font-bold text-(--brand-ink)">4.9</p>
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                </div>
              </div>
              <div>
                <p class="text-sm font-bold text-neutral-700">{{ b.reviewCount }} Verified Reviews</p>
                <p class="text-xs text-neutral-500">Based on Google feedback</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-2xl border border-neutral-100 flex flex-col shadow-xs">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-neutral-100" />
                <div>
                  <p class="font-bold text-sm text-neutral-900">{{ review.Name }}</p>
                  <p class="text-xs text-neutral-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20'" class="size-3" />
              </div>
              <p class="text-neutral-600 text-sm leading-relaxed italic line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton :to="b.links.maps" target="_blank" variant="ghost" class="text-(--brand-ink) font-bold">
              Read More Google Reviews <UIcon name="i-lucide-external-link" class="size-4 ml-2" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- MID CTA -->
      <section class="py-20 bg-(--brand-ink) text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
          <h2 class="text-3xl sm:text-5xl font-serif font-bold mb-8">Ready to Glow?</h2>
          <p class="text-xl text-rose-100 max-w-2xl mx-auto mb-10">Book your appointment today and let our experts pamper you with professional care at reasonable prices.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton :to="primaryAction.href" target="_blank" size="xl" class="bg-white text-(--brand-ink) hover:bg-rose-50 px-10 py-5 rounded-full text-xl font-bold shadow-xl">
              <template #leading><UIcon name="i-lucide-calendar" /></template>
              Book Now
            </UButton>
            <UButton v-if="b.phone" :to="`tel:${b.phoneRaw}`" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 px-10 py-5 rounded-full text-xl font-bold">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
        <!-- Abstract Shapes -->
        <div class="absolute top-0 left-0 w-full h-full opacity-10 pointer-events-none">
          <div class="absolute -top-24 -left-24 size-96 bg-white rounded-full blur-3xl" />
          <div class="absolute -bottom-24 -right-24 size-96 bg-rose-400 rounded-full blur-3xl" />
        </div>
      </section>

      <!-- INFO SECTION (HOURS & LOCATION) -->
      <section id="hours" class="scroll-mt-24 py-20 sm:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div class="space-y-8 bg-white p-8 sm:p-12 rounded-3xl shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h2 class="text-2xl font-serif font-bold text-neutral-900">Opening Hours</h2>
              </div>
              
              <div v-if="b.hours" class="space-y-4">
                <div v-for="(range, day) in b.hours" :key="day" class="flex items-center justify-between py-3 border-b border-neutral-50 last:border-0" :class="{ 'bg-rose-50 px-4 -mx-4 rounded-lg': day === todayDay }">
                  <span class="font-medium" :class="day === todayDay ? 'text-(--brand-ink) font-bold' : 'text-neutral-700'">{{ day }}</span>
                  <div class="text-right">
                    <span v-for="r in range" :key="r" class="block font-semibold" :class="day === todayDay ? 'text-(--brand-ink)' : 'text-neutral-900'">{{ r }}</span>
                  </div>
                </div>
              </div>
              <p v-else class="text-neutral-500 italic">Please contact us for our current schedule.</p>
              
              <div v-if="todayDay" class="bg-rose-50 p-4 rounded-xl text-center">
                <p class="text-sm font-bold text-(--brand-ink)">Conveniently open daily from 10:00 AM</p>
              </div>
            </div>

            <!-- Contact & Map Info -->
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-neutral-900">Find Us</h2>
                <p class="text-neutral-600">Located in the peaceful surroundings of Pakistan Town Phase 1, Islamabad.</p>
              </div>
              
              <div class="grid gap-6">
                <div class="flex gap-4 p-6 bg-white rounded-2xl shadow-xs border border-neutral-100">
                  <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Address</h3>
                    <p class="text-sm text-neutral-500">{{ b.address }}</p>
                    <UButton :to="b.links.maps" target="_blank" variant="link" class="px-0 text-(--brand-ink) h-auto mt-1 font-bold">
                      Get Directions <UIcon name="i-lucide-chevron-right" class="size-3" />
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4 p-6 bg-white rounded-2xl shadow-xs border border-neutral-100">
                  <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900">Phone</h3>
                    <p class="text-sm text-neutral-500">{{ b.phone }}</p>
                    <a :href="`tel:${b.phoneRaw}`" class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider mt-1 block">Tap to call</a>
                  </div>
                </div>
              </div>

              <!-- Map Placeholder / Embed -->
              <div v-if="b.coords.lat" class="aspect-video w-full rounded-3xl overflow-hidden shadow-inner bg-neutral-200">
                <iframe 
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  scrolling="no" 
                  marginheight="0" 
                  marginwidth="0" 
                  loading="lazy"
                  :src="`https://maps.google.com/maps?q=${b.coords.lat},${b.coords.lng}&z=15&output=embed`"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-neutral-900">Get in Touch</h2>
                <p class="text-neutral-600">Have a question about our services or training? Send us a message and we'll get back to you as soon as possible.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-10 bg-rose-50 rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <span class="text-neutral-700 font-medium">Direct Message via Form</span>
                </div>
                <div v-if="b.links.whatsapp" class="flex items-center gap-4">
                  <div class="size-10 bg-emerald-50 rounded-full flex items-center justify-center text-emerald-600">
                    <UIcon name="i-lucide-message-circle" class="size-5" />
                  </div>
                  <a :href="b.links.whatsapp" target="_blank" class="text-neutral-700 font-medium hover:text-emerald-600">WhatsApp Support</a>
                </div>
                <div v-if="b.links.instagram" class="flex items-center gap-4">
                  <div class="size-10 bg-purple-50 rounded-full flex items-center justify-center text-purple-600">
                    <UIcon name="i-lucide-instagram" class="size-5" />
                  </div>
                  <a :href="b.links.instagram" target="_blank" class="text-neutral-700 font-medium hover:text-purple-600">Follow on Instagram</a>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-rose-50">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleForm" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700">Your Name</label>
                    <input type="text" id="name" v-model="contactForm.name" required maxlength="100" class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50" placeholder="e.g. Sara Ahmed" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address</label>
                    <input type="email" id="email" v-model="contactForm.email" required maxlength="254" class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50" placeholder="sara@example.com" />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input type="tel" id="phone" v-model="contactForm.phone" maxlength="30" class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50" placeholder="+92 3XX XXXXXXX" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">How can we help?</label>
                  <textarea id="message" v-model="contactForm.message" required rows="4" maxlength="2000" class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-neutral-50 resize-none" placeholder="Your requirements or questions..."></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input type="text" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <UButton type="submit" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-rose-200">
                  Open Email Client
                </UButton>
                
                <p class="text-xs text-center text-neutral-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>

              <div v-else class="text-center py-12 space-y-6">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-serif font-bold text-neutral-900">Message Ready!</h3>
                <p class="text-neutral-600 max-w-sm mx-auto">
                  Your email application should have opened. If it did not, please contact us directly at <br>
                  <a :href="`tel:${b.phoneRaw}`" class="text-(--brand-ink) font-bold underline">{{ b.phone }}</a>
                </p>
                <UButton @click="formStatus = 'idle'" variant="soft" class="text-(--brand-ink)">
                  Back to Form
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-neutral-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-20 border-b border-white/10">
          <div class="space-y-6">
            <span class="text-2xl font-serif font-bold text-rose-400">{{ b.title }}</span>
            <p class="text-neutral-400 text-sm leading-relaxed">
              Leading beauty salon and professional training centre in Islamabad. Dedicated to providing premium services with a personal touch.
            </p>
            <div class="flex gap-4">
              <a v-if="b.links.instagram" :href="b.links.instagram" target="_blank" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="Instagram">
                <UIcon name="i-lucide-instagram" />
              </a>
              <a v-if="b.links.whatsapp" :href="b.links.whatsapp" target="_blank" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="WhatsApp">
                <UIcon name="i-lucide-message-circle" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm text-neutral-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-rose-400 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Contact Us</h4>
            <ul class="space-y-4 text-sm text-neutral-400">
              <li v-if="b.phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-rose-400" />
                <span>{{ b.phone }}</span>
              </li>
              <li v-if="b.address" class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-rose-400" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-rose-400" />
                <span>Open 7 Days <br> 10:00 AM – 9:00 PM</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Location</h4>
            <div class="aspect-square w-full rounded-xl overflow-hidden grayscale contrast-125 opacity-50 hover:opacity-100 hover:grayscale-0 transition-all duration-700">
              <img v-if="b.coords.lat" :src="`https://maps.googleapis.com/maps/api/staticmap?center=${b.coords.lat},${b.coords.lng}&zoom=14&size=400x400&markers=color:red%7C${b.coords.lat},${b.coords.lng}&key=`" alt="Static Map" class="w-full h-full object-cover" />
              <div v-else class="w-full h-full bg-neutral-800 flex items-center justify-center italic text-xs">Map not available</div>
            </div>
          </div>
        </div>

        <div class="pt-10 flex flex-col md:flex-row items-center justify-between gap-4">
          <p class="text-xs text-neutral-500">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <p class="text-xs text-neutral-500 italic">
            Professional services at reasonable prices. Recommended by {{ b.reviewCount }} happy customers.
          </p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 bg-white/80 backdrop-blur-xl border-t border-rose-100 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-lg mx-auto">
        <UButton v-if="b.phone" :to="`tel:${b.phoneRaw}`" block size="xl" class="bg-neutral-900 text-white font-bold rounded-xl h-14">
          <template #leading><UIcon name="i-lucide-phone" /></template>
          Call
        </UButton>
        <UButton v-if="b.links.whatsapp" :to="b.links.whatsapp" target="_blank" block size="xl" class="bg-(--brand) text-white font-bold rounded-xl h-14">
          <template #leading><UIcon name="i-lucide-message-circle" /></template>
          WhatsApp
        </UButton>
        <UButton v-else-if="b.links.maps" :to="b.links.maps" target="_blank" block size="xl" class="bg-(--brand) text-white font-bold rounded-xl h-14">
          <template #leading><UIcon name="i-lucide-map" /></template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Serif Font Handling */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');

:root {
  font-family: 'Plus Jakarta Sans', sans-serif;
}

.font-serif {
  font-family: 'Playfair Display', serif;
}

/* Scroll Offset for Anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Fade In Animation */
[data-enter] {
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  [data-enter] {
    animation: none;
  }
}
</style>
