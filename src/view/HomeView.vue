<script setup>
import Header from '../components/Sections/Header.vue';
import Features from '../components/Sections/Features.vue';
import developer from '@/components/Sections/developer.vue';
import Footer from '@/components/Sections/Footer.vue';
import AboutUs from '@/components/Sections/AboutUs.vue';
import Home from '@/components/Sections/Home.vue';
</script>

<template>
  <div class="home-page">
    <Header />
    <main class="home-main">
      <Home />
      <Features />
      <AboutUs />
      <developer />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
.home-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.home-main {
  display: flex;
  flex-direction: column;
  gap: clamp(2.5rem, 5vw, 4.5rem);
  padding-bottom: clamp(2.5rem, 5vw, 4rem);
}
</style>
