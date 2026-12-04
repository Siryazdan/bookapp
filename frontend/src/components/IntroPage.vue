<template>
  <div class="min-h-screen flex flex-col bg-stone-50 text-stone-800 dark:bg-gray-950 dark:text-gray-100 transition-colors duration-300">
    <!-- Top bar -->
    <header class="absolute top-0 inset-x-0 z-20">
      <div class="max-w-6xl mx-auto flex items-center justify-between px-4 sm:px-6 py-5">
        <router-link to="/" class="flex items-center gap-2 text-white font-bold text-lg tracking-tight">
          <span aria-hidden="true" class="text-2xl">📚</span> BookApp
        </router-link>
        <button
            type="button"
            @click="toggleDark"
            :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
            class="rounded-full p-2 text-white/90 hover:text-white hover:bg-white/10 focus:outline-none focus-visible:ring-2 focus-visible:ring-white transition"
        >
          <span aria-hidden="true" class="text-xl">{{ isDark ? '☀️' : '🌙' }}</span>
        </button>
      </div>
    </header>

    <!-- Hero -->
    <section class="relative overflow-hidden bg-gradient-to-br from-indigo-700 via-purple-700 to-rose-600 animate-gradient text-white">
      <div class="absolute inset-0 bg-black/30 dark:bg-black/50" aria-hidden="true"></div>

      <div class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 pt-32 pb-24 md:pt-40 md:pb-32 grid md:grid-cols-2 gap-12 items-center">
        <div class="text-center md:text-left">
          <p class="inline-block mb-4 rounded-full bg-white/15 px-4 py-1 text-sm font-medium backdrop-blur">
            Your personal library, online
          </p>
          <h1 class="text-4xl sm:text-5xl md:text-6xl font-extrabold leading-tight mb-6">
            Welcome to<br class="hidden sm:block" /> Armin's Library
          </h1>
          <p class="text-lg md:text-xl text-white/85 mb-8 max-w-xl mx-auto md:mx-0">
            Hi, I'm Armin. I love reading books, so I built this app to share my passion
            and help you keep track of every book you own, love, or want to read next.
          </p>

          <!-- Calls to action depend on whether the user is logged in -->
          <div class="flex flex-col sm:flex-row gap-3 justify-center md:justify-start">
            <template v-if="authStore.isAuthenticated">
              <router-link to="/books" class="btn-primary">Go to my library</router-link>
              <router-link to="/books/new" class="btn-outline">+ Add a book</router-link>
            </template>
            <template v-else>
              <router-link to="/register" class="btn-primary">Get started – it's free</router-link>
              <router-link to="/login" class="btn-outline">I already have an account</router-link>
            </template>
          </div>
        </div>

        <!-- Decorative book stack -->
        <div class="hidden md:flex justify-center" aria-hidden="true">
          <div class="relative h-80 w-72">
            <div
                v-for="(book, i) in coverBooks"
                :key="book.title"
                class="book-cover absolute rounded-r-lg rounded-l-sm shadow-2xl flex flex-col justify-between p-5 text-white"
                :class="book.color"
                :style="{ left: i * 56 + 'px', top: i * 18 + 'px', transform: `rotate(${book.tilt}deg)`, zIndex: i }"
            >
              <span class="text-xs uppercase tracking-widest opacity-80">{{ book.genre }}</span>
              <span class="font-serif text-xl font-bold leading-snug">{{ book.title }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 py-20">
      <h2 class="text-3xl md:text-4xl font-bold text-center mb-4">Everything your bookshelf needs</h2>
      <p class="text-center text-stone-600 dark:text-gray-400 max-w-2xl mx-auto mb-12">
        Simple, fast and private. Your books belong to your account only.
      </p>
      <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
        <div
            v-for="feature in features"
            :key="feature.title"
            class="rounded-2xl bg-white dark:bg-gray-900 p-6 shadow-sm ring-1 ring-stone-200 dark:ring-gray-800 hover:-translate-y-1 hover:shadow-md transition"
        >
          <div class="text-3xl mb-4" aria-hidden="true">{{ feature.icon }}</div>
          <h3 class="font-semibold text-lg mb-2">{{ feature.title }}</h3>
          <p class="text-sm text-stone-600 dark:text-gray-400">{{ feature.text }}</p>
        </div>
      </div>
    </section>

    <!-- Genres -->
    <section class="bg-white dark:bg-gray-900 border-y border-stone-200 dark:border-gray-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-16 text-center">
        <h2 class="text-2xl md:text-3xl font-bold mb-8">Organise by genre</h2>
        <ul class="flex flex-wrap justify-center gap-3">
          <li
              v-for="genre in GENRES"
              :key="genre"
              class="rounded-full px-4 py-2 text-sm font-medium bg-indigo-50 text-indigo-700 dark:bg-indigo-950 dark:text-indigo-300"
          >
            {{ genre }}
          </li>
        </ul>
      </div>
    </section>

    <!-- Closing call to action -->
    <section class="max-w-4xl mx-auto px-4 sm:px-6 py-20 text-center">
      <h2 class="text-3xl md:text-4xl font-bold mb-4">Ready to build your library?</h2>
      <p class="text-stone-600 dark:text-gray-400 mb-8">Add your first book in under a minute.</p>
      <router-link
          :to="authStore.isAuthenticated ? '/books/new' : '/register'"
          class="inline-block rounded-lg bg-indigo-600 px-8 py-3 font-semibold text-white shadow-lg hover:bg-indigo-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 focus-visible:ring-offset-2 dark:focus-visible:ring-offset-gray-950 transition"
      >
        {{ authStore.isAuthenticated ? 'Add a book' : 'Create your account' }}
      </router-link>
    </section>

    <!-- Footer -->
    <footer class="mt-auto border-t border-stone-200 dark:border-gray-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-sm text-stone-500 dark:text-gray-500">
        <span>© {{ year }} Armin's Library</span>
        <span>Built with Spring Boot, Vue 3 &amp; MySQL</span>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useAuthStore } from '../store/auth.js'
import { GENRES } from '../genres.js'

const authStore = useAuthStore()
const year = new Date().getFullYear()

const features = [
  { icon: '📖', title: 'Add & edit books', text: 'Save title, author, genre and a short description for every book.' },
  { icon: '🖼️', title: 'Beautiful covers', text: 'Paste an image URL and see your shelf come alive with real covers.' },
  { icon: '📂', title: 'Filter by genre', text: 'Find what you are looking for instantly with genre filters.' },
  { icon: '🌙', title: 'Dark mode', text: 'Easy on the eyes for late-night reading sessions.' },
]

const coverBooks = [
  { title: 'The Midnight Shelf', genre: 'Fantasy', color: 'bg-amber-600', tilt: -8 },
  { title: 'Stars Between Us', genre: 'Sci-Fi', color: 'bg-teal-600', tilt: -2 },
  { title: 'A Quiet Mystery', genre: 'Mystery', color: 'bg-slate-800', tilt: 5 },
]

// Theme toggle (theme is restored on start in main.js)
const isDark = ref(document.documentElement.classList.contains('dark'))

function toggleDark() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}
</script>

<style scoped>
.btn-primary,
.btn-outline {
  display: inline-block;
  border-radius: 0.5rem;
  padding: 0.75rem 1.5rem;
  font-weight: 600;
  text-align: center;
  transition: background-color 0.2s, color 0.2s, box-shadow 0.2s;
}
.btn-primary {
  background: #fff;
  color: #4338ca;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.2);
}
.btn-primary:hover {
  background: #eef2ff;
}
.btn-outline {
  border: 1px solid rgb(255 255 255 / 0.8);
  color: #fff;
}
.btn-outline:hover {
  background: #fff;
  color: #4338ca;
}
.btn-primary:focus-visible,
.btn-outline:focus-visible {
  outline: 2px solid #fff;
  outline-offset: 2px;
}

.book-cover {
  width: 10rem;
  height: 15rem;
  box-shadow: inset 6px 0 0 rgb(0 0 0 / 0.25), 0 25px 50px -12px rgb(0 0 0 / 0.5);
}

@keyframes gradient-shift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
.animate-gradient {
  background-size: 200% 200%;
  animation: gradient-shift 12s ease infinite;
}
@media (prefers-reduced-motion: reduce) {
  .animate-gradient { animation: none; }
}
</style>
