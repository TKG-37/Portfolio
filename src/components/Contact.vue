<template>
  <section id="contact" class="container fade-in">
    <div class="section-title">Contact</div>
    <form @submit.prevent="sendMail" class="card">
      <label>Name</label>
      <input v-model="name" placeholder="Your name" />
      <label>Message</label>
      <textarea v-model="msg" placeholder="Your message"></textarea>
      <button class="btn">Send</button>
    </form>
  </section>
</template>

<script setup>
import { ref } from 'vue'
const name = ref('')
const msg = ref('')
function sendMail() {
  window.location = `mailto:tedajiogiscard2035@gmail.com?subject=${encodeURIComponent(name.value)}&body=${encodeURIComponent(msg.value)}`
}
</script>
