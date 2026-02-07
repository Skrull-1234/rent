<script setup>
import { ref } from 'vue'

defineProps(['marque', 'modèle', 'prix', 'disponible'])

const titre = ref('')
const liste = ('')
</script>

<template>
    <div class="card-voiture"></div>
    <h1 class="card-titre">{{ marque }} {{ modèle }}</h1>
</template>