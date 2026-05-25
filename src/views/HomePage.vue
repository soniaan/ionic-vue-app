<template>

  <ion-page>

    <ion-content class="weather-bg">

      <div class="header-section">

        <h1>Hai, Jakarta!</h1>
        <p>Perkiraan Cuaca Hari Ini</p>

      </div>

      <div class="weather-container">

        <ion-card
          class="weather-card"
          v-for="(item, index) in weatherData"
          :key="index"
        >

          <ion-card-content>

            <div class="date">
              {{ formatDate(item.time) }}
            </div>

            <div class="time">
              {{ formatHour(item.time) }}
            </div>

            <div class="icon">
              🌤️
            </div>

            <div class="temp">
              {{ item.temperature_2m }}°C
            </div>

          </ion-card-content>

        </ion-card>

      </div>

    </ion-content>

  </ion-page>

</template>

<script setup>

import { ref, onMounted } from 'vue'

const weatherData = ref([])

const fetchWeather = async () => {

  const response = await fetch(
    'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
  )

  const data = await response.json()

  for (let i = 0; i < 10; i++) {

    weatherData.value.push({

      time: data.hourly.time[i],

      temperature_2m: data.hourly.temperature_2m[i]

    })

  }

}

onMounted(() => {

  fetchWeather()

})
const formatDate = (time) => {

  const date = new Date(time)

  return date.toLocaleDateString('id-ID', {

    day: 'numeric',
    month: 'short'

  })

}

const formatHour = (time) => {

  const date = new Date(time)

  return date.toLocaleTimeString('id-ID', {

    hour: '2-digit',
    minute: '2-digit'

  }) + ' WIB'

}

</script>

<style scoped>

.weather-bg {

  --background: #ffffff;

  font-family: 'Trebuchet MS', sans-serif;

  min-height: 100vh;
}

.header-section {

  padding: 40px 20px 20px;

  color: #222;
}

.header-section h1 {

  font-size: 42px;

  font-weight: 700;

  margin-bottom: 5px;

  letter-spacing: 1px;
}

.header-section p {

  font-size: 16px;

  color: #777;
}

.weather-container {

  display: grid;

  grid-template-columns: repeat(2, 1fr);

  gap: 14px;

  padding: 15px;
}

.weather-card {

  margin: 0;

  border-radius: 28px;

  background: white;

  box-shadow:
    0 6px 18px rgba(0,0,0,0.10);

  overflow: hidden;

  animation: fadeUp 0.5s ease;

  transition: 0.3s;
}

.weather-card:hover {

  transform: translateY(-5px);

  box-shadow:
    0 10px 22px rgba(0,0,0,0.14);
}

ion-card-content {

  display: flex;

  flex-direction: column;

  align-items: center;

  text-align: center;

  padding: 22px 10px;
}

.date {

  color: #888;

  font-size: 12px;

  margin-bottom: 6px;
}

.time {

  color: #222;

  font-size: 18px;

  font-weight: 700;

  margin-bottom: 12px;
}

.icon {

  font-size: 40px;

  margin-bottom: 10px;
}

.label {

  color: #666;

  font-size: 14px;

  margin-bottom: 12px;
}

.temp {

  color: #333;

  font-size: 30px;

  font-weight: 700;
}

@keyframes fadeUp {

  from {

    opacity: 0;

    transform: translateY(20px);
  }

  to {

    opacity: 1;

    transform: translateY(0);
  }

}

</style>