<template>
  <div class="min-h-screen bg-[#0a0a0a] text-white font-sans p-6 transition-colors duration-300">
    <div class="max-w-6xl mx-auto">
      <header class="text-center mb-10">
        <h1 class="text-5xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-red-500 to-orange-400 mb-2 drop-shadow-sm">Pokédex</h1>
        <p class="text-gray-400 text-lg font-medium">Busca Pokémon por su tipo</p>
      </header>

      <!-- Controles -->
      <div class="flex justify-center mb-10 relative z-10">
        <div class="w-full max-w-md">
          <label for="type-select" class="block text-sm font-bold text-gray-300 mb-2 ml-1">
            Selecciona un tipo de Pokémon
          </label>
          <div class="relative">
            <select
              id="type-select"
              v-model="selectedType"
              @change="fetchPokemons"
              :disabled="isLoading"
              class="block w-full px-5 py-3 bg-[#1a1a1a] border border-white/10 rounded-xl shadow-md focus:outline-none focus:ring-2 focus:ring-red-500 focus:border-red-500 disabled:opacity-50 disabled:cursor-not-allowed capitalize appearance-none transition-all duration-200 text-white font-medium text-lg cursor-pointer"
            >
              <option value="" disabled>Elige un elemento...</option>
              <option v-for="type in types" :key="type" :value="type">
                {{ type }}
              </option>
            </select>
            <!-- Custom Arrow Icon -->
            <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-4 text-gray-500">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </div>
          </div>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="isLoading" class="flex flex-col items-center justify-center py-16 transition-opacity duration-300">
        <div class="relative w-16 h-16">
          <div class="absolute inset-0 border-4 border-gray-200 rounded-full"></div>
          <div class="absolute inset-0 border-4 border-red-500 border-t-transparent rounded-full animate-spin"></div>
        </div>
        <p class="mt-6 text-gray-600 font-semibold text-lg animate-pulse">Capturando Pokémon...</p>
      </div>

      <!-- Error Message -->
      <div v-else-if="error" class="bg-red-50 border-l-4 border-red-500 p-5 rounded-r-xl shadow-md mb-8 transform transition-all duration-300">
        <div class="flex items-center gap-3">
          <svg class="w-6 h-6 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
          <div>
            <p class="font-bold text-red-800">¡Ups! Algo salió mal</p>
            <p class="text-red-700 mt-1">{{ error }}</p>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-else-if="!selectedType && pokemons.length === 0" class="text-center py-20 text-gray-400 transform transition-all duration-500">
        <svg class="mx-auto w-16 h-16 mb-4 text-gray-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path></svg>
        <p class="text-xl font-medium">Selecciona un tipo para explorar.</p>
      </div>
      
      <!-- No Results -->
      <div v-else-if="selectedType && pokemons.length === 0" class="text-center py-20 text-gray-400">
        <p class="text-xl font-medium">No se encontraron Pokémon de este tipo.</p>
      </div>

      <!-- Grid de Pokémon -->
      <div v-else class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-8">
        <!-- TransitionGroup could be used here for entry animations -->
        <PokemonCard
          v-for="(pokemon, index) in pokemons"
          :key="pokemon.id"
          :pokemon="pokemon"
          class="animate-fade-in-up"
          :style="{ animationDelay: `${index * 50}ms` }"
        />
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import PokemonCard from './components/PokemonCard.vue';

export default {
  name: 'App',
  components: {
    PokemonCard,
  },
  data() {
    return {
      selectedType: '',
      // Tipos disponibles en la PokéAPI
      types: [
        'normal', 'fire', 'water', 'electric', 'grass', 'ice',
        'fighting', 'poison', 'ground', 'flying', 'psychic', 'bug',
        'rock', 'ghost', 'dragon', 'dark', 'steel', 'fairy'
      ],
      pokemons: [],
      isLoading: false,
      error: null,
    };
  },
  methods: {
    fetchPokemons() {
      if (!this.selectedType) return;
      
      this.isLoading = true;
      this.error = null;
      this.pokemons = [];

      // Primera petición: Obtener lista de Pokémon por tipo
      // Usando Axios con promesas (.then/.catch) según los requerimientos
      axios.get(`https://pokeapi.co/api/v2/type/${this.selectedType}`)
        .then((response) => {
          // Extraemos los primeros 12 Pokémon para mostrarlos
          const pokemonData = response.data.pokemon;
          const first12 = pokemonData.slice(0, 12);
          
          if (first12.length === 0) {
            this.isLoading = false;
            return;
          }

          // Creamos un array de peticiones pendientes (promesas)
          // Segunda petición: Detalles de cada Pokémon individual
          const detailRequests = first12.map((p) => axios.get(p.pokemon.url));

          // Retornamos Promise.all para esperar a que todas las peticiones terminen
          return Promise.all(detailRequests);
        })
        .then((responses) => {
          if (responses) {
            // Asignamos los datos obtenidos al array reactivo para renderizar la grilla
            this.pokemons = responses.map((res) => res.data);
          }
        })
        .catch((error) => {
          console.error("Error al obtener Pokémon:", error);
          this.error = "Hubo un problema de conexión al cargar los datos de la PokéAPI. Por favor intenta de nuevo.";
        })
        .finally(() => {
          // Finaliza el estado de carga al terminar, con éxito o error
          this.isLoading = false;
        });
    },
  },
};
</script>

<style>
/* Custom animations */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fadeInUp 0.5s ease-out forwards;
  opacity: 0;
}
</style>
