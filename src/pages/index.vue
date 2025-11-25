<template>
  <Header />
  <div class="d-flex justify-center mt-5">
    <SearchBar :set-search="setSearch" />
  </div>
  <div class="d-flex justify-center mt-5">
    <Categories :choosed-categories="choosedCategories" :toggle-category="toggleCategory" />
  </div>
  <div class="d-flex justify-center mt-5">
    <div v-if="isLoading || error" class="text-white">{{ isLoading ? 'Loading...' : 'Oops! Error occured, try again later' }}</div>
    <div v-else class="d-flex flex-wrap justify-center gap-4">
      <PokemonCard
        v-for="(pokemonWrapper, index) in filteredPokemons"
        :key="index"
        :pokemon="pokemonWrapper.pokemon"
      />
    </div>
  </div>
  <div v-if="Object.keys(choosedCategories).length > 0 && numberOfCards < Object.values(pokemons).flat().length" class="d-flex justify-center mt-8">
    <v-btn class="load-more" color="#2563eb" rounded="xl" @click="loadMore">Load more</v-btn>
  </div>
  <div class="footer mt-16" />
</template>

<script lang="ts">
  export default {
    name: 'Categories',
    data () {
      return {
        choosedCategories: [] as string[],
        isLoading: false,
        pokemons: {} as Record<string, any>,
        numberOfCards: 6,
        error: false,
        searchTerm: '',
      }
    },
    computed: {
      filteredPokemons () {
        return Object.values(this.pokemons)
          .flat()
          .filter(el => this.searchTerm === '' || el.pokemon.name.toLowerCase().includes(this.searchTerm.toLowerCase()))
          .slice(0, this.numberOfCards)
      },
    },
    methods: {
      async toggleCategory (category: string) {
        this.error = false

        const index = this.choosedCategories.indexOf(category)
        if (index !== -1) {
          this.choosedCategories.splice(index, 1)
          this.removeCategoryPokemons(category)
        } else {
          this.choosedCategories.push(category)
          await this.fetchPokemons(category)
        }
      },

      async fetchPokemons (category: string) {
        this.isLoading = true
        try {
          const res = await fetch(`https://pokeapi.co/api/v2/type/${category}/`)
          const data = await res.json()
          this.pokemons = {
            ...this.pokemons,
            [category]: data.pokemon,
          }
        } catch (error) {
          this.error = true
          console.error('Oops! A wild error appeared:', error)
        } finally {
          this.isLoading = false
        }
      },

      removeCategoryPokemons (category: string) {
        this.isLoading = true
        delete this.pokemons[category]
        this.pokemons = { ...this.pokemons }
        this.numberOfCards = 6
        this.$nextTick(() => {
          this.isLoading = false
        })
      },

      setSearch (e) {
        this.isLoading = true
        console.log(e.target.value)
        this.searchTerm = e.target.value.toLowerCase()
        this.isLoading = false
      },

      loadMore () {
        this.numberOfCards += 6
      },
    },
  }
</script>

<style lang="scss">
html, #app, .v-application {
  height: 100%;
  width: 100%;
  padding: 0;
  margin: 0;
  background-color: #121212;
}
body {
  background-color: #121212;
}
.load-more {
  width: 125px;
  text-transform: none !important;
}
</style>
