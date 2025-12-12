<template>
  <section id="seamlessTool" class="bg-[#f5f8f3] py-20 px-4 sm:px-6 lg:px-8">
    <div class="max-w-5xl mx-auto text-center">
      <span class="inline-block rounded-full bg-white text-emerald-900 px-5 py-1 text-sm font-semibold shadow">
        {{ content.badge }}
      </span>

      <h2 class="mt-6 text-4xl font-bold text-gray-900 sm:text-5xl leading-tight">
        <span v-html="highlightedTitle"></span>
      </h2>

      <p class="mt-5 text-lg text-gray-600">
        {{ content.description }}
      </p>

      <button
        v-if="content.buttonText"
        class="mt-8 inline-flex items-center justify-center rounded-xl bg-emerald-900 px-8 py-3 text-white font-semibold shadow hover:bg-emerald-800 transition-colors"
        @click="handleButtonClick"
      >
        {{ content.buttonText }}
      </button>
    </div>

    <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-5 max-w-5xl mx-auto">
      <div
        v-for="logo in logos"
        :key="logo.id"
        class="rounded-xl bg-white px-8 py-10 flex items-center justify-center "
      >
        <img
          v-if="logo.image"
          :src="logo.image"
          :alt="logo.name"
          class="h-20 object-contain w-full"
        />
        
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

const defaultContent = {}

const defaultLogos = []

const content = ref({ ...defaultContent })
const logos = ref([...defaultLogos])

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

  const badgeData = toArray(data.seamless_badge5)
  if (badgeData.length) {
    const badge = badgeData[0]
    content.value.badge = badge.title || badge.text || badge.content || defaultContent.badge
  } else {
    content.value.badge = defaultContent.badge
  }

  const mainData = toArray(data.seamless_main5)[0] || parseJSON(data.seamless_main5)
  content.value.title = mainData?.title || defaultContent.title
  content.value.highlight = mainData?.highlight || mainData?.highlight_text || defaultContent.highlight
  content.value.description = mainData?.content || mainData?.description || defaultContent.description

  const buttonData = toArray(data.seamless_button5)
  if (buttonData.length) {
    const button = buttonData[0]
    content.value.buttonText = button.title || button.text || button.content || defaultContent.buttonText
    content.value.buttonLink = button.link || button.url || defaultContent.buttonLink
  } else {
    content.value.buttonText = defaultContent.buttonText
    content.value.buttonLink = defaultContent.buttonLink
  }

  const logosData = toArray(data.seamless_item5)
  if (logosData.length) {
    logos.value = logosData.map((logo, index) => ({
      id: logo.id || logo.title || logo.name || `logo-${index}`,
      name: logo.title || logo.name || '',
      image: logo.image || logo.icon || ''
    }))
  } else {
    logos.value = [...defaultLogos]
  }
})

const escapeRegExp = (str) => {
  return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
}

const highlightedTitle = computed(() => {
  const title = content.value.title || ''
  const highlight = content.value.highlight

  if (!highlight) return title

  const regex = new RegExp(`(${escapeRegExp(highlight)})`, 'i')
  return title.replace(regex, '<span class="relative inline-block px-1"><span class="relative z-10">$1</span><span class="absolute left-0 bottom-1 h-3 w-full rounded bg-lime-300 z-0"></span></span>')
})

const handleButtonClick = () => {
  const link = content.value.buttonLink
  if (!link) return

  if (link.startsWith('#')) {
    const id = link.slice(1)
    const target = document.getElementById(id)
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
    return
  }
  window.open(link, '_blank')
}
</script>
