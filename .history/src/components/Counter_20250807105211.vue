<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  {{ count }}
  <button @click="count++">Count</button>
</template>

<style scoped>
button {
  align-self: center;
  height: 50px;
  width: 60px;
}
</style>
