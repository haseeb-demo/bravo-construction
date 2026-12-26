<script setup lang="ts">
/**
 * Bravo Construction - Professional Landing Page
 * Built with Nuxt 4, Vue 3, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Business Data Source (Single source of truth)
const b = computed(() => live.value || null)

// 3. Normalization Helpers (Defensive Programming)
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// 4. Derived Data
const businessName = computed(() => cleanString(b.value?.title) || 'Bravo Construction')
const category = computed(() => cleanString(b.value?.category) || 'Construction Company')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// 5. SEO & Metadata
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const seoDesc = computed(() => {
  const base = `${businessName.value} is a highly-rated ${category.value.toLowerCase()} in ${city.value}, CA.`
  const services = "Specializing in custom home building, kitchen remodeling, and bathroom renovations."
  const reviews = rating.value ? ` Rated ${rating.value}/5 by our customers.` : ""
  return `${base} ${services}${reviews}`.slice(0, 160)
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 6. Mandatory OG Images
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

// 7. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: safeArray(ranges)[0]?.split('–')[0],
      closes: safeArray(ranges)[0]?.split('–')[1]
    })),
    image: b.value?.thumbnail,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// 8. Component State
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const currentYear = new Date().getFullYear()

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 9. Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@bravoconstruction.com' // Fallback if no email in data
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 10. Navigation Config
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Contact', href: '#contact' }
]

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#1e293b',
    '--brand-dark': '#0f172a',
    '--brand-soft': '#f1f5f9',
    '--brand-ink': '#1e293b',
    '--accent': '#f59e0b'
  }">
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100 transition-all duration-300">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo/Brand Name -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
              Bravo<span class="text-(--accent)">Construction</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
              {{ link.label }}
            </a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center">
            <UButton v-if="phone" :to="`tel:${phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6">
              <template #leading>
                <UIcon name="i-lucide-phone" class="size-4" />
              </template>
              {{ phone }}
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden flex items-center">
            <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                    class="p-2 rounded-md text-slate-600 hover:text-slate-900 focus:outline-hidden"
                    aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href"
               @click="isMobileMenuOpen = false"
               class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900 rounded-lg">
              {{ link.label }}
            </a>
            <div class="pt-4 px-3">
              <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-lg py-4">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-8 items-center">
            <div class="sm:text-center md:max-w-2xl md:mx-auto lg:col-span-6 lg:text-left">
              <UBadge variant="soft" size="lg" class="mb-4 bg-amber-50 text-amber-700 border-amber-100 px-3 py-1 font-semibold rounded-full">
                Professional {{ category }} in Fresno
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight">
                Quality Construction <br />
                <span class="text-(--accent)">Built to Last</span>
              </h1>
              <p class="mt-6 text-lg md:text-xl text-slate-600 text-pretty leading-relaxed">
                Bravo Construction delivers exceptional craftsmanship for custom homes and renovations. From foundations to finishing touches, we build your vision with integrity and precision.
              </p>
              
              <div class="mt-10 flex flex-col sm:flex-row gap-4 sm:justify-center lg:justify-start">
                <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 py-4 shadow-lg rounded-xl transition-all hover:scale-105">
                  Get a Free Estimate
                </UButton>
                <UButton href="#services" variant="outline" size="xl" class="border-slate-300 text-slate-700 hover:bg-slate-50 font-bold px-8 py-4 rounded-xl">
                  Our Services
                </UButton>
              </div>

              <!-- Trust Indicators -->
              <div v-if="rating" class="mt-8 flex items-center gap-4 sm:justify-center lg:justify-start">
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="text-slate-700 font-medium">{{ rating }} / 5 rating based on {{ reviewCount }} reviews</span>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="mt-12 relative sm:max-w-lg sm:mx-auto lg:mt-0 lg:max-w-none lg:mx-0 lg:col-span-6 lg:flex lg:items-center">
              <div class="relative mx-auto w-full rounded-2xl shadow-2xl overflow-hidden aspect-video lg:aspect-square">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="`${businessName} Project`"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&q=80&w=1200'"
                />
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1503387762-592dea58ef23?auto=format&fit=crop&q=80&w=1200"
                  alt="Construction Site"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div v-if="rating">
              <div class="text-3xl font-bold text-slate-900">{{ rating }} ★</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest mt-1">Average Rating</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-slate-900">Fresno</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest mt-1">Locally Owned</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-slate-900">Daily</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest mt-1">6 AM - 9 PM</div>
            </div>
            <div v-if="reviewCount">
              <div class="text-3xl font-bold text-slate-900">{{ reviewCount }}+</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest mt-1">Happy Clients</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="relative h-[400px] lg:h-[600px] rounded-2xl overflow-hidden shadow-xl mb-12 lg:mb-0">
              <img 
                src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=800" 
                alt="Construction professional at work"
                class="w-full h-full object-cover"
                loading="lazy"
              />
              <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-xs p-6 rounded-xl shadow-lg">
                <p class="text-slate-800 font-medium italic">"Great builder"</p>
                <p class="text-slate-500 text-sm mt-2">— Ken Brown, Satisfied Customer</p>
              </div>
            </div>
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Building with Integrity in the heart of Fresno</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                Bravo Construction is a dedicated team of builders and remodelers committed to transforming residential spaces. Based in Fresno, California, we bring local expertise and a passion for quality to every project, whether it's a small bathroom refresh or a complete custom home build.
              </p>
              <p class="mt-4 text-lg text-slate-600 leading-relaxed">
                We pride ourselves on clear communication, adherence to timelines, and meticulous attention to detail. Our mission is to make the construction process as smooth and rewarding as the final result.
              </p>
              
              <div class="mt-10 space-y-4">
                <div v-if="safeArray(b?.about?.[0]?.options).some(o => o.enabled)" class="flex flex-wrap gap-3">
                  <span v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" 
                        class="inline-flex items-center gap-2 px-3 py-1 bg-slate-100 text-slate-700 text-sm font-medium rounded-full">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                    {{ opt.name }}
                  </span>
                </div>
              </div>
              
              <div class="mt-10">
                <UButton href="#contact" class="text-(--brand-ink) font-bold group">
                  Learn more about our process
                  <template #trailing>
                    <UIcon name="i-lucide-arrow-right" class="size-4 transition-transform group-hover:translate-x-1" />
                  </template>
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-extrabold sm:text-4xl">Comprehensive Building Solutions</h2>
            <p class="mt-4 text-slate-400 text-lg">
              We handle every aspect of construction, ensuring a cohesive and high-quality finish for your home.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors">
              <div class="size-12 bg-(--accent) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-6 text-slate-900" />
              </div>
              <h3 class="text-xl font-bold mb-4">Custom Home Building</h3>
              <p class="text-slate-400 leading-relaxed">
                From floor plans to final inspection, we build custom homes tailored to your unique lifestyle and preferences.
              </p>
            </div>

            <div class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors">
              <div class="size-12 bg-(--accent) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-utensils" class="size-6 text-slate-900" />
              </div>
              <h3 class="text-xl font-bold mb-4">Kitchen Remodeling</h3>
              <p class="text-slate-400 leading-relaxed">
                Modernize your kitchen with high-end cabinetry, stone countertops, and layouts designed for modern living.
              </p>
            </div>

            <div class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors">
              <div class="size-12 bg-(--accent) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-bath" class="size-6 text-slate-900" />
              </div>
              <h3 class="text-xl font-bold mb-4">Bathroom Remodeling</h3>
              <p class="text-slate-400 leading-relaxed">
                Transform your bathroom into a personal spa with expert tile work, plumbing, and lighting updates.
              </p>
            </div>
            
            <div v-for="cat in safeArray(b?.categories).filter(c => c !== 'Construction company')" :key="cat"
                 class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors">
              <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-6 text-(--accent)" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ cat }}</h3>
              <p class="text-slate-400 leading-relaxed">
                Expert solutions in {{ cat.toLowerCase() }} delivered with the same Bravo quality guarantee.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 lg:py-32 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Our Work in Progress</h2>
              <p class="mt-4 text-slate-600 text-lg">
                View some of our recent projects and the quality we bring to every job site.
              </p>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in [
              'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=800',
              'https://images.unsplash.com/photo-1516455590571-18256e5bb9ff?auto=format&fit=crop&q=80&w=800',
              'https://images.unsplash.com/photo-1560448204-603b3fc33ddc?auto=format&fit=crop&q=80&w=800',
              'https://images.unsplash.com/photo-1523413651479-597eb2da0ad6?auto=format&fit=crop&q=80&w=800',
              'https://images.unsplash.com/photo-1484154218962-a197022b5858?auto=format&fit=crop&q=80&w=800',
              'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=800'
            ]" :key="idx" class="relative aspect-square rounded-xl overflow-hidden shadow-sm group">
              <img :src="img" alt="Project Portfolio" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Selected Reviews</h2>
            <div class="mt-4 flex flex-col items-center">
              <div class="flex items-center gap-1 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-slate-600 font-medium">Perfect 5.0 rating based on {{ reviewCount }} client reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-slate-200"
                />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name || 'Anonymous Client' }}</h4>
                  <div class="flex gap-0.5 mt-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-amber-400 text-amber-400" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-700 leading-relaxed mb-6 flex-grow italic">
                "{{ review.text_original || review.Description || 'Highly recommended!' }}"
              </blockquote>
              <time v-if="review.When" class="text-xs text-slate-400 uppercase tracking-widest">{{ review.When }}</time>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-16 bg-(--brand) text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute -top-24 -left-24 size-96 border-4 border-white rounded-full"></div>
          <div class="absolute -bottom-24 -right-24 size-96 border-4 border-white rounded-full"></div>
        </div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl font-bold mb-6">Ready to start your next construction project?</h2>
          <p class="text-xl text-slate-300 mb-10">
            Contact Bravo Construction today for a professional consultation and free estimate in the Fresno area.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton href="#contact" size="xl" class="bg-white text-slate-900 hover:bg-slate-100 font-bold px-10 rounded-xl">
              Get Started
            </UButton>
            <UButton v-if="phone" :to="`tel:${phone}`" variant="outline" size="xl" class="border-white text-white hover:bg-white/10 font-bold px-10 rounded-xl">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <!-- Hours Column -->
            <div class="lg:col-span-5 mb-16 lg:mb-0">
              <div class="bg-slate-50 p-8 md:p-10 rounded-3xl border border-slate-100">
                <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--accent)" />
                  Opening Hours
                </h3>
                <div class="space-y-4">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                       class="flex justify-between items-center pb-3 border-b border-slate-200 last:border-0 last:pb-0"
                       :class="{ 'font-bold text-slate-900': todayDay === day }">
                    <span class="flex items-center gap-2">
                      {{ day }}
                      <UBadge v-if="todayDay === day" size="xs" variant="soft" class="bg-emerald-50 text-emerald-700">Today</UBadge>
                    </span>
                    <span class="text-slate-600">{{ safeArray(hours)[0] || 'Closed' }}</span>
                  </div>
                </div>
                <div v-if="b?.complete_address" class="mt-10 pt-8 border-t border-slate-200">
                  <h4 class="font-bold text-slate-900 mb-4">Visit Our Location</h4>
                  <p class="text-slate-600 leading-relaxed">
                    {{ b.complete_address.street }}<br />
                    {{ b.complete_address.city }}, {{ b.complete_address.state }} {{ b.complete_address.postal_code }}
                  </p>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7 h-[400px] lg:h-auto min-h-[450px]">
              <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="w-full h-full rounded-3xl overflow-hidden shadow-inner bg-slate-100 border border-slate-200 relative group">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=es;z=14&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Bravo Construction Location"
                ></iframe>
                <div class="absolute bottom-6 left-6 right-6 lg:left-auto lg:w-72 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 transition-transform group-hover:-translate-y-1">
                  <p class="font-bold text-slate-900 mb-1">Bravo Construction</p>
                  <p class="text-sm text-slate-500 mb-4">{{ city }}, California</p>
                  <UButton 
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
                    target="_blank"
                    block
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
                  >
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-32 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Common Questions</h2>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What areas do you serve?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Bravo Construction primarily serves Fresno, California, including the Roosevelt area and surrounding neighborhoods. We are local builders who understand Central Valley construction needs.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Do you offer free estimates?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Yes, we provide professional estimates for custom homes, kitchen remodels, and bathroom renovations. Contact us through our form or by phone to schedule a consultation.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What are your typical business hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                We are available from 6:00 AM to 9:00 PM daily, including weekends, to accommodate our clients' busy schedules.
              </div>
            </details>
            
            <details v-if="phone" class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">How can I contact the builder directly?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                You can reach us at {{ phone }} or by visiting our location at 2274 S Preuss Ave in Fresno.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <!-- Info Column -->
            <div class="mb-16 lg:mb-0">
              <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Let's talk about your project</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                Whether you're planning a new build or a renovation, we're here to help. Reach out to schedule your free estimate or to ask any questions about our services.
              </p>

              <div class="mt-10 space-y-8">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Call Us</h4>
                    <p class="text-slate-600 mt-1">{{ phone }}</p>
                    <a :href="`tel:${phone}`" class="text-sm font-bold text-(--accent) mt-2 inline-block">Call now</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Office Location</h4>
                    <p class="text-slate-600 mt-1">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Email Us</h4>
                    <p class="text-slate-600 mt-1">{{ b?.emails?.[0] || 'info@bravoconstruction.com' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-100 shadow-xl">
              <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12" aria-live="polite">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Email Ready!</h3>
                <p class="text-slate-600 max-w-sm mb-8">
                  Your email app should have opened with your message. If it didn't, please email us directly at {{ b?.emails?.[0] || 'info@bravoconstruction.com' }}.
                </p>
                <UButton @click="formStatus = 'idle'" class="bg-slate-900 text-white font-bold px-8">
                  Send another message
                </UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <div>
                  <label for="name" class="block text-sm font-bold text-slate-900 mb-2">Full Name *</label>
                  <input
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    placeholder="John Doe"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-slate-50"
                  />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-900 mb-2">Email Address *</label>
                    <input
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-slate-50"
                    />
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-900 mb-2">Phone Number</label>
                    <input
                      id="phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-slate-50"
                    />
                  </div>
                </div>

                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-900 mb-2">Project Details *</label>
                  <textarea
                    id="message"
                    v-model="form.message"
                    required
                    rows="5"
                    maxlength="2000"
                    placeholder="Tell us about your custom home or remodeling project..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-slate-50 resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton
                    type="submit"
                    block
                    size="xl"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-transform hover:scale-[1.02] active:scale-100 disabled:opacity-70"
                    :loading="formStatus === 'sending'"
                  >
                    Prepare Email Enquiry
                  </UButton>
                  <p class="text-center text-xs text-slate-400 mt-4">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-1">
            <span class="text-2xl font-bold text-white tracking-tight">
              Bravo<span class="text-(--accent)">Construction</span>
            </span>
            <p class="mt-6 text-sm text-slate-400 leading-relaxed">
              Professional construction and remodeling services in Fresno, CA. Building quality homes and relationships since 2017.
            </p>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <nav class="flex flex-col gap-3">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm hover:text-white transition-colors">
                {{ link.label }}
              </a>
            </nav>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <div class="text-sm space-y-3">
              <p v-if="address">{{ address }}</p>
              <p v-if="phone">{{ phone }}</p>
              <p>{{ b?.emails?.[0] || 'info@bravoconstruction.com' }}</p>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Service Area</h4>
            <p class="text-sm text-slate-400">
              Serving Fresno, Clovis, and the greater Central Valley region of California.
            </p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
          <p>© {{ currentYear }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
            <a v-if="b?.reviews_link" :href="b.reviews_link" target="_blank" rel="noopener noreferrer" class="hover:text-white">Write a Review</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/95 backdrop-blur-md border-t border-slate-200 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton 
          v-if="phone" 
          :to="`tel:${phone}`" 
          block 
          size="lg" 
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" class="size-5" />
          </template>
          Call
        </UButton>
        <UButton 
          v-if="b?.latitude" 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
          target="_blank" 
          block 
          size="lg" 
          variant="outline"
          class="flex-1 border-slate-200 text-slate-900 font-bold py-4 rounded-xl"
        >
          <template #leading>
            <UIcon name="i-lucide-map-pin" class="size-5" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 */
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
  --accent: #f59e0b;
}

@layer base {
  body {
    @apply antialiased text-slate-900;
  }
}

/* Scroll padding for anchors */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

/* Hide scrollbar for mobile menu when open if needed */
body.menu-open {
  overflow: hidden;
}
</style>
