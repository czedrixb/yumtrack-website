<!-- components/Navbar.vue -->
<template>
  <nav class="bg-white shadow-md sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <NuxtLink to="/" class="flex items-center gap-2 cursor-pointer">
          <div
            class="w-10 h-10 rounded-full flex items-center justify-center bg-primary"
          >
            <Camera class="w-6 h-6 text-white" />
          </div>
          <span class="text-2xl font-bold text-gray-900">YumTrack</span>
        </NuxtLink>

        <!-- Navigation Buttons -->
        <div class="flex gap-6">
          <NuxtLink
            to="/"
            class="px-4 py-2 rounded-lg transition-colors"
            :class="
              route.path === '/'
                ? 'text-white bg-primary'
                : 'text-gray-700 hover:text-white hover:bg-primary hover:bg-opacity-80'
            "
          >
            Home
          </NuxtLink>
          <NuxtLink
            to="/blogs"
            class="px-4 py-2 rounded-lg transition-colors"
            :class="
              route.path === '/blogs'
                ? 'text-white bg-primary'
                : 'text-gray-700 hover:text-white hover:bg-primary hover:bg-opacity-80'
            "
          >
            Blog
          </NuxtLink>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { Camera } from "lucide-vue-next";
const route = useRoute();
</script>
