<template>
  <footer class="footer-reveal">
    <div class="footer-content">
      <div class="footer-main flex flex-col md:flex-row items-center justify-between w-full max-w-5xl mx-auto px-6 py-6 gap-4">
        <div class="text-center md:text-left">
          <p class="text-base md:text-lg font-medium text-white/80">© {{ new Date().getFullYear() }} Zakaria T. — All rights reserved.</p>
        </div>
        <div class="flex gap-4 justify-center md:justify-end">
          <a href="https://linkedin.com/in/your-profile" target="_blank" aria-label="LinkedIn" class="footer-social group">
            <div class="footer-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect width="4" height="12" x="2" y="9"/><circle cx="4" cy="4" r="2"/></svg>
            </div>
          </a>
          <a href="https://github.com/your-profile" target="_blank" aria-label="GitHub" class="footer-social group">
            <div class="footer-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#222" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/><path d="M9 18c-4.51 2-5-2-7-2"/></svg>
            </div>
          </a>
          <a href="https://fiverr.com/your-profile" target="_blank" aria-label="Fiverr" class="footer-social group">
            <div class="footer-icon overflow-hidden">
              <img src="/fiverr-app-icon-freelancing-market-is-perfect-for-use-in-any-mobile-app-related-project-modern-design-with-the-iconic-fiver-logo-in-a-clean-use-it-on-your-website-free-vector-removebg-preview.png" alt="Fiverr" class="w-7 h-7 object-contain filter grayscale brightness-60" />
            </div>
          </a>
          <a href="https://upwork.com/your-profile" target="_blank" aria-label="Upwork" class="footer-social group">
            <div class="footer-icon overflow-hidden">
              <img src="/upwork-round-black-logo-icon-735811696609922hnwnyggn9o-removebg-preview.png" alt="Upwork" class="w-7 h-7 object-contain filter grayscale brightness-60" />
            </div>
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
// Pas de JS nécessaire ici
</script>

<style scoped>
.footer-reveal {
  position: relative;
  height: 140px;
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
  z-index: 50;
}
.footer-content {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100vw;
  height: 140px;
  background: #101010;
  border-top: 2px solid #4efeaf;
  box-shadow: 0 -8px 32px 0 #4efeaf22;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}
.footer-main {
  width: 100%;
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
@media (max-width: 640px) {
  .footer-reveal, .footer-content {
    height: 100px;
  }
  .footer-icon {
    width: 36px;
    height: 36px;
  }
}
</style> 