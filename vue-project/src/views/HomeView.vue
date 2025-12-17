<script setup lang="ts">
import { ref, computed } from 'vue';
import products from '../products.json';
import { useRouter } from 'vue-router';

// Define the interface for type safety
interface Product {
  image: string | null;
  brand: string;
  price: string | null;
}

const router = useRouter();
const allProducts: Product[] = products;

// State for filters
const searchQuery = ref('');
const selectedBrand = ref('');
const sortOrder = ref('');

// Extract unique brands
const uniqueBrands = computed(() => {
  const brands = new Set(allProducts.map(p => p.brand).filter(b => b));
  return Array.from(brands).sort();
});

// Helper to parse price string to number
const parsePrice = (priceStr: string | null): number => {
  if (!priceStr) return 0;
  let clean = priceStr.replace('€', '').trim();
  clean = clean.replace(/,/g, '');
  return parseFloat(clean);
};

// Computed filtered items
const filteredItems = computed(() => {
  let items = allProducts.map((product, index) => ({ ...product, originalIndex: index }));

  // Filter by Brand
  if (selectedBrand.value) {
    items = items.filter(p => p.brand === selectedBrand.value);
  }

  // Filter by Search
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    items = items.filter(p => p.brand.toLowerCase().includes(query));
  }

  // Sort
  if (sortOrder.value) {
    items.sort((a, b) => {
      const priceA = parsePrice(a.price);
      const priceB = parsePrice(b.price);
      return sortOrder.value === 'asc' ? priceA - priceB : priceB - priceA;
    });
  }

  return items;
});

const clearFilters = () => {
  searchQuery.value = '';
  selectedBrand.value = '';
  sortOrder.value = '';
};

const goToProduct = (index: number) => {
  router.push({ name: 'product', params: { id: index } });
};
</script>

<template>
  <div class="home-container">
    <header class="site-header">
      <div class="logo">LUXURY BAGS</div>
      <nav class="filters">
        <div class="filter-group">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="Search collection..." 
            class="search-input"
          />
        </div>
        
        <div class="filter-group">
          <select v-model="selectedBrand" class="filter-select">
            <option value="">All Brands</option>
            <option v-for="brand in uniqueBrands" :key="brand" :value="brand">
              {{ brand }}
            </option>
          </select>
        </div>

        <div class="filter-group">
          <select v-model="sortOrder" class="filter-select">
            <option value="">Sort by</option>
            <option value="asc">Price: Low to High</option>
            <option value="desc">Price: High to Low</option>
          </select>
        </div>

        <button @click="clearFilters" class="clear-btn">Clear</button>
      </nav>
    </header>
    
    <main class="main-content">
      <div class="results-count">
        {{ filteredItems.length }} EXCLUSIVE ITEMS
      </div>

      <div class="product-grid">
        <div 
          v-for="product in filteredItems" 
          :key="product.originalIndex" 
          class="product-card"
          @click="goToProduct(product.originalIndex)"
        >
          <div class="image-wrapper">
            <img 
              v-if="product.image" 
              :src="product.image" 
              :alt="product.brand" 
              loading="lazy"
            />
            <div v-else class="no-image">Image Not Available</div>
          </div>
          <div class="product-details">
            <h2 class="brand-name">{{ product.brand }}</h2>
            <p class="price">{{ product.price }}</p>
          </div>
        </div>
      </div>
      
      <div v-if="filteredItems.length === 0" class="no-results">
        <p>No items found matching your criteria.</p>
      </div>
    </main>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Lato:wght@300;400&display=swap');

.home-container {
  font-family: 'Lato', sans-serif;
  min-height: 100vh;
}

.site-header {
  padding: 40px 20px;
  text-align: center;
  border-bottom: 1px solid #f0f0f0;
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.95);
  z-index: 100;
  backdrop-filter: blur(5px);
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  letter-spacing: 3px;
  margin-bottom: 30px;
  font-weight: 700;
  color: #1a1a1a;
}

.filters {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
}

.filter-select, .search-input {
  padding: 10px 15px;
  border: 1px solid #e0e0e0;
  background: white;
  font-family: 'Lato', sans-serif;
  font-size: 0.9rem;
  min-width: 200px;
  outline: none;
  transition: border-color 0.3s;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.filter-select:focus, .search-input:focus {
  border-color: #000;
}

.clear-btn {
  background: none;
  border: none;
  border-bottom: 1px solid transparent;
  cursor: pointer;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  padding: 5px;
  transition: border-color 0.3s;
}

.clear-btn:hover {
  border-color: #000;
}

.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
}

.results-count {
  text-align: center;
  font-size: 0.8rem;
  letter-spacing: 2px;
  color: #666;
  margin-bottom: 40px;
  text-transform: uppercase;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 40px;
}

.product-card {
  display: flex;
  flex-direction: column;
  transition: opacity 0.3s;
  cursor: pointer;
}

.product-card:hover {
  opacity: 0.8;
}

.image-wrapper {
  height: 400px;
  background-color: #fcfcfc;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  overflow: hidden;
}

.image-wrapper img {
  max-width: 90%;
  max-height: 90%;
  object-fit: contain;
  transition: transform 0.5s ease;
}

.product-card:hover .image-wrapper img {
  transform: scale(1.05);
}

.product-details {
  text-align: center;
}

.brand-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.1rem;
  margin: 0 0 8px 0;
  color: #000;
  letter-spacing: 0.5px;
}

.price {
  font-size: 0.95rem;
  color: #555;
  margin: 0;
  font-weight: 300;
}

.no-image {
  color: #ccc;
  font-weight: 300;
  letter-spacing: 1px;
}

.no-results {
  text-align: center;
  padding: 60px;
  color: #666;
  font-size: 1.2rem;
}

@media (max-width: 768px) {
  .filters {
    flex-direction: column;
    gap: 10px;
  }
  
  .filter-select, .search-input {
    width: 100%;
  }
}
</style>