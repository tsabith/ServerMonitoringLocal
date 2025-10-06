<template>
  <div id="app" class="min-h-screen bg-gray-50">
    <Navbar v-if="authStore.isLoggedIn" />
    <main class="py-8">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { onMounted } from 'vue';
import { useAuthStore } from './stores/auth';
import Navbar from './components/Navbar.vue';

const authStore = useAuthStore();

onMounted(async () => {
  if (authStore.token) {
    await authStore.verifyToken();
  }
});
</script>

<style>
#app {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>