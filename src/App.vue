<script setup>
import Titulo from './components/Global/Titulo.vue';
import CardProfessores from './components/card/CardProfessores.vue';
import CardUsuario from './components/card/CardUsuario.vue';
import FormularioInput from "@/components/Global/FormularioInput.vue";
import {provide, ref} from "vue";
import BlocoTexto from "@/components/Global/BlocoTexto.vue";
const  professores = [
  {
    id:1,
    nome:"Elton",
    avatar:"https://github.com/elton-fonseca.png",
    linguagem: "PHP"
  },
  {
    id:2,
    nome:"Amauri",
    avatar:"https://github.com/AmauriBlanco.png",
    linguagem: "JavaScript"
  }
];

const mensagem = ref("Nenhuma mensagem recebida");

function enviarMensagem(novaMensagem){
  mensagem.value = novaMensagem;
}
const texto = ref("Essa mensagem está vindo do App.vue");
provide('textoCompartilhado', texto);
function trocarTexto(){
  texto.value = "Novo Valor na Variavel texto";
}
</script>

<template>
<main>
  <titulo texto="Professores"/>
  <div class="card-container">

    <CardProfessores v-for="professor in professores" :key="professor.id" :nome="professor.nome" :avatar="professor.avatar" :linguagem="professor.linguagem"/>

  </div>

  <titulo texto="Conhecendo os slots"/>
  <card-usuario>
    <template #nome>
      <h3>Gustavo </h3>
    </template>
    <template #link>
        <a href="https://github.com/gustavoguanab20ara">Link</a>
    </template>
  </card-usuario>
  <div>
    <titulo texto="Conhecendo os Emits"/>
    <FormularioInput @enviar="enviarMensagem"/>
    <p>valor digitado foi:{{mensagem}}</p>
  </div>
  <div>
    <titulo texto="Conhecendo os Providers e inject"/>
    <BlocoTexto/>
    <button @click="trocarTexto">Trocar Texto</button>/>
  </div>

</main>


</template>

<style scoped>
.card-container{
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
main{
  margin-bottom: 500px;
}
h1{
  margin-top: 13rem;
}
</style>
