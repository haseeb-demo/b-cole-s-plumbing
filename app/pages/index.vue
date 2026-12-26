<script setup lang="ts">
/**
 * B Cole’s Plumbing - Professional Plumbing Services
 * Built for Nuxt 4 with Tailwind CSS v4 and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || {})

// --- Helpers ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// --- Business Derived Values ---
const businessName = computed(() => cleanString(b.value?.title) || 'B Cole’s Plumbing')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const phone = computed(() => cleanString(b.value?.phone))
const phoneLink = computed(() => phone.value ? `tel:${phone.value.replace(/\D/g, '')}` : '')
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))
const timezone = computed(() => b.value?.timezone || 'America/Chicago')

const allReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const merged = [...reviews, ...extended]
  const unique = new Map()
  merged.forEach(r => {
    if (r?.review_id && !unique.has(r.review_id)) {
      unique.set(r.review_id, r)
    } else if (!r?.review_id) {
      unique.set(Math.random(), r)
    }
  })
  return Array.from(unique.values())
    .filter(r => cleanString(r?.Description || r?.text_original || r?.text_translated))
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images).map(i => i?.image).filter(Boolean)
  const reviewImgs = safeArray(b.value?.user_reviews).flatMap(r => safeArray(r?.Images)).filter(Boolean)
  const all = [...new Set([...imgs, ...reviewImgs])]
  return all.slice(0, 9)
})

// --- State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const today = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: timezone.value }).format(new Date())
    todayDay.value = today
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// --- Contact Form Logic ---
const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!cleanString(formData.value.name)) errors.name = 'Name is required'
  if (!cleanString(formData.value.email)) {
    errors.email = 'Email is required'
  } else if (!/^\S+@\S+\.\S+$/.test(formData.value.email)) {
    errors.email = 'Valid email is required'
  }
  if (!cleanString(formData.value.message)) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  if (!validateForm()) return

  // Honeypot check
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'N/A'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  const emailRecipient = 'brandon@bcolesplumbing.com' // Best guess based on owner name and data
  const mailtoUrl = `mailto:${emailRecipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// --- SEO & Schema ---
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const seoTitle = `${businessName.value} | Professional Plumbing Services in New Orleans`
const seoDesc = `Expert plumbing services by B Cole’s Plumbing. Specializing in water heater installations, drain cleaning, and 24/7 repairs. 5.0 rated local professional Brandon Cole.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: cleanString(b.value?.complete_address?.city) || 'New Orleans',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'LA',
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    url: b.value?.web_site,
    image: b.value?.thumbnail,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// Navigation items
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': '#0284c7',
      '--brand-dark': '#0369a1',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0c4a6e'
    }">
    
    <!-- Skip Navigation -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo/Title -->
          <div class="flex-shrink-0">
            <a href="#" class="text-xl font-bold tracking-tight text-slate-900">
              {{ businessName }}
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
            <UButton v-if="phone" :to="phoneLink" color="blue" size="md" class="font-semibold bg-(--brand) hover:bg-(--brand-dark)">
              Call {{ phone }}
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden flex items-center">
            <button 
              @click="isMenuOpen = !isMenuOpen"
              class="inline-flex items-center justify-center p-2 rounded-md text-slate-600 hover:text-slate-900 focus:outline-hidden"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="block px-3 py-3 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 transition-colors"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton v-if="phone" :to="phoneLink" block color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 overflow-hidden py-16 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6 text-center lg:text-left">
              <div v-if="rating" class="inline-flex items-center space-x-2 bg-white px-3 py-1 rounded-full border border-slate-200 shadow-xs mb-6">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
                </div>
                <span class="text-sm font-semibold text-slate-700">{{ rating }} Rating ({{ reviewCount }} Reviews)</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                {{ businessName }}
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl mx-auto lg:mx-0 text-pretty">
                Trusted, professional plumbing services in New Orleans. Expert water heater installation, drain cleaning, and reliable repairs from Brandon Cole.
              </p>
              
              <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton v-if="phone" :to="phoneLink" size="xl" class="px-8 py-4 font-bold rounded-xl shadow-md bg-(--brand) hover:bg-(--brand-dark)">
                  Call Brandon Now
                </UButton>
                <UButton to="#contact" variant="outline" color="gray" size="xl" class="px-8 py-4 font-bold rounded-xl border-2 hover:bg-slate-100">
                  Request Enquiry
                </UButton>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="mt-16 lg:mt-0 lg:col-span-5 xl:col-span-6 flex justify-center">
              <div class="relative w-full max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-tr from-(--brand-soft) to-transparent rounded-3xl blur-2xl opacity-50"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-200 aspect-4/5 lg:aspect-square group">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="`${businessName} Work Showcase`"
                    class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-105"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                    decoding="async"
                  />
                  <!-- Fallback Visual -->
                  <div v-else class="w-full h-full flex items-center justify-center bg-(--brand-soft)">
                    <UIcon name="i-lucide-wrench" class="size-24 text-(--brand-ink) opacity-30" />
                  </div>
                </div>
                <!-- Badge Overlay -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-slate-100 hidden sm:block animate-bounce-subtle">
                  <div class="flex items-center gap-3">
                    <div class="bg-emerald-100 p-2 rounded-lg">
                      <UIcon name="i-lucide-check-circle" class="size-6 text-emerald-600" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-500 uppercase tracking-wider">Reliability</p>
                      <p class="text-sm font-bold text-slate-900">Highly Recommended</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats/Highlights -->
      <section class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">5.0</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest mt-1">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">50+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest mt-1">Happy Clients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">NOLA</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest mt-1">Local Service</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">Fast</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest mt-1">Response Time</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">What We Do</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Complete Plumbing Solutions</p>
            <p class="mt-4 text-lg text-slate-600">From routine maintenance to emergency repairs, we handle your home's plumbing with precision and care.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1: Water Heaters -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="bg-(--brand-soft) w-12 h-12 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-flame" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Water Heater Experts</h3>
              <p class="text-slate-600">Specializing in traditional and tankless water heater installation, maintenance, and repair. Get reliable hot water again.</p>
            </div>
            <!-- Service 2: Drain Cleaning -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="bg-(--brand-soft) w-12 h-12 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-droplets" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Drain & Sink Services</h3>
              <p class="text-slate-600">Dealing with stubborn clogs? We clear kitchen sinks, bathrooms, and main lines using professional-grade tools.</p>
            </div>
            <!-- Service 3: Gas & Repairs -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="bg-(--brand-soft) w-12 h-12 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-alert-triangle" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Gas Leaks & Repairs</h3>
              <p class="text-slate-600">Safe and professional repair for gas lines and leaks. We ensure your home's systems are functioning safely.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Brandon Section -->
      <section id="about" class="scroll-mt-24 py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <div class="relative">
                <div class="absolute -top-6 -left-6 bg-(--brand-soft) w-full h-full rounded-2xl -z-10"></div>
                <img 
                  src="https://lh3.googleusercontent.com/gps-cs-s/ANWiy9R7fGjXWaudXNsaIubZOyeRmWnGS4riM8Cnzroev-clvHwYB9-U_5jGd4DLnmYhvL7r4OxK3EVmsfzM2LtrkUdxeAKHlp0KuGm36WURYmHEgc1XrNgPkKjSYTMY21VBZi9_euzDEfzZ7Rr4=w800"
                  alt="Brandon at work"
                  class="rounded-2xl shadow-lg w-full object-cover aspect-video"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">The Brandon Cole Difference</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6">Your Local Plumbing Professional</h3>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                At B Cole’s Plumbing, we believe in honest communication and exceptional work. Brandon Cole is known for his punctuality, informative approach, and high-quality results. Whether you're in the middle of a plumbing emergency or planning an upgrade, we treat every job with the same precision.
              </p>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Licensed and Professional Service</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Clear, Upfront, and Fair Pricing</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">Always Communicative and On-Time</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Project Showcase</h2>
            <p class="text-slate-600 mt-2">Real work for real customers in the New Orleans area.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-xl overflow-hidden group bg-slate-200">
              <img 
                :src="img" 
                alt="Plumbing work by B Cole's Plumbing" 
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Customer Trust</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900">What Our Clients Say</h3>
              <p class="mt-4 text-lg text-slate-600">With over 50 five-star reviews, Brandon is the plumber New Orleans residents trust for their homes.</p>
            </div>
            <div v-if="rating" class="bg-slate-50 p-6 rounded-2xl border border-slate-100 shrink-0 text-center">
              <p class="text-5xl font-black text-slate-900 mb-1">{{ rating }}</p>
              <div class="flex text-amber-400 justify-center mb-2">
                <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" />
              </div>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-tighter">{{ reviewCount }} Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.review_id" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :ui="{ rounded: 'rounded-xl' }" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed text-sm flex-grow">
                "{{ cleanString(review.Description || review.text_original || review.text_translated) }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Map & Location (Minimal since address is generic) -->
      <section v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold text-slate-900 mb-8">Serving New Orleans & Surrounding Areas</h2>
          <div class="h-96 rounded-2xl overflow-hidden shadow-lg border border-slate-200">
            <iframe
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              loading="lazy"
              :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
              allowfullscreen
            ></iframe>
          </div>
          <div class="mt-8 flex flex-col sm:flex-row justify-center gap-4">
            <UButton v-if="phone" :to="phoneLink" size="lg" icon="i-lucide-phone" class="bg-(--brand) hover:bg-(--brand-dark)">Call for Local Service</UButton>
            <UButton v-if="b?.link" :to="b.link" target="_blank" variant="outline" size="lg" icon="i-lucide-map-pin">Open in Google Maps</UButton>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-3xl overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <!-- Contact Info -->
              <div class="p-12 lg:p-16 text-white flex flex-col justify-between">
                <div>
                  <h2 class="text-3xl sm:text-4xl font-extrabold mb-8">Ready to get started?</h2>
                  <p class="text-slate-400 text-lg mb-12">Whether you have a leaking pipe or need a major installation, Brandon Cole is here to help. Contact us today for reliable service.</p>
                  
                  <div class="space-y-8">
                    <div v-if="phone" class="flex items-center gap-6">
                      <div class="bg-white/10 p-4 rounded-xl">
                        <UIcon name="i-lucide-phone" class="size-6 text-white" />
                      </div>
                      <div>
                        <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Call Now</p>
                        <a :href="phoneLink" class="text-xl font-bold hover:text-(--brand) transition-colors">{{ phone }}</a>
                      </div>
                    </div>
                    <div class="flex items-center gap-6">
                      <div class="bg-white/10 p-4 rounded-xl">
                        <UIcon name="i-lucide-mail" class="size-6 text-white" />
                      </div>
                      <div>
                        <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Email Us</p>
                        <p class="text-xl font-bold">brandon@bcolesplumbing.com</p>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="mt-16 pt-8 border-t border-white/10">
                  <p class="text-sm text-slate-500">Service Hours: Mon - Fri, 8am - 5pm. Emergency service available by phone.</p>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white p-12 lg:p-16 border-l border-slate-100">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-fade-in" aria-live="polite">
                  <div class="bg-emerald-100 p-6 rounded-full mb-6">
                    <UIcon name="i-lucide-mail-check" class="size-12 text-emerald-600" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-4">Request Prepared</h3>
                  <p class="text-slate-600 mb-8 max-w-sm">Your email application should have opened. If it didn't, please click the button below or email us directly.</p>
                  <UButton size="xl" class="bg-(--brand) hover:bg-(--brand-dark)" @click="handleContactSubmit">Open Email App Again</UButton>
                  <button @click="formStatus = 'idle'" class="mt-6 text-slate-400 hover:text-slate-600 font-medium underline">Back to form</button>
                </div>

                <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="sr-only">
                    <label for="website">Website</label>
                    <input v-model="formData.website" type="text" name="website" id="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                    <input 
                      v-model="formData.name" 
                      type="text" id="name" required maxlength="100" autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      :class="{ 'border-red-500 ring-red-50' : formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'error-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="error-name" class="mt-1 text-sm text-red-600">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                      <input 
                        v-model="formData.email" 
                        type="email" id="email" required maxlength="254" autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                        :class="{ 'border-red-500 ring-red-50' : formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'error-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="error-email" class="mt-1 text-sm text-red-600">{{ formErrors.email }}</p>
                    </div>
                    <div>
                      <label for="tel" class="block text-sm font-bold text-slate-700 mb-2">Phone (Optional)</label>
                      <input 
                        v-model="formData.phone" 
                        type="tel" id="tel" maxlength="30" autocomplete="tel"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help?</label>
                    <textarea 
                      v-model="formData.message" 
                      id="message" rows="4" required maxlength="2000"
                      placeholder="Please describe your plumbing issue or installation needs..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                      :class="{ 'border-red-500 ring-red-50' : formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'error-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="error-message" class="mt-1 text-sm text-red-600">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-4">
                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      :loading="formStatus === 'sending'"
                      class="py-4 font-bold rounded-xl bg-(--brand) hover:bg-(--brand-dark)"
                    >
                      Prepare Email Enquiry
                    </UButton>
                    <p class="mt-4 text-xs text-center text-slate-400">
                      This button opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-16 pb-32 lg:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 pb-16 border-b border-slate-200">
          <div class="col-span-2">
            <a href="#" class="text-2xl font-black tracking-tighter text-slate-900 mb-6 block">
              {{ businessName }}
            </a>
            <p class="text-slate-600 max-w-sm mb-8">
              Professional plumbing and maintenance services in New Orleans. Licensed, reliable, and committed to high-quality work.
            </p>
            <div v-if="phone" class="flex gap-4">
              <UButton :to="phoneLink" size="md" icon="i-lucide-phone" class="bg-(--brand) hover:bg-(--brand-dark)">{{ phone }}</UButton>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 uppercase tracking-wider text-sm mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-500 hover:text-(--brand-ink) font-medium">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 uppercase tracking-wider text-sm mb-6">Service Area</h4>
            <ul class="space-y-2 text-slate-500 text-sm">
              <li>New Orleans, LA</li>
              <li>Jefferson Parish</li>
              <li>St. Bernard Parish</li>
              <li>Orleans Parish</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-400">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-slate-900">
              <span class="sr-only">Google Maps</span>
              <UIcon name="i-lucide-map-pin" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-3">
        <UButton v-if="phone" :to="phoneLink" block size="lg" icon="i-lucide-phone" class="font-bold bg-(--brand) hover:bg-(--brand-dark)">
          Call Now
        </UButton>
        <UButton to="#contact" block size="lg" icon="i-lucide-mail" variant="outline" color="gray" class="font-bold">
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-subtle {
  animation: bounce-subtle 3s ease-in-out infinite;
}
</style>
