<template>
  <section id="hero" class="container fade-in" style="padding: 3rem 1rem;">
    <h1>Hello, I’m <span style="color: var(--accent)">Tedajio Kemkoum Giscard</span></h1>
    <p class="muted">Professional Software Engineer building elegant UI & full-stack solutions.</p>
    <div style="margin-top: 1rem">
      <a class="btn" :href="resume" target="_blank">Download CV</a>
      <a class="btn" :href="github" target="_blank">View GitHub</a>
    </div>
  </section>
</template>

<script setup>
const resume = "/assets/TedajioCV.pdf"
const github = "https://github.com/TKG-37"
</script>
