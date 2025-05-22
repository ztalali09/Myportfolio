<template>
  <div>
    <div class="navigation-logo">
      <NuxtLink to="/">
        <img src="/logo-talali.png" alt="Logo Talali" class="logo-img" />
      </NuxtLink>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  isActive: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['close']);
</script>

<style scoped lang="scss">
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
</style> 