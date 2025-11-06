<script setup lang="ts">
const route = useRoute();
const { data: pokemon, pending, error } = await useFetch(`https://pokeapi.co/api/v2/pokemon/${route.params.name}`);
</script>

<template>
  <b-container class="mt-4">
    <b-button variant="secondary" to="/" class="mb-3">← Volver</b-button>

    <b-card v-if="pokemon" class="text-center">
      <h2 class="text-capitalize">{{ pokemon.name }}</h2>
      <img :src="pokemon.sprites.front_default" alt="Imagen del Pokémon" class="my-3" />

      <p><strong>Altura:</strong> {{ pokemon.height }} dm</p>
      <p><strong>Peso:</strong> {{ pokemon.weight }} hg</p>
      <p><strong>Tipos:</strong> {{ pokemon.types.map(t => t.type.name).join(', ') }}</p>
    </b-card>

    <b-spinner v-if="pending" label="Cargando..."></b-spinner>
    <b-alert v-if="error" variant="danger" show>No se pudo cargar el Pokémon.</b-alert>
  </b-container>
</template>
