<template>
  <div>
    <p>Hello from Greeting Component{{ props.message }}</p>
  </div>
</template>
<script setup>
import GreetinG from '@/components/GreetinG.vue'

const props = defineProps({
  message: String,
})
</script>
<style scoped></style>
