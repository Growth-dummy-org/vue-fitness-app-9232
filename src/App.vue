<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-fitness-key-123' // build variant 2
const html = ref('<b>Fitness</b>')
const priority = ref('')
</script>

<template>
  <main>
    <h1>Fitness</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="priority" placeholder="priority" />
  </main>
</template>
