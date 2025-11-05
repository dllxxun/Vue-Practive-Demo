<template>
  <div>
    <ChildComponent1 />
  </div>
</template>

<script setup>
import { provide } from 'vue'
import ChildComponent1 from "@/components/example4/ChildComponent1.vue"

// provide를 Composition API로 선언
provide('sharedMessage', 'Hello from provide')
</script>
