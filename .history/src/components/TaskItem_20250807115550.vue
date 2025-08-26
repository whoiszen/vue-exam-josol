<template>
  <li :class="{ 'line-through': task.completed, 'rext-red': task.urgent }">
    {{ formattedTitle }}
  </li>
</template>

<script setup>
import { computed } from 'vue'
import { formatTitle } from '../utils.js'

const props = defineProps({
  task: {
    type: Object,
    required: true,
  },
})
const formattedTitle = computed(() => formatTitle(props.task.title))
</script>

<style scoped>
.line-through {
  text-decoration: line-through;
}
.text-red {
  color: red;
}
</style>
