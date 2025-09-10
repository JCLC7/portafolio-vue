// src/components/Hero.vue

<script setup>
// No necesitamos lógica de JavaScript por ahora.
</script>

<template>
  <section id="hero" class="min-h-screen flex items-center justify-center">
    <div class="text-center w-full max-w-4xl mx-auto p-4">
      <h1 class="text-5xl md:text-7xl font-extrabold leading-tight mb-4">
        Hola, soy 
        <span class="bg-gradient-to-r from-green-400 to-blue-500 text-transparent bg-clip-text">
          Juan Carlos
        </span>
      </h1>
      <p class="text-xl md:text-2xl text-gray-300 mb-8">
        Desarrollador Web Full-Stack especializado en Vue.js y .NET
      </p>
      <a 
        href="#projects" 
        class="bg-green-500 text-white font-bold py-3 px-8 rounded-lg text-lg hover:bg-green-600 transition-transform duration-300 transform hover:scale-105 inline-block"
      >
        Ver mis proyectos
      </a>
    </div>
  </section>
</template>

<style scoped>
/* Podemos añadir estilos específicos aquí si es necesario, 
   pero con Tailwind, a menudo este bloque puede quedar vacío. 
   Por ejemplo, un fondo un poco más dinámico: */
#hero {
  background-image: radial-gradient(circle at top, #1a202c 5%, #0f0f0f 70%);
}
</style>