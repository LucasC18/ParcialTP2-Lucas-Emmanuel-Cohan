<template>
    <h2 class="fw-bold mb-3">Conversor de Temperatura</h2>

    <label for="temperaturaC" class="form-label">Ingrese Temperatura °C</label>
    <input
      id="TemperaturaC"
      type="number"
      class="form-control w-50"
      v-model.number="celsius"
    />
    <hr>
    <!--Azul-->
    <div v-if="celsius <= 0" class="text-primary">
      <p>Conv Temperatura °F: {{ fahrenheit }}</p>
      <p>Conv Temperatura °K: {{ kelvin }}</p>
    </div>
    <!--Magenta-->
    <div v-else-if="celsius > 0 && celsius < 15" style="color: magenta;">
      <p>Conv Temperatura °F: {{ fahrenheit }}</p>
      <p>Conv Temperatura °K: {{ kelvin }}</p>
    </div>
    <!--Rojo-->
    <div v-else class="text-danger">
      <p>Conv Temperatura °F: {{ fahrenheit }}</p>
      <p>Conv Temperatura °K: {{ kelvin }}</p>
    </div>
</template>

<script>
export default {
  name: "Conversor",

  data() {
    return {
      celsius: null
    };
  },

  computed: {
    fahrenheit() {
      let resultadoFahrenheit = 0;
      resultadoFahrenheit = (this.celsius * 9) / 5 + 32;
      return resultadoFahrenheit;
    },
    kelvin() {
      let resultadoKelvin = 0;
      resultadoKelvin = this.celsius + 273.15;
      return resultadoKelvin;
    }
  }
};
</script>

<style scoped>
p {
  font-size: 1rem;
}
</style>
