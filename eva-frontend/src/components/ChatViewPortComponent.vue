<script setup>
import { ref, onMounted, nextTick } from 'vue';
import MessageComponent from "./MessageComponent.vue";
// В будущем здесь будет импорт сокета: import { socket } from "../socket";

const messages = ref([]); // Массив для всех сообщений
const viewport = ref(null); // Ссылка на DOM-элемент для скролла

// 1. Функция для загрузки истории с API (Python)
const fetchHistory = async () => {
  try {
    // const response = await fetch('http://localhost:8000/api/messages/history');
    // const data = await response.json();
    
    // Заглушка: имитируем получение данных
    // const historyData = [
    //   { id: 1, author: "system", text: "Добро пожаловать в чат!" },
    //   { id: 2, author: "imnotforq", text: "Загружаю историю..." }
    // ];
    
    messages.value = historyData;
    scrollToBottom();
  } catch (e) {
    console.error("Ошибка загрузки истории:", e);
  }
};

// 2. Функция прокрутки вниз
const scrollToBottom = async () => {
  await nextTick(); // Ждем, пока Vue отрисует новые DOM-узлы
  if (viewport.value) {
    viewport.value.scrollTop = viewport.value.scrollHeight;
  }
};

// 3. Жизненный цикл: выполняется при открытии чата
onMounted(() => {
  fetchHistory();

  // В будущем здесь будет прослушка сокета:
  /*
  socket.on("new_message", (payload) => {
    messages.value.push(payload);
    scrollToBottom();
  });
  */
});
</script>

<template>
  <div class="messages-viewport" ref="viewport">
    <MessageComponent 
      v-for="i in 40" 
      :author_name="'forq'"
      :content="'test\ntest\ntest'"
    />
  </div>
</template>

<style scoped>
.messages-viewport {
  flex: 1;
  width: 100%;
  overflow-y: scroll;
  padding: 10px 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

/* Стилизация скроллбара внутри компонента */
.messages-viewport::-webkit-scrollbar {
  width: 8px;
}
.messages-viewport::-webkit-scrollbar-thumb {
  background-color: #202225;
  border-radius: 4px;
}
</style>