// src/components/ContactForm.vue

<script setup>
import { ref } from 'vue';

// 1. Accedemos a la variable de entorno
const formspreeEndpoint = import.meta.env.VITE_FORMSPREE_ENDPOINT;

const formStatus = ref({
  submitted: false,
  success: false,
  message: '',
});

async function handleSubmit(event) {
  const form = event.target;
  const data = new FormData(form);
  
  try {
    const response = await fetch(formspreeEndpoint, {
      method: 'POST',
      body: data,
      headers: {
        'Accept': 'application/json'
      }
    });

    if (response.ok) {
      formStatus.value = { submitted: true, success: true, message: '¡Gracias por tu mensaje! Te responderé pronto.' };
      form.reset();
    } else {
      const errorData = await response.json();
      const errorMessage = errorData.errors?.map(e => e.message).join(', ') || 'Oops! Hubo un problema al enviar el formulario.';
      formStatus.value = { submitted: true, success: false, message: errorMessage };
    }
  } catch (error) {
    formStatus.value = { submitted: true, success: false, message: 'Oops! Hubo un problema de red.' };
  }
}
</script>

<template>
  <section id="contact" class="py-20 bg-gray-900">
    <div class="container mx-auto px-6 md:px-12 text-center">
      <h2 class="text-4xl font-extrabold mb-4">
        Hablemos
      </h2>
      <p class="text-lg text-gray-400 mb-10 max-w-2xl mx-auto">
        ¿Tienes alguna pregunta, una propuesta o simplemente quieres saludar? Adelante.
      </p>

      <form 
        :action="formspreeEndpoint"
        method="POST"
        @submit.prevent="handleSubmit"
        class="max-w-xl mx-auto text-left"
      >
        <div class="mb-5">
          <label for="name" class="block mb-2 text-sm font-medium text-gray-300">Tu nombre</label>
          <input 
            type="text" 
            name="name" 
            id="name" 
            class="bg-gray-700 border border-gray-600 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full p-2.5" 
            placeholder="John Doe"
            required
          >
        </div>
        
        <div class="mb-5">
          <label for="email" class="block mb-2 text-sm font-medium text-gray-300">Tu email</label>
          <input 
            type="email" 
            name="email" 
            id="email" 
            class="bg-gray-700 border border-gray-600 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full p-2.5" 
            placeholder="nombre@dominio.com"
            required
          >
        </div>

        <div class="mb-8">
          <label for="message" class="block mb-2 text-sm font-medium text-gray-300">Tu mensaje</label>
          <textarea 
            name="message" 
            id="message" 
            rows="4" 
            class="bg-gray-700 border border-gray-600 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full p-2.5"
            placeholder="Escribe tu mensaje aquí..."
            required
          ></textarea>
        </div>

        <div class="text-center">
          <button 
            type="submit" 
            class="bg-green-500 text-white font-bold py-3 px-8 rounded-lg text-lg hover:bg-green-600 transition-transform duration-300 transform hover:scale-105"
          >
            Enviar Mensaje
          </button>
        </div>
      </form>
      
      <div v-if="formStatus.submitted" 
           :class="formStatus.success ? 'text-green-400' : 'text-red-400'"
           class="mt-6 text-lg font-semibold"
      >
        {{ formStatus.message }}
      </div>
    </div>
  </section>
</template>