<template>
  <section
    class="relative overflow-hidden bg-[#022f24] py-24 px-4"
    aria-labelledby="launch-today-heading"
  >
    <div class="absolute inset-0 opacity-20 pointer-events-none">
      <div class="absolute -left-32 top-12 w-56 h-56 rounded-full border-2 border-white/30"></div>
      <div class="absolute -right-24 bottom-10 w-64 h-64 rounded-full border border-white/20"></div>
    </div>

    <div class="relative max-w-5xl mx-auto">
      <div class="bg-white rounded-[32px] px-6 sm:px-12 py-16 text-center shadow-2xl shadow-black/20">
        <div
          v-if="badgeText"
          class="inline-flex items-center justify-center px-6 py-2 mb-8 rounded-full bg-emerald-50 text-emerald-900 text-sm font-semibold tracking-wide"
        >
          {{ badgeText }}
        </div>

        <h2
          id="launch-today-heading"
          class="text-3xl sm:text-4xl lg:text-5xl font-semibold text-gray-900 leading-tight space-y-2"
        >
          <span class="block">{{ titleParts.before }}</span>
          <span class="block">
            {{ titleParts.start }}
            <span class="relative inline-flex items-center">
              <span class="relative z-10">{{ titleParts.highlight }}</span>
              <span class="absolute inset-x-0 bottom-0 h-3 bg-lime-200 -z-10 rounded"></span>
            </span>
            {{ titleParts.end }}
          </span>
          <span class="block">{{ titleParts.after }}</span>
        </h2>

        <p
          v-if="descriptionText"
          class="mt-6 text-lg text-gray-600 leading-relaxed max-w-2xl mx-auto"
        >
          {{ descriptionText }}
        </p>

        <div v-if="buttonText" class="mt-10">
          <a
            :href="buttonLink"
            class="inline-flex items-center justify-center px-8 py-3 rounded-full bg-green-900 text-white text-lg font-semibold shadow-lg shadow-green-900/30 hover:bg-green-800 transition-all"
          >
            {{ buttonText }}
          </a>
        </div>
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
  badge: 'Launch Today',
  main: {
    before: 'Ready to elevate your game?',
    start: 'Start your',
    highlight: '7-day free trial',
    end: '',
    after: 'today.',
    description: 'Experience the ease of automation, the power of analytics, and the impact of seamless integration. Your journey begins now!'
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
      console.warn('Failed to parse Launch Today field:', err)
      return null
    }
  }
  return value
}

const badgeText = computed(() => {
  const parsed = parseField(props.pageData?.launch_today_badge5)
  return parsed?.title || FALLBACK.badge
})

const mainContent = computed(() => {
  const parsed = parseField(props.pageData?.launch_today_main5) || {}
  return {
    before: parsed.before || FALLBACK.main.before,
    start: parsed.start || FALLBACK.main.start,
    highlight: parsed.highlight || FALLBACK.main.highlight,
    end: parsed.end || FALLBACK.main.end,
    after: parsed.after || FALLBACK.main.after,
    description: parsed.description || FALLBACK.main.description
  }
})

const buttonData = computed(() => {
  const parsed = parseField(props.pageData?.launch_today_button5)
  return {
    title: parsed?.title || FALLBACK.button.title,
    link: parsed?.link || FALLBACK.button.link
  }
})

const titleParts = computed(() => ({
  before: mainContent.value.before,
  start: mainContent.value.start,
  highlight: mainContent.value.highlight,
  end: mainContent.value.end,
  after: mainContent.value.after
}))

const descriptionText = computed(() => mainContent.value.description)
const buttonText = computed(() => buttonData.value.title)
const buttonLink = computed(() => buttonData.value.link)
</script>
