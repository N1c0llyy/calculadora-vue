<template>
  <header class="header">
    <h1>🧮 Calculadora Aritmética</h1>
    <p>Vue.js - Cálculo automático</p>
  </header>
</template>

<script>
export default {
  name: 'HeaderComponent'
}
</script>

<style scoped>
.header {
  background: rgba(0, 0, 0, 0.3);
  color: white;
  text-align: center;
  padding: 30px;
}

.header h1 {
  font-size: 2rem;
  margin-bottom: 10px;
}

.header p {
  font-size: 1rem;
  opacity: 0.9;
}
</style>