<template>
    <hr>
  <div class="container mt-4">
    <div class="card">
      <div class="card-header bg-primary text-white">
        <h4>Respuestas Multiple Choice</h4>
      </div>

      <div class="card-body">
        <p><strong>Pregunta 1/3:</strong> Respuesta Correcta <span class="text-success">"C" (@click)</span></p>
        <p><strong>Pregunta 2/3:</strong> Respuesta Correcta <span class="text-success">"C"(Los espacios adelante y atrás en una entrada de texto)</span> </p>
        <p><strong>Pregunta 3/3:</strong> Respuesta Correcta <span class="text-success">"A" (Definir el path y el componente activo para esa ruta)</span> </p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Respuestas', 

  // Registrar componentes hijos
  components: {
    // Ej: HijoComponente
  },

  // Propiedades que recibe el componente
  props: {
    // ejemplo: titulo: { type: String, default: '' }
  },

  // Estado local
  data() {
  },

  // Propiedades computadas
  computed: {
    // ejemplo: doble() { return this.contador * 2; }
  },

  // Observadores
  watch: {
    // ejemplo: contador(nuevo, viejo) { /* ... */ }
  },

  // Métodos
  methods: {
  },

  // Ciclo de vida
  created() {
    // Se ejecuta al crear la instancia
  },
  mounted() {
    // Se ejecuta cuando el componente se monta en el DOM
  },
  unmounted() {
    // Limpieza al desmontar
  }
};
</script>

<style scoped>
</style>