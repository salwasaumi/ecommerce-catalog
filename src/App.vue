<template>
  <div id="app">
    <div class="container">
      <h1>🛍️ Product Viewer</h1>

      <div v-if="loading">Loading product...</div>
      <div v-else>
        <div v-if="error" class="error">{{ error }}</div>

        <div v-else class="product-card" :class="categoryClass">
          <img :src="product.image" alt="Product Image" class="product-image" />
          <h2>{{ product.title }}</h2>
          <p class="price">$ {{ product.price }}</p>
          <p class="desc">{{ product.description }}</p>
          <p class="category">Category: {{ product.category }}</p>
        </div>
      </div>

      <button @click="nextProduct">Next Product</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      product: {},
      loading: true,
      error: null,
      currentId: 1,
    };
  },
  computed: {
    categoryClass() {
      if (this.product.category?.includes("men")) return "men";
      if (this.product.category?.includes("women")) return "women";
      return "unavailable";
    },
  },
  methods: {
    async fetchProduct() {
      this.loading = true;
      this.error = null;
      try {
        const res = await fetch(`https://fakestoreapi.com/products/${this.currentId}`);
        if (!res.ok) throw new Error("Product not found");
        this.product = await res.json();
      } catch (err) {
        this.error = err.message;
      } finally {
        this.loading = false;
      }
    },
    nextProduct() {
      this.currentId = this.currentId < 20 ? this.currentId + 1 : 1;
      this.fetchProduct();
    },
  },
  mounted() {
    this.fetchProduct();
  },
};
</script>

<style>
body {
  background: #f5f6fa;
  font-family: 'Segoe UI', sans-serif;
  margin: 0;
  padding: 0;
}

.container {
  text-align: center;
  padding: 30px;
}

.product-card {
  background: white;
  padding: 20px;
  border-radius: 20px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.1);
  margin: 20px auto;
  width: 400px;
  transition: 0.3s;
}

.product-card img {
  width: 200px;
  border-radius: 10px;
}

.price {
  color: #27ae60;
  font-weight: bold;
}

button {
  padding: 10px 20px;
  background: #3498db;
  border: none;
  color: white;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #2980b9;
}

/* Warna untuk kategori */
.men { border-top: 8px solid #3498db; }
.women { border-top: 8px solid #e84393; }
.unavailable { border-top: 8px solid #95a5a6; }

.error {
  color: red;
  font-weight: bold;
}
</style>
