<template>
  <section class="bg-[#F2F5F1] py-20 sm:py-24 lg:py-28">
    <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
      <!-- Intro -->
      <div class="text-center space-y-4">
        <p
          v-if="header.badge"
          class="inline-flex items-center rounded-full bg-white px-4 py-1 text-sm font-semibold tracking-wide text-emerald-800 shadow-sm"
        >
          {{ header.badge }}
        </p>
        <h2 class="text-3xl font-semibold text-gray-900 sm:text-4xl lg:text-5xl">
          <span class="relative inline-block">
            <span class="relative z-10">{{ highlightedTitle.highlight }}</span>
            <span
              class="absolute inset-x-0 bottom-1 block h-3 rounded-full bg-lime-300"
              aria-hidden="true"
            ></span>
          </span>
          <span class="block sm:inline sm:pl-3">
            {{ highlightedTitle.rest }}
          </span>
        </h2>
        <p class="mx-auto max-w-2xl text-base text-gray-600 sm:text-lg" v-if="header.description">
          {{ header.description }}
        </p>
      </div>

      <!-- FAQ grid -->
      <div class="mt-12 grid gap-4 md:grid-cols-2 md:auto-rows-max">
        <div
          v-for="(item, index) in items"
          :key="`${item.id || 'faq'}-${index}`"
          class="rounded-2xl bg-white shadow-sm transition-all duration-300 hover:shadow-md self-start"
        >
          <button
            class="group flex w-full items-center justify-between px-6 py-5 text-left text-gray-900"
            @click="toggleItem(index)"
          >
            <span class="text-base font-medium">{{ index + 1 }}. {{ item.question }}</span>
            <svg
              class="h-5 w-5 text-gray-400 transition-transform duration-300 ease-in-out group-hover:text-gray-600 flex-shrink-0 ml-4"
              :class="{ 'rotate-180': isOpen(index) }"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="2"
            >
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          <div
            class="overflow-hidden transition-all duration-300 ease-in-out"
            :style="{ 
              maxHeight: isOpen(index) ? contentHeights[index] + 'px' : '0px',
              opacity: isOpen(index) ? '1' : '0'
            }"
          >
            <div 
              :ref="el => setContentRef(el, index)"
              class="px-6 pb-6 pt-0 text-sm text-gray-600 leading-relaxed"
            >
              {{ item.answer }}
            </div>
          </div>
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

const header = ref({})

const items = ref([])
const openIndex = ref(null)
const contentHeights = ref({})
const contentRefs = ref({})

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
  if (Array.isArray(parsed)) {
    return parsed
      .map((item) => parseField(item) ?? item) // parse stringified items
      .filter(Boolean)
  }
  if (Array.isArray(parsed?.items)) return parsed.items
  if (typeof parsed === 'object') return [parsed]
  return []
}

const loadHeader = (data) => {
  const badgeEntry = parseField(data.question_badge5)
  if (badgeEntry) {
    header.value.badge = badgeEntry.title || badgeEntry.text || badgeEntry.label || header.value.badge
  }

  const headerEntry =
    parseField(data.question_main5) ||
    parseField(data.ask_question_header5) ||
    parseField(data.faq_header5) ||
    parseField(data.faq_main5)

  if (headerEntry && typeof headerEntry === 'object') {
    header.value = {
      ...header.value,
      title: headerEntry.title || headerEntry.heading || header.value.title,
      description: headerEntry.description || headerEntry.content || header.value.description
    }
  }
}

const loadItems = (data) => {
  const entries =
    toArray(data.question_item5) ||
    toArray(data.ask_question_items5) ||
    toArray(data.faq_items5) ||
    toArray(data.faq_list5)

  if (!entries.length) return

  items.value = entries.map((entry, index) => ({
    id: entry.id || entry.key || index,
    question: entry.question || entry.title || entry.text || `Question ${index + 1}`,
    answer: entry.answer || entry.content || entry.description || ''
  }))
}

const loadData = () => {
  const data = props.pageData || {}
  loadHeader(data)
  loadItems(data)
}

const toggleItem = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}

const isOpen = (index) => openIndex.value === index

const setContentRef = (el, index) => {
  if (el) {
    contentRefs.value[index] = el
    contentHeights.value[index] = el.scrollHeight
  }
}

watch(
  () => props.pageData,
  () => loadData(),
  { deep: true, immediate: true }
)

watch(
  () => items.value,
  () => {
    // Recalculate heights when items change
    setTimeout(() => {
      Object.keys(contentRefs.value).forEach(index => {
        if (contentRefs.value[index]) {
          contentHeights.value[index] = contentRefs.value[index].scrollHeight
        }
      })
    }, 100)
  },
  { deep: true }
)

const highlightedTitle = computed(() => {
  const title = header.value.title || ''
  const words = title.split(' ')
  if (words.length <= 3) {
    return { highlight: title, rest: '' }
  }
  return {
    highlight: words.slice(0, 3).join(' '),
    rest: words.slice(3).join(' ')
  }
})

</script>
