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
})

const students = [{ name: 'AJ' }, { name: 'AJ' }, { name: 'AJ' }]
</script>
