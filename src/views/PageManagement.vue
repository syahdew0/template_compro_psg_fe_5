<template>
  <div class="w-full overflow-hidden">
    <template v-if="isReady">
      <!-- Fade In dari atas -->
      <section 
        ref="section1"
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-down"
        id="home"
      >
        <component
          :is="heroComponent"
          :pageData="PageManagementData"
        />
      </section>

      <section 
        ref="sectionCustomerData"
        id="CustomerData" 
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-up"
      >
        <CustomerData :pageData="PageManagementData" />
      </section>

      <section 
        ref="section2"
        id="AboutPSG" 
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-up"
      >
        <AboutPSG :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionSeamless"
        id="seamlessTool"
        class="mb-16 animate-on-scroll"
        data-animation="fade-in-up"
      >
        <SeamlessTool :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionTestimonials"
        id="customerTestimonials"
        class="animate-on-scroll"
        data-animation="fade-in-up"
      >
        <CustomerTestimonials :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionSocialHome"
        id="socialHome"
        class="mb-16 animate-on-scroll"
        data-animation="fade-in-up"
      >
        <SocialHome :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionFlexiblePricing"
        id="flexiblePricing"
        class="mb-16 animate-on-scroll"
        data-animation="fade-in-up"
      >
        <FlexiblePricing :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionNewsHome"
        id="newsHomeSection"
        class="mb-16 animate-on-scroll"
        data-animation="fade-in-up"
      >
        <NewsHome :pageData="PageManagementData" />
      </section>

      <section 
        ref="sectionCompare"
        id="ComparePlans"
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-up"
      >
        <ComparePlans :pageData="PageManagementData" />
      </section>

      <section 
        ref="sectionFaq"
        id="AskQuestion"
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-up"
      >
        <AskQuestion :pageData="PageManagementData" />
      </section>

      <section 
        ref="section3"
        id="OurClients"
        class="mb-16 animate-on-scroll" 
        data-animation="zoom-in"
      >
        <OurClients :pageData="PageManagementData" />
      </section>

      

      <section 
        ref="section5"
        id="serviceBenefit" 
        class="mb-10 animate-on-scroll" 
        data-animation="slide-in-left"
      >
        <ServiceBenefit :pageData="PageManagementData" />
      </section>

      <section 
        ref="section6"
        id="ctaSupercharge" 
        class="mb-16 animate-on-scroll" 
        data-animation="fade-in-up"
      >
        <SuperchargeCTA :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionLaunchToday"
        id="launchToday"
        class="animate-on-scroll"
        data-animation="fade-in-up"
      >
        <LaunchTodayCTA :pageData="PageManagementData" />
      </section>

 
    </template>

    <template v-else>
      <div class="py-20 text-center text-gray-500">Loading...</div>
    </template>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref, nextTick, computed } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api'
import { useRoute } from 'vue-router'

// Import komponen halaman
import KeunggulanPage from '@/components/SliderHome.vue'
import CustomerData from '@/components/CustomerData.vue'
import AboutPSG from '@/components/AboutPSG.vue'
import ComparePlans from '@/components/ComparePlans.vue'
import AskQuestion from '@/components/AskQuestion.vue'
import OurClients from '@/components/OurClients.vue'
import ServiceBenefit from '@/components/ServiceBenefit.vue'
import SuperchargeCTA from '@/components/SuperchargeCTA.vue'
import LaunchTodayCTA from '@/components/LaunchTodayCTA.vue'
import ServiceSection from '@/components/ServiceSection.vue'
import PricingSection from '@/components/PricingSection.vue'
import SeamlessTool from '@/components/SeamlessTool.vue'
import CustomerTestimonials from '@/components/CustomerTestimonials.vue'
import SocialHome from '@/components/SocialHome.vue'
import FlexiblePricing from '@/components/FlexiblePricing.vue'
import NewsHome from '@/components/NewsHome.vue'


// State utama
const PageManagementData = ref({})
const isReady = ref(false)
const route = useRoute()
const isServicesPage = computed(() => route.name === 'services')
const isPricingPage = computed(() => route.name === 'pricing')
const heroComponent = computed(() => {
  if (isPricingPage.value) return PricingSection
  if (isServicesPage.value) return ServiceSection
  return KeunggulanPage
})

// Refs untuk sections
const section1 = ref(null)
const sectionCustomerData = ref(null)
const section2 = ref(null)
const sectionSeamless = ref(null)
const sectionTestimonials = ref(null)
const sectionCompare = ref(null)
const section3 = ref(null)
const section4 = ref(null)
const section5 = ref(null)
const section6 = ref(null)
const sectionLaunchToday = ref(null)
const sectionFaq = ref(null)
const section7 = ref(null)
const section8 = ref(null)
const sectionSocialHome = ref(null)
const sectionFlexiblePricing = ref(null)
const sectionNewsHome = ref(null)


// Intersection Observer
let observer = null

const setupIntersectionObserver = () => {
  const options = {
    root: null,
    rootMargin: '100px',
    threshold: 0.05
  }

  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const animation = entry.target.getAttribute('data-animation')
        const sectionId = entry.target.id || 'unknown'
        
        console.log(`🎬 Animating section: ${sectionId} with ${animation}`)
        
        if (animation) {
          // Pastikan element visible dulu
          entry.target.style.opacity = '0'
          
          // Trigger reflow
          void entry.target.offsetWidth
          
          // Add animation class
          entry.target.classList.add(`animate-${animation}`)

          // Cleanup after animation complete
          setTimeout(() => {
            entry.target.style.opacity = '1'
            observer.unobserve(entry.target)
          }, 1100) // Lebih lama dari durasi animasi terpanjang
        }
      }
    })
  }, options)

  // Observe semua sections
  const sections = [
    section1.value,
    sectionCustomerData.value,
    section2.value,
    sectionSeamless.value,
    sectionTestimonials.value,
    sectionCompare.value,
    section3.value,
    section4.value,
    section5.value,
    section6.value,
    sectionLaunchToday.value,
    sectionFaq.value,
    section7.value,
    section8.value,
    sectionSocialHome.value,
    sectionFlexiblePricing.value,
    sectionNewsHome.value,
  ]

  sections.forEach(section => {
    if (section) {
      observer.observe(section)
    }
  })
}

onMounted(async () => {
  // Ambil dari localStorage dulu
  const localData = localStorage.getItem('customPageData:Home')
  if (localData) {
    PageManagementData.value = JSON.parse(localData)
  }

  try {
    // Coba fetch terbaru dari API
    const res = await axios.get(`${API_ENDPOINTS.customPages}?isFrontend=true&page=Home`)
    const dataByTag = res.data?.data || {}
    PageManagementData.value = dataByTag
    localStorage.setItem('customPageData:Home', JSON.stringify(dataByTag))
  } catch (err) {
    console.error('Gagal fetch data halaman:', err.response?.data || err.message)
  } finally {
    isReady.value = true

    // Setup Intersection Observer setelah DOM ready
    nextTick(() => {
      setupIntersectionObserver()

      // Scroll ke target jika ada
      const target = localStorage.getItem('scrollTarget')
      if (target) {
        const el = document.getElementById(target)
        if (el) {
          el.scrollIntoView({ behavior: 'smooth' })
          localStorage.removeItem('scrollTarget')
        } else {
          // Retry sekali lagi jika belum muncul
          setTimeout(() => {
            const retryEl = document.getElementById(target)
            if (retryEl) {
              retryEl.scrollIntoView({ behavior: 'smooth' })
              localStorage.removeItem('scrollTarget')
            }
          }, 300)
        }
      }
    })
  }

  console.log('📦 DATA PageManagementData:', PageManagementData.value)
})

onUnmounted(() => {
  // Cleanup observer
  if (observer) {
    observer.disconnect()
  }
})
</script>

<style scoped>
/* Default state - hidden */
.animate-on-scroll {
  opacity: 0;
  will-change: transform, opacity;
  min-height: 10px; /* Prevent collapse */
}

/* Fade In Down */
@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-down {
  animation: fadeInDown 0.8s ease-out forwards;
}

/* Slide In Left */
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.animate-slide-in-left {
  animation: slideInLeft 0.8s ease-out forwards;
}

/* Zoom In */
@keyframes zoomIn {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.animate-zoom-in {
  animation: zoomIn 0.8s ease-out forwards;
}

/* Slide In Right */
@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.animate-slide-in-right {
  animation: slideInRight 0.8s ease-out forwards;
}

/* Fade In Up */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fadeInUp 0.8s ease-out forwards;
}

/* Rotate In */
@keyframes rotateIn {
  from {
    opacity: 0;
    transform: rotate(-10deg) scale(0.9);
  }
  to {
    opacity: 1;
    transform: rotate(0) scale(1);
  }
}

.animate-rotate-in {
  animation: rotateIn 0.8s ease-out forwards;
}

/* Bounce In */
@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.5) translateY(20px);
  }
  50% {
    opacity: 1;
    transform: scale(1.05) translateY(-5px);
  }
  70% {
    transform: scale(0.95) translateY(0);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.animate-bounce-in {
  animation: bounceIn 1s ease-out forwards;
  opacity: 1 !important; /* Force visibility after animation */
}

/* Slide Up */
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-slide-up {
  animation: slideUp 0.8s ease-out forwards;
  opacity: 1 !important; /* Force visibility after animation */
}

/* Scale In */
@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.5);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.animate-scale-in {
  animation: scaleIn 0.8s ease-out forwards;
}
</style>
