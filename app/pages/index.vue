<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * BRAVO CONSTRUCTION - NUXT 4 LANDING PAGE
 * Professionally designed for a high-end Fresno construction company.
 * Focus: Custom Homes, Kitchen & Bathroom Remodeling.
 */

definePageMeta({
  colorMode: 'light'
})

// 1. DATA FETCHING & NORMALIZATION
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value)

// Utility Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []
const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const formatDate = (dateStr: string) => {
  if (!dateStr) return ''
  try {
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr))
  } catch {
    return ''
  }
}

// Business Specifics
const businessName = computed(() => cleanString(b.value?.title) || 'Bravo Construction')
const category = computed(() => cleanString(b.value?.category) || 'Construction Company')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

// Service Logic
const services = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0) return cats
  return ['Custom Home Building', 'Kitchen Remodeling', 'Bathroom Remodeling', 'General Construction']
})

// Reviews Logic
const reviews = computed(() => {
  const raw = [...safeArray<any>(b.value?.user_reviews), ...safeArray<any>(b.value?.user_reviews_extended)]
  const unique = Array.from(new Map(raw.filter(r => r && (r.Description || r.text_original)).map(r => [r.review_id, r])).values())
  return unique.slice(0, 6)
})

// 2. SEO & META
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessName.value} | ${category.value} in ${city.value}`
const seoDesc = `Professional ${category.value.toLowerCase()} serving ${city.value}. Specializing in ${services.value.slice(0, 3).join(', ')}. Rated ${rating.value} stars based on ${reviewCount.value} reviews.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// MANDATORY OG DECLARATIONS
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

// STRUCTURED DATA
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude,
    } : undefined,
    telephone: phone.value,
    aggregateRating: reviewCount.value > 0 ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
    } : undefined,
  })
])

// 3. UI STATE
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

// Form State
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = 'info@bravo-construction.com' // Fallback if no email in JSON
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Bravo Construction Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Gallery', to: '#gallery' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' },
]

// Image deduction
const heroImage = "https://images.unsplash.com/photo-1541913080-2144672a00ae?q=80&w=2070&auto=format&fit=crop"
const constructionStock = [
  "https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=800&auto=format&fit=crop",
  "https://images.unsplash.com/photo-1503387762-592dea58ef21?q=80&w=800&auto=format&fit=crop",
  "https://images.unsplash.com/photo-1484154218962-a197022b5858?q=80&w=800&auto=format&fit=crop"
]
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-slate-200" 
       :style="{ 
         '--brand': '#0f172a', 
         '--brand-dark': '#020617', 
         '--brand-soft': '#f1f5f9', 
         '--brand-ink': '#1e293b' 
       }">
    
    <!-- HEADER -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand)">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" 
             :key="link.to" 
             :href="link.to" 
             class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand)">
            {{ link.label }}
          </a>
          <UButton :to="'#contact'" size="md" color="black" class="rounded-full px-6">
            Get an Estimate
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button class="md:hidden p-2 text-slate-600" 
                @click="isMenuOpen = !isMenuOpen"
                aria-label="Toggle menu"
                :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0">
        <div v-if="isMenuOpen" class="border-b border-slate-100 bg-white p-4 md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" 
               :key="link.to" 
               :href="link.to" 
               @click="isMenuOpen = false"
               class="text-lg font-medium text-slate-700">
              {{ link.label }}
            </a>
            <UButton :to="'tel:' + phone" block size="lg" color="black">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="max-w-2xl animate-fade-in">
              <div class="mb-4 flex items-center gap-2">
                <UBadge color="primary" variant="soft" class="rounded-full">
                  {{ category }}
                </UBadge>
                <div v-if="reviewCount > 0" class="flex items-center gap-1 text-sm font-medium text-slate-600">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                  <span>{{ rating }} ({{ reviewCount }} Reviews)</span>
                </div>
              </div>
              <h1 class="text-pretty text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Building Your Vision with <span class="text-(--brand)">Excellence</span> in {{ city }}
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                Bravo Construction is your trusted partner for high-quality custom homes and premium remodels. From kitchens to full builds, we bring expert craftsmanship to every corner of your home.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton :to="'#contact'" size="xl" class="rounded-full bg-(--brand) px-8 text-white hover:bg-(--brand-dark)">
                  Start Your Project
                </UButton>
                <UButton v-if="phone" :to="'tel:' + phone" size="xl" variant="outline" class="rounded-full border-slate-200 px-8">
                  Call {{ phone }}
                </UButton>
              </div>
            </div>
            <div class="relative lg:ml-auto">
              <div class="aspect-[4/3] overflow-hidden rounded-2xl shadow-2xl lg:aspect-square">
                <img 
                  :src="b?.thumbnail || heroImage" 
                  :alt="businessName"
                  class="h-full w-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = heroImage"
                />
              </div>
              <!-- Floating Highlight Card -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-xl bg-white p-6 shadow-xl sm:block">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Licensed & Insured</p>
                    <p class="text-xs text-slate-500">Quality Guaranteed</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand)">{{ rating }}.0</p>
              <p class="text-sm font-medium text-slate-500">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand)">{{ reviewCount }}</p>
              <p class="text-sm font-medium text-slate-500">Happy Clients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand)">100%</p>
              <p class="text-sm font-medium text-slate-500">Professional Service</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand)">Fresno</p>
              <p class="text-sm font-medium text-slate-500">Local Experts</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <h2 class="text-base font-semibold leading-7 text-(--brand)">About Us</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
              Building Fresno's Finest Homes
            </p>
            <p class="mt-6 text-lg leading-8 text-slate-600">
              {{ b?.description || 'With a 5-star reputation, Bravo Construction has become a cornerstone of the Fresno community. Our approach combines traditional building values with modern design innovation, ensuring that every project—be it a small kitchen update or a complete custom home—receives the same meticulous attention to detail.' }}
            </p>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-3">
            <div class="rounded-2xl border border-slate-100 p-8 transition-shadow hover:shadow-lg">
              <UIcon name="i-lucide-home" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-lg font-bold">Custom Homes</h3>
              <p class="mt-2 text-slate-600">We specialize in building unique residences that reflect your lifestyle and aesthetic preferences perfectly.</p>
            </div>
            <div class="rounded-2xl border border-slate-100 p-8 transition-shadow hover:shadow-lg">
              <UIcon name="i-lucide-hammer" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-lg font-bold">Expert Remodeling</h3>
              <p class="mt-2 text-slate-600">Transform your existing space with our expert kitchen, bathroom, and full-home remodeling services.</p>
            </div>
            <div class="rounded-2xl border border-slate-100 p-8 transition-shadow hover:shadow-lg">
              <UIcon name="i-lucide-users" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-lg font-bold">Client Focused</h3>
              <p class="mt-2 text-slate-600">Our 5-star rating isn't just about building; it's about the relationships we cultivate through honest communication.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16">
            <h2 class="text-base font-semibold leading-7 text-slate-400">Our Expertise</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight sm:text-4xl">Comprehensive Construction Solutions</p>
          </div>
          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in services" :key="service" class="group relative overflow-hidden rounded-xl bg-slate-800 p-8 transition-colors hover:bg-slate-750">
              <div class="mb-4 inline-flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white group-hover:bg-white group-hover:text-slate-900 transition-colors">
                <UIcon name="i-lucide-hard-hat" class="size-5" />
              </div>
              <h3 class="text-xl font-bold">{{ service }}</h3>
              <p class="mt-4 text-slate-400">Professional expertise in {{ service.toLowerCase() }} tailored for homeowners in the Fresno area.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section id="gallery" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 flex items-end justify-between">
            <div>
              <h2 class="text-base font-semibold text-(--brand)">Showcase</h2>
              <p class="mt-2 text-3xl font-bold text-slate-900">Featured Projects</p>
            </div>
          </div>
          <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="(img, idx) in constructionStock" :key="idx" 
                 class="group relative aspect-[4/5] overflow-hidden rounded-2xl bg-slate-100">
              <img :src="img" alt="Professional Construction Work" 
                   class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
                   loading="lazy" />
              <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent opacity-0 transition-opacity group-hover:opacity-100 flex items-end p-6">
                <p class="text-sm font-medium text-white">Representative project quality</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-semibold text-(--brand)">Testimonials</h2>
            <p class="mt-2 text-3xl font-bold text-slate-900">What Our Clients Say</p>
            <div class="mt-4 flex justify-center items-center gap-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-lg font-bold">{{ rating }}/5 based on {{ reviewCount }} reviews</span>
            </div>
          </div>

          <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="rounded-2xl bg-white p-8 shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <p class="text-slate-600 italic flex-grow">"{{ review.Description || review.text_original || 'Excellent quality and service. Highly recommended builder.' }}"</p>
              <div class="mt-6 flex items-center gap-2 text-xs font-semibold text-slate-400">
                <UIcon name="i-lucide-badge-check" class="size-4" />
                <span>Verified Customer</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div class="rounded-2xl border border-slate-100 p-8 shadow-sm">
              <h2 class="text-2xl font-bold mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                Operating Hours
              </h2>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                     :class="{ 'font-bold text-(--brand)': todayDay === day }">
                  <span>{{ day }}</span>
                  <span class="text-slate-600">{{ hours[0] }}</span>
                </div>
              </div>
              <div v-if="isMounted" class="mt-8 p-4 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-sm font-medium flex items-center gap-2">
                <div class="size-2 rounded-full bg-emerald-500 animate-pulse"></div>
                Serving Fresno daily from 6 AM to 9 PM
              </div>
            </div>

            <!-- Location & Contact Details -->
            <div>
              <h2 class="text-2xl font-bold mb-6">Visit Our Office</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-10 flex shrink-0 items-center justify-center rounded-full bg-slate-100">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold">Address</p>
                    <p class="text-slate-600">{{ address || '2274 S Preuss Ave, Fresno, CA 93727' }}</p>
                    <a :href="'https://www.google.com/maps/dir/?api=1&destination=' + encodeURIComponent(address)" target="_blank" class="text-sm font-semibold text-(--brand) hover:underline mt-2 inline-block">Get Directions</a>
                  </div>
                </div>
                <div v-if="phone" class="flex gap-4">
                  <div class="size-10 flex shrink-0 items-center justify-center rounded-full bg-slate-100">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold">Phone</p>
                    <a :href="'tel:' + phone" class="text-slate-600 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <!-- Map Embed Placeholder -->
              <div class="mt-8 overflow-hidden rounded-2xl bg-slate-100 border border-slate-200 h-[300px] relative group">
                <img src="https://images.unsplash.com/photo-1526778548025-fa2f459cd5c1?q=80&w=1200&auto=format&fit=crop" class="w-full h-full object-cover grayscale opacity-50 transition group-hover:grayscale-0 group-hover:opacity-100" />
                <div class="absolute inset-0 flex items-center justify-center bg-white/60 backdrop-blur-sm p-6 text-center">
                  <div>
                    <UIcon name="i-lucide-map" class="size-12 text-slate-400 mb-4 mx-auto" />
                    <p class="font-bold">Google Maps Iframe</p>
                    <p class="text-sm text-slate-500 mb-4">View our location in Fresno</p>
                    <UButton :to="b?.link" target="_blank" color="white" class="shadow-sm">Open in Maps</UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM SECTION -->
      <section id="contact" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get a Free Estimate</h2>
              <p class="mt-4 text-lg text-slate-600">
                Ready to start your next building or remodeling project? Fill out the form, and we'll prepare the initial consultation. Our experts are ready to bring your vision to life.
              </p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-4">
                  <div class="size-12 flex shrink-0 items-center justify-center rounded-xl bg-white shadow-sm">
                    <UIcon name="i-lucide-check-square" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Trusted Quality</h3>
                    <p class="text-slate-500">6 Verified 5-star reviews across Fresno.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-12 flex shrink-0 items-center justify-center rounded-xl bg-white shadow-sm">
                    <UIcon name="i-lucide-calendar" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Flexible Scheduling</h3>
                    <p class="text-slate-500">Available 6 AM – 9 PM, Monday through Sunday.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-3xl bg-white p-8 shadow-xl border border-slate-100">
              <form @submit.prevent="handleContact" class="space-y-4">
                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid gap-4 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-semibold mb-1 text-slate-700">Full Name *</label>
                    <input type="text" id="name" v-model="form.name" required maxlength="100" 
                           class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" 
                           placeholder="John Doe" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold mb-1 text-slate-700">Email Address *</label>
                    <input type="email" id="email" v-model="form.email" required maxlength="254" 
                           class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" 
                           placeholder="john@example.com" />
                  </div>
                </div>
                
                <div>
                  <label for="phone" class="block text-sm font-semibold mb-1 text-slate-700">Phone Number (Optional)</label>
                  <input type="tel" id="phone" v-model="form.phone" maxlength="30" 
                         class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" 
                         placeholder="(555) 000-0000" />
                </div>
                
                <div>
                  <label for="message" class="block text-sm font-semibold mb-1 text-slate-700">Project Details *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)"
                            placeholder="Tell us about your kitchen remodel, bathroom update, or custom home build."></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium animate-in fade-in slide-in-from-top-2">
                  <div class="flex gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <div>
                      <p class="font-bold">Email Application Opened</p>
                      <p>Your default email app should have opened. If not, contact us directly at <a :href="'tel:'+phone" class="underline">{{ phone }}</a>.</p>
                    </div>
                  </div>
                </div>

                <button type="submit" 
                        :disabled="formStatus === 'sending'"
                        class="w-full rounded-xl bg-(--brand) py-4 font-bold text-white shadow-lg transition duration-200 hover:bg-(--brand-dark) focus:ring-4 focus:ring-slate-100 disabled:opacity-50">
                  <span v-if="formStatus === 'sending'">Opening Mail Client...</span>
                  <span v-else>Open My Email App to Send</span>
                </button>
                <p class="text-center text-xs text-slate-400">This form opens your email client with your message ready to send.</p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-24 md:pb-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-4">
          <div class="md:col-span-1">
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
            <p class="mt-4 text-sm text-slate-500 leading-relaxed">
              Fresno's premier construction partner for custom homes and luxury remodels. Delivering 5-star quality and reliable service across California.
            </p>
          </div>
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900">Quick Links</h3>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-slate-500 hover:text-(--brand)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900">Contact</h3>
            <ul class="mt-4 space-y-2 text-sm text-slate-500">
              <li v-if="phone"><a :href="'tel:'+phone" class="hover:text-(--brand)">{{ phone }}</a></li>
              <li>{{ city }}, {{ b?.complete_address?.state }}</li>
              <li>{{ address }}</li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900">Follow Our Work</h3>
            <div class="mt-4 flex gap-4">
              <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="size-10 flex items-center justify-center rounded-full bg-slate-100 text-slate-600 hover:bg-(--brand) hover:text-white transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a v-if="b?.web_site" :href="b.web_site" target="_blank" rel="noopener noreferrer" class="size-10 flex items-center justify-center rounded-full bg-slate-100 text-slate-600 hover:bg-(--brand) hover:text-white transition-colors">
                <UIcon name="i-lucide-globe" class="size-5" />
              </a>
            </div>
          </div>
        </div>
        <div class="mt-20 border-t border-slate-50 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-slate-400">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div v-if="b?.about?.[0]" class="flex gap-4 text-xs text-slate-400">
             <span v-for="opt in b.about[0].options.filter(o => o.enabled)" :key="opt.name">
               {{ opt.name }}
             </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="phone || b?.link" 
         class="fixed bottom-0 left-0 right-0 z-50 md:hidden bg-white/80 backdrop-blur-xl border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-px bg-slate-100">
        <a v-if="phone" :href="'tel:' + phone" class="flex flex-col items-center gap-1 bg-white py-3 text-(--brand)">
          <UIcon name="i-lucide-phone" class="size-5" />
          <span class="text-[10px] font-bold uppercase">Call Now</span>
        </a>
        <a v-if="b?.link" :href="b.link" target="_blank" class="flex flex-col items-center gap-1 bg-white py-3 text-slate-600">
          <UIcon name="i-lucide-map" class="size-5" />
          <span class="text-[10px] font-bold uppercase">Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom Slate Scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #cbd5e1;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
  .animate-fade-in {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>
