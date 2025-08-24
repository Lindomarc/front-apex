<template>
  <div
    class="search-overlay"
    :class="{ active: isVisible }"
    role="dialog"
    aria-modal="true"
    aria-labelledby="search-label"
    @click.self="closeSearch"
  >
    <div class="search-container">
      <!-- Close Button -->
      <button
        class="search-close"
        aria-label="Fechar busca"
        @click="closeSearch"
      >
        ×
      </button>

      <!-- Search Form -->
      <form
        class="search-form"
        @submit.prevent="performSearch"
      >
        <label
          id="search-label"
          for="search-input"
          class="visually-hidden"
        >
          Buscar no site
        </label>
        <input
          id="search-input"
          ref="searchInput"
          v-model="searchQuery"
          type="text"
          class="search-input"
          placeholder="Digite pelo menos 3 caracteres para buscar..."
          autocomplete="off"
          @input="handleInput"
        >
        <button
          type="submit"
          class="search-button"
          :disabled="!canSearch"
        >
          <SearchIcon />
        </button>
      </form>

      <!-- Search Results -->
      <div
        v-if="showResults"
        class="search-results"
      >
        <!-- Loading State -->
        <div
          v-if="isLoading"
          class="search-loading"
        >
          <div class="loading-spinner" />
          <p>Buscando...</p>
        </div>

        <!-- Results -->
        <div
          v-else-if="results.length > 0"
          class="results-content"
        >
          <h3>Resultados da busca ({{ results.length }})</h3>
          <div class="results-grid">
            <div
              v-for="category in categorizedResults"
              :key="category.type"
              class="result-category"
            >
              <h4>{{ category.title }}</h4>
              <ul class="result-list">
                <li
                  v-for="result in category.items"
                  :key="result.id"
                  class="result-item"
                >
                  <router-link
                    :to="result.url"
                    class="result-link"
                    @click="closeSearch"
                  >
                    <div class="result-content">
                      <h5>{{ result.title }}</h5>
                      <p v-if="result.excerpt">
                        {{ result.excerpt }}
                      </p>
                      <span class="result-type">{{ result.type }}</span>
                    </div>
                  </router-link>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- No Results -->
        <div
          v-else-if="searchQuery.length >= 3"
          class="no-results"
        >
          <h3>Nenhum resultado encontrado</h3>
          <p>Tente usar palavras-chave diferentes ou termos mais gerais.</p>
        </div>
      </div>

      <!-- Search Suggestions -->
      <div
        v-if="!showResults && searchQuery.length === 0"
        class="search-suggestions"
      >
        <h3>Sugestões de busca:</h3>
        <div class="suggestions-list">
          <button
            v-for="suggestion in suggestions"
            :key="suggestion"
            class="suggestion-item"
            @click="searchQuery = suggestion; performSearch()"
          >
            {{ suggestion }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick, watch } from 'vue'
import SearchIcon from '@/Components/icons/SearchIcon.vue'

// Emits
const emit = defineEmits(['close'])

// State
const searchQuery = ref('')
const results = ref([])
const isLoading = ref(false)
const isVisible = ref(false)
const searchInput = ref(null)

// Sample suggestions
const suggestions = ref([
  'transmissores',
  'válvulas',
  'instrumentação',
  'água',
  'papel e celulose',
  'alimentos'
])

// Computed
const canSearch = computed(() => searchQuery.value.length >= 3)
const showResults = computed(() => searchQuery.value.length >= 3)

const categorizedResults = computed(() => {
  const categories = {
    products: { title: 'Produtos', items: [] },
    industries: { title: 'Indústrias', items: [] },
    pages: { title: 'Páginas', items: [] }
  }

  results.value.forEach(result => {
    if (categories[result.category]) {
      categories[result.category].items.push(result)
    }
  })

  return Object.entries(categories)
    .filter(([, category]) => category.items.length > 0)
    .map(([type, category]) => ({ type, ...category }))
})

// Methods
const closeSearch = () => {
  isVisible.value = false
  setTimeout(() => {
    emit('close')
  }, 300)
}

const handleInput = () => {
  if (searchQuery.value.length >= 3) {
    debounceSearch()
  } else {
    results.value = []
  }
}

const debounceSearch = debounce(() => {
  performSearch()
}, 300)

const performSearch = async () => {
  if (!canSearch.value) return

  isLoading.value = true

  try {
    // Simulate API call - replace with actual search implementation
    await new Promise(resolve => setTimeout(resolve, 500))

    // Mock results - replace with actual search results
    results.value = generateMockResults(searchQuery.value)
  } catch (error) {
    console.error('Search error:', error)
    results.value = []
  } finally {
    isLoading.value = false
  }
}

const generateMockResults = (query) => {
  const mockData = [
    {
      id: 1,
      title: 'LUMINA™ Transmissores Ópticos',
      excerpt: 'Transmissores ópticos de alta precisão para medição de turbidez.',
      url: '/lumina-transmissores-opticos',
      type: 'Produto',
      category: 'products'
    },
    {
      id: 2,
      title: 'Água & Águas Residuais',
      excerpt: 'Soluções para tratamento de água e águas residuais.',
      url: '/industrias/agua-aguas-residuais',
      type: 'Indústria',
      category: 'industries'
    },
    {
      id: 3,
      title: 'Sobre nós',
      excerpt: 'Conheça mais sobre a Satron e nossa história.',
      url: '/sobre-nos',
      type: 'Página',
      category: 'pages'
    }
  ]

  return mockData.filter(item =>
    item.title.toLowerCase().includes(query.toLowerCase()) ||
      item.excerpt.toLowerCase().includes(query.toLowerCase())
  )
}

// Utility function for debouncing
function debounce (func, wait) {
  let timeout
  return function executedFunction (...args) {
    const later = () => {
      clearTimeout(timeout)
      func(...args)
    }
    clearTimeout(timeout)
    timeout = setTimeout(later, wait)
  }
}

// Watch for visibility changes
watch(() => isVisible.value, (newVal) => {
  if (newVal) {
    nextTick(() => {
      searchInput.value?.focus()
    })
  }
})

// Lifecycle
onMounted(() => {
  isVisible.value = true

  // Handle escape key
  const handleEscape = (event) => {
    if (event.key === 'Escape') {
      closeSearch()
    }
  }

  document.addEventListener('keydown', handleEscape)

  // Cleanup
  return () => {
    document.removeEventListener('keydown', handleEscape)
  }
})
</script>

  <style scoped>
  /* Search Overlay */
  .search-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(230, 234, 246, 0.95);
    backdrop-filter: blur(10px);
    z-index: 9999;
    padding: 2rem;
    overflow-y: auto;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
  }

  .search-overlay.active {
    opacity: 1;
    visibility: visible;
  }

  .search-container {
    max-width: 800px;
    margin: 0 auto;
    position: relative;
  }

  /* Close Button */
  .search-close {
    position: absolute;
    top: -1rem;
    right: 0;
    background: none;
    border: none;
    font-size: 3rem;
    cursor: pointer;
    color: #072ab0;
    transition: transform 0.2s ease;
    padding: 0;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .search-close:hover {
    transform: scale(1.1);
  }

  /* Search Form */
  .search-form {
    position: relative;
    margin-bottom: 2rem;
    margin-top: 2rem;
  }

  .visually-hidden {
    position: absolute;
    left: -9999px;
    width: 1px;
    height: 1px;
    overflow: hidden;
  }

  .search-input {
    width: 100%;
    padding: 1rem 4rem 1rem 1rem;
    font-size: 1.25rem;
    border: 2px solid #072ab0;
    border-radius: 8px;
    background: #fff;
    color: #072ab0;
    outline: none;
    transition: box-shadow 0.3s ease;
  }

  .search-input:focus {
    box-shadow: 0 0 0 3px rgba(7, 42, 176, 0.2);
  }

  .search-input::placeholder {
    color: #999;
  }

  .search-button {
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    background: #072ab0;
    border: none;
    border-radius: 6px;
    padding: 0.75rem;
    cursor: pointer;
    transition: background-color 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .search-button:hover:not(:disabled) {
    background: #0056b3;
  }

  .search-button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .search-button svg {
    width: 20px;
    height: 20px;
    fill: white;
  }

  /* Search Results */
  .search-results h3 {
    color: #072ab0;
    margin-bottom: 1.5rem;
    font-size: 1.5rem;
  }

  /* Loading State */
  .search-loading {
    text-align: center;
    padding: 2rem;
    color: #072ab0;
  }

  .loading-spinner {
    width: 40px;
    height: 40px;
    border: 3px solid #e0e0e0;
    border-top: 3px solid #072ab0;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin: 0 auto 1rem;
  }

  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

  /* Results Grid */
  .results-grid {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .result-category h4 {
    color: #072ab0;
    margin-bottom: 1rem;
    font-size: 1.2rem;
    border-bottom: 1px solid #e0e0e0;
    padding-bottom: 0.5rem;
  }

  .result-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 1rem;
  }

  .result-item {
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .result-item:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  .result-link {
    text-decoration: none;
    color: inherit;
    display: block;
    padding: 1.5rem;
    position: relative;
  }

  .result-link::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
  }

  .result-content h5 {
    color: #072ab0;
    margin: 0 0 0.5rem 0;
    font-size: 1.1rem;
    font-weight: 600;
  }

  .result-content p {
    color: #666;
    margin: 0 0 0.5rem 0;
    line-height: 1.4;
    font-size: 0.9rem;
  }

  .result-type {
    display: inline-block;
    background: #f0f0f0;
    color: #666;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.8rem;
    font-weight: 500;
  }

  /* No Results */
  .no-results {
    text-align: center;
    padding: 3rem 2rem;
    color: #666;
  }

  .no-results h3 {
    color: #072ab0;
    margin-bottom: 1rem;
  }

  /* Search Suggestions */
  .search-suggestions {
    padding: 2rem 0;
  }

  .search-suggestions h3 {
    color: #072ab0;
    margin-bottom: 1rem;
    font-size: 1.2rem;
  }

  .suggestions-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .suggestion-item {
    background: white;
    border: 2px solid #e0e0e0;
    border-radius: 20px;
    padding: 0.5rem 1rem;
    cursor: pointer;
    transition: all 0.2s ease;
    font-size: 0.9rem;
    color: #666;
  }

  .suggestion-item:hover {
    border-color: #072ab0;
    color: #072ab0;
    background: #f8f9fa;
  }

  /* Responsive */
  @media (max-width: 768px) {
    .search-overlay {
      padding: 1rem;
    }

    .search-close {
      font-size: 2rem;
      width: 40px;
      height: 40px;
    }

    .search-input {
      font-size: 1.1rem;
      padding: 0.875rem 3.5rem 0.875rem 1rem;
    }

    .search-button {
      right: 6px;
      padding: 0.625rem;
    }

    .results-grid {
      gap: 1rem;
    }

    .result-link {
      padding: 1rem;
    }
  }

  @media (max-width: 480px) {
    .search-overlay {
      padding: 0.5rem;
    }

    .search-form {
      margin-top: 1rem;
    }

    .suggestions-list {
      gap: 0.25rem;
    }

    .suggestion-item {
      padding: 0.375rem 0.75rem;
      font-size: 0.8rem;
    }
  }
  </style>
