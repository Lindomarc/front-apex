<template>
  <header class="page-header">
    <div class="nav-top">
      <AppNav
        :menu-items="menuItems"
      />

      <!-- Search Icon -->
      <div
        class="search-icon"
        role="button"
        tabindex="0"
        @click="$emit('toggle-search')"
        @keydown.enter="$emit('toggle-search')"
        @keydown.space="$emit('toggle-search')"
      >
        <SearchIcon />
      </div>
    </div>
  </header>
</template>

<script setup>
import SearchIcon from '@/Components/icons/SearchIcon.vue'
import AppNav from './AppNav.vue'
</script>

<style scoped>
/* Header */
.page-header {
  position: relative;
  padding: 1rem;
  background: transparent;
  z-index: 1000;
}

/* Search Icon */
.search-icon {
  position: absolute;
  top: 50%;
  right: 80px;
  transform: translateY(-50%);
  cursor: pointer;
  color: #072ab0;
  padding: 8px;
  border-radius: 50%;
  transition: background-color 0.3s ease;
}

.search-icon:hover,
.search-icon:focus {
  background-color: rgba(7, 42, 176, 0.1);
  outline: none;
}

.search-icon svg {
  width: 24px;
  height: 24px;
}

/* Responsive */
@media (max-width: 1200px) {
  .search-icon {
    right: 120px;
  }
}

@media (max-width: 768px) {
  .search-icon {
    right: 80px;
  }

  .page-header {
    padding: 0.75rem;
  }
}

@media (max-width: 480px) {
  .search-icon {
    right: 60px;
  }

  .search-icon svg {
    width: 20px;
    height: 20px;
  }
}
</style>
