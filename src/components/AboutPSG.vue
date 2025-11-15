<template>
  <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50">
    <div class="max-w-7xl mx-auto">
      
      <!-- Top Section: Marketing Solutions + Audience Activity -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
        
        <!-- Marketing Solutions Card -->
        <div class="bg-white rounded-3xl p-8 lg:p-10 shadow-sm">
          <div class="mb-2">
            <span class="text-teal-700 font-semibold text-sm" v-html="marketingBadge?.title || 'Marketing Solutions'"></span>
          </div>
          
          <h2 class="text-4xl lg:text-5xl font-bold text-gray-900 mb-6">
            <span v-html="marketingMain?.title || 'Drive more sales, analyze performance'"></span>
          </h2>
          
          <p class="text-gray-600 text-lg mb-8 leading-relaxed" v-html="marketingMain?.content || 'From lead generation to conversion, our app covers every aspect of your marketing journey.'"></p>
          
          <!-- Two Column List -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-4">
            <div v-for="(item, idx) in marketingItems" :key="idx" class="flex items-start gap-3">
              <svg class="w-5 h-5 text-green-500 flex-shrink-0 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
              <span class="text-gray-700" v-html="item.title"></span>
            </div>
          </div>
        </div>

        <!-- Marketing Main Image Card -->
        <div class="bg-white rounded-3xl p-8 lg:p-10 shadow-sm flex items-center justify-center">
          <img 
            v-if="marketingMain.image"
            :src="marketingMain.image" 
            :alt="marketingMain.title || 'Marketing'"
            class="max-w-full max-h-full object-contain rounded-2xl"
          />
          <div v-else class="text-gray-400 text-center">
            <p>No image available</p>
          </div>
        </div>

      </div>

      <!-- Bottom Section: Campaign Performance + Predictive Analytics -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
        
        <!-- Predictive Main Image Card -->
        <div class="bg-gray-100 rounded-3xl p-8 lg:p-10 shadow-sm flex items-center justify-center">
          <img 
            v-if="predictiveMain.image"
            :src="predictiveMain.image" 
            :alt="predictiveMain.title || 'Predictive Analytics'"
            class="max-w-full max-h-full object-contain rounded-2xl"
          />
          <div v-else class="text-gray-400 text-center">
            <p>No image available</p>
          </div>
        </div>

        <!-- Predictive Analytics Card -->
        <div class="bg-white rounded-3xl p-8 lg:p-10 shadow-sm">
          <div class="mb-2">
            <span class="text-teal-700 font-semibold text-sm" v-html="predictiveBadge?.title || 'Predictive Analytics'"></span>
          </div>
          
          <h2 class="text-4xl lg:text-5xl font-bold text-gray-900 mb-6">
            <span v-html="predictiveMain?.title || 'Acquire and retain more customers'"></span>
          </h2>
          
          <p class="text-gray-600 text-lg mb-8 leading-relaxed" v-html="predictiveMain?.content || 'Understand customer behavior, campaign effectiveness, empowering data-driven decisions'"></p>
          
          <!-- Two Column List -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-4">
            <div v-for="(item, idx) in predictiveItems" :key="idx" class="flex items-start gap-3">
              <svg class="w-5 h-5 text-green-500 flex-shrink-0 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
              <span class="text-gray-700" v-html="item.title"></span>
            </div>
          </div>
        </div>

      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, watchEffect } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

// Data refs
const marketingBadge = ref({})
const marketingMain = ref({})
const marketingItems = ref([])

const predictiveBadge = ref({})
const predictiveMain = ref({})
const predictiveItems = ref([])

// Carousel images from original code
const carouselImages = ref([])

// Get color based on percentage (removed as not needed anymore)
// const getWeekColor = (percentage) => { ... }

function parse(data) {
  if (!data) return null
  if (typeof data === 'string') {
    try {
      return JSON.parse(data)
    } catch {
      return data
    }
  }
  return data
}

watchEffect(() => {
  const allData = props.pageData || {}

  // Reset carousel images
  carouselImages.value = []

  // Parse Marketing Badge
  const marketingBadgeData = parse(allData.marketing_badge5)
  if (Array.isArray(marketingBadgeData) && marketingBadgeData.length > 0) {
    marketingBadge.value = marketingBadgeData[0]
  } else if (marketingBadgeData && typeof marketingBadgeData === 'object') {
    marketingBadge.value = marketingBadgeData
  }

  // Parse Marketing Main
  const marketingMainData = parse(allData.marketing_main5)
  if (Array.isArray(marketingMainData) && marketingMainData.length > 0) {
    marketingMain.value = marketingMainData[0]
    // Extract image from marketing_main5
    if (marketingMainData[0].image) {
      carouselImages.value.push(marketingMainData[0].image)
    }
  } else if (marketingMainData && typeof marketingMainData === 'object') {
    marketingMain.value = marketingMainData
    if (marketingMainData.image) {
      carouselImages.value.push(marketingMainData.image)
    }
  }

  // Parse Marketing Items
  const marketingItemsData = parse(allData.marketing_item5)
  if (Array.isArray(marketingItemsData)) {
    marketingItems.value = marketingItemsData
  }

  // Parse Predictive Badge
  const predictiveBadgeData = parse(allData.predictive_badge5)
  if (Array.isArray(predictiveBadgeData) && predictiveBadgeData.length > 0) {
    predictiveBadge.value = predictiveBadgeData[0]
  } else if (predictiveBadgeData && typeof predictiveBadgeData === 'object') {
    predictiveBadge.value = predictiveBadgeData
  }

  // Parse Predictive Main
  const predictiveMainData = parse(allData.predictive_main5)
  if (Array.isArray(predictiveMainData) && predictiveMainData.length > 0) {
    predictiveMain.value = predictiveMainData[0]
    // Extract image from predictive_main5
    if (predictiveMainData[0].image) {
      carouselImages.value.push(predictiveMainData[0].image)
    }
  } else if (predictiveMainData && typeof predictiveMainData === 'object') {
    predictiveMain.value = predictiveMainData
    if (predictiveMainData.image) {
      carouselImages.value.push(predictiveMainData.image)
    }
  }

  // Parse Predictive Items
  const predictiveItemsData = parse(allData.predictive_item5)
  if (Array.isArray(predictiveItemsData)) {
    predictiveItems.value = predictiveItemsData
  }

  // Ensure we have at least one image for the carousel
  if (carouselImages.value.length === 0) {
    carouselImages.value = [null]
  }
})
</script>

<style scoped>
/* Custom styles if needed */
</style>