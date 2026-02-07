<script setup>
import { ref } from 'vue'

// 1. la logique (le cerveau)
const titre = ref('bienvenue sur mon site de location de voitures')
const listes = ref([])
const texte = ref('')


function ajoutertexte() {
  listes.value.push(texte.value)
  texte.value = ' '
}
</script>

<template>

<input v-model ="texte">
<button @click="ajoutertexte" placeholder="ajouter">ajouter le texte</button>


  <ul>
    <li  v-for="(liste,value) in listes" :key="value">
        {{ liste }}
    </li>
  </ul>

  <input v-model ="titre" placeholder="saisir du texte">
  
 
</template>

<style scoped>

</style>
