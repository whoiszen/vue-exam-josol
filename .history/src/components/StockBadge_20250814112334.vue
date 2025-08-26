<template>
  <p :class="{ 'in-stock-text': inStock, 'out-of-stock-text': !inStock }">
    {{ inStock ? 'In Stock' : 'Out of Stock' }}
  </p>
</template>

<script>
// export default {
//   name: 'StockBadge',
//   props: {
//     inStock: Boolean,
//   },
// }
const props = defineProps({
  inStock: {
    type: Boolean,
    required: true,
  },
})
</script>

<style scoped>
.in-stock-text {
  color: green;
}

.out-of-stock-text {
  color: red;
}
</style>
