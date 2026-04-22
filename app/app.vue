<template>
  <div class="pagina">
    <h1 class="titulo"> Semáforo Automático</h1>
    <Semaforo />
  </div>
</template>

<script setup>
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: #010101;
  font-family: 'Segoe UI', sans-serif;
  color: #fff;
}

.pagina {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 60px;
}

.titulo {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 8px;
  letter-spacing: 1px;
  color: #eee;
}
</style>
