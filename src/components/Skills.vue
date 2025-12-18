<template>
  <section id="skills">
    <div class="container">
      <h2 class="section-title">Skills</h2>

      <div class="grid grid-cols-3">
        <div class="card skill-card" v-for="s in skills" :key="s.name">
          <img :src="s.icon" />
          <strong>{{ s.name }}</strong>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skills = [
  { name: 'HTML', icon: '/images/icons/html.png' },
  { name: 'CSS', icon: '/images/icons/css.png' },
  { name: 'JavaScript', icon: '/images/icons/js.png' },
  { name: 'Vue.js', icon: '/images/icons/vue.png' },
  { name: 'Git', icon: '/images/icons/git.png' },
  { name: 'Figma', icon: '/images/icons/figma.png' }
]
</script>
