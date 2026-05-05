<template>
  <div
    class="relative w-full h-[550px] perspective-1000 cursor-pointer group"
  >
    <div
      class="w-full h-full duration-700 transform-style-3d transition-transform shadow-2xl rounded-3xl"
      :class="{ 'rotate-y-180': isFlipped, 'group-hover:-translate-y-2': !isFlipped }"
    >
      <!-- Front Side -->
      <div
        class="absolute w-full h-full backface-hidden rounded-3xl flex flex-col p-6 border border-white/5 overflow-hidden bg-[#121212] holo-foil"
        :class="{ 'pointer-events-none': isFlipped }"
        @click="toggleFlip"
      >
        <!-- Top bar: ID only -->
        <div class="flex justify-end items-center z-10 mb-2">
          <span class="font-bold tracking-widest text-lg bg-gradient-to-r from-yellow-400 via-amber-300 to-yellow-500 bg-clip-text text-transparent drop-shadow-sm">#{{ formatId(pokemon.id) }}</span>
        </div>

        <!-- Glow Effect behind Pokemon -->
        <div 
          class="absolute top-1/3 left-1/2 -translate-x-1/2 -translate-y-1/2 w-48 h-48 rounded-full blur-[60px] opacity-60 pointer-events-none"
          :style="{ backgroundColor: typeColor }"
        ></div>

        <!-- Image -->
        <div class="flex-grow flex items-center justify-center z-10 mt-6 mb-4 floating-pokemon">
          <img
            v-if="pokemon.sprites.other['official-artwork'].front_default"
            :src="pokemon.sprites.other['official-artwork'].front_default"
            :alt="pokemon.name"
            class="w-56 h-56 object-contain drop-shadow-[0_10px_20px_rgba(0,0,0,0.5)] z-10 scale-110"
          />
          <img
            v-else
            :src="pokemon.sprites.front_default"
            :alt="pokemon.name"
            class="w-48 h-48 object-contain drop-shadow-xl z-10"
          />
        </div>

        <!-- Info Section -->
        <div class="z-10 flex flex-col items-center mt-auto pb-4">
          <h2 class="text-4xl font-bold text-white capitalize tracking-wide mb-4">{{ pokemon.name }}</h2>
          
          <div class="flex gap-4 mb-6">
            <span
              v-for="typeInfo in pokemon.types"
              :key="typeInfo.type.name"
              class="text-sm font-bold uppercase tracking-widest drop-shadow-md"
              :style="{ color: typeColor }"
            >
              {{ typeInfo.type.name }}
            </span>
          </div>

          <p class="text-gray-300 text-sm text-center leading-relaxed italic px-2">
            "{{ description || '...' }}"
          </p>
        </div>
      </div>

      <!-- Back Side (Details & Tabs) -->
      <div
        class="absolute w-full h-full backface-hidden rounded-3xl rotate-y-180 flex flex-col p-6 bg-[#121212] border border-white/5 overflow-hidden"
        :class="{ 'pointer-events-none': !isFlipped }"
      >
        <div class="flex justify-between items-center mb-4">
          <button @click="toggleFlip" class="text-gray-400 hover:text-white transition-colors cursor-pointer p-1 rounded-lg hover:bg-white/10" title="Volver">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
          </button>
          <span class="text-white/80 font-bold tracking-widest text-sm capitalize">{{ pokemon.name }}</span>
          <span class="font-bold text-sm bg-gradient-to-r from-yellow-400 via-amber-300 to-yellow-500 bg-clip-text text-transparent">#{{ formatId(pokemon.id) }}</span>
        </div>

        <div class="flex-grow flex flex-col gap-4 relative z-30">
          <!-- Navigation Tabs -->
          <div class="flex justify-between border-b border-white/10 pb-2 mb-2 relative z-50 pointer-events-auto">
            <button 
              @click.prevent.stop="activeTab = 'stats'"
              class="text-sm font-bold pb-2 transition-colors duration-200 relative z-50 cursor-pointer"
              :class="activeTab === 'stats' ? 'text-white border-b-2 border-white' : 'text-gray-500 hover:text-gray-300'"
            >Stats</button>
            <button 
              @click.prevent.stop="activeTab = 'evolutions'"
              class="text-sm font-bold pb-2 transition-colors duration-200 relative z-50 cursor-pointer"
              :class="activeTab === 'evolutions' ? 'text-white border-b-2 border-white' : 'text-gray-500 hover:text-gray-300'"
            >Evolutions</button>
            <button 
              @click.prevent.stop="activeTab = 'moves'"
              class="text-sm font-bold pb-2 transition-colors duration-200 relative z-50 cursor-pointer"
              :class="activeTab === 'moves' ? 'text-white border-b-2 border-white' : 'text-gray-500 hover:text-gray-300'"
            >Moves</button>
          </div>

          <!-- TAB CONTENT: STATS -->
          <div v-if="activeTab === 'stats'" class="space-y-3 h-full flex flex-col">
            <div class="flex items-center text-xs" v-for="stat in ['hp', 'attack', 'defense', 'speed']" :key="stat">
              <span class="w-16 text-gray-400 uppercase font-bold">{{ stat === 'hp' ? 'HP' : stat.substring(0, 3) }}</span>
              <span class="w-8 text-white font-bold text-right mr-3">{{ getStat(stat) }}</span>
              <!-- Stat Bar -->
              <div class="flex-grow h-2 bg-gray-800 rounded-full overflow-hidden flex">
                <div 
                  class="h-full rounded-full transition-all duration-[1500ms] ease-out" 
                  :style="{ 
                    width: showStats ? `${Math.min(getStat(stat) / 1.5, 100)}%` : '0%', 
                    backgroundColor: typeColor 
                  }"
                ></div>
              </div>
            </div>

            <!-- Small Sprites & Abilities -->
            <div class="mt-auto pt-4 border-t border-white/10">
              <div class="flex items-center justify-between">
                <div class="flex gap-2">
                  <img :src="pokemon.sprites.front_default" class="w-12 h-12 bg-white/5 rounded-lg" />
                  <img v-if="pokemon.sprites.back_default" :src="pokemon.sprites.back_default" class="w-12 h-12 bg-white/5 rounded-lg" />
                </div>
                <div class="flex flex-col items-end gap-1">
                  <span
                    v-for="abilityInfo in pokemon.abilities"
                    :key="abilityInfo.ability.name"
                    class="px-2 py-0.5 bg-white/10 text-gray-300 rounded text-[10px] capitalize"
                  >
                    {{ abilityInfo.ability.name.replace('-', ' ') }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- TAB CONTENT: EVOLUTIONS -->
          <div v-if="activeTab === 'evolutions'" class="h-full flex flex-col items-center justify-center relative w-full" @click.stop>
            <div v-if="!evolutionChain.length" class="text-center text-gray-500 text-sm mt-8">
              Cargando evoluciones...
            </div>
            <div v-else class="w-full flex items-center justify-center relative">
              <!-- Left Arrow -->
              <button 
                @click.prevent.stop="prevEvo" 
                class="absolute left-0 text-gray-400 hover:text-white transition-all disabled:opacity-20 p-2 bg-white/5 hover:bg-white/10 rounded-full z-20 cursor-pointer active:scale-95"
                :disabled="currentEvoIndex === 0"
              >
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M15 19l-7-7 7-7"></path></svg>
              </button>

              <!-- Evolution Display -->
              <div class="flex flex-col items-center flex-grow px-2 z-10 pointer-events-none">
                <div class="relative mb-6 mt-2">
                  <div class="absolute inset-0 rounded-full blur-[40px] opacity-50 scale-150 pointer-events-none" :style="{ backgroundColor: typeColor }"></div>
                  <img :src="evolutionChain[currentEvoIndex].image" :alt="evolutionChain[currentEvoIndex].name" class="w-44 h-44 object-contain drop-shadow-[0_10px_20px_rgba(0,0,0,0.6)] relative z-10" />
                </div>
                <span class="text-white font-extrabold capitalize text-xl tracking-wide drop-shadow-md">{{ evolutionChain[currentEvoIndex].name }}</span>
                <span class="text-white/60 text-[10px] font-bold tracking-widest uppercase mt-2 px-3 py-1 rounded-full border border-white/10 bg-white/5">
                  {{ currentEvoIndex === 0 ? 'Forma Base' : `Evolución ${currentEvoIndex}` }}
                </span>
              </div>

              <!-- Right Arrow -->
              <button 
                @click.prevent.stop="nextEvo" 
                class="absolute right-0 text-gray-400 hover:text-white transition-all disabled:opacity-20 p-2 bg-white/5 hover:bg-white/10 rounded-full z-20 cursor-pointer active:scale-95"
                :disabled="currentEvoIndex === evolutionChain.length - 1"
              >
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M9 5l7 7-7 7"></path></svg>
              </button>
            </div>
          </div>

          <!-- TAB CONTENT: MOVES -->
          <div v-if="activeTab === 'moves'" class="h-full overflow-y-auto no-scrollbar pb-2">
            <div class="grid grid-cols-2 gap-2">
              <div 
                v-for="(moveInfo, index) in pokemon.moves.slice(0, 14)" 
                :key="moveInfo.move.name"
                class="bg-white/5 border border-white/10 rounded-lg py-2 px-3 flex items-center justify-center text-center shadow-sm"
              >
                <span class="text-gray-300 font-semibold text-xs capitalize">{{ moveInfo.move.name.replace('-', ' ') }}</span>
              </div>
            </div>
            <p v-if="pokemon.moves.length > 14" class="text-center text-gray-500 text-[10px] mt-4">
              + {{ pokemon.moves.length - 14 }} movimientos más...
            </p>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'PokemonCard',
  props: {
    pokemon: {
      type: Object,
      required: true,
    },
  },
  data() {
    return {
      isFlipped: false,
      showStats: false,
      activeTab: 'stats',
      description: '',
      evolutionChain: [],
      currentEvoIndex: 0,
      typeColors: {
        normal: '#A8A77A',
        fire: '#EE8130',
        water: '#6390F0',
        electric: '#F7D02C',
        grass: '#7AC74C',
        ice: '#96D9D6',
        fighting: '#C22E28',
        poison: '#A33EA1',
        ground: '#E2BF65',
        flying: '#A98FF3',
        psychic: '#F95587',
        bug: '#A6B91A',
        rock: '#B6A136',
        ghost: '#735797',
        dragon: '#6F35FC',
        dark: '#705848',
        steel: '#B7B7CE',
        fairy: '#D685AD',
      },
    };
  },
  computed: {
    typeColor() {
      const primaryType = this.pokemon.types[0]?.type.name;
      return this.typeColors[primaryType] || '#777777';
    },
  },
  mounted() {
    this.fetchDescription();
  },
  methods: {
    fetchDescription() {
      if (this.pokemon.species && this.pokemon.species.url) {
        axios.get(this.pokemon.species.url)
          .then((response) => {
            const entries = response.data.flavor_text_entries;
            const spanishEntry = entries.find((entry) => entry.language.name === 'es');
            if (spanishEntry) {
              this.description = spanishEntry.flavor_text.replace(/\n|\f|\r/g, ' ');
            } else {
              const englishEntry = entries.find((entry) => entry.language.name === 'en');
              if (englishEntry) {
                this.description = englishEntry.flavor_text.replace(/\n|\f|\r/g, ' ');
              } else {
                this.description = 'Sin descripción disponible.';
              }
            }

            // Fetch evolution chain using the species data
            if (response.data.evolution_chain && response.data.evolution_chain.url) {
              this.fetchEvolutions(response.data.evolution_chain.url);
            }
          })
          .catch((error) => {
            console.error("Error fetching species description:", error);
            this.description = 'Descripción no disponible.';
          });
      }
    },
    fetchEvolutions(url) {
      axios.get(url)
        .then((response) => {
          const chain = [];
          let currentEvo = response.data.chain;
          
          // Recorrer la cadena de evolución iterativamente
          while (currentEvo) {
            // Extraer el ID de la URL de la especie (ej: "https://pokeapi.co/api/v2/pokemon-species/1/")
            const urlParts = currentEvo.species.url.split('/');
            const id = urlParts[urlParts.length - 2];
            
            chain.push({
              name: currentEvo.species.name,
              id: id,
              // Usar el ID para construir la URL de la imagen del sprite oficial
              image: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/${id}.png`
            });
            
            currentEvo = currentEvo.evolves_to[0]; // Tomamos la primera rama por simplicidad
          }
          this.evolutionChain = chain;
          // Set initial index to the evolution after the base form if it exists, otherwise base form
          this.currentEvoIndex = chain.length > 1 ? 1 : 0;
        })
        .catch((error) => {
          console.error("Error fetching evolution chain:", error);
        });
    },
    prevEvo() {
      if (this.currentEvoIndex > 0) {
        this.currentEvoIndex--;
      }
    },
    nextEvo() {
      if (this.currentEvoIndex < this.evolutionChain.length - 1) {
        this.currentEvoIndex++;
      }
    },
    toggleFlip() {
      this.isFlipped = !this.isFlipped;
      if (this.isFlipped && this.activeTab === 'stats') {
        // Retrasar la animación un poco para que se vea justo cuando gira
        setTimeout(() => {
          this.showStats = true;
        }, 300);
      } else {
        // Resetear para poder volver a animar la próxima vez
        this.showStats = false;
      }
    },
    getStat(statName) {
      if (!this.pokemon.stats) return 0;
      const stat = this.pokemon.stats.find((s) => s.stat.name === statName);
      return stat ? stat.base_stat : 0;
    },
    formatId(id) {
      return String(id).padStart(3, '0');
    }
  },
};
</script>

<style scoped>
/* Las clases perspective-1000, transform-style-3d, backface-hidden y rotate-y-180 están en style.css */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;  /* IE and Edge */
  scrollbar-width: none;  /* Firefox */
}
</style>
