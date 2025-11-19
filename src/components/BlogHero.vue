<template>
  <section class="bg-white min-h-screen w-full font-sans">
    <div class="bg-[#eef3ec]">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-40 pb-28 text-center">
        <p class="text-sm font-semibold tracking-wider text-emerald-800 uppercase">
          {{ heroContent.badge }}
        </p>
        <h1 class="mt-4 text-4xl sm:text-5xl font-bold text-gray-900" v-html="highlightedTitle"></h1>
        <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">
          {{ heroContent.description }}
        </p>
        <nav class="mt-6 text-sm text-gray-500">
          <span v-for="(crumb, index) in heroContent.breadcrumbs" :key="`crumb-${index}`">
            <span
              class="cursor-pointer hover:text-gray-700"
              @click="handleLink(crumb.toLowerCase() === 'home' ? '/' : '#')"
            >
              {{ crumb }}
            </span>
            <span v-if="index !== heroContent.breadcrumbs.length - 1" class="px-2">›</span>
          </span>
        </nav>
      </div>
    </div>

    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pb-24 pt-12 grid gap-12 lg:grid-cols-[2fr_1fr]">
      <div class="space-y-8">
        <article
          v-for="post in paginatedPosts"
          :key="post.id"
          class="flex flex-col md:flex-row gap-6 p-6 bg-white rounded-2xl shadow-sm border border-gray-100"
        >
          <div class="md:w-1/4 w-full">
            <img
              v-if="post.image"
              :src="post.image"
              :alt="post.title"
              class="w-full rounded-2xl object-cover aspect-square"
            />
            <div v-else class="w-full rounded-2xl bg-emerald-50 aspect-square"></div>
          </div>
          <div class="flex-1">
            <div class="text-xs font-semibold tracking-wide text-emerald-800 uppercase">
              {{ post.categories.join(', ') }}
            </div>
            <h3 class="mt-3 text-2xl font-semibold text-gray-900">
              {{ post.title }}
            </h3>
            <div class="mt-2 text-xs uppercase tracking-wide text-gray-500 space-x-3">
              <span>{{ post.date }}</span>
              <span>{{ post.author }}</span>
              <span>{{ post.meta }}</span>
            </div>
            <p class="mt-4 text-gray-600">
              {{ post.excerpt }}
            </p>
            <button
              class="mt-6 inline-flex items-center text-sm font-semibold text-emerald-900"
              @click="handleLink(post.link)"
            >
              Read article →
            </button>
          </div>
        </article>

        <div v-if="filteredPosts.length === 0" class="text-center py-12 text-gray-500">
          No posts found{{ selectedCategory ? ` in category "${selectedCategory}"` : '' }}{{ search ? ` matching "${search}"` : '' }}.
        </div>
      </div>

      <aside class="space-y-8">
        <div class="bg-white rounded-3xl shadow-sm p-6 border border-gray-100">
          <label class="text-sm font-semibold text-gray-800">Search</label>
          <div class="mt-3 flex items-center rounded-2xl border border-gray-200 bg-gray-50 px-3 py-2">
            <input
              v-model="search"
              type="text"
              placeholder="Search..."
              class="flex-1 bg-transparent focus:outline-none text-sm text-gray-700"
            />
            <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 11A6 6 0 105 11a6 6 0 0012 0z" />
            </svg>
          </div>
        </div>

        <div class="bg-white rounded-3xl shadow-sm p-6 border border-gray-100">
          <h4 class="text-lg font-semibold text-gray-900">Categories</h4>
          <ul class="mt-4 space-y-3 text-sm text-gray-600">
            <li
              v-for="category in categories"
              :key="category.id"
              class="flex items-center justify-between cursor-pointer hover:text-emerald-800 transition-colors"
              :class="{ 'text-emerald-800 font-semibold': selectedCategory === category.slug }"
              @click="toggleCategory(category.slug)"
            >
              <span>{{ category.name }}</span>
              <span class="text-gray-400">({{ category.count }})</span>
            </li>
          </ul>
          <button
            v-if="selectedCategory"
            @click="clearCategory"
            class="mt-4 text-xs text-emerald-700 hover:text-emerald-900 font-medium"
          >
            Clear filter
          </button>
        </div>

        <div class="bg-white rounded-3xl shadow-sm p-6 border border-gray-100">
          <h4 class="text-lg font-semibold text-gray-900">Recent posts</h4>
          <div class="mt-4 space-y-4">
            <div
              v-for="recent in recentPosts"
              :key="recent.id"
              class="flex items-center space-x-3 cursor-pointer hover:opacity-80 transition-opacity"
              @click="handleLink(recent.link)"
            >
              <img
                v-if="recent.image"
                :src="recent.image"
                :alt="recent.title"
                class="w-12 h-12 rounded-xl object-cover"
              />
              <div v-else class="w-12 h-12 rounded-xl bg-emerald-50"></div>
              <div>
                <p class="text-sm text-gray-800 font-medium">{{ recent.title }}</p>
                <p class="text-xs text-gray-500">{{ recent.date }}</p>
              </div>
            </div>
          </div>
        </div>
      </aside>
    </div>

    <div
      v-if="totalPages > 1"
      class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pb-16 flex items-center gap-3"
    >
      <button
        v-for="page in totalPages"
        :key="`page-${page}`"
        class="px-4 py-2 rounded-full border text-sm font-semibold transition-colors"
        :class="page === currentPage ? 'bg-emerald-900 text-white border-emerald-900' : 'text-gray-600 border-gray-200 hover:border-gray-300'"
        @click="goToPage(page)"
      >
        {{ page }}
      </button>
      <button
        class="px-5 py-2 rounded-full border border-gray-200 text-sm font-semibold text-gray-700 hover:border-gray-300 disabled:opacity-50 disabled:cursor-not-allowed"
        :disabled="currentPage === totalPages"
        @click="nextPage"
      >
        NEXT <span class="ml-1">›</span>
      </button>
    </div>
  </section>
</template>
  
<script setup>
import { computed, ref, watchEffect, watch, onMounted } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS, API_URL } from '@/config/api'
import { useRouter } from 'vue-router'

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({})
  }
})

const heroContent = ref({
  badge: 'Articles',
  title: 'Blog',
  description: 'Discover a wealth of insightful materials meticulously crafted to provide you with a comprehensive understanding of the latest trends.',
  breadcrumbs: ['Home', 'Blog']
})

const posts = ref([])
const categories = ref([])
const recentPosts = ref([])
const fallbackImages = ref([])
const search = ref('')
const selectedCategory = ref(null)
const currentPage = ref(1)
const postsPerPage = 3
const router = useRouter()

// Helper functions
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
  if (Array.isArray(parsed)) return parsed
  if (Array.isArray(parsed?.items)) return parsed.items
  if (typeof parsed === 'object') return [parsed]
  return []
}

const normalizeArray = (value) => {
  if (!value) return []
  if (Array.isArray(value)) return value.filter(Boolean)
  if (typeof value === 'string') {
    return value.split(',').map(item => item.trim()).filter(Boolean)
  }
  return []
}

const slugifyName = (name = '') => {
  if (!name) return ''
  return name
    .toString()
    .trim()
    .toLowerCase()
    .replace(/\s+/g, '-')
    .replace(/[^\w-]+/g, '')
    .replace(/--+/g, '-')
    .replace(/^-+/, '')
    .replace(/-+$/, '')
}

const stripHtml = (html) => {
  if (!html) return ''
  return html.replace(/<[^>]*>?/gm, '')
}

const getImageUrl = (path) => {
  if (!path) return ''
  if (String(path).startsWith('http')) return path
  if (String(path).startsWith('/')) return `${API_URL}${path}`
  return `${API_URL}/uploads/${path}`
}

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  if (Number.isNaN(date.getTime())) return ''
  return date.toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const handleLink = (link) => {
  if (!link) return

  if (link.startsWith('/')) {
    router.push(link)
    return
  }

  if (link.startsWith('#')) {
    const target = document.getElementById(link.slice(1))
    if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    return
  }
  if (link.startsWith('http')) {
    window.open(link, '_blank')
  } else {
    window.location.href = link
  }
}

// Fetch posts from API
const fetchPosts = async () => {
  try {
    const res = await axios.get(`${API_ENDPOINTS.posts}?type=post`)
    console.log('📰 Raw Posts Response:', res.data)
    
    const allPosts = res.data?.data || []
    console.log('📝 All Posts Count:', allPosts.length)

    // Debug: Cek struktur post pertama
    if (allPosts.length > 0) {
      console.log('🔬 Sample Post Structure:', {
        full: allPosts[0],
        hasPostCategories: !!allPosts[0].post_categories,
        hasCategories: !!allPosts[0].categories,
        categoriesType: Array.isArray(allPosts[0].categories) ? 'array' : typeof allPosts[0].categories,
        postCategoriesType: Array.isArray(allPosts[0].post_categories) ? 'array' : typeof allPosts[0].post_categories
      })
    }

    // Filter hanya post yang published
    const filtered = allPosts.filter(post => post.status === 'published')
    console.log('✅ Published Posts Count:', filtered.length)

    posts.value = filtered.map((post, index) => {
      // Extract categories - coba dari berbagai kemungkinan field
      let categoryNames = []
      let categorySlugs = []

      // Coba ambil dari post_categories
      if (post.post_categories && Array.isArray(post.post_categories)) {
        categoryNames = post.post_categories
          .map(pc => pc.category?.name)
          .filter(Boolean)
        
        // PENTING: Gunakan slug ASLI dari API category
        categorySlugs = post.post_categories
          .map(pc => pc.category?.slug || slugifyName(pc.category?.name || ''))
          .filter(Boolean)
      }
      // Kalau post_categories kosong/undefined, coba dari field categories
      else if (post.categories && Array.isArray(post.categories)) {
        categoryNames = post.categories
          .map(cat => cat.name || cat)
          .filter(Boolean)
        
        // PENTING: Gunakan slug ASLI dari category object
        categorySlugs = post.categories
          .map(cat => cat.slug || slugifyName(cat.name || cat))
          .filter(Boolean)
      }
      // Kalau ada field category (singular)
      else if (post.category) {
        categoryNames = [post.category.name || post.category]
        categorySlugs = [post.category.slug || slugifyName(post.category.name || post.category)]
      }

      // Default ke Uncategorized jika masih kosong
      if (categoryNames.length === 0) {
        categoryNames = ['Uncategorized']
        categorySlugs = ['uncategorized']
      }

      console.log(`📄 Post "${post.title}":`, {
        categoryNames,
        categorySlugs,
        post_categories: post.post_categories,
        categories_field: post.categories,
        category_field: post.category
      })

      return {
        id: post.id || `post-${index}`,
        title: post.title || `Post ${index + 1}`,
        categories: categoryNames,
        categorySlugs: categorySlugs,
        date: formatDate(post.published_at || post.created_at),
        author: post.author?.name || 'Admin',
        meta: `${post.comment_count || 0} comments`,
        excerpt: post.excerpt || stripHtml(post.content || '').slice(0, 160),
        image: getImageUrl(post.thumbnail_url),
        link: `/post/${post.slug || ''}`
      }
    })

    console.log('🎯 Final Posts State:', posts.value)

    // Apply fallback images if needed
    if (fallbackImages.value.length) {
      posts.value = posts.value.map((post, index) => ({
        ...post,
        image: post.image || fallbackImages.value[index]?.image || ''
      }))
    }

    // Update recent posts (3 latest)
    recentPosts.value = posts.value.slice(0, 3).map(post => ({
      id: post.id,
      title: post.title,
      date: post.date,
      image: post.image,
      link: post.link
    }))

  } catch (err) {
    console.error('❌ Failed to load blog posts:', err)
  }
}

// Fetch categories from API
const fetchCategories = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.categories)
    console.log('📦 Raw API Response:', res.data)
    
    const apiCategories = res.data?.data || []
    console.log('📋 All Categories:', apiCategories)

    // Ambil SEMUA kategori tanpa filter post_type
    const postCategories = apiCategories.filter(cat => {
      const hasValidSlug = cat.slug || cat.name
      console.log(`🔍 Checking category "${cat.name}":`, {
        id: cat.id,
        originalSlug: cat.slug,
        normalizedSlug: slugifyName(cat.slug || cat.name),
        hasValidSlug,
        post_type: cat.post_type
      })
      return hasValidSlug
    })

    console.log('✅ Valid Categories:', postCategories)

    // PENTING: Gunakan slug ASLI dari API, jangan di-slugify lagi
    categories.value = postCategories.map(cat => ({
      id: cat.id,
      name: cat.name,
      slug: cat.slug || slugifyName(cat.name), // Prioritaskan slug asli dari API
      originalSlug: cat.slug, // Simpan slug asli untuk debugging
      count: 0
    }))

    // Tambahkan kategori "Uncategorized" untuk posts tanpa kategori
    categories.value.push({
      id: 0,
      name: 'Uncategorized',
      slug: 'uncategorized',
      count: 0
    })

    console.log('🎯 Final Categories State:', categories.value)
    console.log('🎯 Category Slugs Map:', categories.value.map(c => ({ name: c.name, slug: c.slug })))

    updateCategoryCounts()
  } catch (err) {
    console.error('❌ Failed to load categories:', err)
  }
}

// Update category counts based on posts
const updateCategoryCounts = () => {
  const counts = {}
  
  // Initialize counts
  categories.value.forEach(cat => {
    counts[cat.slug] = 0
  })

  console.log('📊 Categories available for counting:', categories.value.map(c => c.slug))
  console.log('📊 Posts to count:', posts.value.length)

  // Count posts per category
  posts.value.forEach(post => {
    console.log(`🔢 Counting post "${post.title}":`)
    console.log(`  Category names: ${post.categories.join(', ')}`)
    console.log(`  Category slugs: ${post.categorySlugs.join(', ')}`)
    
    post.categorySlugs.forEach(slug => {
      if (Object.prototype.hasOwnProperty.call(counts, slug)) {
        counts[slug]++
        console.log(`  ✅ Incremented "${slug}": ${counts[slug]}`)
      } else {
        console.log(`  ⚠️ Slug "${slug}" NOT found in categories. Available: ${Object.keys(counts).join(', ')}`)
      }
    })
  })

  console.log('📈 Final category counts:', counts)

  // Update categories with counts
  categories.value = categories.value.map(cat => ({
    ...cat,
    count: counts[cat.slug] || 0
  }))

  console.log('🎯 Categories with counts:', categories.value.map(c => ({ name: c.name, slug: c.slug, count: c.count })))
}

// Filter posts based on search and category
const filteredPosts = computed(() => {
  let filtered = posts.value

  // Filter by search
  if (search.value) {
    const searchLower = search.value.toLowerCase()
    filtered = filtered.filter(post =>
      post.title.toLowerCase().includes(searchLower) ||
      post.excerpt.toLowerCase().includes(searchLower) ||
      post.categories.some(cat => cat.toLowerCase().includes(searchLower))
    )
  }

  // Filter by category
  if (selectedCategory.value) {
    filtered = filtered.filter(post =>
      post.categorySlugs.includes(selectedCategory.value)
    )
  }

  return filtered
})

const totalPages = computed(() => {
  return Math.max(1, Math.ceil(filteredPosts.value.length / postsPerPage))
})

const paginatedPosts = computed(() => {
  const start = (currentPage.value - 1) * postsPerPage
  return filteredPosts.value.slice(start, start + postsPerPage)
})

const goToPage = (page) => {
  if (page < 1 || page > totalPages.value) return
  currentPage.value = page
}

const nextPage = () => {
  if (currentPage.value < totalPages.value) {
    currentPage.value += 1
  }
}

// Category selection handlers
const toggleCategory = (slug) => {
  selectedCategory.value = selectedCategory.value === slug ? null : slug
}

const clearCategory = () => {
  selectedCategory.value = null
}

// Watch for posts changes to update categories
watch(
  () => posts.value,
  () => {
    updateCategoryCounts()
  },
  { deep: true }
)

watch(
  () => [search.value, selectedCategory.value, filteredPosts.value.length],
  () => {
    currentPage.value = 1
  }
)

// Watch for fallback images
watch(
  () => fallbackImages.value,
  () => {
    if (!fallbackImages.value.length || !posts.value.length) return
    posts.value = posts.value.map((post, index) => {
      if (post.image) return post
      const fallback = fallbackImages.value[index]
      return {
        ...post,
        image: fallback?.image || post.image
      }
    })
  },
  { deep: true }
)

// Highlighted title
const highlightedTitle = computed(() => {
  const text = heroContent.value.title || ''
  const words = text.split(' ')
  if (words.length < 3) return text

  const before = words.slice(0, 2).join(' ')
  const highlight = words.slice(2, 3).join(' ')
  const after = words.slice(3).join(' ')
  const highlightSpan = `<span class="relative inline-block px-1"><span class="relative z-10">${highlight}</span><span class="absolute left-0 bottom-1 h-3 w-full bg-lime-300 rounded"></span></span>`

  return [before, highlightSpan, after].filter(Boolean).join(' ')
})

// Map CMS posts (from pageData)
const mapCmsPosts = (postData) => {
  if (!postData.length) return

  posts.value = postData.map((item, index) => {
    const categoryNamesRaw = normalizeArray(item.categories)
    const categoryNames = categoryNamesRaw.length
      ? categoryNamesRaw
      : item.category
        ? [item.category]
        : ['News']

    const categorySlugRaw = normalizeArray(item.category_slugs || item.categorySlugs)
    const categorySlugs = categorySlugRaw.length
      ? categorySlugRaw.map(slugifyName)
      : categoryNames.map(slugifyName)

    return {
      id: item.id || `post-${index}`,
      title: item.title || `Post ${index + 1}`,
      categories: categoryNames,
      categorySlugs,
      date: item.date || item.published_at || '',
      author: item.author || 'Admin',
      meta: item.meta || item.comments || '',
      excerpt: item.content || item.description || '',
      image: item.image || fallbackImages.value[index]?.image || '',
      link: item.link || (item.slug ? `/post/${item.slug}` : '')
    }
  })
}

// Watch pageData changes
watchEffect(() => {
  const data = props.pageData || {}

  // Hero content
  const heroData = toArray(data.blog_main5)[0] || parseJSON(data.blog_main5)
  if (heroData) {
    heroContent.value = {
      badge: heroData.badge || heroContent.value.badge,
      title: heroData.title || heroContent.value.title,
      description: heroData.description || heroData.content || heroContent.value.description,
      breadcrumbs: toArray(heroData.breadcrumbs).length 
        ? toArray(heroData.breadcrumbs) 
        : (heroData.breadcrumb_text 
          ? heroData.breadcrumb_text.split('›').map(item => item.trim()) 
          : heroContent.value.breadcrumbs)
    }
  }

  // Fallback images
  fallbackImages.value = toArray(data.ex_blog5)

  // Recent posts from CMS
  const recentData = toArray(data.blog_recent5)
  if (recentData.length) {
    recentPosts.value = recentData.map((item, index) => ({
      id: item.id || `recent-${index}`,
      title: item.title || `Recent post ${index + 1}`,
      date: item.date || '',
      image: item.image || '',
      link: item.link || ''
    }))
  }

  // Posts from CMS (if available, override API posts)
  const postData = toArray(data.blog_posts5)
  if (postData.length) {
    mapCmsPosts(postData)
  }
})

onMounted(() => {
  fetchPosts()
  fetchCategories()
})
</script>
