<template>
  <div class="container">

    <!-- 리스트 렌더링 -->
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
      </li>
    </ul>

    <!-- 표시 여부 토글 -->
    <div>
      <div v-if="isVisible">This is visible 1</div>
      <div :style="{ visibility: isVisible ? 'visible' : 'hidden' }">
        This is visible 2
      </div>
      <div v-show="isVisible">This is visible 3</div>
      <button @click="toggleVisibility">Toggle Visibility</button>
    </div>

    <!-- count 관련 -->
    <div>
      <div v-text="count"></div>
      <div v-html="`<strong>${count}</strong>`"></div>
      <div v-pre>{{ count }}</div>

      <div v-if="count % 3 === 0">count % 3 === 0</div>
      <div v-else-if="count % 2 === 0">count % 2 === 0</div>
      <div v-else>Count is not divisible by 2 or 3</div>

      <button @click="incrementCount">Increment Count</button>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue';

const isVisible = ref(true);
const items = ref([
  { id: 1, name: "Item 1" },
  { id: 2, name: "Item 2" },
  { id: 3, name: "Item 3" },
  { id: 4, name: "Item 4" },
]);
const count = ref(0);

const toggleVisibility = () => {
  isVisible.value = !isVisible.value;
};

const incrementCount = () => {
  count.value++;
};
</script>

<style scoped>
.container {
  display: grid;
  width: 300px;
  margin: 0 auto;
  padding: 20px;
  grid-gap: 20px;
  font-weight: 400;
}
</style>
