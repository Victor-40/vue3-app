<script setup>
let a = 10;
let b = 'hvgsdkjh'
const color = "red"
</script>

<template>
  <header :class="color">Лого {{ a }}</header>
  <main>Привет! {{ b }}</main>
  <footer >Футер</footer>
</template>

<style scoped>
</style>
