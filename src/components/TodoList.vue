<script setup>
// Step 1: Import Vue's reactivity functions
import { ref, computed } from 'vue'

// Step 2: Define reactive data using ref()
// ref() makes data reactive - when it changes, Vue automatically updates the UI
const newTodo = ref('') // Stores the text input for new todos
const todos = ref([])   // Array to store all todos
const searchQuery = ref('') // Stores the search input text

// Step 3: Computed properties - automatically recalculate when dependencies change
// This counts how many todos are not completed
const remainingCount = computed(() => {
  return todos.value.filter(todo => !todo.completed).length
})

// Filtered todos based on search query
// This computed property automatically filters todos when searchQuery or todos change
const filteredTodos = computed(() => {
  // If search is empty, return all todos
  if (!searchQuery.value.trim()) {
    return todos.value
  }
  
  // Filter todos that match the search query (case-insensitive)
  const query = searchQuery.value.toLowerCase().trim()
  return todos.value.filter(todo => 
    todo.text.toLowerCase().includes(query)
  )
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
    
    <!-- Search input for filtering todos -->
    <div class="search-section">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="🔍 Search todos..."
        class="search-input"
      />
      <!-- v-model: Two-way binding - automatically filters todos as you type -->
      <!-- The filteredTodos computed property will automatically update -->
    </div>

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

    <!-- Display remaining count and search results count -->
    <div class="stats">
      <p v-if="searchQuery.trim()">
        Found {{ filteredTodos.length }} {{ filteredTodos.length === 1 ? 'result' : 'results' }}
        <span v-if="filteredTodos.length !== todos.length">
          ({{ remainingCount }} {{ remainingCount === 1 ? 'item' : 'items' }} remaining total)
        </span>
      </p>
      <p v-else>
        {{ remainingCount }} {{ remainingCount === 1 ? 'item' : 'items' }} remaining
      </p>
      <!-- {{ }}: Interpolation - displays the value of remainingCount -->
      <!-- Vue automatically updates this when remainingCount changes -->
      <!-- v-if/v-else: Conditional rendering based on whether user is searching -->
    </div>

    <!-- List of todos -->
    <ul class="todo-list">
      <!-- v-for: Loop through filteredTodos (computed property) instead of todos -->
      <!-- This automatically updates when searchQuery changes -->
      <!-- :key: Helps Vue track each item efficiently (required for lists) -->
      <li
        v-for="todo in filteredTodos"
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
      
      <!-- Show message if no todos exist at all -->
      <li v-if="todos.length === 0" class="empty-message">
        No todos yet. Add one above!
        <!-- v-if: Conditionally renders element only if condition is true -->
      </li>
      
      <!-- Show message if search found no results -->
      <li v-else-if="searchQuery.trim() && filteredTodos.length === 0" class="empty-message">
        No todos found matching "{{ searchQuery }}"
        <!-- v-else-if: Shows this when search is active but no results found -->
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
/* Modern CSS with glassmorphism, smooth animations, and contemporary design */

.todo-container {
  max-width: 680px;
  margin: 0 auto;
  padding: 3rem 2.5rem;
  background: rgba(30, 41, 59, 0.8);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 32px;
  box-shadow: 
    0 20px 60px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(245, 237, 220, 0.1) inset;
  border: 1px solid rgba(245, 237, 220, 0.15);
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.todo-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, 
    #d4a574 0%, 
    #f5eddc 50%, 
    #d4a574 100%);
  background-size: 200% 100%;
  animation: gradientShift 3s ease infinite;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.title {
  color: #f1f5f9;
  text-align: center;
  margin-bottom: 2.5rem;
  font-size: 2.75rem;
  font-weight: 900;
  letter-spacing: -0.03em;
  font-family: 'Inter', sans-serif;
  background: linear-gradient(135deg, #f5eddc 0%, #d4a574 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-top: 0.5rem;
}

.search-section {
  margin-bottom: 1.5rem;
  position: relative;
}

.search-input {
  width: 100%;
  padding: 16px 20px;
  font-size: 1rem;
  font-family: 'Inter', sans-serif;
  border: 2px solid rgba(245, 237, 220, 0.2);
  border-radius: 16px;
  outline: none;
  background: rgba(15, 23, 42, 0.6);
  color: #f1f5f9;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  font-weight: 500;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.search-input::placeholder {
  color: rgba(148, 163, 184, 0.5);
}

.search-input:focus {
  border-color: #d4a574;
  background: rgba(30, 41, 59, 0.8);
  box-shadow: 
    0 4px 16px rgba(212, 165, 116, 0.15),
    0 0 0 4px rgba(245, 237, 220, 0.1);
  transform: translateY(-1px);
}

.add-todo {
  display: flex;
  gap: 12px;
  margin-bottom: 2rem;
}

.todo-input {
  flex: 1;
  padding: 16px 20px;
  font-size: 1rem;
  font-family: 'Inter', sans-serif;
  border: 2px solid rgba(245, 237, 220, 0.2);
  border-radius: 16px;
  outline: none;
  background: rgba(15, 23, 42, 0.6);
  color: #f1f5f9;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  font-weight: 500;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.todo-input::placeholder {
  color: rgba(148, 163, 184, 0.5);
}

.todo-input:focus {
  border-color: #d4a574;
  background: rgba(30, 41, 59, 0.8);
  box-shadow: 
    0 4px 16px rgba(212, 165, 116, 0.15),
    0 0 0 4px rgba(245, 237, 220, 0.1);
  transform: translateY(-1px);
}

.add-button {
  padding: 16px 32px;
  background: linear-gradient(135deg, #d4a574 0%, #f5eddc 100%);
  color: #0f172a;
  border: none;
  border-radius: 16px;
  cursor: pointer;
  font-weight: 700;
  font-size: 1rem;
  font-family: 'Inter', sans-serif;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 
    0 4px 16px rgba(212, 165, 116, 0.3),
    0 2px 8px rgba(245, 237, 220, 0.2);
  position: relative;
  overflow: hidden;
}

.add-button::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transform: translate(-50%, -50%);
  transition: width 0.6s, height 0.6s;
}

.add-button:hover::before {
  width: 300px;
  height: 300px;
}

.add-button:hover {
  transform: translateY(-2px);
  box-shadow: 
    0 8px 24px rgba(212, 165, 116, 0.4),
    0 4px 12px rgba(245, 237, 220, 0.3);
}

.add-button:active {
  transform: translateY(0);
}

.stats {
  text-align: center;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
  font-weight: 600;
  font-family: 'Inter', sans-serif;
  color: rgba(212, 165, 116, 0.9);
  padding: 12px 16px;
  background: rgba(245, 237, 220, 0.08);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(245, 237, 220, 0.1);
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 16px;
  background: rgba(15, 23, 42, 0.6);
  backdrop-filter: blur(10px);
  padding: 20px;
  border-radius: 16px;
  border: 2px solid rgba(245, 237, 220, 0.12);
  box-shadow: 
    0 2px 8px rgba(0, 0, 0, 0.3),
    0 1px 2px rgba(0, 0, 0, 0.2);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.todo-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 4px;
  background: linear-gradient(180deg, #d4a574 0%, #f5eddc 100%);
  transform: scaleY(0);
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.todo-item:hover {
  transform: translateX(4px) translateY(-2px);
  border-color: rgba(245, 237, 220, 0.25);
  box-shadow: 
    0 8px 24px rgba(0, 0, 0, 0.4),
    0 4px 12px rgba(212, 165, 116, 0.1);
  background: rgba(30, 41, 59, 0.7);
}

.todo-item:hover::before {
  transform: scaleY(1);
}

.todo-item.completed {
  opacity: 0.6;
  background: rgba(15, 23, 42, 0.4);
}

.todo-item.completed::before {
  background: linear-gradient(180deg, #10b981 0%, #059669 100%);
  transform: scaleY(1);
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #64748b;
}

.todo-checkbox {
  width: 24px;
  height: 24px;
  cursor: pointer;
  accent-color: #d4a574;
  border-radius: 6px;
  transition: all 0.2s;
}

.todo-checkbox:hover {
  transform: scale(1.1);
}

.todo-text {
  flex: 1;
  font-size: 1.05rem;
  color: #f1f5f9;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  line-height: 1.5;
  transition: color 0.3s;
}

.delete-button {
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  color: white;
  border: none;
  border-radius: 12px;
  width: 36px;
  height: 36px;
  cursor: pointer;
  font-size: 22px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 2px 8px rgba(239, 68, 68, 0.3);
  opacity: 0.8;
}

.delete-button:hover {
  opacity: 1;
  transform: scale(1.1) rotate(90deg);
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.4);
}

.delete-button:active {
  transform: scale(0.95);
}

.empty-message {
  text-align: center;
  color: rgba(212, 165, 116, 0.7);
  padding: 3rem 2rem;
  font-style: italic;
  font-size: 1.1rem;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  background: rgba(245, 237, 220, 0.05);
  border-radius: 16px;
  border: 2px dashed rgba(245, 237, 220, 0.2);
}

.clear-section {
  margin-top: 2rem;
  text-align: center;
}

.clear-button {
  padding: 14px 28px;
  background: rgba(30, 41, 59, 0.6);
  color: #d4a574;
  border: 2px solid rgba(245, 237, 220, 0.2);
  border-radius: 16px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  font-family: 'Inter', sans-serif;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
}

.clear-button:hover {
  background: linear-gradient(135deg, #d4a574 0%, #f5eddc 100%);
  color: #0f172a;
  border-color: transparent;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(212, 165, 116, 0.3);
}

.clear-button:active {
  transform: translateY(0);
}

/* Responsive design */
@media (max-width: 640px) {
  .todo-container {
    padding: 2rem 1.5rem;
    border-radius: 24px;
    margin: 1rem;
  }

  .title {
    font-size: 2rem;
    margin-bottom: 2rem;
  }

  .add-todo {
    flex-direction: column;
  }

  .add-button {
    width: 100%;
  }
}

/* Smooth scrollbar */
.todo-list::-webkit-scrollbar {
  width: 8px;
}

.todo-list::-webkit-scrollbar-track {
  background: rgba(245, 237, 220, 0.05);
  border-radius: 10px;
}

.todo-list::-webkit-scrollbar-thumb {
  background: rgba(212, 165, 116, 0.3);
  border-radius: 10px;
}

.todo-list::-webkit-scrollbar-thumb:hover {
  background: rgba(212, 165, 116, 0.5);
}
</style>

