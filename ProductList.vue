<template>
  <section class="product-list">

    <!-- En-tête de section -->
    <div class="list-header">
      <h2>Nos Produits</h2>
      <span class="list-count">{{ products.length }} articles</span>
    </div>

    <!-- Grille des produits -->
    <!-- v-for -->
    <div class="list-grid">
      <ProductItem
        v-for="p in products"
        :key="p.id"
        :product="p"
        @add="emitAdd"
      />
    </div>

  </section>
</template>

<script setup>
import ProductItem from './ProductItem.vue'

// Props reçues depuis App.vue
const props = defineProps({
  products: Array
})

// Événement à remonter vers App.vue
const emit = defineEmits(['add-to-cart'])

// Relaie l'événement 'add' de ProductItem vers App.vue
function emitAdd(product) {
  emit('add-to-cart', product)
}
</script>

<style scoped>
.product-list {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

/* En-tête de la section */
.list-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  padding-bottom: 0.8rem;
  border-bottom: 1px solid var(--border);
}

.list-header h2 {
  font-family: var(--font-titre);
  font-size: 1.4rem;
  color: var(--text-h);
}

.list-count {
  font-size: 0.78rem;
  color: var(--text);
  opacity: 0.6;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

/* Grille des articles */
.list-grid {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
</style>