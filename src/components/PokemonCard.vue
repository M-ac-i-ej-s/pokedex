<template>
  <div
    v-if="fullPokemonData"
    class="d-flex flex-column align-center ma-3 pa-3 rounded-lg custom-width"
    :style="{ background: getBackgroundColor(fullPokemonData.types.map(t => t.type.name)) }"
  >
    <v-img
      :alt="fullPokemonData.name"
      height="100"
      :src="fullPokemonData.sprites.front_default"
      width="100"
    />
    <h2 class="mt-2 text-white" style="text-transform: capitalize;">{{ fullPokemonData.name }}</h2>
    <p class="text-white">{{ getOrder }}</p>
    <div class="d-flex flex-wrap justify-center">
      <v-chip
        v-for="(typeWrapper, index) in fullPokemonData.types"
        :key="index"
        class="text-white"
      >
        {{ typeWrapper.type.name }}
      </v-chip>
    </div>
  </div>
</template>

<script>
  import { typeColors } from '@/constants/typeColors'

  export default {
    name: 'PokemonCard',
    props: {
      pokemon: { type: Object, required: true }
    },
    data () {
      return {
        fullPokemonData: null,
        typeColors,
      }
    },
    computed: {
      getBackgroundColor () {
        return types => {
          if (!types || types.length === 0) return '#777'

          if (types.length === 1) {
            return this.typeColors[types[0]] || '#777'
          }

          const color1 = this.typeColors[types[0]] || '#777'
          const color2 = this.typeColors[types[1]] || '#777'
          return `linear-gradient(90deg, ${color1}, ${color2})`
        }
      },
      getOrder () {
        return `#${String(this.fullPokemonData.order).padStart(3, '0')}`
      },
    },
    async mounted () {
      console.log(this.pokemon)
      try {
        const res = await fetch(this.pokemon.url)
        this.fullPokemonData = await res.json()
      } catch (error) {
        console.error('Error fetching Pokémon data:', error)
      }
    },
  }
</script>

<style lang="scss">
.custom-width {
  width: 500px;
  height: 250px;
  @media screen and (max-width: 600px) {
    width: 150px;
  }
}
</style>
