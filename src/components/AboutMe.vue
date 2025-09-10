// src/components/AboutMe.vue

<script setup>
// Lista de habilidades para mostrar en la sección. ¡Puedes modificarla!
const skills = [
  'HTML5', 'CSS3', 'JavaScript (ES6+)', 'Vue.js', 'React', 'Tailwind CSS',
  '.NET', 'C#', 'ASP.NET Core', 'SQL Server', 'Git', 'REST APIs'
];
</script>

<template>
  <section id="about" class="py-20 bg-gray-900">
    <div class="container mx-auto px-6 md:px-12">
      <h2 class="text-4xl font-extrabold text-center mb-12">
        Sobre Mí
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-12 items-center">
        <div class="md:col-span-1 flex justify-center">
          <img 
            src="https://via.placeholder.com/300" 
            alt="Foto de perfil"
            class="rounded-full w-60 h-60 md:w-72 md:h-72 object-cover border-4 border-green-400 shadow-lg"
          >
        </div>

        <div class="md:col-span-2">
          <p class="text-lg text-gray-300 leading-relaxed mb-6">
            ¡Hola! Soy un apasionado desarrollador web con experiencia en la creación de aplicaciones modernas y eficientes. Me encanta transformar ideas complejas en soluciones elegantes y funcionales. Mi curiosidad me impulsa a estar siempre aprendiendo nuevas tecnologías y mejorando mis habilidades.
          </p>
          <p class="text-lg text-gray-300 leading-relaxed mb-8">
            Disfruto trabajando tanto en el frontend, dando vida a interfaces de usuario con herramientas como Vue.js, como en el backend, construyendo lógicas de negocio robustas con el ecosistema de .NET.
          </p>

          <h3 class="text-2xl font-bold text-white mb-4">Mis Habilidades</h3>
          <div class="flex flex-wrap gap-3">
            <span 
              v-for="skill in skills" 
              :key="skill"
              class="bg-gray-700 text-green-400 font-medium py-2 px-4 rounded-md text-sm"
            >
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Agregamos una pequeña sombra de color para que la imagen resalte aún más */
img {
  box-shadow: 0 0 25px rgba(66, 184, 131, 0.4);
}
</style>