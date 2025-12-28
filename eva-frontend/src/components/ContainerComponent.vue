<script>
    export default {
        props: {
            title: String,
            data: String,
        }
    }
</script>

<template>

    <div class="container"> 
        <h5 class="title"   > {{title}} </h5>
        <p class="content"> {{data}} </p>
    </div>

</template>

<style scoped>

.container {
    max-width: 400px;
    width: 100%;
    min-height: auto;
    padding: 15px;
    margin: 10px;
    background-color: #11111F;
    border: 1px solid #33334F;
    border-radius: 6px;
}

.title {
    color: #ff9752ff;
    font-size: 18px;
    font-family: "Courier New", monospace;
    font-weight: bold;
    margin: 0 0 15px 0;
    padding-bottom: 5px;
    border-bottom: 1px solid #33334F;
}

.content-wrapper {
    overflow: hidden;
}

.content {
    color: #E0E0E0;
    font-size: 14px;
    font-family: "Courier New", monospace;
    line-height: 1.5;
    margin: 0;
    white-space: pre-line;
    word-break: break-word; 
}

</style>