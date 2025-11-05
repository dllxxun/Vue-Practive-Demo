<script setup>
import { reactive } from 'vue';

const person = reactive({
  name: 'John Doe',
  age: 30
});

const incrementAge = () => {
  person.age++; // reactive는 바로 속성 변경 가능
};
</script>

<template>
  <div>
    <p>Name: {{ person.name }}</p>
    <p>Age: {{ person.age }}</p>
    <button @click="incrementAge">Increment Age</button>
  </div>
</template>
