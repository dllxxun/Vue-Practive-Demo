<template>
  <div>
    <ChildComponent
        :message="parentMessage"
        @custom-event="handleEvent"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

// 부모의 상태 정의
const parentMessage = ref('Hello from parent')

// 자식이 emit한 이벤트 받기
const handleEvent = (payload) => {
  console.log(payload)
}
</script>

<style scoped>
div {
  padding: 10px;
}
</style>
