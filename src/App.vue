<template>
  <div style="text-align: center; padding: 50px;">
    <h1>Calculadora</h1>
    <input v-model.number="n1" placeholder="Número 1">
    <select v-model="op">
      <option>+</option>
      <option>-</option>
      <option>*</option>
      <option>/</option>
    </select>
    <input v-model.number="n2" placeholder="Número 2">
    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return {
      n1: 0,
      n2: 0,
      op: '+'
    }
  },
  computed: {
    resultado() {
      if (this.op === '+') return this.n1 + this.n2
      if (this.op === '-') return this.n1 - this.n2
      if (this.op === '*') return this.n1 * this.n2
      if (this.op === '/') return this.n2 === 0 ? 'Erro' : this.n1 / this.n2
      return 0
    }
  }
}
</script>

<style>
body {
  background: linear-gradient(135deg, #ff98ff, #764ba2);
  font-family: Arial;
}
input, select {
  padding: 10px;
  margin: 10px;
  font-size: 18px;
}
</style>