<template>
  <button
    @click="toggle"
    :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    class="relative w-10 h-10 rounded-full flex items-center justify-center border border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 hover:border-accent dark:hover:border-accent transition-all duration-300 group"
  >
    <span class="transition-all duration-300" :class="isDark ? 'rotate-0 opacity-100' : 'rotate-90 opacity-0 absolute'">
      ☀️
    </span>
    <span class="transition-all duration-300" :class="!isDark ? 'rotate-0 opacity-100' : '-rotate-90 opacity-0 absolute'">
      🌙
    </span>
  </button>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const isDark = ref(true);

onMounted(() => {
  isDark.value = document.documentElement.classList.contains('dark');
});

function toggle() {
  isDark.value = !isDark.value;
  document.documentElement.classList.toggle('dark', isDark.value);
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light');
}
</script>
