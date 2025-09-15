<!--
  App.vue
  - Uygulama kabuğu: yapışkan, cam görünüm navbar + tema anahtarı + sağlık durumu + içerik + alt bilgi.
  - Dış bağımlılık: Bootstrap'in JS bileşenleri (Toast/Collapse) global window.bootstrap üstünden kullanılıyor.
  - Tema: data-theme="light|dark" html kökünde; seçim localStorage'da saklanır.
-->
<template>
  <div class="app-shell">
    <!-- NAVBAR -->
    <nav class="navbar navbar-expand-lg nav-glass">
      <div class="container-fluid nav-inner">
        <!-- Marka (sol) -->
        <router-link class="navbar-brand brand" to="/" aria-label="HawAI Home">
          <span class="logo">Haw<span class="accent">AI</span></span>
        </router-link>

        <!-- Mobil menü toggler (Bootstrap collapse) -->
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarsExampleDefault"
          aria-controls="navbarsExampleDefault"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <!-- Çöken menü: linkler + sağ yardımcı alan -->
        <div
          class="collapse navbar-collapse"
          id="navbarsExampleDefault"
          ref="collapseEl"
        >
          <!-- Navigasyon bağlantıları -->
          <ul class="navbar-nav ms-auto me-3 mb-2 mb-lg-0 links">
            <li class="nav-item">
              <router-link class="nav-link" to="/">Home</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/about">About</router-link>
            </li>
          </ul>

          <!-- Sağ kısım: tema düğmesi + sağlık durumu + beta rozeti -->
          <div class="d-flex align-items-center gap-2 right">
            <!-- Tema anahtarı (light/dark). Erişilebilirlik için aria-label değişiyor. -->
            <button
              class="theme-toggle"
              @click="toggleTheme"
              :aria-label="
                theme === 'dark' ? 'Açık temaya geç' : 'Koyu temaya geç'
              "
            >
              <!-- Iconlar: inline SVG (harici pakete bağımlı değil) -->
              <svg
                v-if="theme === 'dark'"
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                aria-hidden="true"
              >
                <!-- Güneş simgesi -->
                <circle
                  cx="12"
                  cy="12"
                  r="5"
                  stroke="currentColor"
                  stroke-width="2"
                />
                <path
                  d="M12 1v3M12 20v3M4.22 4.22l2.12 2.12M17.66 17.66l2.12 2.12M1 12h3M20 12h3M4.22 19.78l2.12-2.12M17.66 6.34l2.12-2.12"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
              <svg
                v-else
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                aria-hidden="true"
              >
                <!-- Ay simgesi -->
                <path
                  d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"
                  stroke="currentColor"
                  stroke-width="2"
                  fill="none"
                />
              </svg>
            </button>

            <!-- Health durumu (reachability). Unknown durum projede kaldırıldı; sadece boolean. -->
            <span
              v-if="isBooleanHealth"
              class="status-pill"
              :class="statusClass"
            >
              <span class="dot"></span>{{ statusText }}
            </span>

            <!-- Beta etiketi -->
            <span class="badge beta">Beta</span>
          </div>
        </div>
      </div>
    </nav>

    <!-- SAYFA İÇERİĞİ -->
    <main class="app-main">
      <div class="container py-3">
        <!-- Sayfa içerikleri (router-entry) -->
        <router-view />
      </div>
    </main>

    <!-- ALT BİLGİ -->
    <footer class="footer">
      <div class="container foot-inner">
        <!-- Sabit metin; i18n düşünülüyorsa burada anahtar kullanılması önerilir. -->
        <span
          >© {{ year }} HawAI • Bilgi amaçlıdır; acil durumda
          <strong>112</strong>'yi arayın.</span
        >
      </div>
    </footer>

    <!-- RATE LIMIT TOAST: Vuex "rateLimited" true olduğunda gösteriliyor -->
    <div class="position-fixed bottom-0 end-0 p-3" style="z-index: 1080">
      <div
        ref="toastEl"
        class="toast align-items-center text-white bg-danger border-0"
        role="alert"
        aria-live="assertive"
        aria-atomic="true"
      >
        <div class="d-flex">
          <div class="toast-body">
            Çok fazla istek gönderdiniz. Lütfen kısa bir süre sonra tekrar
            deneyin.
          </div>
          <button
            type="button"
            class="btn-close btn-close-white me-2 m-auto"
            data-bs-dismiss="toast"
            aria-label="Close"
          ></button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
/*
  State / Router
  - health.reachable: boolean
  - rateLimited: boolean
  - Route değişince mobil menüyü kapatmak için collapseInstance.hide()
*/
import { ref, watch, computed, onMounted } from "vue";
import { useStore } from "vuex";
import { useRoute } from "vue-router";

const store = useStore();
const route = useRoute();

/* ---- Vuex state mapping ---- */
const health = computed(() => store.state.health.reachable);
const rateLimited = computed(() => store.state.rateLimited);

/* ---- Health UI türevleri ---- */
const isBooleanHealth = computed(() => typeof health.value === "boolean");
const statusClass = computed(() => (health.value ? "ok" : "bad"));
const statusText = computed(() => (health.value ? "Online" : "Offline"));

/* ---- Bootstrap JS entegrasyonu ----
   window.bootstrap üzerinden Toast/Collapse örneklerini yaratıyoruz.
   Not: SSR/Unit test ortamlarında window olmayabilir; guard etmek iyi olur.
*/
const collapseEl = ref<HTMLDivElement | null>(null);
let collapseInstance: any = null;

const toastEl = ref<HTMLDivElement | null>(null);
let toastInstance: any = null;

/* ---- Tema durumu ----
   - html[data-theme] attribute olarak yazılır (CSS değişkenleri oradan okunur).
   - Seçim localStorage('theme') içinde kalıcıdır.
*/
const theme = ref<"light" | "dark">("light");
function applyTheme(t: "light" | "dark") {
  document.documentElement.setAttribute("data-theme", t);
  localStorage.setItem("theme", t);
}
function toggleTheme() {
  theme.value = theme.value === "dark" ? "light" : "dark";
  applyTheme(theme.value);
}

onMounted(() => {
  // Bootstrap bileşenlerini bağla
  // @ts-ignore - d.ts olmadığı için TS uyarısı bastırılıyor.
  const bootstrap = (window as any).bootstrap;
  if (toastEl.value && bootstrap?.Toast) {
    toastInstance = new bootstrap.Toast(toastEl.value, {
      autohide: true,
      delay: 3000,
    });
  }
  if (collapseEl.value && bootstrap?.Collapse) {
    // toggle:false -> route değişiminde manuel kapatacağız
    collapseInstance = new bootstrap.Collapse(collapseEl.value, {
      toggle: false,
    });
  }

  // Tema başlangıcı: localStorage > system preference
  const saved = localStorage.getItem("theme") as "light" | "dark" | null;
  if (saved) {
    theme.value = saved;
  } else {
    const prefersDark = window.matchMedia?.(
      "(prefers-color-scheme: dark)"
    ).matches;
    theme.value = prefersDark ? "dark" : "light";
  }
  applyTheme(theme.value);
});

/* ---- Reaksiyonlar ---- */
watch(rateLimited, (val) => {
  if (val && toastInstance) toastInstance.show();
});
watch(
  () => route.fullPath,
  () => {
    collapseInstance?.hide();
  }
);

/* ---- Statik ---- */
const year = new Date().getFullYear();
</script>

<style scoped>
/* === Layout iskeleti === */
.app-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
.app-main {
  flex: 1;
}

/* === NAVBAR (cam görünüm) ===
   Not: Arka plan rengi --navbar-bg tema değişkeni; theme.css'te tanımlı.
*/
.nav-glass {
  position: sticky;
  top: 0;
  z-index: 1030;
  background: var(--navbar-bg);
  backdrop-filter: saturate(140%) blur(8px);
  -webkit-backdrop-filter: saturate(140%) blur(8px);
  border-bottom: 1px solid var(--border);
}
.nav-inner {
  height: 64px;
  gap: 16px;
}

/* Marka/Logo */
.brand {
  text-decoration: none;
}
.logo {
  font-weight: 800;
  font-size: 20px;
  letter-spacing: 0.2px;
  color: var(--text-900);
}
.accent {
  color: var(--brand-600);
  position: relative;
}
.accent::after {
  /* küçük "pulse" efekti (CSS değişkenleriyle yeşil aura) */
  content: "";
  position: absolute;
  right: -8px;
  top: -6px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--brand-500);
  box-shadow: 0 0 0 6px var(--brand-100);
  animation: pulse 2.2s infinite ease-in-out;
}
@keyframes pulse {
  0% {
    transform: scale(0.9);
    opacity: 0.8;
  }
  50% {
    transform: scale(1.1);
    opacity: 1;
  }
  100% {
    transform: scale(0.9);
    opacity: 0.8;
  }
}

/* Linkler */
.links .nav-link {
  font-weight: 600;
  color: var(--text-900);
  border-radius: 10px;
  padding: 8px 10px;
  transition: background 0.2s, color 0.2s;
}
.links .nav-link:hover {
  background: var(--brand-50);
}
.links .router-link-exact-active {
  color: var(--brand-700) !important;
  background: var(--brand-100);
}

/* Mobil toggler (Bootstrap ikon rengi yeşil tonunda) */
.nav-glass .navbar-toggler {
  border-color: rgba(22, 163, 74, 0.35);
}
.nav-glass .navbar-toggler:focus {
  box-shadow: 0 0 0 0.2rem rgba(34, 197, 94, 0.25);
}
.nav-glass .navbar-toggler-icon {
  /* Inline data-URI ile üç çizgi (yeşil). Harici asset yok. */
  background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 30 30'%3e%3cpath stroke='rgba(22,163,74,1)' stroke-linecap='round' stroke-miterlimit='10' stroke-width='2' d='M4 7h22M4 15h22M4 23h22'/%3e%3c/svg%3e");
}

/* Tema düğmesi (sağ üst) */
.theme-toggle {
  width: 36px;
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-900);
  transition: background 0.2s ease, transform 0.12s ease;
}
.theme-toggle:hover {
  background: var(--brand-50);
}
.theme-toggle:active {
  transform: translateY(1px);
}

/* Sağ yardımcı alan: sağlık pil + beta */
.right .beta {
  background: var(--brand-200);
  border: 1px solid var(--brand-300);
  color: #065f46;
}
.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  border-radius: 999px;
  font-weight: 600;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-900);
}
.status-pill .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  box-shadow: 0 0 0 4px var(--brand-100);
}
.status-pill.ok {
  border-color: rgba(16, 185, 129, 0.25);
  background: var(--brand-50);
  color: #065f46;
}
.status-pill.ok .dot {
  background: var(--brand-600);
}
.status-pill.bad {
  border-color: rgba(239, 68, 68, 0.25);
  background: #fef2f2;
  color: #7f1d1d;
}
.status-pill.bad .dot {
  background: #ef4444;
  box-shadow: 0 0 0 4px #fee2e2;
}

/* Alt bilgi */
.footer {
  border-top: 1px solid var(--border);
  background: var(--surface);
}
.foot-inner {
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-600);
}

/* Metin yumuşatma */
#app {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: var(--text-900);
}
</style>
