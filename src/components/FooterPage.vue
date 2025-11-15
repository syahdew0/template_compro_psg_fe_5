<template>
  <footer class="bg-[#022f24] text-white px-6 py-20 relative overflow-hidden">
    <div class="absolute inset-0 opacity-30 pointer-events-none">
      <div class="absolute -bottom-10 -right-8 w-52 h-52 rounded-full bg-emerald-500 blur-3xl"></div>
      <div class="absolute top-10 left-10 w-44 h-44 rounded-full bg-lime-400/40 blur-3xl"></div>
    </div>

    <div class="max-w-7xl mx-auto relative lg:min-h-[300px]">
      <div class="flex flex-col gap-14 lg:flex-row lg:items-center">
        <!-- Company Info -->
        <div class="lg:w-1/3 space-y-6">
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center">
              <img
                v-if="psg5?.icon"
                :src="getImage(psg5.icon)"
                alt="company icon"
                class="w-7 h-7 object-contain"
              />
              <svg v-else viewBox="0 0 40 40" fill="none" class="w-7 h-7 text-white">
                <circle cx="13" cy="20" r="13" fill="currentColor" />
                <circle cx="27" cy="20" r="13" fill="currentColor" />
              </svg>
            </div>
            <div>
              <p class="text-xl font-semibold">{{ psg5?.title || 'Sierra' }}</p>
            </div>
          </div>
          <p class="text-base text-white/70 leading-relaxed max-w-sm">
            {{ psg5?.content }}
          </p>

        </div>

        <!-- Navigation Columns -->
        <div class="flex-1 grid grid-cols-2 sm:grid-cols-3 gap-10 text-sm">
          <div v-for="(column, colIndex) in groupedNavlinks" :key="'col-' + colIndex" class="space-y-4">
            <p class="text-base font-semibold text-white">{{ column.title }}</p>
            <ul class="space-y-3">
              <li v-for="(item, itemIndex) in column.items" :key="'item-' + itemIndex">
                <a
                  :href="item.link || '#'"
                  class="flex items-center gap-3 text-white/70 hover:text-white transition-colors"
                >
                  <span>{{ item.title }}</span>
                  <span
                    v-if="isHiringLink(item.title)"
                    class="px-3 py-0.5 text-xs rounded-full bg-lime-400 text-emerald-900 font-semibold"
                  >
                    Hiring
                  </span>
                </a>
              </li>
            </ul>
          </div>
        </div>

        <!-- Newsletter CTA -->
        <div class="lg:w-1/3 space-y-6">
          <p class="text-lg font-semibold">{{ footerCtaTitle }}</p>
          <form class="flex flex-col gap-3 sm:flex-row" @submit.prevent="handleEmailSubmit">
            <input
              type="email"
              placeholder="Email"
              v-model="email"
              class="flex-1 rounded-full bg-white/10 text-white placeholder-white/50 px-5 py-3 focus:outline-none focus:ring-2 focus:ring-lime-300/70"
            />
            <button
              type="submit"
              class="rounded-full bg-lime-400 text-emerald-900 font-semibold px-6 py-3 hover:bg-lime-300 transition-colors"
            >
              {{ footerButton.title }}
            </button>
          </form>
          <p v-if="emailError" class="text-sm text-red-300">{{ emailError }}</p>
        </div>
      </div>

      <div class="mt-20 lg:mt-28 border-t border-white/20 pt-6 flex flex-col gap-4 text-sm text-white/60 md:flex-row md:items-center md:justify-between">
        <p v-if="footerCopyright">
          {{ footerCopyright }}
        </p>
        <p v-else>Sasico, 2025 © All rights reserved</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { API_ENDPOINTS } from '@/config/api'

const navlink5 = ref([])
const footerCopyright = ref('')
const psg5 = ref(null)
const footerCtaTitle = ref('')
const footerButton = ref({ title: '', link: '#' })
const email = ref('')
const emailError = ref('')

// Fungsi helper
function getImage(src) {
  if (!src) return '/no-image.jpg'
  return src.startsWith('http') ? src : `${API_ENDPOINTS.baseURL}${src}`
}

function parse(data) {
  if (!data) return []
  const raw = typeof data === 'string' ? JSON.parse(data) : data
  return Array.isArray(raw)
    ? raw.map(item => (typeof item === 'string' ? JSON.parse(item) : item))
    : [raw]
}

const columnTitles = ['Features', 'Resources', 'Company', 'Support']

// Kelompokkan navlink menjadi kolom
const groupedNavlinks = computed(() => {
  if (!navlink5.value.length) return []

  const totalColumns = Math.min(columnTitles.length, Math.max(1, Math.min(3, navlink5.value.length)))
  const itemsPerColumn = Math.ceil(navlink5.value.length / totalColumns)
  const columns = []

  for (let i = 0; i < totalColumns; i++) {
    const startIdx = i * itemsPerColumn
    const endIdx = startIdx + itemsPerColumn
    const items = navlink5.value.slice(startIdx, endIdx)

    if (items.length) {
      columns.push({
        title: columnTitles[i] || `Column ${i + 1}`,
        items
      })
    }
  }

  return columns
})

const isHiringLink = (title = '') => title.toLowerCase().includes('career')

const handleEmailSubmit = () => {
  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!pattern.test(email.value.trim())) {
    emailError.value = 'Please enter a valid email address.'
    return
  }

  emailError.value = ''
  const target = footerButton.value.link || footerButton.value.content || '#'
  window.location.href = target
}

watch(email, () => {
  if (emailError.value) {
    emailError.value = ''
  }
})

onMounted(() => {
  try {
    const raw = localStorage.getItem('customPageData:Home')
    if (!raw) {
      console.warn('customPageData:Home tidak ditemukan')
      return
    }

    const data = JSON.parse(raw)

    const psg5Data = parse(data.psg5)
    psg5.value = psg5Data[0] || null

    navlink5.value = parse(data.navlink5)

    const copyrightData = parse(data.footer_copyright3)
    footerCopyright.value = copyrightData[0]?.title || copyrightData[0]?.content || 'Sasico,2025 © All rights reserved'

    const footerCtaData = parse(data.footer5)
    if (footerCtaData[0]?.title) {
      footerCtaTitle.value = footerCtaData[0].title
    }

    const footerButtonData = parse(data.footer_button5)
    if (footerButtonData[0]) {
      footerButton.value = {
        title: footerButtonData[0].title || footerButton.value.title,
        link: footerButtonData[0].link || footerButtonData[0].content || footerButton.value.link
      }
    }

    console.log('Footer data loaded:', {
      psg5: psg5.value,
      navlink5: navlink5.value,
      copyright: footerCopyright.value,
      footerCtaTitle: footerCtaTitle.value,
      footerButton: footerButton.value
    })

  } catch (err) {
    console.error('Gagal parse footer data:', err)
  }
})
</script>

<style scoped>
a, button, input {
  transition: all 0.3s ease;
}

footer {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
