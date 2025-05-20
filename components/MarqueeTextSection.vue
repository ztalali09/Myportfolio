<template>
  <section class="marquee-section w-full bg-[#0A0A0A] py-8 overflow-hidden">
    <div class="marquee-row marquee-row-1">
      <div class="marquee-track">
        <span class="marquee-text">Front End Developer</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">Creative Coder</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">UI/UX Designer</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">Web Animation</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">Front End Developer</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">Creative Coder</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">UI/UX Designer</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
        <span class="marquee-text">Web Animation</span>
        <span class="marquee-logo"><img src="/logo-talali.png" alt="Logo Talali" /></span>
      </div>
    </div>
  </section>
</template>

<script setup>
// Pas de JS nécessaire, tout est en CSS
</script>

<style scoped>
.marquee-section {
  background: #0A0A0A;
  overflow: hidden;
  padding: 0;
}
.marquee-row {
  width: 100vw;
  overflow: hidden;
  white-space: nowrap;
  margin-bottom: 2vw;
  position: relative;
}
.marquee-track {
  display: inline-flex;
  align-items: center;
  gap: 4vw;
  white-space: nowrap;
  font-family: 'HK Grotesk', sans-serif;
  animation: marquee-left 18s linear infinite;
}
.marquee-text {
  font-size: 7vw;
  color: #4efeaf;
  font-weight: 700;
  letter-spacing: 0.02em;
  white-space: nowrap;
  text-shadow: 0 2px 16px #0a0a0a;
}
.marquee-logo img {
  height: 3.2rem;
  min-width: 3.2rem;
  min-height: 3.2rem;
  width: auto;
  border-radius: 0.7rem;
  box-shadow: 0 2px 16px #0a0a0a;
  background: #101010;
  padding: 0.4rem;
  display: inline-block;
  vertical-align: middle;
}
@keyframes marquee-left {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
@media (max-width: 600px) {
  .marquee-text {
    font-size: 2.2rem;
  }
  .marquee-logo img {
    height: 2rem;
    min-width: 2rem;
    min-height: 2rem;
    padding: 0.2rem;
  }
}
</style> 