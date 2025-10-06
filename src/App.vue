<!-- D:\Github\vue-task-manager\src\App.vue -->
<script setup>
import HelloWorld from './components/HelloWorld.vue'

import { ref } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

const tasks = ref([
  { id: 1, title: 'Belajar Vue dasar' },
  { id: 2, title: 'Buat komponen modular' }
])



const editingTask = ref(null)

function addTask(title) {
  if (editingTask.value) {
    const index = tasks.value.findIndex(t => t.id === editingTask.value.id)
    tasks.value[index].title = title
    editingTask.value = null
  } else {
    tasks.value.push({ id: Date.now(), title })
  }
}


function editTask(task) {
  editingTask.value = task
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}


</script>

<template>
  <main>
    <h1>Task Manager</h1>
    <TaskForm :initial="editingTask?.title" @add="addTask" />
    <TaskList :tasks="tasks"  @edit="editTask" @delete="deleteTask" />
  </main>
  <!-- <div>
    <a href="https://vite.dev" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
  </div> -->
  <!-- <HelloWorld msg="Vite + Vue" /> -->
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
