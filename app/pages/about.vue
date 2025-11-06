<template>
  <div class="container text-center mt-5">
    <h1>Pokémon Aleatorio</h1>
    <div v-if="pokemon" class="card mx-auto mt-4 shadow" style="max-width: 400px;">
      <img
        :src="pokemon.sprites.front_default"
        class="card-img-top mt-3"
        alt="pokemon"
        style="width: 150px; margin: auto;"
      />
      <div class="card-body">
        <h3 class="text-capitalize">{{ pokemon.name }}</h3>
        <p><strong>Peso:</strong> {{ pokemon.weight }} kg</p>
        <p><strong>Tipo:</strong> {{ pokemon.types[0].type.name }}</p>
        <NuxtLink to="/" class="btn btn-outline-secondary mt-2">Volver</NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const pokemon = ref(null)

onMounted(async () => {
  const randomId = Math.floor(Math.random() * 150) + 1
  const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${randomId}`)
  pokemon.value = await res.json()
})
</script>
