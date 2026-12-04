<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-green-100 to-green-300 dark:from-gray-900 dark:to-gray-800 px-4">
    <div class="bg-white text-gray-800 dark:bg-gray-800 dark:text-gray-100 shadow-lg rounded-2xl p-8 w-full max-w-md">
      <h2 class="text-2xl font-bold text-center mb-6 text-gray-800 dark:text-white">Register</h2>
      <form @submit.prevent="handleRegister" class="space-y-4">
        <div>
          <label for="username" class="block mb-1 text-sm font-medium text-gray-700 dark:text-gray-300">Username</label>
          <input
              id="username"
              v-model="username"
              autocomplete="username"
              type="text"
              placeholder="Username"
              required
              class="w-full px-4 py-2 rounded-lg border border-gray-300 bg-white text-gray-900 placeholder-gray-400 dark:border-gray-600 dark:bg-gray-700 dark:text-white dark:placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-green-400"
          />
        </div>
        <div>
          <label for="email" class="block mb-1 text-sm font-medium text-gray-700 dark:text-gray-300">Email</label>
          <input
              id="email"
              v-model="email"
              autocomplete="email"
              type="email"
              placeholder="Email"
              required
              class="w-full px-4 py-2 rounded-lg border border-gray-300 bg-white text-gray-900 placeholder-gray-400 dark:border-gray-600 dark:bg-gray-700 dark:text-white dark:placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-green-400"
          />
        </div>
        <div>
          <label for="password" class="block mb-1 text-sm font-medium text-gray-700 dark:text-gray-300">Password</label>
          <input
              id="password"
              v-model="password"
              autocomplete="new-password"
              minlength="6"
              type="password"
              placeholder="Password"
              required
              class="w-full px-4 py-2 rounded-lg border border-gray-300 bg-white text-gray-900 placeholder-gray-400 dark:border-gray-600 dark:bg-gray-700 dark:text-white dark:placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-green-400"
          />
        </div>
        <button
            type="submit"
            class="w-full bg-green-500 text-white py-2 rounded-lg hover:bg-green-600 transition"
        >
          Register
        </button>
      </form>
      <p v-if="error" class="text-red-600 dark:text-red-400 text-sm mt-4 text-center" role="alert">{{ error }}</p>
      <p class="text-center text-sm mt-6 text-gray-600 dark:text-gray-300">
        Already have an account?
        <router-link to="/login" class="text-green-600 dark:text-green-400 font-medium hover:underline">Login</router-link>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useAuthStore } from '../store/auth'
import { useRouter } from 'vue-router'
import { apiErrorMessage } from '../api/axios'

const username = ref('')
const email = ref('')
const password = ref('')
const error = ref('')
const authStore = useAuthStore()
const router = useRouter()

async function handleRegister() {
  error.value = ''
  try {
    await authStore.register(username.value, email.value, password.value)
    await router.push('/books')
  } catch (err) {
    error.value = apiErrorMessage(err, 'Registration failed. Please try again.')
  }
}
</script>
