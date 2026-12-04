<template>
  <div class="contador">
    <p>Contador de cliques: <b>{{ count }}</b></p>
    <button @click="somar">Somar</button>
    <button @click="subtrair">Subtrair</button>
  </div>
</template>

<script>
export default {
  name: 'ContadorCliques',
  data() {
    return { count: 0 }
  },
  methods: {
    somar() { this.count++ },
    subtrair() { this.count-- }
  }
}
</script>

<style scoped>
.contador {
  color: #2c3e50;
  margin: 10px 0;
  padding: 10px;
  border: 1px solid #42b883;
  border-radius: 8px;
  background-color: #e8f5ee;
}
</style>
