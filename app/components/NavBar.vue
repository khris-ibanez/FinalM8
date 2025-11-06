<template>
  <b-navbar toggleable="lg" type="light" variant="light" class="px-4 shadow-sm">
    <b-navbar-brand to="/" tag="router-link">PokeApp</b-navbar-brand>

    <b-navbar-toggle target="nav-collapse"></b-navbar-toggle>

    <b-collapse id="nav-collapse" is-nav>
      <b-navbar-nav class="ml-auto">
        <b-nav-item to="/" tag="router-link">Home</b-nav-item>
        <b-nav-item to="/about" tag="router-link">Pokemons</b-nav-item>
        <b-nav-item to="/contact" tag="router-link">Contact</b-nav-item>
      </b-navbar-nav>
    </b-collapse>
  </b-navbar>
</template>