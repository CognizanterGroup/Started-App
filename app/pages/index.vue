<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-900 text-gray-800 dark:text-gray-100 transition-colors duration-300">
    <!-- Shared Layout Content -->
    <header class="bg-blue-600 text-white shadow-lg">
      <div class="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-semibold">My Demo App</h1>
        <nav class="space-x-4">
          <NuxtLink to="/" class="hover:underline">Home</NuxtLink>
          <NuxtLink to="/about" class="hover:underline">About</NuxtLink>
          <NuxtLink to="/contact" class="hover:underline">Contact</NuxtLink>
        </nav>
      </div>
    </header>

    <!-- Page Content -->
    <main class="max-w-5xl mx-auto px-6 py-10">
      <h2 class="text-3xl font-bold mb-2">Index Page</h2>
      <p class="text-gray-500 mb-8">Some default layout content shared across all pages</p>

      <!-- Data Section -->
      <div class="bg-white dark:bg-gray-800 rounded-2xl shadow p-6 border border-gray-200 dark:border-gray-700">
        <h3 class="text-xl font-semibold mb-4 text-blue-600">Fetched Data</h3>

        <!-- Loading/Error States -->
        <div v-if="pending" class="text-gray-400">Loading data...</div>
        <div v-else-if="error" class="text-red-500">Error: {{ error.message }}</div>

        <!-- Data Display -->
        <div v-else-if="data && data.user">
          <div class="mb-4">
            <p class="font-medium">Name:</p>
            <p class="text-lg">{{ data.user.name }}</p>
          </div>

          <div class="mb-4">
            <p class="font-medium">Description:</p>
            <p>{{ data.user.description }}</p>
          </div>

          <div class="mb-4">
            <p class="font-medium">Format:</p>
            <span class="bg-blue-100 text-blue-700 px-2 py-1 rounded-md text-sm">{{ data.user.format }}</span>
          </div>

          <!-- Visualization Code -->
          <div class="mt-6 bg-gray-100 dark:bg-gray-700 rounded-lg p-4 font-mono text-sm overflow-x-auto">
            <pre>{{ data.user.data.code }}</pre>
          </div>

          <!-- Metadata -->
          <div class="mt-6">
            <h4 class="text-lg font-semibold mb-2 text-blue-500">Metadata</h4>
            <ul class="list-disc list-inside text-sm">
              <li>Title: {{ data.user.metadata.title }}</li>
              <li>Subtitle: {{ data.user.metadata.subtitle }}</li>
              <li>Description: {{ data.user.metadata.description }}</li>
            </ul>
          </div>

          <!-- Created/Updated Timestamps -->
          <div class="mt-6 text-gray-500 text-sm">
            <p>Created At: {{ formatDate(data.user.createdAt) }}</p>
            <p>Updated At: {{ formatDate(data.user.updatedAt) }}</p>
          </div>
        </div>

        <!-- Empty Case -->
        <div v-else class="text-gray-400">No data available from API.</div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="mt-12 py-6 border-t border-gray-200 dark:border-gray-700 text-center text-sm text-gray-500">
      &copy; 2025 My Demo App — All rights reserved.
    </footer>
  </div>
</template>

<script setup lang="ts">
/**
 * Fetches data from the API endpoint `/api/test`
 * using Nuxt's useAsyncData composable.
 * Automatically handles pending/loading, error, and success states.
 */
const { data, pending, error } = await useAsyncData('testData', () =>
  $fetch('/api/test')
)

/**
 * Helper function to format date strings
 * into a more readable format for display.
 */
const formatDate = (dateStr: string) => new Date(dateStr).toLocaleString()
</script>
