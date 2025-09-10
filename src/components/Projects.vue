// src/components/Projects.vue

<script setup>
import { ref } from 'vue';

// Datos de los proyectos. ¡Reemplaza esto con tus propios proyectos!
const projects = ref([
  {
    id: 1,
    title: 'Nombre del Proyecto 1',
    imageUrl: 'https://via.placeholder.com/500x300/1a202c/ffffff?text=Proyecto+1',
    description: 'Una breve descripción de lo que hace este proyecto, los desafíos que enfrentaste y las soluciones que implementaste.',
    tags: ['Vue.js', 'Tailwind CSS', 'Vite'],
    githubUrl: '#', // Enlace a tu repositorio de GitHub
    liveUrl: '#',   // Enlace a la demo en vivo
  },
  {
    id: 2,
    title: 'Nombre del Proyecto 2',
    imageUrl: 'https://via.placeholder.com/500x300/1a202c/ffffff?text=Proyecto+2',
    description: 'Este es otro proyecto donde utilicé .NET para el backend, creando una API RESTful para gestionar los datos de la aplicación.',
    tags: ['Vue.js', '.NET Core', 'SQL Server'],
    githubUrl: '#',
    liveUrl: null, // Puedes dejarlo en null si no hay demo en vivo
  },
  {
    id: 3,
    title: 'Nombre del Proyecto 3',
    imageUrl: 'https://via.placeholder.com/500x300/1a202c/ffffff?text=Proyecto+3',
    description: 'Un proyecto enfocado en el diseño responsivo y las animaciones CSS para una experiencia de usuario fluida y atractiva.',
    tags: ['HTML5', 'CSS3', 'JavaScript'],
    githubUrl: '#',
    liveUrl: '#',
  },
]);
</script>

<template>
  <section id="projects" class="py-20 bg-gray-950">
    <div class="container mx-auto px-6 md:px-12">
      <h2 class="text-4xl font-extrabold text-center mb-12">
        Mis Proyectos
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
        <div 
          v-for="project in projects" 
          :key="project.id"
          class="bg-gray-800 rounded-lg overflow-hidden shadow-lg transform hover:-translate-y-2 transition-transform duration-300"
        >
          <img :src="project.imageUrl" :alt="project.title" class="w-full h-56 object-cover">
          
          <div class="p-6">
            <div class="flex flex-wrap gap-2 mb-4">
              <span v-for="tag in project.tags" :key="tag" class="text-xs bg-green-500/20 text-green-300 font-semibold px-3 py-1 rounded-full">
                {{ tag }}
              </span>
            </div>
            
            <h3 class="text-2xl font-bold text-white mb-3">{{ project.title }}</h3>
            <p class="text-gray-400 mb-6">{{ project.description }}</p>

            <div class="flex gap-4">
              <a :href="project.githubUrl" target="_blank" class="text-white font-semibold hover:underline">
                GitHub →
              </a>
              <a v-if="project.liveUrl" :href="project.liveUrl" target="_blank" class="text-white font-semibold hover:underline">
                Ver Demo →
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Un sutil brillo para las tarjetas */
.grid > div:hover {
  box-shadow: 0 0 30px rgba(66, 184, 131, 0.3);
}
</style>