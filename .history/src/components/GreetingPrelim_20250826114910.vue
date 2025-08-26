<template>
  <div>
    <h1>Hello from Greeting Component</h1>

    <h3>Hello, {{ capitalizeUser }}</h3>
  </div>
</template>
<script setup>
import { capitalize } from '../utils.js'
const props = defineProps({
  username: {
    type: String,
    required: true,
    default: 'User',
  },
  const capitalizeUser = capitalize(props.username)
})
</script>
