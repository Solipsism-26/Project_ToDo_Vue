<template>
  <header class="header">
    <div class="header-content">
      <h1>📋 Task Dashboard</h1>
      <nav>
        <RouterLink to="/" class="nav-link">📝 Tasks</RouterLink>
        <RouterLink to="/completed" class="nav-link">✅ Completed</RouterLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 15px;
  }
}
</style>