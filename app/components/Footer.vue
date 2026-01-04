<!-- components/Footer.vue -->
<template>
  <footer class="bg-gray-900 text-white py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-4 gap-8">
        <div>
          <div class="flex items-center gap-2 mb-4">
            <div class="w-8 h-8 flex items-center justify-center">
              <svg
                width="32"
                height="32"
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
            <span class="text-xl font-bold">YumTrack</span>
          </div>
          <p class="text-gray-400">
            AI-powered nutrition tracking for a healthier you.
          </p>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Product</h4>
          <ul class="space-y-2 text-gray-400">
            <li>
              <NuxtLink
                to="/features"
                class="hover:text-white transition-colors"
              >
                Features
              </NuxtLink>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Company</h4>
          <ul class="space-y-2 text-gray-400">
            <li>
              <NuxtLink to="/about" class="hover:text-white transition-colors">
                About
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/blog" class="hover:text-white transition-colors">
                Blog
              </NuxtLink>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Support</h4>
          <ul class="space-y-2 text-gray-400">
            <li>
              <NuxtLink to="/help" class="hover:text-white transition-colors">
                Help Center
              </NuxtLink>
            </li>
            <li>
              <NuxtLink
                to="/contact"
                class="hover:text-white transition-colors"
              >
                Contact
              </NuxtLink>
            </li>
            <li>
              <NuxtLink
                to="/privacy"
                class="hover:text-white transition-colors"
              >
                Privacy
              </NuxtLink>
            </li>
          </ul>
        </div>
      </div>
      <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
        <p>&copy; 2025 YumTrack. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
// Note: Using NuxtLink for better routing in Nuxt.js
</script>
