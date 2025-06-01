<template>
  <div class="expertise-page">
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

    <!-- 1. Hero Section -->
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

      <!-- Content Container -->
      <div class="relative z-20 container mx-auto px-4 sm:px-6 lg:px-8 h-screen flex items-center justify-center">
        <div class="text-center w-full max-w-6xl mx-auto">
          <!-- Main Heading -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <h1 class="text-5xl sm:text-6xl md:text-7xl lg:text-8xl xl:text-9xl 2xl:text-[10rem] font-bold text-[#00FFB2]/95 leading-tight sm:leading-none">
              <span class="block animate-fadeInUp">My</span>
              <span class="block animate-fadeInUp">Expertise</span>
            </h1>
          </div>
          
          <!-- Subheading -->
          <div class="mb-12">
            <p class="text-base sm:text-lg md:text-xl lg:text-2xl text-[#00FFB2]/80 max-w-2xl mx-auto px-4">
              Transforming ideas into exceptional digital experiences through innovative solutions and cutting-edge technologies.
            </p>
          </div>

          <!-- CTA Buttons -->
          <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
            <button class="px-8 py-3 rounded-full bg-[#00FFB2] text-black font-medium hover:bg-[#00FFB2]/80 transition-all duration-300">
              View My Skills
            </button>
            <button class="px-8 py-3 rounded-full border-2 border-[#00FFB2] text-[#00FFB2] font-medium hover:bg-[#00FFB2] hover:text-black transition-all duration-300">
              Explore My Projects
            </button>
            <button class="px-8 py-3 rounded-full bg-black border-2 border-[#00FFB2] text-[#00FFB2] font-medium hover:bg-[#00FFB2] hover:text-black transition-all duration-300">
              Download Resume
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. Mastered Technologies Section -->
    <section class="technologies-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Mastered Technologies</h2>
            <p class="text-[#00FFB2]/80 text-xl">Technologies and tools I'm currently learning and working with</p>
          </div>

          <!-- Technologies Grid -->
          <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-6">
            <div v-for="(tech, index) in technologies" :key="index"
                 class="technology-card p-4 rounded-xl bg-black/50 border border-[#00FFB2]/20 hover:border-[#00FFB2]/40 transition-all duration-300">
              <div class="aspect-square flex items-center justify-center mb-3 p-2">
                <img :src="tech.icon" :alt="tech.name" class="w-10 h-10 object-contain">
              </div>
              <p class="text-center text-white text-sm font-medium">{{ tech.name }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Projects Section -->
    <section class="projects-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Featured Projects</h2>
            <p class="text-[#00FFB2]/80 text-xl">Showcasing my best work and achievements</p>
          </div>

          <!-- Projects Carousel -->
          <div class="relative">
            <!-- Navigation Buttons -->
            <button 
              @click="prevProject" 
              class="absolute left-0 top-1/2 -translate-y-1/2 z-10 w-12 h-12 rounded-full bg-black/50 border border-[#00FFB2]/20 text-[#00FFB2] hover:bg-[#00FFB2] hover:text-black transition-all duration-300 flex items-center justify-center text-2xl font-bold"
            >
              &lt;
            </button>
            <button 
              @click="nextProject" 
              class="absolute right-0 top-1/2 -translate-y-1/2 z-10 w-12 h-12 rounded-full bg-black/50 border border-[#00FFB2]/20 text-[#00FFB2] hover:bg-[#00FFB2] hover:text-black transition-all duration-300 flex items-center justify-center text-2xl font-bold"
            >
              &gt;
            </button>

            <!-- Projects Grid -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 px-12">
              <div v-for="(project, index) in visibleProjects" :key="index"
                   class="project-card group relative overflow-hidden rounded-2xl bg-black/50 border border-[#00FFB2]/20 transition-all duration-500"
                   :class="{
                     'scale-110 z-10 shadow-2xl shadow-[#00FFB2]/20': index === 1,
                     'scale-90 opacity-70': index !== 1
                   }">
                <div class="aspect-video overflow-hidden">
                  <img :src="project.image" :alt="project.title" 
                       class="w-full h-full object-cover transition-transform duration-500"
                       :class="{'group-hover:scale-110': index === 1}">
                </div>
                <div class="p-6">
                  <div class="flex items-center gap-2 mb-3">
                    <span class="px-3 py-1 rounded-full text-sm bg-[#00FFB2]/10 text-[#00FFB2]">{{ project.category }}</span>
                  </div>
                  <h3 class="text-2xl font-semibold text-white mb-2">{{ project.title }}</h3>
                  <p class="text-white/70 mb-4">{{ project.description }}</p>
                  <div class="flex flex-wrap gap-2 mb-4">
                    <span v-for="(tech, techIndex) in project.technologies" :key="techIndex"
                          class="px-2 py-1 rounded text-xs bg-[#00FFB2]/10 text-[#00FFB2]">
                      {{ tech }}
                    </span>
                  </div>
                  <a :href="project.demo" 
                     class="inline-flex items-center text-[#00FFB2] hover:text-[#00FFB2]/80 transition-colors"
                     :class="{'hover:scale-105 transform transition-transform': index === 1}">
                    View Project
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-2" viewBox="0 0 20 20" fill="currentColor">
                      <path fill-rule="evenodd" d="M10.293 3.293a1 1 0 011.414 0l6 6a1 1 0 010 1.414l-6 6a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-4.293-4.293a1 1 0 010-1.414z" clip-rule="evenodd" />
                    </svg>
                  </a>
                </div>
              </div>
            </div>

            <!-- Pagination Dots -->
            <div class="flex justify-center gap-2 mt-8">
              <button 
                v-for="(_, index) in Math.ceil(projects.length / 3)" 
                :key="index"
                @click="goToPage(index)"
                class="w-3 h-3 rounded-full transition-all duration-300"
                :class="currentPage === index ? 'bg-[#00FFB2]' : 'bg-[#00FFB2]/20'"
              ></button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. Academic Background Section -->
    <section class="education-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Academic Background</h2>
            <p class="text-[#00FFB2]/80 text-xl">My educational journey and achievements</p>
          </div>

          <!-- Timeline -->
          <div class="relative">
            <!-- Timeline Line -->
            <div class="absolute left-1/2 transform -translate-x-1/2 h-full w-0.5 bg-[#00FFB2]/20"></div>

            <!-- Timeline Items -->
            <div v-for="(edu, index) in education" :key="index"
                 class="relative mb-12"
                 :class="{ 'ml-auto': index % 2 === 0 }">
              <div class="timeline-item w-1/2 p-6 rounded-2xl bg-black/50 border border-[#00FFB2]/20"
                   :class="{ 'ml-auto': index % 2 === 0, 'mr-auto': index % 2 !== 0 }">
                <div class="absolute top-6 w-4 h-4 rounded-full bg-[#00FFB2]"
                     :class="{ 'left-0 -translate-x-1/2': index % 2 === 0, 'right-0 translate-x-1/2': index % 2 !== 0 }"></div>
                <span class="text-[#00FFB2] text-sm">{{ edu.period }}</span>
                <h3 class="text-xl font-semibold text-white mt-2 mb-2">{{ edu.degree }}</h3>
                <p class="text-white/70 mb-4">{{ edu.institution }}</p>
                <ul class="list-disc list-inside text-white/70 space-y-2">
                  <li v-for="(achievement, achievementIndex) in edu.achievements" :key="achievementIndex">
                    {{ achievement }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. Certifications Section -->
    <section class="certifications-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Certifications</h2>
            <p class="text-[#00FFB2]/80 text-xl">Professional certifications and achievements</p>
          </div>

          <!-- Certifications Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(cert, index) in certifications" :key="index"
                 class="certification-card p-6 rounded-2xl bg-black/50 border border-[#00FFB2]/20 hover:border-[#00FFB2]/40 transition-all duration-300">
              <div class="flex items-start gap-4">
                <div class="w-16 h-16 rounded-xl bg-[#00FFB2]/10 flex items-center justify-center flex-shrink-0">
                  <img :src="cert.icon" :alt="cert.issuer" class="w-8 h-8">
                </div>
                <div class="flex-grow">
                  <h3 class="text-xl font-semibold text-white mb-2">{{ cert.name }}</h3>
                  <p class="text-[#00FFB2] mb-2">{{ cert.issuer }}</p>
                  <p class="text-white/70 mb-4">{{ cert.description }}</p>
                  <div class="flex items-center justify-between">
                    <span class="text-white/50 text-sm">{{ cert.date }}</span>
                    <a :href="cert.link" class="text-[#00FFB2] hover:text-[#00FFB2]/80 transition-colors">
                      View Certificate
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. Research & Publications Section -->
    <section class="research-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Research & Publications</h2>
            <p class="text-[#00FFB2]/80 text-xl">Academic contributions and research work</p>
          </div>

          <!-- Publications Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(pub, index) in publications" :key="index"
                 class="publication-card p-6 rounded-2xl bg-black/50 border border-[#00FFB2]/20 hover:border-[#00FFB2]/40 transition-all duration-300">
              <div class="aspect-[4/3] mb-4 rounded-xl overflow-hidden">
                <img :src="pub.cover" :alt="pub.title" class="w-full h-full object-cover">
              </div>
              <h3 class="text-xl font-semibold text-white mb-2">{{ pub.title }}</h3>
              <p class="text-[#00FFB2] mb-2">{{ pub.authors }}</p>
              <p class="text-white/70 mb-4">{{ pub.abstract }}</p>
              <div class="flex flex-wrap gap-2 mb-4">
                <span v-for="(keyword, keywordIndex) in pub.keywords" :key="keywordIndex"
                      class="px-2 py-1 rounded text-xs bg-[#00FFB2]/10 text-[#00FFB2]">
                  {{ keyword }}
                </span>
              </div>
              <div class="flex items-center justify-between">
                <span class="text-white/50 text-sm">{{ pub.date }}</span>
                <a :href="pub.link" class="text-[#00FFB2] hover:text-[#00FFB2]/80 transition-colors">
                  Read Paper
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. Let's Work Together Section -->
    <section class="cta-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <h2 class="text-4xl md:text-5xl font-bold text-white mb-6">Let's Work Together</h2>
          <p class="text-[#00FFB2]/80 text-xl mb-8">
            Have a project in mind? I'd love to hear about it. Let's create something amazing together.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <NuxtLink 
              to="/contact"
              class="px-8 py-3 rounded-full bg-[#00FFB2] text-black font-medium hover:bg-[#00FFB2]/80 transition-all duration-300"
            >
              Contact Me
            </NuxtLink>
            <button class="px-8 py-3 rounded-full border-2 border-[#00FFB2] text-[#00FFB2] font-medium hover:bg-[#00FFB2] hover:text-black transition-all duration-300">
              Download Resume
            </button>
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
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

// Refs for mouse position and hero state
const mouseX = ref(0)
const mouseY = ref(0)
const isMouseInHero = ref(false)
const canvas = ref(null)
const isMenuOpen = ref(false)

// Three.js setup
let scene, camera, renderer, particles
let animationFrameId
let targetX = 0
let targetY = 0
let windowHalfX = 0
let windowHalfY = 0

// Data
const projects = [
  {
    title: 'Vocoder Java',
    description: 'Développement d\'un vocodeur audio en Java avec traitement du signal en temps réel',
    image: '/projects/vocoder.jpg',
    category: 'Academic Project',
    technologies: ['Java', 'Audio Processing', 'Signal Processing'],
    demo: '#'
  },
  {
    title: 'Site Vitrine Portfolio',
    description: 'Site web personnel présentant mes compétences et réalisations avec design moderne',
    image: '/projects/portfolio.jpg',
    category: 'Web Development',
    technologies: ['Vue.js', 'Nuxt.js', 'Tailwind CSS'],
    demo: '#'
  },
  {
    title: 'E-commerce Platform',
    description: 'Plateforme e-commerce complète avec gestion des stocks et paiement en ligne',
    image: '/projects/ecommerce.jpg',
    category: 'Web Development',
    technologies: ['Vue.js', 'Node.js', 'MongoDB'],
    demo: '#'
  },
  {
    title: 'Machine Virtuelle Java',
    description: 'Implémentation d\'une machine virtuelle Java avec gestion de la mémoire et du bytecode',
    image: '/projects/jvm.jpg',
    category: 'Academic Project',
    technologies: ['Java', 'Bytecode', 'Memory Management'],
    demo: '#'
  },
  {
    title: 'Application JavaFX',
    description: 'Application de bureau moderne avec interface graphique JavaFX',
    image: '/projects/javafx.jpg',
    category: 'Desktop Development',
    technologies: ['Java', 'JavaFX', 'CSS'],
    demo: '#'
  },
  {
    title: 'AI Dashboard',
    description: 'Tableau de bord interactif pour la surveillance et l\'analyse de modèles d\'IA',
    image: '/projects/ai-dashboard.jpg',
    category: 'UI/UX Design',
    technologies: ['React', 'D3.js', 'Python'],
    demo: '#'
  },
  {
    title: 'Mobile Banking App',
    description: 'Application bancaire mobile sécurisée et conviviale',
    image: '/projects/banking.jpg',
    category: 'Mobile Development',
    technologies: ['React Native', 'Firebase', 'Redux'],
    demo: '#'
  },
  {
    title: 'Système de Gestion de Bibliothèque',
    description: 'Application web pour la gestion d\'une bibliothèque avec prêt de livres',
    image: '/projects/library.jpg',
    category: 'Academic Project',
    technologies: ['Java', 'Spring Boot', 'MySQL'],
    demo: '#'
  },
  {
    title: 'Jeu de Plateau en Ligne',
    description: 'Jeu de plateau multijoueur en temps réel avec chat intégré',
    image: '/projects/game.jpg',
    category: 'Game Development',
    technologies: ['Java', 'WebSocket', 'JavaScript'],
    demo: '#'
  }
]

const certifications = [
  {
    name: 'AWS Certified Solutions Architect',
    issuer: 'Amazon Web Services',
    description: 'Professional certification for designing distributed systems on AWS',
    date: '2023',
    icon: '/certifications/aws.png',
    link: '#'
  },
  {
    name: 'Google Cloud Professional Developer',
    issuer: 'Google Cloud',
    description: 'Expertise in building scalable and reliable applications using Google Cloud',
    date: '2023',
    icon: '/certifications/gcp.png',
    link: '#'
  }
]

const publications = [
  {
    title: 'Modern Web Development Patterns',
    authors: 'John Doe, Jane Smith',
    abstract: 'A comprehensive study of modern web development patterns and their impact on performance',
    cover: '/publications/web-dev.jpg',
    keywords: ['Web Development', 'Performance', 'Patterns'],
    date: '2023',
    link: '#'
  },
  {
    title: 'AI in Web Development',
    authors: 'John Doe',
    abstract: 'Exploring the integration of artificial intelligence in modern web applications',
    cover: '/publications/ai-web.jpg',
    keywords: ['AI', 'Web Development', 'Machine Learning'],
    date: '2023',
    link: '#'
  }
]

const education = [
  {
    degree: 'Master of Computer Science',
    institution: 'Stanford University',
    period: '2020 - 2022',
    achievements: [
      'Specialized in Artificial Intelligence',
      'Published 3 research papers',
      'Graduated with honors'
    ]
  },
  {
    degree: 'Bachelor of Computer Science',
    institution: 'MIT',
    period: '2016 - 2020',
    achievements: [
      'Dean\'s List for academic excellence',
      'Led multiple research projects',
      'Internship at Google'
    ]
  }
]

const technologies = [
  { name: 'HTML5', icon: '/icons/html5-brands.svg' },
  { name: 'CSS3', icon: '/icons/css3-alt-brands.svg' },
  { name: 'JavaScript', icon: '/icons/js-brands.svg' },
  { name: 'TypeScript', icon: '/icons/code-solid.svg' },
  { name: 'Vue.js', icon: '/icons/vuejs-brands.svg' },
  { name: 'Python', icon: '/icons/python-brands.svg' },
  { name: 'Java', icon: '/icons/java-brands.svg' },
  { name: 'Git', icon: '/icons/git-alt-brands.svg' },
  { name: 'GitLab', icon: '/icons/gitlab-brands.svg' },
  { name: 'GitHub', icon: '/icons/github-brands.svg' },
  { name: 'MongoDB', icon: '/icons/database-solid.svg' },
  { name: 'MySQL', icon: '/icons/database-solid.svg' },
  { name: 'Figma', icon: '/icons/figma-brands.svg' },
  { name: 'Photoshop', icon: '/icons/photo-film-solid.svg' },
  { name: 'Illustrator', icon: '/icons/pen-nib-solid.svg' },
  { name: 'WordPress', icon: '/icons/wordpress-brands.svg' },
  { name: 'Shopify', icon: '/icons/shopify-brands.svg' },
  { name: 'Tailwind CSS', icon: '/icons/code-solid.svg' },
  { name: 'Canva', icon: '/icons/pen-solid.svg' },
  { name: 'UI/UX Design', icon: '/icons/photo-film-solid.svg' },
  { name: 'Bootstrap', icon: '/icons/bootstrap-brands(1).svg' },
  { name: 'JetBrains', icon: '/icons/code-solid.svg' },
  { name: 'Linux', icon: '/icons/linux-brands(1).svg' },
  { name: 'VSCode', icon: '/icons/code-solid.svg' }
]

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

const handleResize = () => {
  if (camera && renderer) {
    camera.aspect = window.innerWidth / window.innerHeight
    camera.updateProjectionMatrix()
    renderer.setSize(window.innerWidth, window.innerHeight)
  }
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

// Dans la partie script, ajoutez ces refs et méthodes :
const currentPage = ref(0)
const autoScrollInterval = ref(null)

const visibleProjects = computed(() => {
  const start = currentPage.value * 3
  return projects.slice(start, start + 3)
})

const nextProject = () => {
  currentPage.value = (currentPage.value + 1) % Math.ceil(projects.length / 3)
}

const prevProject = () => {
  currentPage.value = (currentPage.value - 1 + Math.ceil(projects.length / 3)) % Math.ceil(projects.length / 3)
}

const goToPage = (page) => {
  currentPage.value = page
}

const startAutoScroll = () => {
  autoScrollInterval.value = setInterval(() => {
    nextProject()
  }, 8000)
}

const stopAutoScroll = () => {
  if (autoScrollInterval.value) {
    clearInterval(autoScrollInterval.value)
  }
}

onMounted(() => {
  if (process.client) {
    initThreeJS()
    animate()
    window.addEventListener('resize', handleResize)
    
    gsap.registerPlugin(ScrollTrigger)
    
    // Animate sections on scroll
    gsap.utils.toArray('.project-card, .certification-card, .publication-card, .timeline-item, .technology-card').forEach(card => {
      gsap.from(card, {
        scrollTrigger: {
          trigger: card,
          start: 'top bottom-=100',
          toggleActions: 'play none none reverse'
        },
        y: 50,
        opacity: 0,
        duration: 1,
        ease: 'power3.out'
      })
    })
    startAutoScroll()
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
    stopAutoScroll()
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

/* Section Styles */
.skills-section,
.projects-section,
.certifications-section,
.research-section,
.education-section,
.technologies-section,
.cta-section {
  position: relative;
  overflow: hidden;
}

/* Card Hover Effects */
.skill-card,
.project-card,
.certification-card,
.publication-card,
.technology-card {
  transition: all 0.3s ease;
}

.skill-card:hover,
.project-card:hover,
.certification-card:hover,
.publication-card:hover,
.technology-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 255, 178, 0.1);
}

/* Timeline Styles */
.timeline-item {
  position: relative;
  transition: all 0.3s ease;
}

.timeline-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 255, 178, 0.1);
}

/* Responsive Adjustments */
@media (max-width: 768px) {
  .timeline-item {
    width: 100%;
    margin-left: 0 !important;
    margin-right: 0 !important;
  }
  
  .timeline-item::before {
    left: 0 !important;
    transform: translateX(-50%) !important;
  }
}

/* Animation Classes */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Technology Card Styles */
.technology-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 140px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.technology-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 255, 178, 0.1);
}

.technology-card img {
  max-width: 100%;
  height: auto;
  transition: transform 0.3s ease;
}

.technology-card:hover img {
  transform: scale(1.1);
}

/* Responsive adjustments for technology grid */
@media (max-width: 640px) {
  .technology-card {
    min-height: 120px;
  }
  
  .technology-card img {
    width: 2rem;
    height: 2rem;
  }
}

@media (min-width: 641px) and (max-width: 1024px) {
  .technology-card {
    min-height: 130px;
  }
  
  .technology-card img {
    width: 2.5rem;
    height: 2.5rem;
  }
}

@media (min-width: 1025px) {
  .technology-card {
    min-height: 140px;
  }
  
  .technology-card img {
    width: 2.75rem;
    height: 2.75rem;
  }
}
</style> 