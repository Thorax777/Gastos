# Gastos
Calcule seus gastos
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>App Financeiro</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  overflow: hidden;
}

.slider {
  display: flex;
  width: 200vw;
  height: 100vh;
  transition: transform 0.4s ease;
}

.tela {
  width: 100vw;
  height: 100vh;
  flex-shrink: 0;
  padding: 20px;
  box-sizing: border-box;
}

.tela:nth-child(1) { background: #1d3557; color: white; }
.tela:nth-child(2) { background: #457b9d; color: white; }

.container {
  background: white;
  color: black;
  padding: 20px;
  border-radius: 10px;
  max-width: 400px;
  margin: auto;
}

input, button {
  width: 90%;
  padding: 10px;
  margin: 5px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  background: black;
  color: white;
  font-weight: bold;
}
</style>
</head>

<body>

<div class="slider" id="slider">

  <!-- TELA 1 -->
  <div class="tela">
    <h2>🧮 Calculadora</h2>
    <div class="container">
      <input type="number" id="n1" placeholder="Número 1">
      <input type="number" id="n2" placeholder="Número 2">

      <button onclick="calc('+')">+</button>
      <button onclick="calc('-')">-</button>
      <button onclick="calc('*')">×</button>
      <button onclick="calc('/')">÷</button>

      <button onclick="limparCalc()">Zerar</button>

      <p id="res"></p>
    </div>
  </div>

  <!-- TELA 2 -->
  <div class="tela">
    <h2>📈 Juros Compostos</h2>
    <div class="container">
      <input type="number" id="capital" placeholder="Valor inicial">
      <input type="number" id="taxa" placeholder="% ao mês">
      <input type="number" id="tempo" placeholder="Meses">

      <button onclick="juros()">Calcular</button>
      <button onclick="limparJuros()">Zerar</button>

      <p id="jurosRes"></p>
    </div>
  </div>

</div>

<script>
// SLIDE
let slider = document.getElementById("slider");
let startX = 0;
let current = 0;

document.addEventListener("touchstart", e => {
  startX = e.touches[0].clientX;
});

document.addEventListener("touchend", e => {
  let endX = e.changedTouches[0].clientX;

  if (startX - endX > 50) current++;
  if (endX - startX > 50) current--;

  if (current < 0) current = 0;
  if (current > 1) current = 1;

  slider.style.transform = `translateX(-${current * 100}vw)`;
});

// CALCULADORA
function calc(op) {
  let n1 = parseFloat(document.getElementById("n1").value);
  let n2 = parseFloat(document.getElementById("n2").value);
  let r;

  if (op == "+") r = n1 + n2;
  if (op == "-") r = n1 - n2;
  if (op == "*") r = n1 * n2;
  if (op == "/") r = n1 / n2;

  document.getElementById("res").innerText = "Resultado: " + r;
}

function limparCalc() {
  document.getElementById("n1").value = "";
  document.getElementById("n2").value = "";
  document.getElementById("res").innerText = "";
}

// JUROS
function juros() {
  let c = parseFloat(document.getElementById("capital").value);
  let t = parseFloat(document.getElementById("taxa").value) / 100;
  let m = parseFloat(document.getElementById("tempo").value);

  let r = c * Math.pow(1 + t, m);

  document.getElementById("jurosRes").innerText =
    "Total: R$ " + r.toFixed(2);
}

function limparJuros() {
  document.getElementById("capital").value = "";
  document.getElementById("taxa").value = "";
  document.getElementById("tempo").value = "";
  document.getElementById("jurosRes").innerText = "";
}
</script>

</body>
</html>
