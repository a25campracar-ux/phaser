<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import Phaser from 'phaser';
import { OfficeScene } from '../game/OfficeScene';

const emit = defineEmits(['cambioZona']);
const contenedor = ref(null);
let game = null;

// Fase 4: App.vue llama a esta función y el puente se la pasa a la escena de Phaser
function bloquearControles(estado) {
  const escena = game?.scene.getScene('OfficeScene');
  if (escena) escena.bloquearControles(estado);
}

// Fase 4: hace visible la función para App.vue (a través de ref)
defineExpose({ bloquearControles });

onMounted(() => {
  game = new Phaser.Game({
    type: Phaser.AUTO,
    width: 640, height: 480,
    backgroundColor: '#0f172a',
    pixelArt: true,
    physics: { default: 'arcade', arcade: { gravity: { y: 0 } } },
    parent: contenedor.value,
    scene: [OfficeScene]
  });
  // { nombre, tituloMonitor, streamUrl } o null
  game.events.on('cambio-zona', (zona) => emit('cambioZona', zona));
});

onUnmounted(() => game?.destroy(true));
</script>

<template><div ref="contenedor"></div></template>
