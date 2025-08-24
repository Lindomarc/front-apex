<template>
  <section class="industries-section">
    <div class="container">
      <div class="row justify-content-between">
        <!-- Content Column -->
        <div class="col-lg-5 industry-content">
          <h2>{{ industriesData.title }}</h2>
          <div
            class="industry-description"
            v-html="industriesData.description"
          />
        </div>

        <!-- Industries List Column -->
        <div class="col-lg-6 industries-list">
          <div class="industries-grid">
            <div
              v-for="industry in industriesData.items"
              :key="industry.id"
              class="industry-item"
            >
              <div class="industry-icon-wrapper">
                <img
                  :src="industry.icon"
                  :alt="`Ícone ${industry.title}`"
                  class="industry-icon"
                  loading="lazy"
                  @error="onImageError"
                >
              </div>
              <div class="industry-text">
                <h4 class="industry-title">
                  {{ industry.title }}
                </h4>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// Props
defineProps({
  industriesData: {
    type: Object,
    required: true
  }
})

// Methods
const onImageError = (event) => {
  console.warn('Failed to load industry icon:', event.target.src)
}
</script>


<style >
main{
  background: #fff;
}
</style>