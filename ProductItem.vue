<template>
  <div class="product-card">

    <!-- Vraie image du produit -->
    <div class="product-img-wrap">
      <img
        :src="product.image"
        :alt="product.name"
        class="product-img"
        loading="lazy"
      />
    </div>

    <!-- Infos -->
    <div class="product-body">
      <h3 class="product-name">{{ product.name }}</h3>
      <p class="product-desc" v-if="product.desc">{{ product.desc }}</p>
      <div class="product-footer">
        <span class="product-price">{{ product.price }} FCFA</span>
        <button class="btn-add" @click="$emit('add', product)">
          <span class="btn-add-icon">+</span>
          Ajouter
        </button>
      </div>
    </div>

  </div>
</template>

<script setup>
defineProps({ product: Object })
defineEmits(['add'])
</script>

<style scoped>
.product-card {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 14px;
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}
.product-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--card-shadow-hover);
  border-color: var(--accent-border);
}

/* Image */
.product-img-wrap {
  width: 80px;
  height: 80px;
  border-radius: 10px;
  overflow: hidden;
  flex-shrink: 0;
  background: var(--code-bg);
}
.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}
.product-card:hover .product-img {
  transform: scale(1.08);
}

/* Infos */
.product-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}
.product-name {
  font-family: var(--font-titre);
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-h);
  line-height: 1.2;
}
.product-desc {
  font-size: 0.8rem;
  color: var(--text);
  opacity: 0.7;
  line-height: 1.4;
}
.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
}
.product-price {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-h);
  letter-spacing: -0.02em;
}

/* Bouton */
.btn-add {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--accent);
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  padding: 7px 14px;
  font-size: 0.82rem;
  font-weight: 600;
  transition: background 0.2s ease, transform 0.15s ease;
}
.btn-add:hover {
  background: #9428e8;
  transform: scale(1.04);
}
.btn-add:active {
  transform: scale(0.97);
}
.btn-add-icon {
  font-size: 1rem;
  font-weight: 300;
  line-height: 1;
}
</style>