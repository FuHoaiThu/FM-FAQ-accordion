<script setup>
import Accordion from "./components/Accordion.vue";
</script>

<template>
  <main>
    <Accordion />
  </main>
</template>

<style scoped>
main {
  background-image: url("./assets/images/background-pattern-desktop.svg");
  min-height: 100vh;
  background-repeat: no-repeat;
  background-position: top center;
  background-size: 100% auto;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>
