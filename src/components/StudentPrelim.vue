<template>
  <div>
    <ul>
      <h1>Mao ni gi array na student sir</h1>
      <li v-for="(student, index) in students" :key="index">{{ student.name }}</li>
    </ul>
    <ul v-if="showList">
      <h3>Top Students</h3>
      <li
        v-for="(stud, index) in studentObject"
        :key="index"
        :class="{ highlight: stud.score >= 90 }"
      >
        {{ stud.name }} : {{ stud.score }}
      </li>
      <h3>Top: {{ topStudents }}</h3>
    </ul>
  </div>
</template>

<!-- <script setup>
import { ref } from 'vue'

const students = ref([{ name: 'AJ' }, { name: 'Bruce' }, { name: 'Karl' }])
</script> -->
<script>
export default {
  name: 'StudentPrelim',
  data() {
    return {
      students: [{ name: 'AJ' }, { name: 'Bruce' }, { name: 'Karl' }],
      showList: true,
      studentObject: [
        { name: 'AJ', score: 100, showList: true },
        { name: 'Bruce', score: 69, showList: false },
        { name: 'Karl', score: 68, showList: false },
      ],
    }
  },
  computed: {
    topStudents() {
      return this.studentObject.filter(
        (studentObject) => studentObject.score >= 70 && studentObject.showList,
      )
    },
  },
  methods: {
    toggleList() {
      this.showList = !this.showList
    },
  },
}
</script>
<style scoped>
.highlight {
  color: green;
  font-weight: bold;
}
</style>
