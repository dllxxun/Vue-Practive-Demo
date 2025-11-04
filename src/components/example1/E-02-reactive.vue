<template>
  <div>{{ fullName }}</div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const firstName = ref('Kyungsu')
const lastName = ref('Lee')

const fullName = computed(() => `${firstName.value} ${lastName.value}`)

onMounted(() => {
  console.log('mounted') // 마운트 확인

  let a = 10

  setTimeout(() => {
    console.log('setTimeout') // 마운트 확인
    a = 20
    console.log(a)
  }, 500)

  setTimeout(() => {
    firstName.value = '123' // callback 함수
  }, 1000)

  setTimeout(() => {
    firstName.value = 'KSL' // callback 함수
  }, 2000)
})
</script>
