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
import { computed, ref, watch, onMounted } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const header = ref({
  title: 'Compare plans1',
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

const tryParseJSON = (value) => {
  if (typeof value !== 'string') return null
  try {
    return JSON.parse(value)
  } catch {
    return null
  }
}

const normalizeEntry = (entry) => {
  if (typeof entry === 'string') {
    const parsed = tryParseJSON(entry)
    return parsed !== null ? parsed : entry
  }
  return entry
}

const toObjectData = (value) => {
  if (!value) return null
  if (typeof value === 'object') return value
  const parsed = tryParseJSON(value)
  return parsed && typeof parsed === 'object' ? parsed : null
}

const toArrayData = (value) => {
  if (!value) return []
  if (Array.isArray(value)) return value.map(normalizeEntry)
  if (typeof value === 'object') return [value]
  if (typeof value === 'string') {
    const parsed = tryParseJSON(value)
    if (Array.isArray(parsed)) return parsed.map(normalizeEntry)
    if (parsed !== null) return [normalizeEntry(parsed)]
    return [value]
  }
  return []
}

const slugify = (value = '') => value
  .toString()
  .trim()
  .toLowerCase()
  .replace(/[^a-z0-9]+/g, '-')
  .replace(/^-+|-+$/g, '')

const extractValueText = (value) => {
  if (value === null || value === undefined) return ''
  if (typeof value === 'object') {
    if (value.value !== undefined && value.value !== null && value.value !== '') return value.value
    if (value.title !== undefined && value.title !== '') return value.title
    if (value.content !== undefined && value.content !== '') return value.content
    if (value.text !== undefined && value.text !== '') return value.text
  }
  if (typeof value === 'string') return value.trim()
  return value
}

const extractPriceAndCadence = (plan) => {
  if (plan.price) {
    return {
      price: plan.price,
      cadence: plan.cadence || plan.cycle || ''
    }
  }

  const raw = plan.content || plan.value || ''
  const trimmed = typeof raw === 'string' ? raw.trim() : raw
  if (!trimmed) {
    return { price: '$0', cadence: '/mo' }
  }

  const parts = String(trimmed).split(/\s+/)
  return {
    price: parts[0],
    cadence: parts.slice(1).join(' ')
  }
}

const normalizePlans = (planList) => {
  if (!planList.length) return
  const previousPlans = [...plans.value]
  plans.value = planList.map((plan, index) => {
    const name = plan.name || plan.title || `Plan ${index + 1}`
    const { price, cadence } = extractPriceAndCadence(plan)
    const fallback = previousPlans[index] || {}

    return {
      key: plan.key || plan.slug || slugify(name) || slugify(plan.content) || `plan-${index}`,
      name,
      price: price || fallback.price || '$0',
      cadence: cadence || fallback.cadence || '/mo',
      buttonLabel: plan.buttonLabel || plan.button || fallback.buttonLabel || `Select ${name}`,
      link: plan.link || plan.url || fallback.link || '#',
      highlight: typeof plan.highlight === 'boolean' ? plan.highlight : (fallback.highlight ?? index === 1)
    }
  })
}

const applyButtonData = (buttonList) => {
  if (!buttonList.length) return
  plans.value = plans.value.map((plan, index) => {
    const button = buttonList[index]
    if (!button) return plan
    const label = extractValueText(button)
    const buttonLabel = button.title || button.label || label || plan.buttonLabel
    const link = button.link || button.url || button.href || plan.link
    return {
      ...plan,
      buttonLabel: buttonLabel || plan.buttonLabel,
      link: link || plan.link
    }
  })
}

const getRowValues = (data, index) => {
  const baseKey = `item5_${index + 1}`
  const altKey = `Item5_${index + 1}`
  return toArrayData(data[baseKey] || data[altKey])
}

const isBooleanLike = (value) => {
  if (typeof value === 'boolean') return true
  if (typeof value === 'number') return value === 0 || value === 1
  if (typeof value === 'string') {
    const normalized = value.trim().toLowerCase()
    return ['true', 'false', 'yes', 'no', '1', '0'].includes(normalized)
  }
  return false
}

const toBooleanValue = (value) => {
  if (typeof value === 'boolean') return value
  if (typeof value === 'number') return value !== 0
  if (typeof value === 'string') {
    const normalized = value.trim().toLowerCase()
    if (['true', 'yes', '1'].includes(normalized)) return true
    if (['false', 'no', '0', '-', '–'].includes(normalized)) return false
  }
  return Boolean(value)
}

const buildValueMap = (rowValues, isFeatureRow) => {
  return plans.value.reduce((acc, plan, planIndex) => {
    const value = rowValues[planIndex]
    acc[plan.key] = isFeatureRow
      ? toBooleanValue(value)
      : (value === undefined || value === null || value === '' ? '—' : value)
    return acc
  }, {})
}

const buildRowsFromData = (data) => {
  const rows = toArrayData(data.compare_main5)
  if (!rows.length) return false

  const newMetrics = []
  const newFeatures = []

  rows.forEach((row, index) => {
    const rawValues = getRowValues(data, index).map(entry => extractValueText(entry))
    const isFeatureRow = rawValues.length > 0 && rawValues.every(value => isBooleanLike(value))
    const values = buildValueMap(rawValues, isFeatureRow)

    const baseRow = {
      title: row.title || row.name || `Row ${index + 1}`,
      subtitle: row.subtitle || row.content || row.description || ''
    }

    if (isFeatureRow) {
      newFeatures.push({ ...baseRow, values })
    } else {
      newMetrics.push({ ...baseRow, values })
    }
  })

  if (newMetrics.length) metrics.value = newMetrics
  if (newFeatures.length) features.value = newFeatures

  return newMetrics.length > 0 || newFeatures.length > 0
}

const applyFallbackRows = (data) => {
  const fallbackMetrics = toArrayData(data.pricing_metric5)
  if (fallbackMetrics.length) {
    metrics.value = fallbackMetrics.map(metric => ({
      title: metric.title || 'Metric',
      subtitle: metric.subtitle || metric.content || '',
      values: metric.values || {}
    }))
  }

  const fallbackFeatures = toArrayData(data.pricing_feature5)
  if (fallbackFeatures.length) {
    features.value = fallbackFeatures.map(feature => ({
      title: feature.title || 'Feature',
      subtitle: feature.subtitle || feature.content || '',
      values: feature.values || {}
    }))
  }
}

const applyData = (data = {}) => {
  if (!data || typeof data !== 'object') return

  const headerData = toObjectData(data.compare5)
  if (headerData) {
    header.value = {
      title: headerData.title || header.value.title,
      subtitle: headerData.subtitle || headerData.content || header.value.subtitle
    }
  }

  let plansData = toArrayData(data.compare_atribut5)
  if (!plansData.length) plansData = toArrayData(data.pricing_plan5)
  if (plansData.length) normalizePlans(plansData)

  const buttonData = toArrayData(data.compare_button)
  if (buttonData.length) applyButtonData(buttonData)

  const hasRows = buildRowsFromData(data)
  if (!hasRows) {
    applyFallbackRows(data)
  }
}

const loadDataFromLocalStorage = () => {
  if (typeof window === 'undefined' || !window?.localStorage) return false
  const raw = localStorage.getItem('customPageData:Pricing')
  if (!raw) return false
  try {
    const parsed = JSON.parse(raw)
    applyData(parsed)
    return true
  } catch (error) {
    console.warn('Failed to parse customPageData:Pricing:', error)
    return false
  }
}

onMounted(() => {
  const loaded = loadDataFromLocalStorage()
  if (!loaded) {
    applyData(props.pageData || {})
  }
})

watch(
  () => props.pageData,
  (newValue) => {
    if (newValue && typeof newValue === 'object' && Object.keys(newValue).length) {
      applyData(newValue)
    }
  },
  { deep: true }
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
