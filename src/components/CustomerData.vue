<template>
  <section class="relative overflow-hidden bg-[#0e5135] text-white">
    <div class="absolute -left-32 top-0 hidden h-64 w-64 rounded-full border border-[#1e6f4b] md:block"></div>
    <div class="absolute -right-24 bottom-0 hidden h-72 w-72 rounded-full border border-[#1e6f4b] md:block"></div>

    <div class="mx-auto max-w-6xl px-4 py-16 sm:px-6 sm:py-20 lg:px-8 lg:py-24">
      <div class="grid gap-12 lg:grid-cols-2">
        <div class="space-y-6">
          <span class="inline-flex items-center rounded-full bg-white/10 px-4 py-1 text-sm font-semibold tracking-wide">
            {{ content.badge }}
          </span>
          <div>
            <h2 class="text-3xl font-semibold leading-tight sm:text-4xl" v-html="formattedTitle"></h2>
            <p class="mt-4 text-lg font-light text-white">
              {{ content.description }}
            </p>
          </div>
        </div>

        <div class="space-y-6">
          <div class="inline-flex rounded-lg bg-white/10 ">
            <button
              v-for="tab in tabs"
              :key="tab.key"
              class="rounded-lg px-6 py-2 text-sm font-semibold"
              :class="tab.key === activeTab ? 'bg-lime-200 text-[#0e5135]' : 'text-white'"
              @click="activeTab = tab.key"
            >
              {{ tab.label }}
            </button>
          </div>
          <p class="text-lg text-white">
            {{ activeContent }}
          </p>
        </div>
      </div>

      <!-- Stats Section -->
      <div class="mt-16 grid grid-cols-2 gap-8 sm:grid-cols-4 sm:gap-x-10">
        <div v-for="stat in stats" :key="stat.id" class="text-center">
          <dt class="text-5xl font-semibold text-white/90">
            {{ stat.value }}<sup class="text-2xl text-green-300">{{ stat.suffix }}</sup>
          </dt>
          <dd class="mt-3 text-sm font-semibold text-white">{{ stat.label }}</dd>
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

const defaultStats = []

const defaultTabs = []

const content = ref({
  badge: '',
  title: '',
  description: ''
})

const stats = ref([...defaultStats])
const tabs = ref([...defaultTabs])
const activeTab = ref(defaultTabs[0]?.key || '')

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

const toArray = (value) => {
  const parsed = parseField(value)
  if (!parsed) return []
  if (Array.isArray(parsed)) return parsed
  if (Array.isArray(parsed?.items)) return parsed.items
  if (typeof parsed === 'object') return [parsed]
  return []
}

const loadBadge = (data) => {
  const entry = parseField(data.customerData_badge5)
  if (Array.isArray(entry)) {
    content.value.badge = entry[0]?.title || entry[0]?.text || content.value.badge
    return
  }
  if (entry) {
    content.value.badge = entry.title || entry.text || entry.label || content.value.badge
  }
}

const loadMain = (data) => {
  const entry = Array.isArray(data.customerData_main5)
    ? parseField(data.customerData_main5[0])
    : parseField(data.customerData_main5)

  if (entry && typeof entry === 'object') {
    content.value.title = entry.title || entry.heading || content.value.title
    content.value.description = entry.content || entry.description || content.value.description
  }
}

const loadStats = (data) => {
  const entries = toArray(data.customerData_total5)
  if (!entries.length) {
    stats.value = [...defaultStats]
    return
  }

  stats.value = entries.map((entry, index) => {
    const titleValue = entry.title || entry.value || defaultStats[index]?.value || ''
    const lastChar = titleValue.toString().trim().slice(-1)
    const valueWithoutSuffix = titleValue.toString().trim().slice(0, -1).trim()
    
    return {
      id: entry.id || entry.key || index,
      value: valueWithoutSuffix || titleValue,
      suffix: lastChar || '',
      label: entry.content || entry.description || defaultStats[index]?.label || ''
    }
  })
}

const loadTabs = (data) => {
  const entries = toArray(data.customerData_item5)
  if (!entries.length) {
    tabs.value = [...defaultTabs]
    activeTab.value = tabs.value[0]?.key || ''
    return
  }

  tabs.value = entries.map((entry, index) => ({
    key: entry.id || entry.key || `tab-${index}`,
    label: entry.title || entry.name || `Tab ${index + 1}`,
    description: entry.content || entry.description || defaultTabs[index]?.description || ''
  }))

  activeTab.value = tabs.value[0]?.key || ''
}

const loadData = () => {
  const data = props.pageData || {}
  loadBadge(data)
  loadMain(data)
  loadStats(data)
  loadTabs(data)
}

watch(
  () => props.pageData,
  () => loadData(),
  { deep: true, immediate: true }
)

const activeContent = computed(() => {
  const tab = tabs.value.find(item => item.key === activeTab.value)
  return tab?.description || ''
})

const formattedTitle = computed(() => {
  const title = content.value.title || ''
  if (!title) return ''
  if (title.includes('<br')) return title

  const parts = title.split(' our ')
  if (parts.length > 1) {
    return `${parts[0]} <br /> <span class="bg-white/20 px-2">our</span>${parts.slice(1).join(' our ')}`
  }
  return title
})
</script>
