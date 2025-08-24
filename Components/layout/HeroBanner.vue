<template>
  <section class="hero-banner">
    <div class="header-video-wrapper">
      <!-- Banner Content -->
      <div class="banner-content">
        <h1 class="hero-title">
          {{ title }}
        </h1>
        <p v-if="subtitle" class="hero-subtitle">
          {{ subtitle }}
        </p>
        <div v-if="showCta" class="hero-cta">
          <router-link :to="ctaLink" class="btn btn-primary">
            {{ ctaText }}
          </router-link>
        </div>
      </div>

      <!-- Background Video -->
      <video
        v-if="videoSrc"
        class="hero-video"
        autoplay
        loop
        muted
        playsinline
        :poster="videoPoster"
        @loadstart="onVideoLoadStart"
        @canplay="onVideoCanPlay"
        @error="onVideoError"
      >
        <source :src="videoSrc" type="video/mp4" />
        Your browser does not support the video tag.
      </video>

      <!-- Fallback Background Image -->
      <div
        v-else-if="backgroundImage"
        class="hero-image"
        :style="{ backgroundImage: `url(${backgroundImage})` }"
      />

      <!-- Overlay -->
      <div class="hero-overlay" :class="{ dark: darkOverlay }" />
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";

// Props
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  subtitle: {
    type: String,
    default: "",
  },
  videoSrc: {
    type: String,
    default: "",
  },
  videoPoster: {
    type: String,
    default: "",
  },
  backgroundImage: {
    type: String,
    default: "",
  },
  darkOverlay: {
    type: Boolean,
    default: false,
  },
  showCta: {
    type: Boolean,
    default: false,
  },
  ctaText: {
    type: String,
    default: "Saiba Mais",
  },
  ctaLink: {
    type: String,
    default: "/sobre-nos",
  },
  height: {
    type: String,
    default: "70vh",
  },
});

// Emits
const emit = defineEmits(["video-loaded", "video-error"]);

// State
const isVideoLoading = ref(true);
const videoError = ref(false);

// Methods
const onVideoLoadStart = () => {
  isVideoLoading.value = true;
};

const onVideoCanPlay = () => {
  isVideoLoading.value = false;
  emit("video-loaded");
};

const onVideoError = (error) => {
  videoError.value = true;
  isVideoLoading.value = false;
  emit("video-error", error);
};

// Lifecycle
onMounted(() => {
  // Add any initialization logic here
});
</script>

<style scoped>
/* Hero Banner */
.hero-banner {
  position: relative;
  height: v-bind("props.height");
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.header-video-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Banner Content */
.banner-content {
  position: relative;
  text-align: center;
  z-index: 3;
  padding: 2rem;
  max-width: 800px;
  width: 100%;
}

.hero-title {
  font-size: clamp(2rem, 5vw, 4rem);
  color: #072ab0;
  margin: 0 0 1rem 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
  font-weight: 700;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  color: #333;
  margin: 0 0 2rem 0;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
  font-weight: 400;
  line-height: 1.4;
}

.hero-cta {
  margin-top: 2rem;
}

.btn {
  display: inline-block;
  padding: 1rem 2rem;
  text-decoration: none;
  border-radius: 6px;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  border: 2px solid transparent;
  cursor: pointer;
}

.btn-primary {
  background: #072ab0;
  color: white;
  border-color: #072ab0;
}

.btn-primary:hover {
  background: #0056b3;
  border-color: #0056b3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(7, 42, 176, 0.3);
}

/* Video */
.hero-video {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: -1;
}

/* Background Image */
.hero-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 1;
}

/* Overlay */
.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
}

/* Loading states */
.hero-banner.loading::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40px;
  height: 40px;
  border: 3px solid #072ab0;
  border-top: 3px solid transparent;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  z-index: 4;
}

@keyframes spin {
  0% {
    transform: translate(-50%, -50%) rotate(0deg);
  }
  100% {
    transform: translate(-50%, -50%) rotate(360deg);
  }
}

/* Responsive */
@media (max-width: 768px) {
  .hero-banner {
    height: 60vh;
    min-height: 400px;
  }

  .banner-content {
    padding: 1rem;
  }

  .hero-title {
    margin-bottom: 0.5rem;
  }

  .hero-subtitle {
    margin-bottom: 1.5rem;
  }

  .btn {
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
  }
}

@media (max-width: 480px) {
  .hero-banner {
    height: 50vh;
    min-height: 350px;
  }
}
</style>
