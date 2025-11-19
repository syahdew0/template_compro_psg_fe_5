
<template>
  <div class="min-h-[800px] bg-[#f5f8f3] py-20 px-4 sm:px-6 lg:px-8 font-sans antialiased">
    <div class="max-w-7xl mx-auto">
      <div class="grid lg:grid-cols-2 gap-20 items-start">
        <!-- Left Column - Content -->
        <div class="space-y-12 mt-8">
          <!-- Badge -->
          <div v-if="badge" class="inline-block bg-white rounded-full px-4 py-1 shadow-sm">
            <span class="text-teal-900 text-base font-medium tracking-wide">
              {{ badge }}
            </span>
          </div>

          <!-- Main Title -->
          <h1 class="text-4xl lg:text-5xl font-bold text-gray-900 leading-relaxed tracking-normal">
            {{ mainTitle }}
          </h1>

          <!-- Main Content -->
          <p class="text-lg text-gray-600 leading-relaxed max-w-xl">
            {{ mainContent }}
          </p>

          <!-- Accordion Items -->
          <div class="space-y-6 pt-6">
            <div
              v-for="(item, index) in accordionItems"
              :key="item.id || index"
              class="transition-all duration-200"
            >
              <button
                class="w-full flex bg-white rounded-lg items-center justify-between px-6 py-5 text-left group"
                @click="toggleAccordion(index)"
              >
                <span class="text-gray-900 font-medium text-lg group-hover:text-gray-700 transition-colors">
                  {{ index + 1 }}. {{ item.title }}
                </span>
                <svg
                  class="w-5 h-5 text-gray-400 transition-all duration-300 ease-out group-hover:text-gray-600"
                  :class="openAccordion === index ? 'rotate-180' : 'rotate-0'"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                </svg>
              </button>
              
              <div
                class="accordion-content"
                :class="openAccordion === index ? 'accordion-open' : 'accordion-closed'"
              >
                <div class="px-6 pb-6 pt-2 text-gray-600 text-base leading-relaxed max-w-xl">
                  {{ item.content }}
                </div>
              </div>

              <!-- Divider line -->
              <div class="border-b border-gray-200"></div>
            </div>
          </div>
        </div>

        <!-- Right Column - Visual Content -->
        <div class="space-y-8 lg:pl-8">


          <!-- Main Image -->
          <div class="bg-white rounded-3xl shadow-lg overflow-hidden mt-8">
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
const accordionItems = ref([])
const openAccordion = ref(0)

const toggleAccordion = (index) => {
  openAccordion.value = openAccordion.value === index ? -1 : index
}

onMounted(() => {
  const rawStorage = localStorage.getItem('customPageData:Home')
  if (!rawStorage) {
    console.warn('Data Home tidak ditemukan di localStorage')
    return
  }

  try {
    const data = JSON.parse(rawStorage)

    // Parse social_badge5 untuk badge
    const rawBadge = data['socialHome_badge5']
    if (rawBadge) {
      const parsedBadge = typeof rawBadge === 'string' ? JSON.parse(rawBadge) : rawBadge
      badge.value = parsedBadge?.title || ''
    }

    // Parse social_main5 untuk title, content, dan image
    const rawMain = data['socialHome_main5']
    if (rawMain) {
      const parsedMain = typeof rawMain === 'string' ? JSON.parse(rawMain) : rawMain
      mainTitle.value = parsedMain?.title || ''
      mainContent.value = parsedMain?.content || ''
      mainImage.value = parsedMain?.image || ''
    }

    // Parse socialHome_item5 untuk accordion
    const rawItems = data['socialHome_item5']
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

    accordionItems.value = parsedList
      .filter(item => item?.title)
      .map(item => ({
        ...item,
        content: item.content || item.description || ''
      }))

  } catch (err) {
    console.error('Error parsing social media section from localStorage:', err)
  }
})
</script>

<style scoped>
.accordion-content {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
}

.accordion-closed {
  max-height: 0;
  opacity: 0;
}

.accordion-open {
  max-height: 500px;
  opacity: 1;
}
</style>
