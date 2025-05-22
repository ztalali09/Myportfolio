<template>
  <footer class="footer-reveal">
    <div class="footer-content">
      <div class="footer-main w-full max-w-6xl mx-auto px-6 py-8 flex flex-col md:flex-row md:items-start md:justify-between gap-8">
        <!-- Colonne 1 : Quick Links -->
        <nav class="flex-1 min-w-[180px] flex flex-col gap-2">
          <h3 class="text-lg font-bold text-[#4efeaf] mb-2">Quick Links</h3>
          <div class="flex flex-col gap-2 text-white/80 text-base font-medium">
            <NuxtLink to="/" class="footer-link">Home</NuxtLink>
            <NuxtLink to="/our-approach" class="footer-link">Our Approach</NuxtLink>
            <NuxtLink to="/services" class="footer-link">Services</NuxtLink>
            <NuxtLink to="/our-expertise" class="footer-link">Our Expertise</NuxtLink>
            <NuxtLink to="/contact" class="footer-link">Contact</NuxtLink>
          </div>
        </nav>

        <!-- Colonne 2 : Contact & Infos -->
        <div class="flex-1 min-w-[220px] flex flex-col gap-2">
          <h3 class="text-lg font-bold text-[#4efeaf] mb-2">Contact & Infos</h3>
          <div class="flex flex-col gap-2 text-white/80 text-base">
            <div class="flex items-center gap-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg>
              <span>Belfort, France</span>
            </div>
            <div class="flex items-center gap-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
              <span>{{ time }} (Paris)</span>
            </div>
            <div class="flex items-center gap-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#4efeaf" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
              <a href="mailto:zakaria@ztalali.com" class="hover:text-[#4efeaf] transition-colors">zakaria@ztalali.com</a>
            </div>
          </div>
        </div>

        <!-- Colonne 3 : Branding + Socials -->
        <div class="flex-1 min-w-[180px] flex flex-col items-start">
          <h3 class="text-lg font-bold text-[#4efeaf] mb-2">Zakaria T.</h3>
          <div class="text-white/60 text-base mb-4">Portfolio</div>
          <div class="flex gap-3 mt-1">
            <MagneticButton>
              <a href="https://linkedin.com/in/your-profile" target="_blank" aria-label="LinkedIn" class="footer-social group">
                <div class="footer-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect width="4" height="12" x="2" y="9"/><circle cx="4" cy="4" r="2"/></svg>
                </div>
              </a>
            </MagneticButton>
            <MagneticButton>
              <a href="https://github.com/your-profile" target="_blank" aria-label="GitHub" class="footer-social group">
                <div class="footer-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/><path d="M9 18c-4.51 2-5-2-7-2"/></svg>
                </div>
              </a>
            </MagneticButton>
            <MagneticButton>
              <a href="https://fiverr.com/your-profile" target="_blank" aria-label="Fiverr" class="footer-social group">
                <div class="footer-icon overflow-hidden">
                  <img src="/fiverr-app-icon-freelancing-market-is-perfect-for-use-in-any-mobile-app-related-project-modern-design-with-the-iconic-fiver-logo-in-a-clean-use-it-on-your-website-free-vector-removebg-preview.png" alt="Fiverr" class="w-7 h-7 object-contain filter grayscale brightness-60" />
                </div>
              </a>
            </MagneticButton>
            <MagneticButton>
              <a href="https://upwork.com/your-profile" target="_blank" aria-label="Upwork" class="footer-social group">
                <div class="footer-icon overflow-hidden">
                  <img src="/upwork-round-black-logo-icon-735811696609922hnwnyggn9o-removebg-preview.png" alt="Upwork" class="w-7 h-7 object-contain filter grayscale brightness-60" />
                </div>
              </a>
            </MagneticButton>
          </div>
        </div>
      </div>
      <div class="footer-bottom w-full max-w-6xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-2 text-xs text-white/50 mt-4 pt-4 border-t border-white/10">
        <div class="flex gap-4 mb-2 md:mb-0">
          <NuxtLink to="/legal" class="hover:text-[#4efeaf] transition-colors">Legal Notice</NuxtLink>
        </div>
        <span>© {{ new Date().getFullYear() }} Zakaria T. — All rights reserved.</span>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import MagneticButton from '~/components/MagneticButton.vue'

function getParisTime() {
  const now = new Date()
  return now.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit', second: '2-digit', timeZone: 'Europe/Paris' })
}
const time = ref(getParisTime())
let interval
onMounted(() => {
  interval = setInterval(() => {
    time.value = getParisTime()
  }, 1000)
})
onUnmounted(() => {
  clearInterval(interval)
})
</script>

<style scoped>
.footer-reveal {
  position: relative;
  height: 260px;
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
  z-index: 50;
}
.footer-content {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100vw;
  height: 260px;
  background: #1b4d3e; /* vert sombre mais lumineux */
  border-top: 2px solid #4efeaf;
  box-shadow: 0 -8px 32px 0 #4efeaf22;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}
.footer-main {
  width: 100%;
}
.footer-link {
  transition: color 0.2s;
}
.footer-link:hover {
  color: #4efeaf;
}
.footer-icon {
  width: 44px;
  height: 44px;
  background: #4efeaf;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}
.footer-social:hover .footer-icon {
  background: #222;
}
.footer-social:hover svg {
  stroke: #4efeaf;
}
.footer-social:hover img {
  filter: grayscale(0) brightness(1.2) invert(1) sepia(1) hue-rotate(90deg) saturate(4);
}
.footer-bottom {
  width: 100%;
}
@media (max-width: 900px) {
  .footer-reveal, .footer-content {
    height: 320px;
  }
  .footer-main {
    flex-direction: column;
    gap: 24px;
    align-items: flex-start;
  }
}
@media (max-width: 640px) {
  .footer-reveal, .footer-content {
    height: 340px;
  }
  .footer-main {
    flex-direction: column;
    gap: 18px;
    align-items: flex-start;
  }
}
</style> 