<template>
  <div
    style="max-width:800px;margin:40px auto;text-align:center;font-family:sans-serif;color:#f0f0f0;"
  >
    <h1 style="color:#4fc3f7;">Aplikasi Cuaca Jakarta</h1>
    <p style="color:#b0bec5;">Data prakiraan cuaca (Open-Meteo API)</p>

    <div style="margin:20px;">
      <button
        @click="loadFromAPI"
        style="padding:10px 18px;border:none;border-radius:6px;background:#4fc3f7;color:#fff;font-weight:bold;cursor:pointer;"
      >
        Ambil Data Cuaca
      </button>
    </div>

    <!-- Status -->
    <p v-if="loading" style="color:#90caf9;">Memuat data dari API...</p>
    <p v-if="error" style="color:#e57373;">{{ error }}</p>

    <!-- Kontainer tabel dengan scroll -->
    <div
      v-if="weatherData.length"
      style="margin-top:20px;max-height:650px;overflow-y:auto;border-radius:8px;border:1px solid #4fc3f7;background:#263238;"
    >
      <table
        style="width:100%;border-collapse:collapse;"
      >
        <thead style="position:sticky;top:0;background:#4fc3f7;color:#fff;">
          <tr>
            <th style="padding:15px;border:1px solid #37474f;">Waktu (GMT)</th>
            <th style="padding:15px;border:1px solid #37474f;">Suhu (°C)</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="(item, index) in weatherData"
            :key="index"
            style="background:#37474f;color:#fff;"
          >
            <td style="padding:8px;border:1px solid #455a64;">{{ item.time }}</td>
            <td style="padding:8px;border:1px solid #455a64;">{{ item.temp.toFixed(1) }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Pesan awal -->
    <p v-if="!loading && !weatherData.length && !error" style="color:#b0bec5;">
      Klik tombol di atas untuk menampilkan data cuaca Jakarta.
    </p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const weatherData = ref<{ time: string; temp: number }[]>([])
const loading = ref(false)
const error = ref('')

async function loadFromAPI() {
  loading.value = true
  error.value = ''
  weatherData.value = []

  try {
    const res = await fetch(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    )
    if (!res.ok) throw new Error('Gagal mengambil data dari API.')

    const data = await res.json()
    parseWeatherData(data)
  } catch (err) {
    error.value = 'Tidak dapat mengakses API Open-Meteo.'
    console.error(err)
  } finally {
    loading.value = false
  }
}

function parseWeatherData(data: any) {
  if (!data.hourly) {
    error.value = 'Format data tidak valid.'
    return
  }

  const times: string[] = data.hourly.time
  const temps: number[] = data.hourly.temperature_2m

  weatherData.value = times.map((t, i) => ({
    time: t.replace('T', ' '),
    temp: temps[i],
  }))
}
</script>

<style scoped>
body {
  background: #882121;
}
table tr:nth-child(even) {
  background: #2c3e50;
}
table tr:hover {
  background: #455a64;
}
</style>
