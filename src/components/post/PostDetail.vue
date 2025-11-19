<template>
  <div class="min-h-screen bg-white px-4 lg:px-24 py-12">
    <router-link
      to="/blog"
      class="inline-flex items-center text-sm text-emerald-900 hover:underline mb-8"
    >
      ← Back to Blog
    </router-link>

    <div v-if="loading" class="text-center text-gray-500 mt-20">
      Loading article...
    </div>

    <div v-else-if="post" class="max-w-5xl mx-auto">
      <p class="text-xs font-semibold tracking-wide text-emerald-800 uppercase">
        {{ post.categories.join(', ') }}
      </p>
      <h1 class="mt-4 text-4xl font-bold text-gray-900">
        {{ post.title }}
      </h1>
      <div class="mt-4 text-xs uppercase tracking-wide text-gray-500 space-x-3">
        <span>{{ post.date }}</span>
        <span>{{ post.author }}</span>
        <span>{{ post.meta }}</span>
      </div>
      <img
        v-if="post.thumbnail"
        :src="post.thumbnail"
        :alt="post.title"
        class="w-full rounded-3xl mt-10 mb-8 object-cover"
      />
      <div v-html="post.content" class="prose max-w-none text-gray-700"></div>
    </div>

    <div v-else class="text-center text-red-500 mt-20">
      Article not found.
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api'

const route = useRoute()
const post = ref(null)
const loading = ref(true)

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  if (Number.isNaN(date.getTime())) return ''
  return date.toLocaleDateString('id-ID', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}

const getImageUrl = (path) => {
  if (!path) return ''
  return String(path).startsWith('http')
    ? path
    : `${API_ENDPOINTS.media}${path}`
}

onMounted(async () => {
  try {
    const res = await axios.get(`${API_ENDPOINTS.posts}?type=post`)
    const posts = res.data?.data || []
    const found = posts.find(item => item.slug === route.params.slug)

    if (found) {
      post.value = {
        title: found.title || '',
        categories: (found.post_categories || [])
          .map(pc => pc.category?.name)
          .filter(Boolean),
        date: formatDate(found.published_at || found.created_at),
        author: found.author?.name || 'Admin',
        meta: `${found.comment_count || 0} comments`,
        thumbnail: getImageUrl(found.thumbnail_url),
        content: found.content || ''
      }
    }
  } catch (err) {
    console.error('Failed to load article detail:', err)
  } finally {
    loading.value = false
  }
})
</script>
