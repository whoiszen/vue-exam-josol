<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div class="button">
    {{ count }}
    <button @click="count++">Count</button>
  </div>
</template>

<style scoped>
.button {
  display: flex;
  place-items: center;
}
button {
  align-self: center;
  size: 500px;
  text-align: center;
}
</style>
