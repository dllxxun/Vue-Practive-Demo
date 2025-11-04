<template>
  <E04Directives></E04Directives>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import E01Instance from "@/components/example1/E-01-instance.vue";
import E02Reactive from "@/components/example1/E-02-reactive.vue";
import E03Binding from "@/components/example1/E-03-binding.vue";
import E04Directives from "@/components/example2/E-04-directives.vue";
import E05ParentComponent from "@/components/example3/ParentComponent.vue";
import E06ParentComponent from "@/components/example4/ParentComponent.vue";
import E07OptionsApi from "@/components/example5/E-07-Options-API.vue";

export default defineComponent({
  name: 'App',
  components: {
    E04Directives
  }
});
</script>

<style>
</style>
