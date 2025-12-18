<template>
  <header class="nav card">
    <div class="logo">
      <strong>Tedajio Giscard</strong>
      <small class="muted">Software Engineer</small>
    </div>
    <nav class="nav-links">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#experience">Experience</a>
      <a href="#contact">Contact</a>
      <a :href="github" target="_blank">GitHub</a>
    </nav>
  </header>
</template>

<script setup>
const github = "https://github.com/TKG-37"
</script>

<style scoped>
.nav {
  display: flex;
  justify-content: space-between;
  padding: 1rem 2rem;
  position: sticky;
  top: 0;
  backdrop-filter: blur(10px);
  z-index: 100;
}
.nav-links a {
  margin-left: 1rem;
  font-weight: 500;
  color: var(--muted);
}
.nav-links a:hover {
  color: var(--accent);
}
</style>
