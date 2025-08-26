<template>
  <div class="max-w-md mx-auto p-4 bg-white shadow rounded-md">
    <h2 class="text-2xl font-semibold mb-4 text-center">My Task List</h2>

    <form @submit.prevent="addTask" class="flex gap-2 mb-4">
      <input
        v-model="newTaskTitle"
        type="text"
        placeholder="Enter a new task..."
        class="flex-1 px-3 py-2 border rounded-md focus:outline-none focus:ring focus:ring-blue-300"
      />
      <button type="submit" class="bg-blue-500 text-white px-4 py-2 rounded-md hover:bg-blue-600">
        Add
      </button>
    </form>

    <div v-if="tasks.length === 0" class="text-gray-500 text-center">No task to do.</div>
    <ul v-else>
      <li
        v-for="task in tasks"
        :key="task.id"
        class="flex justify-between items-center mb-2 bg-gray-100 px-3 py-2 rounded-md"
      >
        <span
          :class="{ 'line-through text-gray-400': task.completed }"
          class="cursor-pointer"
          @click="toggleComplete(task.id)"
        >
          {{ task.title }}
        </span>
        <button @click="removeTask(task.id)" class="text-red-500 hover:text-red-700 text-sm">
          x
        </button>
      </li>
    </ul>

    <div class="mt-4 text-sm text-gray-600">
      <p>Completed: {{ totalCompleted }}</p>
      <p>Pending: {{ totalPending }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const tasks = ref([
  { id: 1, title: 'Mag Pray', completed: true },
  { id: 2, title: 'Matug', completed: false },
  { id: 2, title: 'Malu2', completed: false },
])

const newTaskTitle = ref('')

function addTask() {
  const title = newTaskTitle.value.trim()
  if (title) {
    tasks.value.push({
      id: Date.now(),
      title,
      completed: false,
    })
    newTaskTitle.value = ''
  }
}

function removeTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function toggleComplete(id) {
  const task = tasks.value.find((t) => t.id === id)
  if (task) task.completed = !task.completed
}

const totalCompleted = computed(() => tasks.value.filter((t) => t.completed).length)
const totalPending = computed(() => tasks.value.filter((t) => !t.completed).length)
</script>

<style scoped>
.line-through {
  text-decoration: line-through;
}
</style>
