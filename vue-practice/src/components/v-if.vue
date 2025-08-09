<script setup lang="ts">
import { ref } from 'vue';


const sunnyIcon = 'https://cdn-icons-png.flaticon.com/512/869/869869.png'
const cloudyIcon = 'https://cdn-icons-png.flaticon.com/512/1163/1163624.png'
const rainyIcon = 'https://cdn-icons-png.flaticon.com/512/1163/1163620.png'

const weather = ref('');
console.log(weather.value);

</script>

<template>
    <h2>오늘 날씨는 어떤가요?</h2>

    <select v-model="weather">
        <option value="">선택하세요</option>
        <option value="sunny">☀️맑음</option>
        <option value="cloudy">☁️흐림</option>
        <option value="rainy">☔비</option>
    </select>

    <div style="margin-top:20px;">

        <img 
        v-if="weather === 'sunny'" 
        v-bind:src="sunnyIcon" 
        alt="맑음" 
        width="100" />

        <img 
        v-if="weather === 'cloudy'" 
        :src="cloudyIcon" 
        alt="흐림" 
        width="100" />

        <img 
        v-if="weather === 'rainy'" 
        :src="rainyIcon" 
        alt="비" 
        width="100" />

        <!-- 이미지 렌더링 -->

        <p v-if="weather === 'sunny'">맑은 낡입니다. 산책 어떠세요?</p>
        <p v-else-if="weather === 'cloudy'">구름이 많네요.. 비가 올까요?</p>
        <p v-else-if="weather === 'rainy'">비가 오고있어요! 우산 챙기셨나요?</p>
        <p v-else>날씨를 선택해주세요.</p>
    </div>
</template>

<style scoped>

</style>