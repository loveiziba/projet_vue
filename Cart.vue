<template>
  <aside class="cart">

    <!-- En-tête -->
    <div class="cart-header">
      <h2>Panier</h2>
      <span class="cart-badge" v-if="cart.length > 0">
        {{ cart.reduce((s, i) => s + i.quantity, 0) }}
      </span>
    </div>

    <!-- Panier vide -->
    <div class="cart-empty" v-if="cart.length === 0">
      <div class="empty-icon">🛒</div>
      <p>Votre panier est vide</p>
      <span>Ajoutez des produits !</span>
    </div>

    <!-- Panier avec articles -->
    <div v-else class="cart-content">

      <div class="cart-items">
        <div class="cart-item" v-for="item in cart" :key="item.id">

          <!-- Miniature image -->
          <img
            :src="item.image"
            :alt="item.name"
            class="item-thumb"
          />

          <div class="item-info">
            <span class="item-name">{{ item.name }}</span>
            <span class="item-unit">{{ item.price }} FCFA / unité</span>
          </div>

          <div class="item-right">
            <span class="item-qty">×{{ item.quantity }}</span>
            <span class="item-subtotal">{{ item.price * item.quantity }} FCFA</span>
          </div>

        </div>
      </div>

      <div class="cart-divider"></div>

      <!-- Total -->
      <div class="cart-total">
        <span class="total-label">Total</span>
        <span class="total-amount">{{ total }} FCFA</span>
      </div>

      <!-- Bouton commander -->
      <button class="btn-order">
        Commander →
      </button>

      <!-- Bouton réinitialiser -->
      <!-- @click émet 'reset-cart' vers App.vue qui vide le tableau -->
      <button class="btn-reset" @click="$emit('reset-cart')">
        🗑 Vider le panier
      </button>

    </div>

  </aside>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({ cart: Array })

// On déclare l'événement qu'on peut émettre vers App.vue
defineEmits(['reset-cart'])

// Total calculé automatiquement quand le panier change
const total = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.price * item.quantity, 0)
})
</script>

<style scoped>
.cart {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  position: sticky;
  top: 1.5rem;
  box-shadow: var(--card-shadow);
}

/* En-tête */
.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.2rem 1.4rem 1rem;
  border-bottom: 1px solid var(--border);
}
.cart-header h2 {
  font-family: var(--font-titre);
  font-size: 1.3rem;
  color: var(--text-h);
}
.cart-badge {
  background: var(--accent);
  color: white;
  font-size: 0.72rem;
  font-weight: 700;
  padding: 3px 9px;
  border-radius: 100px;
}

/* Panier vide */
.cart-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 3rem 1.5rem;
  color: var(--text);
}
.empty-icon {
  font-size: 2.8rem;
  opacity: 0.35;
  margin-bottom: 4px;
}
.cart-empty p {
  font-weight: 600;
  color: var(--text-h);
  font-size: 0.95rem;
}
.cart-empty span {
  font-size: 0.82rem;
  opacity: 0.6;
}

/* Contenu */
.cart-content {
  padding: 1rem 1.4rem 1.4rem;
  display: flex;
  flex-direction: column;
  gap: 0;
}
.cart-items {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

/* Ligne article */
.cart-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  border-radius: var(--radius-sm);
  background: var(--accent-bg);
  transition: background 0.15s;
}
.cart-item:hover {
  background: var(--code-bg);
}

/* Miniature */
.item-thumb {
  width: 44px;
  height: 44px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
  background: var(--border);
}
.item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
}
.item-name {
  font-size: 0.87rem;
  font-weight: 600;
  color: var(--text-h);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.item-unit {
  font-size: 0.72rem;
  color: var(--text);
  opacity: 0.6;
}
.item-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
  flex-shrink: 0;
}
.item-qty {
  font-size: 0.72rem;
  color: var(--accent);
  font-weight: 600;
  background: var(--accent-bg);
  padding: 1px 7px;
  border-radius: 100px;
}
.item-subtotal {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-h);
}

/* Séparateur */
.cart-divider {
  height: 1px;
  background: var(--border);
  margin: 12px 0;
}

/* Total */
.cart-total {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 1rem;
}
.total-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text);
  font-weight: 500;
}
.total-amount {
  font-family: var(--font-titre);
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--text-h);
  letter-spacing: -0.03em;
}

/* Bouton commander */
.btn-order {
  width: 100%;
  background: #1a1025;
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  padding: 13px 20px;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  margin-bottom: 8px;
  transition: background 0.2s ease, transform 0.15s ease;
}
.btn-order:hover {
  background: var(--accent);
  transform: scale(1.01);
}
.btn-order:active {
  transform: scale(0.98);
}

/* Bouton réinitialiser */
.btn-reset {
  width: 100%;
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 10px 20px;
  font-size: 0.82rem;
  font-weight: 500;
  transition: all 0.2s ease;
}
.btn-reset:hover {
  border-color: #e53e3e;
  color: #e53e3e;
  background: rgba(229, 62, 62, 0.06);
}

@media (prefers-color-scheme: dark) {
  .btn-order { background: var(--accent); }
  .btn-order:hover { background: #9428e8; }
}
</style>