<template>
  <div>
    <li v-for="(student, index) in students" :key="index">{{ student.name }}</li>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const students = ref([{ name: 'AJ' }, { name: 'Bruce' }, { name: 'Karl' }])
</script>
