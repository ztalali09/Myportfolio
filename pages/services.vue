<template>
  <div class="services-page">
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
              <span class="block animate-fadeInUp">Services</span>
            </h1>
          </div>
          
          <!-- Subheading -->
          <div class="mb-8 sm:mb-10 md:mb-12">
            <p class="text-base sm:text-lg md:text-xl lg:text-2xl text-[#00FFB2]/80 max-w-2xl mx-auto px-4">
              Discover our comprehensive range of digital services designed to elevate your online presence and drive business growth.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Grid Section -->
    <section class="services-grid-section relative w-full py-24 bg-[#0A0A0A] -mt-8 rounded-t-[2.5rem]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                01/ <span class="ml-2">Our Services</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Développement Web -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">Web Development</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Custom website development, high-performance and tailored to your specific needs.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Responsive Design
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    SEO Optimization
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    CMS Integration
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  Learn More
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>

            <!-- E-commerce -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">E-commerce</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Développement de boutiques en ligne performantes et sécurisées pour votre business.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Paiement Sécurisé
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Gestion des Stocks
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Multi-paiements
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  En savoir plus
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>

            <!-- Sites Vitrines -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">Sites Vitrines</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Présentation professionnelle de votre activité avec un design moderne et impactant.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Design Sur Mesure
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Animations Modernes
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Formulaire de Contact
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  En savoir plus
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>

            <!-- Applications Web -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">Applications Web</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Création d'applications web progressives (PWA) pour une expérience mobile optimale.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Installation Mobile
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Mode Hors-ligne
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Notifications Push
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  En savoir plus
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>

            <!-- Refonte de Site -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">Refonte de Site</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Modernisation complète de votre site web pour améliorer ses performances et son design.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Audit Complet
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Design Moderne
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Optimisation SEO
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  En savoir plus
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>

            <!-- Maintenance & Support -->
            <div class="service-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <!-- Icon -->
                <div class="mb-6 transition-colors duration-500">
                  <svg class="w-16 h-16 text-[#00FFB2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/>
                  </svg>
                </div>
                <!-- Title -->
                <h4 class="text-2xl font-bold text-white mb-4 group-hover:text-[#00FFB2] transition-colors duration-500">Maintenance & Support</h4>
                <!-- Description -->
                <p class="text-white/70 text-base mb-6">
                  Services continus de maintenance et support technique pour votre site web.
                </p>
                <!-- Features List -->
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Mises à jour régulières
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Support 24/7
                  </li>
                  <li class="flex items-center text-white/80">
                    <span class="w-2 h-2 bg-[#00FFB2] rounded-full mr-3"></span>
                    Sauvegardes automatiques
                  </li>
                </ul>
                <!-- CTA Button -->
                <NuxtLink 
                  to="/contact"
                  class="inline-flex items-center text-[#00FFB2] hover:text-white group-hover:bg-[#00FFB2] px-6 py-2 rounded-full border border-[#00FFB2] transition-all duration-500"
                >
                  En savoir plus
                  <svg class="w-4 h-4 ml-2 transform group-hover:translate-x-1 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                </NuxtLink>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Complémentaires Section -->
    <section class="complementary-services-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                02/ <span class="ml-2">Additional Services</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <!-- SEO -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">SEO</h4>
                <p class="text-white/70 text-sm">Search engine optimization and visibility improvement.</p>
              </div>
            </div>

            <!-- UI/UX Design -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">UI/UX Design</h4>
                <p class="text-white/70 text-sm">Creation of intuitive interfaces and optimal user experiences.</p>
              </div>
            </div>

            <!-- Hébergement Web -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">Web Hosting</h4>
                <p class="text-white/70 text-sm">High-performance and secure hosting solutions for your website.</p>
              </div>
            </div>

            <!-- Intégration API -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">API Integration</h4>
                <p class="text-white/70 text-sm">Connection and synchronization with your existing services and tools.</p>
              </div>
            </div>

            <!-- Formations -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">Training</h4>
                <p class="text-white/70 text-sm">Complete training on using your website and tools.</p>
              </div>
            </div>

            <!-- Audit de Performance -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">Performance Audit</h4>
                <p class="text-white/70 text-sm">Analysis and optimization of your website's performance.</p>
              </div>
            </div>

            <!-- Sécurité Web -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">Web Security</h4>
                <p class="text-white/70 text-sm">Advanced protection against threats and vulnerabilities.</p>
              </div>
            </div>

            <!-- Stratégie Digitale -->
            <div class="service-card group relative p-6 border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/>
                </svg>
                <h4 class="text-xl font-bold text-white mb-2 group-hover:text-[#00FFB2] transition-colors duration-500">Digital Strategy</h4>
                <p class="text-white/70 text-sm">Planning and implementation of your online presence.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Processus de Travail Section -->
    <section class="work-process-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                03/ <span class="ml-2">Work Process</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- Timeline -->
          <div class="relative">
            <!-- Timeline Line -->
            <div class="absolute left-1/2 transform -translate-x-1/2 h-full w-0.5 bg-[#00FFB2]/20"></div>

            <!-- Timeline Items -->
            <div class="space-y-24">
              <!-- Consultation & Analyse -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2 pr-12 text-right">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">1</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4 ml-auto" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Consultation & Analysis</h4>
                    <p class="text-white/70">In-depth analysis of your needs and objectives to define the best strategy.</p>
                  </div>
                </div>
                <div class="w-1/2"></div>
              </div>

              <!-- Proposition & Devis -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2"></div>
                <div class="w-1/2 pl-12">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">2</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Proposal & Quote</h4>
                    <p class="text-white/70">Development of a detailed proposal and transparent quote.</p>
                  </div>
                </div>
              </div>

              <!-- Conception & Maquettes -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2 pr-12 text-right">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">3</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4 ml-auto" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Design & Mockups</h4>
                    <p class="text-white/70">Creation of mockups and prototypes to visualize the final design.</p>
                  </div>
                </div>
                <div class="w-1/2"></div>
              </div>

              <!-- Développement -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2"></div>
                <div class="w-1/2 pl-12">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">4</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Development</h4>
                    <p class="text-white/70">Programming and integration of features according to specifications.</p>
                  </div>
                </div>
              </div>

              <!-- Tests & Ajustements -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2 pr-12 text-right">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">5</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4 ml-auto" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Testing & Adjustments</h4>
                    <p class="text-white/70">Thorough testing and optimizations to ensure quality.</p>
                  </div>
                </div>
                <div class="w-1/2"></div>
              </div>

              <!-- Déploiement -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2"></div>
                <div class="w-1/2 pl-12">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">6</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M5 12h14M12 5l7 7-7 7"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Deployment</h4>
                    <p class="text-white/70">Website launch and final configuration.</p>
                  </div>
                </div>
              </div>

              <!-- Formation & Support -->
              <div class="timeline-item relative flex items-center">
                <div class="w-1/2 pr-12 text-right">
                  <div class="timeline-content">
                    <div class="step-number absolute left-1/2 transform -translate-x-1/2 w-12 h-12 rounded-full bg-[#00FFB2] flex items-center justify-center text-black font-bold">7</div>
                    <svg class="w-12 h-12 text-[#00FFB2] mb-4 ml-auto" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-white mb-2">Training & Support</h4>
                    <p class="text-white/70">Training on usage and continuous support for your website.</p>
                  </div>
                </div>
                <div class="w-1/2"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Forfaits & Tarifs Section -->
    <section class="pricing-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                04/ <span class="ml-2">Our Solutions</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- Pricing Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Forfait Essentiel -->
            <div class="pricing-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <h4 class="text-2xl font-bold text-white mb-2">Essential</h4>
                <p class="text-white/70 mb-6">For small businesses</p>
                <div class="price mb-6">
                  <span class="text-xl font-medium text-[#00FFB2]">Custom quote</span>
                  <p class="text-white/60 text-sm mt-2">Rates adapted to your needs</p>
                </div>
                <ul class="space-y-4 mb-8">
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Responsive showcase website
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Modern design
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Contact form
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Basic SEO optimization
                  </li>
                </ul>
                <NuxtLink 
                  to="/contact"
                  class="block w-full text-center py-3 px-6 rounded-full border border-[#00FFB2] text-[#00FFB2] hover:bg-[#00FFB2] hover:text-black transition-all duration-500"
                >
                  Get a custom quote
                </NuxtLink>
              </div>
            </div>

            <!-- Forfait Business (Recommandé) -->
            <div class="pricing-card group relative p-8 border-2 border-[#00FFB2] rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500 transform scale-105">
              <div class="absolute top-4 right-4">
                <span class="px-4 py-1 bg-[#00FFB2] text-black text-sm font-bold rounded-full">Recommandé</span>
              </div>
              <div class="relative z-10">
                <h4 class="text-2xl font-bold text-white mb-2">Business</h4>
                <p class="text-white/70 mb-6">For growing businesses</p>
                <div class="price mb-6">
                  <span class="text-xl font-medium text-[#00FFB2]">Custom quote</span>
                  <p class="text-white/60 text-sm mt-2">Rates adapted to your needs</p>
                </div>
                <ul class="space-y-4 mb-8">
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Premium showcase website
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Custom design
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Advanced animations
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Complete SEO
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    6 months support
                  </li>
                </ul>
                <NuxtLink 
                  to="/contact"
                  class="block w-full text-center py-3 px-6 rounded-full bg-[#00FFB2] text-black hover:bg-[#00FFB2]/90 transition-all duration-500"
                >
                  Get a custom quote
                </NuxtLink>
              </div>
            </div>

            <!-- Forfait E-commerce -->
            <div class="pricing-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <h4 class="text-2xl font-bold text-white mb-2">E-commerce</h4>
                <p class="text-white/70 mb-6">For online stores</p>
                <div class="price mb-6">
                  <span class="text-xl font-medium text-[#00FFB2]">Custom quote</span>
                  <p class="text-white/60 text-sm mt-2">Rates adapted to your needs</p>
                </div>
                <ul class="space-y-4 mb-8">
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Complete online store
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Secure payment
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Stock management
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    Multiple payment methods
                  </li>
                  <li class="flex items-center text-white/80">
                    <svg class="w-5 h-5 text-[#00FFB2] mr-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 13l4 4L19 7"/>
                    </svg>
                    12 months support
                  </li>
                </ul>
                <NuxtLink 
                  to="/contact"
                  class="block w-full text-center py-3 px-6 rounded-full border border-[#00FFB2] text-[#00FFB2] hover:bg-[#00FFB2] hover:text-black transition-all duration-500"
                >
                  Get a custom quote
                </NuxtLink>
              </div>
            </div>
          </div>

          <!-- Note sur les tarifs -->
          <div class="mt-12 text-center">
            <p class="text-white/70 text-lg max-w-3xl mx-auto">
              Each project is unique and deserves a tailored approach. Contact us to discuss your needs 
              and get a quote adapted to your situation. We carefully review each request to propose 
              the solution best suited to your objectives.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Témoignages Clients Section -->
    <section class="testimonials-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-7xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                05/ <span class="ml-2">Client Testimonials</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- Testimonials Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Témoignage 1 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    JD
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Jean Dupont</h4>
                    <p class="text-white/70">Directeur Marketing, TechCorp</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "A complete website redesign that transformed our online presence. The result exceeds our expectations in terms of design and performance."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">Website Redesign</p>
              </div>
            </div>

            <!-- Témoignage 2 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    ML
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Marie Laurent</h4>
                    <p class="text-white/70">Fondatrice, FashionBrand</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "Our online store has seen a 150% increase in sales after implementation. The interface is intuitive and the support is exceptional."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">E-commerce Creation</p>
              </div>
            </div>

            <!-- Témoignage 3 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    PL
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Pierre Lambert</h4>
                    <p class="text-white/70">CEO, StartupTech</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "The web application developed has revolutionized our work process. Performance, design, and functionality are all there."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">Web Application</p>
              </div>
            </div>

            <!-- Témoignage 4 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    SM
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Sophie Martin</h4>
                    <p class="text-white/70">Directrice Artistique, DesignStudio</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "The design of our showcase website is exactly what we were looking for. Creative, modern, and perfectly aligned with our image."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">Showcase Website</p>
              </div>
            </div>

            <!-- Témoignage 5 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    AL
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Alexandre Leroy</h4>
                    <p class="text-white/70">Gérant, RestaurantGourmet</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "The online booking system has significantly improved our management. Simple, effective, and perfectly integrated."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">Web Application</p>
              </div>
            </div>

            <!-- Témoignage 6 -->
            <div class="testimonial-card group relative p-8 border border-white/10 rounded-2xl overflow-hidden bg-black/20 backdrop-blur-sm hover:bg-[#00FFB2]/5 transition-all duration-500">
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <div class="w-16 h-16 rounded-full bg-[#00FFB2]/10 flex items-center justify-center text-[#00FFB2] text-2xl font-bold mr-4">
                    CL
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-white">Camille Leclerc</h4>
                    <p class="text-white/70">Fondatrice, EcoShop</p>
                  </div>
                </div>
                <div class="flex mb-4">
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                  <svg class="w-5 h-5 text-[#00FFB2]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
                <blockquote class="text-white/80 mb-4">
                  "Our online store was created with special attention to our ecological values. The result perfectly aligns with our vision."
                </blockquote>
                <p class="text-[#00FFB2] text-sm">E-commerce</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq-section relative w-full py-24 bg-[#0A0A0A]">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                06/ <span class="ml-2">Frequently Asked Questions</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- FAQ Accordion -->
          <div class="space-y-4">
            <!-- Question 1 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(0)"
              >
                <span class="text-lg font-medium text-white">What are the development timelines?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 0 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 0, 'max-h-96 pb-4': activeFaq === 0 }"
              >
                <p class="text-white/70">
                  Timelines vary depending on project complexity. A simple showcase website typically takes 2-3 weeks, 
                  while a complete e-commerce site may require 2-3 months. We establish a detailed schedule at the start 
                  of the project and keep you informed of progress.
                </p>
              </div>
            </div>

            <!-- Question 2 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(1)"
              >
                <span class="text-lg font-medium text-white">How are rates calculated?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 1 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 1, 'max-h-96 pb-4': activeFaq === 1 }"
              >
                <p class="text-white/70">
                  Our rates are based on project complexity, required features, and estimated development time. 
                  We offer packages adapted to different budgets, with the possibility to customize services 
                  according to your specific needs.
                </p>
              </div>
            </div>

            <!-- Question 3 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(2)"
              >
                <span class="text-lg font-medium text-white">What maintenance services do you offer?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 2 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 2, 'max-h-96 pb-4': activeFaq === 2 }"
              >
                <p class="text-white/70">
                  We offer different levels of maintenance: regular updates, automatic backups, 
                  security monitoring, technical support, and performance optimization. These services can be 
                  included in a monthly or annual maintenance contract.
                </p>
              </div>
            </div>

            <!-- Question 4 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(3)"
              >
                <span class="text-lg font-medium text-white">How does the creation process work?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 3 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 3, 'max-h-96 pb-4': activeFaq === 3 }"
              >
                <p class="text-white/70">
                  Our process includes several steps: initial consultation, needs analysis, detailed proposal, 
                  mockup design, development, testing, and deployment. You are involved at each stage to 
                  ensure a result that meets your expectations.
                </p>
              </div>
            </div>

            <!-- Question 5 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(4)"
              >
                <span class="text-lg font-medium text-white">Can I update the content myself?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 4 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 4, 'max-h-96 pb-4': activeFaq === 4 }"
              >
                <p class="text-white/70">
                  Yes, we integrate an intuitive content management system (CMS) that allows you to easily modify 
                  texts, images, and other elements of your website. We train you in its use and remain 
                  available for any assistance.
                </p>
              </div>
            </div>

            <!-- Question 6 -->
            <div class="faq-item border border-white/10 rounded-xl overflow-hidden bg-black/20 backdrop-blur-sm">
              <button 
                class="w-full px-6 py-4 text-left flex items-center justify-between focus:outline-none"
                @click="toggleFaq(5)"
              >
                <span class="text-lg font-medium text-white">What SEO services do you offer?</span>
                <svg 
                  class="w-6 h-6 text-[#00FFB2] transform transition-transform duration-300"
                  :class="{ 'rotate-180': activeFaq === 5 }"
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M19 9l-7 7-7-7"/>
                </svg>
              </button>
              <div 
                class="px-6 overflow-hidden transition-all duration-300"
                :class="{ 'max-h-0': activeFaq !== 5, 'max-h-96 pb-4': activeFaq === 5 }"
              >
                <p class="text-white/70">
                  We offer complete SEO optimization including technical audit, keyword research, 
                  content optimization, site structure, loading speed, and performance monitoring. 
                  Regular reports allow you to track your SEO progress.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section Appel à l'Action -->
    <section class="cta-section relative w-full py-32 bg-gradient-to-b from-[#0A0A0A] to-black">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto text-center">
          <!-- Section Header -->
          <div class="section-header mb-16">
            <div class="border-section">
              <h3 class="text-base md:text-lg font-light text-[#00FFB2] tracking-wider">
                07/ <span class="ml-2">Let's Take Action</span>
              </h3>
              <div class="border-bottom mt-4"></div>
            </div>
          </div>

          <!-- CTA Content -->
          <div class="space-y-8">
            <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white leading-tight">
              Ready to Bring Your Project to Life?
            </h2>
            <p class="text-xl text-white/80 max-w-2xl mx-auto">
              Contact us now to discuss your project and get a custom quote.
            </p>
            
            <!-- CTA Button -->
            <div class="mt-12">
              <NuxtLink 
                to="/contact"
                class="inline-flex items-center px-12 py-5 bg-[#00FFB2] text-black text-lg font-medium rounded-full hover:bg-[#00FFB2]/90 transition-all duration-300 transform hover:scale-105 shadow-lg hover:shadow-[#00FFB2]/20"
              >
                Contact Us
                <svg 
                  class="w-6 h-6 ml-3 transform group-hover:translate-x-1 transition-transform" 
                  viewBox="0 0 24 24" 
                  fill="none" 
                  stroke="currentColor" 
                  stroke-width="2"
                >
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>

      <!-- Background Pattern -->
      <div class="absolute inset-0 bg-[url('/grid.svg')] bg-repeat opacity-5"></div>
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

onMounted(() => {
  if (process.client) {
    initThreeJS()
    animate()
    window.addEventListener('resize', handleResize)
    
    gsap.registerPlugin(ScrollTrigger)
    
    // Animate service cards on scroll
    gsap.utils.toArray('.service-card').forEach(card => {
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

// FAQ State
const activeFaq = ref(null)

const toggleFaq = (index) => {
  activeFaq.value = activeFaq.value === index ? null : index
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const handleSubmit = async () => {
  try {
    // Ici, vous pouvez ajouter la logique d'envoi du formulaire
    console.log('Form submitted:', form.value)
    // Réinitialiser le formulaire après l'envoi
    form.value = {
      name: '',
      email: '',
      subject: '',
      message: ''
    }
    // Afficher un message de succès
    alert('Message envoyé avec succès !')
  } catch (error) {
    console.error('Error submitting form:', error)
    alert('Une erreur est survenue. Veuillez réessayer.')
  }
}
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

.border-section {
  position: relative;
}

.border-bottom {
  width: 100%;
  height: 1px;
  background-color: rgba(255, 255, 255, 0.2);
}

.service-card {
  background-color: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(10px);
  transition: all 0.5s ease;
  position: relative;
  overflow: hidden;
}

.service-card:hover {
  border-color: transparent;
  transform: translateY(-5px);
}

.service-card:hover .grid-pattern {
  opacity: 0.5;
}

.grid-pattern {
  background-image: 
    linear-gradient(rgba(255, 255, 255, 0.15) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.15) 1px, transparent 1px);
  background-size: 20px 20px;
  background-position: center center;
  transition: opacity 0.5s ease;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-15px);
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
}

@keyframes rotate {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.laptop-animation {
  animation: float 2s ease-in-out infinite;
}

.shop-animation {
  animation: pulse 2s ease-in-out infinite;
}

.design-animation {
  animation: rotate 8s linear infinite;
}

.marketing-animation {
  animation: float 3s ease-in-out infinite;
}

@media (max-width: 640px) {
  .services-grid-section {
    border-radius: 1.5rem 1.5rem 0 0;
  }
}

/* Styles pour la timeline */
.timeline-item {
  position: relative;
}

.timeline-content {
  position: relative;
  padding: 2rem;
  background: rgba(0, 0, 0, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 1rem;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.timeline-content:hover {
  transform: translateY(-5px);
  border-color: rgba(0, 255, 178, 0.3);
  background: rgba(0, 255, 178, 0.05);
}

.step-number {
  z-index: 1;
  box-shadow: 0 0 0 4px rgba(0, 255, 178, 0.2);
}

@media (max-width: 768px) {
  .timeline-item {
    flex-direction: column;
  }
  
  .timeline-item > div {
    width: 100% !important;
    padding: 0 !important;
    text-align: left !important;
  }
  
  .timeline-content {
    margin-left: 3rem;
  }
  
  .timeline-content svg {
    margin-left: 0 !important;
  }
  
  .step-number {
    left: 0 !important;
    transform: translateX(-50%) !important;
  }
}

/* Styles pour les cartes de prix */
.pricing-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.pricing-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 255, 178, 0.1);
}

@media (max-width: 768px) {
  .pricing-card {
    transform: none !important;
  }
}

/* Styles pour les cartes de témoignages */
.testimonial-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.testimonial-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 255, 178, 0.1);
}

@media (max-width: 768px) {
  .testimonial-card {
    transform: none !important;
  }
}

/* Styles pour l'accordéon FAQ */
.faq-item {
  transition: all 0.3s ease;
}

.faq-item:hover {
  border-color: rgba(0, 255, 178, 0.3);
  background: rgba(0, 255, 178, 0.05);
}

.faq-item button {
  transition: background-color 0.3s ease;
}

.faq-item button:hover {
  background-color: rgba(0, 255, 178, 0.05);
}

/* Styles pour le formulaire de contact */
.contact-form input:focus,
.contact-form textarea:focus {
  box-shadow: 0 0 0 2px rgba(0, 255, 178, 0.2);
}

.contact-info a:hover {
  text-decoration: underline;
}

/* Styles pour la section CTA */
.cta-section {
  position: relative;
  overflow: hidden;
}

.cta-section::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(0, 255, 178, 0.1) 0%, transparent 70%);
  pointer-events: none;
}

.cta-section .border-bottom {
  background: linear-gradient(90deg, transparent, rgba(0, 255, 178, 0.3), transparent);
}

@media (max-width: 640px) {
  .cta-section {
    padding-top: 4rem;
    padding-bottom: 4rem;
  }
  
  .cta-section h2 {
    font-size: 2.5rem;
  }
}
</style> 