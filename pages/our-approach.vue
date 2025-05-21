<template>
  <div class="approach-page">
    <!-- Logo -->
    <div class="navigation-logo">
      <NuxtLink to="/">
        <img src="/logo-talali.png" alt="Logo Talali" class="logo-img" />
      </NuxtLink>
    </div>

    <!-- Menu Button -->
    <div 
      class="fixed top-4 sm:top-6 md:top-8 right-4 sm:right-6 md:right-8 z-30 flex items-center"
    >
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

    <!-- Hero Section -->
    <section 
      class="hero-section relative w-full min-h-screen overflow-hidden"
      @mouseenter="handleHeroEnter"
      @mouseleave="handleHeroLeave"
    >
      <!-- Interactive Background with Three.js -->
      <div class="hero-section__background absolute inset-0 z-0">
        <canvas 
          ref="canvas" 
          class="interactive-background__canvas absolute inset-0 w-full h-full" 
          data-engine="three.js r155"
        ></canvas>
      </div>

      <!-- Tailwind Grid Overlay -->
      <div class="absolute inset-0 z-10 bg-[url('/grid.svg')] bg-repeat opacity-0"></div>
      
      <!-- Content Container -->
      <div class="relative z-20 container mx-auto px-4 sm:px-6 lg:px-8 h-screen flex items-center justify-center">
        <div class="text-center w-full max-w-6xl mx-auto">
          <!-- Main Heading -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <h1 class="text-5xl sm:text-6xl md:text-7xl lg:text-8xl xl:text-9xl 2xl:text-[10rem] font-bold text-[#00FFB2]/95 leading-tight sm:leading-none">
              <span class="block animate-fadeInUp">Our</span>
              <span class="block animate-fadeInUp">Approach</span>
            </h1>
          </div>
          
          <!-- Subheading -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <p class="text-base sm:text-lg md:text-xl lg:text-2xl text-[#00FFB2]/80 max-w-2xl mx-auto px-4">
              Discover how we transform ideas into exceptional digital experiences through our unique methodology and creative process.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Transition Paragraph Section -->
    <section class="transition-section relative w-full py-24 bg-black">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center relative">
          <!-- Masked Text -->
          <div 
            class="masked-text"
            :style="{
              WebkitMaskPosition: `${mousePosition.x - (maskSize/2)}px ${mousePosition.y - (maskSize/2)}px`,
              WebkitMaskSize: `${maskSize}px`,
            }"
          >
            <p 
              class="text-[#00FFB2]/80 text-xl md:text-2xl leading-relaxed"
              @mouseenter="handleMaskHover(true)"
              @mouseleave="handleMaskHover(false)"
            >
              At the heart of our approach lies a deep commitment to innovation and excellence. We believe that every digital solution should not only meet but exceed expectations, creating experiences that resonate with users and drive meaningful results for our clients.
            </p>
          </div>

          <!-- Base Text -->
          <div class="base-text">
            <p class="text-white/30 text-xl md:text-2xl leading-relaxed">
              At the heart of our approach lies a deep commitment to innovation and excellence. We believe that every digital solution should not only meet but exceed expectations, creating experiences that resonate with users and drive meaningful results for our clients.
            </p>
          </div>
        </div>
      </div>
      <!-- Decorative Elements -->
      <div class="absolute bottom-0 left-0 w-full h-px bg-gradient-to-r from-transparent via-[#00FFB2]/20 to-transparent"></div>
      <div class="absolute top-0 left-0 w-full h-px bg-gradient-to-r from-transparent via-[#00FFB2]/20 to-transparent"></div>
    </section>

    <!-- New Card Section -->
    <section class="split-section relative w-full min-h-screen overflow-hidden">
      <!-- Vision Section -->
      <div class="vision-section relative w-full min-h-[50vh] bg-[#0A0A0A] flex items-center">
        <div class="container mx-auto px-4 py-16">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <!-- Image (Left) -->
            <div class="vision-image-container relative">
              <div class="aspect-square rounded-2xl overflow-hidden bg-[#00FFB2]/10 backdrop-blur-sm border border-[#00FFB2]/20">
                <svg 
                  class="w-full h-full p-12 vision-animation text-[#00FFB2]" 
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="1.5" 
                  stroke-linecap="round" 
                  stroke-linejoin="round"
                >
                  <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/>
                  <circle cx="12" cy="12" r="3"/>
                </svg>
              </div>
              <div class="absolute -bottom-6 -right-6 w-32 h-32 bg-[#00FFB2]/5 rounded-full blur-2xl"></div>
            </div>
            
            <!-- Content (Right) -->
            <div class="vision-content space-y-8">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                01/ <span class="ml-2">Our Vision</span>
              </h3>
              <h2 class="text-4xl sm:text-5xl md:text-6xl font-bold text-white leading-tight">
                Crafting digital experiences that inspire and transform
              </h2>
              <p class="text-white/70 text-xl leading-relaxed">
                We envision a digital landscape where creativity meets functionality, where every interaction tells a story, and where technology serves as a canvas for innovation.
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Mission Section -->
      <div class="mission-section relative w-full min-h-[50vh] bg-[#104911] flex items-center">
        <div class="container mx-auto px-4 py-16">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <!-- Content (Left) -->
            <div class="mission-content space-y-8">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                02/ <span class="ml-2">Our Mission</span>
              </h3>
              <h2 class="text-4xl sm:text-5xl md:text-6xl font-bold text-white leading-tight">
                Empowering businesses through innovation
              </h2>
              <p class="text-white/70 text-xl leading-relaxed">
                To empower businesses with cutting-edge digital solutions that drive growth, enhance user experiences, and create lasting impact in the digital world.
              </p>
            </div>

            <!-- Image (Right) -->
            <div class="mission-image-container relative">
              <div class="aspect-square rounded-2xl overflow-hidden bg-[#00FFB2]/10 backdrop-blur-sm border border-[#00FFB2]/20">
                <svg 
                  class="w-full h-full p-12 mission-animation text-[#00FFB2]" 
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="1.5" 
                  stroke-linecap="round" 
                  stroke-linejoin="round"
                >
                  <path d="M12 2L2 7l10 5 10-5-10-5z"/>
                  <path d="M2 17l10 5 10-5"/>
                  <path d="M2 12l10 5 10-5"/>
                </svg>
              </div>
              <div class="absolute -bottom-6 -left-6 w-32 h-32 bg-[#00FFB2]/5 rounded-full blur-2xl"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import Navigation from '~/components/Navigation.vue'
import Footer from '~/components/Footer.vue'
import AnimatedText from '~/components/AnimatedText.vue'

// Refs for mouse position and hero state
const mousePosition = ref({ x: 0, y: 0 })
const isMouseInHero = ref(false)
const canvas = ref(null)
const isMenuOpen = ref(false)

// Three.js setup
let scene, camera, renderer, particles
let animationFrameId
let mouseX = 0
let mouseY = 0
let targetX = 0
let targetY = 0
let windowHalfX = 0
let windowHalfY = 0

// Mask effect variables
const maskSize = ref(40)
const isMaskHovered = ref(false)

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
  mouseX = (event.clientX - windowHalfX)
  mouseY = (event.clientY - windowHalfY)
}

const animate = () => {
  if (!particles) return

  // Smooth mouse movement
  targetX = mouseX * 0.001
  targetY = mouseY * 0.001

  // Constant rotation - Augmenté la vitesse de base
  const constantRotation = 0.002 // Augmenté de 0.0005 à 0.002
  const mouseInfluence = 0.08 // Augmenté de 0.05 à 0.08

  // Update particle rotation based on mouse position and constant movement
  particles.rotation.x += constantRotation + (targetY - particles.rotation.x) * mouseInfluence
  particles.rotation.y += constantRotation + (targetX - particles.rotation.y) * mouseInfluence

  // Add some vertical movement - Augmenté la vitesse du mouvement vertical
  const time = Date.now() * 0.0002 // Augmenté de 0.0001 à 0.0002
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

const handleHeroEnter = () => {
  isMouseInHero.value = true
}

const handleHeroLeave = () => {
  isMouseInHero.value = false
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

// Update mask size based on hover state with smooth transition
const handleMaskHover = (isHovered) => {
  isMaskHovered.value = isHovered
  const targetSize = isHovered ? 400 : 40
  const duration = 500 // 500ms transition
  const startSize = maskSize.value
  const startTime = performance.now()

  const animate = (currentTime) => {
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / duration, 1)
    
    // Easing function for smooth animation
    const easeProgress = 1 - Math.pow(1 - progress, 3) // Cubic ease-out
    
    maskSize.value = startSize + (targetSize - startSize) * easeProgress

    if (progress < 1) {
      requestAnimationFrame(animate)
    }
  }

  requestAnimationFrame(animate)
}

onMounted(() => {
  // Initialize Three.js only on client-side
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
.hero-section {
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

.animate-fadeInUp {
  animation: fadeInUp 1s ease-out forwards;
}

.animate-fadeInUp:nth-child(2) {
  animation-delay: 0.2s;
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

.split-section {
  position: relative;
  width: 100%;
  min-height: 100vh;
  color: white;
  font-family: 'HK Grotesk', sans-serif;
}

.vision-section, .mission-section {
  position: relative;
  overflow: hidden;
}

.vision-section::after, .mission-section::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 178, 0.2), transparent);
}

.vision-image-container, .mission-image-container {
  position: relative;
  transition: transform 0.5s ease;
}

.vision-image-container:hover, .mission-image-container:hover {
  transform: translateY(-10px);
}

.vision-image-container:hover .vision-animation,
.mission-image-container:hover .mission-animation {
  animation-play-state: paused;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-15px) rotate(5deg);
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1) rotate(0deg);
  }
  50% {
    transform: scale(1.1) rotate(-5deg);
  }
}

.vision-animation {
  animation: float 3s ease-in-out infinite;
}

.mission-animation {
  animation: pulse 3s ease-in-out infinite;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .vision-section, .mission-section {
    min-height: auto;
    padding: 4rem 0;
  }
  
  .vision-content, .mission-content {
    order: 1;
  }
  
  .vision-image-container, .mission-image-container {
    order: 2;
  }
}

.transition-section {
  position: relative;
  overflow: hidden;
}

.transition-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle at center, rgba(0, 255, 178, 0.05) 0%, transparent 70%);
  pointer-events: none;
}

.masked-text {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  -webkit-mask-repeat: no-repeat;
  mask-repeat: no-repeat;
  -webkit-mask-image: radial-gradient(circle, black 0%, transparent 100%);
  mask-image: radial-gradient(circle, black 0%, transparent 100%);
  transition: -webkit-mask-size 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}

.base-text {
  position: relative;
  z-index: 1;
}

.masked-text p {
  margin: 0;
  padding: 0;
}
</style> 