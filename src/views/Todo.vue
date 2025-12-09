<template>
  <div class="todo-dashboard">
    <div class="stats-container">
      <div class="stat-card">
        <div class="stat-label">Total Tasks</div>
        <div class="stat-number">{{ allTodos.length }}</div>
      </div>
      <div class="stat-card" style="border-left-color: #ff9800;">
        <div class="stat-label">Pending</div>
        <div class="stat-number" style="color: #ff9800;">{{ pendingTodos.length }}</div>
      </div>
      <div class="stat-card" style="border-left-color: #4caf50;">
        <div class="stat-label">Completed</div>
        <div class="stat-number" style="color: #4caf50;">{{ completedTodos.length }}</div>
      </div>
    </div>

    <div class="form-container">
      <h2 class="section-title">Add New Task</h2>
      <form @submit.prevent="storeTodo(todo)" class="form-group">
        <input 
          v-model="todo.text" 
          type="text" 
          name="text" 
          placeholder="What needs to be done?"
          autocomplete="off"
        />
        <button :disabled="!todo.text" type="submit">➕ Add Task</button>
      </form>
    </div>

    <div class="dashboard-card">
      <h2 class="section-title">Pending Tasks ⏳</h2>
      <div v-if="pendingTodos.length === 0" class="empty-state">
        <div class="empty-state-icon">🎉</div>
        <div class="empty-state-text">No pending tasks!</div>
        <div style="font-size: 0.9rem; color: #ccc;">All tasks are completed</div>
      </div>
      <ul v-else class="todo-list">
        <li 
          v-for="pendingTodo in pendingTodos" 
          :key="pendingTodo.id" 
          class="todo-item"
        >
          <span class="todo-text">{{ pendingTodo.text }}</span>
          <div class="todo-actions">
            <button 
              @click="updateTodo({ ...pendingTodo, isCompleted: true})" 
              class="todo-btn complete"
              title="Mark as completed"
            >
              ✅
            </button>
            <button 
              @click="destroyTodo(pendingTodo.id)"
              class="todo-btn delete"
              title="Delete task"
            >
              🗑️
            </button>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
import { mapActions, mapState } from 'pinia';
import { useTodos } from '@/stores/todos';

export default {
  data: () => ({
    todo: {
      id: null,
      text: null,
      isCompleted: false
    }
  }),
  computed: {
    ...mapState(useTodos, [
      'pendingTodos', 
      'completedTodos',
      'todos'
    ]),
    allTodos() {
      return this.todos;
    }
  },
  methods: {
    ...mapActions(useTodos, [
      'storeTodo', 
      'updateTodo',
      'destroyTodo'
    ]),
  }
}
</script>

<style scoped>
.todo-dashboard {
  animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>