<template>
  <div class="calculator">
    <div class="card">
      <div class="campo">
        <label>📊 Número 1</label>
        <input 
          type="number" 
          v-model="numeroA"
          @input="calcular"
          placeholder="Digite o primeiro número"
        >
      </div>

      <div class="campo">
        <label>⚙️ Operação</label>
        <select v-model="operacao" @change="calcular">
          <option value="+">➕ Soma (+)</option>
          <option value="-">➖ Subtração (-)</option>
          <option value="*">✖️ Multiplicação (*)</option>
          <option value="/">➗ Divisão (/)</option>
        </select>
      </div>

      <div class="campo">
        <label>📈 Número 2</label>
        <input 
          type="number" 
          v-model="numeroB"
          @input="calcular"
          placeholder="Digite o segundo número"
        >
      </div>

      <div class="resultado">
        <div class="resultado-label">🎯 RESULTADO</div>
        <div class="resultado-valor">
          {{ numeroA || 0 }} {{ operacao }} {{ numeroB || 0 }} = 
          <span class="resultado-numero">{{ resultado }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calculator',
  data() {
    return {
      numeroA: 0,
      numeroB: 0,
      operacao: '+',
      resultado: 0
    }
  },
  methods: {
    calcular() {
      const a = parseFloat(this.numeroA) || 0
      const b = parseFloat(this.numeroB) || 0
      
      switch(this.operacao) {
        case '+': this.resultado = a + b; break
        case '-': this.resultado = a - b; break
        case '*': this.resultado = a * b; break
        case '/': 
          this.resultado = b === 0 ? '❌ Erro: Divisão por zero!' : a / b
          break
      }
      
      if(typeof this.resultado === 'number') {
        this.resultado = Math.round(this.resultado * 10000) / 10000
      }
    }
  },
  mounted() {
    this.calcular()
  }
}
</script>

<style scoped>
.calculator {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
}

.card {
  background: white;
  border-radius: 20px;
  padding: 40px;
  max-width: 600px;
  width: 100%;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
}

.campo {
  margin-bottom: 25px;
}

label {
  display: block;
  margin-bottom: 10px;
  font-weight: bold;
  color: #333;
}

input, select {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
}

input:focus, select:focus {
  outline: none;
  border-color: #667eea;
}

.resultado {
  margin-top: 30px;
  padding: 25px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 15px;
  text-align: center;
}

.resultado-label {
  color: rgba(255,255,255,0.9);
  font-size: 0.9rem;
  text-transform: uppercase;
  margin-bottom: 10px;
}

.resultado-valor {
  color: white;
  font-size: 1.2rem;
  font-weight: bold;
}

.resultado-numero {
  font-size: 1.8rem;
  background: rgba(255,255,255,0.2);
  padding: 5px 15px;
  border-radius: 10px;
  display: inline-block;
  margin-top: 10px;
}
</style>