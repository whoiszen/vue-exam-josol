<template>
  <div v-if="tasks.length === 0" class="text-gray-500">🎉 All tasks are done! Time to relax.</div>

  <ul v-else>
    <li v-for="task in tasks" :key="task.id" class="mb-1">
      <span :class="{ 'line-through': task.completed }">
        {{ task.title }}
      </span>
    </li>
  </ul>

  <div class="mt-4">
    <p>✅ Completed Tasks: {{ totalCompleted }}</p>
    <p>🕒 Pending Tasks: {{ totalPending }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const tasks = ref([
  { id: 1, title: 'Buy groceries', completed: true },
  { id: 2, title: 'Cook dinner', completed: true },
  { id: 3, title: 'Go for a walk', completed: false },
])

const totalCompleted = computed(() => tasks.value.filter((task) => task.completed).length)

const totalPending = computed(() => tasks.value.filter((task) => !task.completed).length)
</script>
