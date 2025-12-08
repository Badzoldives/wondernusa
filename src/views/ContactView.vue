<script setup>
import { ref, reactive } from 'vue'

// Form data
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: ''
})

// Error states
const errors = reactive({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: ''
})

// Submit state
const isSubmitting = ref(false)
const submitSuccess = ref(false)

// Validate form
const validateForm = () => {
  let isValid = true

  // Reset errors
  Object.keys(errors).forEach(key => errors[key] = '')

  if (!formData.name.trim()) {
    errors.name = 'Nama wajib diisi'
    isValid = false
  }

  if (!formData.email.trim()) {
    errors.email = 'Email wajib diisi'
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    errors.email = 'Format email tidak valid'
    isValid = false
  }

  if (!formData.phone.trim()) {
    errors.phone = 'No. Telepon wajib diisi'
    isValid = false
  }

  if (!formData.subject.trim()) {
    errors.subject = 'Subjek wajib diisi'
    isValid = false
  }

  if (!formData.message.trim()) {
    errors.message = 'Pesan wajib diisi'
    isValid = false
  }

  return isValid
}

// Submit handler
const handleSubmit = async () => {
  if (!validateForm()) {
    return
  }

  isSubmitting.value = true

  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 1500))

  // Reset form
  Object.keys(formData).forEach(key => formData[key] = '')
  submitSuccess.value = true
  isSubmitting.value = false

  // Hide success message after 3 seconds
  setTimeout(() => {
    submitSuccess.value = false
  }, 3000)
}
</script>

<template>
  <div class="contact-page">
    <div class="container">
      <!-- Header -->
      <div class="header-section">
        <h1 class="page-title">Contact Us</h1>
        <p class="page-subtitle">
          Hubungi kami untuk pertanyaan, saran, atau informasi lebih lanjut tentang layanan kami.
          Tim Wondernusa siap membantu Anda merencanakan perjalanan impian ke seluruh Indonesia.
        </p>
      </div>

      <!-- Form Card -->
      <div class="form-card">
        <form @submit.prevent="handleSubmit" class="contact-form">
          <!-- Row 1: Name & Email -->
          <div class="form-row">
            <div class="form-group">
              <label for="name" class="form-label">Nama Lengkap</label>
              <input
                id="name"
                v-model="formData.name"
                type="text"
                placeholder="Masukkan nama lengkap"
                class="form-input"
                :class="{ 'input-error': errors.name }"
              />
              <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
            </div>

            <div class="form-group">
              <label for="email" class="form-label">Email</label>
              <input
                id="email"
                v-model="formData.email"
                type="email"
                placeholder="nama@email.com"
                class="form-input"
                :class="{ 'input-error': errors.email }"
              />
              <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
            </div>
          </div>

          <!-- Row 2: Phone & Subject -->
          <div class="form-row">
            <div class="form-group">
              <label for="phone" class="form-label">No. Telepon</label>
              <input
                id="phone"
                v-model="formData.phone"
                type="tel"
                placeholder="08xx-xxxx-xxxx"
                class="form-input"
                :class="{ 'input-error': errors.phone }"
              />
              <span v-if="errors.phone" class="error-message">{{ errors.phone }}</span>
            </div>

            <div class="form-group">
              <label for="subject" class="form-label">Subjek</label>
              <input
                id="subject"
                v-model="formData.subject"
                type="text"
                placeholder="Subjek pesan"
                class="form-input"
                :class="{ 'input-error': errors.subject }"
              />
              <span v-if="errors.subject" class="error-message">{{ errors.subject }}</span>
            </div>
          </div>

          <!-- Row 3: Message (full width) -->
          <div class="form-group form-full">
            <label for="message" class="form-label">Pesan</label>
            <textarea
              id="message"
              v-model="formData.message"
              rows="6"
              placeholder="Tulis pesan Anda di sini..."
              class="form-input form-textarea"
              :class="{ 'input-error': errors.message }"
            ></textarea>
            <span v-if="errors.message" class="error-message">{{ errors.message }}</span>
          </div>

          <!-- Success Message -->
          <transition name="fade">
            <div v-if="submitSuccess" class="success-message">
              ✓ Pesan berhasil dikirim! Kami akan menghubungi Anda segera.
            </div>
          </transition>

          <!-- Submit Button -->
          <div class="button-wrapper">
            <button
              type="submit"
              class="submit-button"
              :disabled="isSubmitting"
            >
              <span class="button-icon">📨</span>
              <span>{{ isSubmitting ? 'Mengirim...' : 'Kirim Pesan' }}</span>
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- FOOTER -->
    <footer class="site-footer">
      <div class="footer-container">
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
/* Page Layout */
.contact-page {
  min-height: 100vh;
  background: #f5f5f5;
  padding: 6rem 0 4rem;
  font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* Header */
.header-section {
  text-align: center;
  margin-bottom: 3rem;
}

.page-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 1rem;
}

.page-subtitle {
  font-size: 1rem;
  line-height: 1.7;
  color: #64748b;
  max-width: 700px;
  margin: 0 auto;
}

/* Form Card */
.form-card {
  background: white;
  border-radius: 24px;
  padding: 3rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

/* Form Rows */
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-full {
  grid-column: 1 / -1;
}

/* Labels */
.form-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #334155;
}

/* Inputs */
.form-input {
  width: 100%;
  padding: 0.875rem 1rem;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  font-size: 0.95rem;
  color: #0f172a;
  transition: all 0.2s;
}

.form-input:focus {
  outline: none;
  background: white;
  border-color: #41a55a;
  box-shadow: 0 0 0 3px rgba(65, 165, 90, 0.1);
}

.form-input::placeholder {
  color: #94a3b8;
}

.form-textarea {
  resize: vertical;
  min-height: 150px;
  font-family: inherit;
}

/* Error State */
.input-error {
  border-color: #ef4444;
  background: #fef2f2;
}

.error-message {
  font-size: 0.75rem;
  color: #ef4444;
  margin-top: -0.25rem;
}

/* Success Message */
.success-message {
  padding: 1rem;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 12px;
  color: #065f46;
  font-weight: 500;
  text-align: center;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Button */
.button-wrapper {
  display: flex;
  justify-content: center;
  margin-top: 1rem;
}

.submit-button {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.875rem 2.5rem;
  background: linear-gradient(135deg, #41a55a 0%, #36914d 100%);
  color: white;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 999px;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 12px rgba(65, 165, 90, 0.3);
}

.submit-button:hover:not(:disabled) {
  background: linear-gradient(135deg, #36914d 0%, #2d7a41 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(65, 165, 90, 0.4);
}

.submit-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.button-icon {
  font-size: 1.25rem;
}

/* FOOTER */
.site-footer {
  background: linear-gradient(135deg, #0f766e 0%, #115e59 100%);
  color: white;
  padding: 3rem 0 1.5rem;
  margin-top: 4rem;
  width: 100%;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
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
  .contact-page {
    padding: 5rem 0 2rem;
  }

  .page-title {
    font-size: 2rem;
  }

  .form-card {
    padding: 2rem 1.5rem;
  }

  .form-row {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .submit-button {
    width: 100%;
    justify-content: center;
  }
}
</style>
