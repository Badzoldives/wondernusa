<script setup>
const destinationCards = [
  {
    title: 'Nature',
    subtitle: 'Enjoy yourself with nature',
    image:
      'https://images.unsplash.com/photo-1500534314211-0a24cd03f2c0?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: 'Sun & Beach',
    subtitle: 'Enjoy yourself with beach',
    image:
      'https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: 'Highland',
    subtitle: 'Explore highland destinations',
    image:
      'https://images.unsplash.com/photo-1521292270410-a8c53642e9d0?auto=format&fit=crop&w=800&q=80'
  }
]
</script>

<template>
  <div class="page">
    <!-- NAVBAR -->
    <header class="navbar">
      <div class="container nav-inner">
        <div class="brand">
          <span class="brand-mark">Wondernusa</span>
        </div>

        <nav class="nav-menu">
          <a href="#home">Home</a>
          <a href="#destinations">Destinations</a>
          <a href="#about">About Us</a>
          <a href="#contact">Contact</a>
        </nav>
      </div>
    </header>

    <!-- HERO -->
    <section id="home" class="hero">
      <div class="hero-bg"></div>
      <div class="hero-overlay"></div>

      <div class="hero-content container">
        <h1 class="hero-title">
          JELAJAHI KEINDAHAN ALAM<br />
          BUDAYA INDONESIA
        </h1>
        <p class="hero-subtitle">
          Discover The Hidden Beauty of Indonesia
        </p>
        <button class="btn-primary">
          View Destinations
        </button>
      </div>

      <!-- awan putih bawah hero -->
      <div class="hero-cloud"></div>
    </section>

    <!-- WHERE TO GO / DESTINATIONS -->
    <section id="destinations" class="pick">
      <div class="container pick-grid">
        <!-- text kiri -->
        <div class="pick-text">
          <div class="pick-label">
            <span class="plane">✈</span>
            <span>WHERE TO GO?</span>
          </div>
          <h2 class="pick-title">PICK YOUR OWN DESTINATIONS.</h2>
          <p class="pick-desc">
            Lorem ipsum dolor sit amet consectetur adipisicing elit sed do eiusmod tempor
            incididunt ut labore et dolore magna aliqua.
          </p>
          <button class="btn-outline">See all</button>
        </div>

        <!-- cards kanan -->
        <div class="pick-cards">
          <article
            v-for="(card, i) in destinationCards"
            :key="i"
            class="pick-card"
          >
            <div class="pick-card-image-wrap">
              <img :src="card.image" :alt="card.title" class="pick-card-image" />
            </div>
            <div class="pick-card-body">
              <h3>{{ card.title }}</h3>
              <p>{{ card.subtitle }}</p>
              <button class="btn-link">Learn more</button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ABOUT STRIP -->
    <section id="about" class="about">
      <div class="about-bg"></div>
      <div class="about-overlay"></div>

      <div class="about-inner container">
        <div class="about-text">
          <h2>ABOUT US</h2>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit sed do eiusmod tempor
            incididunt ut labore et dolore magna aliqua. Lorem ipsum dolor sit amet consectetur
            adipisicing elit sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
          </p>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit sed do eiusmod tempor
            incididunt ut labore et dolore magna aliqua.
          </p>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer id="contact" class="footer">
      <div class="footer-top">
        <div class="container footer-grid">
          <div class="footer-col">
            <h3 class="footer-brand">WONDERNUSA</h3>
            <p class="footer-text">
              Lorem ipsum dolor sit amet consectetur adipisicing elit sed do eiusmod tempor
              incididunt ut labore.
            </p>
            <div class="footer-social">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </div>

          <div class="footer-col">
            <h4>Navigation</h4>
            <ul>
              <li><a href="#home">Home</a></li>
              <li><a href="#destinations">Destinations</a></li>
              <li><a href="#about">About Us</a></li>
              <li><a href="#contact">Contact</a></li>
            </ul>
          </div>

          <div class="footer-col">
            <h4>Contact Us</h4>
            <ul>
              <li>Jl. Pelayaran No. 20, Balikpapan Kota, Indonesia</li>
              <li>0823-4460-8012</li>
              <li>wondernusa@gmail.com</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        © 2025 Wondernusa. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<style scoped>
.page {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Inter', sans-serif;
  color: #0f172a;
  background: #f1f5f9;
}

/* Utilities */
.container {
  max-width: 1120px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* NAVBAR */
.navbar {
  position: fixed;
  inset: 0 0 auto 0;
  height: 64px;
  display: flex;
  align-items: center;
  z-index: 30;
  background: linear-gradient(to bottom, rgba(15, 23, 42, 0.7), transparent);
  color: #e5e7eb;
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand-mark {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.4em;
  font-weight: 600;
}

.nav-menu {
  display: flex;
  gap: 2rem;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
}

.nav-menu a {
  color: #e5e7eb;
  text-decoration: none;
  transition: color 0.2s;
}

.nav-menu a:hover {
  color: #38bdf8;
}

/* HERO */
.hero {
  position: relative;
  height: 520px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background-image: url('https://images.unsplash.com/photo-1555400038-63f5ba517a47?auto=format&fit=crop&w=1600&q=80');
  background-size: cover;
  background-position: center;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at top, rgba(15, 23, 42, 0.4), rgba(15, 23, 42, 0.7));
}

.hero-content {
  position: relative;
  z-index: 1;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #f9fafb;
  padding-top: 3rem;
}

.hero-title {
  font-size: 2.2rem;
  line-height: 1.2;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  text-shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
}

.hero-subtitle {
  margin-top: 0.8rem;
  font-size: 0.95rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #e5e7eb;
}

.btn-primary {
  margin-top: 1.5rem;
  padding: 0.55rem 1.6rem;
  border-radius: 999px;
  border: none;
  background: #22c55e;
  color: #0f172a;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  cursor: pointer;
  box-shadow: 0 12px 24px rgba(22, 163, 74, 0.35);
  transition: transform 0.15s, box-shadow 0.15s, background 0.15s;
}

.btn-primary:hover {
  background: #16a34a;
  transform: translateY(-2px);
  box-shadow: 0 18px 30px rgba(21, 128, 61, 0.4);
}

/* awan putih di bawah hero */
.hero-cloud {
  position: absolute;
  inset: auto 0 0 0;
  height: 130px;
  background: linear-gradient(to top, #f1f5f9 0%, rgba(241, 245, 249, 0) 100%);
}

/* PICK YOUR DESTINATIONS */
.pick {
  padding: 3.5rem 0 4.5rem;
  background: #e0f2fe;
}

.pick-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1.5fr);
  gap: 2.5rem;
  align-items: center;
}

.pick-text {
  max-width: 360px;
}

.pick-label {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  color: #0ea5e9;
  margin-bottom: 0.75rem;
}

.plane {
  font-size: 1.1rem;
}

.pick-title {
  font-size: 1.8rem;
  line-height: 1.2;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.75rem;
}

.pick-desc {
  font-size: 0.85rem;
  color: #64748b;
  line-height: 1.6;
}

.btn-outline {
  margin-top: 1.5rem;
  padding: 0.5rem 1.4rem;
  border-radius: 999px;
  border: 1px solid #cbd5f5;
  background: #f8fafc;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  cursor: pointer;
  color: #0f172a;
  transition: background 0.15s, box-shadow 0.15s, transform 0.15s;
}

.btn-outline:hover {
  background: #ffffff;
  box-shadow: 0 12px 24px rgba(148, 163, 184, 0.35);
  transform: translateY(-1px);
}

.pick-cards {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem;
}

.pick-card {
  background: #ffffff;
  border-radius: 26px;
  overflow: hidden;
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.15);
  display: flex;
  flex-direction: column;
  height: 100%;
  transition: transform 0.18s, box-shadow 0.18s;
}

.pick-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 28px 60px rgba(15, 23, 42, 0.22);
}

.pick-card-image-wrap {
  height: 170px;
  overflow: hidden;
}

.pick-card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.25s;
}

.pick-card:hover .pick-card-image {
  transform: scale(1.06);
}

.pick-card-body {
  padding: 1rem 1.1rem 1.3rem;
}

.pick-card-body h3 {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 0.35rem;
}

.pick-card-body p {
  font-size: 0.78rem;
  color: #64748b;
  margin-bottom: 0.9rem;
}

.btn-link {
  border: none;
  background: none;
  padding: 0;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #0ea5e9;
  cursor: pointer;
}

/* ABOUT STRIP */
.about {
  position: relative;
  height: 320px;
  margin-top: -1rem;
  overflow: hidden;
}

.about-bg {
  position: absolute;
  inset: 0;
  background-image: url('https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=1600&q=80');
  background-size: cover;
  background-position: center;
}

.about-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to right,
    rgba(15, 23, 42, 0.8) 0%,
    rgba(15, 23, 42, 0.3) 45%,
    rgba(15, 23, 42, 0.8) 100%
  );
}

.about-inner {
  position: relative;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

.about-text {
  max-width: 440px;
  color: #f9fafb;
  text-align: left;
}

.about-text h2 {
  font-size: 2.2rem;
  font-weight: 600;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.about-text p {
  font-size: 0.9rem;
  line-height: 1.8;
  color: #e5e7eb;
}

/* FOOTER */
.footer {
  margin-top: 0;
  background: #020617;
  color: #e5e7eb;
}

.footer-top {
  padding: 2.5rem 0 2rem;
  background: #020617;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr;
  gap: 2.5rem;
  font-size: 0.8rem;
}

.footer-brand {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  margin-bottom: 0.75rem;
}

.footer-text {
  color: #9ca3af;
  line-height: 1.6;
  max-width: 260px;
}

.footer-social {
  margin-top: 1rem;
  display: flex;
  gap: 0.75rem;
  font-size: 1.2rem;
  color: #e5e7eb;
}

.footer-col h4 {
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  margin-bottom: 0.9rem;
}

.footer-col ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-col li {
  margin-bottom: 0.45rem;
  color: #9ca3af;
}

.footer-col a {
  color: inherit;
  text-decoration: none;
}

.footer-col a:hover {
  color: #f9fafb;
}

.footer-bottom {
  text-align: center;
  padding: 0.9rem 1rem 1.4rem;
  font-size: 0.75rem;
  color: #6b7280;
  border-top: 1px solid #111827;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .pick-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .pick-cards {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    overflow-x: auto;
    padding-bottom: 0.5rem;
  }

  .pick-card {
    min-width: 210px;
  }

  .about-inner {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }

  .hero {
    height: 460px;
  }

  .hero-title {
    font-size: 1.7rem;
  }

  .hero-subtitle {
    font-size: 0.8rem;
  }

  .pick {
    padding-top: 3rem;
  }

  .about {
    height: auto;
    padding: 2.8rem 0;
  }

  .about-text h2 {
    font-size: 1.6rem;
    letter-spacing: 0.18em;
  }

  .footer-grid {
    grid-template-columns: 1fr;
  }
}
</style>
