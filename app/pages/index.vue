<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "ZAHID DENTAL CLINIC",
  category: "Dentist",
  categories: ["Dentist"],
  address: "2/93,Opposite Cardiac Emergency Hospital,near shama shopping center,Shah, Faisal Colony # 2, Karachi., Shah Faisal Colony 2 Shah Faisal Colony, Shah Faisal Town, 75230, Pakistan",
  complete_address: {
    street: "2/93,Opposite Cardiac Emergency Hospital,near shama shopping center,Shah, Faisal Colony # 2, Karachi.",
    city: "Shah Faisal Town",
    postal_code: "75230",
    country: "PK",
    borough: "Block 2 Shah Faisal Colony 2 Shah Faisal Colony"
  },
  phone: "+92 332 5059626",
  review_count: 8,
  review_rating: 4.4,
  latitude: 24.881673,
  longitude: 67.145727,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcGtTX9gAmJWA1-TROQqDz4LcVBuEg2mA_pznqeGNtGrya3dUQACQtRuUFc2CTMenfdAqnGakC1hKIVwzuyYJCzsqyp1699ylFLKngzxuCk1zZQc3afQhnxjMm0zSRknQtc0OGlkTu_wPI=w408-h499-k-no",
  open_hours: {
    Monday: ["7–10:30 PM"],
    Tuesday: ["7–10:30 PM"],
    Wednesday: ["7–10:30 PM"],
    Thursday: ["7–10:30 PM"],
    Friday: ["7–10:30 PM"],
    Saturday: ["7–10:30 PM"],
    Sunday: ["Closed"]
  },
  user_reviews: [
    {
      Name: "Tahir Iqbal",
      Rating: 4,
      Description: "Totally satisfied with services . Highly recommend you people to be there for quality care and 100% hygienic procedures .",
      published_at: "2023-02-23T07:14:23.105997Z",
      review_id: "1"
    },
    {
      Name: "Mohammad Ibtehaj",
      Rating: 5,
      Description: "Dr.Zahid is well known for his dentistry in Karachi.His services are just awesome.",
      published_at: "2017-07-21T13:54:36.586Z",
      review_id: "2"
    },
    {
      Name: "Aimal Bashir",
      Rating: 5,
      Description: "his service are awesome",
      published_at: "2018-02-19T13:45:02.305Z",
      review_id: "3"
    },
    {
      Name: "M.Babar Mansoor",
      Rating: 5,
      Description: "Very Very Excellent Practice",
      published_at: "2018-08-17T07:25:24.477343Z",
      review_id: "4"
    }
  ]
})

const businessTitle = computed(() => b.value?.title || 'Zahid Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dentist')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const businessPhone = computed(() => b.value?.phone || '+92 332 5059626')
const businessAddress = computed(() => b.value?.address || 'Shah Faisal Colony, Karachi')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional dental care services at ${businessTitle.value} in ${businessCity.value}. Dedicated to quality dental health, hygienic procedures, and patient comfort.`,
  ogTitle: `${businessTitle.value} | Professional Dentist`,
  ogDescription: `Quality dental care and hygienic procedures in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional dental care services in ${businessCity.value}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  if (!formName.value.trim() || !formEmail.value.trim() || !formMessage.value.trim()) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(formEmail.value.trim())) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@example.com' // fallback since emails is null
  const subject = encodeURIComponent(`Enquiry from ${formName.value.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${formName.value.trim()}\nEmail: ${formEmail.value.trim()}\nPhone: ${formPhone.value.trim() || 'N/A'}\n\nMessage:\n${formMessage.value.trim()}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoLink
  formStatus.value = 'success'
}

const mobileMenuOpen = ref(false)
const todayWeekday = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  const timeZone = b.value?.timezone || undefined
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone, weekday: 'long' })
    todayWeekday.value = formatter.format(d)
  } catch {
    todayWeekday.value = days[d.getDay()]
  }
})

const activeTab = ref('general')

const faqs = [
  {
    q: "What are your operating hours?",
    a: "We are open Monday through Saturday from 7:00 PM to 10:30 PM. We are closed on Sundays."
  },
  {
    q: "Do you offer hygienic dental procedures?",
    a: "Yes, patient safety and 100% hygienic procedures are our top priorities."
  },
  {
    q: "Where is the clinic located?",
    a: "We are located at 2/93, Opposite Cardiac Emergency Hospital, near Shama Shopping Center, Shah Faisal Colony #2, Karachi."
  },
  {
    q: "How can I book an appointment or ask a question?",
    a: "You can call us directly at " + businessPhone.value + " or use our online contact form to send us a direct message."
  }
]

useSchemaOrg([
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: businessPhone.value,
    address: {
      streetAddress: b.value?.complete_address?.street || businessAddress.value,
      addressLocality: businessCity.value,
      postalCode: b.value?.complete_address?.postal_code || '75230',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 24.881673,
      longitude: b.value?.longitude || 67.145727
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '19:00',
        closes: '22:30'
      }
    ]
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-500 selection:text-white" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-slate-900 leading-tight">{{ businessTitle }}</span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-4 py-2 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) hover:bg-(--brand) hover:text-white transition-all shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            {{ businessPhone }}
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">FAQ</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a :href="`tel:${businessPhone}`" class="w-full flex items-center justify-center px-4 py-3 rounded-xl font-semibold bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call {{ businessPhone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-8 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
                <span>100% Hygienic Procedures</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
                Professional Dental Care in <span class="text-(--brand)">{{ businessCity }}</span>
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Welcome to <span class="font-semibold text-slate-800">{{ businessTitle }}</span>. Led by experienced dental professionals delivering quality patient care, reliable treatments, and a safe, welcoming environment.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-md shadow-cyan-900/10 flex items-center gap-2">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
                <a :href="`tel:${businessPhone}`" class="px-6 py-3.5 rounded-xl font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-all flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-slate-500" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="pt-6 border-t border-slate-100 flex items-center gap-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-slate-700">
                  <span class="font-bold text-slate-900">{{ b.review_rating }}</span> out of 5 stars
                  <span class="text-slate-400 mx-2">•</span>
                  <span class="text-slate-500">{{ b.review_count || 0 }} Verified Patient Reviews</span>
                </div>
              </div>

            </div>

            <!-- Hero Image / Visual Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-r from-cyan-500/10 to-teal-500/10 rounded-3xl blur-xl -z-10"></div>
                <div class="bg-white p-3 rounded-2xl shadow-xl border border-slate-100">
                  <div class="aspect-4/3 rounded-xl overflow-hidden bg-slate-100 relative">
                    <img 
                      v-if="b?.thumbnail" 
                      :src="b.thumbnail" 
                      :alt="businessTitle"
                      class="w-full h-full object-cover object-center"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-6 text-center">
                      <UIcon name="i-lucide-stethoscope" class="w-16 h-16 mb-2 opacity-80" />
                      <span class="font-bold text-lg">{{ businessTitle }}</span>
                    </div>
                  </div>
                  
                  <!-- Quick Info Card Inside Hero -->
                  <div class="mt-4 p-4 rounded-xl bg-slate-50 border border-slate-100 grid grid-cols-2 gap-4 text-sm">
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Category</span>
                      <span class="font-semibold text-slate-800">{{ businessCategory }}</span>
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Location</span>
                      <span class="font-semibold text-slate-800 truncate block">{{ businessCity }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-900 text-white py-8 border-y border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-cyan-400 font-semibold">Specialization</div>
              <div class="text-lg font-bold text-slate-100">General & Clinical Dentistry</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-cyan-400 font-semibold">Hygiene Standard</div>
              <div class="text-lg font-bold text-slate-100">100% Hygienic</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-cyan-400 font-semibold">Patient Rating</div>
              <div class="text-lg font-bold text-slate-100">{{ b?.review_rating || '4.4' }} / 5.0 Rating</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-cyan-400 font-semibold">Today Status</div>
              <div class="text-lg font-bold text-slate-100">Evening Hours Available</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="w-4 h-4 text-(--brand)" />
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Committed to Gentle, Quality Dental Care
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Located conveniently in {{ businessCity }}, <span class="font-semibold text-slate-800">{{ businessTitle }}</span> provides trusted dental services focused on patient comfort and rigorous hygiene protocols.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                Patients consistently highlight our commitment to clean procedures, professional expertise, and a welcoming clinic environment. Whether you need routine preventative care, scaling and cleaning, or consultation, our practice is equipped to support your dental health.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle" class="w-6 h-6 text-(--brand) mb-2" />
                  <h3 class="font-bold text-slate-900 mb-1">Quality Care</h3>
                  <p class="text-sm text-slate-500">Focused on thorough assessments and treatments.</p>
                </div>
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6 text-(--brand) mb-2" />
                  <h3 class="font-bold text-slate-900 mb-1">100% Hygienic</h3>
                  <p class="text-sm text-slate-500">Strict sanitation standards for every patient.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-100 p-8 rounded-3xl border border-slate-200/60 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Practice Information</h3>
                
                <ul class="space-y-4 text-sm text-slate-700">
                  <li class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                    </div>
                    <div>
                      <span class="font-semibold block text-slate-900">Address</span>
                      <span class="text-slate-600">{{ businessAddress }}</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="w-4 h-4" />
                    </div>
                    <div>
                      <span class="font-semibold block text-slate-900">Phone Number</span>
                      <a :href="`tel:${businessPhone}`" class="text-(--brand) hover:underline font-medium">{{ businessPhone }}</a>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand) shrink-0 mt-0.5">
                      <UIcon name="i-lucide-clock" class="w-4 h-4" />
                    </div>
                    <div>
                      <span class="font-semibold block text-slate-900">Operating Schedule</span>
                      <span class="text-slate-600">Monday – Saturday: 7:00 PM – 10:30 PM</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-200">
                  <a href="#contact" class="w-full py-3 px-4 rounded-xl font-semibold bg-slate-900 text-white hover:bg-slate-800 transition-colors flex items-center justify-center gap-2">
                    <span>Get in Touch</span>
                    <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-slate-700 text-xs font-semibold uppercase tracking-wider border border-slate-200">
              <UIcon name="i-lucide-stethoscope" class="w-4 h-4 text-(--brand)" />
              <span>Dental Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Care Solutions
            </h2>
            <p class="text-lg text-slate-600">
              Dedicated professional care tailored to maintaining your oral hygiene and dental wellbeing.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Preventative Dentistry</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Regular check-ups, professional teeth cleaning, and preventative guidance to protect your teeth and gums from decay.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Clinical Treatments</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert restorative and general dental procedures performed under strict 100% hygienic protocols for your peace of mind.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Patient Consultation</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional advice and personalized treatment plans designed to address your individual dental health needs.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="w-4 h-4 text-(--brand)" />
                <span>Why Patients Choose Us</span>
              </div>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Trusted by Patients in Karachi
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Our patients frequently mention our clean environment, friendly and professional service, and reliable expertise in dentistry.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors">
                  Schedule a Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">100% Hygienic Procedures</h3>
                <p class="text-sm text-slate-600">Strict adherence to sanitation protocols ensuring complete patient safety during all clinical care.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Experienced Leadership</h3>
                <p class="text-sm text-slate-600">Well-known dentistry practice in Karachi providing reliable, high-quality patient outcomes.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-thumbs-up" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Satisfied Patients</h3>
                <p class="text-sm text-slate-600">Consistently praised by patients for awesome service, quality care, and professional dedication.</p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg">Convenient Evening Hours</h3>
                <p class="text-sm text-slate-600">Open six days a week from 7:00 PM to 10:30 PM to accommodate your busy evening schedule.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready for Quality Dental Care?
          </h2>
          <p class="text-cyan-100 max-w-2xl mx-auto text-lg">
            Contact us today to schedule your visit or inquire about our services. We are here to help you maintain a healthy, confident smile.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a :href="`tel:${businessPhone}`" class="px-8 py-4 rounded-xl font-bold bg-white text-(--brand-ink) hover:bg-slate-100 transition-colors shadow-lg flex items-center gap-2">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a href="#contact" class="px-8 py-4 rounded-xl font-bold bg-cyan-800 text-white hover:bg-cyan-900 transition-colors border border-cyan-700 flex items-center gap-2">
              <UIcon name="i-lucide-mail" class="w-5 h-5" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-slate-700 text-xs font-semibold uppercase tracking-wider border border-slate-200">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-current" />
                <span>Patient Feedback</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-lg text-slate-600">
                Read what our patients have to say about their experience at {{ businessTitle }}.
              </p>
            </div>

            <div v-if="b?.review_rating" class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex items-center gap-6 shrink-0">
              <div class="text-center">
                <span class="text-4xl font-extrabold text-slate-900 block">{{ b.review_rating }}</span>
                <div class="flex items-center gap-1 text-amber-500 my-1 justify-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="text-xs text-slate-400 font-medium">{{ b.review_count || 0 }} reviews</span>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-white p-8 rounded-2xl shadow-xs border border-slate-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400">{{ review.When || 'Verified Patient' }}</span>
                </div>
                <p class="text-slate-700 text-base leading-relaxed italic">
                  "{{ review.Description || review.text_original || 'Quality care and professional service.' }}"
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ (review.Name || 'Patient').charAt(0) }}
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Patient' }}</h3>
                  <span class="text-xs text-slate-500">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="w-4 h-4 text-(--brand)" />
                <span>Operating Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                When We Are Open
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                We maintain convenient evening operating hours to fit your schedule. Plan your visit accordingly.
              </p>

              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center">
                    <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block">Weekly Availability</span>
                    <span class="text-sm text-slate-500">Monday through Saturday</span>
                  </div>
                </div>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Please feel free to call ahead to confirm availability or book your appointment time.
                </p>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-900 text-white p-8 rounded-3xl shadow-xl space-y-6">
                <h3 class="text-xl font-bold border-b border-slate-800 pb-4 flex items-center justify-between">
                  <span>Clinic Hours</span>
                  <span class="text-xs font-normal text-cyan-400 uppercase tracking-wider">Timezone: Asia/Karachi</span>
                </h3>

                <div class="space-y-3">
                  <div 
                    v-for="(times, day) in (b?.open_hours || {})" 
                    :key="day"
                    class="flex items-center justify-between py-2.5 border-b border-slate-800/80 text-sm"
                    :class="{ 'text-cyan-400 font-semibold': todayWeekday === day }"
                  >
                    <span class="flex items-center gap-2">
                      <span>{{ day }}</span>
                      <span v-if="todayWeekday === day" class="text-[10px] bg-cyan-500/20 text-cyan-300 px-2 py-0.5 rounded-full uppercase">Today</span>
                    </span>
                    <span class="font-medium">
                      {{ Array.isArray(times) ? times.join(', ') : times }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-slate-700 text-xs font-semibold uppercase tracking-wider border border-slate-200">
              <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand)" />
              <span>Our Location</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Visit Our Clinic in Karachi
            </h2>
            <p class="text-lg text-slate-600">
              {{ businessAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900">Clinic Directions & Contact</h3>
              
              <div class="space-y-4 text-sm text-slate-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-slate-900">Complete Address</span>
                    <span>{{ businessAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-slate-900">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="text-(--brand) hover:underline font-medium">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-slate-900">Landmark Reference</span>
                    <span>Opposite Cardiac Emergency Hospital, near Shama Shopping Center, Shah Faisal Colony #2.</span>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a 
                  :href="b?.link || 'https://www.google.com/maps'" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full py-3 px-4 rounded-xl font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe / Embed -->
            <div class="lg:col-span-7 h-[400px] rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-slate-200">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 font-medium">
                Map coordinates currently unavailable.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="w-4 h-4 text-(--brand)" />
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-slate-600">
              Find quick answers regarding our practice, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>{{ faq.q }}</span>
                <span class="w-8 h-8 rounded-full bg-white border border-slate-200 flex items-center justify-center text-slate-500 group-open:rotate-180 transition-transform shrink-0">
                  <UIcon name="i-lucide-chevron-down" class="w-4 h-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed pt-4 border-t border-slate-200/60">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-500/10 text-cyan-400 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-mail" class="w-4 h-4" />
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
                Contact Our Clinic
              </h2>
              <p class="text-slate-300 text-base leading-relaxed">
                Have questions about our dental services or want to inquire about a visit? Reach out via phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4 text-sm">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800 border border-slate-700">
                  <div class="w-10 h-10 rounded-lg bg-cyan-500/20 text-cyan-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block text-xs uppercase tracking-wider text-slate-400 font-semibold">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="font-bold text-white hover:underline text-base">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800 border border-slate-700">
                  <div class="w-10 h-10 rounded-lg bg-cyan-500/20 text-cyan-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block text-xs uppercase tracking-wider text-slate-400 font-semibold">Location</span>
                    <span class="font-bold text-white text-sm">{{ businessCity }}, Pakistan</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Card -->
            <div class="lg:col-span-7 bg-white text-slate-900 p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-800">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-slate-600 mb-6">Fill out the form below to prepare an enquiry message directly in your email application.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-4">
                  <div class="space-y-1.5">
                    <label for="name" class="block text-sm font-semibold text-slate-700">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Tahir Iqbal"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="tahir@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Write your enquiry or appointment request here..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                  Your email application should have opened with your message ready. If it did not, please call us directly at {{ businessPhone }}.
                </div>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 rounded-xl font-bold bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-md shadow-cyan-900/10 flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                >
                  <UIcon name="i-lucide-send" class="w-4 h-4" />
                  <span>Send Enquiry via Email App</span>
                </button>

                <p class="text-xs text-slate-500 text-center pt-2">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <span class="font-bold text-lg text-white block">{{ businessTitle }}</span>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental care and 100% hygienic clinical procedures in {{ businessCity }}.
            </p>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm uppercase tracking-wider block">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm uppercase tracking-wider block">Contact Info</span>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li class="leading-relaxed">{{ businessAddress }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="font-semibold text-white text-sm uppercase tracking-wider block">Schedule</span>
            <p class="text-sm">Monday – Saturday: 7:00 PM – 10:30 PM</p>
            <p class="text-sm text-slate-500">Sunday: Closed</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#" class="hover:text-slate-400 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-slate-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a :href="`tel:${businessPhone}`" class="flex-1 py-3 px-4 rounded-xl font-bold bg-(--brand) text-white text-center shadow-sm flex items-center justify-center gap-2 text-sm">
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl font-bold bg-slate-900 text-white text-center shadow-sm flex items-center justify-center gap-2 text-sm">
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
