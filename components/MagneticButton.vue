<template>
  <div
    ref="magnetic"
    class="magnetic-btn"
    @mousemove="onMouseMove"
    @mouseleave="onMouseLeave"
  >
    <slot />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import gsap from 'gsap'

const magnetic = ref(null)

function onMouseMove(e) {
  const btn = magnetic.value
  const rect = btn.getBoundingClientRect()
  const x = e.clientX - (rect.left + rect.width / 2)
  const y = e.clientY - (rect.top + rect.height / 2)
  gsap.to(btn, { x, y, duration: 0.5, ease: 'elastic.out(1, 0.3)' })
}

function onMouseLeave() {
  const btn = magnetic.value
  gsap.to(btn, { x: 0, y: 0, duration: 0.7, ease: 'elastic.out(1, 0.3)' })
}
</script>

<style scoped>
.magnetic-btn {
  display: inline-block;
  will-change: transform;
}
</style> 