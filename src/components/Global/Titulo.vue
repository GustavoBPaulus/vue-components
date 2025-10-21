<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  texto: String,
});
</script>

<template>
  <h1>{{ texto }}</h1>

</template>

<style scoped>
  h1{
    color: red;
    font-weight: bolder;
    font-size: 3rem;

  }
</style>