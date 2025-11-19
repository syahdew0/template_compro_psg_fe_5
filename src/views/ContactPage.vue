<template>
  <div class="min-h-[400px] bg-white pt-20 md:pt-32 space-y-12">
    <div id="home" class="grid lg:grid-cols-2">
      <!-- Form Column -->
      <section class="px-6 md:px-12 lg:px-16 xl:px-24 py-4 lg:py-8 flex flex-col justify-center">
        <div class="max-w-xl">
          <p class="inline-flex items-center text-base font-semibold tracking-wide text-green-900 bg-[#F2F5F1] px-4 py-1 rounded-full mb-6">
            {{ heroBadge }}
          </p>
          <h1 class="text-4xl md:text-5xl font-semibold text-gray-900 leading-tight mb-6">
            <span v-if="heroTitleParts.before">
              {{ heroTitleParts.before }}
              <span v-if="heroTitleParts.highlight">&nbsp;</span>
            </span>
            <span
              v-if="heroTitleParts.highlight"
              class="relative inline-block"
            >
              <span class="relative z-10">{{ heroTitleParts.highlight }}</span>
              <span class="absolute -bottom-1 left-0 w-full h-3 bg-green-200 z-0"></span>
            </span>
            <span v-if="heroTitleParts.after">
              &nbsp;{{ heroTitleParts.after }}
            </span>
          </h1>
          <p class="text-lg text-gray-600 mb-8">
            {{ heroDescription }}
          </p>

          <form class="space-y-5" @submit.prevent="handleSubmit">
            <div>
              <label class="sr-only" for="contact-name">Name</label>
              <input
                id="contact-name"
                v-model="form.name"
                type="text"
                placeholder="Name"
                required
                class="w-full rounded-2xl border border-transparent bg-[#F2F5F1] px-5 py-4 text-base text-gray-900 placeholder-gray-600 focus:outline-none focus:ring-2 focus:ring-green-400 focus:bg-white transition"
              />
            </div>
            <div>
              <label class="sr-only" for="contact-email">Email address</label>
              <input
                id="contact-email"
                v-model="form.email"
                type="email"
                placeholder="Email address"
                required
                class="w-full rounded-2xl border border-transparent bg-[#F2F5F1] px-5 py-4 text-base text-gray-900 placeholder-gray-600 focus:outline-none focus:ring-2 focus:ring-green-400 focus:bg-white transition"
              />
            </div>
            <div>
              <label class="sr-only" for="contact-message">Message</label>
              <textarea
                id="contact-message"
                v-model="form.message"
                rows="5"
                placeholder="Message"
                required
                class="w-full rounded-2xl border border-transparent bg-[#F2F5F1] px-5 py-4 text-base text-gray-900 placeholder-gray-600 focus:outline-none focus:ring-2 focus:ring-green-400 focus:bg-white transition resize-none"
              ></textarea>
            </div>

            <button
              type="submit"
              class="w-full md:w-auto inline-flex items-center justify-center rounded-2xl bg-green-900 px-10 py-4 text-base font-medium text-white hover:bg-green-800 transition focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500"
            >
              Submit
            </button>
          </form>

          <p
            v-if="submitted"
            class="mt-4 text-sm text-green-700 bg-green-50 border border-green-100 rounded-xl px-4 py-3"
          >
            Thanks! We'll get back to you shortly.
          </p>
        </div>
      </section>

      <!-- Map Column -->
      <section class="relative min-h-full">
        <iframe
          class="w-full h-full min-h-[520px] lg:min-h-[620px] xl:min-h-[680px]"
          title="Office location map"
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d127641.85249844948!2d98.59358987431637!3d3.5951956!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x30312f95f455bcad%3A0x34ab24f0c7d8aa7c!2sMedan%2C%20North%20Sumatra!5e0!3m2!1sen!2sid!4v1732024800000!5m2!1sen!2sid"
        ></iframe>
      </section>
    </div>

    <section
      v-if="helpItems.length || helpMain.title || helpMain.description"
      ref="helpSection"
      class="relative overflow-hidden bg-gradient-to-b from-[#094137] to-[#022f24] text-white px-6 md:px-12 lg:px-16 xl:px-20 py-14 lg:py-16"
    >
      <div ref="leftArc" class="help-arc left-arc"></div>
      <div ref="rightArc" class="help-arc right-arc"></div>

      <div class="relative max-w-6xl mx-auto space-y-12">
        <div class="max-w-4xl space-y-6">
          <div class="inline-flex items-center text-sm font-semibold tracking-wide bg-white/10 text-white px-4 py-1 rounded-full">
            {{ helpBadge.title }}
          </div>
          <div class="grid md:grid-cols-2 gap-8 items-start">
            <div>
              <h2 class="text-4xl md:text-5xl font-semibold leading-relaxed">
                <span v-if="helpTitleParts.before">
                  {{ helpTitleParts.before }}
                  <span v-if="helpTitleParts.highlight"></span>
                </span>
                <span
                  v-if="helpTitleParts.highlight"
                  class="relative inline-block"
                >
                  <span class="relative z-10">{{ helpTitleParts.highlight }}</span>
                  <span class="absolute left-0 bottom-0 w-full h-3 bg-white/30 rounded-full"></span>
                </span>
                <span v-if="helpTitleParts.after">
                  &nbsp;{{ helpTitleParts.after }}
                </span>
              </h2>
              <p class="mt-4 text-lg text-white">{{ helpMain.description }}</p>
            </div>
            <p class="text-lg text-white text-right">
              <span class="block text-left">{{ helpBadge.content }}</span>
            </p>
          </div>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <article
            v-for="(item, idx) in helpItems"
            :key="idx"
            class="bg-white/10 border border-white/10 rounded-2xl p-6 lg:p-7 backdrop-blur-lg transition hover:-translate-y-1 hover:bg-white/10"
            >
            <div class="flex items-center justify-start h-12 w-12 text-2xl overflow-hidden">
              <img
                v-if="item.iconUrl"
                :src="item.iconUrl"
                :alt="item.title"
                class="h-12 w-12 object-contain"
              />
              <svg v-else class="h-6 w-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 10h.01M12 10h.01M16 10h.01M9 15h6M6 19h12a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v10a2 2 0 0 0 2 2Z" />
              </svg>
            </div>
            <h3 class="mt-6 text-2xl font-semibold text-white">{{ item.title }}</h3>
            <p class="mt-3 text-white text-lg leading-relaxed">{{ item.description }}</p>
            <a
              v-if="helpButton.title"
              :href="item.link || helpButton.link || '#'"
              class="mt-9 inline-flex items-center text-lg font-semibold text-white hover:text-emerald-100 transition"
            >
              {{ helpButton.title }}
              
            </a>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { reactive, ref, computed, onMounted, nextTick } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS, API_URL } from '@/config/api'
import gsap from 'gsap'

const form = reactive({
  name: '',
  email: '',
  message: ''
})

const submitted = ref(false)
const heroBadge = ref('Contact Us')
const heroTitle = ref("We're here for you")
const heroHighlight = ref('for you')
const heroDescription = ref()
const helpBadge = reactive({})
const helpMain = reactive({
  title: 'Looking for support?',
  description: 'We understand that sometimes you need a helping hand. Find the assistance you need below.'
})
const helpItems = ref([])
const helpButton = reactive({
  title: 'Check it out',
  link: '#'
})
const helpSection = ref(null)
const leftArc = ref(null)
const rightArc = ref(null)

const PAGE_NAME = 'Contact'
const STORAGE_KEY = `customPageData:${PAGE_NAME}`

const heroTitleParts = computed(() => {
  const title = heroTitle.value || ''
  const highlight = heroHighlight.value || ''

  if (!highlight || !title.toLowerCase().includes(highlight.toLowerCase())) {
    return {
      before: title,
      highlight: '',
      after: ''
    }
  }

  const lowerTitle = title.toLowerCase()
  const lowerHighlight = highlight.toLowerCase()
  const index = lowerTitle.lastIndexOf(lowerHighlight)

  if (index === -1) {
    return {
      before: title,
      highlight: '',
      after: ''
    }
  }

  return {
    before: title.slice(0, index).trimEnd(),
    highlight: title.slice(index, index + highlight.length),
    after: title.slice(index + highlight.length).trimStart()
  }
})

const helpTitleParts = computed(() => {
  const title = helpMain.title || ''
  if (!title) {
    return {
      before: '',
      highlight: '',
      after: ''
    }
  }
  const words = title.trim().split(/\s+/)
  if (words.length <= 1) {
    return {
      before: '',
      highlight: title,
      after: ''
    }
  }
  const highlight = words.pop()
  return {
    before: words.join(' '),
    highlight,
    after: ''
  }
})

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
  const matchedKey = Object.keys(data).find((key) => key.toLowerCase() === tag.toLowerCase())
  return matchedKey ? data[matchedKey] : null
}

const parseSingleBlock = (raw) => {
  if (!raw) return null
  const candidate = Array.isArray(raw) ? raw[0] : raw
  if (!candidate) return null
  const parsed = parseJSONSafe(candidate)
  if (Array.isArray(parsed)) return parsed[0] || null
  if (parsed && typeof parsed === 'object') return parsed
  return { content: parsed }
}

const deriveHighlight = (title) => {
  if (!title) return ''
  const words = title.trim().split(/\s+/)
  if (words.length <= 1) return title
  if (words.length === 2) return words.slice(-2).join(' ')
  return words.slice(-2).join(' ')
}

const buildMediaUrl = (path) => {
  if (!path) return ''
  if (/^https?:\/\//i.test(path)) return path
  return `${API_URL.replace(/\/$/, '')}/${String(path).replace(/^\//, '')}`
}

const splitLastWord = (text) => {
  if (!text) {
    return { titleLead: '', titleLast: '' }
  }
  const words = text.trim().split(/\s+/)
  if (words.length <= 1) {
    return { titleLead: '', titleLast: text }
  }
  const last = words.pop()
  return {
    titleLead: words.join(' '),
    titleLast: last
  }
}

const applyPageData = (data) => {
  if (!data) return

  const badgeBlock = parseSingleBlock(findTagValue(data, 'contact_badge5'))
  if (badgeBlock) {
    heroBadge.value = badgeBlock.title || badgeBlock.text || badgeBlock.name || heroBadge.value
  }

  const mainBlock = parseSingleBlock(findTagValue(data, 'contact_main5'))
  if (mainBlock) {
    heroTitle.value = mainBlock.title || heroTitle.value
    heroDescription.value = mainBlock.content || mainBlock.description || heroDescription.value
    heroHighlight.value =
      mainBlock.highlight ||
      mainBlock.highlight_text ||
      deriveHighlight(mainBlock.title || heroTitle.value) ||
      heroHighlight.value
  }

  const helpBadgeBlock = parseSingleBlock(findTagValue(data, 'help_badge5'))
  if (helpBadgeBlock) {
    helpBadge.title = helpBadgeBlock.title || helpBadge.title
    helpBadge.content = helpBadgeBlock.content || helpBadge.content
  }

  const helpMainBlock = parseSingleBlock(findTagValue(data, 'help_main5'))
  if (helpMainBlock) {
    helpMain.title = helpMainBlock.title || helpMain.title
    helpMain.description = helpMainBlock.content || helpMainBlock.description || helpMain.description
  }

  const helpItemsRaw = findTagValue(data, 'help_item5')
  if (helpItemsRaw) {
    const parsed = (Array.isArray(helpItemsRaw) ? helpItemsRaw : [helpItemsRaw]).map((entry, idx) => {
      const item = parseJSONSafe(entry)
      if (item && typeof item === 'object') {
        const mediaPath = item.icon || item.image || ''
        const title = item.title || `Help item ${idx + 1}`
        const titleParts = splitLastWord(title)
        return {
          title,
          titleLead: titleParts.titleLead,
          titleLast: titleParts.titleLast,
          description: item.content || item.description || '',
          icon: mediaPath,
          iconUrl: buildMediaUrl(mediaPath),
          link: item.link || item.url || ''
        }
      }
      return null
    }).filter(Boolean)

    if (parsed.length) {
      helpItems.value = parsed
    }
  }

  const helpButtonBlock = parseSingleBlock(findTagValue(data, 'check_button5'))
  if (helpButtonBlock) {
    helpButton.title = helpButtonBlock.title || helpButton.title
    helpButton.link = helpButtonBlock.link || helpButtonBlock.url || helpButton.link
  }
}

const loadLocalData = () => {
  const raw = localStorage.getItem(STORAGE_KEY)
  if (!raw) return
  try {
    const parsed = JSON.parse(raw)
    applyPageData(parsed)
  } catch (err) {
    console.warn('Failed to parse local contact data:', err)
  }
}

const fetchPageData = async () => {
  try {
    const res = await axios.get(`${API_ENDPOINTS.customPages}?isFrontend=true&page=${PAGE_NAME}`)
    const dataByTag = res.data?.data || {}
    applyPageData(dataByTag)
    localStorage.setItem(STORAGE_KEY, JSON.stringify(dataByTag))
  } catch (err) {
    console.error('Failed to fetch contact page data:', err.response?.data || err.message)
  }
}

const setupArcAnimation = () => {
  if (!leftArc.value || !rightArc.value) return

  gsap.to(leftArc.value, {
    rotation: 360,
    duration: 28,
    repeat: -1,
    ease: 'none',
    transformOrigin: '50% 50%',
  })

  gsap.to(rightArc.value, {
    rotation: -360,
    duration: 24,
    repeat: -1,
    ease: 'none',
    transformOrigin: '50% 50%',
  })
}

const handleSubmit = () => {
  submitted.value = true

  setTimeout(() => {
    submitted.value = false
  }, 3500)

  form.name = ''
  form.email = ''
  form.message = ''
}

onMounted(async () => {
  loadLocalData()
  await fetchPageData()
  await nextTick()
  setupArcAnimation()
})
</script>

<style scoped>
.help-arc {
  position: absolute;
  border-radius: 9999px;
  border: 6px solid rgba(255, 255, 255, 0.07);
  pointer-events: none;
}

.left-arc {
  width: 320px;
  height: 320px;
  top: -120px;
  left: -140px;
  clip-path: inset(50% 0 0 0);
}

.right-arc {
  width: 280px;
  height: 280px;
  bottom: -140px;
  right: -100px;
  clip-path: inset(0 0 50% 0);
}
</style>
