<template>
  <section class="py-20 px-4 bg-white">
    <div class="max-w-4xl mx-auto text-center space-y-8">
      <div
        v-if="badgeText"
        class="inline-flex items-center justify-center px-4 py-1.5 rounded-full bg-emerald-50 text-emerald-900 text-sm font-semibold tracking-wide"
      >
        {{ badgeText }}
      </div>

      <h2 class="text-3xl sm:text-4xl lg:text-5xl font-semibold text-gray-900 leading-tight">
        <span v-if="titleParts.before">{{ titleParts.before }} </span>
        <span
          v-if="titleParts.highlight"
          class="relative inline-block px-1"
        >
          <span class="relative z-10">{{ titleParts.highlight }}</span>
          <span class="absolute inset-x-0 bottom-0 h-3 bg-lime-200 -z-10 rounded-md"></span>
        </span>
        <span v-if="titleParts.after"> {{ titleParts.after }}</span>
      </h2>

      <p
        v-if="descriptionText"
        class="text-lg text-gray-600 leading-relaxed max-w-2xl mx-auto"
      >
        {{ descriptionText }}
      </p>

      <div v-if="buttonText" class="pt-3">
        <a
          :href="buttonLink"
          class="inline-flex items-center justify-center px-8 py-3 rounded-full bg-green-900 text-white text-lg font-semibold shadow-lg shadow-green-900/20 hover:bg-green-800 transition-all"
        >
          {{ buttonText }}
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const FALLBACK = {
  badge: 'Get Started',
  main: {
    title: 'Ready to supercharge your business?',
    content: 'Grow sales and stay ahead in the competitive market by being among the first to benefit.'
  },
  button: {
    title: 'Start 7-day free trial',
    link: '#'
  }
}

const parseField = (value) => {
  if (!value) return null
  if (typeof value === 'string') {
    try {
      return JSON.parse(value)
    } catch (err) {
      console.warn('Failed to parse CTA field:', err)
      return null
    }
  }
  return value
}

const badgeText = computed(() => {
  const parsedBadge = parseField(props.pageData?.supercharge_badge5)
  return parsedBadge?.title || FALLBACK.badge
})

const mainContent = computed(() => {
  const parsedMain = parseField(props.pageData?.supercharge_main5)
  return {
    title: parsedMain?.title || FALLBACK.main.title,
    content: parsedMain?.content || FALLBACK.main.content
  }
})

const buttonData = computed(() => {
  const parsedButton = parseField(props.pageData?.supercharge_button5)
  return {
    title: parsedButton?.title || FALLBACK.button.title,
    link: parsedButton?.link || FALLBACK.button.link
  }
})

const descriptionText = computed(() => mainContent.value.content)
const buttonText = computed(() => buttonData.value.title)
const buttonLink = computed(() => buttonData.value.link)

const titleParts = computed(() => {
  const fullTitle = mainContent.value.title || ''
  const words = fullTitle.split(' ')

  if (words.length <= 2) {
    return { before: fullTitle, highlight: '', after: '' }
  }

  const before = words.slice(0, 2).join(' ')
  const highlight = words.slice(2).join(' ')

  return { before, highlight, after: '' }
})
</script>
