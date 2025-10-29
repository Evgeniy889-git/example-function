<template>
  <div class="app">
    <h1>Мой Список Дел</h1>
    
    <TaskItem 
      v-for="task in tasks" 
      :key="task.id"  
      :task="task"
    />

   
    <p v-if="tasks.length === 0">🎉 Все задачи выполнены!</p>
    

    <p>Всего задач: {{ tasks.length }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import TaskItem from "./components/TaskItem.vue";


const tasks = ref([
  { 
    id: "1", 
    title: "Изучить Vue", 
    text: "Посмотреть уроки по Vue 3" 
  },
  { 
    id: "2", 
    title: "Купить продукты", 
    text: "Молоко, хлеб, яйца" 
  },
  { 
    id: "3", 
    title: "Сделать зарядку", 
    text: "Утренняя гимнастика 15 минут" 
  }
]);
</script>

<style>
.app {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}
</style>