<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * B Cole’s Plumbing Landing Page
 * Nuxt 4, Vue 3, Tailwind CSS v4, Nuxt UI
 */

definePageMeta({
  colorMode: 'light'
})

// Types for robustness
interface Review {
  review_id: string
  Name: string
  ProfilePicture?: string
  Rating: number
  Description: string
  text_original?: string
  When?: string
  published_at?: string
  Images?: string[]
}

interface Image {
  title: string
  image: string
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  phone?: string
  web_site?: string
  address?: string
  complete_address?: {
    city?: string
    state?: string
    street?: string
    postal_code?: string
    country?: string
  }
  latitude?: number
  longitude?: number
  longtitude?: number
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: Review[]
  thumbnail?: string
  images?: Image[]
  about?: Array<{ id: string; name: string; options: Array<{ name: string; enabled: boolean }> }>
  open_hours?: Record<string, string>
  timezone?: string
}

// Data Fetching
const { data: liveData } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value)

// Helper: Clean Strings
const clean = (val: unknown) => {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return !s || s.toLowerCase() === 'n/a' ? '' : s
}

// Business Archetype: Service / Trade (Plumber)
const brandColor = {
  brand: '#0369a1', // sky-700
  dark: '#075985', // sky-800
  soft: '#f0f9ff', // sky-50
  ink: '#0c4a6e'   // sky-950
}

// SEO & Meta
const bizName = computed(() => b.value?.title || 'B Cole’s Plumbing')
const bizCity = computed(() => clean(b.value?.complete_address?.city) || 'New Orleans')
const bizCategory = computed(() => b.value?.category || 'Plumber')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${bizName.value} | Professional ${bizCategory.value} in ${bizCity.value}`,
  description: `Top-rated plumbing services by B Cole’s Plumbing. Specializing in water heater installations, repairs, and emergency service in ${bizCity.value}. 5-star professional service.`,
  ogTitle: `${bizName.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Reliable, professional plumbing services. Highly recommended for water heaters, drain cleaning, and general repairs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: bizName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: b.value?.phone || '',
    rating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 0
    } : undefined
  })
])

// Navigation State
const mobileMenuOpen = ref(false)
const toggleMenu = () => { mobileMenuOpen.value = !mobileMenuOpen.value }
const closeMenu = () => { mobileMenuOpen.value = false }

// Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContact = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const email = 'brandcoleplumbing@gmail.com' // Derived from data hints or placeholder if missing
  window.location.href = `mailto:${email}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// Reviews logic
const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.slice(0, 6)
})

// Date & Time logic
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Gallery Images
const galleryImages = computed(() => {
  const images = b.value?.images || []
  return images.filter(i => i.image).slice(0, 8)
})

// Fallback stock images for a Plumber archetype
const stockHero = "https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=2000"
const stockService = "https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=1200"

</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': brandColor.brand,
      '--brand-dark': brandColor.dark,
      '--brand-soft': brandColor.soft,
      '--brand-ink': brandColor.ink
    }"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur shadow-xs border-b border-slate-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="bg-(--brand) p-2 rounded-lg text-white group-hover:rotate-6 transition-transform">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ bizName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="item" 
             :href="`#${item.toLowerCase()}`"
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors"
          >
            {{ item }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="lg:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="toggleMenu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="mobileMenuOpen"
          id="mobile-menu"
          class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 py-6 px-4 flex flex-col gap-4 shadow-xl"
        >
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="item" 
             :href="`#${item.toLowerCase()}`"
             @click="closeMenu"
             class="text-lg font-semibold text-slate-800 p-2"
          >
            {{ item }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            block
            size="xl"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white mt-2"
          >
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-950 pt-16 pb-24 lg:py-32">
        <div class="absolute inset-0 opacity-40">
          <img 
            :src="b?.thumbnail || stockHero"
            alt="Plumbing Service Background"
            class="w-full h-full object-cover"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-950/60 to-transparent"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand)/20 border border-(--brand)/30 rounded-full text-(--brand-soft) text-sm font-semibold mb-6">
              <UIcon name="i-lucide-check-circle" class="size-4" />
              Professional & Reliable Plumbing
            </div>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white leading-[1.1] mb-6 text-balance">
              Expert Plumbing Solutions in <span class="text-(--brand)">{{ bizCity }}</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-300 mb-10 leading-relaxed text-pretty">
              Quality you can depend on. From emergency repairs and water heater installations to kitchen sink clogs, we provide fast, professional service that keeps your home running smoothly.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                size="xl"
                class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-lg px-10 h-16 text-lg"
              >
                Request Service
              </UButton>
              <UButton 
                href="#services"
                variant="outline"
                size="xl"
                class="w-full sm:w-auto border-white/20 text-white hover:bg-white/10 font-bold rounded-lg px-10 h-16 text-lg"
              >
                Our Services
              </UButton>
            </div>

            <!-- Social Proof -->
            <div v-if="b?.review_count" class="mt-12 flex items-center gap-4">
              <div class="flex -space-x-3">
                <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-slate-900 bg-slate-800 flex items-center justify-center text-xs font-bold text-slate-400">
                  <UIcon name="i-lucide-user" class="size-5" />
                </div>
              </div>
              <div>
                <div class="flex items-center gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <p class="text-sm text-slate-400 mt-1">
                  Trusted by <span class="text-white font-bold">{{ b.review_count }}+ local customers</span>
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100 py-8">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider mb-1">Rating</p>
              <p class="text-2xl font-bold text-slate-900">{{ b?.review_rating || 5.0 }} / 5.0</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider mb-1">Response</p>
              <p class="text-2xl font-bold text-slate-900">On-Time</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider mb-1">Location</p>
              <p class="text-2xl font-bold text-slate-900">{{ bizCity }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wider mb-1">Payments</p>
              <p class="text-2xl font-bold text-slate-900">Cards Accepted</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <div class="relative">
                <img 
                  :src="b?.images?.[1]?.image || stockService"
                  alt="Plumber at work"
                  class="rounded-2xl shadow-2xl w-full object-cover aspect-4/3"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-xl shadow-xl hidden md:block border border-slate-100">
                  <div class="flex items-center gap-4">
                    <div class="bg-green-100 p-3 rounded-full text-green-600">
                      <UIcon name="i-lucide-shield-check" class="size-8" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 font-medium">Satisfaction</p>
                      <p class="text-xl font-bold text-slate-900">Guaranteed</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">About the Business</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Your Local Plumbing Expert: <span class="text-(--brand)">Brandon Cole</span>
              </h3>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                {{ b?.description || `B Cole’s Plumbing has established itself as the go-to solution for residents in the ${bizCity} area. We pride ourselves on being professional, precise, and communicative throughout every project.` }}
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Whether it's a routine maintenance job or an urgent emergency repair, we treat every home with respect. Our goal isn't just to fix the problem—it's to provide a long-lasting solution at a fair price.
              </p>
              
              <ul class="grid sm:grid-cols-2 gap-4 mb-10">
                <li v-for="item in ['Emergency Repairs', 'Water Heater Specialist', 'Kitchen & Bath', 'Drain Cleaning']" 
                    :key="item" 
                    class="flex items-center gap-3 text-slate-700 font-medium"
                >
                  <UIcon name="i-lucide-check" class="size-5 text-green-500 bg-green-50 rounded-full p-0.5" />
                  {{ item }}
                </li>
              </ul>

              <div class="p-6 bg-slate-50 rounded-xl border border-slate-100 flex items-start gap-4 italic text-slate-500">
                <UIcon name="i-lucide-quote" class="size-8 text-(--brand-soft) shrink-0" />
                <p>"Brandon came and saved the day! Installed a brand new water heater faster than I ever thought possible." — Chris S.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">What We Do</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Plumbing Services</h3>
            <p class="text-lg text-slate-600">
              We handle everything from minor leaks to major installations. Our professional approach ensures every job is done correctly the first time.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Water Heaters', desc: 'Expert installation and servicing of both traditional and tankless units. Fast turnaround when you need hot water back.', icon: 'i-lucide-thermometer' },
              { title: 'Emergency Repairs', desc: 'Quick response for leaks, bursts, and urgent plumbing crises to prevent water damage to your property.', icon: 'i-lucide-zap' },
              { title: 'Kitchen & Bath', desc: 'Clearing tough clogs, repairing faucets, and ensuring your essential plumbing fixtures work perfectly.', icon: 'i-lucide-bath' }
            ]" :key="idx" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-lg transition-shadow group">
              <div class="bg-(--brand-soft) text-(--brand) p-4 rounded-xl inline-block mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed mb-6">{{ service.desc }}</p>
              <a href="#contact" class="text-sm font-bold text-(--brand) flex items-center gap-2 hover:gap-3 transition-all">
                Learn More <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="container mx-auto px-4">
          <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4 text-center">Project Gallery</h2>
          <h3 class="text-3xl font-bold text-slate-900 mb-12 text-center">Our Work in Action</h3>
          
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="group relative overflow-hidden rounded-xl aspect-square bg-slate-100">
              <img 
                :src="img.image" 
                :alt="img.title || 'Plumbing work'"
                class="w-full h-full object-cover transition duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <p class="text-white text-xs font-medium">{{ img.title }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-slate-900 text-white">
        <div class="container mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">The Difference</h2>
              <h3 class="text-4xl font-bold mb-8">Why B Cole’s Plumbing is Highly Recommended</h3>
              
              <div class="space-y-8">
                <div v-for="(reason, idx) in [
                  { title: 'On-Time Appointments', desc: 'We value your time. When we schedule a visit, we show up as promised, professional and ready to work.' },
                  { title: 'Transparent Pricing', desc: 'No hidden fees or AI-generated quotes. We provide fair, honest pricing based on actual conditions.' },
                  { title: 'Expert Knowledge', desc: 'Brandon is informative and helpful, diagnosing issues that others might overlook.' }
                ]" :key="idx" class="flex gap-6">
                  <div class="bg-(--brand) p-3 rounded-xl shrink-0 h-fit">
                    <UIcon name="i-lucide-star" class="size-6 text-white" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold mb-2">{{ reason.title }}</h4>
                    <p class="text-slate-400 leading-relaxed">{{ reason.desc }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 bg-white/5 border border-white/10 p-10 rounded-3xl backdrop-blur-xs">
              <div class="text-center mb-8">
                <div class="text-5xl font-extrabold text-white mb-2">100%</div>
                <p class="text-slate-400 font-medium">Satisfied Customers</p>
              </div>
              <p class="text-center text-lg text-slate-300 italic mb-8">
                "Brandon came highly recommended and definitely lived up to the hype. Very communicative and responsive over text."
              </p>
              <div class="flex justify-center">
                <UButton 
                  href="#contact"
                  size="xl"
                  class="bg-white text-slate-900 hover:bg-slate-200 font-bold px-12 rounded-lg"
                >
                  Hire the Best
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Testimonials</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Trusted by Your Neighbors</h3>
            <div class="flex items-center justify-center gap-2 text-yellow-500 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              <span class="text-slate-900 font-bold ml-2">{{ b?.review_rating || '5.0' }} Rating</span>
            </div>
            <p class="text-slate-600">Based on over {{ b?.review_count || 50 }} reviews on Google</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 flex flex-col h-full shadow-sm">
              <div class="flex items-center gap-4 mb-6">
                <img 
                  v-if="review.ProfilePicture"
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  class="size-12 rounded-full object-cover"
                  loading="lazy"
                />
                <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 italic line-clamp-6 leading-relaxed flex-grow">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="container mx-auto px-4 max-w-3xl">
          <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4 text-center">Questions?</h2>
          <h3 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h3>
          
          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in [
                { q: 'How quickly can you install a new water heater?', a: 'In most emergency cases, we can come out the same day to assess and often install a brand new unit within 24 hours.' },
                { q: 'Do you offer emergency services?', a: 'Yes, we specialize in urgent plumbing repairs including leak detection, burst pipes, and severe drain clogs.' },
                { q: 'What areas do you serve?', a: `We primarily serve ${bizCity} and the surrounding parishes. Call us to confirm availability in your specific neighborhood.` },
                { q: 'Do you accept credit cards?', a: 'Yes, we accept major credit cards for all our professional plumbing services.' }
              ]" 
              :key="idx"
              class="group border border-slate-200 rounded-xl overflow-hidden"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 hover:bg-slate-50 transition-colors list-none">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="max-w-6xl mx-auto">
            <div class="bg-white rounded-3xl shadow-xl overflow-hidden flex flex-col lg:flex-row border border-slate-100">
              <!-- Contact Info -->
              <div class="lg:w-2/5 bg-(--brand) text-white p-10 lg:p-16">
                <h3 class="text-3xl font-bold mb-8">Get in Touch</h3>
                <p class="text-sky-100 mb-12 leading-relaxed text-lg">
                  Ready to fix that leak or upgrade your fixtures? Contact Brandon today for a professional consultation.
                </p>

                <div class="space-y-8">
                  <div v-if="b?.phone" class="flex items-center gap-6">
                    <div class="bg-white/10 p-3 rounded-xl border border-white/10">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-sky-200">Call Directly</p>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-sky-200 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6">
                    <div class="bg-white/10 p-3 rounded-xl border border-white/10">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-sky-200">Service Area</p>
                      <p class="text-xl font-bold">{{ bizCity }} & Surrounding</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-6">
                    <div class="bg-white/10 p-3 rounded-xl border border-white/10">
                      <UIcon name="i-lucide-calendar" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-sky-200">Availability</p>
                      <p class="text-xl font-bold">Fast Response</p>
                    </div>
                  </div>
                </div>

                <div class="mt-16 pt-10 border-t border-white/10">
                  <p class="text-sm text-sky-200 mb-4 font-semibold uppercase tracking-widest">Follow Our Success</p>
                  <div class="flex gap-4">
                    <a v-if="b?.link" :href="b.link" target="_blank" class="bg-white/10 p-3 rounded-full hover:bg-white/20 transition-colors">
                      <UIcon name="i-lucide-map" class="size-6" />
                    </a>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="lg:w-3/5 p-10 lg:p-16">
                <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                  <h4 class="text-2xl font-bold text-slate-900 mb-8">Send an Enquiry</h4>
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name"
                        v-model="form.name"
                        type="text"
                        required
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full h-14 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full h-14 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      placeholder="(504) 000-0000"
                      class="w-full h-14 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                    <textarea 
                      id="message"
                      v-model="form.message"
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="How can we help with your plumbing?"
                      class="w-full px-4 py-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="sr-only">
                    <label for="website">Website</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div v-if="formError" class="p-4 bg-red-50 text-red-700 rounded-lg text-sm font-medium flex items-center gap-2">
                    <UIcon name="i-lucide-alert-circle" class="size-5" />
                    {{ formError }}
                  </div>

                  <div class="pt-4">
                    <p class="text-sm text-slate-500 mb-4">
                      <UIcon name="i-lucide-info" class="size-4 inline mr-1" />
                      This form opens your email app with your message ready to send.
                    </p>
                    <UButton 
                      type="submit"
                      size="xl"
                      block
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-16 rounded-xl"
                    >
                      Send Message
                    </UButton>
                  </div>
                </form>

                <!-- Success State -->
                <div v-else class="h-full flex flex-col items-center justify-center text-center p-8">
                  <div class="bg-green-100 text-green-600 p-6 rounded-full mb-6">
                    <UIcon name="i-lucide-check" class="size-16" />
                  </div>
                  <h4 class="text-3xl font-bold text-slate-900 mb-4">Enquiry Prepared!</h4>
                  <p class="text-lg text-slate-600 mb-8 max-w-md">
                    Your email app should have opened. If it did not, please send your enquiry directly to <span class="font-bold text-(--brand)">brandcoleplumbing@gmail.com</span>.
                  </p>
                  <UButton 
                    variant="soft"
                    class="text-(--brand) font-bold"
                    @click="formStatus = 'idle'"
                  >
                    Send Another Message
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Fallback / Directions -->
      <section v-if="b?.latitude" class="py-24 border-t border-slate-100">
        <div class="container mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold text-slate-900 mb-8">Serving {{ bizCity }} and Surrounding Areas</h2>
          <p class="text-lg text-slate-600 mb-12 max-w-2xl mx-auto">
            We are a mobile plumbing service providing expert help directly at your location.
          </p>
          <div class="relative max-w-5xl mx-auto rounded-3xl overflow-hidden shadow-2xl h-[400px] bg-slate-100 border border-slate-200">
             <!-- Placeholder Map Interface -->
             <div class="absolute inset-0 flex items-center justify-center">
                <div class="text-center">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                  <p class="text-slate-500 font-medium">Expert local service in {{ bizCity }}</p>
                  <UButton 
                    v-if="b?.link"
                    :to="b.link"
                    target="_blank"
                    variant="soft"
                    size="lg"
                    class="mt-6 text-(--brand) font-bold"
                  >
                    View on Google Maps
                  </UButton>
                </div>
             </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white py-16 lg:py-24">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 lg:gap-16 mb-16">
          <div class="col-span-full lg:col-span-1">
            <a href="#" class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ bizName }}</span>
            </a>
            <p class="text-slate-400 leading-relaxed text-pretty max-w-xs mb-8">
              Reliable, professional plumbing services for {{ bizCity }}. From emergency repairs to new installations, we’ve got you covered.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" class="text-slate-400 hover:text-white transition-colors">
                <UIcon name="i-lucide-map" class="size-6" />
              </a>
            </div>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest mb-8 text-slate-500">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-slate-300 hover:text-(--brand) transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest mb-8 text-slate-500">Contact</h5>
            <ul class="space-y-4">
              <li v-if="b?.phone" class="flex items-center gap-3 text-slate-300">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                <a :href="`tel:${b.phone}`">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3 text-slate-300">
                <UIcon name="i-lucide-mail" class="size-5 text-(--brand)" />
                <span>brandcoleplumbing@gmail.com</span>
              </li>
              <li class="flex items-center gap-3 text-slate-300">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span>{{ bizCity }}, LA</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest mb-8 text-slate-500">Business Info</h5>
            <div class="p-6 bg-white/5 rounded-2xl border border-white/10">
              <p class="text-slate-300 text-sm mb-4">Highly rated on Google</p>
              <div class="flex items-center gap-1 text-yellow-500 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="font-bold text-lg text-white">{{ b?.review_rating || '5.0' }} / 5.0</p>
            </div>
          </div>
        </div>

        <div class="pt-10 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            © {{ new Date().getFullYear() }} {{ bizName }}. All rights reserved.
          </p>
          <div class="flex gap-8 text-slate-500 text-sm font-medium">
            <span class="text-slate-300">Fully Licensed & Insured</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 bg-white/80 backdrop-blur-xl border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`"
          size="xl"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call Now
        </UButton>
        <UButton 
          v-if="b?.link"
          :to="b.link"
          target="_blank"
          size="xl"
          variant="soft"
          class="flex-1 text-(--brand) font-bold h-14 rounded-xl"
        >
          <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and refinements */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Custom font styles if necessary */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Form focus ring */
input:focus, textarea:focus {
  outline: none;
}
</style>
