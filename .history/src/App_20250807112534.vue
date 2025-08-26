<template>
  <div>
    <h2>Task List</h2>
    <ul >
      <TaskItem v-for="task in task" key="task.id": task = "task"\>
    </ul>
  </div>
</template>

<script setup>
import TaskItem from './components/TaskItem.vue';

const task = [
  {id: 1, title: 'Kaon', completed: true, urgent: false}
]
</script>
