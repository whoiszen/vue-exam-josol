<template>
  <div>
    <h2>Task List</h2>
    <ul>
      <TaskItem v-for="task in task" :key="task.id" :task="task" />
    </ul>
  </div>
</template>

<script setup>
import TaskItem from './components/TaskItem.vue'

const task = [
  { id: 1, title: 'Pray', completed: true, urgent: false },
  { id: 1, title: 'Kaon', completed: false, urgent: true },
  { id: 1, title: 'Lu2', completed: true, urgent: true },
  { id: 1, title: 'Tulog', completed: true, urgent: false },
]
</script>
