<template>
  <section class="bg-white py-20 px-4 sm:px-6 lg:px-8" id="flexiblePricing">
    <div class="max-w-6xl mx-auto text-center">
      <span class="inline-block bg-emerald-50 text-emerald-900 font-semibold rounded-full px-4 py-1 text-sm">
        {{ badge }}
      </span>

      <h2 class="mt-6 text-4xl sm:text-5xl font-bold text-gray-900 leading-tight" v-html="highlightedTitle"></h2>

      <p class="mt-4 text-gray-600 text-lg max-w-3xl mx-auto" v-html="description"></p>

      <div class="mt-8 inline-flex items-center space-x-4 bg-gray-100 rounded-full px-6 py-2 text-sm font-semibold">
        <button
          class="relative px-4 py-1 rounded-full transition-colors"
          :class="billingCycle === 'monthly' ? 'text-white bg-emerald-900' : 'text-gray-500'"
          @click="billingCycle = 'monthly'"
        >
          Monthly
        </button>
        <div class="w-6 h-3 rounded-full bg-gray-300 flex items-center px-0.5">
          <span
            class="block w-3 h-3 bg-white rounded-full shadow transition-transform duration-200"
            :class="billingCycle === 'annually' ? 'translate-x-3 bg-emerald-900' : ''"
          ></span>
        </div>
        <button
          class="relative px-4 py-1 rounded-full transition-colors"
          :class="billingCycle === 'annually' ? 'text-white bg-emerald-900' : 'text-gray-500'"
          @click="billingCycle = 'annually'"
        >
          Annually
        </button>
      </div>

      <div class="mt-12 grid gap-6 md:grid-cols-3">
        <div
          v-for="plan in displayedPlans"
          :key="plan.id"
          class="rounded-3xl border border-gray-200 bg-emerald-50/50 p-8 text-left flex flex-col"
        >
          <div class="text-emerald-900 font-semibold text-xl">{{ plan.title }}</div>
          <div class="mt-6 flex items-baseline gap-2">
            <span class="text-3xl text-gray-700">$</span>
            <span class="text-5xl font-bold text-gray-900">{{ plan.price }}</span>
            <span class="text-gray-500 text-sm">/ {{ plan.cycle }}</span>
          </div>
          <p class="mt-4 text-gray-600 flex-grow">
            {{ plan.description }}
          </p>
          <button
            class="mt-8 inline-flex justify-center rounded-2xl px-6 py-3 text-sm font-semibold"
            :class="plan.highlight ? 'bg-emerald-900 text-white' : 'bg-white text-emerald-900 border border-emerald-900'"
            @click="handleButtonClick(plan.buttonLink)"
          >
            {{ plan.buttonText }}
          </button>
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

const badge = ref('Flexible Pricing')
const title = ref('Flexible pricing plans. Any scale.')
const description = ref('Whether you are an individual, a small team, or a growing enterprise, we have a plan that aligns perfectly with your goals.')
const billingCycle = ref('monthly')
const plansMonthly = ref([])
const plansAnnually = ref([])
const buttonConfig = ref({
  text: 'Get started',
  link: '/'
})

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

  const badgeData = toArray(data.flexible_badge5)
  if (badgeData.length) {
    badge.value = badgeData[0].title || badgeData[0].text || badge.value
  }

  const mainData = toArray(data.flexible_main5)[0] || parseJSON(data.flexible_main5)
  if (mainData) {
    title.value = mainData.title || title.value
    description.value = mainData.description || mainData.content || description.value
  }

  const cardInfo = toArray(data.flexible_cardTitle5)
  const priceMonthlyData = toArray(data.flexible_price_month5)
  const priceAnnualData = toArray(data.flexible_price_annually5)
  const buttonData = toArray(data.flexible_cardButton5)

  if (buttonData.length) {
    const btn = buttonData[0]
    buttonConfig.value = {
      text: btn.title || btn.text || btn.content || buttonConfig.value.text,
      link: btn.link || btn.url || buttonConfig.value.link
    }
  }

  const mapPlan = (baseItem, priceItem, index, cycleLabel) => ({
    id: baseItem.id || priceItem?.id || `plan-${index}`,
    title: baseItem.title || baseItem.name || `Plan ${index + 1}`,
    price: (priceItem?.title || priceItem?.value || '').replace(/\$/g, '').trim() || '0',
    cycle: cycleLabel,
    description: baseItem.content || baseItem.description || '',
    buttonText: baseItem.buttonText || baseItem.button || buttonConfig.value.text,
    buttonLink: baseItem.buttonLink || baseItem.link || buttonConfig.value.link,
    highlight: Boolean(baseItem.highlight || baseItem.featured)
  })

  plansMonthly.value = cardInfo.map((item, index) => mapPlan(item, priceMonthlyData[index], index, 'month'))
  plansAnnually.value = cardInfo.map((item, index) => mapPlan(item, priceAnnualData[index], index, 'year'))
})

const displayedPlans = computed(() => (
  billingCycle.value === 'annually' && plansAnnually.value.length
    ? plansAnnually.value
    : plansMonthly.value.length ? plansMonthly.value : [
      { id: 'personal', title: 'Personal', price: '19', cycle: 'month', description: 'Protect your data with best-in-class security and compliance.', buttonText: buttonConfig.value.text, buttonLink: buttonConfig.value.link, highlight: false },
      { id: 'professional', title: 'Professional', price: '89', cycle: 'month', description: 'Advanced support and powerful tools to scale your team.', buttonText: buttonConfig.value.text, buttonLink: buttonConfig.value.link, highlight: true },
      { id: 'enterprise', title: 'Enterprise', price: '299', cycle: 'month', description: 'Security and compliance for complex operations.', buttonText: buttonConfig.value.text, buttonLink: buttonConfig.value.link, highlight: false }
    ]
))

const handleButtonClick = (link) => {
  if (!link) return
  if (link.startsWith('#')) {
    const target = document.getElementById(link.slice(1))
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
    return
  }

  if (link.startsWith('http')) {
    window.open(link, '_blank')
  } else {
    window.location.href = link
  }
}

const highlightedTitle = computed(() => {
  const text = title.value || ''
  const words = text.split(' ')

  if (words.length < 3) return text

  const before = words.slice(0, 1).join(' ')
  const highlightWords = words.slice(1, 3).join(' ')
  const after = words.slice(3).join(' ')

  const highlight = `<span class="relative inline-block px-1"><span class="relative z-10">${highlightWords}</span><span class="absolute left-0 bottom-1 h-3 w-full bg-lime-300 rounded"></span></span>`

  return [before, highlight, after].filter(Boolean).join(' ')
})
</script>
