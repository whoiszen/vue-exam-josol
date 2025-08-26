<template>
  <div>
    <h1>Hello from Greeting Component</h1>
  </div>
</template>
<script setup>
const props = defineProps({
  username: {
    type: String,
    required: true,
    default: 'User',
  },
})
</script>
