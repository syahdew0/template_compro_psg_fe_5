<template>
  <div class="min-h-[400px] bg-gray-50 py-6 px-4 sm:px-6 lg:px-8 font-poppins antialiased">
    <div class="max-w-7xl mx-auto">
      <div class="grid lg:grid-cols-2 gap-12 items-start">
        <!-- Left Column - Content -->
        <div class="space-y-8">
          <!-- Badge -->
          <div v-if="badge" class="inline-block">
            <span class="text-teal-700 text-sm font-medium tracking-wide">
              {{ badge }}
            </span>
          </div>

          <!-- Main Title -->
          <h1 class="text-5xl font-bold text-gray-900 leading-tight">
            {{ mainTitle }}
          </h1>

          <!-- Main Content -->
          <p class="text-lg text-gray-600 leading-relaxed">
            {{ mainContent }}
          </p>

          <!-- Marketing Items Grid -->
          <div class="grid grid-cols-2 gap-4 pt-4">
            <div
              v-for="(item, index) in marketingItems"
              :key="index"
              class="flex items-start space-x-3"
            >
              <div class="flex-shrink-0 mt-1">
                <svg
                  class="w-5 h-5 text-teal-700"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                  stroke-width="3"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    d="M5 13l4 4L19 7"
                  />
                </svg>
              </div>
              <span class="text-gray-800 font-medium">
                {{ item.title }}
              </span>
            </div>
          </div>
        </div>

        <!-- Right Column - Visual Content -->
        <div class="space-y-6">
          <!-- Stats Cards -->
          <!-- <div class="flex flex-col sm:flex-row gap-4 mb-8">
            <div
              v-for="(stat, index) in statsCards"
              :key="index"
              :class="[
                stat.color,
                stat.color === 'bg-green-900' ? 'text-white' : 'text-gray-900',
                'rounded-2xl p-6 flex-1'
              ]"
            >
              <div class="text-sm font-medium mb-2 opacity-90">
                {{ stat.label }}
              </div>
              <div class="text-4xl font-bold">
                {{ stat.value }}
              </div>
            </div>
          </div> -->

          <!-- Main Image with User Avatars -->
          <div class="bg-white rounded-3xl shadow-lg overflow-hidden">
            <div v-if="mainImage" class="relative">
              <img
                :src="mainImage"
                alt="Dashboard preview"
                class="w-full h-auto object-cover"
              />
              
              <!-- User Avatars Overlay -->
              <!-- <div class="absolute bottom-4 left-4 right-4 space-y-3">
                <div
                  v-for="user in 3"
                  :key="user"
                  class="bg-white rounded-lg p-3 flex items-center space-x-3 shadow-md"
                >
                  <div class="w-10 h-10 bg-gray-300 rounded-full flex-shrink-0"></div>
                  <div class="flex-1 space-y-2">
                    <div class="h-2 bg-gray-200 rounded w-3/4"></div>
                    <div class="h-2 bg-gray-200 rounded w-1/2"></div>
                  </div>
                </div>
              </div> -->
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const badge = ref('')
const mainTitle = ref('')
const mainContent = ref('')
const mainImage = ref('')
const marketingItems = ref([])
const statsCards = ref([])

onMounted(() => {
  const rawStorage = localStorage.getItem('customPageData:Home')
  if (!rawStorage) {
    console.warn('Data Home tidak ditemukan di localStorage')
    return
  }

  try {
    const data = JSON.parse(rawStorage)

    // Parse social_badge5 untuk badge
    const rawBadge = data['social_badge5']
    if (rawBadge) {
      const parsedBadge = typeof rawBadge === 'string' ? JSON.parse(rawBadge) : rawBadge
      badge.value = parsedBadge?.title || ''
    }

    // Parse social_main5 untuk title, content, dan image
    const rawMain = data['social_main5']
    if (rawMain) {
      const parsedMain = typeof rawMain === 'string' ? JSON.parse(rawMain) : rawMain
      mainTitle.value = parsedMain?.title || ''
      mainContent.value = parsedMain?.content || ''
      mainImage.value = parsedMain?.image || ''
    }

    // Parse marketing_item5 untuk list items
    const rawItems = data['marketing_item5']
    let parsedList = []

    if (typeof rawItems === 'string') {
      try {
        const parsed = JSON.parse(rawItems)
        if (Array.isArray(parsed)) {
          parsedList = parsed.map((item) => {
            if (typeof item === 'string') {
              try {
                return JSON.parse(item)
              } catch {
                return null
              }
            }
            return item
          }).filter(Boolean)
        } else if (typeof parsed === 'object') {
          parsedList = [parsed]
        }
      } catch (e) {
        console.warn('Gagal parsing marketing_item5:', e.message)
      }
    } else if (Array.isArray(rawItems)) {
      parsedList = rawItems.map((item) => {
        if (typeof item === 'string') {
          try {
            return JSON.parse(item)
          } catch {
            return null
          }
        }
        return item
      }).filter(Boolean)
    } else if (typeof rawItems === 'object') {
      parsedList = [rawItems]
    }

    marketingItems.value = parsedList.filter(item => item?.title)

    // Mock stats cards - sesuaikan dengan struktur data Anda
    statsCards.value = [
      { label: 'Email campaign', value: '73,901', color: 'bg-green-900' },
      { label: 'Unique visitors', value: '84,782', color: 'bg-green-300' }
    ]

  } catch (err) {
    console.error('Error parsing social media section from localStorage:', err)
  }
})
</script>

<style scoped>
/* Additional styles if needed */
</style>