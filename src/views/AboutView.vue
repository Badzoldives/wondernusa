<script setup>
import { ref } from 'vue'

const imageAbout = '/src/assets/hero-makassar.jpg' // ganti dengan path asset lokal jika perlu
const testimonials = ref([
  {
    title: 'I COULD NOT IMAGINE A BETTER CHOICE',
    text:
      "I'm a testimonial. Click to edit me and add text that says something nice about you and your services. Let your customers review you and tell their friends how great you are.",
    author: 'Martha Stanton'
  },
  {
    title: 'PERFECT HONEYMOON!',
    text:
      "I'm a testimonial. Click to edit me and add text that says something nice about you and your services. Let your customers review you and tell their friends how great you are.",
    author: 'Adam & Deborah Kant'
  },
  {
    title: 'A HOME AWAY FROM HOME',
    text:
      "I'm a testimonial. Click to edit me and add text that says something nice about you and your services. Let your customers review you and tell their friends how great you are.",
    author: 'Danielle Florence'
  }
])
</script>

<template>

<!-- OPTIONAL ABOUT COPY BELOW -->
    <section class="about-copy container">
      <h2>About Wondernusa</h2>
      <p>
        Wondernusa adalah platform perjalanan yang membantu Anda mengeksplorasi keindahan Indonesia
        dengan cara yang lebih mudah dan menyenangkan. Kami mengkurasi destinasi, pengalaman, dan
        inspirasi perjalanan dari Sabang sampai Merauke.
      </p>
    </section>

  <div class="about-page">

    <!-- MAIN ABOUT LAYOUT -->
    <main class="hero-section">
      <div class="container hero-grid">
        <div class="left-col">
          <div class="testimonials">
            <template v-for="(t, i) in testimonials" :key="i">
              <article class="testimonial">
                <h3 class="testimonial-title">{{ t.title }}</h3>
                <p class="testimonial-text">{{ t.text }}</p>
                <div class="testimonial-author">/ {{ t.author }}</div>
              </article>
            </template>
          </div>
        </div>

        <div class="right-col">
          <div class="image-wrap">
            <img :src="imageAbout" alt="About image" class="hero-image" />
          </div>
        </div>
      </div>
    </main>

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
/* page base */
.about-page {
  min-height: 100vh;
  color: #0f172a;
  /* patterned blue background similar to screenshot */
  background: linear-gradient(180deg, #cfe8ff 0%, #b7dfff 100%);
  background-image:
    radial-gradient(rgba(255,255,255,0.06) 1px, transparent 1px),
    linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
  background-size: 20px 20px, cover;
  padding-top: 50px; /* give space for fixed navbar */
  font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
}

/* container */
.container {
  max-width: 1120px;
  margin: 0 auto;
  padding: 0 1.25rem;
}

/* hero grid */
.hero-section {
  padding: 0 0 2rem;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 520px;
  gap: 2.5rem;
  align-items: center;
}

/* left: testimonials */
.left-col {
  padding: 2rem 0 2.5rem 0;
}

.testimonials {
  display: flex;
  flex-direction: column;
  gap: 2.25rem;
  max-width: 640px;
}

/* each testimonial */
.testimonial {
  background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));
  border-radius: 8px;
  padding: 1.4rem 1.6rem;
  box-shadow: 0 6px 18px rgba(2,6,23,0.06);
  backdrop-filter: blur(2px);
}

.testimonial-title {
  font-size: 1.05rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(6,38,58,0.95);
  margin-bottom: 0.6rem;
}

.testimonial-text {
  color: rgba(6,38,58,0.85);
  line-height: 1.7;
  font-size: 0.95rem;
  margin-bottom: 0.9rem;
}

.testimonial-author {
  color: rgba(6,38,58,0.7);
  font-style: italic;
  font-size: 0.88rem;
}

/* right: image */
.right-col {
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-wrap {
  width: 100%;
  height: 420px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 18px 40px rgba(2,6,23,0.18);
  position: relative;
  background: linear-gradient(135deg,#ffffff33,#e6f5ff33);
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transform-origin: center;
  transition: transform .6s ease;
}

.image-wrap:hover .hero-image {
  transform: scale(1.03);
}

/* about copy below */
.about-copy {
  margin: 10rem auto;
  text-align: center;
  max-width: 920px;
}

.about-copy h2 {
  font-size: 1.4rem;
  margin-bottom: 0.6rem;
  color: #06263a;
}

.about-copy p {
  color: rgba(6,38,58,0.8);
  line-height: 1.8;
}

/* footer */
.site-footer {
  margin-top: 3.5rem;
  padding: 2rem 0;
  background: transparent;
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
.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: rgba(6,38,58,0.8);
}

/* responsiveness */
@media (max-width: 1080px) {
  .hero-grid {
    grid-template-columns: 1fr 420px;
  }
  .image-wrap {
    height: 360px;
  }
}

@media (max-width: 820px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .right-col {
    order: 2;
    margin-top: 1rem;
  }

  .left-col {
    order: 1;
  }

  .image-wrap {
    height: 260px;
  }
}
</style>
