<template>
  <div class="w-full overflow-hidden">
    <template v-if="isReady">
      <!-- Fade In dari atas -->
      <section 
        ref="section1"
        class=" animate-on-scroll" 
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
        class=" animate-on-scroll" 
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <CustomerData :pageData="PageManagementData" />
      </section>

      <section 
        ref="section2"
        id="AboutPSG" 
        class="animate-on-scroll" 
        data-animation="fade-in-up"
        v-if="isHomePage || isServicesPage"
      >
        <AboutPSG :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionSeamless"
        id="seamlessTool"
        class=" animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <SeamlessTool :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionTestimonials"
        id="customerTestimonials"
        class="animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <CustomerTestimonials :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionSocialHome"
        id="socialHome"
        class=" animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <SocialHome :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionFlexiblePricing"
        id="flexiblePricing"
        class=" animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <FlexiblePricing :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionNewsHome"
        id="newsHomeSection"
        class=" animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
      >
        <NewsHome :pageData="PageManagementData" />
      </section>

      <section 
        ref="sectionCompare"
        id="ComparePlans"
        class=" animate-on-scroll" 
        data-animation="fade-in-up"
        v-if="isPricingPage"
      >
        <ComparePlans :pageData="PageManagementData" />
      </section>

      <section 
        ref="sectionFaq"
        id="AskQuestion"
        class=" animate-on-scroll" 
        data-animation="fade-in-up"
        v-if="isPricingPage"
      >
        <AskQuestion :pageData="PageManagementData" />
      </section>

      <section 
        ref="section3"
        id="OurClients"
        class=" animate-on-scroll" 
        data-animation="zoom-in"
        v-if="isServicesPage"
      >
        <OurClients :pageData="PageManagementData" />
      </section>

      

      <section 
        ref="section5"
        id="serviceBenefit" 
        class="mb-10 animate-on-scroll" 
        data-animation="slide-in-left"
        v-if="isServicesPage"
      >
        <ServiceBenefit :pageData="PageManagementData" />
      </section>

      <section 
        ref="section6"
        id="ctaSupercharge" 
        class=" animate-on-scroll" 
        data-animation="fade-in-up"
        v-if="showSupercharge"
      >
        <SuperchargeCTA :pageData="PageManagementData" />
      </section>

      <section
        ref="sectionLaunchToday"
        id="launchToday"
        class="animate-on-scroll"
        data-animation="fade-in-up"
        v-if="isHomePage"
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
import { onMounted, onUnmounted, ref, nextTick, computed, watch } from 'vue'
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

const HOME_PAGE = 'Home'
const PRICING_PAGE = 'Pricing'
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`
const PRICING_STORAGE_KEY = `customPageData:${PRICING_PAGE}`
const PRICING_TAGS = [
  'compare5',
  'compare_atribut5',
  'compare_button',
  'compare_main5',
  'item5_1',
  'item5_2',
  'item5_3',
  'item5_4',
  'item5_5',
  'item5_6',
  'Item5_1',
  'Item5_2',
  'Item5_3',
  'Item5_4',
  'Item5_5',
  'Item5_6',
  'pricing_compare5',
  'pricing_plan5',
  'pricing_metric5',
  'pricing_feature5'
]

const isHomePage = computed(() => route.name === 'home')
const isServicesPage = computed(() => route.name === 'services')
const isPricingPage = computed(() => route.name === 'pricing')
const showSupercharge = computed(() => isServicesPage.value || isPricingPage.value)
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
const section5 = ref(null)
const section6 = ref(null)
const sectionLaunchToday = ref(null)
const sectionFaq = ref(null)
const sectionSocialHome = ref(null)
const sectionFlexiblePricing = ref(null)
const sectionNewsHome = ref(null)


// Intersection Observer
let observer = null

const getActiveSections = () => [
  section1.value,
  sectionCustomerData.value,
  section2.value,
  sectionSeamless.value,
  sectionTestimonials.value,
  sectionSocialHome.value,
  sectionFlexiblePricing.value,
  sectionNewsHome.value,
  sectionCompare.value,
  sectionFaq.value,
  section3.value,
  section5.value,
  section6.value,
  sectionLaunchToday.value,
].filter(Boolean)

const setupIntersectionObserver = () => {
  if (observer) {
    observer.disconnect()
  }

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

  getActiveSections().forEach(section => {
    section.style.opacity = '0'
    if (section) {
      observer.observe(section)
    }
  })
}

const handleScrollTarget = () => {
  const target = localStorage.getItem('scrollTarget')
  if (!target) return

  const scrollToTarget = () => {
    const el = document.getElementById(target)
    if (el) {
      el.scrollIntoView({ behavior: 'smooth' })
      localStorage.removeItem('scrollTarget')
      return true
    }
    return false
  }

  if (!scrollToTarget()) {
    setTimeout(scrollToTarget, 300)
  }
}

const getLocalData = (key) => {
  if (typeof window === 'undefined') return null
  const raw = localStorage.getItem(key)
  if (!raw) return null
  try {
    return JSON.parse(raw)
  } catch (error) {
    console.warn(`Gagal parse data lokal untuk ${key}:`, error)
    return null
  }
}

const setLocalData = (key, data) => {
  if (typeof window === 'undefined' || !data) return
  try {
    localStorage.setItem(key, JSON.stringify(data))
  } catch (error) {
    console.warn(`Gagal simpan data untuk ${key}:`, error)
  }
}

const mergePricingData = (pricingData) => {
  if (!pricingData || typeof pricingData !== 'object') return
  const merged = { ...PageManagementData.value }
  let hasChanges = false

  PRICING_TAGS.forEach(tag => {
    if (pricingData[tag] !== undefined) {
      merged[tag] = pricingData[tag]
      hasChanges = true
    }
  })

  if (hasChanges) {
    PageManagementData.value = merged
  }
}

const fetchPageData = async (pageName) => {
  try {
    const res = await axios.get(`${API_ENDPOINTS.customPages}?isFrontend=true&page=${pageName}`)
    return res.data?.data || {}
  } catch (err) {
    console.error(`Gagal fetch data halaman ${pageName}:`, err.response?.data || err.message)
    return null
  }
}

const loadHomeData = async () => {
  const localData = getLocalData(HOME_STORAGE_KEY)
  if (localData) {
    PageManagementData.value = localData
  }

  const remoteData = await fetchPageData(HOME_PAGE)
  if (remoteData) {
    PageManagementData.value = remoteData
    setLocalData(HOME_STORAGE_KEY, remoteData)
  }
}

const loadPricingData = async () => {
  const localData = getLocalData(PRICING_STORAGE_KEY)
  if (localData) {
    mergePricingData(localData)
  }

  const remoteData = await fetchPageData(PRICING_PAGE)
  if (remoteData) {
    mergePricingData(remoteData)
    setLocalData(PRICING_STORAGE_KEY, remoteData)
  }
}

const initializeData = async () => {
  await loadHomeData()
  if (isPricingPage.value) {
    await loadPricingData()
  }
  isReady.value = true
  await nextTick()
  setupIntersectionObserver()
  handleScrollTarget()
}

onMounted(async () => {
  await initializeData()
  console.log('📦 DATA PageManagementData:', PageManagementData.value)
})

watch(
  () => route.name,
  async (newName) => {
    if (newName === 'pricing') {
      await loadPricingData()
    }
    await nextTick()
    setupIntersectionObserver()
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
)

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
