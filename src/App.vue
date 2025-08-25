<template>
  <div class="p-4">
    <h2 class="text-xl font-bold mb-4">Sample Table</h2>
    <TableComponent :data="data" :columns="columns" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import TableComponent from './components/TableComponent.vue'

// Row type
interface Row {
  name: string
  age: number
  department: string
}

// Column type
interface Column {
  key: keyof Row
  label: string
}

// Sample data
const data = ref<Row[]>([
  { name: 'Alice', age: 25, department: 'Engineering' },
  { name: 'Bob', age: 30, department: 'Design' },
  { name: 'Charlie', age: 22, department: 'HR' },
  { name: 'David', age: 28, department: 'Engineering' },
  { name: 'Eva', age: 35, department: 'Marketing' },
])

// Column definitions
const columns: Column[] = [
  { key: 'name', label: 'Name' },
  { key: 'age', label: 'Age' },
  { key: 'department', label: 'Department' },
]
</script>
