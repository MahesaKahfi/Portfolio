<script setup>
import navbar from './components/navbar.vue'
import homeSection from './components/homeSection.vue'
import projectsSection from './components/projectsSection.vue'
import aboutSection from './components/aboutSection.vue'
import contactSection from './components/contactSection.vue'

const specialties = ['Vue', 'React', 'Laravel', 'JavaScript', 'Node.js', 'Tailwind CSS']
</script>

<template>
  <navbar />
  <main>
    <homeSection />
    <projectsSection />
    <aboutSection />
    <contactSection />
  </main>
</template>

<style scoped></style>
