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
          <div v-if="tabs.length > 0" class="inline-flex rounded-lg bg-white/10 ">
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
      <div v-if="stats.length > 0" class="mt-16 grid grid-cols-2 gap-8 sm:grid-cols-4 sm:gap-x-10">
        <div v-for="stat in stats" :key="stat.id" class="text-center">
          <dt class="text-5xl font-semibold text-white/90">
            {{ stat.value }}<sup v-if="stat.suffix" class="text-2xl text-green-300">{{ stat.suffix }}</sup>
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
  badge: 'Customer Data Platform',
  title: 'Elevate your brand with our marketing magic',
  description: 'Explore our diverse industry solutions, meticulously crafted to meet the unique demands.'
})

const stats = ref([...defaultStats])
const tabs = ref([...defaultTabs])
const activeTab = ref('')

// Helper function untuk parse JSON string - handles double-stringified JSON
const parseField = (value) => {
  if (!value) return null
  
  // Jika sudah object/array, return langsung
  if (typeof value === 'object') return value
  
  // Jika string, coba parse (mungkin double-stringified)
  if (typeof value === 'string') {
    try {
      let parsed = JSON.parse(value)
      // Cek jika hasil parse masih string (double-stringified), parse lagi
      if (typeof parsed === 'string') {
        try {
          parsed = JSON.parse(parsed)
        } catch (e2) {
          // tetap pakai hasil parse pertama
        }
      }
      return parsed
    } catch (e) {
      console.warn('Failed to parse:', value, e)
      return value
    }
  }
  
  return value
}

// Helper function untuk parse individual item dalam array (handles stringified items)
const parseArrayItem = (item) => {
  if (!item) return null
  if (typeof item === 'object') return item
  
  // Jika item adalah string, coba parse
  if (typeof item === 'string') {
    try {
      let parsed = JSON.parse(item)
      // Handle double-stringified
      if (typeof parsed === 'string') {
        try {
          parsed = JSON.parse(parsed)
        } catch (e2) {
          // tetap pakai hasil parse pertama
        }
      }
      return parsed
    } catch (e) {
      console.warn('Failed to parse array item:', item, e)
      return item
    }
  }
  
  return item
}

// Helper function untuk convert ke array - handles array of JSON strings
const toArray = (value) => {
  if (!value) return []
  
  const parsed = parseField(value)
  
  if (Array.isArray(parsed)) {
    // Setiap item dalam array mungkin berupa JSON string, parse masing-masing
    return parsed.map(item => parseArrayItem(item)).filter(item => item !== null)
  }
  
  if (typeof parsed === 'object' && parsed !== null) {
    // Jika object memiliki property items yang array
    if (Array.isArray(parsed.items)) {
      return parsed.items.map(item => parseArrayItem(item)).filter(item => item !== null)
    }
    // Jika object biasa, wrap dalam array
    return [parsed]
  }
  
  return []
}

// Load Badge
const loadBadge = (data) => {
  try {
    const badgeData = parseField(data.customerData_badge5)
    
    if (Array.isArray(badgeData) && badgeData.length > 0) {
      const first = badgeData[0]
      content.value.badge = first.title || first.text || first.label || content.value.badge
    } else if (badgeData && typeof badgeData === 'object') {
      content.value.badge = badgeData.title || badgeData.text || badgeData.label || content.value.badge
    } else if (typeof badgeData === 'string') {
      content.value.badge = badgeData
    }
  } catch (e) {
    console.error('Error loading badge:', e)
  }
}

// Load Main Content
const loadMain = (data) => {
  try {
    let mainData = data.customerData_main5
    
    // Jika string, parse dulu
    if (typeof mainData === 'string') {
      mainData = parseField(mainData)
    }
    
    // Jika array, ambil elemen pertama
    if (Array.isArray(mainData) && mainData.length > 0) {
      mainData = mainData[0]
    }
    
    if (mainData && typeof mainData === 'object') {
      if (mainData.content) {
        // Format: {content: "...", title: "..."}
        content.value.description = mainData.content
        content.value.title = mainData.title || content.value.title
      } else if (mainData.title) {
        // Format lain
        content.value.title = mainData.title
        content.value.description = mainData.description || mainData.text || content.value.description
      }
    }
  } catch (e) {
    console.error('Error loading main content:', e)
  }
}

// Load Stats (customerData_total5)
const loadStats = (data) => {
  try {
    const statsData = toArray(data.customerData_total5)
    
    if (!statsData || statsData.length === 0) {
      stats.value = [...defaultStats]
      return
    }

    stats.value = statsData.map((entry, index) => {
      // Ambil value dari title atau content
      const rawValue = entry.title || entry.value || ''
      const valueStr = rawValue.toString().trim()
      
      // Pisahkan angka dan suffix (karakter terakhir non-angka)
      const match = valueStr.match(/^(.+?)([^\d\s]+)$/)
      
      let numericValue = valueStr
      let suffix = ''
      
      if (match) {
        numericValue = match[1].trim()
        suffix = match[2].trim()
      }
      
      return {
        id: entry.id || `stat-${index}`,
        value: numericValue,
        suffix: suffix,
        label: entry.content || entry.description || entry.label || ''
      }
    })
  } catch (e) {
    console.error('Error loading stats:', e)
    stats.value = [...defaultStats]
  }
}

// Load Tabs (customerData_item5 atau customerData_items5)
const loadTabs = (data) => {
  try {
    // Coba kedua nama field
    let tabsData = toArray(data.customerData_item5)
    
    // Jika kosong, coba dengan 'items' (jamak)
    if (!tabsData || tabsData.length === 0) {
      tabsData = toArray(data.customerData_items5)
    }
    
    if (!tabsData || tabsData.length === 0) {
      tabs.value = [...defaultTabs]
      activeTab.value = ''
      return
    }

    tabs.value = tabsData.map((entry, index) => ({
      key: entry.id || entry.key || `tab-${index}`,
      label: entry.title || entry.name || entry.label || `Tab ${index + 1}`,
      description: entry.content || entry.description || entry.text || ''
    }))

    // Set active tab ke tab pertama
    if (tabs.value.length > 0) {
      activeTab.value = tabs.value[0].key
    }
  } catch (e) {
    console.error('Error loading tabs:', e)
    tabs.value = [...defaultTabs]
    activeTab.value = ''
  }
}

// Main load function
const loadData = () => {
  const data = props.pageData || {}
  
  // Debug: log data yang diterima
  console.log('Loading pageData:', data)
  
  loadBadge(data)
  loadMain(data)
  loadStats(data)
  loadTabs(data)
  
  // Debug: log hasil parsing
  console.log('Loaded content:', content.value)
  console.log('Loaded stats:', stats.value)
  console.log('Loaded tabs:', tabs.value)
}

// Watch for changes in pageData
watch(
  () => props.pageData,
  () => {
    loadData()
  },
  { deep: true, immediate: true }
)

// Computed property untuk active tab content
const activeContent = computed(() => {
  if (!activeTab.value || tabs.value.length === 0) return ''
  
  const tab = tabs.value.find(item => item.key === activeTab.value)
  return tab?.description || ''
})

// Computed property untuk format title dengan line break
const formattedTitle = computed(() => {
  const title = content.value.title || ''
  if (!title) return ''
  
  // Jika sudah ada HTML tag, return as is
  if (title.includes('<br') || title.includes('<span')) return title

  // Split by "our" dan format
  const parts = title.split(' our ')
  if (parts.length > 1) {
    return `${parts[0]} <br /> <span class="bg-white/20 px-2">our</span> ${parts.slice(1).join(' our ')}`
  }
  
  return title
})
</script>