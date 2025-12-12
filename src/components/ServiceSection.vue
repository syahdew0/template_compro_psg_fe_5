<template>
  <section class="relative mt-10 bg-[#F2F5F1] overflow-hidden">
    <!-- Hero Section with Dynamic Slider Content -->
    <div class="text-center py-12 sm:py-20 md:py-32 mt-8 sm:mt-12 md:mt-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto relative z-10">
      
      <!-- Main Title with Highlight - DYNAMIC FROM slider_home5 -->
      <h1 class="text-xl sm:text-2xl md:text-3xl lg:text-5xl max-w-6xl mx-auto font-semibold text-gray-900 leading-tight px-2 mb-8">
        <span 
          v-for="(word, index) in currentSlide.titleWords" 
          :key="index"
          class="inline-block animate-fade-in-up"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <span 
            v-if="index === 0" 
            class="bg-green-300 px-3 py-1 rounded"
          >
            {{ word }}
          </span>
          <span v-else>{{ word }}</span>
          <span v-if="index < currentSlide.titleWords.length - 1">&nbsp;</span>
        </span>
      </h1>

      <!-- Subtitle/Content - DYNAMIC FROM slider_home5 -->
      <p class="mt-6 sm:mt-8 text-medium sm:text-lg md:text-lg text-gray-600 max-w-4xl mx-auto animate-fade-in px-2 leading-relaxed" 
         style="animation-delay: 0.5s">
        {{ currentSlide.content }}
      </p>

      <!-- Breadcrumb Navigation -->
      <div class="mt-10 sm:mt-12 flex items-center justify-center gap-2 text-gray-700 animate-fade-in-up" style="animation-delay: 0.7s">
        <RouterLink to="/" class="font-medium text-base sm:text-medium hover:text-lime-700 transition-colors">
          Home
        </RouterLink>
        <span class="text-gray-400">›</span>
        <span class="font-medium text-base sm:text-medium">Services</span>
      </div>

      <!-- Slider Navigation Dots (jika ada lebih dari 1 slide) -->
      <div v-if="sliderItems.length > 1" class="mt-12 flex justify-center gap-3 animate-fade-in" style="animation-delay: 0.9s">
        <button
          v-for="(slide, index) in sliderItems"
          :key="index"
          @click="currentSlideIndex = index"
          :class="[
            'transition-all duration-300 rounded-full',
            currentSlideIndex === index 
              ? 'w-12 h-3 bg-lime-400' 
              : 'w-3 h-3 bg-gray-300 hover:bg-gray-400'
          ]"
          :aria-label="`Go to slide ${index + 1}`"
        />
      </div>

      <!-- Slider Navigation Arrows (optional) -->
      <div v-if="sliderItems.length > 1" class="mt-8 flex justify-center gap-4 animate-fade-in" style="animation-delay: 1s">
        <button
          @click="prevSlide"
          class="group w-12 h-12 rounded-full bg-white border-2 border-gray-200 hover:border-lime-400 hover:bg-lime-50 transition-all duration-300 flex items-center justify-center shadow-sm"
        >
          <svg class="w-5 h-5 text-gray-600 group-hover:text-lime-600 transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
          </svg>
        </button>
        <button
          @click="nextSlide"
          class="group w-12 h-12 rounded-full bg-white border-2 border-gray-200 hover:border-lime-400 hover:bg-lime-50 transition-all duration-300 flex items-center justify-center shadow-sm"
        >
          <svg class="w-5 h-5 text-gray-600 group-hover:text-lime-600 transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
/* eslint-disable vue/multi-word-component-names */
import { ref, computed, watchEffect } from 'vue'

/* global defineProps*/
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

// Slider state
const sliderItems = ref([])
const currentSlideIndex = ref(0)

// Computed current slide with title words
const currentSlide = computed(() => {
  const slide = sliderItems.value[currentSlideIndex.value] || {}
  return {
    ...slide,
    titleWords: slide.title ? slide.title.split(' ') : []
  }
})

// Navigation functions
function nextSlide() {
  currentSlideIndex.value = (currentSlideIndex.value + 1) % sliderItems.value.length
}

function prevSlide() {
  currentSlideIndex.value = currentSlideIndex.value === 0 
    ? sliderItems.value.length - 1 
    : currentSlideIndex.value - 1
}

// Parse helper function
function parse(data) {
  if (!data) return {}
  return typeof data === 'string' ? JSON.parse(data) : data
}

// Get items by tag
function getItemByTag(tag, allData) {
  const section = allData[tag]
  if (!section) return null
  
  const parseItem = (item) => {
    const parsed = parse(item)
    if (parsed.items) {
      return parse(parsed.items)
    }
    return parsed
  }
  
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)]
}

// Watch for data changes
watchEffect(() => {
  const allData = props.pageData || {}
  
  console.log('🔍 Debug PageData:', allData)
  
  // Get slider_home5 data
  const sliderData = getItemByTag('slider_home5', allData) || []
  console.log('🎬 Slider Data:', sliderData)
  
  // Map slider items to proper format
  sliderItems.value = sliderData.map(item => ({
    title: item.title || item.Title || '',
    content: item.content || item.Content || '',
    image: item.image || item.Image || '',
    icon: item.icon || item.Icon || '',
    link: item.link || item.Link || ''
  }))
  
  console.log('✅ Final Slider Items:', sliderItems.value)
  
  // Reset to first slide if data changes
  if (sliderItems.value.length > 0 && currentSlideIndex.value >= sliderItems.value.length) {
    currentSlideIndex.value = 0
  }
})

// Auto-play slider (optional - hapus jika tidak diinginkan)
// const autoPlayInterval = ref(null)
// 
// onMounted(() => {
//   if (sliderItems.value.length > 1) {
//     autoPlayInterval.value = setInterval(() => {
//       nextSlide()
//     }, 5000) // Change slide every 5 seconds
//   }
// })
// 
// onUnmounted(() => {
//   if (autoPlayInterval.value) {
//     clearInterval(autoPlayInterval.value)
//   }
// })
</script>

<style scoped>
/* Rotating Loading Circles - Dots Animation */
.rotating-reserve {
  transform-origin: center;
  animation: rotating-animation 25s linear infinite;
}

.rotating-reverse {
  transform-origin: center;
  animation: rotating-animation 30s linear infinite reverse;
}

@keyframes rotating-animation {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

/* Pause animation on hover (optional) */
svg:hover .rotating-reserve,
svg:hover .rotating-reverse {
  animation-play-state: paused;
}

/* Fade In Animations */
@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.animate-fade-in-down {
  animation: fadeInDown 0.8s ease-out forwards;
  opacity: 0;
}

.animate-fade-in-up {
  animation: fadeInUp 0.8s ease-out forwards;
  opacity: 0;
}

.animate-fade-in {
  animation: fadeIn 0.8s ease-out forwards;
  opacity: 0;
}

/* Smooth transitions */
* {
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
