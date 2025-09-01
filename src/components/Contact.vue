<template>
  <div class="contact-overlay">
    <button class="close-btn" @click="$emit('close')">X</button>
    <div class="contact-content">
      <h2>Contact Me</h2>
      <p>Email: yithan@example.com</p>
      <p>Phone: +855 716 080 954</p>
      <p>Address: Phnom Penh, Cambodia</p>
      <form>
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea placeholder="Your Message" rows="5" required></textarea>
        <button type="submit">Send Message</button>
      </form>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.contact-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: url('https://via.placeholder.com/1920x1080') no-repeat center center/cover;
  backdrop-filter: brightness(0.7);
  overflow-y: auto;
  padding: 3rem 2rem;
  z-index: 2000;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

.contact-content {
  background-color: rgba(0, 0, 0, 0.8);
  padding: 2rem;
  border-radius: 15px;
  max-width: 600px;
  width: 100%;
  text-align: center;
}

.contact-content h2 {
  font-size: 3rem;
  margin-bottom: 1.5rem;
}

.contact-content input,
.contact-content textarea,
.contact-content button {
  width: 100%;
  padding: 0.75rem;
  margin-bottom: 1rem;
  border-radius: 5px;
  border: none;
}

.contact-content button {
  background: #3b82f6;
  color: white;
  cursor: pointer;
  transition: background 0.3s ease;
}

.contact-content button:hover {
  background: #2563eb;
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  font-size: 1.5rem;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  transition: background 0.3s;
}

.close-btn:hover {
  background: #2563eb;
}
</style>
