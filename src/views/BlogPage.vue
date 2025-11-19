<template>
  <div class="w-full overflow-hidden">
    <template v-if="isReady">
      <BlogHero :pageData="pageData" />
    </template>
    <template v-else>
      <div class="py-20 text-center text-gray-500">Loading...</div>
    </template>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { API_ENDPOINTS } from '@/config/api'
import BlogHero from '@/components/BlogHero.vue'

const pageData = ref({})
const isReady = ref(false)

onMounted(async () => {
  const localData = localStorage.getItem('customPageData:Home')
  if (localData) {
    pageData.value = JSON.parse(localData)
  }

  try {
    const res = await axios.get(`${API_ENDPOINTS.customPages}?isFrontend=true&page=Home`)
    const dataByTag = res.data?.data || {}
    pageData.value = dataByTag
    localStorage.setItem('customPageData:Home', JSON.stringify(dataByTag))
  } catch (err) {
    console.error('Gagal fetch data halaman blog:', err.response?.data || err.message)
  } finally {
    isReady.value = true
  }
})
</script>
