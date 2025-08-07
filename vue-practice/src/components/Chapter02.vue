
<!-- 
디렉티브는 v- 접두사로 시작하는 특별한 속성
디렉티브의 값은 컴포넌트의 상태에 접근할 수 있는 JS 표현식
-->


<script setup lang="ts">
import { ref } from 'vue';


const titleClass = ref('title');

const toggle = () => {
    titleClass.value = titleClass.value === 'title' ? 'done' : 'title'
}

</script>

<template>
    <div>
        <h1 v-bind:class="titleClass" :id="titleClass">나는 빨강!</h1>
        <!-- <h1 :class="titleClass">나는 빨강!</h1> -->
         <button type="button" @click="toggle">click me</button>
    </div>
</template>

<style scoped>

.title{
    color:red;
}

</style>