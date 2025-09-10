// src/App.vue

<script setup>
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue'; 
import AboutMe from './components/AboutMe.vue';
import Projects from './components/Projects.vue';
import Form from './components/Form.vue';
import Footer from './components/Footer.vue';
</script>

<template>
  <Navbar />
  <main>
    <Hero />
    <AboutMe/>
    <Projects/> 
    <Form/>
    </main>
    <Footer></Footer>
</template>

<style scoped>
main {
  /* Este padding sigue siendo importante para que el contenido 
     no empiece justo debajo del Navbar, sino un poco más abajo. */
  padding-top: 70px; 
}
</style>