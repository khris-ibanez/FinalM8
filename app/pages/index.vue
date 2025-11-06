<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Pokémon Destacados</h1>
    <div class="row">
      <div
        v-for="pokemon in pokemons"
        :key="pokemon.name"
        class="col-md-4 mb-4"
      >
        <div class="card text-center shadow-sm">
          <img
            :src="pokemon.sprite"
            class="card-img-top mx-auto mt-3"
            style="width: 120px"
          />
          <div class="card-body">
            <h5 class="card-title text-capitalize">{{ pokemon.name }}</h5>
            <NuxtLink
              :to="`/pokemon/${pokemon.name}`"
              class="btn btn-outline-primary"
            >
              Ver más
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const pokemons = ref([])

onMounted(async () => {
  const res = await fetch('https://pokeapi.co/api/v2/pokemon?limit=10')
  const data = await res.json()
  pokemons.value = data.results.map((p) => ({
    name: p.name,
    sprite: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${p.url.split('/')[6]}.png`,
  }))
})
</script>
