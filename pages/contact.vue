<template>
  <div class="contact-page">
    <!-- Interactive Background with Three.js -->
    <div class="hero-section__background absolute inset-0 z-0">
      <canvas 
        ref="canvas" 
        class="interactive-background__canvas absolute inset-0 w-full h-full" 
        data-engine="three.js r155"
      ></canvas>
    </div>

    <!-- Menu Button -->
    <div class="fixed top-8 right-8 z-50 flex items-center space-x-4">
      <NuxtLink 
        to="/"
        class="hidden sm:block px-6 md:px-8 py-2 md:py-3 rounded-full border-2 border-[#4efeaf]/90 text-[#4efeaf]/90 hover:bg-[#4efeaf] hover:text-black transition-all duration-300 mr-4 backdrop-blur-sm bg-black/20"
      >
        Return Home
      </NuxtLink>
      <button 
        class="w-10 h-10 sm:w-12 sm:h-12 rounded-full border-2 border-[#4efeaf]/90 flex items-center justify-center text-[#4efeaf]/90 hover:bg-[#4efeaf] hover:text-black transition-all duration-300 backdrop-blur-sm bg-black/20"
        @click="toggleMenu"
      >
        <span class="sr-only">Menu</span>
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-menu"><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></svg>
      </button>
    </div>

    <!-- Navigation Menu -->
    <Navigation :is-active="isMenuOpen" @close="closeMenu" />

    <!-- Main Content -->
    <div class="relative z-20">
      <!-- Hero Section -->
      <section class="relative py-24 md:py-32 overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="max-w-7xl mx-auto">
            <!-- Main Heading -->
            <div class="mb-20">
              <h1 class="text-4xl sm:text-5xl md:text-6xl lg:text-[72px] font-normal text-[#4efeaf] leading-[1.15] tracking-normal">
                Let's Create Something Amazing Together
              </h1>
            </div>

            <!-- Contact Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
              <!-- Social Links -->
              <div class="social-links bg-white/5 backdrop-blur-sm p-8 rounded-2xl border border-white/10">
                <h3 class="text-2xl font-medium text-[#4efeaf] mb-6">Connect With Me</h3>
                <div class="grid grid-cols-1 gap-4">
                  <a 
                    href="https://linkedin.com/in/your-profile" 
                    target="_blank"
                    class="social-link group flex items-center space-x-4 p-4 rounded-xl border border-white/10 hover:border-[#4efeaf]/80 transition-all duration-300 hover:bg-[#4efeaf]/90"
                  >
                    <div class="w-12 h-12 rounded-xl bg-[#4efeaf] flex items-center justify-center group-hover:bg-[#4efeaf]/80 transition-colors">
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class=""><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect width="4" height="12" x="2" y="9"/><circle cx="4" cy="4" r="2"/></svg>
                    </div>
                    <div class="flex-1 group-hover:text-black transition-colors">
                      <span class="text-lg font-medium text-white group-hover:text-black transition-colors">LinkedIn</span>
                      <p class="text-white/50 text-sm group-hover:text-black transition-colors">Connect professionally</p>
                    </div>
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-1 transition-transform"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                  </a>

                  <a 
                    href="https://github.com/your-profile" 
                    target="_blank"
                    class="social-link group flex items-center space-x-4 p-4 rounded-xl border border-white/10 hover:border-[#4efeaf]/80 transition-all duration-300 hover:bg-[#4efeaf]/90"
                  >
                    <div class="w-12 h-12 rounded-xl bg-[#4efeaf] flex items-center justify-center group-hover:bg-[#4efeaf]/80 transition-colors">
                      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class=""><path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/><path d="M9 18c-4.51 2-5-2-7-2"/></svg>
                    </div>
                    <div class="flex-1 group-hover:text-black transition-colors">
                      <span class="text-lg font-medium text-white group-hover:text-black transition-colors">GitHub</span>
                      <p class="text-white/50 text-sm group-hover:text-black transition-colors">Check my projects</p>
                    </div>
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-1 transition-transform"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                  </a>

                  <a 
                    href="https://fiverr.com/your-profile" 
                    target="_blank"
                    class="social-link group flex items-center space-x-4 p-4 rounded-xl border border-white/10 hover:border-[#4efeaf]/80 transition-all duration-300 hover:bg-[#4efeaf]/90"
                  >
                    <div class="w-12 h-12 rounded-xl bg-[#4efeaf] flex items-center justify-center group-hover:bg-[#4efeaf]/80 transition-colors overflow-hidden">
                      <img src="/fiverr-app-icon-freelancing-market-is-perfect-for-use-in-any-mobile-app-related-project-modern-design-with-the-iconic-fiver-logo-in-a-clean-use-it-on-your-website-free-vector-removebg-preview.png" alt="Fiverr" class="w-8 h-8 object-contain filter grayscale brightness-60" />
                    </div>
                    <div class="flex-1 group-hover:text-black transition-colors">
                      <span class="text-lg font-medium text-white group-hover:text-black transition-colors">Fiverr</span>
                      <p class="text-white/50 text-sm group-hover:text-black transition-colors">Hire me for projects</p>
                    </div>
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-1 transition-transform"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                  </a>

                  <a 
                    href="https://upwork.com/your-profile" 
                    target="_blank"
                    class="social-link group flex items-center space-x-4 p-4 rounded-xl border border-white/10 hover:border-[#4efeaf]/80 transition-all duration-300 hover:bg-[#4efeaf]/90"
                  >
                    <div class="w-12 h-12 rounded-xl bg-[#4efeaf] flex items-center justify-center group-hover:bg-[#4efeaf]/80 transition-colors overflow-hidden">
                      <img src="/upwork-round-black-logo-icon-735811696609922hnwnyggn9o-removebg-preview.png" alt="Upwork" class="w-8 h-8 object-contain filter grayscale brightness-60" />
                    </div>
                    <div class="flex-1 group-hover:text-black transition-colors">
                      <span class="text-lg font-medium text-white group-hover:text-black transition-colors">Upwork</span>
                      <p class="text-white/50 text-sm group-hover:text-black transition-colors">Find me on Upwork</p>
                    </div>
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-1 transition-transform"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                  </a>
                </div>
              </div>

              <!-- Email Section -->
              <div class="email-section relative overflow-hidden bg-white/5 backdrop-blur-sm p-8 rounded-2xl border border-white/10 group">
                <div class="absolute inset-0 bg-gradient-to-r from-[#4efeaf]/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                <div class="relative z-10">
                  <h3 class="text-2xl font-medium text-[#4efeaf] mb-6">Get in Touch</h3>
                  <div class="space-y-6">
                    <div class="email-display bg-black/20 p-6 rounded-xl border border-[#4efeaf]/20">
                      <p class="text-2xl md:text-3xl font-medium text-[#4efeaf] mb-2">zakaria@ztalali.com</p>
                      <p class="text-white/70">Feel free to reach out for any project or collaboration</p>
                    </div>
                    <div class="flex flex-wrap gap-4">
                      <a 
                        href="mailto:zakaria@ztalali.com"
                        class="flex-1 flex items-center justify-center px-6 py-3 bg-[#4efeaf] text-black rounded-lg hover:bg-[#4efeaf]/90 transition-colors"
                      >
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
                      </a>
                      <button 
                        @click="copyEmail"
                        class="flex-1 flex items-center justify-center px-6 py-3 bg-[#4efeaf]/10 text-[#4efeaf] rounded-lg hover:bg-[#4efeaf]/20 transition-colors relative"
                      >
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
                        <!-- Copied Popup -->
                        <div 
                          v-if="showCopiedPopup"
                          class="absolute -top-12 left-1/2 transform -translate-x-1/2 bg-[#4efeaf] text-black px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap shadow-lg"
                          :class="{ 'opacity-0': !showCopiedPopup }"
                        >
                          Email copied!
                          <!-- Triangle pointer -->
                          <div class="absolute -bottom-1 left-1/2 transform -translate-x-1/2 w-2 h-2 bg-[#4efeaf] rotate-45"></div>
                        </div>
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
      <Footer />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Navigation from '~/components/Navigation.vue'
import Footer from '~/components/Footer.vue'
import * as THREE from 'three'

const isMenuOpen = ref(false)
const canvas = ref(null)

// Three.js setup
let scene, camera, renderer, particles
let animationFrameId
let targetX = 0
let targetY = 0
let windowHalfX = 0
let windowHalfY = 0

// Mouse position tracking
const mouseX = ref(0)
const mouseY = ref(0)

// Three.js initialization
const initThreeJS = () => {
  windowHalfX = window.innerWidth / 2
  windowHalfY = window.innerHeight / 2

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  renderer = new THREE.WebGLRenderer({ 
    canvas: canvas.value,
    alpha: true,
    antialias: true 
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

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

  document.addEventListener('mousemove', onDocumentMouseMove)
}

const onDocumentMouseMove = (event) => {
  mouseX.value = (event.clientX - windowHalfX)
  mouseY.value = (event.clientY - windowHalfY)
}

const animate = () => {
  animationFrameId = requestAnimationFrame(animate)
  
  if (particles) {
    particles.rotation.x += 0.002
    particles.rotation.y += 0.002
    
    targetX = mouseX.value * 0.001
    targetY = mouseY.value * 0.001
    
    particles.rotation.x += 0.08 * (targetY - particles.rotation.x)
    particles.rotation.y += 0.08 * (targetX - particles.rotation.y)

    const time = Date.now() * 0.0002
    particles.position.y = Math.sin(time) * 0.1
  }
  
  renderer.render(scene, camera)
}

const handleResize = () => {
  if (camera && renderer) {
    camera.aspect = window.innerWidth / window.innerHeight
    camera.updateProjectionMatrix()
    renderer.setSize(window.innerWidth, window.innerHeight)
  }
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const showCopiedPopup = ref(false)

const copyEmail = () => {
  navigator.clipboard.writeText('zakaria@ztalali.com')
    .then(() => {
      showCopiedPopup.value = true
      setTimeout(() => {
        showCopiedPopup.value = false
      }, 2000) // Hide popup after 2 seconds
    })
    .catch(err => {
      console.error('Failed to copy email:', err)
    })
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
.contact-page {
  position: relative;
  min-height: 100vh;
  background-color: black;
  overflow: hidden;
}

.hero-section__background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.social-link {
  transition: all 0.3s ease;
}

.social-link:hover {
  transform: translateY(-2px);
}

.email-section {
  transition: all 0.3s ease;
}

.email-section:hover {
  transform: translateY(-2px);
}

.social-link .w-12 {
  background: #4efeaf;
}
.social-link svg {
  stroke: #222;
}
.social-link img {
  filter: grayscale(1) brightness(0.4);
}
.social-link:hover .w-12 {
  background: #4efeafcc;
}
.social-link:hover span,
.social-link:hover p,
.social-link:hover .flex-1 {
  color: #000 !important;
}

/* Responsive adjustments */
@media (max-width: 640px) {
  .contact-page {
    padding: 2rem 1rem;
  }
}

/* Add styles for the popup animation */
.absolute {
  transition: opacity 0.3s ease;
}

.absolute.opacity-0 {
  opacity: 0;
  pointer-events: none;
}
</style> 