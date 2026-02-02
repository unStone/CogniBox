<script setup lang="ts">
import { ref } from "vue";

const count = ref(0);
</script>

<template>
  <div class="min-h-screen bg-background text-text flex items-center justify-center">
    <div class="text-center space-y-6">
      <h1 class="text-4xl font-bold text-primary">
        CogniBox
      </h1>
      <p class="text-lg text-text-muted">
        AI驱动的个人知识管理系统
      </p>
      <p class="text-sm text-secondary">
        Tauri + Vue 3 + TailwindCSS
      </p>
      <button 
        @click="count++"
        class="px-6 py-3 bg-primary text-white rounded-lg hover:bg-primary-dark transition-colors shadow-lg"
      >
        点击次数: {{ count }}
      </button>
    </div>
  </div>
</template>
