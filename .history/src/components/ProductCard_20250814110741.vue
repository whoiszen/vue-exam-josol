<template>
  <div
    :class="[
      'product-card',
      { expensive: price > 100, 'in-stock': inStock, 'out-of-stock': !inStock },
    ]"
  >
    <h2>{{ props.title }}</h2>
    <p>{{ formattedPrice }}</p>
    <p>Category: {{ props.category }}</p>
    <StockBadge :inStock="props.inStock" />
  </div>
</template>

<script setup>
import StockBadge from './StockBadge.vue'

const props = defineProps({
  title: String,
  price: Number,
  inStock: Boolean,
  category: String,
})

import { computed } from 'vue'

const formattedPrice = computed(() => {
  return `$${props.price?.toFixed(2) ?? '0.00'}`
})
</script>

<style scoped>
.product-card {
  padding: 1em;
  border-radius: 5px;
  transition:
    background-color 0.3s,
    border 0.3s;
}

.product-card.expensive {
  background-color: lightblue;
}

.product-card.in-stock {
  border: 2px solid green;
}

.product-card.out-of-stock {
  border: 2px solid gray;
}

h2 {
  font-size: 1.5em;
  margin-bottom: 10px;
}

p {
  margin: 5px 0;
}
</style>
