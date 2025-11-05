<template>
  <div>
    <p>{{ message }}</p>
    <button @click="emit('custom-event', 'Hello from child')">Send Event</button>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

// 부모에서 전달받은 props 정의
const props = defineProps({
  message: String
})

// 부모에게 전달할 이벤트 정의
const emit = defineEmits(['custom-event'])
</script>

<style scoped>
p {
  font-size: 1.2rem;
}
</style>
