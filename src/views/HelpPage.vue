<template>
  <div class="min-h-screen bg-white text-gray-900">
    <!-- Hero -->
    <section class="bg-[#eef3ec] pt-40 pb-20 px-6 lg:px-0">
      <div class="max-w-5xl mx-auto flex flex-col gap-6">
        
        <h1 class="text-4xl md:text-5xl font-semibold leading-tight text-gray-900">
          {{ heroContent.title }}
        </h1>
        <p class="text-lg md:text-xl text-gray-700 max-w-3xl" v-html="heroContent.description"></p>
      </div>
    </section>

    <!-- Content -->
    <section class="max-w-6xl mx-auto px-6 lg:px-0 py-16">
      <div class="grid gap-10 md:grid-cols-[220px,1fr]">
        <!-- Tabs -->
        <aside class="hidden md:block">
          <div class="space-y-3 sticky top-24 h-fit">
            <button
              v-for="category in categories"
              :key="category.id"
              @click="scrollToCategory(category.id)"
              class="block w-full text-left px-4 py-3 rounded-xl transition-all duration-200 border"
              :class="activeCategoryId === category.id
                ? 'border-emerald-600 bg-emerald-50 shadow-sm text-emerald-700'
                : 'border-gray-200 text-gray-600 hover:text-gray-900 hover:bg-gray-50'"
            >
              <p class="text-base font-medium">{{ category.title }}</p>
            </button>
          </div>
        </aside>

        <!-- FAQ content -->
        <div class="space-y-16">
          <article
            v-for="category in categories"
            :key="category.id"
            :id="category.id"
            class="space-y-6 scroll-mt-32"
            :ref="(el) => registerSectionRef(el, category.id)"
          >
            <div class="space-y-8">
              
              <h2 class="text-2xl md:text-3xl font-semibold text-gray-900">
                {{ category.title }}
              </h2>
              <p class="text-base md:text-lg text-gray-600 max-w-3xl">
                {{ category.description }}
              </p>
            </div>

            <div class="space-y-6">
              <div
                v-for="faq in category.faqs"
                :key="faq.id"
                class="bg-white rounded-2xl border border-gray-200 overflow-hidden transition-all duration-200"
                :class="isFaqOpen(category.id, faq.id) ? 'shadow-md' : 'shadow-sm hover:shadow-md'"
              >
                <button
                  class="w-full flex items-center justify-between px-6 py-7 text-left transition-colors duration-150"
                  @click="toggleFaq(category.id, faq.id)"
                >
                  <div class="flex items-start gap-4 flex-2 pr-4">
                    <span class="text-emerald-700 font-semibold shrink-0">{{ faq.order }}.</span>
                    <p class="font-medium text-gray-900 text-lg">{{ faq.question }}</p>
                  </div>
                  <span class="text-gray-400 shrink-0 transition-transform duration-200" :class="isFaqOpen(category.id, faq.id) ? 'rotate-180' : ''">
                    <svg
                      class="h-5 w-5"
                      fill="none"
                      stroke="currentColor"
                      viewBox="0 0 24 24"
                      xmlns="http://www.w3.org/2000/svg"
                    >
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                    </svg>
                  </span>
                </button>
                <transition
                  name="faq-collapse"
                  @enter="onEnter"
                  @after-enter="onAfterEnter"
                  @leave="onLeave"
                  @after-leave="onAfterLeave"
                >
                  <div
                    v-show="isFaqOpen(category.id, faq.id)"
                    class="overflow-hidden"
                  >
                    <div class="px-6 pb-6 pl-16 text-gray-600 leading-relaxed text-base">
                      {{ faq.answer }}
                    </div>
                  </div>
                </transition>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api'

const PAGE_NAME = 'Help'
const STORAGE_KEY = `customPageData:${PAGE_NAME}`

const heroContent = ref({
  badge: '',
  title: '',
  description: ''
})
const categories = ref([])
const pageData = ref({})

const activeCategoryId = ref(null)
const openFaqs = ref({})
const sectionRefs = ref({})

const parseJSONSafe = (value) => {
  if (typeof value !== 'string') return value
  try {
    return JSON.parse(value)
  } catch (err) {
    return value
  }
}

const findTagValue = (data, tag) => {
  if (!data) return null
  const foundKey = Object.keys(data).find((key) => key.toLowerCase() === tag.toLowerCase())
  return foundKey ? data[foundKey] : null
}

const parseSingleBlock = (raw) => {
  if (!raw) return null
  const candidate = Array.isArray(raw) ? raw[0] : raw
  if (!candidate) return null
  const parsed = parseJSONSafe(candidate)
  if (Array.isArray(parsed)) {
    return parsed[0] || null
  }
  if (parsed && typeof parsed === 'object') {
    return parsed
  }
  return { content: parsed }
}

const normalizeFaqItem = (item, fallbackId, fallbackOrder) => ({
  id: item.id || fallbackId,
  order: item.order || item.no || fallbackOrder,
  question: item.title || item.question || `Question ${fallbackOrder}`,
  answer: item.content || item.answer || ''
})

const parseFaqList = (raw, categoryId) => {
  if (!raw) return []
  const source = Array.isArray(raw) ? raw : [raw]
  const parsedItems = []

  source.forEach((entry, index) => {
    const parsed = parseJSONSafe(entry)
    if (Array.isArray(parsed)) {
      parsed.forEach((child, childIndex) => {
        if (child && typeof child === 'object') {
          parsedItems.push(
            normalizeFaqItem(child, `${categoryId}-${index + 1}-${childIndex + 1}`, parsedItems.length + 1)
          )
        }
      })
    } else if (parsed && typeof parsed === 'object') {
      parsedItems.push(normalizeFaqItem(parsed, `${categoryId}-${index + 1}`, parsedItems.length + 1))
    }
  })

  return parsedItems
}

const convertToHtml = (text) => {
  if (!text) return ''
  return String(text).replace(/\n/g, '<br />')
}

const applyHeroContent = (data) => {
  const heroRaw = parseSingleBlock(findTagValue(data, 'hero_main5'))
  if (!heroRaw) {
    heroContent.value = { badge: '', title: '', description: '' }
    return
  }

  const description = convertToHtml(heroRaw.content || heroRaw.description || heroRaw.text)
  const ctaLabel = heroRaw.link_text || heroRaw.cta_text
  const ctaLink = heroRaw.link || heroRaw.url || heroRaw.cta_link
  const shouldAppendLink = ctaLabel && ctaLink && (!description || !description.includes(ctaLabel))
  const descriptionWithLink = shouldAppendLink
    ? `${description ? `${description} ` : ''}<a href="${ctaLink}" class="text-emerald-700 font-semibold underline-offset-4 hover:underline">${ctaLabel}</a>`
    : description

  heroContent.value = {
    badge: heroRaw.badge || heroRaw.subtitle || '',
    title: heroRaw.title || '',
    description: descriptionWithLink || ''
  }
}

const applyCategories = (data) => {
  const config = [
    { id: 'general', mainTag: 'general_main5', itemTag: 'general_item5' },
    { id: 'license', mainTag: 'license_main5', itemTag: 'license_item5' },
    { id: 'support', mainTag: 'support_main5', itemTag: 'support_item5' }
  ]

  const mapped = config.map(({ id, mainTag, itemTag }) => {
    const mainData = parseSingleBlock(findTagValue(data, mainTag)) || {}
    const faqs = parseFaqList(findTagValue(data, itemTag), id)
    return {
      id,
      title: mainData.title || '',
      description: mainData.content || mainData.description || mainData.text || '',
      faqs
    }
  }).filter((cat) => cat.title || cat.description || (cat.faqs && cat.faqs.length))

  categories.value = mapped
}

watch(
  pageData,
  (val) => {
    applyHeroContent(val)
    applyCategories(val)
  },
  { immediate: true }
)

watch(
  categories,
  (newCats) => {
    if (!Array.isArray(newCats) || newCats.length === 0) return
    sectionRefs.value = {}
    activeCategoryId.value = newCats[0].id
    const state = {}
    newCats.forEach((cat) => {
      state[cat.id] = cat.faqs?.[0]?.id || null
    })
    openFaqs.value = state
  },
  { deep: true, immediate: true }
)

const registerSectionRef = (el, id) => {
  if (el) {
    sectionRefs.value[id] = el
  }
}

const toggleFaq = (categoryId, faqId) => {
  openFaqs.value = {
    ...openFaqs.value,
    [categoryId]: openFaqs.value[categoryId] === faqId ? null : faqId
  }
}

const isFaqOpen = (categoryId, faqId) => openFaqs.value[categoryId] === faqId

const scrollToCategory = (id) => {
  const target = sectionRefs.value[id]
  if (!target) return

  const offset = 140
  const top = target.offsetTop - offset
  window.scrollTo({ top, behavior: 'smooth' })
  activeCategoryId.value = id
}

const handleScroll = () => {
  const scrollPosition = window.scrollY + 180

  for (let i = categories.value.length - 1; i >= 0; i--) {
    const cat = categories.value[i]
    const section = sectionRefs.value[cat.id]
    if (!section) continue
    
    if (scrollPosition >= section.offsetTop) {
      activeCategoryId.value = cat.id
      return
    }
  }
}

// Smooth accordion animation functions
const onEnter = (el) => {
  el.style.height = '0'
  el.style.opacity = '0'
}

const onAfterEnter = (el) => {
  el.style.height = 'auto'
  el.style.opacity = '1'
}

const onLeave = (el) => {
  el.style.height = el.scrollHeight + 'px'
  el.style.opacity = '1'
  // Force reflow
  el.offsetHeight
  el.style.height = '0'
  el.style.opacity = '0'
}

const onAfterLeave = (el) => {
  el.style.height = 'auto'
}

const loadLocalData = () => {
  const raw = localStorage.getItem(STORAGE_KEY)
  if (!raw) return
  try {
    pageData.value = JSON.parse(raw)
  } catch (err) {
    console.warn('Gagal parse local data Help page:', err)
  }
}

const fetchPageData = async () => {
  try {
    const res = await axios.get(`${API_ENDPOINTS.customPages}?isFrontend=true&page=${PAGE_NAME}`)
    const dataByTag = res.data?.data || {}
    pageData.value = dataByTag
    localStorage.setItem(STORAGE_KEY, JSON.stringify(dataByTag))
  } catch (err) {
    console.error('Gagal fetch data halaman Help:', err.response?.data || err.message)
  }
}

onMounted(async () => {
  loadLocalData()
  await fetchPageData()
  window.addEventListener('scroll', handleScroll, { passive: true })
  // Initial check untuk set active category
  setTimeout(handleScroll, 100)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.faq-collapse-enter-active,
.faq-collapse-leave-active {
  transition: height 0.3s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
}

.faq-collapse-enter-from,
.faq-collapse-leave-to {
  height: 0;
  opacity: 0;
}

.faq-collapse-enter-to,
.faq-collapse-leave-from {
  opacity: 1;
}

.scroll-mt-32 {
  scroll-margin-top: 8rem;
}
</style>