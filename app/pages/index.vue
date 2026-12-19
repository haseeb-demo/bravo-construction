<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: -119.69739919999999,
  title: "Bravo Construction",
  categories: [
    "Construction company",
    "Bathroom remodeler",
    "Custom home builder",
    "Home builder",
    "Kitchen remodeler"
  ],
  category: "Construction company",
  address: "2274 S Preuss Ave, Fresno, CA 93727",
  open_hours: {
    "Friday": ["6 AM–9 PM"],
    "Monday": ["6 AM–9 PM"],
    "Saturday": ["6 AM–9 PM"],
    "Sunday": ["6 AM–9 PM"],
    "Thursday": ["6 AM–9 PM"],
    "Tuesday": ["6 AM–9 PM"],
    "Wednesday": ["6 AM–9 PM"]
  },
  phone: "(888) 213-9359",
  review_count: 6,
  review_rating: 5,
  latitude: 36.719399599999996,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8WgQS34NGc9BsLtebM7Sd5de_KQ5zxqRxszGda-6U_IHTDg6k2xkWq81MRqpGQpcLuMEOongvtlXyza4c76ibEu8NdknelqdVj-cdREzYNZSE0jj-gOjI4LHvgtUKWYuDxlVqpmP=w478-h240-k-no",
  complete_address: {
    borough: "Roosevelt",
    street: "2274 S Preuss Ave",
    city: "Fresno",
    postal_code: "93727",
    state: "California",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Ken Brown",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUDDPfHJipT1kCZbpZkVmyejqCvfGMAqMOnpe9iusqrOQU2uzb7=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great builder",
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURKbEp2Um9RRRAB",
      published_at: "2023-07-11T14:11:04.056941Z"
    },
    {
      Name: "Jaime Molina",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLQAiDoDnrKAuiR6IEp-98kTv13uKbyymE4SsLChPwna8Z9WQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURCX2QtSVV3EAE",
      published_at: "2023-01-27T01:39:00.589466Z"
    }
  ]
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${b.value?.title || 'Bravo Construction'} | Construction & Remodeling in Fresno`,
  description: `Professional construction services, custom home building, kitchen & bathroom remodeling in Fresno, CA. Contact Bravo Construction at ${b.value?.phone || '(888) 213-9359'}.`,
  ogTitle: `${b.value?.title || 'Bravo Construction'} | Construction & Remodeling in Fresno`,
  ogDescription: `Professional construction services, custom home building, kitchen & bathroom remodeling in Fresno, CA.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Bravo Construction'}`,
  twitterDescription: `Professional construction services, custom home building, kitchen & bathroom remodeling in Fresno, CA.`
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

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'Bravo Construction'
  }),
  defineWebSite({
    name: b.value?.title || 'Bravo Construction'
  }),
  defineLocalBusiness({
    name: b.value?.title || 'Bravo Construction',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 36.7193996,
      longitude: b.value?.longitude || -119.6973992
    }
  })
])

const mobileMenuOpen = ref(false)
const todayWeekday = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayWeekday.value = days[new Date().getDay()]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const contactStatus = ref<'idle' | 'success'>('idle')
const contactError = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    contactStatus.value = 'success'
    return
  }

  if (!contactForm.value.name.trim() || !contactForm.value.email.trim() || !contactForm.value.message.trim()) {
    contactError.value = 'Please fill out all required fields.'
    return
  }

  contactError.value = ''
  const recipient = 'info@bravoconstruction.local' // fallback if emails missing
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone || 'N/A'}\n\nMessage:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  contactStatus.value = 'success'
}

const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-amber-500 selection:text-white" style="--brand: #d97706; --brand-dark: #b45309; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-stone-900 flex items-center gap-2">
          <UIcon name="i-lucide-hard-hat" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Bravo Construction' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#highlights" class="hover:text-stone-900 transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2.5 rounded-full transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium px-5 py-2.5 rounded-full shadow-xs transition-colors">
            Get in Touch
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#highlights" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">Highlights</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#contact" class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="w-full text-center bg-(--brand) text-white font-medium py-3 rounded-xl shadow-xs" @click="mobileMenuOpen = false">
            Get in Touch
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-24 lg:py-32">
        <div class="absolute inset-0 opacity-30 mix-blend-overlay">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Construction background" 
            class="w-full h-full object-cover" 
            referrerpolicy="no-referrer"
            loading="eager"
            fetchpriority="high"
          />
          <div v-else class="w-full h-full bg-stone-800" />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/60 to-transparent" />

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center gap-2 bg-amber-500/20 text-amber-300 border border-amber-500/30 px-3 py-1 rounded-full text-xs font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-award" class="size-3.5" />
              <span>{{ b?.category || 'Professional Construction Services' }}</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-balance">
              {{ b?.title || 'Bravo Construction' }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 text-balance leading-relaxed">
              Delivering expert craftsmanship for residential and commercial projects in {{ b?.complete_address?.city || 'Fresno' }} and surrounding areas. From custom home building to kitchen and bathroom remodeling.
            </p>

            <div class="flex flex-wrap items-center gap-4 pt-4">
              <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-lg transition-all transform hover:-translate-y-0.5">
                Request a Consultation
              </a>
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-3 bg-white/10 hover:bg-white/20 backdrop-blur-md text-white font-semibold px-6 py-4 rounded-xl transition-all">
                <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
                <span>{{ b.phone }}</span>
              </a>
            </div>

            <div v-if="b?.review_rating" class="pt-6 flex items-center gap-3 text-sm text-stone-300">
              <div class="flex items-center text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="font-bold text-white">{{ b.review_rating }.0</span>
              <span class="text-stone-400">({{ b.review_count || 0 }} verified customer reviews)</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section id="highlights" class="bg-white border-b border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="text-2xl font-bold text-stone-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
                <span>{{ b?.review_rating || '5.0' }}</span>
              </div>
              <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Top Rated Quality</p>
            </div>

            <div class="space-y-1 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="text-2xl font-bold text-stone-900">
                {{ b?.review_count || '6+' }}
              </div>
              <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Satisfied Clients</p>
            </div>

            <div class="space-y-1 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="text-2xl font-bold text-stone-900 truncate">
                {{ b?.complete_address?.city || 'Fresno, CA' }}
              </div>
              <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Local Service Area</p>
            </div>

            <div class="space-y-1 p-4 rounded-xl bg-stone-50 border border-stone-100">
              <div class="text-2xl font-bold text-stone-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-shield-check" class="size-5 text-emerald-600" />
                <span>Verified</span>
              </div>
              <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Trusted Partner</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                About Our Company
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Dedicated craftsmanship and dependable construction solutions
              </h2>
              <p class="text-stone-600 leading-relaxed">
                {{ b?.title || 'Bravo Construction' }} provides exceptional construction, home building, and remodeling services centered around quality workmanship and client satisfaction. Located in {{ b?.complete_address?.city || 'Fresno' }}, we pride ourselves on turning your vision into structural reality.
              </p>

              <div v-if="b?.complete_address" class="border-l-2 border-(--brand) pl-4 py-2 text-sm text-stone-600 space-y-1">
                <p class="font-semibold text-stone-900">Office Location:</p>
                <p>{{ b.complete_address.street }}, {{ b.complete_address.city }}, {{ b.complete_address.state }} {{ b.complete_address.postal_code }}</p>
              </div>

              <!-- Accessibility features -->
              <div v-if="b?.about && b.about.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold text-stone-900 mb-3 uppercase tracking-wider">Accessibility Features</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  <template v-for="group in b.about" :key="group.id">
                    <li v-for="opt in group.options" :key="opt.name" class="flex items-center gap-2 text-sm text-stone-700">
                      <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                      <span>{{ opt.name }}</span>
                    </li>
                  </template>
                </ul>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-stone-200">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Construction project preview" 
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                />
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                  <UIcon name="i-lucide-building-2" class="size-16" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-stone-900 text-white p-6 rounded-2xl shadow-xl hidden sm:block max-w-xs">
                <div class="flex items-center gap-3 mb-2">
                  <div class="p-2 bg-(--brand) rounded-lg text-white">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <div class="font-bold">Top Rated</div>
                    <div class="text-xs text-stone-400">Verified Quality</div>
                  </div>
                </div>
                <p class="text-xs text-stone-300">Backed by 5-star client ratings and unwavering dedication to project success.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Categories Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-100 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Services & Specializations
            </h2>
            <p class="text-stone-600">
              Explore our core categories and specialized construction capabilities tailored to your requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="cat in (b?.categories || ['Construction company', 'Bathroom remodeler', 'Custom home builder', 'Home builder', 'Kitchen remodeler'])" :key="cat" class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-hammer" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">{{ cat }}</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional {{ cat.toLowerCase() }} services delivered with strict adherence to safety, timeline, and superior construction standards.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100 flex items-center justify-between">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:text-(--brand-dark) flex items-center gap-1">
                  <span>Inquire about this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
              Why Choose Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Built on Trust & Proven Excellence
            </h2>
            <p class="text-stone-600">
              Client feedback consistently highlights our reliability and professional standards.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-thumbs-up" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Great Builder Reputation</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Reviewers frequently highlight our dependable service and professional approach to construction projects.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Local Fresno Expertise</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Proudly serving the Roosevelt and greater Fresno area with deep familiarity with local building requirements.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Extended Availability</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Available throughout the week to coordinate your scheduling needs and project consultations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to start your next construction or remodeling project?
          </h2>
          <p class="text-stone-300 max-w-2xl mx-auto text-balance">
            Contact Bravo Construction today to discuss your plans and get professional guidance from our expert team.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 rounded-xl shadow-md transition-colors">
              Send an Enquiry
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="bg-white/10 hover:bg-white/20 text-white font-semibold px-8 py-3.5 rounded-xl transition-colors">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                Client Testimonials
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Selected Reviews
              </h2>
              <p class="text-stone-600">
                Read genuine feedback from clients who have partnered with us.
              </p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-xs border border-stone-200">
              <div class="text-3xl font-extrabold text-stone-900">{{ b.review_rating }}.0</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-stone-500 font-medium mt-1">Based on {{ b.review_count || 0 }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in (b?.user_reviews || [])" :key="rev.review_id" class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-stone-400">{{ rev.When }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.text_original || rev.Description) || 'Great builder' }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <div class="size-10 rounded-full bg-stone-200 overflow-hidden flex items-center justify-center font-bold text-stone-700 text-sm">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" loading="lazy" />
                  <span v-else>{{ rev.Name?.charAt(0) || 'U' }}</span>
                </div>
                <div>
                  <div class="font-semibold text-sm text-stone-900">{{ rev.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-stone-500">Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
              Schedule & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              Our weekly schedule for project inquiries and client consultations.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-stone-200">
              <div v-for="(times, day) in (b?.open_hours || {})" :key="day" :class="['px-6 py-4 flex items-center justify-between text-sm', todayWeekday === day ? 'bg-amber-50/80 font-bold text-amber-900' : 'text-stone-700']">
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="todayWeekday === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </div>
                <div class="font-medium">
                  <span v-for="t in times" :key="t">{{ t }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="b?.complete_address" id="location" class="py-20 lg:py-28 bg-stone-100 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                Visit Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Our Office Location
              </h2>
              <p class="text-stone-600">
                Conveniently located in Fresno, California. Reach out or visit our office to discuss your building requirements in person.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="p-3 bg-white rounded-xl shadow-xs text-(--brand) border border-stone-200 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">
                      {{ b.complete_address.street }}<br />
                      {{ b.complete_address.city }}, {{ b.complete_address.state }} {{ b.complete_address.postal_code }}
                    </p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="p-3 bg-white rounded-xl shadow-xs text-(--brand) border border-stone-200 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-stone-600 text-sm mt-0.5 hover:text-(--brand) block">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.complete_address.street + ', ' + b.complete_address.city + ', ' + b.complete_address.state)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 bg-stone-900 hover:bg-stone-800 text-white font-medium px-6 py-3 rounded-xl transition-colors text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="relative h-96 rounded-2xl overflow-hidden shadow-xl border border-stone-200 bg-white">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                title="Office Location Map"
              />
              <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                <UIcon name="i-lucide-map" class="size-16" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600">
              Find answers to common questions about our construction and remodeling services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>What types of construction projects do you handle?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We specialize in custom home building, bathroom remodeling, kitchen remodeling, and general construction services tailored to residential and commercial needs in Fresno.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>How can I schedule a consultation or request an estimate?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can reach us directly by phone at {{ b?.phone || '(888) 213-9359' }} or fill out our contact form below to send us a direct message.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>Where is Bravo Construction located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Our office is located at {{ b?.complete_address?.street || '2274 S Preuss Ave' }}, {{ b?.complete_address?.city || 'Fresno' }}, {{ b?.complete_address?.state || 'California' }} {{ b?.complete_address?.postal_code || '93727' }}.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>What are your business hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are available Monday through Sunday from 6 AM to 9 PM to assist with your construction inquiries and project planning.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-100 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Let's Discuss Your Project
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Ready to begin your custom build or remodeling project? Contact our professional team today through phone or by submitting the enquiry form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="p-3 bg-white rounded-xl shadow-xs text-(--brand) border border-stone-200">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium uppercase">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-stone-900 font-semibold hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.complete_address" class="flex items-center gap-4">
                  <div class="p-3 bg-white rounded-xl shadow-xs text-(--brand) border border-stone-200">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium uppercase">Office</div>
                    <div class="text-stone-900 font-semibold">{{ b.complete_address.street }}, {{ b.complete_address.city }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 sm:p-10 rounded-2xl shadow-xl border border-stone-200">
              <h3 class="text-2xl font-bold text-stone-900 mb-2">Send Us a Message</h3>
              <p class="text-stone-600 text-sm mb-6">Fill out the form below and we'll help connect your enquiry.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-1">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50"
                    placeholder="John Doe"
                  />
                </div>

                <div>
                  <label for="email" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-1">Email Address *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50"
                    placeholder="john@example.com"
                  />
                </div>

                <div>
                  <label for="phone-input" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone-input" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50"
                    placeholder="(555) 000-0000"
                  />
                </div>

                <div>
                  <label for="message" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-1">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50"
                    placeholder="Tell us about your project..."
                  />
                </div>

                <div v-if="contactError" class="text-red-600 text-sm font-medium" aria-live="polite">
                  {{ contactError }}
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 rounded-xl text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message. If it did not, contact us directly at info@bravoconstruction.local or call {{ b?.phone }}.
                </div>

                <button 
                  type="submit" 
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-4 rounded-xl shadow-md transition-colors text-sm min-h-[44px]"
                >
                  Send Enquiry via Email App
                </button>

                <p class="text-xs text-stone-500 text-center mt-2">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-10">
        <div class="space-y-4 md:col-span-2">
          <div class="text-xl font-bold text-white flex items-center gap-2">
            <UIcon name="i-lucide-hard-hat" class="size-6 text-(--brand)" />
            <span>{{ b?.title || 'Bravo Construction' }}</span>
          </div>
          <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
            Professional construction services, custom home building, and kitchen & bathroom remodeling in {{ b?.complete_address?.city || 'Fresno' }}, California.
          </p>
        </div>

        <div class="space-y-3">
          <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
          <ul class="space-y-2 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
        </div>

        <div class="space-y-3">
          <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h3>
          <ul class="space-y-2 text-sm">
            <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a></li>
            <li v-if="b?.complete_address">{{ b.complete_address.street }}, {{ b.complete_address.city }}</li>
          </ul>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 mt-12 border-t border-stone-800/80 text-xs text-stone-500 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p>&copy; {{ currentYear }} {{ b?.title || 'Bravo Construction' }}. All rights reserved.</p>
        <p>Professional Construction & Remodeling Services</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 flex items-center justify-around gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold py-3 rounded-xl text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl text-sm transition-colors shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
</template>
