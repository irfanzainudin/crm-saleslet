<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
import Navbar from './components/layout/Navbar.vue'

// export default {
//   name: 'App',
//   components: {
//     Navbar
//   }
// }
</script>

<template>
<div>
  <Navbar />

  <section class="section">
    <RouterView />
  </section>
</div>
</template>

<style scoped>
</style>
