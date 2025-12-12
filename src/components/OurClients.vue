<template>
  <div class="bg-white py-24 px-4 sm:px-6 lg:px-8 font-poppins antialiased">
    <div class="max-w-7xl mx-auto">
      <div class="grid lg:grid-cols-2 gap-12 items-start">
        <!-- Left Column - Content -->
        <div class="space-y-8">
          <!-- Badge -->
          <div v-if="badge" class="inline-block">
            <span class="bg-[#F2F5F1] px-4 py-1 rounded-full text-green-900 text-lg font-medium tracking-wide">
              {{ badge }}
            </span>
          </div>

          <!-- Main Title -->
          <h1 class="text-5xl font-semibold text-gray-900 leading-tight">
            {{ mainTitle }}
          </h1>

          <!-- Main Content -->
          <p class="text-xl text-gray-600 leading-relaxed">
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
              <span class="text-gray-800 text-lg font-medium">
                {{ item.title }}
              </span>
            </div>
          </div>
        </div>

        <!-- Right Column - Visual Content -->
        <div class="space-y-6">

          <!-- Main Image with User Avatars -->
          <div class="bg-white rounded-3xl shadow-lg overflow-hidden">
            <div v-if="mainImage" class="relative">
              <img
                :src="mainImage"
                alt="Dashboard preview"
                class="w-full h-auto object-cover"
              />
      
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
    statsCards.value = []

  } catch (err) {
    console.error('Error parsing social media section from localStorage:', err)
  }
})
</script>

<style scoped>
/* Additional styles if needed */
</style>