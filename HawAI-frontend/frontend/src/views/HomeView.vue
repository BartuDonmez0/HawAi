<!-- src/views/HomeView.vue -->
<template>
  <div class="container py-4 position-relative pb-5">
    <!-- Mesajlar -->
    <div class="card chat-surface shadow-sm mb-3">
      <div class="card-body messages" ref="messagesEl">
        <div
          v-for="(m, idx) in messages"
          :key="idx"
          class="msg-wrap fade-in"
          :style="{ animationDelay: idx * 60 + 'ms' }"
        >
          <MessageBubble
            :text="m.text"
            :from="m.from"
            :tags="m.tags"
            :sources="m.sources"
          />
        </div>
      </div>
    </div>

    <!-- ChatBox (sticky composer) -->
    <div
      class="card shadow-sm composer-card"
      :class="{ 'sent-pulse': justSent }"
    >
      <div class="card-body">
        <ChatBox :thinking="isThinking" @send="handleSend" />
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { onMounted, computed, ref, watch, nextTick } from "vue";
import { useStore } from "vuex";
import ChatBox from "../components/ChatBox.vue";
import MessageBubble from "../components/MessageBubble.vue";

const store = useStore();
const messages = computed(() => store.state.messages);
const isThinking = computed<boolean>(
  () => (store.state as any).loading ?? (store.state as any).thinking ?? false
);

const justSent = ref(false);
function handleSend(msg: string) {
  store.dispatch("sendMessage", msg);
  justSent.value = true;
  setTimeout(() => (justSent.value = false), 400);
}

const messagesEl = ref<HTMLDivElement | null>(null);
async function scrollToBottom(smooth = true) {
  await nextTick();
  if (messagesEl.value) {
    messagesEl.value.scrollTo({
      top: messagesEl.value.scrollHeight,
      behavior: smooth ? "smooth" : "auto",
    });
  } else {
    window.scrollTo({
      top: document.body.scrollHeight,
      behavior: smooth ? "smooth" : "auto",
    });
  }
}
watch(
  () => messages.value?.length,
  () => scrollToBottom(true)
);

onMounted(() => {
  store.dispatch("fetchHealth");
  scrollToBottom(false);
});
</script>

<style scoped>
/* Mesaj yüzeyi: temaya bağlı zemin */
.chat-surface {
  border-radius: 20px;
  border: 1px solid var(--border);
  background: var(--surface); /* dark modda koyu */
}

/* Mesaj alanı */
.messages {
  min-height: 50vh;
  display: flex;
  flex-direction: column;
  gap: 10px;
  scroll-behavior: smooth; /* mobilde yumuşak kaydırma */
  color: var(--text-900); /* her temada okunaklı metin */
}

@keyframes fadeSlideIn {
  0% {
    opacity: 0;
    transform: translateY(6px) scale(0.995);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
.fade-in {
  animation: fadeSlideIn 0.28s ease-out both;
}

@keyframes pulseOutline {
  0% {
    box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.25);
    border-color: var(--border);
  }
  40% {
    box-shadow: 0 0 0 6px rgba(34, 197, 94, 0.18);
    border-color: var(--brand-300);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(34, 197, 94, 0);
    border-color: var(--border);
  }
}
.sent-pulse {
  animation: pulseOutline 0.6s ease-out 1;
}

/* Sticky composer: mobilde altta sabit gibi davranır */
.composer-card {
  position: sticky;
  bottom: 10px;
  z-index: 5;
  border-radius: 16px;
}

/* Input’ları yuvarla */
.card-body :deep(textarea),
.card-body :deep(input[type="text"]) {
  border-radius: 12px !important;
}

/* Mobil uyum */
@media (max-width: 576px) {
  .messages {
    min-height: 46vh;
  }
  .chat-surface,
  .composer-card {
    border-radius: 16px;
  }
}
</style>
