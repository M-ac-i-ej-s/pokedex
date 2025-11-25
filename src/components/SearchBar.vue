<template>
  <input class="custom-input" placeholder="Search Pokemon..." type="text" @input="setSearch">
</template>
<script>
  export default {
    name: 'SearchBar',
    props: {
      setSearch: {
        type: Function,
        required: true,
      },
    },
  }
</script>
<style lang="scss">
.custom-input {
  background-color: #1e1e1e;
  border-right: 15px solid #1e1e1e;
  border-left: 15px solid #1e1e1e;
  border-radius: 50px;
  height: 35px;
  width: 500px;
  color: white;
  @media screen and (max-width: 600px) {
    width: 300px;
  }
}
</style>
