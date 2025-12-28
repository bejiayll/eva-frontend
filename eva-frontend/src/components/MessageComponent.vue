<script>
    export default {
        props: {
            author_name: String,
            // author_avatar_url:String,
            content: String,
            //datetime: Date
        },
    }
</script>

<template>
  <div class="message">
    <div class="avatar-wrapper"> 
        <img src="./image.png" alt="avatar">
    </div>

    <div class="content-container">
        <div class="message-header">
            <span class="message-author">{{ author_name }}</span>
        </div>
        <p class="message-content">
            {{ content }}
        </p>
    </div>
  </div>
</template>

<style scoped>
    .message{
        align-items: flex-start;
        display: flex;
        flex-direction: row;
        gap: 16px;
        transition-duration: 200ms;
        padding: 8px 16px;
        background-color: transparent;
        max-height: 75%;
        height: auto;
        width: 100%;
    }

    .message:hover{
        transition-duration: 200ms;
        background-color: rgba(182, 182, 182, 0.103);
    }

    .message-content{
        color: #dcddde;
        font-size: 1rem;
        line-height: 1.375rem;
        white-space: pre-wrap;
        word-break: break-word;
    }

    .content-container {
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        flex: 1;
    }

    .message-author{
        background-color: transparent;
        color: rgb(255, 255, 255);
        
        font-family: "Courier New", monospace;
        text-align: right;
        font-size: 14.5pt;
        text-indent: 1vw;
    }
    .author-container{
        overflow: hidden;
    }

    .avatar-warpper {
        max-width: 5vh;
        max-height: 5vh;
        flex-shrink: 0;
    }

    .avatar-wrapper img {
        max-width: 5vh;
        max-height: 5vh;

        width: 100%;
        height: 100%;
        border-radius: 50%;
        object-fit: cover;
    }

</style>