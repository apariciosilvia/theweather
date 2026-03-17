<template>
  <div class="container py-5">
    <h1 class="text-center mb-4">App del Tiempo</h1>

    <div class="card shadow-sm p-4 mx-auto" style="max-width: 500px;">
      <div class="mb-3">
        <label class="form-label">Ciudad</label>
        <input
          v-model="city"
          type="text"
          class="form-control"
          placeholder="Ej: Madrid"
          @keyup.enter="searchWeather"
        />
      </div>

      <button class="btn btn-primary w-100 mb-3" @click="searchWeather">
        Buscar
      </button>

      <div v-if="error" class="alert alert-danger">
        {{ error }}
      </div>

      <div v-if="weather" class="mt-3">
        <h3>{{ weather.city }}</h3>
        <p><strong>Temperatura:</strong> {{ weather.temperature }} °C</p>
        <p><strong>Descripción:</strong> {{ weather.description }}</p>
        <p><strong>Humedad:</strong> {{ weather.humidity }} %</p>
        <p><strong>Viento:</strong> {{ weather.windSpeed }} km/h</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface WeatherResponse {
  city: string
  temperature: number
  description: string
  humidity: number
  windSpeed: number
}

const city = ref('')
const weather = ref<WeatherResponse | null>(null)
const error = ref('')

const searchWeather = async () => {
  error.value = ''
  weather.value = null

  if (!city.value.trim()) {
    error.value = 'Debes introducir una ciudad'
    return
  }

  try {
    const response = await fetch(`http://localhost:8080/weather-backend/api/weather/current?city=${encodeURIComponent(city.value)}`)

    if (!response.ok) {
      const message = await response.text()
      throw new Error(message || 'Error al consultar el tiempo')
    }

    weather.value = await response.json()
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Error inesperado'
  }
}
</script>