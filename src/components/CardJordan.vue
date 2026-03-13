<template>
  <div class="card-container">
    <div class="sneaker-card">
      <!-- Imagem do tênis -->
      <div class="image-section">
        <div class="image-wrapper">
          <!-- Substitua este link pela imagem real do tênis -->
          <img
            alt="Sneaker Premium"
            class="sneaker-image"
            src="https://images.unsplash.com/photo-1549298916-b41d501d3772?w=800&q=80"
          >
        </div>

        <!-- Badge "New" -->
        <div class="badge">NEW</div>
      </div>

      <!-- Informações do produto -->
      <div class="info-section">
        <div class="brand">PREMIUM COLLECTION</div>
        <h2 class="product-name">Air Elite Minimalista</h2>
        <p class="description">
          Projetado para quem aprecia simplicidade e elegância.
          Fabricado com materiais de alta qualidade..
        </p>

        <!-- Cores disponíveis -->
        <div class="colors">
          <span class="color-label">Colors</span>
          <div class="color-options">
            <button
              v-for="cores in colors"
              :key="cores"
              class="color-dot"
              :class="{ 'active': selectCor === cores }"
              :style="{ background: cores }"
              @click="select(cores)"
            />
          </div>
        </div>

        <!-- Tamanhos -->
        <div class="sizes">
          <span class="size-label">Size</span>
          <div class="size-options">
            <button
              v-for="size in sizes"
              :key="size"
              class="size-btn"
              :class="{ 'size-btn': true, 'active': tamanhoSelecionado === size }"
              @click="add(size)"
            >
              {{ size }}
            </button>
          </div>
        </div>

        <!-- Preço e botão -->
        <div class="action-section">
          <div class="price-wrapper">
            <span class="price-label">Price</span>
            <div class="price">$299.00</div>
          </div>
          <button class="add-to-cart">
            <span>Add to Cart</span>
            <svg
              fill="none"
              height="20"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
              width="20"
            >
              <path d="M5 12h14M12 5l7 7-7 7" />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
  import { ref } from 'vue'

  const selectCor = ref()
  const colors = ref(['#1a1a1a', '#ffffff', '#8b7355'])
  const tamanhoSelecionado = ref(38)
  const sizes = [38, 40, 42, 44]

  function add (tamanho) {
    tamanhoSelecionado.value = tamanho
  }

  function select (corSelecionada) {
    selectCor.value = corSelecionada
  }

  </script>

<style scoped>
.card-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #f5f5f5 0%, #e8e8e8 100%);
}

.sneaker-card {
  width: 100%;
  max-width: 900px;
  background: #ffffff;
  border-radius: 24px;
  overflow: hidden;
  display: grid;
  grid-template-columns: 1fr 1fr;
  box-shadow:
    0 20px 60px rgba(0, 0, 0, 0.08),
    0 0 1px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.sneaker-card:hover {
  transform: translateY(-5px);
  box-shadow:
    0 30px 80px rgba(0, 0, 0, 0.12),
    0 0 1px rgba(0, 0, 0, 0.1);
}

/* Seção da imagem */
.image-section {
  position: relative;
  background: linear-gradient(135deg, #fafafa 0%, #f0f0f0 100%);
  padding: 0; /* Removido padding */
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.image-wrapper {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.sneaker-image {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Mudado de contain para cover */
  transition: transform 0.5s ease;
}

.sneaker-card:hover .sneaker-image {
  transform: scale(1.1); /* Aumenta ao hover */
}

.badge {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  background: rgba(26, 26, 26, 0.9);
  backdrop-filter: blur(10px);
  color: #fff;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 1px;
  z-index: 2;
}

/* Seção de informações */
.info-section {
  padding: 3rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 1.5rem;
}

.brand {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 2px;
  color: #999;
  text-transform: uppercase;
}

.product-name {
  font-size: 2.5rem;
  font-weight: 300;
  color: #1a1a1a;
  margin: 0;
  letter-spacing: -0.5px;
  line-height: 1.2;
}

.description {
  font-size: 0.95rem;
  color: #666;
  line-height: 1.6;
  margin: 0;
}

/* Cores */
.colors {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.color-label {
  font-size: 0.85rem;
  font-weight: 500;
  color: #333;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.color-options {
  display: flex;
  gap: 0.75rem;
}

.color-dot {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: 2px solid transparent;
  cursor: pointer;
  box-shadow: 1px 5px 6px 0.6px rgba(0, 0, 0, 0.673);
  transition: all 0.2s ease;
  position: relative;
}

.color-dot:hover {
  transform: scale(1.1);
}

.color-dot.active {

  border-color: #57eb81;
}

.color-dot.active::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

/* Tamanhos */
.sizes {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.size-label {
  font-size: 0.85rem;
  font-weight: 500;
  color: #333;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.size-options {
  display: flex;
  gap: 0.5rem;
}

.size-btn {
  padding: 0.75rem 1.25rem;
  border: 1px solid #e0e0e0;
  background: #fff;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 500;
  color: #666;
  cursor: pointer;
  transition: all 0.2s ease;
}

.size-btn:hover {
  border-color: #1a1a1a;
  color: #1a1a1a;
}

.size-btn.active {
  background: #1a1a1a;
  color: #fff;
  border-color: #1a1a1a;
}

/* Preço e ação */
.action-section {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-top: 1rem;
  gap: 1.5rem;
}

.price-wrapper {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.price-label {
  font-size: 0.75rem;
  font-weight: 500;
  color: #999;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.price {
  font-size: 2rem;
  font-weight: 300;
  color: #1a1a1a;
  letter-spacing: -0.5px;
}

.add-to-cart {
  background: #1a1a1a;
  color: #fff;
  border: none;
  padding: 1rem 2rem;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.add-to-cart:hover {
  background: #000;
  transform: translateX(5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.add-to-cart svg {
  transition: transform 0.3s ease;
}

.add-to-cart:hover svg {
  transform: translateX(3px);
}

/* Responsivo para mobile */
@media (max-width: 768px) {
  .card-container {
    padding: 1rem;
  }

  .sneaker-card {
    grid-template-columns: 1fr;
    max-width: 100%;
  }

  .image-section {
    padding: 0; /* Mantém sem padding */
    min-height: 400px; /* Altura mínima maior no mobile */
  }

  .info-section {
    padding: 2rem;
  }

  .product-name {
    font-size: 2rem;
  }

  .price {
    font-size: 1.75rem;
  }

  .action-section {
    flex-direction: column;
    align-items: stretch;
  }

  .add-to-cart {
    width: 100%;
    justify-content: center;
  }

  .size-options {
    flex-wrap: wrap;
  }
}

/* Animações extras */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.info-section > * {
  animation: fadeIn 0.6s ease-out;
  animation-fill-mode: both;
}

.brand { animation-delay: 0.1s; }
.product-name { animation-delay: 0.2s; }
.description { animation-delay: 0.3s; }
.colors { animation-delay: 0.4s; }
.sizes { animation-delay: 0.5s; }
.action-section { animation-delay: 0.6s; }
</style>
