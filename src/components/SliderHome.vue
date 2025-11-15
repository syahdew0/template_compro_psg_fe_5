<template>
  <section class="relative overflow-hidden bg-[#f7faf5]">
    <div class="absolute inset-0">
      <div class="absolute -left-32 top-10 w-72 h-72 rounded-full bg-lime-200 blur-3xl opacity-50"></div>
      <div class="absolute right-0 bottom-0 w-96 h-96 rounded-full bg-emerald-200 blur-3xl opacity-40"></div>
    </div>

    <div class="relative mx-auto max-w-7xl px-6 py-16 sm:py-20 lg:py-28">
      <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
        <!-- Left Content -->
        <div class="space-y-8">
          <div
            v-if="heroData.badge"
            class="inline-flex items-center gap-2 rounded-full bg-white px-5 py-2 text-sm font-semibold text-emerald-900 shadow-sm"
          >
            <span class="inline-block h-2 w-2 rounded-full bg-emerald-500"></span>
            {{ heroData.badge }}
          </div>

          <h1 class="text-4xl font-semibold leading-tight text-gray-900 sm:text-5xl lg:text-6xl">
            <span>{{ titleParts.before }}</span>
            <span v-if="titleParts.highlight" class="relative inline-block">
              <span class="relative z-10"> {{ titleParts.highlight }} </span>
              <span class="absolute inset-x-0 bottom-0 h-3 rounded-md bg-lime-300"></span>
            </span>
            <span v-if="titleParts.after"> {{ titleParts.after }}</span>
          </h1>

          <p class="text-lg leading-relaxed text-gray-600 sm:text-xl">
            {{ heroData.content }}
          </p>

          <div class="flex flex-wrap gap-4">
            <a
              :href="heroData.primaryButton.link"
              class="inline-flex items-center justify-center rounded-full bg-emerald-900 px-8 py-3 text-lg font-semibold text-white shadow-lg shadow-emerald-500/20 transition hover:-translate-y-0.5 hover:bg-emerald-800"
            >
              {{ heroData.primaryButton.label }}
            </a>
            <a
              :href="heroData.secondaryButton.link"
              class="inline-flex items-center gap-3 rounded-full bg-white px-6 py-3 text-lg font-semibold text-emerald-900 shadow-sm transition hover:-translate-y-0.5"
            >
              <span class="inline-flex h-10 w-10 items-center justify-center rounded-full border border-gray-200">
                <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14M12 5l7 7-7 7" />
                </svg>
              </span>
              {{ heroData.secondaryButton.label }}
            </a>
          </div>

          <div class="grid gap-6 pt-6 sm:grid-cols-2">
            <div
              v-for="(stat, index) in heroStats"
              :key="`stat-${index}`"
              class="rounded-2xl border border-white/60 bg-white/70 p-5 backdrop-blur"
            >
              <p class="text-sm uppercase tracking-wide text-gray-500">{{ stat.label }}</p>
              <p class="mt-2 text-3xl font-semibold text-gray-900">{{ stat.value }}</p>
              <p v-if="stat.subtext" class="text-sm text-emerald-600">{{ stat.subtext }}</p>
            </div>
          </div>
        </div>

        <!-- Right Visual -->
        <div class="relative">
          <div class="absolute -left-10 top-8 hidden h-24 w-24 rounded-full border-4 border-dashed border-emerald-200 md:block"></div>
          <div class="absolute -right-6 top-0 hidden h-24 w-24 rounded-full border-4 border-dashed border-emerald-200 md:block"></div>

          <div class="relative rounded-[32px] bg-white p-6 shadow-2xl ring-1 ring-black/5">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="inline-block h-3 w-3 rounded-full bg-red-400"></span>
                <span class="inline-block h-3 w-3 rounded-full bg-yellow-400"></span>
                <span class="inline-block h-3 w-3 rounded-full bg-green-400"></span>
              </div>
              <span class="text-sm font-medium text-gray-500">sierra.keydesign.xyz</span>
            </div>

            <div class="mt-6 grid gap-4 sm:grid-cols-2">
              <div
                v-for="(card, index) in dashboardCards"
                :key="`card-${index}`"
                class="rounded-2xl border border-gray-100 bg-gray-50 p-4"
              >
                <p class="text-sm font-medium text-gray-500">{{ card.title }}</p>
                <p class="mt-2 text-2xl font-semibold text-gray-900">{{ card.value }}</p>
                <p class="text-xs font-semibold text-emerald-600">{{ card.trend }}</p>
              </div>
            </div>

            <div class="mt-6 rounded-2xl border border-gray-100 bg-white p-5">
              <div class="flex items-center justify-between text-sm text-gray-500">
                <span>Campaign Performance</span>
                <span>This month</span>
              </div>
              <div class="mt-4 space-y-3">
                <div
                  v-for="(bar, index) in performanceBars"
                  :key="`bar-${index}`"
                  class="space-y-1"
                >
                  <div class="flex items-center justify-between text-sm text-gray-500">
                    <span>{{ bar.label }}</span>
                    <span>{{ bar.value }}%</span>
                  </div>
                  <div class="h-2 rounded-full bg-gray-100">
                    <div
                      class="h-full rounded-full bg-gradient-to-r from-emerald-400 to-lime-300"
                      :style="{ width: `${bar.value}%` }"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="absolute -left-6 bottom-10 hidden rounded-full bg-white p-3 shadow-lg md:block">
            <img v-if="heroData.leftAvatar" :src="heroData.leftAvatar" alt="Avatar" class="h-12 w-12 rounded-full object-cover" />
            <div v-else class="flex h-12 w-12 items-center justify-center rounded-full bg-emerald-100 text-emerald-900 font-semibold">
              PS
            </div>
          </div>
          <div class="absolute -right-4 top-12 hidden rounded-full bg-white p-3 shadow-lg md:block">
            <img v-if="heroData.rightAvatar" :src="heroData.rightAvatar" alt="Avatar" class="h-12 w-12 rounded-full object-cover" />
            <div v-else class="flex h-12 w-12 items-center justify-center rounded-full bg-emerald-100 text-emerald-900 font-semibold">
              SG
            </div>
          </div>
        </div>
      </div>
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

const heroData = ref({
  badge: 'Intelligent Marketing Automation',
  title: 'Revolutionize the way you connect with your audience',
  highlight: 'connect with your audience',
  content: 'Elevate sales and stay ahead in the competitive market by being among the first to benefit from our game-changing solutions.',
  primaryButton: { label: 'Start 7-day free trial', link: '#' },
  secondaryButton: { label: 'How it works', link: '#' },
  leftAvatar: '',
  rightAvatar: ''
})

const heroStats = ref([
  { label: 'Active Campaigns', value: '12', subtext: '+100%' },
  { label: 'Total Subscribers', value: '15,427', subtext: '+9%' },
  { label: 'Audience Growth', value: '1,687', subtext: '+33%' },
  { label: 'Conversion Rate', value: '36%', subtext: '+14%' }
])

const dashboardCards = ref([
  { title: 'Campaign clicks', value: '463', trend: '+52%' },
  { title: 'Total leads', value: '532', trend: '+34%' },
  { title: 'Audience growth', value: '1,687', trend: '+33%' },
  { title: 'Conversion rate', value: '36%', trend: '+14%' }
])

const performanceBars = ref([
  { label: 'Facebook', value: 100 },
  { label: 'YouTube', value: 50 },
  { label: 'Instagram', value: 80 },
  { label: 'TikTok', value: 60 },
  { label: 'LinkedIn', value: 40 }
])

const titleParts = computed(() => {
  const title = heroData.value.title || ''
  const highlight = heroData.value.highlight
  if (highlight) {
    const lowerTitle = title.toLowerCase()
    const lowerHighlight = highlight.toLowerCase()
    const index = lowerTitle.indexOf(lowerHighlight)
    if (index !== -1) {
      return {
        before: title.slice(0, index),
        highlight: title.slice(index, index + highlight.length),
        after: title.slice(index + highlight.length)
      }
    }
  }

  const words = title.split(' ')
  const breakpoint = Math.max(3, Math.floor(words.length / 2))
  return {
    before: words.slice(0, breakpoint).join(' '),
    highlight: words.slice(breakpoint).join(' '),
    after: ''
  }
})

const parse = (data) => {
  if (!data) return null
  if (typeof data === 'string') {
    try {
      return JSON.parse(data)
    } catch (err) {
      console.warn('Failed to parse slider data:', err)
      return null
    }
  }
  return data
}

const getItemByTag = (tag, allData) => {
  const section = allData?.[tag]
  if (!section) return []
  const parseItem = (item) => parse(item) || {}
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)]
}

watchEffect(() => {
  const sliderData = (getItemByTag('slider_home5', props.pageData) || []).filter(Boolean)
  if (!sliderData.length) return

  const firstSlide = sliderData[0] || {}
  heroData.value = {
    badge: firstSlide.badge || firstSlide.subtitle || heroData.value.badge,
    title: firstSlide.title || heroData.value.title,
    highlight: firstSlide.highlight || firstSlide.highlightText || heroData.value.highlight,
    content: firstSlide.content || heroData.value.content,
    primaryButton: {
      label: firstSlide.button?.title || firstSlide.buttonTitle || heroData.value.primaryButton.label,
      link: firstSlide.button?.link || firstSlide.buttonLink || firstSlide.link || heroData.value.primaryButton.link
    },
    secondaryButton: {
      label: firstSlide.secondaryButton?.title || firstSlide.secondaryTitle || 'How it works',
      link: firstSlide.secondaryButton?.link || firstSlide.secondaryLink || '#'
    },
    leftAvatar: firstSlide.leftAvatar || '',
    rightAvatar: firstSlide.rightAvatar || ''
  }

  if (Array.isArray(firstSlide.stats)) {
    heroStats.value = firstSlide.stats.slice(0, 4).map((stat) => ({
      label: stat.label || stat.title || 'Metric',
      value: stat.value || stat.number || '0',
      subtext: stat.subtext || stat.growth || ''
    }))
  }

  if (Array.isArray(firstSlide.performance)) {
    performanceBars.value = firstSlide.performance.slice(0, 5).map((item) => ({
      label: item.label || item.title || 'Item',
      value: Number(item.value) || 0
    }))
  }
})
</script>
