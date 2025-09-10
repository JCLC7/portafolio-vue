//src/components/Navbar.vue

<script setup>
</script>

<template>
  <header class="bg-gray-900 fixed top-0 left-0 w-full z-50 border-b border-gray-700">
    <div class="container mx-auto flex justify-between items-center p-4">
      <div class="text-white text-2xl font-bold">
        <a href="#">Juan Carlos Dev</a> </div>
      <nav>
        <ul class="flex space-x-8">
          <li><a href="#about" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Sobre Mí</a></li>
          <li><a href="#projects" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Proyectos</a></li>
          <li><a href="#contact" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Contacto</a></li>
        </ul>
      </nav>
    </div>
  </header>
</template>