<script setup>
// Import the TodoList component we just created
import TodoList from './components/TodoList.vue'
</script>

<template>
  <!-- This is the main app component -->
  <!-- We're using the TodoList component here -->
  <TodoList />
</template>

<style>
/* Global styles for the entire app */
#app {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
}
</style>
