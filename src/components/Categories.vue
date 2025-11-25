<template>
  <div class="d-flex justify-center flex-wrap">
    <v-chip
      v-for="(type, index) in Object.keys(typeColors)"
      :key="index"
      :style="{ backgroundColor: typeColors[type], color: 'white', margin: '5px', border: choosedCategories.includes(type) ? '2px solid white' : '' }"
      @click="toggleCategory(type)"
    >
      {{ type }}
    </v-chip>
  </div>
</template>
<script>
  import { typeColors } from '@/constants/typeColors'

  export default {
    name: 'Categories',
    props: {
      choosedCategories: {
        type: Array,
        required: true,
      },
      toggleCategory: {
        type: Function,
        required: true,
      },
    },
    data () {
      return {
        typeColors,
      }
    },
  }
</script>
<style lang="">
</style>
