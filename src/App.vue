<script >
</script>

<template>
  <header><h2>Parcial PNT2 - Lucas Emmanuel Cohan</h2></header>

<main>
  <Conversor />
  <Respuestas />
</main>
</template>

<script>

import Conversor from './components/Conversor.vue';
import Respuestas from './components/Respuestas.vue';

export default {
  name: 'App',
  components: {
    Conversor,
    Respuestas,
  },
}
</script>


<style scoped>
</style>
