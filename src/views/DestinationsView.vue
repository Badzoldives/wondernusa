<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const natureDestinations = [
  {
    name: 'Taman Nasional Komodo',
    image: 'https://images.unsplash.com/photo-1596422846543-75c6fc197f07?auto=format&fit=crop&w=800&q=80',
    description: 'Habitat alami komodo dragon yang dilindungi UNESCO',
    location: 'Nusa Tenggara Timur'
  },
  {
    name: 'Raja Ampat',
    image: 'https://images.unsplash.com/photo-1559827260-dc66d52bef19?auto=format&fit=crop&w=800&q=80',
    description: 'Surga terumbu karang dengan biodiversitas laut terkaya',
    location: 'Papua Barat'
  },
  {
    name: 'Danau Toba',
    image: 'https://images.unsplash.com/photo-1505142468610-359e7d316be0?auto=format&fit=crop&w=800&q=80',
    description: 'Danau vulkanik terbesar di Asia Tenggara',
    location: 'Sumatera Utara'
  }
]

const beachDestinations = [
  {
    name: 'Pantai Kuta Bali',
    image: 'https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&w=800&q=80',
    description: 'Pantai ikonik dengan sunset spektakuler dan ombak sempurna',
    location: 'Bali'
  },
  {
    name: 'Gili Trawangan',
    image: 'https://images.unsplash.com/photo-1559827260-dc66d52bef19?auto=format&fit=crop&w=800&q=80',
    description: 'Pulau tropis dengan pasir putih dan air laut kristal',
    location: 'Lombok'
  },
  {
    name: 'Pink Beach',
    image: 'https://images.unsplash.com/photo-1505142468610-359e7d316be0?auto=format&fit=crop&w=800&q=80',
    description: 'Pantai dengan pasir pink yang langka dan memukau',
    location: 'Labuan Bajo'
  }
]

const highlandDestinations = [
  {
    name: 'Bromo Tengger Semeru',
    image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?auto=format&fit=crop&w=800&q=80',
    description: 'Dataran tinggi vulkanik dengan sunrise menakjubkan',
    location: 'Jawa Timur'
  },
  {
    name: 'Dieng Plateau',
    image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?auto=format&fit=crop&w=800&q=80',
    description: 'Dataran tinggi dengan candi kuno dan kawah belerang',
    location: 'Jawa Tengah'
  },
  {
    name: 'Gunung Rinjani',
    image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?auto=format&fit=crop&w=800&q=80',
    description: 'Gunung tertinggi kedua dengan danau kawah Segara Anak',
    location: 'Lombok'
  }
]

// Carousel images
const carouselImages = [
  'https://images.unsplash.com/photo-1537996194471-e657df975ab4?auto=format&fit=crop&w=1600&q=80',
  'https://images.unsplash.com/photo-1555400038-63f5ba517a47?auto=format&fit=crop&w=1600&q=80',
  'https://images.unsplash.com/photo-1559827260-dc66d52bef19?auto=format&fit=crop&w=1600&q=80',
  'https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?auto=format&fit=crop&w=1600&q=80'
]

const currentSlide = ref(0)
let carouselInterval = null

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % carouselImages.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + carouselImages.length) % carouselImages.length
}

const goToSlide = (index) => {
  currentSlide.value = index
}

onMounted(() => {
  carouselInterval = setInterval(() => {
    nextSlide()
  }, 5000)
})

onUnmounted(() => {
  if (carouselInterval) {
    clearInterval(carouselInterval)
  }
})
</script>

<template>
  <div class="page">
    <!-- CAROUSEL HERO -->
    <section class="carousel-hero">
      <div
        class="carousel-wrapper"
        :style="{ transform: `translateX(-${currentSlide * 100}%)` }"
      >
        <div
          v-for="(image, index) in carouselImages"
          :key="index"
          class="carousel-slide"
          :style="{ backgroundImage: `url(${image})` }"
        ></div>
      </div>

      <div class="carousel-overlay"></div>

      <div class="carousel-content">
        <h1 class="carousel-title">Mau Kemana Nich?</h1>
        <p class="carousel-subtitle">Jelajah jelajah</p>
      </div>

      <!-- Carousel Controls -->
      <button class="carousel-btn carousel-prev" @click="prevSlide">‹</button>
      <button class="carousel-btn carousel-next" @click="nextSlide">›</button>

      <!-- Carousel Indicators -->
      <div class="carousel-indicators">
        <button
          v-for="(image, index) in carouselImages"
          :key="index"
          class="indicator"
          :class="{ active: currentSlide === index }"
          @click="goToSlide(index)"
        ></button>
      </div>
    </section>

    <!-- NATURE SECTION -->
    <section class="nature-section">
      <div class="container">
        <div class="section-header">
          <span class="section-label">NATURE</span>
          <h2 class="section-title">Nikmati Keindahan Alam Indonesia</h2>
          <p class="section-desc">
            Jelajahi keajaiban alam Indonesia yang masih asri dan mempesona
          </p>
        </div>

        <div class="nature-grid">
          <article v-for="(nature, i) in natureDestinations" :key="i" class="nature-card">
            <div class="nature-image-wrap">
              <img :src="nature.image" :alt="nature.name" class="nature-image" />
              <div class="nature-overlay"></div>
              <div class="nature-location">
                <span>📍 {{ nature.location }}</span>
              </div>
            </div>
            <div class="nature-content">
              <h3>{{ nature.name }}</h3>
              <p>{{ nature.description }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- SUN & BEACH SECTION -->
    <section class="beach-section">
      <div class="container">
        <div class="section-header">
          <span class="section-label-beach">SUN & BEACH</span>
          <h2 class="section-title">Rasakan Kehangatan Pantai Tropis</h2>
          <p class="section-desc">
            Nikmati pesona pantai-pantai eksotis dengan pasir putih dan air laut jernih
          </p>
        </div>

        <div class="beach-grid">
          <article v-for="(beach, i) in beachDestinations" :key="i" class="beach-card">
            <div class="beach-image-wrap">
              <img :src="beach.image" :alt="beach.name" class="beach-image" />
              <div class="beach-overlay"></div>
              <div class="beach-location">
                <span>📍 {{ beach.location }}</span>
              </div>
            </div>
            <div class="beach-content">
              <h3>{{ beach.name }}</h3>
              <p>{{ beach.description }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- HIGHLAND SECTION -->
    <section class="highland-section">
      <div class="container">
        <div class="section-header">
          <span class="section-label-highland">HIGHLAND</span>
          <h2 class="section-title">Jelajahi Dataran Tinggi yang Menakjubkan</h2>
          <p class="section-desc">
            Rasakan udara sejuk dan pemandangan spektakuler di dataran tinggi Indonesia
          </p>
        </div>

        <div class="highland-grid">
          <article v-for="(highland, i) in highlandDestinations" :key="i" class="highland-card">
            <div class="highland-image-wrap">
              <img :src="highland.image" :alt="highland.name" class="highland-image" />
              <div class="highland-overlay"></div>
              <div class="highland-location">
                <span>📍 {{ highland.location }}</span>
              </div>
            </div>
            <div class="highland-content">
              <h3>{{ highland.name }}</h3>
              <p>{{ highland.description }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Inter', sans-serif;
  color: #0f172a;
  background: #f1f5f9;
  min-height: 100vh;
}

.container {
  max-width: 1120px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* CAROUSEL HERO */
.carousel-hero {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.carousel-wrapper {
  display: flex;
  height: 100%;
  transition: transform 0.8s ease-in-out;
}

.carousel-slide {
  min-width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  filter: brightness(0.8);
}

.carousel-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(15, 23, 42, 0.3) 0%,
    rgba(15, 23, 42, 0.5) 100%
  );
  pointer-events: none;
}

.carousel-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
  text-align: center;
  color: white;
  width: 100%;
  padding: 0 2rem;
}

.carousel-title {
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  margin-bottom: 1rem;
  text-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.carousel-subtitle {
  font-size: 1.3rem;
  opacity: 0.95;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

/* Carousel Controls */
.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 3;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid rgba(255, 255, 255, 0.6);
  color: white;
  font-size: 2.5rem;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(4px);
}

.carousel-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(255, 255, 255, 0.8);
  transform: translateY(-50%) scale(1.1);
}

.carousel-prev {
  left: 2rem;
}

.carousel-next {
  right: 2rem;
}

/* Carousel Indicators */
.carousel-indicators {
  position: absolute;
  bottom: 3rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 2;
  display: flex;
  gap: 0.75rem;
}

.indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
  border: 2px solid rgba(255, 255, 255, 0.8);
  cursor: pointer;
  transition: all 0.3s;
  padding: 0;
}

.indicator:hover {
  background: rgba(255, 255, 255, 0.7);
  transform: scale(1.2);
}

.indicator.active {
  background: white;
  width: 32px;
  border-radius: 6px;
}

/* NATURE SECTION */
.nature-section {
  padding: 4rem 0;
  background:linear-gradient(145deg, hsl(113, 71%, 71%), hwb(100 93% 5% / 0.8));
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-label {
  display: inline-block;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #22c55e;
  font-weight: 600;
  margin-bottom: 1rem;
}

.section-title {
  font-size: 2.3rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.8rem;
  letter-spacing: -0.02em;
}

.section-desc {
  font-size: 0.98rem;
  color: #64748b;
  line-height: 1.7;
  max-width: 700px;
  margin: 0 auto;
}

.nature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.8rem;
}

/* 🔥 versi lebih pendek seperti Jakcation */
.nature-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.25s, box-shadow 0.25s;
}

.nature-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 26px rgba(0, 0, 0, 0.15);
}

.nature-image-wrap {
  position: relative;
  width: 100%;
  height: 150px;        /* <- lebih pendek */
  overflow: hidden;
}

.nature-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s;
}

.nature-card:hover .nature-image {
  transform: scale(1.08);
}

.nature-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(0, 0, 0, 0.1) 0%,
    rgba(0, 0, 0, 0.35) 100%
  );
}

.nature-location {
  position: absolute;
  bottom: 0.7rem;
  left: 0.9rem;
  z-index: 2;
  color: white;
  font-size: 0.78rem;
  font-weight: 500;
  background: rgba(0, 0, 0, 0.55);
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  backdrop-filter: blur(4px);
}

.nature-content {
  padding: 1.1rem 1.3rem 1.2rem;
}

.nature-content h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.4rem;
}

.nature-content p {
  color: #64748b;
  line-height: 1.5;
  margin-bottom: 0.9rem;
  font-size: 0.9rem;
}

.btn-explore {
  padding: 0.45rem 1.3rem;
  border-radius: 999px;
  border: 2px solid #22c55e;
  background: transparent;
  color: #22c55e;
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  cursor: pointer;
  transition: all 0.25s;
}

.btn-explore:hover {
  background: #22c55e;
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(34, 197, 94, 0.35);
}

/* SUN & BEACH SECTION */
.beach-section {
  padding: 4rem 0;
  background: linear-gradient(145deg, hsl(39, 86%, 64%), hwb(197 73% 5% / 0.8));
}

.section-label-beach {
  display: inline-block;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #0ea5e9;
  font-weight: 600;
  margin-bottom: 1rem;
}

.beach-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.8rem;
}

.beach-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s;
}

.beach-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
}

.beach-image-wrap {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.beach-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s;
}

.beach-card:hover .beach-image {
  transform: scale(1.12);
}

.beach-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.1) 0%, rgba(0, 0, 0, 0.35) 100%);
}

.beach-location {
  position: absolute;
  bottom: 0.8rem;
  left: 0.8rem;
  z-index: 2;
  color: white;
  font-size: 0.8rem;
  font-weight: 500;
  background: rgba(0, 0, 0, 0.45);
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  backdrop-filter: blur(4px);
}

.beach-content {
  padding: 1.1rem 1.3rem 1.2rem;
}

.beach-content h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.4rem;
}

.beach-content p {
  color: #64748b;
  line-height: 1.5;
  margin-bottom: 0.9rem;
  font-size: 0.9rem;
}

.btn-explore-beach {
  padding: 0.45rem 1.3rem;
  border-radius: 999px;
  border: 2px solid #0ea5e9;
  background: transparent;
  color: #0ea5e9;
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  cursor: pointer;
  transition: all 0.25s;
}

.btn-explore-beach:hover {
  background: #0ea5e9;
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(14, 165, 233, 0.35);
}

/* HIGHLAND SECTION */
.highland-section {
  padding: 4rem 0;
  background: linear-gradient(145deg, hsl(198, 92%, 62%), hwb(197 73% 5% / 0.8));
}

.section-label-highland {
  display: inline-block;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #8b5cf6;
  font-weight: 600;
  margin-bottom: 1rem;
}

.highland-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.8rem;
}

.highland-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s;
}

.highland-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
}

.highland-image-wrap {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.highland-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s;
}

.highland-card:hover .highland-image {
  transform: scale(1.12);
}

.highland-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.1) 0%, rgba(0, 0, 0, 0.35) 100%);
}

.highland-location {
  position: absolute;
  bottom: 0.8rem;
  left: 0.8rem;
  z-index: 2;
  color: white;
  font-size: 0.8rem;
  font-weight: 500;
  background: rgba(0, 0, 0, 0.45);
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  backdrop-filter: blur(4px);
}

.highland-content {
  padding: 1.1rem 1.3rem 1.2rem;
}

.highland-content h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.4rem;
}

.highland-content p {
  color: #64748b;
  line-height: 1.5;
  margin-bottom: 0.9rem;
  font-size: 0.9rem;
}

.btn-explore-highland {
  padding: 0.45rem 1.3rem;
  border-radius: 999px;
  border: 2px solid #8b5cf6;
  background: transparent;
  color: #8b5cf6;
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  cursor: pointer;
  transition: all 0.25s;
}

.btn-explore-highland:hover {
  background: #8b5cf6;
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(139, 92, 246, 0.35);
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }

  .carousel-title {
    font-size: 2rem;
  }

  .carousel-subtitle {
    font-size: 1rem;
  }

  .carousel-btn {
    width: 40px;
    height: 40px;
    font-size: 2rem;
  }

  .carousel-prev {
    left: 1rem;
  }

  .carousel-next {
    right: 1rem;
  }

  .nature-grid {
    grid-template-columns: 1fr;
  }

  .beach-grid {
    grid-template-columns: 1fr;
  }

  .highland-grid {
    grid-template-columns: 1fr;
  }
}
</style>
