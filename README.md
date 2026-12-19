<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drag FuelTech 3D</title>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

html, body {
  background: #050505;
  color: #fff;
  overflow: hidden;
}

#ui {
  position: fixed;
  top: 10px;
  left: 10px;
  z-index: 10;
  width: min(92vw, 360px);
}

.screen {
  background: rgba(15,15,15,0.95);
  border: 1px solid #333;
  border-radius: 10px;
  padding: 12px;
  margin-bottom: 10px;
}

.linha {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}

select, button {
  background: #222;
  color: #fff;
  border: 1px solid #444;
  border-radius: 7px;
  padding: 8px 10px;
}

button:active {
  background: #333;
}

#oficina, #ft {
  display: none;
}

label {
  display: block;
  margin-top: 10px;
}

input[type="range"] {
  width: 100%;
}

#hud {
  position: fixed;
  bottom: 10px;
  left: 10px;
  z-index: 10;
  background: rgba(15,15,15,0.95);
  border: 1px solid #333;
  border-radius: 10px;
  padding: 12px;
}

.botoes {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}

#resultado {
  display: none;
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 20;
  background: #111;
  border: 1px solid #555;
  border-radius: 12px;
  padding: 22px;
  text-align: center;
}
</style>
</head>
<body>

<div id="ui">
  <div class="screen">
    <h2>🏁 Drag FuelTech 3D</h2>
    <div class="linha">
      <select id="carro">
        <option value="gol">Gol Quadrado</option>
        <option value="opala">Opala</option>
        <option value="chevette">Chevette</option>
      </select>
      <button id="btnOficina">🔧 Oficina</button>
      <button id="btnFT">⚙️ FuelTech</button>
    </div>
    <p id="infoCarro"></p>
  </div>

  <div class="screen" id="oficina">
    <h3>🔧 Oficina</h3>
    <label>Motor: <span id="motorV">25</span></label>
    <input type="range" id="motor" min="0" max="100" value="25">
    <label>Turbo: <span id="turboV">20</span></label>
    <input type="range" id="turbo" min="0" max="100" value="20">
    <label>Suspensão: <span id="suspV">60</span></label>
    <input type="range" id="susp" min="0" max="100" value="60">
    <label>Peso: <span id="pesoV">80</span></label>
    <input type="range" id="peso" min="40" max="100" value="80">
    <br><br>
    <button id="btnSalvar">💾 Salvar</button>
  </div>

  <div class="screen" id="ft">
    <h3>⚙️ FuelTech</h3>
    <label>PSI: <span id="psiV">16</span></label>
    <input type="range" id="psi" min="5" max="32" value="16">
    <label>Timing: <span id="timingV">30</span></label>
    <input type="range" id="timing" min="18" max="42" value="30">
    <label>Amount: <span id="amountV">105</span></label>
    <input type="range" id="amount" min="80" max="135" value="105">
    <label>Launch RPM: <span id="launchV">4200</span></label>
    <input type="range" id="launch" min="2500" max="6800" value="4200">
    <label>Cut RPM: <span id="cutV">6000</span></label>
    <input type="range" id="cut" min="4500" max="7500" value="6000">
  </div>
</div>

<div id="hud">
  <div>Tempo: <b id="tempo">0.000</b></div>
  <div>Reação: <b id="react">--</b></div>
  <div>Vel: <b id="vel">0</b> km/h</div>
  <div>RPM: <b id="rpm">0</b></div>
  <div>Marcha: <b id="marcha">N</b></div>
  <div>Status: <b id="status">Pronto</b></div>
  <div class="botoes">
    <button id="btnBurnout">🔥 Burnout</button>
    <button id="btnStart">🚦 Largada</button>
    <button id="btnReset">🔄 Reset</button>
  </div>
</div>

<div id="resultado">
  <h2>🏁 Resultado</h2>
  <p>Tempo: <b id="resTempo"></b></p>
  <p>Reação: <b id="resReact"></b></p>
  <p>Vel Final: <b id="resVel"></b></p>
  <br>
  <button id="btnFechar">Fechar</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
const carros = {
  gol: { nome: "Gol Quadrado", cor: 0xffcc00, peso: 900, forca: 1.0, tracao: "FWD" },
  opala: { nome: "Opala", cor: 0x2266ff, peso: 1200, forca: 1.28, tracao: "RWD" },
  chevette: { nome: "Chevette", cor: 0x33cc33, peso: 850, forca: 0.96, tracao: "RWD" }
};

let scene, camera, renderer;
let carroMesh;
let threePronto = false;

let carroAtual = carros.gol;
let burnout = false;
let andando = false;
let largado = false;
let t0 = 0;
let reacao = 0;
let velocidade = 0;
let distancia = 0;
let rpm = 0;
let marcha = 1;
let fumaças = [];

function init3D() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0b0b0b);
  scene.fog = new THREE.Fog(0x0b0b0b, 80, 260);

  camera = new THREE.PerspectiveCamera(
    70,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  );

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  const luz = new THREE.DirectionalLight(0xffffff, 1.3);
  luz.position.set(15, 25, 15);
  scene.add(luz);
  scene.add(new THREE.AmbientLight(0x333333));

  const pista = new THREE.Mesh(
    new THREE.PlaneGeometry(22, 430),
    new THREE.MeshStandardMaterial({ color: 0x2e2e2e })
  );
  pista.rotation.x = -Math.PI / 2;
  pista.position.z = -205;
  scene.add(pista);

  const grama = new THREE.Mesh(
    new THREE.PlaneGeometry(80, 430),
    new THREE.MeshStandardMaterial({ color: 0x143514 })
  );
  grama.rotation.x = -Math.PI / 2;
  grama.position.set(-45, -0.02, -205);
  scene.add(grama);

  const grama2 = grama.clone();
  grama2.position.x = 45;
  scene.add(grama2);

  for (let z = 0; z > -400; z -= 16) {
    const faixa = new THREE.Mesh(
      new THREE.BoxGeometry(0.6, 0.04, 7),
      new THREE.MeshBasicMaterial({ color: 0xffffff })
    );
    faixa.position.set(0, 0.03, z);
    scene.add(faixa);
  }

  const largadaLinha = new THREE.Mesh(
    new THREE.BoxGeometry(14, 0.08, 1.2),
    new THREE.MeshBasicMaterial({ color: 0xffffff })
  );
  largadaLinha.position.set(0, 0.05, 0);
  scene.add(largadaLinha);

  const chegada = new THREE.Mesh(
    new THREE.BoxGeometry(14, 0.08, 1.2),
    new THREE.MeshBasicMaterial({ color: 0xffffff })
  );
  chegada.position.set(0, 0.05, -402);
  scene.add(chegada);

  criarCarro();
  camera.position.set(5, 3.5, 9);

  window.addEventListener("resize", onResize);
  threePronto = true;
}

function criarCarro() {
  const g = new THREE.Group();

  const corpo = new THREE.Mesh(
    new THREE.BoxGeometry(2.1, 0.85, 4.2),
    new THREE.MeshStandardMaterial({ color: carroAtual.cor })
  );
  corpo.position.y = 0.75;
  g.add(corpo);

  const cabine = new THREE.Mesh(
    new THREE.BoxGeometry(1.7, 0.75, 1.9),
    new THREE.MeshStandardMaterial({ color: 0x111111 })
  );
  cabine.position.set(0, 1.45, 0.25);
  g.add(cabine);

  const rodaGeo = new THREE.CylinderGeometry(0.48, 0.48, 0.42, 18);
  const rodaMat = new THREE.MeshStandardMaterial({ color: 0x000000 });

  [
    [-1.15, 0.48, 1.35],
    [1.15, 0.48, 1.35],
    [-1.15, 0.48, -1.35],
    [1.15, 0.48, -1.35]
  ].forEach(p => {
    const r = new THREE.Mesh(rodaGeo, rodaMat);
    r.rotation.z = Math.PI / 2;
    r.position.set(p[0], p[1], p[2]);
    g.add(r);
  });

  carroMesh = g;
  carroMesh.position.set(0, 0, 0);
  scene.add(carroMesh);
}

function criarFumaca() {
  if (!threePronto) return;

  const m = new THREE.Mesh(
    new THREE.SphereGeometry(0.45, 8, 8),
    new THREE.MeshBasicMaterial({
      color: 0xdddddd,
      transparent: true,
      opacity: 0.65
    })
  );

  m.position.set(
    carroMesh.position.x + (Math.random() - 0.5),
    0.55,
    carroMesh.position.z + 1.6
  );

  scene.add(m);
  fumaças.push({ mesh: m, vida: 1 });
}

function atualizarInfo() {
  document.getElementById("infoCarro").textContent =
    `${carroAtual.nome} | ${carroAtual.tracao} | ${carroAtual.peso}kg`;
}

function atualizarLabels() {
  document.getElementById("motorV").textContent = document.getElementById("motor").value;
  document.getElementById("turboV").textContent = document.getElementById("turbo").value;
  document.getElementById("suspV").textContent = document.getElementById("susp").value;
  document.getElementById("pesoV").textContent = document.getElementById("peso").value;
  document.getElementById("psiV").textContent = document.getElementById("psi").value;
  document.getElementById("timingV").textContent = document.getElementById("timing").value;
  document.getElementById("amountV").textContent = document.getElementById("amount").value;
  document.getElementById("launchV").textContent = document.getElementById("launch").value;
  document.getElementById("cutV").textContent = document.getElementById("cut").value;
}

function toggleOficina() {
  const el = document.getElementById("oficina");
  el.style.display = el.style.display === "block" ? "none" : "block";
}

function toggleFT() {
  const el = document.getElementById("ft");
  el.style.display = el.style.display === "block" ? "none" : "block";
}

function salvar() {
  alert("Regulagem salva!");
}

function largada() {
  if (andando) return;

  andando = true;
  largado = false;
  velocidade = 0;
  distancia = 0;
  marcha = 1;
  rpm = Number(document.getElementById("launch").value);
  reacao = 0;

  document.getElementById("status").textContent = "Aguardando...";
  document.getElementById("react").textContent = "--";

  setTimeout(() => {
    largado = true;
    t0 = performance.now();
    reacao = (performance.now() - t0) / 1000;

    document.getElementById("react").textContent = reacao.toFixed(3);
    document.getElementById("status").textContent = "ACELERA!";
  }, 900 + Math.random() * 1600);
}

function reset() {
  andando = false;
  largado = false;
  burnout = false;
  velocidade = 0;
  distancia = 0;
  rpm = 0;
  marcha = 1;
  reacao = 0;

  if (threePronto) {
    fumaças.forEach(f => scene.remove(f.mesh));
  }
  fumaças = [];

  document.getElementById("tempo").textContent = "0.000";
  document.getElementById("react").textContent = "--";
  document.getElementById("vel").textContent = "0";
  document.getElementById("rpm").textContent = "0";
  document.getElementById("marcha").textContent = "N";
  document.getElementById("status").textContent = "Pronto";
  document.getElementById("resultado").style.display = "none";

  if (carroMesh) carroMesh.position.z = 0;
}

function fecharResultado() {
  document.getElementById("resultado").style.display = "none";
}

function onResize() {
  if (!threePronto) return;
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
}

function loop() {
  requestAnimationFrame(loop);

  if (andando) {
    const t = (performance.now() - t0) / 1000;

    const psiV = Number(document.getElementById("psi").value);
    const timingV = Number(document.getElementById("timing").value);
    const amountV = Number(document.getElementById("amount").value);
    const motorV = Number(document.getElementById("motor").value);
    const turboV = Number(document.getElementById("turbo").value);
    const suspV = Number(document.getElementById("susp").value);
    const pesoMod = Number(document.getElementById("peso").value);
    const cutRpm = Number(document.getElementById("cut").value);

    let forca = carroAtual.forca
      + motorV / 110
      + turboV / 130
      + psiV / 22
      + timingV / 95
      + amountV / 210;

    forca = forca / (carroAtual.peso * pesoMod / 100000);

    if (burnout) {
      velocidade = 0;
      rpm += 160;
      if (rpm > 6500) rpm = 6500;
      if (Math.random() < 0.55) criarFumaca();
      document.getElementById("status").textContent = "Burnout!";
    } else if (largado) {
      const tracao = carroAtual.tracao === "FWD"
        ? 0.72 + suspV / 320
        : 0.88 + suspV / 260;

      velocidade += forca * tracao;
      distancia += velocidade / 3.6;
      rpm += 210 + velocidade * 7.5;

      if (rpm >= cutRpm && marcha < 5) {
        marcha++;
        rpm = 3300;
        document.getElementById("status").textContent = "TROCOU!";
      }

      if (rpm > 7200) rpm = 7200;
      document.getElementById("status").textContent = "Acelerando";
    }

    document.getElementById("tempo").textContent = t.toFixed(3);
    document.getElementById("vel").textContent = velocidade.toFixed(0);
    document.getElementById("rpm").textContent = rpm.toFixed(0);
    document.getElementById("marcha").textContent = burnout ? "B" : marcha;

    if (carroMesh) {
      carroMesh.position.z = -distancia;
      camera.position.z = carroMesh.position.z + 9;
      camera.lookAt(0, 1, carroMesh.position.z - 5);
    }

    if (distancia >= 402) {
      andando = false;
      document.getElementById("status").textContent = "Chegou!";
      document.getElementById("resTempo").textContent = t.toFixed(3);
      document.getElementById("resReact").textContent = reacao.toFixed(3);
      document.getElementById("resVel").textContent = velocidade.toFixed(0) + " km/h";
      document.getElementById("resultado").style.display = "block";
    }
  }

  fumaças.forEach(f => {
    f.vida -= 0.014;
    f.mesh.scale.multiplyScalar(1.035);
    f.mesh.material.opacity = f.vida * 0.65;
    f.mesh.position.y += 0.025;
  });

  fumaças = fumaças.filter(f => {
    if (f.vida <= 0) {
      scene.remove(f.mesh);
      return false;
    }
    return true;
  });

  if (threePronto) {
    renderer.render(scene, camera);
  }
}

document.addEventListener("DOMContentLoaded", () => {
  console.log("Acode 3D carregou!");

  atualizarInfo();
  atualizarLabels();
  init3D();

  document.getElementById("carro").onchange = e => {
    carroAtual = carros[e.target.value];

    if (threePronto) {
      scene.remove(carroMesh);
      criarCarro();
    }

    reset();
    atualizarInfo();
  };

  ["motor", "turbo", "susp", "peso", "psi", "timing", "amount", "launch", "cut"].forEach(id => {
    document.getElementById(id).oninput = atualizarLabels;
  });

  document.getElementById("btnOficina").onclick = toggleOficina;
  document.getElementById("btnFT").onclick = toggleFT;
  document.getElementById("btnSalvar").onclick = salvar;
  document.getElementById("btnStart").onclick = largada;
  document.getElementById("btnReset").onclick = reset;
  document.getElementById("btnFechar").onclick = fecharResultado;

  document.getElementById("btnBurnout").onmousedown = () => burnout = true;
  document.getElementById("btnBurnout").onmouseup = () => burnout = false;
  document.getElementById("btnBurnout").ontouchstart = () => burnout = true;
  document.getElementById("btnBurnout").ontouchend = () => burnout = false;

  loop();
});
</script>

</body>
</html>
