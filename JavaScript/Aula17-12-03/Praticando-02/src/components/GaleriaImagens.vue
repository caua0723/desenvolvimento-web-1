<template>
  <div class="galeria">
    <ImagemComLegenda v-for="foto in fotos"
      :key="foto.src" :src="foto.src"
      :legenda="foto.legenda" />
  </div>
</template>

<script>
import ImagemComLegenda from './ImagemComLegenda.vue'

export default {
  name: 'GaleriaImagens',
  components: { ImagemComLegenda },
  data() {
    return {
      fotos: [
        { src: '/img/cachorro.png', legenda: 'Cachorro' },
        { src: '/img/capivara.webp', legenda: 'Capivara' },
        { src: '/img/chinchila.jpg', legenda: 'Chinchila' },
        { src: '/img/gato.avif', legenda: 'Gato' }
      ]
    }
  }
}
</script>

<style scoped>
div {
  background-color: lightgray;
  padding: 10px;
}
.galeria {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
}
</style>
