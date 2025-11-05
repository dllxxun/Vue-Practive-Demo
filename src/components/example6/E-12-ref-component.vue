<script setup>
import { ref, onMounted } from 'vue';

const inputField = ref(null); // DOM 요소 참조 ref

const focusInput = () => {
  inputField.value?.focus();
};

onMounted(() => {
  console.log(inputField);
  inputField.value?.focus();
});
</script>

<template>
  <div>
    <input ref="inputField" type="text" placeholder="Click the button to focus" />
    <button @click="focusInput">Focus Input</button>
  </div>
</template>
