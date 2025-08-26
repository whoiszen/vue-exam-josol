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
<-- </script> -->
<!-- <template>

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

<script setup>
import ProductCard from './components/ProductCard.vue'

const products = [
  { title: 'Monitor', price: 1000, inStock: false, category: 'Hardware' },
  { title: 'MS Office 360', price: 800, inStock: true, category: 'Software' },
  { title: 'Investiture of the Gods', price: 50, inStock: true, category: 'Books' },
  { title: 'Gaming Chair', price: 150, inStock: true, category: 'Hardware' },
  { title: 'Mouse', price: 99, inStock: false, category: 'Hardware' },
]
</script>

<style>
.product-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 2em;
}
</style>  -->
<template>
  <div>
    <p>{{ username }}</p>
    <StudentPrelim />
    <GreetingPrelim />
  </div>
</template>
<script setup>
import StudentPrelim from './components/StudentPrelim.vue'
import GreetingPrelim from './components/GreetingPrelim.vue'
const username = 'aj'
</script>
