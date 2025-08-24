<template>
  <footer class="site-footer">
    <div class="container">
      <!-- Logo Row -->
      <div class="row logo-row">
        <div class="col-12 col-md-3 footer-logo">
          <img
            :src="footerData.logo"
            alt="Satron Logo"
            class="footer-logo-img"
            loading="lazy"
          >
        </div>
      </div>

      <!-- Content Row -->
      <div class="row footer-content">
        <!-- Company Info Columns -->
        <div
          v-for="column in footerData.columns"
          :key="column.id"
          class="col-12 col-md-6 col-lg-3 footer-column"
        >
          <div
            class="footer-content-text"
            v-html="column.content"
          />
        </div>

        <!-- Social Media Column -->
        <div class="col-12 col-md-6 col-lg-3 footer-column footer-social">
          <div
            v-if="footerData.social?.length"
            class="social-section"
          >
            <p><strong>Siga-nos</strong></p>
            <div class="social-links">
              <a
                v-for="social in footerData.social"
                :key="social.platform"
                :href="social.url"
                target="_blank"
                rel="noopener noreferrer"
                class="social-link"
                :aria-label="`Siga-nos no ${social.platform}`"
              >
                <LinkedInIcon v-if="social.platform === 'LinkedIn'" />
                <FacebookIcon v-else-if="social.platform === 'Facebook'" />
                <TwitterIcon v-else-if="social.platform === 'Twitter'" />
                <YoutubeIcon v-else-if="social.platform === 'YouTube'" />
                <InstagramIcon v-else-if="social.platform === 'Instagram'" />
              </a>
            </div>
          </div>

          <!-- Additional Links -->
          <div class="footer-links">
            <router-link
              to="/politica-privacidade"
              class="footer-link"
            >
              Política de Privacidade
            </router-link>
            <router-link
              to="/termos-uso"
              class="footer-link"
            >
              Termos de Uso
            </router-link>
            <router-link
              to="/cookies"
              class="footer-link"
            >
              Cookies
            </router-link>
          </div>
        </div>
      </div>

      <!-- Bottom Row -->
      <div class="row footer-bottom">
        <div class="col-12">
          <div class="footer-bottom-content">
            <p class="copyright">
              © {{ currentYear }} Satron Instruments Inc. Todos os direitos reservados.
            </p>
            <p class="footer-note">
              Fabricado na Finlândia, usado em mais de 40 países ao redor do mundo.
            </p>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue'
import LinkedInIcon from '@/Components/icons/LinkedInIcon.vue'
import FacebookIcon from '@/Components/icons/FacebookIcon.vue'
import TwitterIcon from '@/Components/icons/TwitterIcon.vue'
import YoutubeIcon from '@/Components/icons/YoutubeIcon.vue'
import InstagramIcon from '@/Components/icons/InstagramIcon.vue'

// Props
defineProps({
  footerData: {
    type: Object,
    required: true
  }
})

// Computed
const currentYear = computed(() => new Date().getFullYear())
</script>

  <style scoped>
  /* Footer */
  .site-footer {
    background: #333;
    color: white;
    padding: 3rem 0 1rem;
    margin-top: auto;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
  }

  .row {
    display: flex;
    flex-wrap: wrap;
    margin: 0 -15px;
  }

  .col-12,
  .col-md-3,
  .col-md-6,
  .col-lg-3 {
    padding: 0 15px;
  }

  /* Logo Row */
  .logo-row {
    margin-bottom: 2rem;
  }

  .footer-logo-img {
    max-width: 200px;
    height: auto;
    filter: brightness(0) invert(1);
  }

  /* Footer Content */
  .footer-content {
    margin-bottom: 2rem;
  }

  .footer-column {
    margin-bottom: 2rem;
  }

  .footer-content-text {
    line-height: 1.6;
  }

  .footer-content-text p {
    margin-bottom: 1rem;
  }

  .footer-content-text p:last-child {
    margin-bottom: 0;
  }

  .footer-content-text strong {
    color: #fff;
    font-weight: 600;
  }

  .footer-content-text a {
    color: #ccc;
    text-decoration: none;
    transition: color 0.3s ease;
  }

  .footer-content-text a:hover {
    color: #fff;
    text-decoration: underline;
  }

  /* Social Section */
  .footer-social {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .social-section p {
    margin-bottom: 1rem;
    font-weight: 600;
  }

  .social-links {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .social-link {
    display: inline-flex;
    width: 44px;
    height: 44px;
    align-items: center;
    justify-content: center;
    background: #072ab0;
    border-radius: 50%;
    transition: all 0.3s ease;
    text-decoration: none;
  }

  .social-link:hover {
    background: #0056b3;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(7, 42, 176, 0.3);
  }

  .social-link svg {
    width: 22px;
    height: 22px;
    fill: white;
  }

  /* Footer Links */
  .footer-links {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .footer-link {
    color: #ccc;
    text-decoration: none;
    font-size: 0.9rem;
    transition: color 0.3s ease;
    padding: 0.25rem 0;
  }

  .footer-link:hover {
    color: #fff;
    text-decoration: underline;
  }

  /* Footer Bottom */
  .footer-bottom {
    border-top: 1px solid #555;
    padding-top: 1.5rem;
  }

  .footer-bottom-content {
    text-align: center;
  }

  .copyright {
    margin: 0 0 0.5rem 0;
    font-size: 0.9rem;
    color: #ccc;
  }

  .footer-note {
    margin: 0;
    font-size: 0.85rem;
    color: #999;
    font-style: italic;
  }

  /* Responsive Design */
  @media (max-width: 1024px) {
    .col-lg-3 {
      width: 50%;
      flex: 0 0 50%;
      max-width: 50%;
    }
  }

  @media (max-width: 768px) {
    .site-footer {
      padding: 2rem 0 1rem;
    }

    .col-md-3,
    .col-md-6,
    .col-lg-3 {
      width: 100%;
      flex: 0 0 100%;
      max-width: 100%;
    }

    .logo-row {
      text-align: center;
      margin-bottom: 1.5rem;
    }

    .footer-logo-img {
      max-width: 150px;
    }

    .footer-column {
      margin-bottom: 1.5rem;
      text-align: center;
    }

    .footer-social {
      align-items: center;
    }

    .social-links {
      justify-content: center;
    }

    .footer-links {
      align-items: center;
    }
  }

  @media (max-width: 480px) {
    .site-footer {
      padding: 1.5rem 0 1rem;
    }

    .container {
      padding: 0 0.75rem;
    }

    .footer-column {
      margin-bottom: 1rem;
    }

    .social-links {
      gap: 0.75rem;
    }

    .social-link {
      width: 40px;
      height: 40px;
    }

    .social-link svg {
      width: 18px;
      height: 18px;
    }

    .footer-content-text {
      font-size: 0.9rem;
    }

    .copyright,
    .footer-note {
      font-size: 0.8rem;
    }
  }

  /* Print Styles */
  @media print {
    .site-footer {
      background: white;
      color: black;
      box-shadow: none;
    }

    .footer-logo-img {
      filter: none;
    }

    .social-links,
    .footer-links {
      display: none;
    }
  }
  </style>
