<template>
  <section id="about" class="about">
    <h2>About Me</h2>
    <div class="about-content">
      <div class="about-text">
        <p>
          Hello! I'm <strong>YIT THAN</strong>, a passionate Web Developer based in Phnom Penh, Cambodia.  
          I love creating beautiful and functional websites that provide great user experiences.
        </p>
        <p>
          My skills include: <strong>HTML, CSS, JavaScript, Vue.js, Python, C++, Laravel</strong>,
        </p>
        <p>
          I enjoy solving problems, learning new technologies, and continuously improving my coding skills.
        </p>
      </div>
      <div class="about-image">
        <img :src="AboutImg" alt="YIT THAN" />
      </div>
    </div>
  </section>
</template>

<script setup>
import AboutImg from '../assets/img/me.png'
</script>

<style scoped>
.about {
  padding: 5rem 2rem;
  background: #fff;
  text-align: center;
}

.about h2 {
  font-size: 2.5rem;
  margin-bottom: 2rem;
}

.about-content {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 2rem;
}

.about-text {
  flex: 1 1 300px;
  max-width: 600px;
  text-align: left;
}

.about-text p {
  margin-bottom: 1rem;
  line-height: 1.6;
  font-size: 1.1rem;
  color: #1f2937;
}

.about-image {
  flex: 1 1 300px;
  max-width: 300px;
  display: flex;
  justify-content: center;
}

.about-image img {
  border-radius: 15px;
  width: 100%;
  height: auto;
  object-fit: cover;
}
</style>
