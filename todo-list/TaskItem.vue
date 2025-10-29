<template>
  <div class="task-card">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
    <button @click="completeTask">Выполнено</button>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  task: { id: string; title: string; text: string };
}>();


function completeTask() {
  alert(`Задача "${props.task.title}" выполнена!`);
}
</script>

<style scoped>
.task-card {
  border: 1px solid #ccc;
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
  background: #f9f9f9;
}
</style>