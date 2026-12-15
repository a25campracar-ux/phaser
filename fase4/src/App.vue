<script setup>
import { ref, watch, onUnmounted } from 'vue';
import PhaserCanvas from './components/PhaserCanvas.vue';

const zonaActiva = ref(null);
const segundos = ref(0);
let temporizador = null;

// Fase 4: referencia al puente y estado del modal
const refCanvas = ref(null);
const modalAbierto = ref(false);

function abrirModal() {
  modalAbierto.value = true;
  refCanvas.value?.bloquearControles(true);  // para el teclado de Phaser
}

function cerrarModal() {
  modalAbierto.value = false;
  refCanvas.value?.bloquearControles(false); // vuelve a activar el teclado
}

// Cada vez que se entra o sale de una sala, se reinicia el contador
watch(() => zonaActiva.value?.nombre, (nombre) => {
  clearInterval(temporizador);
  segundos.value = 0;
  if (nombre) temporizador = setInterval(() => { segundos.value++; }, 1000);
});

onUnmounted(() => clearInterval(temporizador));
</script>

<template>
  <main style="display: flex; gap: 20px; padding: 20px; font-family: sans-serif;">
    <PhaserCanvas ref="refCanvas" @cambio-zona="zonaActiva = $event" />

    <aside style="width: 280px; background: #1e293b; color: white; padding: 18px; border-radius: 12px;">
      <h3>Estado de proximidad</h3>
      <div v-if="zonaActiva" style="background: #065f46; border: 2px solid #10b981; padding: 14px; border-radius: 8px;">
        <strong>Dentro de: {{ zonaActiva.nombre }}</strong>
        <p style="margin: 6px 0 0; font-size: 13px;">Tiempo en la sala: {{ segundos }} s</p>
      </div>
      <div v-else style="background: #334155; padding: 14px; border-radius: 8px;">
        <strong>Pasillo / Zona común</strong>
        <p style="margin: 6px 0 0; font-size: 13px; color: #cbd5e1;">Sin audio ni vídeo</p>
      </div>

      <!-- Fase 4: monitor pequeño, aparece si la sala tiene streamUrl -->
      <div v-if="zonaActiva?.streamUrl" class="monitor-mini" @click="abrirModal">
        <div class="monitor-cabecera">
          <span>{{ zonaActiva.tituloMonitor }}</span>
          <span>Ampliar</span>
        </div>
        <!-- Aquí irá SimplePeer: :srcObject="remoteStream" -->
        <video :src="zonaActiva.streamUrl" :muted="modalAbierto" autoplay loop playsinline></video>
      </div>

      <p style="margin-top: 16px; font-size: 12px; color: #94a3b8;">Controles: WASD o flechas para moverte. Shift para correr.</p>
    </aside>

    <!-- Fase 4: modal grande (se cierra con el botón o clicando fuera) -->
    <div v-if="modalAbierto && zonaActiva" class="modal-fondo" @click.self="cerrarModal">
      <div class="modal-caja">
        <div class="modal-cabecera">
          <h3>{{ zonaActiva.tituloMonitor }} · Vista ampliada</h3>
          <button class="boton-cerrar" @click="cerrarModal">Cerrar [X]</button>
        </div>
        <video :src="zonaActiva.streamUrl" autoplay controls loop class="video-grande"></video>
      </div>
    </div>
  </main>
</template>

<style scoped>
.monitor-mini { margin-top: 16px; border: 2px solid #10b981; border-radius: 10px; overflow: hidden; cursor: pointer; }
.monitor-mini:hover { border-color: #34d399; }
.monitor-cabecera { display: flex; justify-content: space-between; padding: 8px 12px; background: #064e3b; font-size: 13px; font-weight: bold; }
.monitor-mini video { width: 100%; display: block; }

.modal-fondo { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.85); display: flex; align-items: center; justify-content: center; z-index: 50; }
.modal-caja { background: #1e293b; color: white; border: 2px solid #38bdf8; border-radius: 14px; width: 90%; max-width: 820px; overflow: hidden; }
.modal-cabecera { display: flex; justify-content: space-between; align-items: center; padding: 14px 20px; background: #0f172a; }
.boton-cerrar { background: #ef4444; color: white; border: none; padding: 6px 14px; border-radius: 6px; font-weight: bold; cursor: pointer; }
.video-grande { width: 100%; max-height: 70vh; display: block; background: black; }
</style>
