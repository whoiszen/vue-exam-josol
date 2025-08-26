<template>
  <ul v-for="student in students" :key="student.id" :name="student.name">
    {{
      props.name
    }}
  </ul>
</template>

<script setup>
const props = defineProps({
  name: String,
  score: Number,
  showList: Boolean,
})

const students = [{ name: 'AJ', score: 20, showList: false }, { name: 'AJ' }, { name: 'AJ' }]
</script>
