<template>
  <section class="relative">
    <!-- Hero area with background -->
    <div class="bg-[#F2F5F1] pb-20 pt-20 sm:pb-64 sm:pt-24 lg:pb-72 lg:pt-28">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <div class="space-y-5 text-center">
          <h1 class="text-3xl mt-16 font-bold leading-tight text-gray-900 sm:text-4xl lg:text-5xl">
            <template v-for="(part, index) in heroTitleParts" :key="index">
              <span
                v-if="part.highlight"
                class="relative inline-block px-1"
              >
                <span class="relative z-10">{{ part.text }}</span>
                <span
                  class="absolute inset-x-0 bottom-2 block h-3 rounded-md bg-lime-300"
                  aria-hidden="true"
                ></span>
              </span>
              <span v-else>{{ part.text }}</span>
              <span v-if="index < heroTitleParts.length - 1">&nbsp;</span>
            </template>
          </h1>
          <p class="mx-auto max-w-2xl text-base text-gray-600 sm:text-base">
            {{ hero.description }}
          </p>
          <div
            v-if="hero.breadcrumbParent || hero.breadcrumbCurrent"
            class="flex items-center justify-center gap-2 pt-2 text-sm text-gray-600"
          >
            <router-link
              to="/"
              class="transition-colors duration-200 hover:text-gray-900"
            >
              {{ hero.breadcrumbParent }}
            </router-link>
            <span>›</span>
            <span class="font-medium text-gray-900">{{ hero.breadcrumbCurrent }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Cards area with white background -->
    <div class="bg-white pb-8 mt-24 pt-56 sm:pb-16 sm:pt-64 lg:pb-16 lg:pt-72">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <div class="relative -mt-[28rem] grid gap-8 sm:-mt-[32rem] md:grid-cols-2 lg:-mt-[36rem] lg:grid-cols-3">
          <article
            v-for="card in cards"
            :key="card.key"
            class="flex h-full flex-col rounded-3xl border bg-white p-8 shadow-sm transition duration-300 hover:shadow-md"
            :class="card.highlight ? 'border-emerald-500' : 'border-gray-200'"
          >
            <div class="space-y-2">
              <p class="text-2xl font-bold text-gray-900">
                {{ card.title }}
              </p>
              <p v-if="card.subtitle" class="text-sm font-medium text-emerald-700">
                {{ card.subtitle }}
              </p>
            </div>
            <ul class="mt-6 flex flex-1 flex-col space-y-4 text-sm text-gray-700">
              <li
                v-for="(feature, index) in card.features"
                :key="`${card.key}-${index}`"
                class="leading-relaxed"
              >
                {{ feature }}
              </li>
            </ul>
            <div class="mt-8 border-t border-gray-100 pt-6">
              <p class="flex items-baseline text-gray-900">
                <span class="text-sm font-medium">$</span>
                <span class="ml-1 text-5xl font-bold tracking-tight">{{ card.price.replace('$', '') }}</span>
                <span class="ml-2 text-base font-normal text-gray-600">
                  {{ card.cadence }}
                </span>
              </p>
              <p v-if="card.footnote" class="mt-2 text-sm text-gray-500">
                {{ card.footnote }}
              </p>
              <a
                :href="card.link || '#'"
                class="mt-6 inline-flex w-full items-center justify-center rounded-full px-6 py-3.5 text-base font-semibold transition-colors duration-200"
                :class="card.highlight
                  ? 'bg-emerald-800 text-white hover:bg-emerald-700'
                  : 'bg-gray-100 text-gray-900 hover:bg-gray-200'"
              >
                {{ card.buttonLabel }}
              </a>
            </div>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, ref, watch, watchEffect } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const hero = ref({
  badge: '',
  title: '',
  highlight: '',
  description: '',
  breadcrumbParent: 'Home',
  breadcrumbCurrent: 'Pricing'
})
const cards = ref([])
const parseField = (value) => {
  if (!value) return null
  if (typeof value === 'string') {
    try {
      return JSON.parse(value)
    } catch {
      return value
    }
  }
  return value
}

const toObjectArray = (value) => {
  const parsed = parseField(value)
  if (!parsed) return []
  if (Array.isArray(parsed)) {
    return parsed
      .map((item) => parseField(item) ?? item) // parse stringified items
      .filter(Boolean)
  }
  if (Array.isArray(parsed?.items)) return parsed.items
  if (typeof parsed === 'object') return [parsed]
  return []
}

const sanitizePrice = (price, fallback) => {
  if (price === null || price === undefined || price === '') return fallback
  if (typeof price === 'number') return `$${price}`
  const trimmed = String(price).trim()
  if (trimmed.startsWith('$')) return trimmed
  return `$${trimmed}`
}

// const normalizeFeatures = (item) => {
//   if (!item) return []
//   if (Array.isArray(item.features)) {
//     return item.features.filter(Boolean).map(String)
//   }
//   if (typeof item.content === 'string') {
//     return item.content.split(/\r?\n/).map(str => str.trim()).filter(Boolean)
//   }
//   if (typeof item.description === 'string') {
//     return item.description.split(/\r?\n/).map(str => str.trim()).filter(Boolean)
//   }
//   return []
// }

const extractText = (item, fallback = '') => {
  if (!item) return fallback
  return (
    item.title ||
    item.name ||
    item.text ||
    item.label ||
    item.heading ||
    fallback
  )
}

const extractContent = (item, fallback = '') => {
  if (!item) return fallback
  return item.content || item.description || item.body || fallback
}

const buildCardsFromSpecificTags = (data) => {
  const titleEntries = toObjectArray(data.pricing_card_tittle5)
  const buttonEntries = toObjectArray(data.pricing_card_button5)
  const priceEntries = toObjectArray(data.price_month5)

  const featureGroupsRaw = [
    toObjectArray(data.pricing_content5_1),
    toObjectArray(data.pricing_content5_2),
    toObjectArray(data.pricing_content5_3)
  ]

  const featureGroups = featureGroupsRaw.map(group =>
    group
      .map(item => extractText(item) || extractContent(item))
      .filter(Boolean)
  )

  const featuresCount = featureGroups.filter(group => group.length > 0).length
  let cardCount = titleEntries.length
  if (!cardCount && featuresCount) cardCount = featuresCount
  if (!cardCount && priceEntries.length) cardCount = priceEntries.length

  if (!cardCount) return false

  const getButtonData = (index) => {
    const entry = buttonEntries[index] || buttonEntries[0] || {}
    return {
      label: extractText(entry, 'Purchase now'),
      link: entry.link || entry.url || entry.href || '#'
    }
  }

  cards.value = Array.from({ length: cardCount }, (_, index) => {
    const titleEntry = titleEntries[index]
    const priceEntry = priceEntries[index] || priceEntries[0] || {}
    const buttonData = getButtonData(index)
    const features = featureGroups[index]?.length
      ? featureGroups[index]
      : []

    return {
      key: titleEntry?.id || titleEntry?.slug || titleEntry?.key || `plan-${index}`,
      title: extractText(titleEntry, `Plan ${index + 1}`),
      subtitle: '',
      features,
      price: sanitizePrice(priceEntry?.title || priceEntry?.price || priceEntry?.value, '$0'),
      cadence: priceEntry?.content || priceEntry?.subtitle || priceEntry?.cadence || '/month',
      footnote: '',
      buttonLabel: buttonData.label,
      link: buttonData.link || '#',
      highlight: index === 1
    }
  })

  return true
}

const applyHeroFromSpecificTag = (data) => {
  const breadcrumbEntries = toObjectArray(data.router_pricing5)
  if (breadcrumbEntries.length) {
    const breadcrumb = breadcrumbEntries[0]
    hero.value = {
      ...hero.value,
      breadcrumbParent: extractText(breadcrumb, 'Home'),
      breadcrumbCurrent: extractContent(breadcrumb, 'Pricing')
    }
  }

  const entries = toObjectArray(data.pricing_main5)
  if (!entries.length) return false
  const entry = entries[0]
  hero.value = {
    ...hero.value,
    title: entry.title || hero.value.title || '',
    description: extractContent(entry, hero.value.description || ''),
    highlight: hero.value.highlight || entry.highlight || ''
  }
  return true
}

const loadData = () => {
  const data = props.pageData || {}
  const heroApplied = applyHeroFromSpecificTag(data)
  const cardsApplied = buildCardsFromSpecificTags(data)

  if (!heroApplied) {
    hero.value = {
      badge: '',
      title: '',
      highlight: '',
      description: '',
      breadcrumbParent: 'Home',
      breadcrumbCurrent: 'Pricing'
    }
  }

  if (!cardsApplied) {
    cards.value = []
  }
}

watch(
  () => props.pageData,
  () => loadData(),
  { deep: true, immediate: true }
)

watchEffect(() => {
  if (!props.pageData || Object.keys(props.pageData).length === 0) {
    hero.value = {
      badge: '',
      title: '',
      highlight: '',
      description: '',
      breadcrumbParent: 'Home',
      breadcrumbCurrent: 'Pricing'
    }
    cards.value = []
  }
})

const heroTitleParts = computed(() => {
  const title = (hero.value.title || '').trim()
  if (!title) return []

  const words = title.split(/\s+/)
  if (words.length <= 2) {
    return [{ text: title, highlight: true }]
  }

  const highlighted = words.slice(0, 2).join(' ')
  const remaining = words.slice(2).join(' ')

  const parts = [{ text: highlighted, highlight: true }]
  if (remaining) parts.push({ text: remaining, highlight: false })
  return parts
})
</script>
