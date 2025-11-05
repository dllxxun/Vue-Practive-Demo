<script setup>
import { ref } from 'vue';

const count = ref(0); // ref로 반응형 변수 생성

const increment = () => {
  count.value++; // ref 값 변경 시 .value 사용
};
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>
