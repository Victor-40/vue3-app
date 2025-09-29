<script setup>
import Stat from "./components/Stat.vue";
import CitySelect from "./components/CitySelect.vue";

const data = {
  label: "Влажность",
  stat: "90%",
};
</script>

<template>
  <main class="main">
    <Stat v-bind="data" />
    <Stat label="Осадки" stat="0%" />
    <CitySelect/>
  </main>
</template>

<style scoped></style>
