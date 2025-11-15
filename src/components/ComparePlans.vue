<template>
  <section class="py-16 bg-white px-4 sm:px-6 lg:px-8">
    <div class="mx-auto max-w-6xl">
      <div class="overflow-hidden rounded-3xl border border-gray-200 bg-white shadow-sm">
        <!-- Header -->
        <div class="grid gap-6 border-b border-gray-200 bg-gray-50 px-6 py-8 text-center sm:text-left" :style="gridStyle">
          <div>
            <p class="text-2xl font-semibold text-gray-900">{{ header.title }}</p>
            <p class="mt-2 text-sm text-gray-500">{{ header.subtitle }}</p>
          </div>
          <div
            v-for="plan in plans"
            :key="plan.key"
            class="space-y-1"
          >
            <p class="text-lg font-semibold text-gray-700">{{ plan.name }}</p>
            <p class="text-emerald-700 text-2xl font-semibold">{{ plan.price }} <span class="text-base font-normal text-gray-500">{{ plan.cadence }}</span></p>
          </div>
        </div>

        <!-- Metrics -->
        <div class="divide-y divide-gray-100">
          <div
            v-for="metric in metrics"
            :key="metric.title"
            class="grid gap-6 bg-gray-50 px-6 py-6 text-center sm:text-left"
            :style="gridStyle"
          >
            <div>
              <p class="font-semibold text-gray-900">{{ metric.title }}</p>
              <p class="text-sm text-gray-500">{{ metric.subtitle }}</p>
            </div>
            <div
              v-for="plan in plans"
              :key="`${metric.title}-${plan.key}`"
              class="text-2xl font-semibold text-gray-900"
            >
              {{ getMetricValue(metric.values, plan.key) }}
            </div>
          </div>
        </div>

        <!-- Feature Comparison -->
        <div class="divide-y divide-gray-100">
          <div
            v-for="feature in features"
            :key="feature.title"
            class="grid gap-6 px-6 py-6 text-center sm:text-left"
            :style="gridStyle"
          >
            <div>
              <p class="font-semibold text-gray-900">{{ feature.title }}</p>
              <p class="text-sm text-gray-500">{{ feature.subtitle }}</p>
            </div>
            <div
              v-for="plan in plans"
              :key="`${feature.title}-${plan.key}`"
              class="flex items-center justify-center"
            >
              <span
                v-if="getFeatureValue(feature.values, plan.key)"
                class="flex h-8 w-8 items-center justify-center rounded-full border border-emerald-600 text-emerald-700"
              >
                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </span>
              <span v-else class="text-3xl text-gray-300">–</span>
            </div>
          </div>
        </div>

        <!-- CTA Buttons -->
        <div class="grid gap-4 border-t border-gray-200 px-6 py-6 sm:grid-cols-3">
          <a
            v-for="plan in plans"
            :key="`cta-${plan.key}`"
            :href="plan.link"
            class="rounded-full px-6 py-3 text-center font-semibold transition"
            :class="plan.highlight ? 'bg-emerald-900 text-white shadow-lg shadow-emerald-900/20' : 'bg-gray-100 text-gray-700 hover:bg-gray-200'"
          >
            {{ plan.buttonLabel }}
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, ref, watch } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const header = ref({
  title: 'Compare plans',
  subtitle: 'Transparent pricing for every stage.'
})

const plans = ref([
  { key: 'start', name: 'Start', price: '$19', cadence: '/mo', buttonLabel: 'Select Start', link: '#', highlight: false },
  { key: 'pro', name: 'Pro', price: '$49', cadence: '/mo', buttonLabel: 'Select Pro', link: '#', highlight: true },
  { key: 'elite', name: 'Elite', price: '$99', cadence: '/mo', buttonLabel: 'Select Elite', link: '#', highlight: false }
])

const metrics = ref([
  {
    title: 'Time management integration',
    subtitle: 'Tackle the right tasks at the right time.',
    values: { start: '0%', pro: '3%', elite: '5%' }
  },
  {
    title: 'Customizable reporting dashboard',
    subtitle: 'Analyze and report on performance.',
    values: { start: '25', pro: '50', elite: '75' }
  },
  {
    title: 'Detailed transaction payloads',
    subtitle: 'Report progress on the given payload.',
    values: { start: '10+', pro: '25+', elite: '50+' }
  }
])

const features = ref([
  {
    title: 'Time management integration',
    subtitle: 'Tackle the right tasks at the right time.',
    values: { start: true, pro: true, elite: true }
  },
  {
    title: 'Customizable reporting dashboard',
    subtitle: 'Analyze and report on performance.',
    values: { start: true, pro: true, elite: true }
  },
  {
    title: 'Detailed transaction payloads',
    subtitle: 'Report progress on the given payload.',
    values: { start: false, pro: true, elite: true }
  },
  {
    title: 'Basic registration and ticketing',
    subtitle: 'Route to increase team productivity.',
    values: { start: false, pro: false, elite: true }
  }
])

const planKeys = computed(() => plans.value.map(plan => plan.key))

const gridStyle = computed(() => ({
  gridTemplateColumns: `2fr repeat(${planKeys.value.length}, minmax(0, 1fr))`
}))

const parseField = (data) => {
  if (!data) return null
  if (typeof data === 'string') {
    try {
      return JSON.parse(data)
    } catch (error) {
      console.warn('Failed to parse compare plans data:', error)
      return null
    }
  }
  return data
}

const normalizePlans = (planList) => {
  if (!Array.isArray(planList)) return
  plans.value = planList.map((plan, index) => ({
    key: plan.key || plan.slug || plan.name?.toLowerCase() || `plan-${index}`,
    name: plan.name || plan.title || `Plan ${index + 1}`,
    price: plan.price || '$0',
    cadence: plan.cadence || plan.cycle || '/mo',
    buttonLabel: plan.buttonLabel || plan.button || `Select ${plan.name || plan.title || `Plan ${index + 1}`}`,
    link: plan.link || '#',
    highlight: !!plan.highlight
  }))
}

const normalizeMetrics = (metricList) => {
  if (!Array.isArray(metricList)) return
  metrics.value = metricList.map(metric => ({
    title: metric.title || 'Metric',
    subtitle: metric.subtitle || metric.content || '',
    values: metric.values || {}
  }))
}

const normalizeFeatures = (featureList) => {
  if (!Array.isArray(featureList)) return
  features.value = featureList.map(feature => ({
    title: feature.title || 'Feature',
    subtitle: feature.subtitle || feature.content || '',
    values: feature.values || {}
  }))
}

const extractArray = (value) => {
  if (!value) return null
  if (Array.isArray(value)) return value
  if (typeof value === 'string') {
    try {
      const parsed = JSON.parse(value)
      return Array.isArray(parsed) ? parsed : null
    } catch {
      return null
    }
  }
  return null
}

const loadData = () => {
  const data = props.pageData || {}
  const headerData = parseField(data.pricing_compare5)
  if (headerData) {
    header.value = {
      title: headerData.title || header.value.title,
      subtitle: headerData.subtitle || headerData.content || header.value.subtitle
    }
  }

  const plansData = extractArray(data.pricing_plan5)
  if (plansData) normalizePlans(plansData)

  const metricsData = extractArray(data.pricing_metric5)
  if (metricsData) normalizeMetrics(metricsData)

  const featuresData = extractArray(data.pricing_feature5)
  if (featuresData) normalizeFeatures(featuresData)
}

watch(
  () => props.pageData,
  () => {
    loadData()
  },
  { deep: true, immediate: true }
)

const getMetricValue = (values, key) => {
  if (!values) return '—'
  if (values[key] !== undefined) return values[key]
  if (typeof key === 'string') {
    const lowerKey = key.toLowerCase()
    if (values[lowerKey] !== undefined) return values[lowerKey]
  }
  return '—'
}

const getFeatureValue = (values, key) => {
  if (!values) return false
  if (values[key] !== undefined) return Boolean(values[key])
  if (typeof key === 'string') {
    const lowerKey = key.toLowerCase()
    if (values[lowerKey] !== undefined) return Boolean(values[lowerKey])
  }
  return false
}
</script>
