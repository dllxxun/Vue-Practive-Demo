<template>
  <div>
    <ChildComponent
        :message="parentMessage"
        :id="1"
        :password="1234"
        @custom-event="handleEvent"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ChildComponent from './ChildComponent.vue';

// 부모의 상태 선언
const parentMessage = ref('Hello from parent');

// 자식에서 보낸 이벤트 처리 함수
const handleEvent = (payload) => {
  console.log(payload);
};
</script>

<style scoped>
div {
  padding: 20px;
}
</style>
