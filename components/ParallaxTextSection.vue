<template>
  <section class="parallax-text-section w-full bg-[#0A0A0A] py-12 overflow-hidden">
    <div class="parallax-track-container">
      <!-- Première rangée -->
      <div class="parallax-track parallax-track-1">
        <div class="parallax-slide">
          <span class="parallax-text">Front End Developer</span>
          <span class="parallax-logo">
            <img src="/logo-talali.png" alt="Logo Talali" />
          </span>
          <span class="parallax-text">Creative Coder</span>
          <span class="parallax-logo">
            <img src="/logo-talali.png" alt="Logo Talali" />
          </span>
        </div>
      </div>
      <!-- Deuxième rangée -->
      <div class="parallax-track parallax-track-2">
        <div class="parallax-slide">
          <span class="parallax-text">UI/UX Designer</span>
          <span class="parallax-logo">
            <img src="/logo-talali.png" alt="Logo Talali" />
          </span>
          <span class="parallax-text">Web Animation</span>
          <span class="parallax-logo">
            <img src="/logo-talali.png" alt="Logo Talali" />
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const scrollY = ref(window.scrollY)
const track1 = ref(null)
const track2 = ref(null)

function handleScroll() {
  scrollY.value = window.scrollY
  // Parallax effect: translateX based on scroll position
  if (track1.value) {
    track1.value.style.transform = `translateX(${scrollY.value * 0.25}px)`
  }
  if (track2.value) {
    track2.value.style.transform = `translateX(${-scrollY.value * 0.25}px)`
  }
}

onMounted(() => {
  track1.value = document.querySelector('.parallax-track-1 .parallax-slide')
  track2.value = document.querySelector('.parallax-track-2 .parallax-slide')
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.parallax-text-section {
  background: #0A0A0A;
  padding: 0 0 0 0;
  overflow: hidden;
}
.parallax-track-container {
  width: 100vw;
  max-width: 100vw;
  overflow: hidden;
}
.parallax-track {
  width: 100vw;
  overflow: visible;
  white-space: nowrap;
  margin-bottom: 2vw;
}
.parallax-slide {
  display: inline-flex;
  align-items: center;
  gap: 3vw;
  white-space: nowrap;
  font-family: 'HK Grotesk', sans-serif;
}
.parallax-text {
  font-size: 7vw;
  color: #4efeaf;
  font-weight: 700;
  letter-spacing: 0.02em;
  white-space: nowrap;
  text-shadow: 0 2px 16px #0a0a0a;
}
.parallax-logo img {
  height: 6vw;
  width: auto;
  border-radius: 1vw;
  box-shadow: 0 2px 16px #0a0a0a;
  background: #101010;
  padding: 0.5vw;
}
@media (max-width: 600px) {
  .parallax-text {
    font-size: 2.2rem;
  }
  .parallax-logo img {
    height: 2rem;
  }
}
</style> 