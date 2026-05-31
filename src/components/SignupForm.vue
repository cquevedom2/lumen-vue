<script setup>
import { ref, reactive } from 'vue';

const name = ref('');
const email = ref('');
const terms = ref(false);
const errors = reactive({});
const touched = reactive({});
const submitted = ref(false);

function validate() {
  const newErrors = {};
  if (name.value.trim().length < 3) newErrors.name = 'El nombre debe tener al menos 3 caracteres.';
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) newErrors.email = 'Introduce un correo válido.';
  if (!terms.value) newErrors.terms = 'Debes aceptar los términos.';
  return newErrors;
}

function handleBlur(field) {
  touched[field] = true;
  Object.assign(errors, validate());
}

function handleSubmit() {
  touched.name = true;
  touched.email = true;
  touched.terms = true;
  const newErrors = validate();
  Object.keys(errors).forEach(k => delete errors[k]);
  Object.assign(errors, newErrors);
  if (Object.keys(newErrors).length === 0) submitted.value = true;
}
</script>

<template>
  <!-- Mensaje de éxito -->
  <section id="registro" class="signup" v-if="submitted">
    <div class="container signup-container">
      <div class="success-message">
        <h3>¡Bienvenido a Lumen!</h3>
        <p>Te has registrado exitosamente.</p>
      </div>
    </div>
  </section>

  <!-- Formulario -->
  <section id="registro" class="signup" v-else>
    <div class="container signup-container">
      <h2 class="section-title">Reserva tu Lumen</h2>
      <form class="signup-form" @submit.prevent="handleSubmit" novalidate>

        <div class="form-group">
          <label for="name">Nombre completo</label>
          <input
            type="text" id="name" placeholder="Ej. Juan Pérez"
            :class="touched.name ? (errors.name ? 'input-error' : 'input-success') : ''"
            v-model="name"
            @blur="handleBlur('name')"
          />
          <small v-if="touched.name" :class="['error-msg', errors.name ? 'error' : 'success']">
            {{ errors.name || '✓ Correcto' }}
          </small>
        </div>

        <div class="form-group">
          <label for="email">Correo electrónico</label>
          <input
            type="email" id="email" placeholder="tucorreo@ejemplo.com"
            :class="touched.email ? (errors.email ? 'input-error' : 'input-success') : ''"
            v-model="email"
            @blur="handleBlur('email')"
          />
          <small v-if="touched.email" :class="['error-msg', errors.email ? 'error' : 'success']">
            {{ errors.email || '✓ Correo válido' }}
          </small>
        </div>

        <div class="form-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="terms" />
            Acepto los términos y condiciones.
          </label>
          <small v-if="touched.terms && errors.terms" class="error-msg error">
            {{ errors.terms }}
          </small>
        </div>

        <button type="submit" class="btn btn-primary btn-submit">Registrarme</button>
      </form>
    </div>
  </section>
</template>
