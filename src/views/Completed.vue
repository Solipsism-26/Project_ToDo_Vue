<template>
  <div class="completed-dashboard">
    <div class="stats-container">
      <div class="stat-card" style="border-left-color: #4caf50;">
        <div class="stat-label">Completed Tasks</div>
        <div class="stat-number" style="color: #4caf50;">{{ completedTodos.length }}</div>
      </div>
      <div class="stat-card" style="border-left-color: #667eea;">
        <div class="stat-label">Success Rate</div>
        <div class="stat-number" style="color: #667eea;">
          {{ totalTodos > 0 ? Math.round((completedTodos.length / totalTodos) * 100) : 0 }}%
        </div>
      </div>
    </div>

    <div class="dashboard-card">
      <h2 class="section-title">✅ Completed Tasks</h2>
      <div v-if="completedTodos.length === 0" class="empty-state">
        <div class="empty-state-icon">📭</div>
        <div class="empty-state-text">No completed tasks yet</div>
        <div style="font-size: 0.9rem; color: #ccc;">Start completing tasks to see them here</div>
      </div>
      <ul v-else class="todo-list">
        <li 
          v-for="completedTodo in completedTodos" 
          :key="completedTodo.id" 
          class="todo-item completed"
        >
          <span class="todo-text">{{ completedTodo.text }}</span>
          <div class="todo-actions">
            <button 
              @click="updateTodo({ ...completedTodo, isCompleted: false})" 
              class="todo-btn complete"
              title="Mark as pending"
            >
              ↩️
            </button>
            <button 
              @click="destroyTodo(completedTodo.id)"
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
import { mapState, mapActions } from 'pinia';
import { useTodos } from '@/stores/todos';

export default {
  computed: {
    ...mapState(useTodos, [
      'completedTodos',
      'pendingTodos',
      'todos'
    ]),
    totalTodos() {
      return this.todos.length;
    }
  },
  methods: {
    ...mapActions(useTodos, [
      'updateTodo',
      'destroyTodo'
    ])
  }
}
</script>

<style scoped>
.completed-dashboard {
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