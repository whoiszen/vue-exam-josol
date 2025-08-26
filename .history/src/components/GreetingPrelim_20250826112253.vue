<template>
  <div>
    <h1>Hello from Greeting Component</h1>

    <h3>Hello, {{ props.username }}</h3>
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
