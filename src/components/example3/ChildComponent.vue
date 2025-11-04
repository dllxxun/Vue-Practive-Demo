<template>
  <div>
    <p>{{ message }}</p>
    <p>{{ id }}</p>
    <p>{{ password }}</p>
    <button @click="sendEvent">Send Event</button>
  </div>
</template>

<script setup>
/*
  defineProps : 부모로부터 데이터(props)를 받을 때 사용
  defineEmits : 자식에서 부모로 이벤트를 보낼 때 사용
*/

const props = defineProps({
  message: String,
  id: String,
  password: String
});

const emit = defineEmits(['custom-event']);

const sendEvent = () => {
  emit('custom-event', 'Hello from child');
};
</script>

<style scoped>
div {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
button {
  margin-top: 10px;
  cursor: pointer;
}
</style>
