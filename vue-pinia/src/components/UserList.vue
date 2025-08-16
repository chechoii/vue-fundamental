<script setup lang="ts">
import { onMounted } from 'vue';
import { storeToRefs } from 'pinia';
import { useUserStore } from '../store/user-options';

const userStore = useUserStore();
const { userData } = storeToRefs(userStore); // state/getters만 반응형으로 구조분해

onMounted(() => {
  userStore.fetchUser(); // 마운트 시점에 API 호출
});

// (선택) 샘플 사용자 한 명을 맨 앞에 추가하고 싶다면 — 타입을 꼭 맞춰야 함
/*
userStore.$patch((state) => {
  const fakeUser = {
    id: 999,
    name: 'tiger',
    username: '',
    email: '',
    address: { street: '', suite: '', city: '', zipcode: '', geo: { lat: '', lng: '' } },
    phone: '',
    website: '...',
    company: { name: '', catchPhrase: '', bs: '' }
  };
  state.userData = state.userData ? [fakeUser, ...state.userData] : [fakeUser];
});
*/
</script>

<template>
  <h1>User List</h1>

  <!-- userData가 null일 수 있으니 가드 -->
  <ul v-if="userData">
    <li v-for="u in userData" :key="u.id">
      {{ u.name }}
    </li>
  </ul>
  <p v-else>로딩 중...</p>
</template>

<style scoped>
/* 필요시 스타일 추가 */
</style>
