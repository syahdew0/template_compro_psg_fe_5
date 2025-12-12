<template>
  <section id="customerTestimonials" class="relative overflow-hidden bg-[#0b4733] text-white py-20 px-4 sm:px-6 lg:px-8">
    <div class="absolute inset-0 opacity-20 pointer-events-none">
      <div class="absolute -top-32 left-10 w-64 h-64 rounded-full border border-white/20"></div>
      <div class="absolute bottom-0 right-0 w-72 h-72 rounded-full border border-white/20"></div>
    </div>

    <div class="relative max-w-6xl mx-auto text-center">
      <span class="inline-block rounded-full bg-white/10 text-white px-5 py-1 text-sm font-semibold tracking-wide">
        {{ content.badge }}
      </span>

      <h2 class="mt-6 text-3xl sm:text-4xl lg:text-5xl font-semibold leading-tight">
        <span v-html="highlightedTitle"></span>
      </h2>
      <p class="mt-4 text-base sm:text-lg text-white/80 max-w-3xl mx-auto" v-html="content.description"></p>
    </div>

    <div class="relative max-w-6xl mx-auto mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
      <article
        v-for="item in testimonials"
        :key="item.id"
        class="bg-white/10 rounded-[28px] p-8  border border-white/5 flex flex-col justify-between"
      >
        <p class="text-lg leading-relaxed text-white/90 mb-6" v-html="item.message"></p>

        <div class="flex items-center gap-4 mb-6">
          <img
            v-if="item.user.avatar"
            :src="item.user.avatar"
            :alt="item.user.name"
            class="w-12 h-12 rounded-full object-cover border-2 border-white/20"
          />
          <div
            v-else
            class="w-12 h-12 rounded-full bg-white/10 flex items-center justify-center text-lg font-semibold"
          >
            {{ initials(item.user.name) }}
          </div>
          <div>
            <p class="font-semibold text-lg" v-html="item.user.name"></p>
            <p class="text-sm text-white" v-html="item.user.role"></p>
          </div>
        </div>

        <div class="border-t border-white/10 pt-6">
          <p class="text-3xl font-semibold text-white">
            {{ item.stat.value }}
          </p>
          <p class="text-sm text-white mt-1" v-html="item.stat.label"></p>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { ref, watchEffect, computed } from 'vue'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const defaultContent = {
  badge: '',
  title: '',
  description: ''
}

const defaultTestimonials = []

const content = ref({ ...defaultContent })
const testimonials = ref([...defaultTestimonials])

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

  const badgeData = toArray(data.testimonial_badge5)
  if (badgeData.length) {
    const badge = badgeData[0]
    content.value.badge = badge.title || badge.text || badge.content || defaultContent.badge
  } else {
    content.value.badge = defaultContent.badge
  }

  const mainData = toArray(data.testimonial_main5)[0] || parseJSON(data.testimonial_main5)
  content.value.title = mainData?.title || defaultContent.title
  content.value.description = mainData?.content || mainData?.description || defaultContent.description

  const cardTitles = toArray(data.testimonial_card_title5)
  const cardCustomers = toArray(data.testimonial_card_customer55)
  const cardStats = toArray(data.testimonial_card_content55)

  if (cardTitles.length) {
    testimonials.value = cardTitles.map((titleItem, index) => {
      const userItem = cardCustomers[index] || {}
      const statItem = cardStats[index] || {}

      return {
        id: titleItem.id || `testimonial-${index}`,
        message: titleItem.title || titleItem.content || defaultTestimonials[index]?.message || '',
        user: {
          name: userItem.title || userItem.name || defaultTestimonials[index]?.user.name || 'Customer',
          role: userItem.content || userItem.role || defaultTestimonials[index]?.user.role || '',
          avatar: userItem.image || userItem.avatar || ''
        },
        stat: {
          value: statItem.title || statItem.value || defaultTestimonials[index]?.stat.value || '',
          label: statItem.content || statItem.description || defaultTestimonials[index]?.stat.label || ''
        }
      }
    })
  } else {
    testimonials.value = [...defaultTestimonials]
  }
})

const initials = (name = '') => {
  const parts = name.trim().split(' ')
  if (!parts.length) return 'C'
  if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase()
  return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase()
}

const highlightedTitle = computed(() => {
  const title = content.value.title || ''
  if (!title) return ''
  
  // Split title menjadi array kata-kata
  const words = title.trim().split(/\s+/)
  
  // Jika hanya ada 1-2 kata, highlight semua
  if (words.length <= 2) {
    return `<span class="relative inline-block"><span class="relative z-10">${title}</span><span class="absolute left-0 bottom-0 h-3 w-full bg-white/30 rounded"></span></span>`
  }

  // Ambil kata-kata kecuali 2 kata terakhir
  const mainWords = words.slice(0, -2)
  // Ambil 2 kata terakhir
  const highlightWords = words.slice(-2)

  const main = mainWords.join(' ')
  const highlight = highlightWords.join(' ')

  return `${main} <span class="relative inline-block"><span class="relative z-10">${highlight}</span><span class="absolute left-0 bottom-0 h-3 w-full bg-white/30 rounded"></span></span>`
})
</script>
