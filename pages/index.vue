<template>
  <div class="home-page">
    <!-- Hero Section -->
    <HeroSection id="home" />
    
    <!-- Approach Section -->
    <ApproachSection id="approach" />
    <ProjectsSection id="services" />
    <ClientsSection id="expertise" />
    <StyleSection />
    <MarqueeTextSection />
    <Footer />
  </div>
</template>

<script setup>
import HeroSection from '~/components/HeroSection.vue'
import ApproachSection from '~/components/ApproachSection.vue'
import ProjectsSection from '~/components/ExpertiseSection.vue'
import ClientsSection from '~/components/ClientsSection.vue'
import StyleSection from '~/components/StyleSection.vue'
import Footer from '~/components/Footer.vue'
import MarqueeTextSection from '~/components/MarqueeTextSection.vue'
</script>

<style scoped>
.home-page {
  background-color: black;
}
</style>