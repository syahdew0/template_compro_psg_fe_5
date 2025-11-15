<template>
  <section class="py-20 px-4 sm:px-6 lg:px-20 bg-gray-50">
    <div class="max-w-7xl mx-auto">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-start">
        <!-- Left Content Section -->
        <div class="space-y-8">
          <!-- Badge -->
          <div class="inline-block opacity-0 animate-fade-in">
            <span class="px-4 py-2 bg-gray-200 text-gray-700 font-medium rounded-md text-sm">
              {{ badge || 'Best 1Saas Featus' }}
            </span>
          </div>

          <!-- Heading with Green Underline -->
          <div class="opacity-0 animate-fade-in" style="animation-delay: 100ms;">
            <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-gray-900 leading-tight">
              <span class="inline-block relative pb-1">
                Every feature
                <span class="absolute bottom-0 left-0 w-full h-4 bg-green-300 -z-10 rounded-sm"></span>
              </span>
              <span class="block mt-1">you need,</span>
              <span class="block mt-1">all in a single</span>
              <span class="block mt-1">system</span>
            </h2>
            <p class="text-gray-600 text-lg leading-relaxed mt-6">
              {{ description || 'Our software solutions empower businesses across industries, driving growth, and enhancing efficiency.' }}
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
              <svg class="w-6 h-6 text-lime-500 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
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
              <div class="text-6xl lg:text-7xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ stats[0]?.value || '25 M+' }}
              </div>
              <div class="text-gray-900 font-semibold text-lg">
                {{ stats[0]?.label || 'Monthly Downloads' }}
              </div>
            </div>
          </div>

          <!-- Stat Card 2 - Top Right -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 400ms;"
          >
            <div class="space-y-4">
              <div class="text-6xl lg:text-7xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ stats[1]?.value || '1,000 +' }}
              </div>
              <div class="text-gray-900 font-semibold text-lg">
                {{ stats[1]?.label || 'Expert-built templates' }}
              </div>
            </div>
          </div>

          <!-- Stat Card 3 - Bottom Left -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 500ms;"
          >
            <div class="space-y-4">
              <div class="text-6xl lg:text-7xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ stats[2]?.value || '99 %' }}
              </div>
              <div class="text-gray-900 font-semibold text-lg">
                {{ stats[2]?.label || 'Page Speed' }}
              </div>
            </div>
          </div>

          <!-- Stat Card 4 - Bottom Right -->
          <div 
            class="bg-white rounded-3xl p-10 transition-all duration-500 ease-out hover:shadow-2xl group opacity-0 animate-slide-up cursor-pointer flex flex-col justify-center items-center text-center"
            style="animation-delay: 600ms;"
          >
            <div class="space-y-4">
              <div class="text-6xl lg:text-7xl font-bold text-gray-900 group-hover:scale-105 transition-transform duration-300">
                {{ stats[3]?.value || '250 ms' }}
              </div>
              <div class="text-gray-900 font-semibold text-lg">
                {{ stats[3]?.label || 'Load Time' }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const badge = ref('')
const description = ref('')

const features = ref([
  'AI-Powered Automation',
  'Intuitive User Interface',
  'Seamless Integrations'
])

const stats = ref([
  { value: '25 M+', label: 'Monthly Downloads' },
  { value: '1,000 +', label: 'Expert-built templates' },
  { value: '99 %', label: 'Page Speed' },
  { value: '250 ms', label: 'Load Time' }
])

onMounted(() => {
  const raw = localStorage.getItem('customPageData:Home')
  if (!raw) {
    console.warn('Data customPage Home tidak ditemukan, menggunakan default data.')
    return
  }

  try {
    const data = JSON.parse(raw)

    // Ambil data badge
    try {
      const parsedBadge = typeof data.benefit_badge5 === 'string'
        ? JSON.parse(data.benefit_badge5)
        : data.benefit_badge5
      if (parsedBadge?.content) badge.value = parsedBadge.content
    } catch (e) {
      console.warn('Gagal parse benefit_badge5:', e.message)
    }

    // Ambil data description
    try {
      const parsedMain = typeof data.features_main4 === 'string'
        ? JSON.parse(data.features_main4)
        : data.features_mai
      if (parsedMain?.content) description.value = parsedMain.content
    } catch (e) {
      console.warn('Gagal parse features_main4:', e.message)
    }

    // Ambil data features list dan stats
    try {
      const itemsRaw = data.features_itm4
      const parsedItems = []

      if (Array.isArray(itemsRaw)) {
        for (const entry of itemsRaw) {
          try {
            const item = typeof entry === 'string' ? JSON.parse(entry) : entry
            if (item && typeof item === 'object') parsedItems.push(item)
          } catch (e) {
            console.warn('Gagal parse item features_item4:', e.message)
          }
        }
      }

      // Ambil 3 item pertama untuk features list
      if (parsedItems.length > 0) {
        features.value = parsedItems.slice(0, 3).map(item => item.title || item.content || '')
      }

      // Ambil 4 item untuk stats (jika ada lebih dari 3 item)
      if (parsedItems.length > 3) {
        stats.value = parsedItems.slice(3, 7).map(item => ({
          value: item.title || '',
          label: item.content || ''
        }))
      }
    } catch (e) {
      console.warn('Gagal parse features_item4:', e.message)
    }

  } catch (err) {
    console.error('Error parsing localStorage customPageData:', err)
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