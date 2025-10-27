<template>
  <div class="register-container">
    <h2>Registro de Usuario</h2>

    <form @submit.prevent="registerUser">
      <div class="form-group">
        <label for="name">Nombre completo</label>
        <input type="text" id="name" v-model="name" required />
      </div>

      <div class="form-group">
        <label for="email">Correo electrónico</label>
        <input type="email" id="email" v-model="email" required />
      </div>

      <div class="form-group">
        <label for="password">Contraseña</label>
        <input type="password" id="password" v-model="password" required />
      </div>

      <div class="form-group">
        <label for="confirmPassword">Confirmar contraseña</label>
        <input
          type="password"
          id="confirmPassword"
          v-model="confirmPassword"
          required
        />
      </div>

      <button type="submit">Registrarse</button>
    </form>

    <div class="links">
      <router-link to="/">¿Ya tienes cuenta? Inicia sesión</router-link>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const name = ref("");
const email = ref("");
const password = ref("");
const confirmPassword = ref("");

const registerUser = () => {
  if (password.value !== confirmPassword.value) {
    alert("Las contraseñas no coinciden");
    return;
  }

  const userData = {
    name: name.value,
    email: email.value,
    password: password.value,
  };

  console.log("Datos enviados:", userData);
  alert("Formulario enviado correctamente (aún sin backend)");
};
</script>

<style scoped>
.register-container {
  max-width: 400px;
  margin: 60px auto;
  padding: 30px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.15);
}

h2 {
  text-align: center;
  color: #003366;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  font-weight: bold;
  color: #000;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

button {
  width: 100%;
  padding: 10px;
  background-color: #003366;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background-color: #0055aa;
}

.links {
  text-align: center;
  margin-top: 15px;
}

.links a {
  color: #003366;
  text-decoration: none;
}
</style>
