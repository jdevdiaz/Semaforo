<template>
  <div class="wrap">
    <div class="caja">
      <div
        v-for="c in colores"
        :key="c.nombre"
        class="luz"
        :class="[c.clase, colorActivo === c.nombre ? 'activo' : 'apagado']"
      ></div>
    </div>

    <div class="panel">
      <p class="label">Color activo</p>
      <div class="color-nombre" :style="{ color: colorHex }">
        {{ colorActivo.toUpperCase() }}
      </div>
      <div class="barra-bg">
        <div
          class="barra-fill"
          :style="{ width: progreso + '%', background: colorHex }"
        ></div>
      </div>
      <p class="countdown">Cambia en {{ tiempoRestante }}s</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const DURACION = 15

const lista = [
  { nombre: 'rojo',     clase: 'luz-rojo',     hex: '#e63030' },
  { nombre: 'amarillo', clase: 'luz-amarillo',  hex: '#e6c130' },
  { nombre: 'verde',    clase: 'luz-verde',     hex: '#28b946' },
]

const colores = lista
const indice = ref(0)
const tiempoRestante = ref(DURACION)

const colorActivo = computed(() => lista[indice.value].nombre)
const colorHex    = computed(() => lista[indice.value].hex)
const progreso    = computed(() => ((DURACION - tiempoRestante.value) / DURACION) * 100)

let intervaloContador = null
let intervaloColor    = null

onMounted(() => {
  intervaloContador = setInterval(() => {
    tiempoRestante.value--
    if (tiempoRestante.value <= 0) tiempoRestante.value = DURACION
  }, 1000)

  intervaloColor = setInterval(() => {
    indice.value = (indice.value + 1) % lista.length
    tiempoRestante.value = DURACION
  }, DURACION * 1000)
})

onUnmounted(() => {
  clearInterval(intervaloContador)
  clearInterval(intervaloColor)
})
</script>

<style scoped>
.wrap {
  display: flex;
  align-items: center;
  gap: 48px;
  justify-content: center;
  padding: 40px 0;
}

.caja {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 18px;
  background: #1c1c1c;
  border-radius: 20px;
  padding: 28px 22px;
  border: 3px solid #2e2e2e;
}

.luz {
  width: 88px;
  height: 88px;
  border-radius: 50%;
  transition: opacity 0.5s;
}
.apagado { opacity: 0.13; }
.activo  { opacity: 1;    }

.luz-rojo     { background: #e63030; }
.luz-amarillo { background: #e6c130; }
.luz-verde    { background: #28b946; }

.panel {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 170px;
}

.label {
  font-size: 12px;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  margin: 0;
}

.color-nombre {
  font-size: 38px;
  font-weight: 500;
  letter-spacing: 1px;
  transition: color 0.5s;
}

.barra-bg {
  width: 100%;
  height: 6px;
  background: #333;
  border-radius: 3px;
  overflow: hidden;
}

.barra-fill {
  height: 100%;
  border-radius: 3px;
  transition: width 1s linear, background 0.5s;
}

.countdown {
  font-size: 13px;
  color: #777;
  margin: 0;
}
</style>
