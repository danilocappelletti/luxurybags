<script setup lang="ts">
import { computed } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import products from '../products.json';

const route = useRoute();
const router = useRouter();

const productIndex = computed(() => Number(route.params.id));
const product = computed(() => {
  const index = productIndex.value;
  if (index >= 0 && index < products.length) {
    return products[index];
  }
  return null;
});

const goBack = () => {
  router.push('/');
};
</script>

<template>
  <div class="min-h-screen bg-white flex flex-col">
    <!-- Navigation -->
    <nav class="p-6 absolute top-0 left-0 z-10">
      <button 
        @click="goBack" 
        class="text-gray-500 hover:text-black transition-colors duration-300 uppercase tracking-widest text-xs flex items-center gap-2"
      >
        <span class="text-lg">&larr;</span> Back
      </button>
    </nav>

    <div v-if="product" class="flex-grow flex flex-col items-center justify-center p-8 animate-fade-in">
      <!-- Image Section -->
      <div class="w-full max-w-4xl h-[60vh] flex items-center justify-center mb-12 relative group">
        <div class="absolute inset-0 bg-gray-50 opacity-0 group-hover:opacity-100 transition-opacity duration-700 rounded-full blur-3xl -z-10 transform scale-75"></div>
        <img 
          v-if="product.image" 
          :src="product.image" 
          :alt="product.brand" 
          class="max-w-full max-h-full object-contain drop-shadow-xl transform transition-transform duration-700 hover:scale-105"
        />
        <div v-else class="text-gray-300 text-2xl font-light tracking-widest">IMAGE NOT AVAILABLE</div>
      </div>

      <!-- Info Section -->
      <div class="text-center max-w-2xl mx-auto space-y-6">
        <h1 class="font-serif text-5xl md:text-7xl text-gray-900 tracking-tight">
          {{ product.brand }}
        </h1>
        
        <div class="w-16 h-0.5 bg-black mx-auto opacity-20"></div>

        <p class="text-xl text-gray-600 font-light tracking-wide">
          {{ product.price }}
        </p>

        <div class="pt-8 text-gray-400 text-sm tracking-widest uppercase">
          Authentic Collection
        </div>
      </div>
    </div>

    <div v-else class="flex-grow flex flex-col items-center justify-center">
      <h2 class="text-2xl font-serif mb-4">Product not found</h2>
      <button @click="goBack" class="text-sm underline">Return Home</button>
    </div>
  </div>
</template>

<style scoped>
.animate-fade-in {
  animation: fadeIn 1s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>