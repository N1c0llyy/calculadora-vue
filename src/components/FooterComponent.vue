<template>
  <footer class="footer">
    <p>© 2026 - Calculadora Aritmética com Vue.js</p>
    <p>Desenvolvido para EBAC</p>
  </footer>
</template>

<script>
export default {
  name: 'FooterComponent'
}
</script>

<style scoped>
.footer {
  background: rgba(0, 0, 0, 0.3);
  color: white;
  text-align: center;
  padding: 20px;
  font-size: 0.9rem;
}

.footer p {
  margin: 5px 0;
}
</style>