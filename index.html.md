<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Math Game Pro</title>

<style>
body {
  font-family: Arial;
  background: linear-gradient(135deg, #58cc02, #1cb0f6);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}

.box {
  background: white;
  padding: 25px;
  border-radius: 20px;
  width: 320px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
  animation: aparecer 0.5s ease;
}

@keyframes aparecer {
  from { transform: scale(0.8); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

h2 {
  margin-bottom: 10px;
}

.stats {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
}

.pregunta {
  font-size: 24px;
  margin: 15px 0;
}

input {
  padding: 10px;
  width: 80%;
  border-radius: 10px;
  border: 2px solid #ddd;
  font-size: 16px;
}

button {
  margin-top: 10px;
  padding: 10px 20px;
  border: none;
  border-radius: 10px;
  background: #58cc02;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #46a302;
}

.mensaje {
  margin-top: 10px;
  font-weight: bold;
  height: 20px;
}

.correcto {
  color: green;
}

.incorrecto {
  color: red;
}
</style>
</head>

<body>

<div class="box">
  <h2>🧠 Math Game</h2>

  <div class="stats">
    <span id="nivel">Nivel: 1</span>
    <span id="vidas">❤️ 3</span>
    <span id="puntos">⭐ 0</span>
  </div>

  <div class="pregunta" id="pregunta"></div>

  <input type="number" id="respuesta" placeholder="Tu respuesta">
  <br>
  <button onclick="verificar()">Responder</button>

  <div id="mensaje" class="mensaje"></div>
</div>

<script>
let nivel = 1;
let vidas = 3;
let puntos = 0;
let respuestaCorrecta;

function generarPregunta() {
  let num1, num2;

  if (nivel == 1) {
    num1 = Math.floor(Math.random() * 10);
    num2 = Math.floor(Math.random() * 10);
    respuestaCorrecta = num1 + num2;
    pregunta.innerText = `${num1} + ${num2}`;
  }

  else if (nivel == 2) {
    num1 = Math.floor(Math.random() * 20);
    num2 = Math.floor(Math.random() * 10);
    respuestaCorrecta = num1 - num2;
    pregunta.innerText = `${num1} - ${num2}`;
  }

  else if (nivel == 3) {
    num1 = Math.floor(Math.random() * 10);
    num2 = Math.floor(Math.random() * 10);
    respuestaCorrecta = num1 * num2;
    pregunta.innerText = `${num1} × ${num2}`;
  }
}

function verificar() {
  let user = document.getElementById("respuesta").value;
  let mensaje = document.getElementById("mensaje");

  if (user === "") {
    mensaje.innerText = "⚠️ Escribe una respuesta";
    mensaje.className = "mensaje incorrecto";
    return;
  }

  if (user == respuestaCorrecta) {
    puntos += 10;
    mensaje.innerText = "✅ ¡Correcto!";
    mensaje.className = "mensaje correcto";
  } else {
    vidas--;
    mensaje.innerText = "❌ Incorrecto";
    mensaje.className = "mensaje incorrecto";
  }

  if (puntos >= 30 && nivel == 1) nivel = 2;
  if (puntos >= 60 && nivel == 2) nivel = 3;

  nivelTexto.innerText = "Nivel: " + nivel;
  vidasTexto.innerText = "❤️ " + vidas;
  puntosTexto.innerText = "⭐ " + puntos;

  respuesta.value = "";

  if (vidas <= 0) {
    mensaje.innerText = "💀 Game Over";
    setTimeout(() => location.reload(), 1500);
  }

  setTimeout(generarPregunta, 800);
}

// Referencias
const nivelTexto = document.getElementById("nivel");
const vidasTexto = document.getElementById("vidas");
const puntosTexto = document.getElementById("puntos");
const pregunta = document.getElementById("pregunta");
const respuesta = document.getElementById("respuesta");

// Iniciar
generarPregunta();
</script>

</body>
</html>