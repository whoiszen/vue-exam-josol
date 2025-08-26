<template>
  <div>
    <p>{{ props.message }}</p>
  </div>
</template>
<script setup>
const props = defineProps({
  message: String,
})
</script>
<style scoped></style>
