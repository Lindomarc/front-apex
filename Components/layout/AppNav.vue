<template>
  <!-- Navigation -->
  <q-toolbar class="main-navigation">
    <!-- Logo sempre visível -->
    <div class="logo-section">
      <ApexLogo />
    </div>

    <!-- Desktop Menu - só visível em desktop -->
    <div class="desktop-menu gt-sm">
      <div class="menu-wrapper">
        <template
          v-for="item in menuItems"
          :key="item.id"
        >
          <!-- Menu items without children -->
          <q-btn
            v-if="!item.children"
            flat
            no-caps
            :to="item.url"
            :class="{ 'current-link': item.current }"
            class="menu-item-btn"
          >
            <span v-if="item.title === 'Home'" />
            {{ item.title }}
          </q-btn>

          <!-- Menu items with children (dropdown) -->
          <q-btn-dropdown
            v-else
            flat
            no-caps
            :label="item.title"
            :class="{ 'current-link': item.current }"
            class="menu-item-btn"
            dropdown-icon="expand_more"
          >
            <q-list>
              <q-item
                v-for="child in item.children"
                :key="child.id"
                v-close-popup
                clickable
                :to="child.url"
                :class="{ 'current-menu-item': child.current }"
                class="submenu-item"
              >
                <q-item-section>
                  <q-item-label>{{ child.title }}</q-item-label>
                </q-item-section>
              </q-item>
            </q-list>
          </q-btn-dropdown>
        </template>
      </div>
    </div>
    <!-- Mobile Menu Button - só visível em mobile -->
    <div class="mobile-menu-toggle lt-md">
      <q-btn
        flat
        dense
        round
        icon="menu"
        class="menu-toggle-btn"
        @click="toggleMobileMenu"
      />
    </div>

    <!-- Mobile Menu Drawer -->
    <q-drawer
      v-model="isMobileMenuOpen"
      overlay
      behavior="mobile"
      side="right"
      width="300"
      class="mobile-drawer"
    >
      <q-scroll-area class="fit">
        <div class="q-pa-md">
          <q-list separator>
            <template
              v-for="item in menuItems"
              :key="item.id"
            >
              <!-- Menu items without children -->
              <q-item
                v-if="!item.children"
                v-ripple
                clickable
                :to="item.url"
                :class="{ 'current-menu-item': item.current }"
                @click="closeMobileMenu"
              >
                <q-item-section>
                  <q-item-label class="text-weight-medium">
                    {{ item.title }}
                  </q-item-label>
                </q-item-section>
              </q-item>

              <!-- Menu items with children -->
              <q-expansion-item
                v-else
                :label="item.title"
                :class="{ 'current-menu-item': item.current }"
                class="text-weight-medium"
              >
                <q-list>
                  <q-item
                    v-for="child in item.children"
                    :key="child.id"
                    v-ripple
                    clickable
                    :to="child.url"
                    :class="{ 'current-menu-item': child.current }"
                    class="q-pl-lg"
                    @click="closeMobileMenu"
                  >
                    <q-item-section>
                      <q-item-label>{{ child.title }}</q-item-label>
                    </q-item-section>
                  </q-item>
                </q-list>
              </q-expansion-item>
            </template>
          </q-list>
        </div>
      </q-scroll-area>
    </q-drawer>
  </q-toolbar>
</template>

<script setup>
import { ref, reactive } from 'vue'
import ApexLogo from '../icons/ApexLogo.vue'
import SearchIcon from '@/Components/icons/SearchIcon.vue'

// Menu data
const menuItems = reactive([
  {
    id: 1,
    title: 'Home',
    url: '/',
    current: true
  },
  {
    id: 2,
    title: 'Empresa',
    url: '/sobre-nos'
  },
  {
    id: 3,
    title: 'Lançamentos',
    url: '/lancamentos'
  },
  {
    id: 4,
    title: 'Produtos',
    url: '/produtos'
  },
  {
    id: 5,
    title: 'Serviços',
    url: '/servicos'
  },
  {
    id: 6,
    title: 'Aplicações',
    url: '/aplicacoes'
  },
  {
    id: 7,
    title: 'Localização e contato',
    url: '/contato',
    children: [
      { id: 71, title: 'Serviço e suporte', url: '/contato/servico-e-suporte' },
      { id: 72, title: 'FAQ – Perguntas Frequentes', url: '/contato/faq-perguntas-frequentes' }
    ]
  }
])

// Emits
defineEmits(['toggle-search'])

// State
const isMobileMenuOpen = ref(false)

// Methods
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}
</script>

  <style lang="scss" scoped>
  .main-navigation {
    padding: 0.5rem 1rem;
    min-height: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  // Logo sempre à esquerda
  .logo-section {
    flex-shrink: 0;
  }

  // Desktop menu à direita
  .desktop-menu {
    display: flex;
    justify-content: flex-end;
    flex: 1;
    margin-left: 2rem;
  }

  .menu-wrapper {
    display: flex;
    align-items: center;
    gap: 1rem;
    flex-wrap: nowrap;
  }

  .menu-item-btn {
    color: #333;
    font-weight: 500;
    text-transform: uppercase;
    font-size: 0.9rem;
    padding: 0.5rem 1rem;
    transition: color 0.3s ease;
    white-space: nowrap;

    &:hover,
    &.current-link {
      color: #072ab0;
    }

    &.current-link {
      font-weight: 600;
    }
  }

  // Submenu styling
  :deep(.q-btn-dropdown__arrow) {
    margin-left: 4px;
  }

  .submenu-item {
    padding: 0.75rem 1.5rem;

    &:hover {
      background-color: #f8f9fa;
    }

    &.current-menu-item {
      background-color: #f8f9fa;
      color: #072ab0;
    }
  }

  // Mobile menu toggle à direita
  .mobile-menu-toggle {
    display: flex;
    align-items: center;
  }

  .menu-toggle-btn {
    color: #072ab0;
  }

  // Mobile drawer styling
  .mobile-drawer {
    .current-menu-item {
      background-color: #f0f4ff;
      color: #072ab0;

      .q-item-label {
        font-weight: 600;
      }
    }
  }

  // Responsive adjustments
  @media (max-width: 1200px) {
    .menu-wrapper {
      gap: 0.5rem;
    }

    .menu-item-btn {
      padding: 0.5rem 0.75rem;
      font-size: 0.85rem;
    }
  }

  @media (max-width: 1024px) {
    .main-navigation {
      padding: 0.5rem;
    }

    .desktop-menu {
      margin-left: 1rem;
    }

    .menu-item-btn {
      padding: 0.4rem 0.6rem;
      font-size: 0.8rem;
    }
  }

  // Garantir que em mobile só apareça logo e botão
  @media (max-width: 600px) {
    .main-navigation {
      padding: 0.5rem 1rem;
    }
  }
  </style>
