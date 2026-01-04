<!-- pages/index.vue -->
<template>
  <div class="min-h-screen bg-gradient-to-b from-white to-orange-50">
    <!-- Hero Section -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div>
          <div class="inline-block px-4 py-2 rounded-full mb-4 bg-orange-100">
            <span class="text-primary">Powered by GPT-4</span>
          </div>
          <h1 class="text-5xl font-bold text-gray-900 mb-6">
            Track Your Nutrition with AI Precision
          </h1>
          <p class="text-xl text-gray-600 mb-8">
            Simply snap a photo of your meal and let YumTrack analyze its
            nutritional content instantly. Get personalized insights and track
            your dietary goals effortlessly.
          </p>
          <div class="flex gap-4 flex-wrap">
            <button
              class="px-8 py-4 rounded-lg text-white transition-all transform hover:scale-105 shadow-lg bg-primary"
            >
              Get Started Free
            </button>
            <button
              class="px-8 py-4 rounded-lg border-2 transition-all hover:bg-gray-50 border-accent text-accent"
            >
              Watch Demo
            </button>
          </div>
        </div>
        <div class="relative">
          <div class="rounded-2xl overflow-hidden shadow-2xl">
            <img
              src="https://images.unsplash.com/photo-1670164747721-d3500ef757a6?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxoZWFsdGh5JTIwZm9vZCUyMG51dHJpdGlvbnxlbnwxfHx8fDE3NjYwNDc1NTl8MA&ixlib=rb-4.1.0&q=80&w=1080"
              alt="Healthy food nutrition"
              class="w-full h-[500px] object-cover"
            />
          </div>
          <div
            class="absolute -bottom-6 -left-6 w-32 h-32 rounded-full blur-3xl opacity-50 bg-primary/50"
          ></div>
          <div
            class="absolute -top-6 -right-6 w-32 h-32 rounded-full blur-3xl opacity-50 bg-secondary/50"
          ></div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-gray-900 mb-4">
            Powerful Features
          </h2>
          <p class="text-xl text-gray-600">
            Everything you need to stay on top of your nutrition goals
          </p>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Feature 1 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-orange-100"
            >
              <Camera class="w-7 h-7 text-primary" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Instant Photo Analysis
            </h3>
            <p class="text-gray-600">
              Capture any meal with your camera and get instant nutritional
              breakdown powered by advanced AI.
            </p>
          </div>

          <!-- Feature 2 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-green-100"
            >
              <Upload class="w-7 h-7 text-secondary" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">Upload Images</h3>
            <p class="text-gray-600">
              Already have food photos? Upload them from your gallery for
              instant nutritional insights.
            </p>
          </div>

          <!-- Feature 3 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-purple-100"
            >
              <Zap class="w-7 h-7 text-accent" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">GPT-4 Powered</h3>
            <p class="text-gray-600">
              Leveraging cutting-edge AI technology for accurate food
              recognition and nutritional analysis.
            </p>
          </div>

          <!-- Feature 4 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-orange-100"
            >
              <User class="w-7 h-7 text-primary" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Personalized Data
            </h3>
            <p class="text-gray-600">
              Get customized recommendations and insights tailored to your
              unique dietary needs and goals.
            </p>
          </div>

          <!-- Feature 5 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-green-100"
            >
              <History class="w-7 h-7 text-secondary" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Complete History
            </h3>
            <p class="text-gray-600">
              Track all your meals over time and visualize your nutritional
              patterns and progress.
            </p>
          </div>

          <!-- Feature 6 -->
          <div
            class="p-8 rounded-xl border-2 border-gray-100 hover:shadow-lg transition-shadow"
          >
            <div
              class="w-14 h-14 rounded-xl flex items-center justify-center mb-4 bg-purple-100"
            >
              <Shield class="w-7 h-7 text-accent" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Secure & Private
            </h3>
            <p class="text-gray-600">
              Your data is encrypted and secure. We prioritize your privacy and
              data protection.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- How It Works Section -->
    <section class="py-20 bg-gradient-to-b from-white to-purple-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-gray-900 mb-4">How It Works</h2>
          <p class="text-xl text-gray-600">
            Three simple steps to better nutrition tracking
          </p>
        </div>

        <div class="grid md:grid-cols-3 gap-12">
          <div class="text-center">
            <div
              class="w-20 h-20 rounded-full mx-auto flex items-center justify-center mb-6 text-white text-2xl bg-primary"
            >
              1
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Capture or Upload
            </h3>
            <p class="text-gray-600">
              Take a photo of your meal or upload an existing image from your
              device.
            </p>
          </div>

          <div class="text-center">
            <div
              class="w-20 h-20 rounded-full mx-auto flex items-center justify-center mb-6 text-white text-2xl bg-secondary"
            >
              2
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">AI Analysis</h3>
            <p class="text-gray-600">
              Our GPT-4 powered engine identifies foods and calculates
              nutritional values instantly.
            </p>
          </div>

          <div class="text-center">
            <div
              class="w-20 h-20 rounded-full mx-auto flex items-center justify-center mb-6 text-white text-2xl bg-accent"
            >
              3
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">
              Track & Improve
            </h3>
            <p class="text-gray-600">
              View your personalized insights, track history, and achieve your
              health goals.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-20 bg-gradient-to-r from-orange-500 to-orange-600">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-4xl font-bold text-white mb-6">
          Ready to Transform Your Nutrition Journey?
        </h2>
        <p class="text-xl text-orange-100 mb-8">
          Join thousands of users who are already making healthier choices with
          YumTrack.
        </p>
        <button
          class="px-10 py-4 bg-white rounded-lg text-xl font-semibold transition-all transform hover:scale-105 shadow-lg text-primary"
        >
          Start Tracking Today
        </button>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-8">
          <div>
            <div class="flex items-center gap-2 mb-4">
              <div
                class="w-8 h-8 rounded-full flex items-center justify-center bg-primary"
              >
                <Camera class="w-5 h-5 text-white" />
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
                <a href="#" class="hover:text-white transition-colors"
                  >Features</a
                >
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors"
                  >Pricing</a
                >
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors">FAQ</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-semibold mb-4">Company</h4>
            <ul class="space-y-2 text-gray-400">
              <li>
                <a href="#" class="hover:text-white transition-colors">About</a>
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors">Blog</a>
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors"
                  >Careers</a
                >
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-semibold mb-4">Support</h4>
            <ul class="space-y-2 text-gray-400">
              <li>
                <a href="#" class="hover:text-white transition-colors"
                  >Help Center</a
                >
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors"
                  >Contact</a
                >
              </li>
              <li>
                <a href="#" class="hover:text-white transition-colors"
                  >Privacy</a
                >
              </li>
            </ul>
          </div>
        </div>
        <div
          class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400"
        >
          <p>&copy; 2025 YumTrack. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { Camera, Upload, User, History, Zap, Shield } from "lucide-vue-next";
</script>
