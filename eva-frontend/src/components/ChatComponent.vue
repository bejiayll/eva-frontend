<script>
    import ChatViewPortComponent from "./ChatViewPortComponent.vue";
    import EnterComponent from "./EnterComponent.vue";

    export default {
        components: {
            ChatViewPortComponent,
            EnterComponent
        },
        props: {
            chat_name: String,
            chat_id: BigInt,
        }
    };
</script>

<template>
    <main class="chat-body">
        <header class="chat-header">
            <span class="chat-title">{{ chat_name }}</span>
        </header>

        <div class="viewport-container">
            <ChatViewPortComponent>
            </ChatViewPortComponent>
        </div>

        <EnterComponent
        :chat_name="chat_name"
        :chat_id="chat_id"
        />

    </main>
</template>

<style scoped>
    .chat-body {
        display: flex;
        flex-direction: column;
        width: 100%;
        height: 100vh;
        overflow: hidden;
    }
    .chat-header {
        max-width: 100%;
        max-height: 7%;

        width: 100%;
        height: 100%;

        border-bottom: 3px solid #525252;
        flex-shrink: 0; 
        z-index: 10;
    }
    .chat-title {
        color: #dcddde;
        font-family: sans-serif, "Noto Sans";
        font-size: 20pt;
        padding-left: 1%;
        padding-top: 1%;
    }
    .viewport-container {
        display: flex;
        flex: 1; 
        overflow: hidden;
        flex-direction: column;
    }
</style>