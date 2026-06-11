<script setup>
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import CtaSection from "./components/CtaSection.vue";
import NavbarComponent from "./components/NavbarComponent.vue";
import FooterComponent from "./components/FooterComponent.vue";
</script>

<template>
  <NavbarComponent />
  <main class="min-h-screen bg-slate-50 text-slate-800">
    <HeroSection />
    <AboutSection />
    <CtaSection />
  </main>
  <FooterComponent />
</template>

<style scoped></style>
