<script setup>
import Avatar from "@/components/card/Avatar.vue";

const props = defineProps({
    nome: String,
    avatar: String,
    linguagem: String,

  });
</script>

<template>
  <div class="card">
    <Avatar :urlImg="avatar"/>
    <h3>{{nome}}</h3>
    <p>{{linguagem}}</p>
  </div>

</template>

<style scoped>
.card {
  background-color: #2b2b2b;
  padding: 1.5rem;
  border-radius: 10px;
  max-width: 300px;
  text-align: center;
}

h3{
  color: white;
  font-size: 1.5rem;
}

</style>