<template>
  <svg
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    :class="iconClass"
    role="img"
    :aria-label="ariaLabel"
  >
    <path
      d="M21 21L16.514 16.506L21 21ZM19 10.5C19 15.194 15.194 19 10.5 19C5.806 19 2 15.194 2 10.5C2 5.806 5.806 2 10.5 2C15.194 2 19 5.806 19 10.5Z"
      :stroke="color"
      :stroke-width="strokeWidth"
      stroke-linecap="round"
      stroke-linejoin="round"
      :fill="fill"
    />
  </svg>
</template>

<script setup>
// Props
defineProps({
  size: {
    type: [String, Number],
    default: 24
  },
  color: {
    type: String,
    default: 'currentColor'
  },
  strokeWidth: {
    type: [String, Number],
    default: 2
  },
  fill: {
    type: String,
    default: 'none'
  },
  iconClass: {
    type: String,
    default: 'search-icon'
  },
  ariaLabel: {
    type: String,
    default: 'Search'
  }
})
</script>

  <style scoped>
  .search-icon {
    transition: transform 0.2s ease, color 0.2s ease;
  }

  .search-icon:hover {
    transform: scale(1.1);
  }

  /* Accessibility */
  @media (prefers-reduced-motion: reduce) {
    .search-icon {
      transition: none;
    }

    .search-icon:hover {
      transform: none;
    }
  }
  </style>
