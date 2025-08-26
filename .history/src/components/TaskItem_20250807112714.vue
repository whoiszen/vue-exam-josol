<script setup lang="ts">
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

<template>
  <li :class="{ 'line-through': task.completed, 'rext-red': task.urgent }">
    {{ formattedTitle }}
  </li>
</template>
<style scoped>
.line-through {
  text-decoration: line-through;
}
</style>
