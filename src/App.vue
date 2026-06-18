<script setup>
import { ref, onMounted } from 'vue';
import Home from './components/Home.vue';
import CV from './components/CV.vue';

const currentTab = ref('home');
const isScrolled = ref(false);

onMounted(() => {
  window.addEventListener('scroll', () => {
    isScrolled.value = window.scrollY > 20;
  });
});
</script>

<template>
  <div class="min-h-screen bg-gradient-to-b from-blue-50/40 to-white text-slate-900 font-sans selection:bg-blue-200 selection:text-slate-900">
    <nav 
      class="fixed top-0 w-full flex justify-between items-center px-6 md:px-10 py-6 z-50 transition-all duration-500"
      :class="isScrolled ? 'bg-white/80 backdrop-blur-lg shadow-sm' : 'bg-transparent'"
    >
      <div class="font-bold tracking-tighter text-2xl text-slate-900">PM.</div>
      <div class="space-x-10 uppercase text-xs tracking-widest font-semibold text-slate-700">
        <button 
          @click="currentTab = 'home'" 
          class="relative py-2 transition-colors duration-300 hover:text-blue-600"
          :class="currentTab === 'home' ? 'text-blue-600' : 'text-slate-600'"
        >
          Work
        </button>
        <button 
          @click="currentTab = 'cv'" 
          class="relative py-2 transition-colors duration-300 hover:text-blue-600"
          :class="currentTab === 'cv' ? 'text-blue-600' : 'text-slate-600'"
        >
          CV
        </button>
      </div>
    </nav>

    <main class="pt-36 px-6 md:px-10 pb-32 max-w-6xl mx-auto">
      <Home v-if="currentTab === 'home'" />
      <CV v-else />
    </main>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}
</style>