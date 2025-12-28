<script>
    export default{
        props: {
            chat_name: String,
            chat_id: String
        }
    }
</script>

<template>
    <div class="input-container">
        <form action="" method="post" class="form-input">
            <input type="text" name="Enter" id="message-enter" placeholder="Enter message for {{ chat_name }}" class="input-enter">
            <button type="submit" class="send-button"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-send" viewBox="0 0 16 16">
  <path d="M15.854.146a.5.5 0 0 1 .11.54l-5.819 14.547a.75.75 0 0 1-1.329.124l-3.178-4.995L.643 7.184a.75.75 0 0 1 .124-1.33L15.314.037a.5.5 0 0 1 .54.11ZM6.636 10.07l2.761 4.338L14.13 2.576zm6.787-8.201L1.591 6.602l4.339 2.76z"/>
</svg></button>
        </form>
    </div>
</template>

<style scoped>
    .input-container {
        display: flex;
        flex-direction: row;
        margin-left: 2%;
        background-color: transparent;
        max-height: 40%;
        width: 93%;
        height: 5% auto;
        background-size: cover;
    }
    .form-input {
        width: 90%;
        display: flex;
        flex-grow: 1;
        flex-direction: row;
        background-color: transparent;
        background-size: cover;
        margin-bottom: 2%;
        height: 80%;
    }
    .input-enter { 
        width: 85%;
        display: flex;
        flex-grow: 1;
        height: 80%;
        background-color: #282828;
        color: rgb(248, 251, 253);
        border-color: #1f1f1f;
        border-radius: 15px;
        white-space: pre-wrap;
        word-break: break-word;
        margin-right: 1%;

        font-size: 11pt;
        text-align: left;
        text-indent: 1%;
    }
    .input-enter:focus {
        border-color: #1f1f1f;
        outline: none;
    }

    .send-button {
        margin-left: auto;
        margin-right: 0.2%;

        width: 50px;
        height: 50px;

        align-self: center;

        background-color: transparent;
        color: white;
        font-size: medium;
        border-color: transparent;
        border-radius: 50%;
    }
    .send-button:hover {
        background-color: rgb(46, 102, 255);
        transition: 250ms;
    }

    .send-button svg {
        width: 70%;
        height: 70%;
        padding-top: 2%;
        padding-right: 4%;
    }

</style>