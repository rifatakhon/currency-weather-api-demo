<template>
  <div>
    <h2>Weather & Currency Info</h2>

    <div class="section">
      <input v-model="city" placeholder="Enter city" />
      <button @click="getWeather">Get Weather</button>

      <div v-if="weather">
        <p>🌡 Temperature: {{ weather.main.temp }}°C</p>
        <p>☁ Condition: {{ weather.weather[0].description }}</p>
      </div>
      <p v-if="weatherError" class="error">{{ weatherError }}</p>
    </div>

    <div class="section">
      <button @click="getCurrency">Get USD → EUR Rate</button>

      <div v-if="currency">
        <p>💱 USD → EUR: {{ currency }} EUR</p>
      </div>
      <p v-if="currencyError" class="error">{{ currencyError }}</p>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      city: "",
      weather: null,
      weatherError: null,
      currency: null,
      currencyError: null,
    };
  },
  methods: {
    async getWeather() {
      if (!this.city) {
        this.weatherError = "Please enter a city name";
        this.weather = null;
        return;
      }

      try {
        this.weatherError = null;
        const apiKey = "22730bebf8b8a1482c44c4327a121494"; // Your key
        const res = await axios.get(
          `https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=${apiKey}`
        );
        this.weather = res.data;
      } catch (err) {
        this.weatherError = "City not found or API error";
        this.weather = null;
      }
    },

    async getCurrency() {
    try {
        this.currencyError = null;
        const res = await axios.get(
        `https://open.er-api.com/v6/latest/USD`
        );
        if(res.data.success === false){
        this.currencyError = res.data.error.info;
        this.currency = null;
        } else {
        this.currency = res.data.rates.EUR.toFixed(2);
        }
    } catch (err) {
        this.currencyError = "Error fetching currency data";
        this.currency = null;
    }
    },
  },
};
</script>
