<!-- src/views/AboutView.vue -->
<template>
  <div class="container py-4">
    <div class="row g-3">
      <div class="col-lg-8">
        <div class="card shadow-sm about-card">
          <div class="card-body">
            <h1 class="h3 fw-bold mb-3 heading">HawAI Nedir?</h1>
            <p class="mb-3 body">
              HawAI, sağlıkla ilgili konularda
              <strong>danışmanlık amaçlı</strong> bilgi sunan, modern bir sohbet
              uygulamasıdır. Tanı koymaz; acil durumlarda
              <strong>112</strong>'yi arayın.
            </p>

            <h2 class="h5 fw-semibold mt-4 subheading">Öne Çıkanlar</h2>
            <ul class="mb-3 body">
              <li>Yeşil/beyaz marka teması, sade ve profesyonel arayüz</li>
              <li>Hızlı ve erişilebilir mesajlaşma deneyimi</li>
              <li>Anonim kullanım ve veriye saygılı tasarım</li>
            </ul>

            <h2 class="h5 fw-semibold subheading">Teknik Yığın</h2>
            <ul class="mb-0 body">
              <li>Vue 3 + TypeScript + Vite</li>
              <li>Vue Router + (isteğe bağlı) Vuex</li>
              <li>Bootstrap 5 tabanlı stil + özel tema değişkenleri</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="col-lg-4">
        <div class="card shadow-sm about-card">
          <div class="card-body">
            <h3 class="h6 fw-bold mb-3 heading">Proje Bilgisi</h3>
            <ul class="list-unstyled mb-3 body">
              <li><strong>Sürüm:</strong> 0.1.0</li>
              <li><strong>Lisans:</strong> MIT</li>
            </ul>
            <router-link to="/" class="btn btn-success w-100"
              >Sohbete Dön</router-link
            >
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts"></script>

<style scoped>
/* Kartları temaya bağla (dark modda koyu, light'ta açık) */
.about-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 20px;
}

/* Tipografi: koyu/açık modda net */
.heading {
  color: var(--brand-600);
}
.subheading {
  color: var(--text-900);
}
.body,
p,
li,
h1,
h2,
h3,
h4,
h5,
h6 {
  color: var(--text-900);
}

/* Liste hizaları */
ul {
  padding-left: 1.2rem;
}
li {
  margin-bottom: 0.35rem;
}

/* İkincil metinler tema değişkenine eşlensin (gerekirse) */
.text-secondary {
  color: var(--text-600) !important;
}
</style>
