<template>
  <div class="container">
    <div class="semaforo">
      <Luz color="rojo" :active="active" />
      <Luz color="amarillo" :active="active" />
      <Luz color="verde" :active="active" />
    </div>

    <div class="info">
      <h2>Color actual:</h2>
      <transition name="fade" mode="out-in">
        <p :key="active">{{ active.toUpperCase() }}</p>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const colores = ['rojo', 'amarillo', 'verde']
const index = ref(0)
const active = ref('rojo')

onMounted(() => {
  setInterval(() => {
    index.value = (index.value + 1) % colores.length
    active.value = colores[index.value]
  }, 30000)
})
</script>

<style scoped>
.container {
  display: flex;
  align-items: center;
  gap: 40px;
  justify-content: center;
  height: 100vh;
  background: #f5f5f5;
}

.semaforo {
  width: 120px;
  background: #222;
  padding: 20px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.info {
  text-align: center;
  font-family: Arial;
}

.info p {
  font-size: 24px;
  font-weight: bold;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>


// pages/index.vue (Nuxt 3)
<template>
  <Semaforo />
</template>

<script setup>
// Nuxt auto-importa componentes si están en /components
</script>
