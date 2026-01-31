<script setup>
defineProps(['marque', 'modèle', 'prix', 'disponible'])
</script>

<template>
    <div class="card-voiture"></div>
    <h3 class="card-titre">{{ marque }} {{ modèle }}</h3>
</template>