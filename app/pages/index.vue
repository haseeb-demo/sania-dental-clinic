<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Sania Dental Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 332 3607605')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Main Mehmoodabad Rd, near Alnaz Biryani, Block 6 P.E.C.H.S., Karachi, 75460, Pakistan')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizRating = computed(() => Number(b.value?.review_rating) || 5)
const bizReviewCount = computed(() => Number(b.value?.review_count) || 2)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional dental services at ${bizTitle.value} in ${bizAddress}. Expert care, trusted patient reviews, and low-cost treatments. Book your appointment today.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Professional dental care at ${bizTitle.value} in ${bizCity}. Highly rated dental treatments with exceptional patient satisfaction.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional dental services at ${bizTitle.value}. Clean, friendly, and affordable oral healthcare.`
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
    name: `${bizTitle.value} - ${bizCategory.value}`
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: bizTitle.value,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || bizAddress.value,
      addressLocality: bizCity,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75460',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8525279,
      longitude: Number(b.value?.longitude) || 67.0654827
    },
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleFormSubmit() {
  formError.value = ''
  if (formWebsite.value.trim() !== '') {
    formStatus.value = 'success'
    return
  }
  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const msg = formMessage.value.trim()

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (under 100 characters).'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    return
  }
  if (!msg || msg.length > 2000) {
    formError.value = 'Please enter a message (under 2000 characters).'
    return
  }

  const emailTo = safeArray<string>(b.value?.emails)[0] || 'info@saniadental.pk'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${msg}`)

  window.location.href = `mailto:${emailTo}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const reviewsList = computed(() => {
  const userReviews = safeArray<any>(b.value?.user_reviews)
  const extReviews = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...userReviews, ...extReviews]
  const seen = new Set<string>()
  const unique = []
  for (const r of combined) {
    const id = r.review_id || r.Name + r.When
    if (!seen.has(id)) {
      seen.add(id)
      const desc = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
      if (desc) {
        unique.push({
          name: cleanString(r.Name) || 'Valued Patient',
          rating: Number(r.Rating) || 5,
          text: desc,
          date: cleanString(r.published_at)?.split('T')[0] || r.When || 'Recent',
          picture: cleanString(r.ProfilePicture)
        })
      }
    }
  }
  return unique
})

const hoursRecord = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh as Record<string, string[]>
})

const mapEmbedUrl = computed(() => {
  const lat = Number(b.value?.latitude) || 24.8525279
  const lon = Number(b.value?.longitude) || 67.0654827
  return `https://maps.google.com/maps?q=${lat},${lon}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const mapExternalUrl = computed(() => {
  return cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress.value)}`
})
</script>

<template>
  <div style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;" class="min-h-dvh bg-white text-slate-800 antialiased selection:bg-sky-100 selection:text-sky-900">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-sky-700">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl transition-transform group-hover:scale-105">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-lg text-slate-900 tracking-tight block leading-tight">{{ bizTitle }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ bizCategory }} in {{ bizCity }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-sky-600 transition-colors">About</a>
          <a href="#services" class="hover:text-sky-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-sky-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-sky-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-sky-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-sky-600 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-sky-600 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-sky-600" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-5 py-2.5 shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-sky-600">FAQ</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-50 font-semibold text-slate-800">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-sky-600" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton @click="mobileMenuOpen = false" to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden bg-gradient-to-b from-sky-50/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-sky-100/80 text-sky-800 text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-sky-700 text-sky-700" />
                <span>{{ bizRating }} Star Rated Practice • {{ bizReviewCount }} Patient Reviews</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance">
                Professional Dental Care at <span class="text-(--brand)">{{ bizTitle }}</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Dedicated dental healthcare services located conveniently in {{ bizCity }}. Experience gentle, affordable, and expert patient care tailored to your oral health needs.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton to="#contact" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md text-base transition-transform hover:scale-105">
                  Book an Appointment
                </UButton>
                <a :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white border border-slate-200 text-slate-700 hover:bg-slate-50 font-semibold text-base transition-colors shadow-xs">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-sky-600" />
                  <span>Call {{ bizPhone }}</span>
                </a>
              </div>
              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 text-xs text-slate-500 font-medium">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600" />
                  <span>Low Cost Care</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600" />
                  <span>Experienced Doctors</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600" />
                  <span>Convenient Location</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-sky-200 to-indigo-100 rounded-3xl blur-xl opacity-70 -z-10"></div>
                <div class="bg-white p-3 rounded-2xl shadow-xl border border-slate-100">
                  <div v-if="bizThumbnail" class="aspect-4/3 w-full overflow-hidden rounded-xl bg-slate-100 relative">
                    <img 
                      :src="bizThumbnail" 
                      :alt="bizTitle" 
                      class="w-full h-full object-cover" 
                      loading="eager" 
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="$event.target.style.display = 'none'"
                    />
                  </div>
                  <div v-else class="aspect-4/3 w-full bg-slate-50 rounded-xl flex flex-col items-center justify-center p-6 text-center text-slate-400">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-sky-500 mb-2 stroke-1" />
                    <span class="text-sm font-medium text-slate-600">{{ bizTitle }}</span>
                  </div>
                  <div class="p-4 flex items-center justify-between">
                    <div>
                      <p class="font-semibold text-slate-900 text-sm">Professional Clinic</p>
                      <p class="text-xs text-slate-500">{{ bizAddress }}</p>
                    </div>
                    <UBadge color="info" variant="soft" class="bg-sky-50 text-sky-700 font-medium">Open Daily</UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50/50">
              <div class="flex items-center justify-center gap-1 text-amber-500 mb-1">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                <span class="font-bold text-lg text-slate-900">{{ bizRating }}.0</span>
              </div>
              <p class="text-xs text-slate-500 font-medium">Patient Satisfaction Score</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/50">
              <div class="flex items-center justify-center gap-1 text-sky-600 mb-1">
                <UIcon name="i-lucide-users" class="w-5 h-5" />
                <span class="font-bold text-lg text-slate-900">{{ bizReviewCount }}</span>
              </div>
              <p class="text-xs text-slate-500 font-medium">Verified Google Reviews</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/50">
              <div class="flex items-center justify-center gap-1 text-emerald-600 mb-1">
                <UIcon name="i-lucide-tag" class="w-5 h-5" />
                <span class="font-bold text-lg text-slate-900">Affordable</span>
              </div>
              <p class="text-xs text-slate-500 font-medium">Low-Cost Quality Care</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/50">
              <div class="flex items-center justify-center gap-1 text-indigo-600 mb-1">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                <span class="font-bold text-lg text-slate-900">{{ bizCity }}</span>
              </div>
              <p class="text-xs text-slate-500 font-medium">Accessible Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Located in {{ bizCity }}, {{ bizTitle }} provides dependable dental treatments tailored to your oral health requirements. Patients frequently highlight our attentive doctor service and accessible, low-cost treatments.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Quality Doctor Service</h3>
                    <p class="text-sm text-slate-500">Dedicated professionals focused on patient comfort and reliable dental solutions.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Transparent & Low Cost</h3>
                    <p class="text-sm text-slate-500">Affordable pricing structure ensuring accessible oral healthcare for everyone in the community.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Convenient Access</h3>
                    <p class="text-sm text-slate-500">Easily reachable location with convenient hours to fit your busy schedule.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-100 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Practice Quick Facts</h3>
                <div class="divide-y divide-slate-200">
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-slate-500 font-medium">Practice Name</span>
                    <span class="font-semibold text-slate-900">{{ bizTitle }}</span>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-slate-500 font-medium">Category</span>
                    <span class="font-semibold text-slate-900">{{ bizCategory }}</span>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-slate-500 font-medium">Phone Enquiries</span>
                    <span class="font-semibold text-sky-600">{{ bizPhone }}</span>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-slate-500 font-medium">Address</span>
                    <span class="font-semibold text-slate-900 text-right max-w-xs">{{ bizAddress }}</span>
                  </div>
                </div>
                <UButton to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-slate-50/60 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Professional Dental Services</h2>
            <p class="text-slate-600 text-base">Expert oral healthcare delivered with precision, care, and affordability.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Consultation</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive oral examinations, diagnostic checks, and preventive dental guidance to maintain your long-term dental health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Treatments</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Reliable clinical treatments tailored to relieve discomfort, restore functionality, and enhance your overall dental wellness.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Oral Health Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional advice, routine maintenance, and gentle patient-focused procedures designed for all age groups.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Why Patients Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Dedicated Care You Can Trust</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">01</div>
              <h3 class="text-lg font-bold text-slate-900">Patient-First Service</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                As highlighted by our patient reviews, our doctor service focuses on creating a comfortable and welcoming environment for every individual.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">02</div>
              <h3 class="text-lg font-bold text-slate-900">Cost-Effective Treatments</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We believe high-quality dental care should be accessible to everyone, maintaining low-cost options without compromising on clinical standards.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center font-bold">03</div>
              <h3 class="text-lg font-bold text-slate-900">Accessible Location</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Conveniently situated on Main Mehmoodabad Road in Block 6 P.E.C.H.S., Karachi, making your dental visits hassle-free.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">Ready to prioritize your dental health?</h2>
          <p class="text-sky-100 text-lg max-w-2xl mx-auto text-pretty">
            Contact {{ bizTitle }} today to schedule an appointment or enquire about our professional services.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-2">
            <UButton to="#contact" class="bg-white hover:bg-slate-100 text-sky-900 font-semibold px-8 py-4 rounded-xl shadow-md text-base">
              Book Appointment Now
            </UButton>
            <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-sky-700 hover:bg-sky-800 text-white font-semibold text-base transition-colors">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>Call {{ bizPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-slate-50/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Selected Reviews</h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ bizRating }}.0</span>
              <span class="text-slate-500 text-sm">({{ bizReviewCount }} Google reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(review, index) in reviewsList" :key="index" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-sky-100 text-sky-700 flex items-center justify-center font-bold text-sm overflow-hidden">
                      <img v-if="review.picture" :src="review.picture" :alt="review.name" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="$event.target.style.display = 'none'" />
                      <span v-else>{{ review.name.charAt(0) }}</span>
                    </div>
                    <div>
                      <h3 class="font-semibold text-slate-900 text-sm">{{ review.name }}</h3>
                      <p class="text-xs text-slate-400">{{ review.date }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm italic leading-relaxed">
                  "{{ review.text }}"
                </p>
              </div>
              <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Patient Review</span>
                <span class="text-sky-600 font-medium">Google</span>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-slate-500 py-8">
            <p>No written reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Clinic Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Opening Hours</h2>
            <p class="text-slate-600 text-base">Visit us during our weekly operational hours.</p>
          </div>

          <div v-if="hoursRecord" class="bg-slate-50 rounded-3xl p-8 border border-slate-100 shadow-xs">
            <div class="divide-y divide-slate-200">
              <div v-for="(times, day) in hoursRecord" :key="day" class="py-4 flex items-center justify-between text-sm sm:text-base" :class="{'font-semibold text-sky-900 bg-sky-50/50 px-4 rounded-xl': activeDay === day}">
                <div class="flex items-center gap-2">
                  <span class="text-slate-900 font-medium">{{ day }}</span>
                  <UBadge v-if="activeDay === day" color="info" variant="soft" class="text-xs bg-sky-100 text-sky-800">Today</UBadge>
                </div>
                <div class="text-slate-600 text-right">
                  <span v-for="(timeSlot, idx) in times" :key="idx" class="block">{{ timeSlot }}</span>
                </div>
              </div>
            </div>
            <div class="mt-8 pt-6 border-t border-slate-200 text-center text-xs text-slate-500">
              Timezone: {{ b.timezone || 'Asia/Karachi' }} • Hours are subject to change. Please call ahead to confirm availability.
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            <p>Opening hours information is currently unavailable. Please call us directly.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-slate-50/60 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Location</h2>
            <p class="text-slate-600 text-base">{{ bizAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-slate-100 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-lg">Address</h3>
                  <p class="text-slate-600 text-sm mt-1 leading-relaxed">{{ bizAddress }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-lg">Phone</h3>
                  <p class="text-slate-600 text-sm mt-1">{{ bizPhone }}</p>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 w-full py-3.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[420px] rounded-3xl overflow-hidden border border-slate-200 shadow-xs bg-slate-100">
              <iframe 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-base">Find quick answers about visiting {{ bizTitle }}.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-all open:bg-white open:shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none text-base">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="text-slate-600 text-sm mt-4 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ bizPhone }} or by using our contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-all open:bg-white open:shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none text-base">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="text-slate-600 text-sm mt-4 leading-relaxed">
                We are located at {{ bizAddress }}. You can view our exact location map in the Location section above.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-all open:bg-white open:shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none text-base">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="text-slate-600 text-sm mt-4 leading-relaxed">
                We are open daily with morning and evening sessions (10 AM–1:30 PM and 5–9:30 PM). Please check the Opening Hours section for specific daily details.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 transition-all open:bg-white open:shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none text-base">
                <span>Are your treatments affordable?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="text-slate-600 text-sm mt-4 leading-relaxed">
                Yes, patient reviews highlight our low cost and high-quality doctor service, ensuring accessible oral healthcare for our community.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-slate-50/60 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Contact {{ bizTitle }}</h2>
            <p class="text-slate-600 text-base">Reach out to us for appointments, enquiries, or dental consultations.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Details -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Information</h3>
                
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Phone</p>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-slate-900 hover:text-sky-600 transition-colors">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Location</p>
                    <p class="text-sm font-semibold text-slate-900">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Operational Hours</p>
                    <p class="text-sm font-semibold text-slate-900">Daily: 10 AM–1:30 PM, 5–9:30 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-xs">
                <form @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium border border-rose-100">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-6 rounded-2xl bg-emerald-50 text-emerald-800 space-y-2 border border-emerald-100" aria-live="polite">
                    <h3 class="font-bold text-base flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-emerald-600" />
                      <span>Email App Prepared Successfully</span>
                    </h3>
                    <p class="text-sm text-emerald-700 leading-relaxed">
                      Your email application should have opened with your message ready to send. If it did not open automatically, you can contact us directly at <span class="font-semibold">info@saniadental.pk</span> or call <span class="font-semibold">{{ bizPhone }}</span>.
                    </p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-rose-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your name" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="Your phone number" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message / Enquiry <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      maxlength="2000"
                      rows="4" 
                      placeholder="How can we help you with your dental care?" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm resize-none"
                    ></textarea>
                  </div>

                  <div class="space-y-3 pt-2">
                    <button 
                      type="submit" 
                      class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base transition-colors shadow-sm flex items-center justify-center gap-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="w-4 h-4" />
                      <span>Send Enquiry</span>
                    </button>
                    <p class="text-xs text-slate-400 text-center">
                      This form opens your email app with your message ready to send.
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-sky-600 text-white flex items-center justify-center font-bold text-base">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-bold text-white text-lg tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Professional dental healthcare services in {{ bizCity }}. Dedicated to providing affordable, reliable, and gentle oral care for all patients.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-white text-sm">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li class="text-slate-400">{{ bizAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#contact" class="hover:text-slate-400 transition-colors">Privacy Policy</a>
            <a href="#contact" class="hover:text-slate-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a :href="`tel:${bizPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-sky-600" />
        <span>Call Now</span>
      </a>
      <UButton to="#contact" class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl shadow-xs text-center justify-center text-sm">
        Book Visit
      </UButton>
    </div>
  </div>
</template>
