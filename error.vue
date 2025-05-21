<template>
  <div class="error-page">
    <!-- Logo -->
    <div class="navigation-logo">
      <NuxtLink to="/">
        <img src="/logo-talali.png" alt="Logo Talali" class="logo-img" />
      </NuxtLink>
    </div>

    <!-- Menu Button -->
    <div class="fixed top-4 sm:top-6 md:top-8 right-4 sm:right-6 md:right-8 z-30 flex items-center">
      <NuxtLink 
        to="/contact"
        class="hidden sm:block px-6 md:px-8 py-2 md:py-3 rounded-full border-2 border-[#00FFB2]/90 text-[#00FFB2]/90 hover:bg-[#00FFB2] hover:text-black transition-all duration-300 mr-4 backdrop-blur-sm bg-black/20"
      >
        Get In Touch
      </NuxtLink>
      <button 
        class="w-10 h-10 sm:w-12 sm:h-12 rounded-full border-2 border-[#00FFB2]/90 flex items-center justify-center text-[#00FFB2]/90 hover:bg-[#00FFB2] hover:text-black transition-all duration-300 backdrop-blur-sm bg-black/20"
        @click="toggleMenu"
      >
        <span class="sr-only">Menu</span>
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-menu"><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></svg>
      </button>
    </div>

    <!-- Navigation Menu -->
    <Navigation :is-active="isMenuOpen" @close="closeMenu" />

    <!-- Main Content -->
    <section class="error-section relative w-full min-h-screen overflow-hidden">
      <!-- Interactive Background with Three.js -->
      <div class="error-section__background absolute inset-0 z-0">
        <canvas 
          ref="canvas" 
          class="interactive-background__canvas absolute inset-0 w-full h-full" 
          data-engine="three.js r155"
        ></canvas>
      </div>

      <!-- Content Container -->
      <div class="relative z-20 container mx-auto px-4 sm:px-6 lg:px-8 h-screen flex items-center justify-center">
        <div class="text-center w-full max-w-6xl mx-auto">
          <!-- Error Number -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <h1 class="text-9xl sm:text-[12rem] md:text-[15rem] lg:text-[18rem] xl:text-[20rem] font-bold text-[#00FFB2]/95 leading-none animate-float">
              {{ error.statusCode }}
            </h1>
          </div>
          
          <!-- Error Message -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <p class="text-2xl sm:text-3xl md:text-4xl lg:text-5xl text-[#00FFB2]/80 max-w-2xl mx-auto px-4 animate-fadeInUp">
              {{ errorMessage }}
            </p>
          </div>

          <!-- Return Home Button -->
          <div class="mt-12">
            <NuxtLink 
              to="/"
              class="inline-block px-8 py-4 rounded-full border-2 border-[#00FFB2]/90 text-[#00FFB2]/90 hover:bg-[#00FFB2] hover:text-black transition-all duration-300 backdrop-blur-sm bg-black/20 text-xl font-medium animate-fadeInUp"
            >
              Return Home
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import * as THREE from 'three'
import Navigation from '~/components/Navigation.vue'
import Footer from '~/components/Footer.vue'

// Props for error handling
const props = defineProps({
  error: {
    type: Object,
    required: true
  }
})

// Computed error message based on status code
const errorMessage = computed(() => {
  switch (props.error.statusCode) {
    case 404:
      return 'Oops! Page not found'
    case 403:
      return 'Access forbidden'
    case 500:
      return 'Internal server error'
    case 503:
      return 'Service unavailable'
    default:
      return props.error.message || 'Something went wrong'
  }
})

// Refs for menu and canvas
const isMenuOpen = ref(false)
const canvas = ref(null)

// Three.js setup
let scene, camera, renderer, particles
let animationFrameId
let targetX = 0
let targetY = 0
let windowHalfX = 0
let windowHalfY = 0

const initThreeJS = () => {
  // Update window dimensions
  windowHalfX = window.innerWidth / 2
  windowHalfY = window.innerHeight / 2

  // Scene setup
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  renderer = new THREE.WebGLRenderer({ 
    canvas: canvas.value,
    alpha: true,
    antialias: true 
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  // Particles setup
  const particlesGeometry = new THREE.BufferGeometry()
  const particlesCount = 2000
  const posArray = new Float32Array(particlesCount * 3)

  for(let i = 0; i < particlesCount * 3; i++) {
    posArray[i] = (Math.random() - 0.5) * 5
  }

  particlesGeometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3))
  const particlesMaterial = new THREE.PointsMaterial({
    size: 0.006,
    color: '#00FFB2',
    transparent: true,
    opacity: 0.8
  })

  particles = new THREE.Points(particlesGeometry, particlesMaterial)
  scene.add(particles)

  camera.position.z = 2

  // Add mouse move event listener
  document.addEventListener('mousemove', onDocumentMouseMove)
}

const onDocumentMouseMove = (event) => {
  targetX = (event.clientX - windowHalfX) * 0.001
  targetY = (event.clientY - windowHalfY) * 0.001
}

const animate = () => {
  if (!particles) return

  // Smooth mouse movement
  particles.rotation.x += 0.002 + (targetY - particles.rotation.x) * 0.08
  particles.rotation.y += 0.002 + (targetX - particles.rotation.y) * 0.08

  // Add some vertical movement
  const time = Date.now() * 0.0002
  particles.position.y = Math.sin(time) * 0.1

  renderer.render(scene, camera)
  animationFrameId = requestAnimationFrame(animate)
}

const handleResize = () => {
  if (!camera || !renderer) return

  windowHalfX = window.innerWidth / 2
  windowHalfY = window.innerHeight / 2

  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

onMounted(() => {
  if (process.client) {
    initThreeJS()
    animate()
    window.addEventListener('resize', handleResize)
  }
})

onUnmounted(() => {
  if (process.client) {
    if (animationFrameId) {
      cancelAnimationFrame(animationFrameId)
    }
    window.removeEventListener('resize', handleResize)
    document.removeEventListener('mousemove', onDocumentMouseMove)
    
    // Cleanup Three.js
    if (renderer) {
      renderer.dispose()
    }
    if (particles) {
      particles.geometry.dispose()
      particles.material.dispose()
    }
  }
})
</script>

<style scoped>
.error-section {
  background-color: black;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

.animate-fadeInUp {
  animation: fadeInUp 1s ease-out forwards;
}

.animate-float {
  animation: float 6s ease-in-out infinite;
}

.navigation-logo {
  position: fixed;
  top: 24px;
  left: 32px;
  z-index: 100;
}

.logo-img {
  height: 60px;
  max-width: 180px;
  width: auto;
  object-fit: contain;
  transition: transform 0.2s;
}

.logo-img:hover {
  transform: scale(1.07) rotate(-2deg);
}

/* Responsive adjustments */
@media (max-width: 640px) {
  .error-section {
    padding: 2rem 0;
  }
}
</style> 