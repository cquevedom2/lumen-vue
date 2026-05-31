<script setup>
const cards = [
  { title: 'Control por voz', desc: 'Habla de forma natural y Lumen ejecuta tus órdenes al instante.' },
  { title: 'Integración con tu hogar', desc: 'Conecta luces, cámaras y dispositivos inteligentes desde un solo lugar.' },
  { title: 'Conversaciones con IA', desc: 'Mantén charlas naturales y obtén respuestas inteligentes en tiempo real.' },
];
</script>

<template>
  <section id="caracteristicas" class="features">
    <div class="container">
      <h2 class="section-title">¿Qué puede hacer Lumen?</h2>
      <div class="features-grid">
        <article class="feature-card" v-for="(card, i) in cards" :key="i">
          <h3>{{ card.title }}</h3>
          <p>{{ card.desc }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
