<!-- <template>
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
</script> -->
<template>
  <div class="app">
    <div class="product-grid">
      <ProductCard
        v-for="(product, index) in products"
        :key="index"
        :title="product.title"
        :price="product.price"
        :inStock="product.inStock"
        :category="product.category"
      />
    </div>
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue'

export default {
  name: 'App',
  components: {
    ProductCard,
  },
  data() {
    return {
      // Array of product objects
      products: [
        { title: 'Product 1', price: 120, inStock: true, category: 'Electronics' },
        { title: 'Product 2', price: 80, inStock: false, category: 'Clothing' },
        { title: 'Product 3', price: 50, inStock: true, category: 'Books' },
        { title: 'Product 4', price: 150, inStock: true, category: 'Furniture' },
      ],
    }
  },
}
</script>

<style>
.product-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1em;
}
</style>
