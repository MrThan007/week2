<template>
  <Navbar />
  <Hero @view-projects="showProjects = true" />
  <Navbar @open-contact="showContact = true"/>

  <About />
  <Contact />
  <ProjectsOverlay v-if="showProjects" @close="showProjects = false"/>
  <ContactOverlay v-if="showContact" @close="showContact = false"/>
  <footer>
    <p>&copy; 2025 YIT THAN. All rights reserved.</p>
  </footer>
</template>

<script setup>
import { ref } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import ContactOverlay from './components/Contact.vue'
import ProjectsOverlay from './components/Projects.vue'

const showProjects = ref(false)
const showContact = ref(false)
</script>

<style>
footer {
  text-align: center;
  padding: 1rem;
  background: #1f2937;
  color: #fff;
  margin-top: 2rem;
}
</style>
