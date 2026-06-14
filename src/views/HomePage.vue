<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cryptocurrency List</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <!-- Pull To Refresh -->
      <ion-refresher slot="fixed" @ionRefresh="refreshData">
        <ion-refresher-content />
      </ion-refresher>

      <!-- Search -->
      <ion-searchbar
        v-model="search"
        placeholder="Search cryptocurrency..."
        @ionInput="filterCoins"
      />

      <!-- Refresh -->
      <div class="toolbar-action">
        <ion-button fill="outline" size="small" @click="refreshButton">
          <ion-icon slot="start" :icon="refreshOutline" />
          Refresh
        </ion-button>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="loading-container">
        <ion-spinner name="crescent" />
      </div>

      <!-- Card List -->
      <div v-else>
        <ion-card
          v-for="coin in filteredCoins"
          :key="coin.id"
          class="coin-card"
        >
          <ion-card-header>
            <ion-card-subtitle> Rank #{{ coin.rank }} </ion-card-subtitle>

            <ion-card-title>
              {{ coin.name }}
            </ion-card-title>
          </ion-card-header>

          <ion-card-content>
            <div class="info-row">
              <strong>Symbol</strong>
              <span>{{ coin.symbol }}</span>
            </div>

            <div class="info-row">
              <strong>Price USD</strong>
              <span> ${{ formatPrice(coin.price_usd) }} </span>
            </div>
          </ion-card-content>
        </ion-card>
      </div>

      <!-- Pagination -->
      <div class="pagination">
        <ion-button fill="clear" @click="prevPage" :disabled="page === 1">
          <ion-icon :icon="chevronBackOutline" />
        </ion-button>

        <div class="page-control">
          <!-- <span class="page-label"> Page </span> -->

          <ion-input
            v-model="page"
            type="number"
            min="1"
            placeholder="#"
            class="page-input"
            @ionChange="goToPage"
          />

          <!-- <ion-button size="small" @click="goToPage"> Go </ion-button> -->
        </div>

        <ion-button fill="clear" @click="nextPage">
          <ion-icon :icon="chevronForwardOutline" />
        </ion-button>
      </div>
    </ion-content>
  </ion-page>
</template>

<script>
import axios from "axios";
import api from "@/services/api.js";

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonButton,
  IonSpinner,
  IonSearchbar,
  IonInput,
  IonIcon,
  IonRefresher,
  IonRefresherContent,
} from "@ionic/vue";

import {
  chevronBackOutline,
  chevronForwardOutline,
  refreshOutline,
} from "ionicons/icons";

export default {
  name: "HomePage",

  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonCard,
    IonCardHeader,
    IonCardTitle,
    IonCardSubtitle,
    IonCardContent,
    IonButton,
    IonSpinner,
    IonSearchbar,
    IonInput,
    IonIcon,
    IonRefresher,
    IonRefresherContent,
  },

  data() {
    return {
      coins: [],
      filteredCoins: [],

      page: 1,
      limit: 10,

      search: "",
      loading: false,

      chevronBackOutline,
      chevronForwardOutline,
      refreshOutline,
    };
  },

  methods: {
    async getCoins() {
      this.loading = true;

      try {
        const start = (this.page - 1) * this.limit;

        const response = await api(
          `tickers/?start=${start}&limit=${this.limit}`,
        );

        this.coins = response.data.data;
        this.filteredCoins = [...this.coins];
      } catch (error) {
        console.error("Error:", error);
      } finally {
        this.loading = false;
      }
    },

    filterCoins() {
      const keyword = this.search.toLowerCase();

      this.filteredCoins = this.coins.filter(
        (coin) =>
          coin.name.toLowerCase().includes(keyword) ||
          coin.symbol.toLowerCase().includes(keyword),
      );
    },

    nextPage() {
      this.page++;
      this.getCoins();
      console.log("nextPage");
      this.scrollTop();
    },

    prevPage() {
      if (this.page > 1) {
        this.page--;
        this.getCoins();
        console.log("prevPage");
        this.scrollTop();
      }
    },

    goToPage() {
      if (this.page > 0) {
        this.getCoins();
        console.log("goToPage");
        this.scrollTop();
      }
    },

    async refreshButton() {
      await this.getCoins();
      console.log("refreshButton");
    },

    async refreshData(event) {
      await this.getCoins();
      console.log("refreshData");
      event.target.complete();
    },

    scrollTop() {
      window.scrollTo({
        top: 0,
        behavior: "smooth",
      });
    },

    formatPrice(price) {
      return Number(price).toLocaleString("en-US", {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2,
      });
    },
  },

  mounted() {
    this.getCoins();
    console.log("mounted");
  },
};
</script>

<style scoped>
.loading-container {
  display: flex;
  justify-content: center;
  margin-top: 50px;
}

.toolbar-action {
  display: flex;
  justify-content: center;
  padding: 8px 12px;
}

.coin-card {
  margin: 12px;
  border-radius: 16px;
  transition: 0.2s ease-in-out;
}

.coin-card:hover {
  transform: translateY(-2px);
}

.info-row {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 6px;
  padding: 20px;
}

.page-control {
  display: flex;
  align-items: center;
  gap: 8px;
}

.page-label {
  font-weight: 600;
  min-width: 65px;
  text-align: center;
}

.page-input {
  width: 70px;
  text-align: center;

  border: 1px solid #d6d6d6;
  border-radius: 10px;

  --padding-start: 8px;
  --padding-end: 8px;
}

ion-button[fill="clear"] {
  --padding-start: 0;
  --padding-end: 0;
}
</style>
