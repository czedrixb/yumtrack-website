<!-- components/Navbar.vue -->
<template>
  <nav class="bg-white shadow-md sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <NuxtLink to="/" class="flex items-center gap-2 cursor-pointer">
          <div class="w-10 h-10 flex items-center justify-center">
            <svg
              width="40"
              height="40"
              viewBox="0 0 100 100"
              xmlns="http://www.w3.org/2000/svg"
            >
              <!-- Magnifying glass circle -->
              <circle
                cx="45"
                cy="45"
                r="30"
                stroke="#fd7e14"
                stroke-width="10"
                fill="none"
              />
              <!-- Magnifying glass handle -->
              <line
                x1="68"
                y1="68"
                x2="85"
                y2="85"
                stroke="#fd7e14"
                stroke-width="12"
                stroke-linecap="round"
              />
              <!-- Leaf inside the glass -->
              <path
                d="M45,55 C35,55 30,45 35,35 C40,25 50,30 55,40 C60,50 55,55 45,55 Z"
                fill="#28a745"
              />
              <path
                d="M45,55 C47,45 55,43 55,35"
                stroke="white"
                stroke-width="2"
                fill="none"
                stroke-linecap="round"
              />
            </svg>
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
const route = useRoute();
</script>
