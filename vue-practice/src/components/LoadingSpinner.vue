<script setup lang="ts">

</script>

<template>
    <div class="loading-component">
        <div class="spinner"></div>
    </div>
</template>

<style scoped>

.loading-component{
    display: flex;
    flex-direction: column;
    align-items: center;
    padding:20px;
    margin:10px 0;
}

.spinner{
    width:40px;
    height:40px;
    border-radius: 50%;
    border:4px solid #874545;
    border-top:4px solid dodgerblue;
    animation: spin 1s linear infinite 1s;
    /* name duration timing-function count */
}

/* 애니메이션 선언 */
@keyframes spin {
    0%{
        transform: rotate(0deg)
    }
    100%{
        transform: rotate(360deg)
    }
}

button:disabled{
    opacity: 0.5;
    cursor:not-allowed;
}

</style>