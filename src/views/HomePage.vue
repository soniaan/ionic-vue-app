<template>
  <ion-page>
    <ion-content class="ion-padding">

      <!-- Tombol Refresh -->
      <div class="btn-area">
        <ion-button
          fill="outline"
          class="refresh-btn"
          @click="loadData"
        >
          <ion-icon
            :icon="refreshOutline"
            slot="start"
          ></ion-icon>
          Refresh
        </ion-button>
      </div>

      <!-- List Crypto -->
      <div
        v-for="crypto in cryptos"
        :key="crypto.id"
        class="crypto-card"
      >
        <div class="col-rank">
          <small>Rank</small>
          <h1>{{ crypto.rank }}</h1>
        </div>

        <div class="col-name">
          <small>{{ crypto.name }}</small>
          <h2>{{ crypto.symbol }}</h2>
        </div>

        <div class="col-price">
          <small>USD</small>
          <h2>${{ crypto.price_usd }}</h2>
        </div>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonContent,
  IonButton,
  IonIcon
} from '@ionic/vue';

import { ref, onMounted } from 'vue';
import axios from 'axios';
import { refreshOutline } from 'ionicons/icons';

const cryptos = ref<any[]>([]);

const loadData = async () => {
  try {
    const response = await axios.get(
      'https://api.coinlore.net/api/tickers/'
    );

    cryptos.value = response.data.data.slice(0, 20);
  } catch (error) {
    console.error('Error mengambil data:', error);
  }
};

onMounted(() => {
  loadData();
});
</script>

<style scoped>

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

ion-content{
  --background:#f4f5f8;
  font-family:'Inter', sans-serif;
}

/* Tombol Refresh */
.btn-area{
  display:flex;
  justify-content:center;
  margin:20px 0;
}

.refresh-btn{
  --background: transparent;

  --background-hover: #eaf2ff;
  --background-focused: #dce8ff;
  --background-activated: #3880ff;

  --color: #444;
  --color-hover: #3880ff;
  --color-focused: #3880ff;
  --color-activated: #ffffff;

  --border-color: #d4d4d4;
  --border-width: 1.5px;
  --border-style: solid;

  --border-radius: 9999px;

  min-height: 45px;

  font-size: 15px;
  font-weight: 600;

  padding-left: 18px;
  padding-right: 18px;

  box-shadow: none;
}

.refresh-btn:hover{
  transform: translateY(-2px);
}

/* Card */
.crypto-card{
  background:#f5ebc8;

  border:1px solid #dbc46b;

  border-radius:30px;

  padding:18px 20px;

  margin-bottom:14px;

  display:flex;

  justify-content:space-between;

  align-items:center;

  box-shadow:
    0 3px 10px rgba(0,0,0,.06);

  transition:all .3s ease;
}

.crypto-card:hover{
  transform:translateY(-2px);
}

/* Kolom */
.col-rank,
.col-name,
.col-price{
  flex:1;
}

.col-name{
  padding-left:12px;
}

/* Label */
small{
  font-size:13px;
  color:#666;
  font-weight:500;
}

/* Rank */
.col-rank h1{
  margin:4px 0 0;

  font-size:32px;
  font-weight:800;

  color:#111;
}

/* Symbol */
.col-name h2{
  margin:4px 0 0;

  font-size:28px;
  font-weight:800;

  letter-spacing:-1px;

  color:#111;
}

/* Price */
.col-price h2{
  margin:4px 0 0;

  font-size:22px;
  font-weight:700;

  color:#111;
}

</style>