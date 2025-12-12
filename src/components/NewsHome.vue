<template>
  <section id="newsHome" class="bg-[#f5f8f3] py-20 px-4 sm:px-6 lg:px-8">
    <div class="max-w-6xl mx-auto text-center">
      <span class="inline-block bg-white text-emerald-900 font-semibold rounded-full px-4 py-1 text-sm shadow-sm">
        {{ badge }}
      </span>

      <h2 class="mt-6 text-4xl sm:text-5xl font-bold text-gray-900 leading-tight" v-html="highlightedTitle"></h2>
      <p class="mt-4 text-gray-600 text-lg max-w-3xl mx-auto">
        {{ description }}
      </p>
    </div>

    <div class="mt-12 grid gap-6 md:grid-cols-3 max-w-6xl mx-auto">
      <article
        v-for="(item, index) in items"
        :key="item.id || index"
        class="bg-white rounded-3xl shadow-sm border border-gray-100 overflow-hidden flex flex-col group"
      >
        <div class="overflow-hidden">
          <img
            v-if="item.image"
            :src="item.image"
            :alt="item.title"
            class="w-full h-48 object-cover transition-transform duration-500 group-hover:scale-105"
          />
        </div>
        <div class="p-6 flex flex-col flex-grow">
          <h3 class="text-xl font-semibold text-gray-900">
            {{ item.title }}
          </h3>
          <p class="mt-4 text-gray-600 flex-grow">
            {{ item.description }}
          </p>
          <button
            class="mt-6 inline-flex justify-center rounded-2xl px-6 py-3 bg-emerald-900 text-white text-sm font-semibold self-start"
            @click="handleButtonClick(item.link || buttonLink)"
          >
            {{ buttonText }}
          </button>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { computed, ref, watchEffect } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const badge = ref('Latest News')
const title = ref('News and stories center')
const description = ref('Explore insightful content that keeps you ahead of the curve to the pulse of what’s happening.')
const buttonText = ref('Read more')
const buttonLink = ref('')
const items = ref([])

const parseJSON = (value) => {
  if (!value) return null
  if (typeof value === 'object') return value
  try {
    return JSON.parse(value)
  } catch {
    return value
  }
}

const toArray = (value) => {
  const parsed = parseJSON(value)
  if (!parsed) return []
  if (Array.isArray(parsed)) {
    return parsed
      .map((item) => parseJSON(item) ?? item) // parse stringified items
      .filter(Boolean)
  }
  if (Array.isArray(parsed?.items)) return parsed.items
  if (typeof parsed === 'object') return [parsed]
  return []
}

watchEffect(() => {
  const data = props.pageData || {}

  const badgeData = toArray(data.news_badge5)
  if (badgeData.length) {
    badge.value = badgeData[0].title || badgeData[0].text || badge.value
  }

  const mainData = toArray(data.news_main5)[0] || parseJSON(data.news_main5)
  if (mainData) {
    title.value = mainData.title || title.value
    description.value = mainData.description || mainData.content || description.value
  }

  const buttonData = toArray(data.news_button5)
  if (buttonData.length) {
    const btn = buttonData[0]
    buttonText.value = btn.title || btn.text || buttonText.value
    buttonLink.value = btn.link || btn.url || buttonLink.value
  }

  const cardData = toArray(data.news_item5)
  items.value = cardData.map((item, index) => ({
    id: item.id || `news-${index}`,
    title: item.title || `News ${index + 1}`,
    description: item.content || item.description || '',
    image: item.image || '',
    link: item.link || item.url || ''
  }))
})

const handleButtonClick = (link) => {
  const targetLink = link && typeof link === 'object' && 'value' in link ? link.value : link
  if (!targetLink) return

  // Hash-router paths like "#/blog"
  if (targetLink.startsWith('#/')) {
    window.location.hash = targetLink.slice(1)
    return
  }

  if (targetLink.startsWith('#')) {
    const target = document.getElementById(targetLink.slice(1))
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
    return
  }

  const isHttp = /^https?:\/\//i.test(targetLink)
  if (isHttp) {
    window.open(targetLink, '_blank')
    return
  }

  if (targetLink.startsWith('/')) {
    window.location.hash = targetLink
  } else {
    window.location.href = targetLink
  }
}

const highlightedTitle = computed(() => {
  const text = title.value || ''
  const words = text.split(' ')
  if (words.length < 3) return text

  const before = words.slice(0, 2).join(' ')
  const highlight = words.slice(2, 3).join(' ')
  const after = words.slice(3).join(' ')

  const highlightSpan = `<span class="relative inline-block px-1"><span class="relative z-10">${highlight}</span><span class="absolute left-0 bottom-1 h-3 w-full bg-lime-300 rounded"></span></span>`

  return [before, highlightSpan, after].filter(Boolean).join(' ')
})
</script>
