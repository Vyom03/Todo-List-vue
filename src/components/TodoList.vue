<script setup>
// Step 1: Import Vue's reactivity functions
import { ref, computed } from 'vue'

// Step 2: Define reactive data using ref()
// ref() makes data reactive - when it changes, Vue automatically updates the UI
const newTodo = ref('') // Stores the text input for new todos
const todos = ref([])   // Array to store all todos

// Step 3: Computed properties - automatically recalculate when dependencies change
// This counts how many todos are not completed
const remainingCount = computed(() => {
  return todos.value.filter(todo => !todo.completed).length
})

// Step 4: Methods - functions that handle user interactions
// Add a new todo to the list
const addTodo = () => {
  // Trim removes whitespace from the input
  const text = newTodo.value.trim()
  
  // Only add if there's actual text
  if (text) {
    todos.value.push({
      id: Date.now(), // Simple ID using timestamp
      text: text,
      completed: false // New todos start as incomplete
    })
    newTodo.value = '' // Clear the input field
  }
}

// Toggle the completion status of a todo
const toggleTodo = (id) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}

// Delete a todo from the list
const deleteTodo = (id) => {
  todos.value = todos.value.filter(t => t.id !== id)
}

// Clear all completed todos
const clearCompleted = () => {
  todos.value = todos.value.filter(t => !t.completed)
}
</script>

<template>
  <!-- This is the HTML template - Vue uses this to render the UI -->
  <div class="todo-container">
    <h1 class="title">My Todo List</h1>
    
    <!-- Input form for adding new todos -->
    <div class="add-todo">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        type="text"
        placeholder="What needs to be done?"
        class="todo-input"
      />
      <!-- v-model: Two-way data binding - automatically syncs input with newTodo variable -->
      <!-- @keyup.enter: Event listener - calls addTodo when Enter key is pressed -->
      
      <button @click="addTodo" class="add-button">Add</button>
      <!-- @click: Event listener - calls addTodo when button is clicked -->
    </div>

    <!-- Display remaining count -->
    <div class="stats">
      <p>{{ remainingCount }} {{ remainingCount === 1 ? 'item' : 'items' }} remaining</p>
      <!-- {{ }}: Interpolation - displays the value of remainingCount -->
      <!-- Vue automatically updates this when remainingCount changes -->
    </div>

    <!-- List of todos -->
    <ul class="todo-list">
      <!-- v-for: Loop through todos array and render each one -->
      <!-- :key: Helps Vue track each item efficiently (required for lists) -->
      <li
        v-for="todo in todos"
        :key="todo.id"
        :class="{ completed: todo.completed }"
        class="todo-item"
      >
        <!-- :class: Dynamic class binding - adds 'completed' class when todo.completed is true -->
        
        <!-- Checkbox to toggle completion -->
        <input
          type="checkbox"
          :checked="todo.completed"
          @change="toggleTodo(todo.id)"
          class="todo-checkbox"
        />
        <!-- :checked: Binds the checkbox state to todo.completed -->
        
        <!-- Todo text -->
        <span class="todo-text">{{ todo.text }}</span>
        
        <!-- Delete button -->
        <button
          @click="deleteTodo(todo.id)"
          class="delete-button"
          title="Delete"
        >
          ×
        </button>
      </li>
      
      <!-- Show message if no todos -->
      <li v-if="todos.length === 0" class="empty-message">
        No todos yet. Add one above!
        <!-- v-if: Conditionally renders element only if condition is true -->
      </li>
    </ul>

    <!-- Clear completed button (only show if there are completed todos) -->
    <div v-if="todos.some(t => t.completed)" class="clear-section">
      <button @click="clearCompleted" class="clear-button">
        Clear Completed
      </button>
    </div>
  </div>
</template>

<style scoped>
/* scoped: Styles only apply to this component */

.todo-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.title {
  color: white;
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2.5rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.add-todo {
  display: flex;
  gap: 10px;
  margin-bottom: 1.5rem;
}

.todo-input {
  flex: 1;
  padding: 12px 16px;
  font-size: 1rem;
  border: none;
  border-radius: 8px;
  outline: none;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.add-button {
  padding: 12px 24px;
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
}

.add-button:hover {
  background-color: #45a049;
}

.stats {
  color: white;
  text-align: center;
  margin-bottom: 1rem;
  font-size: 0.9rem;
  opacity: 0.9;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  background: white;
  padding: 16px;
  margin-bottom: 10px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s, opacity 0.2s;
}

.todo-item:hover {
  transform: translateX(5px);
}

.todo-item.completed {
  opacity: 0.6;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #888;
}

.todo-checkbox {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.todo-text {
  flex: 1;
  font-size: 1rem;
  color: #333;
}

.delete-button {
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  cursor: pointer;
  font-size: 20px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s;
}

.delete-button:hover {
  background-color: #da190b;
}

.empty-message {
  text-align: center;
  color: white;
  padding: 2rem;
  font-style: italic;
  opacity: 0.8;
}

.clear-section {
  margin-top: 1.5rem;
  text-align: center;
}

.clear-button {
  padding: 10px 20px;
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  border: 2px solid white;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s;
}

.clear-button:hover {
  background-color: white;
  color: #667eea;
}
</style>

