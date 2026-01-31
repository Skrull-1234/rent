<script setup>
import { ref } from 'vue'

// 1. la logique (le cerveau)
const titre = ref('bienvenue dans mon cours vue')
const compteur = ref(0)


function incrementer() {
  compteur.value++
}
</script>

<template>
  <!-- 2. l'affichage (le corps)-->
 <div class="container">
  <h1>{{ titre }}</h1>

  <div class="card">
    <p>
      vous avez cliquez {{compteur}} fois.
    </p>
    <button @click="incrementer">ajouter +1</button>
  </div>
  
  <div class="input-section">
    <p>modifier le titre en direct :</p>
    <input v-mmodel="titre" type="text">
  </div>
 </div>
</template>

<style scoped>

</style>
