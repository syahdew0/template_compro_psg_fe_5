<template>
  <section class="py-20 px-4 sm:px-6 lg:px-20 bg-[#F2F5F1]">
    <div class="max-w-7xl mx-auto">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-start">
        <!-- Left Content Section -->
        <div class="space-y-8">
          <!-- Badge -->
          <div class="inline-block opacity-0 animate-fade-in">
            <span class="px-4 py-2 bg-white text-green-900 font-medium rounded-xl text-sm">
              {{ badge }}
            </span>
          </div>

          <!-- Heading with Green Underline -->
          <div class="opacity-0 animate-fade-in" style="animation-delay: 100ms;">
            <h2 class="text-3xl md:text-4xl lg:text-5xl font-semibold text-gray-900 leading-tight">
              <span class="inline-block relative pb-1">
                {{ titleFirstTwoWords }}
                <span class="absolute bottom-0 left-0 w-full h-4 bg-green-300 -z-10 rounded-sm"></span>
              </span>
              {{ titleRemainingWords }}
            </h2>
            <p class="text-gray-600 text-lg leading-relaxed mt-6">
              {{ description }}
            </p>
          </div>

          <!-- Feature List -->
          <div class="space-y-5 pt-4">
            <div 
              v-for="(feature, index) in features" 
              :key="index"
              class="flex items-center gap-3 opacity-0 animate-fade-in"
              :style="{ animationDelay: `${200 + index * 100}ms` }"
            >
              <svg class="w-5 h-5 text-green-900 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"></path>
              </svg>
              <span class="text-gray-800 text-lg font-normal">{{ feature }}</span>
            </div>
          </div>
        </div>

        <!-- Right Stats Grid -->
        <div class="grid grid-cols-2 gap-6">
          <!-- Stat Card 1 - Top Left -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 300ms;"
          >
            <div class="space-y-4">
              <div class="text-3xl lg:text-4xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ animatedStats[0] }}
              </div>
              <div class="text-gray-900 font-semibold text-base">
                {{ stats[0]?.label }}
              </div>
            </div>
          </div>

          <!-- Stat Card 2 - Top Right -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 400ms;"
          >
            <div class="space-y-4">
              <div class="text-3xl lg:text-4xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ animatedStats[1] }}
              </div>
              <div class="text-gray-900 font-semibold text-base">
                {{ stats[1]?.label }}
              </div>
            </div>
          </div>

          <!-- Stat Card 3 - Bottom Left -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 500ms;"
          >
            <div class="space-y-4">
              <div class="text-3xl lg:text-4xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ animatedStats[2] }}
              </div>
              <div class="text-gray-900 font-semibold text-base">
                {{ stats[2]?.label }}
              </div>
            </div>
          </div>

          <!-- Stat Card 4 - Bottom Right -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 600ms;"
          >
            <div class="space-y-4">
              <div class="text-3xl lg:text-4xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ animatedStats[3] }}
              </div>
              <div class="text-gray-900 font-semibold text-base">
                {{ stats[3]?.label }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const badge = ref('')
const title = ref('')
const description = ref('')

const features = ref([
  'AI-Powered Automation',
  'Intuitive User Interface',
  'Seamless Integrations'
])

// Computed untuk memisahkan 2 kata pertama dan sisanya
const titleFirstTwoWords = computed(() => {
  const words = title.value.split(' ')
  return words.slice(0, 2).join(' ')
})

const titleRemainingWords = computed(() => {
  const words = title.value.split(' ')
  return words.slice(2).join(' ')
})

const stats = ref([
  { value: '25 M+', label: 'Monthly Downloads' },
  { value: '1,000 +', label: 'Expert-built templates' },
  { value: '99 %', label: 'Page Speed' },
  { value: '250 ms', label: 'Load Time' }
])

// Animated stats untuk count up animation
const animatedStats = ref(['0', '0', '0', '0'])

// Function untuk extract angka dari string
function extractNumber(str) {
  const match = str.match(/[\d,]+/)
  if (!match) return 0
  return parseInt(match[0].replace(/,/g, ''))
}

// Function untuk format angka kembali ke format asli
function formatNumber(num, originalStr) {
  // Cek apakah ada koma pemisah ribuan
  const hasComma = originalStr.includes(',')
  
  // Format angka dengan koma jika diperlukan
  let formatted = hasComma ? num.toLocaleString('en-US') : num.toString()
  
  // Tambahkan suffix/prefix yang ada di string asli
  if (originalStr.includes('M+')) {
    formatted += ' M+'
  } else if (originalStr.includes('+')) {
    formatted += ' +'
  } else if (originalStr.includes('%')) {
    formatted += ' %'
  } else if (originalStr.includes('ms')) {
    formatted += ' ms'
  }
  
  return formatted
}

// Count up animation function
function animateValue(index, start, end, duration, originalStr) {
  const startTime = performance.now()
  const animate = (currentTime) => {
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / duration, 1)
    
    // Easing function (easeOutQuart untuk smooth deceleration)
    const easeOutQuart = 1 - Math.pow(1 - progress, 4)
    
    const current = Math.floor(start + (end - start) * easeOutQuart)
    animatedStats.value[index] = formatNumber(current, originalStr)
    
    if (progress < 1) {
      requestAnimationFrame(animate)
    } else {
      animatedStats.value[index] = originalStr
    }
  }
  
  requestAnimationFrame(animate)
}

// Start animations dengan delay sesuai card animation
function startCountUpAnimations() {
  stats.value.forEach((stat, index) => {
    const delay = 300 + (index * 100) // Sesuai dengan animation-delay card
    const number = extractNumber(stat.value)
    
    setTimeout(() => {
      animateValue(index, 0, number, 2000, stat.value)
    }, delay)
  })
}

onMounted(() => {
  const raw = localStorage.getItem('customPageData:Home')
  if (!raw) {
    console.warn('Data customPage Home tidak ditemukan, menggunakan default data.')
    // Start animation dengan default data
    startCountUpAnimations()
    return
  }

  try {
    const data = JSON.parse(raw)

    // Ambil data badge dari benefit_badge5
    try {
      const parsedBadge = typeof data.benefit_badge5 === 'string'
        ? JSON.parse(data.benefit_badge5)
        : data.benefit_badge5
      if (parsedBadge?.title) badge.value = parsedBadge.title
    } catch (e) {
      console.warn('Gagal parse benefit_badge5:', e.message)
    }

    // Ambil data description dari benefit_main5
    try {
      const parsedMain = typeof data.benefit_main5 === 'string'
        ? JSON.parse(data.benefit_main5)
        : data.benefit_main5
      if (parsedMain?.title) title.value = parsedMain.title
      if (parsedMain?.content) description.value = parsedMain.content
    } catch (e) {
      console.warn('Gagal parse benefit_main5:', e.message)
    }

    // Ambil data features list dari benefit_item5
    try {
      const itemsRaw = data.benefit_item5
      const parsedItems = []

      if (Array.isArray(itemsRaw)) {
        for (const entry of itemsRaw) {
          try {
            const item = typeof entry === 'string' ? JSON.parse(entry) : entry
            if (item && typeof item === 'object') parsedItems.push(item)
          } catch (e) {
            console.warn('Gagal parse item benefit_item5:', e.message)
          }
        }
      }

      // Ambil 3 item pertama untuk features list
      if (parsedItems.length > 0) {
        features.value = parsedItems.slice(0, 3).map(item => item.title || item.content || '')
      }
    } catch (e) {
      console.warn('Gagal parse benefit_item5:', e.message)
    }

    // Ambil data stats dari benefit_point5
    try {
      const pointsRaw = data.benefit_point5
      const parsedPoints = []

      if (Array.isArray(pointsRaw)) {
        for (const entry of pointsRaw) {
          try {
            const item = typeof entry === 'string' ? JSON.parse(entry) : entry
            if (item && typeof item === 'object') parsedPoints.push(item)
          } catch (e) {
            console.warn('Gagal parse item benefit_point5:', e.message)
          }
        }
      }

      // Ambil 4 item untuk stats
      if (parsedPoints.length > 0) {
        stats.value = parsedPoints.slice(0, 4).map(item => ({
          value: item.title || '',
          label: item.content || ''
        }))
      }
    } catch (e) {
      console.warn('Gagal parse benefit_point5:', e.message)
    }

    // Start count up animations setelah data loaded
    startCountUpAnimations()

  } catch (err) {
    console.error('Error parsing localStorage customPageData:', err)
    startCountUpAnimations()
  }
})
</script>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(40px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.animate-fade-in {
  animation: fadeIn 0.8s ease-out forwards;
}

.animate-slide-up {
  animation: slideUp 0.9s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
}

/* Hover effect untuk stats */
.group:hover {
  transform: translateY(-8px);
}
</style>