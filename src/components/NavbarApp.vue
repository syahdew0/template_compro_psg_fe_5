<template>
  <nav 
    class="fixed top-0 left-0 right-0 w-full z-50 transition-all duration-300"
    :class="isScrolled ? 'drop-shadow-md bg-white' : 'bg-white'"
  >
    <div class="flex items-center justify-between px-6 md:px-10 py-4 lg:px-16">
      <!-- Logo & Title -->
      <div class="flex items-center space-x-3 cursor-pointer" @click="navigateHome">
        <img v-if="logoUrl" :src="logoUrl" alt="Logo" class="h-8 w-auto" />
        <p class="text-lg md:text-xl font-semibold text-gray-900">
          {{ title }}
        </p>
      </div>

      <!-- Desktop Menu (Centered) -->
      <div class="hidden lg:flex items-center justify-center flex-1 mx-8">
        <div class="flex items-center space-x-1">
          <button
            v-for="menu in menus"
            :key="menu.id"
            @click="navigateOrScroll(menu)"
            class="relative text-base font-medium px-5 py-2.5 transition-all duration-200 rounded-full"
            :class="isActiveMenu(menu) ? 'text-emerald-700 bg-gray-100' : 'text-gray-700 hover:bg-gray-100'"
          >
            {{ menu.title }}
          </button>
        </div>
      </div>
      
      <!-- CTA Buttons (Desktop) -->
      <div class="hidden lg:flex items-center space-x-3">
        <button
          v-if="contactButton.text"
          @click="handleContactClick"
          class="text-gray-700 text-sm font-medium px-5 py-2.5 transition-all duration-200 hover:text-gray-900"
        >
          {{ contactButton.text }}
        </button>
        <button
          v-if="ctaButton.text"
          @click="handleCtaClick"
          class="bg-emerald-800 text-white text-sm font-medium px-6 py-2.5 rounded-lg transition-all duration-200 hover:bg-emerald-900"
        >
          {{ ctaButton.text }}
        </button>
      </div>

      <!-- Hamburger Button -->
      <button
        class="lg:hidden relative w-10 h-10 flex flex-col justify-center items-center focus:outline-none"
        @click.stop="toggleMenu"
        aria-label="Toggle menu"
      >
        <span
          class="block h-0.5 w-6 bg-gray-900 rounded transition-all duration-300 absolute"
          :class="menuOpen ? 'rotate-45' : '-translate-y-2'"
        ></span>
        <span
          class="block h-0.5 w-6 bg-gray-900 rounded transition-all duration-300"
          :class="menuOpen ? 'opacity-0' : ''"
        ></span>
        <span
          class="block h-0.5 w-6 bg-gray-900 rounded transition-all duration-300 absolute"
          :class="menuOpen ? '-rotate-45' : 'translate-y-2'"
        ></span>
      </button>
    </div>

    <!-- Mobile Overlay -->
    <transition name="fade">
      <div
        v-if="menuOpen"
        class="fixed inset-0 bg-black/50 z-40 lg:hidden"
        @click="closeMenu"
      ></div>
    </transition>

    <!-- Mobile Menu -->
    <transition name="slide">
      <div
        v-if="menuOpen"
        class="fixed top-0 right-0 h-screen w-80 bg-white shadow-2xl z-50 lg:hidden overflow-y-auto"
      >
        <!-- Close Button -->
        <div class="flex justify-end p-6">
          <button
            @click="closeMenu"
            class="text-gray-900 hover:text-gray-600 transition-colors"
            aria-label="Close menu"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <div class="flex flex-col px-6 space-y-2 pb-6">
          <button
            v-for="menu in menus"
            :key="menu.id"
            @click="handleMobileClick(menu)"
            class="text-left text-gray-900 text-lg font-normal py-4 px-4 border-b border-gray-200 transition-all hover:bg-gray-50"
          >
            {{ menu.title }}
          </button>

          <!-- Mobile CTA Buttons -->
          <div class="flex flex-col space-y-3 pt-6">
            <button
              v-if="contactButton.text"
              @click="handleMobileContactClick"
              class="text-center text-gray-700 text-base font-medium py-3 px-4 border border-gray-300 rounded-lg hover:bg-gray-50"
            >
              {{ contactButton.text }}
            </button>
            <button
              v-if="ctaButton.text"
              @click="handleMobileCtaClick"
              class="text-center bg-emerald-800 text-white text-base font-medium py-3 px-4 rounded-lg hover:bg-emerald-900"
            >
              {{ ctaButton.text }}
            </button>
          </div>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick, watchEffect } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import axios from 'axios'
import { API_ENDPOINTS, API_URL } from '@/config/api'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const router = useRouter()
const route = useRoute()
const menuOpen = ref(false)
const menus = ref([])
const logoUrl = ref('')
const title = ref('Pasifik Sukses Gemilang')
const siteDescription = ref('Mitra Sukses Bersama')
const contactButton = ref({
  text: 'Contact sales',
  link: '#valuableBusiness',
  icon: ''
})
const ctaButton = ref({
  text: 'Free trial',
  link: '#',
  icon: ''
})
const websiteId = 1
const isScrolled = ref(false)

// Handle scroll event
const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
}

// Check if menu is active
const isActiveMenu = (menu) => {
  if (!menu?.path) return false
  
  if (menu.path.startsWith('#')) {
    return false // Hash links tidak perlu active state
  }
  
  return route.path === menu.path
}

// Parse helper
function parse(data) {
  if (!data) return {}
  if (typeof data === 'object') return data
  
  try {
    return JSON.parse(data)
  } catch (e) {
    console.warn('Failed to parse data:', e)
    return {}
  }
}

// Get item by tag
function getItemByTag(tag, allData) {
  if (!allData) return null
  
  const foundKey = Object.keys(allData).find(k => 
    k.toLowerCase() === String(tag).toLowerCase()
  )
  
  if (!foundKey) {
    console.log(`Tag "${tag}" not found in pageData`)
    return null
  }
  
  const section = allData[foundKey]
  
  if (!section) return null

  const parseItem = (item) => {
    const parsed = parse(item)
    if (parsed.items) {
      return parse(parsed.items)
    }
    return parsed
  }
  
  return Array.isArray(section) 
    ? section.map(parseItem) 
    : [parseItem(section)]
}

// Toggle menu
const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
  document.body.style.overflow = menuOpen.value ? 'hidden' : ''
}

// Close menu
const closeMenu = () => {
  menuOpen.value = false
  document.body.style.overflow = ''
}

// Scroll to element
const scrollToElement = (id) => {
  nextTick(() => {
    const el = document.getElementById(id)
    if (el) {
      el.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
  })
}

// Navigate to home when clicking brand
const navigateHome = () => {
  if (route.path !== '/') {
    router.push('/')
  } else {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

// Navigate or scroll
const navigateOrScroll = (menu) => {
  if (!menu?.path) return

  if (menu.path.startsWith('#')) {
    const targetId = menu.path.slice(1)

    if (!targetId) {
      window.scrollTo({ top: 0, behavior: 'smooth' })
      return
    }

    if (route.path !== '/') {
      localStorage.setItem('scrollTarget', targetId)
      router.push('/')
    } else {
      scrollToElement(targetId)
    }
  } else {
    router.push(menu.path)
  }
}

// Mobile click handler
const handleMobileClick = (menu) => {
  closeMenu()
  navigateOrScroll(menu)
}

// Contact button handlers
const handleContactClick = () => {
  if (contactButton.value.link.startsWith('#')) {
    const targetId = contactButton.value.link.slice(1)
    if (route.path !== '/') {
      localStorage.setItem('scrollTarget', targetId)
      router.push('/')
    } else {
      scrollToElement(targetId)
    }
  } else {
    window.open(contactButton.value.link, '_blank')
  }
}

const handleMobileContactClick = () => {
  closeMenu()
  handleContactClick()
}

// CTA button handlers
const handleCtaClick = () => {
  if (ctaButton.value.link.startsWith('#')) {
    const targetId = ctaButton.value.link.slice(1)
    if (route.path !== '/') {
      localStorage.setItem('scrollTarget', targetId)
      router.push('/')
    } else {
      scrollToElement(targetId)
    }
  } else {
    window.open(ctaButton.value.link, '_blank')
  }
}

const handleMobileCtaClick = () => {
  closeMenu()
  handleCtaClick()
}

// Join URL helper
const joinUrl = (base, path) => {
  if (!path) return base
  return base.replace(/\/+$/, '') + '/' + String(path).replace(/^\/+/, '')
}

// Fetch logo
const fetchLogo = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.settingLogo)
    const raw = res?.data || {}
    
    const candidate =
      raw.logo ||
      raw.icon ||
      raw.value ||
      raw?.data?.logo ||
      raw?.data?.icon ||
      raw?.data?.value ||
      ''

    if (candidate) {
      logoUrl.value = String(candidate).startsWith('http')
        ? candidate
        : joinUrl(API_URL, candidate)
    }
  } catch (err) {
    console.error('Error fetch logo:', err)
  }
}

// Fetch site settings
const fetchSiteSettings = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.siteSettingsPublic(websiteId))
    const settings = res.data?.settings || res.data?.data || res.data
    
    if (settings) {
      title.value = settings.title || settings.site_title || title.value
      siteDescription.value = settings.site_description || settings.description || siteDescription.value
    }
  } catch (err) {
    console.error('Error fetch site settings:', err)
  }
}

// Fetch menu
const fetchMenu = async () => {
  try {
    const groupSlug = window.MENU_GROUP_SLUG || 'main'
    console.log('Fetching menu for group:', groupSlug)
    
    const res = await axios.get(API_ENDPOINTS.menuListByGroup(groupSlug))
    console.log('Menu API response:', res.data)

    menus.value = (res.data?.data || res.data || [])
      .sort((a, b) => {
        if (a.order !== b.order) return a.order - b.order
        return a.id - b.id
      })
      .map((m) => ({
        ...m,
        path: m.path || m.link || '/',
        title: m.title || 'Tanpa Judul',
        target: m.open_in_new_tab ? '_blank' : '_self',
      }))
    
    console.log('Menu berhasil dimuat:', menus.value)
  } catch (err) {
    console.error('Error fetch menu:', err)
  }
}

// Watch pageData untuk CTA buttons
watchEffect(() => {
  const allData = props.pageData || {}
  
  // Contact button dari contact_us2
  const contactUs2Data = getItemByTag('contact_us2', allData)
  
  if (contactUs2Data && contactUs2Data.length > 0) {
    const data = contactUs2Data[0]
    
    const extracted = {
      text: data.title || data.text || data.name || 'Contact sales',
      link: data.link || data.content || data.url || '#valuableBusiness',
      icon: data.icon || data.image || ''
    }
    
    if (extracted.icon && !extracted.icon.startsWith('http')) {
      extracted.icon = joinUrl(API_URL, extracted.icon)
    }
    
    contactButton.value = {
      text: extracted.text,
      link: extracted.link,
      icon: extracted.icon
    }
    
    console.log('Contact button updated:', contactButton.value)
  }

  // CTA button dari cta_button (opsional, sesuaikan dengan tag di CMS Anda)
  const ctaButtonData = getItemByTag('cta_button', allData)
  
  if (ctaButtonData && ctaButtonData.length > 0) {
    const data = ctaButtonData[0]
    
    const extracted = {
      text: data.title || data.text || data.name || 'Free trial',
      link: data.link || data.content || data.url || '#',
      icon: data.icon || data.image || ''
    }
    
    if (extracted.icon && !extracted.icon.startsWith('http')) {
      extracted.icon = joinUrl(API_URL, extracted.icon)
    }
    
    ctaButton.value = {
      text: extracted.text,
      link: extracted.link,
      icon: extracted.icon
    }
    
    console.log('CTA button updated:', ctaButton.value)
  }
})

onMounted(async () => {
  window.addEventListener('scroll', handleScroll)

  await fetchLogo()
  await fetchSiteSettings()
  await fetchMenu()

  const scrollTarget = localStorage.getItem('scrollTarget')
  if (scrollTarget) {
    nextTick(() => {
      scrollToElement(scrollTarget)
      localStorage.removeItem('scrollTarget')
    })
  }
})

onUnmounted(() => {
  document.body.style.overflow = ''
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
nav {
  font-family: 'Inter', sans-serif;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  transform: translateX(100%);
}
</style>
