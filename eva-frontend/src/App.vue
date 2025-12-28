<script setup>
  import MessageComponent from "./components/MessageComponent.vue";
  import ChatComponent from "./components/ChatComponent.vue";
</script>

<template>
  <div class="chat-container">
        <ChatComponent class="chat-container"          
        :chat_name="'forq'"
        :chat_id="990094342"/>
  </div>
</template>

<style scoped>
  .chat-container {
    display: flex;
    flex-direction: column;
    width: 100%;
    margin-left: 0%;
  }
  .message {
    flex: 1;
    margin-top: 1%;
    margin-left: 3%;
  }
</style>
