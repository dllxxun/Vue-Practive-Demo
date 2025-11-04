<template>
  <div>Hello, {{ message }}</div>
</template>

<script setup>
import { ref } from 'vue'

const name = 'Choi yeonjae'
const message = ref(name)
</script>

<style scoped>
div {
  color: blue;
  font-size: 50px;
  font-weight: bold;
}
</style>
