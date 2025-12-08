<script setup>
import { ref, computed } from 'vue'

// Data destinasi untuk filter chips
const destinations = ['Semua', 'Bali', 'Makassar', 'Papua', 'Kupang', 'Sumba', 'Bandung']
const selectedDestination = ref('Bali')

// Data akomodasi (minimal 4+ untuk demo filter)
const accommodations = [
  {
    id: 1,
    name: 'Grand Sunset Resort & Spa',
    city: 'Bali',
    rating: 4.8,
    price: 768000,
    imageUrl: 'https://images.unsplash.com/photo-1566073771259-6a8506099945?w=500&h=300&fit=crop'
  },
  {
    id: 2,
    name: 'Grand Sunset Resort & Spa',
    city: 'Bali',
    rating: 4.8,
    price: 768000,
    imageUrl: 'https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?w=500&h=300&fit=crop'
  },
  {
    id: 3,
    name: 'Losari Beach Hotel',
    city: 'Makassar',
    rating: 4.6,
    price: 550000,
    imageUrl: 'https://images.unsplash.com/photo-1571896349842-33c89424de2d?w=500&h=300&fit=crop'
  },
  {
    id: 4,
    name: 'Papua Paradise Eco Resort',
    city: 'Papua',
    rating: 4.9,
    price: 1200000,
    imageUrl: 'https://images.unsplash.com/photo-1520250497591-112f2f40a3f4?w=500&h=300&fit=crop'
  },
  {
    id: 5,
    name: 'Aston Kupang Hotel',
    city: 'Kupang',
    rating: 4.5,
    price: 450000,
    imageUrl: 'https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?w=500&h=300&fit=crop'
  },
  {
    id: 6,
    name: 'Sumba Nautil Resort',
    city: 'Sumba',
    rating: 4.7,
    price: 890000,
    imageUrl: 'https://images.unsplash.com/photo-1551882547-ff40c63fe5fa?w=500&h=300&fit=crop'
  }
]

// Computed filtered list berdasarkan destinasi terpilih
const filteredAccommodations = computed(() => {
  if (selectedDestination.value === 'Semua') {
    return accommodations
  }
  return accommodations.filter((acc) => acc.city === selectedDestination.value)
})

// Format harga ke Rupiah
function formatPrice(price) {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0
  }).format(price)
}
</script>

<template>
  <div class="accommodations-page">
    <!-- HERO SECTION -->
    <section class="hero-section">
      <div class="container">
        <div class="hero-content">
          <p class="hero-label">ACCOMMODATIONS</p>
          <h1 class="hero-title">Ayo Jelajah Nusantara!</h1>
          <p class="hero-subtitle">
            Temukan tempat menginap terbaik untuk liburanmu di seluruh Indonesia
          </p>

          <!-- Filter Chips -->
          <div class="filter-chips">
            <button
              v-for="dest in destinations"
              :key="dest"
              :class="['chip', { active: selectedDestination === dest }]"
              @click="selectedDestination = dest"
            >
              {{ dest }}
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- GRID KARTU AKOMODASI -->
    <section class="accommodations-grid-section">
      <div class="container">
        <div class="accommodations-grid">
          <article
            v-for="acc in filteredAccommodations"
            :key="acc.id"
            class="accommodation-card"
          >
            <div class="card-image">
              <img :src="acc.imageUrl" :alt="acc.name" />
            </div>
            <div class="card-content">
              <h3 class="card-title">{{ acc.name }}</h3>
              <div class="card-meta">
                <div class="card-location">
                  <span class="location-icon">📍</span>
                  <span>{{ acc.city }}</span>
                </div>
                <div class="card-rating">
                  <span class="rating-icon">★</span>
                  <span>{{ acc.rating }}</span>
                </div>
              </div>
              <div class="card-price">{{ formatPrice(acc.price) }}</div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="site-footer">
      <div class="container footer-container">
        <div class="footer-grid">
          <!-- Brand Column -->
          <div class="footer-col">
            <h3 class="footer-brand">WONDERNUSA</h3>
            <p class="footer-text">
              Lorem ipsum dolor sit amet consectetur adipisicing elit. Sed do eiusmod tempor
              incididunt ut labore et dolore magna aliqua.
            </p>
            <div class="footer-social">
              <a href="#" aria-label="Instagram">IG</a>
              <a href="#" aria-label="Facebook">FB</a>
              <a href="#" aria-label="WhatsApp">WA</a>
              <a href="#" aria-label="Twitter">X</a>
            </div>
          </div>

          <!-- Navigation Column -->
          <div class="footer-col">
            <h4 class="footer-heading">Navigation</h4>
            <ul class="footer-links">
              <li><router-link to="/">Home</router-link></li>
              <li><router-link to="/destinations">Destinations</router-link></li>
              <li><router-link to="/accommodations">Accommodations</router-link></li>
              <li><router-link to="/about">About Us</router-link></li>
              <li><router-link to="/contact">Contact</router-link></li>
            </ul>
          </div>

          <!-- Contact Column -->
          <div class="footer-col">
            <h4 class="footer-heading">Contact Us</h4>
            <address class="footer-address">
              <p>Jl. Sudirman No. 123, Jakarta Pusat, Indonesia</p>
              <p>+62 21 1234 5678</p>
              <p>info@wondernusa.com</p>
            </address>
          </div>
        </div>

        <!-- Copyright -->
        <div class="footer-bottom">
          <p class="footer-copyright">© 2025 Wondernusa. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Base Page */
.accommodations-page {
  min-height: 100vh;
  background: #f5f5f5;
  font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* HERO SECTION */
.hero-section {
  padding: 8rem 0 3rem;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
}

.hero-content {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}

.hero-label {
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #64748b;
  margin-bottom: 0.75rem;
  font-weight: 600;
}

.hero-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.75rem;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1rem;
  color: #475569;
  margin-bottom: 2rem;
  line-height: 1.6;
}

/* Filter Chips */
.filter-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  justify-content: center;
  margin-top: 2rem;
}

.chip {
  padding: 0.5rem 1.25rem;
  border-radius: 24px;
  border: 1px solid #e2e8f0;
  background: white;
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.chip:hover {
  border-color: #0ea5e9;
  color: #0ea5e9;
}

.chip.active {
  background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
  color: white;
  border-color: transparent;
  font-weight: 600;
}

/* GRID SECTION */
.accommodations-grid-section {
  padding: 3rem 0 4rem;
}

.accommodations-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .accommodations-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* CARD */
.accommodation-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  border: 1px solid #f1f5f9;
  transition: all 0.3s ease;
  cursor: pointer;
}

.accommodation-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
}

.card-image {
  width: 100%;
  height: 200px;
  overflow: hidden;
  background: #e2e8f0;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.accommodation-card:hover .card-image img {
  transform: scale(1.05);
}

.card-content {
  padding: 1.25rem;
}

.card-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 0.5rem;
}

.card-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.card-location {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.875rem;
  color: #64748b;
}

.location-icon {
  font-size: 0.875rem;
}

.card-rating {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.875rem;
  color: #64748b;
}

.rating-icon {
  color: #fbbf24;
  font-size: 1rem;
}

.card-price {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
}

/* FOOTER */
.site-footer {
  background: linear-gradient(135deg, #0f766e 0%, #115e59 100%);
  color: white;
  padding: 3rem 0 1.5rem;
  margin-top: 2rem;
}

.footer-container {
  max-width: 1200px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-bottom: 2rem;
}

@media (min-width: 768px) {
  .footer-grid {
    grid-template-columns: 2fr 1fr 1fr;
  }
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.footer-brand {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  margin-bottom: 0.5rem;
}

.footer-text {
  font-size: 0.875rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.85);
}

.footer-social {
  display: flex;
  gap: 1rem;
  margin-top: 0.5rem;
}

.footer-social a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  color: white;
  text-decoration: none;
  font-size: 0.75rem;
  font-weight: 600;
  transition: background 0.2s;
}

.footer-social a:hover {
  background: rgba(255, 255, 255, 0.2);
}

.footer-heading {
  font-size: 0.95rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
}

.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.footer-links a {
  color: rgba(255, 255, 255, 0.85);
  text-decoration: none;
  font-size: 0.875rem;
  transition: color 0.2s;
}

.footer-links a:hover {
  color: white;
}

.footer-address {
  font-style: normal;
  font-size: 0.875rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.85);
}

.footer-address p {
  margin: 0.25rem 0;
}

.footer-bottom {
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.15);
  text-align: center;
}

.footer-copyright {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.7);
}

/* Responsive */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }

  .nav-menu {
    display: none;
  }
}
</style>
