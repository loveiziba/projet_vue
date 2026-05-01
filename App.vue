<template>
  <header class="app-header">
    <div class="header-inner">
      <div class="header-brand">
        <span class="brand-icon">✦</span>
        <h1>IZI BOUTIQUE</h1>
      </div>
      <p class="header-sub">Sélection de produits premium</p>
    </div>
    <div class="header-band">
      <span v-for="i in 10" :key="i">Livraison gratuite &nbsp;·&nbsp; Nouveautés &nbsp;·&nbsp; </span>
    </div>
  </header>

  <main class="app-main">
    <div class="container">

      <ProductList
        :products="products"
        @add-to-cart="addToCart"
      />

      <!-- On passe aussi la fonction resetCart au composant Cart -->
      <Cart :cart="cart" @reset-cart="resetCart" />

    </div>
  </main>

  <footer class="app-footer">
    <p>© 2025 IZI Boutique</p>
  </footer>
</template>

<script setup>
import { ref } from 'vue'
import ProductList from './components/ProductList.vue'
import Cart from './components/Cart.vue'

// Images Unsplash 
const products = ref([
  {
    id: 1,
    name: "Sac en cuir",
    price: 20000,
    image: "https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=400&q=80",
    desc: "Cuir véritable, coutures dorées"
  },
  {
    id: 2,
    name: "Chaussures",
    price: 5000,
    image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&q=80",
    desc: "Semelle confort, taille standard"
  },
  {
    id: 3,
    name: "Montre",
    price: 8000,
    image: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&q=80",
    desc: "Boîtier acier, verre saphir"
  },
  {
    id: 4,
    name: "Lunettes",
    price: 3500,
    image: "https://images.unsplash.com/photo-1572635196237-14b3f281503f?w=400&q=80",
    desc: "Protection UV400, monture légère"
  },
  {
    id: 5,
    name: "Portefeuille",
    price: 2500,
    image: "https://images.unsplash.com/photo-1627123424574-724758594e93?w=400&q=80",
    desc: "Slim, 6 emplacements carte"
  },
  {
    id: 6,
    name: "Ceinture",
    price: 1800,
    image: "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400&q=80",
    desc: "Cuir pleine fleur, boucle argentée"
  },
])

const cart = ref([])

// Ajoute un produit ou incrémente sa quantité
function addToCart(product) {
  const existing = cart.value.find(p => p.id === product.id)
  if (existing) {
    existing.quantity++ // déjà dans le panier ; on augmente
  } else {
    cart.value.push({ ...product, quantity: 1 }) // nouveau ; on ajoute
  }
}

// Vide complètement le panier
function resetCart() {
  cart.value = []
}
</script>

<style>
.app-header {
  background: #1a1025;
  color: white;
  overflow: hidden;
}
.header-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 2rem 2.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  text-align: center;
}
.header-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.header-brand h1 {
  color: #f5f0ff;
  font-family: var(--font-titre);
  font-size: clamp(2rem, 5vw, 3rem);
  letter-spacing: -0.03em;
}
.brand-icon {
  font-size: 1.8rem;
  color: var(--accent);
  animation: spin-slow 8s linear infinite;
}
@keyframes spin-slow {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
.header-sub {
  color: #9985b3;
  font-size: 0.9rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  font-weight: 300;
}
.header-band {
  border-top: 1px solid #2a1f38;
  padding: 10px 0;
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  color: #4a3a5c;
  white-space: nowrap;
  overflow: hidden;
  display: flex;
  animation: band-scroll 25s linear infinite;
  text-transform: uppercase;
}
@keyframes band-scroll {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
.app-main {
  padding: 2.5rem 0 4rem;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 2rem;
  align-items: start;
}
@media (max-width: 860px) {
  .container { grid-template-columns: 1fr; }
}
.app-footer {
  text-align: center;
  padding: 1.5rem;
  border-top: 1px solid var(--border);
  font-size: 0.8rem;
  color: var(--text);
  opacity: 0.6;
}
</style>