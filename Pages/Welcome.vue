<template layout="AppShell">
  <div id="app">
    <!-- Loader Component -->
    <AppLoader v-if="isLoading" />

    <!-- Header Component -->
    <AppHeader @toggle-search="toggleSearch" />

    <!-- Search Overlay Component -->
    <SearchOverlay
      v-if="isSearchOpen"
      @close="toggleSearch"
    />

    <!-- Hero Banner Component -->
    <HeroBanner
      :title="heroData.title"
      :video-src="heroData.videoSrc"
      :video-poster="heroData.videoPoster"
    />

    <!-- Main Content -->
    <main
      id="content"
      class="content"
    >
      <div class="container">
        <div class="row">
          <div class="col page-content">
            <!-- Industries Section Component -->
            <IndustriesSection :industries-data="industriesData" />

            <!-- Slot for additional content -->
            <slot />
          </div>
        </div>
      </div>
    </main>

    <!-- Footer Component -->
    <AppFooter :footer-data="footerData" />
  </div>
</template>

<script setup>
// import AppLoader from '@/Components/layout/AppLoader.vue'
import { ref, reactive, onMounted } from 'vue'

// Components
import AppLoader from '@/Components/layout/AppLoader.vue'
import AppHeader from '@/Components/layout/AppHeader.vue'
import SearchOverlay from '@/Components/layout/SearchOverlay.vue'
import HeroBanner from '@/Components/layout/HeroBanner.vue'
import IndustriesSection from '@/Components/sections/IndustriesSection.vue'
import AppFooter from '@/Components/layout/AppFooter.vue'

// Reactive state
const isLoading = ref(true)
const isSearchOpen = ref(false)

// Hero data
const heroData = reactive({
  title: 'APEX CONTROL',
  videoSrc: '/storage/apex_BG_Video_15.mp4',
  videoPoster: ''
})

// Industries data
const industriesData = reactive({
  title: 'Indústrias',
  description: `
    <p>Nós da SATRON® valorizamos a experiência de nossos clientes. E nos orgulhamos em oferecer as melhores ferramentas para fazer cálculos exatos, estabilizar e otimizar os processos de produção em diversos setores.</p>
    <p>Quando o seu negócio, seja na indústria de papel e celulose, processo ou alimentos e bebidas, exige instrumentos que não deixem espaço para erros, não procure mais. Nós os projetamos para se adequarem perfeitamente ao seu processo.</p>
  `,
  items: [
    {
      id: 1,
      title: 'Água & Águas Residuais',
      icon: '/wp-content/uploads/2022/12/water-wastewater.svg',
      url: '/industrias/agua-aguas-residuais'
    },
    {
      id: 2,
      title: 'Alimentos e Bebidas',
      icon: '/wp-content/uploads/2022/12/food-beverage.svg',
      url: '/industrias/alimentos-bebidas'
    },
    {
      id: 3,
      title: 'Energia, Petróleo & Gás',
      icon: '/wp-content/uploads/2022/12/power-oil.svg',
      url: '/industrias/energia-petroleo-gas'
    },
    {
      id: 4,
      title: 'Metal & Mineração',
      icon: '/wp-content/uploads/2022/12/metal-mining.svg',
      url: '/industrias/metal-mineracao'
    },
    {
      id: 5,
      title: 'Papel & Celulose',
      icon: '/wp-content/uploads/2022/12/pulp-paper.svg',
      url: '/industrias/papel-celulose'
    },
    {
      id: 6,
      title: 'Química',
      icon: '/wp-content/uploads/2022/12/chemicals.svg',
      url: '/industrias/quimica'
    }
  ]
})

// Footer data
const footerData = reactive({
  logo: '/wp-content/uploads/2023/01/Satron_Logo_White-1.svg',
  columns: [
    {
      id: 1,
      content: `
        <p><strong>Satron Instruments Inc.</strong><br />
        Muuraintie 3<br />
        FI-33960 Pirkkala<br />
        FINLAND</p>
      `
    },
    {
      id: 2,
      content: `
        <p>Phone<br />
        <a href="tel:+358207464800">+358 207 464 800</a></p>
        <p>Mail<br />
        <a href="mailto:sales@satron.com">sales@satron.com</a></p>
      `
    },
    {
      id: 3,
      content: `
        <p><strong>Certificates & other materials</strong><br />
        <a href="/sobre-nos/">Read more</a></p>
        <p>Business ID<br />
        FI0806737-3</p>
      `
    }
  ],
  social: [
    {
      platform: 'LinkedIn',
      url: 'https://www.linkedin.com/company/satron-instruments/',
      icon: 'LinkedInIcon'
    }
  ]
})

// Methods
const toggleSearch = () => {
  isSearchOpen.value = !isSearchOpen.value
}

// Lifecycle
onMounted(() => {
  // Simulate loading
  setTimeout(() => {
    isLoading.value = false
  }, 1000)
})
</script>

<style scoped>
/* Skip Link */
.skip-link {
  position: absolute;
  left: -9999px;
  z-index: 999999;
  padding: 8px 16px;
  background: #000;
  color: #fff;
  text-decoration: none;
  border-radius: 4px;
}

.skip-link:focus {
  left: 6px;
  top: 7px;
}

/* Main Content */
.content {
  padding: 2rem 0;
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

.col,
.page-content {
  flex: 1;
  padding: 0 15px;
}

/* Responsive */
@media (max-width: 768px) {
  .content {
    padding: 1rem 0;
  }

  .container {
    padding: 0 0.5rem;
  }
}
</style>
