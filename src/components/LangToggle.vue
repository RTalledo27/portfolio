<template>
  <button
    @click="toggle"
    :aria-label="lang === 'en' ? 'Cambiar a español' : 'Switch to English'"
    class="relative w-10 h-10 rounded-full flex items-center justify-center border border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 hover:border-accent dark:hover:border-accent transition-all duration-300 font-mono text-xs font-semibold"
  >
    <span class="transition-all duration-300" :class="lang === 'en' ? 'opacity-100' : 'opacity-0 absolute'">EN</span>
    <span class="transition-all duration-300" :class="lang === 'es' ? 'opacity-100' : 'opacity-0 absolute'">ES</span>
  </button>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const lang = ref('en');

onMounted(() => {
  lang.value = localStorage.getItem('lang') || 'en';
  document.dispatchEvent(new CustomEvent('lang-change', { detail: lang.value }));
});

function toggle() {
  lang.value = lang.value === 'en' ? 'es' : 'en';
  localStorage.setItem('lang', lang.value);
  document.dispatchEvent(new CustomEvent('lang-change', { detail: lang.value }));
}
</script>
