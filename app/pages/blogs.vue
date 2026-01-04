<!-- pages/blog.vue -->
<template>
  <div class="min-h-screen bg-gradient-to-b from-white to-orange-50">
    <!-- Hero Section -->
    <section
      class="bg-gradient-to-r from-orange-500 to-orange-600 text-white py-20"
    >
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl">
          <h1 class="text-5xl md:text-6xl font-bold mb-6">YumTrack Blog</h1>
          <p class="text-xl text-orange-100">
            Insights, tips, and stories about nutrition, technology, and healthy
            living.
          </p>
        </div>
      </div>
    </section>

    <!-- Featured Post -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 -mt-12">
      <div class="bg-white rounded-2xl shadow-xl overflow-hidden">
        <div class="grid md:grid-cols-2">
          <div class="h-[400px]">
            <img
              :src="featuredPost.image"
              :alt="featuredPost.title"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-8 md:p-12 flex flex-col justify-center">
            <div
              class="inline-block px-3 py-1 rounded-full text-sm w-fit mb-4 bg-orange-100 text-primary"
            >
              Featured
            </div>
            <h2 class="text-3xl font-bold text-gray-900 mb-4">
              {{ featuredPost.title }}
            </h2>
            <p class="text-gray-600 mb-6">{{ featuredPost.excerpt }}</p>
            <div class="flex items-center gap-4 text-sm text-gray-500 mb-6">
              <div class="flex items-center gap-1">
                <Calendar class="w-4 h-4" />
                {{ featuredPost.date }}
              </div>
              <div class="flex items-center gap-1">
                <Clock class="w-4 h-4" />
                {{ featuredPost.readTime }}
              </div>
            </div>
            <button
              class="flex items-center gap-2 px-6 py-3 rounded-lg text-white w-fit transition-all hover:gap-3 bg-primary hover:bg-orange-600"
            >
              Read More
              <ArrowRight class="w-4 h-4" />
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Blog Grid -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <div class="mb-12">
        <h2 class="text-4xl font-bold text-gray-900 mb-4">Latest Articles</h2>
        <p class="text-xl text-gray-600">
          Stay updated with the latest in nutrition and wellness
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <article
          v-for="post in blogPosts"
          :key="post.id"
          class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-xl transition-all cursor-pointer group"
        >
          <div class="relative h-48 overflow-hidden">
            <img
              :src="post.image"
              :alt="post.title"
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300"
            />
            <div class="absolute top-4 left-4">
              <span class="px-3 py-1 rounded-full text-sm text-white bg-accent">
                {{ post.category }}
              </span>
            </div>
          </div>
          <div class="p-6">
            <h3
              class="text-xl font-bold text-gray-900 mb-3 group-hover:text-orange-600 transition-colors"
            >
              {{ post.title }}
            </h3>
            <p class="text-gray-600 mb-4">{{ post.excerpt }}</p>
            <div
              class="flex items-center justify-between text-sm text-gray-500"
            >
              <div class="flex items-center gap-1">
                <Calendar class="w-4 h-4" />
                {{ post.date }}
              </div>
              <div class="flex items-center gap-1">
                <Clock class="w-4 h-4" />
                {{ post.readTime }}
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- Newsletter Section -->
    <section class="bg-gradient-to-br from-purple-600 to-purple-700 py-20">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-4xl font-bold text-white mb-4">Stay in the Loop</h2>
        <p class="text-xl text-purple-100 mb-8">
          Get the latest articles and nutrition tips delivered to your inbox
          weekly.
        </p>
        <div class="flex flex-col sm:flex-row gap-4 max-w-md mx-auto">
          <input
            type="email"
            placeholder="Enter your email"
            class="flex-1 px-6 py-4 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-400"
          />
          <button
            class="px-8 py-4 rounded-lg text-white whitespace-nowrap transition-all hover:bg-opacity-90 bg-primary"
          >
            Subscribe
          </button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { Calendar, Clock, ArrowRight, Camera } from "lucide-vue-next";

const blogPosts = [
  {
    id: 2,
    title: "How AI is Revolutionizing Food Tracking",
    excerpt:
      "Discover how GPT-4 and computer vision are making nutrition tracking easier and more accurate than ever before.",
    image:
      "https://images.unsplash.com/photo-1553813881-5e74278a18ed?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxmb29kJTIwc21hcnRwaG9uZSUyMHBob3RvfGVufDF8fHx8MTc2NjExNTE5M3ww&ixlib=rb-4.1.0&q=80&w=1080",
    date: "December 12, 2025",
    readTime: "7 min read",
    category: "Technology",
  },
  {
    id: 3,
    title: "10 Tips for Building Sustainable Eating Habits",
    excerpt:
      "Small changes can lead to big results. Here are practical tips to help you maintain healthy eating habits long-term.",
    image:
      "https://images.unsplash.com/photo-1639856571053-9d5b39b2362b?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxtZWFsJTIwdHJhY2tpbmd8ZW58MXx8fHwxNzY2MTE1MTk0fDA&ixlib=rb-4.1.0&q=80&w=1080",
    date: "December 10, 2025",
    readTime: "6 min read",
    category: "Wellness",
  },
  {
    id: 4,
    title: "The Science Behind Personalized Nutrition",
    excerpt:
      "Why one-size-fits-all diets don't work and how personalized nutrition can help you achieve your health goals.",
    image:
      "https://images.unsplash.com/photo-1740560052706-fd75ee856b44?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxudXRyaXRpb24lMjBhbmFseXNpc3xlbnwxfHx8fDE3NjYxMTUxOTR8MA&ixlib=rb-4.1.0&q=80&w=1080",
    date: "December 8, 2025",
    readTime: "8 min read",
    category: "Science",
  },
  {
    id: 5,
    title: "Restaurant Eating: How to Make Healthier Choices",
    excerpt:
      "Dining out doesn't have to derail your nutrition goals. Learn strategies to make informed choices when eating out.",
    image:
      "https://images.unsplash.com/photo-1670164747721-d3500ef757a6?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxoZWFsdGh5JTIwZm9vZCUyMG51dHJpdGlvbnxlbnwxfHx8fDE3NjYwNDc1NTl8MA&ixlib=rb-4.1.0&q=80&w=1080",
    date: "December 5, 2025",
    readTime: "5 min read",
    category: "Lifestyle",
  },
  {
    id: 6,
    title: "Tracking Your Progress: Beyond the Scale",
    excerpt:
      "Explore different metrics and methods to measure your health progress beyond just weighing yourself.",
    image:
      "https://images.unsplash.com/photo-1639856571053-9d5b39b2362b?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxtZWFsJTIwdHJhY2tpbmd8ZW58MXx8fHwxNzY2MTE1MTk0fDA&ixlib=rb-4.1.0&q=80&w=1080",
    date: "December 3, 2025",
    readTime: "6 min read",
    category: "Wellness",
  },
];

const featuredPost = {
  id: 1,
  title: "Understanding Macronutrients: A Complete Guide",
  excerpt:
    "Learn about proteins, carbohydrates, and fats - the building blocks of your diet and how to balance them for optimal health.",
  image:
    "https://images.unsplash.com/photo-1670164747721-d3500ef757a6?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxoZWFsdGh5JTIwZm9vZCUyMG51dHJpdGlvbnxlbnwxfHx8fDE3NjYwNDc1NTl8MA&ixlib=rb-4.1.0&q=80&w=1080",
  date: "December 15, 2025",
  readTime: "5 min read",
  category: "Nutrition Basics",
};
</script>
