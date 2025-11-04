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
/* Dark theme with subtle animated gradient background */
#app {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: linear-gradient(-45deg, #0f172a, #1e293b, #334155, #1e293b, #0f172a);
  background-size: 400% 400%;
  animation: gradientBackground 15s ease infinite;
  position: relative;
  overflow: hidden;
}

#app::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 20% 50%, rgba(245, 237, 220, 0.08) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(229, 215, 189, 0.06) 0%, transparent 50%),
    radial-gradient(circle at 40% 20%, rgba(245, 237, 220, 0.04) 0%, transparent 50%);
  animation: float 20s ease-in-out infinite;
  pointer-events: none;
}

@keyframes gradientBackground {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(5deg);
  }
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-feature-settings: 'cv02', 'cv03', 'cv04', 'cv11';
  letter-spacing: -0.01em;
}
</style>
