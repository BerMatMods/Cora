
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Galaxia de Amor</title>
  <style>
    body {
      overflow: hidden;
      background: #000;
      cursor: none;
      margin: 0;
      padding: 0;
    }

    canvas#canvas-club {
      display: block;
    }

    #credits {
      position: absolute;
      bottom: 20px;
      width: 100%;
      text-align: center;
      font-family: 'Pacifico', cursive;
      font-size: 22px;
      color: #e0b1ff;
      text-shadow:
        0 0 4px rgba(255,255,255,0.5),
        0 0 8px rgba(224,177,255,0.4);
      pointer-events: none;
      z-index: 10;
    }

    /* Menú hamburguesa */
    #menu-toggle {
      position: absolute;
      top: 20px;
      left: 20px;
      width: 40px;
      height: 35px;
      cursor: pointer;
      z-index: 100;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .bar {
      width: 100%;
      height: 5px;
      background: white;
      border-radius: 2px;
      box-shadow: 0 0 6px #ff85c2;
    }

    /* Panel de configuración */
    #config-panel {
      position: absolute;
      top: 70px;
      left: 20px;
      width: 320px;
      background: rgba(8, 5, 25, 0.92);
      backdrop-filter: blur(10px);
      border-radius: 18px;
      padding: 22px;
      color: white;
      font-family: 'Pacifico', cursive;
      box-shadow:
        0 0 12px rgba(180,120,255,0.7),
        0 0 24px rgba(255,133,194,0.5);
      z-index: 90;
      display: none;
      border: 1px solid rgba(200,150,255,0.4);
    }

    #config-panel h2 {
      margin-top: 0;
      font-size: 24px;
      text-align: center;
      color: #ffb6c1;
      text-shadow: 0 0 6px rgba(255,182,193,0.6);
    }

    .control-group {
      margin: 14px 0;
    }

    .control-group label {
      display: block;
      margin-bottom: 6px;
      font-size: 16px;
      color: #d8b4f8;
      text-shadow: 0 0 4px rgba(216,180,248,0.5);
    }

    .control-group input, .control-group select {
      width: 100%;
      padding: 7px;
      border-radius: 10px;
      border: 1px solid #d8b4f8;
      background: rgba(25, 10, 45, 0.8);
      color: white;
      font-family: 'Pacifico', cursive;
      font-size: 15px;
    }

    .whatsapp-link {
      display: block;
      margin-top: 18px;
      padding: 10px;
      background: rgba(30, 180, 80, 0.25);
      border-radius: 12px;
      text-align: center;
      text-decoration: none;
      color: #aaffaa;
      font-weight: bold;
      border: 1px solid rgba(100, 255, 180, 0.4);
      box-shadow: 0 0 8px rgba(100, 255, 180, 0.3);
      transition: all 0.3s;
    }

    .whatsapp-link:hover {
      background: rgba(30, 180, 80, 0.4);
      color: white;
      box-shadow: 0 0 12px rgba(100, 255, 180, 0.6);
    }

    .dev-info {
      margin-top: 20px;
      padding-top: 15px;
      border-top: 1px dashed rgba(224,177,255,0.4);
      font-size: 15px;
      color: #ffb6c1;
      text-align: center;
      text-shadow: 0 0 5px rgba(255,182,193,0.5);
    }

    /* Nota de contenido gratuito */
    #free-note {
      position: absolute;
      top: 20px;
      right: 20px;
      background: rgba(30, 10, 50, 0.85);
      color: #ffb6c1;
      padding: 12px 18px;
      border-radius: 14px;
      font-family: 'Pacifico', cursive;
      font-size: 16px;
      z-index: 200;
      box-shadow:
        0 0 10px rgba(255,182,193,0.5),
        0 0 20px rgba(216,180,248,0.4);
      border: 1px solid rgba(216,180,248,0.3);
      opacity: 0;
      transform: translateY(-20px);
      transition: opacity 0.5s, transform 0.5s;
      pointer-events: none;
    }

    #free-note.show {
      opacity: 1;
      transform: translateY(0);
    }
  </style>

  <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
</head>
<body>

<canvas id="canvas-club"></canvas>
<div id="credits">By AnthZz Berrocal BerMatMods</div>

<div id="free-note">💖 Contenido gratuito – No está destinado para la venta</div>

<div id="menu-toggle">
  <div class="bar"></div>
  <div class="bar"></div>
  <div class="bar"></div>
</div>

<div id="config-panel">
  <h2>✨ Configuración Cósmica</h2>

  <div class="control-group">
    <label for="bgGlow">Brillo del fondo</label>
    <input type="range" id="bgGlow" min="0.01" max="0.15" step="0.01" value="0.06">
  </div>

  <div class="control-group">
    <label for="heartColor">Color de corazones</label>
    <select id="heartColor">
      <option value="pink">Rosado claro</option>
      <option value="purple">Morado claro</option>
      <option value="both" selected>Ambos</option>
    </select>
  </div>

  <div class="control-group">
    <label for="textFont">Fuente del texto</label>
    <select id="textFont">
      <option value="Georgia">Georgia</option>
      <option value="Arial">Arial</option>
      <option value="'Courier New'">Courier</option>
    </select>
  </div>

  <div class="control-group">
    <label for="textSize">Tamaño del texto (%)</label>
    <input type="range" id="textSize" min="70" max="130" value="100">
  </div>

  <div class="control-group">
    <label for="particleCount">Cantidad de partículas</label>
    <input type="number" id="particleCount" min="50" max="200" value="150">
  </div>

  <div class="control-group">
    <label for="explosionPower">Intensidad de explosión</label>
    <input type="range" id="explosionPower" min="20" max="60" value="40">
  </div>

  <a href="https://wa.me/51930569195" target="_blank" class="whatsapp-link">
    💬 Personaliza conmigo en WhatsApp
  </a>

  <div class="dev-info">
    💖 By AnthZz Berrocal<br>BerMatMods
  </div>
</div>

<!-- Audio oculto -->
<audio id="bgMusic" src="https://files.catbox.moe/y5rofn.mp3" preload="auto"></audio>

<script>
const c = document.getElementById("canvas-club");
const ctx = c.getContext("2d");
let w = c.width = window.innerWidth;
let h = c.height = window.innerHeight;

let config = {
  bgGlow: 0.06,
  heartColorMode: "both",
  textFont: "Georgia",
  textSizeScale: 1.0,
  particleCount: 150,
  explosionPower: 40
};

let particles = [];
let stars = [];
let comets = [];
let fireflies = [];
let colorPaused = false;
let hasInteracted = false;

// === GALAXIA: Estrellas ===
function initStars() {
  stars = [];
  const count = Math.floor((w * h) / 800);
  for (let i = 0; i < count; i++) {
    stars.push({
      x: Math.random() * w,
      y: Math.random() * h,
      size: Math.random() * 1.8,
      opacity: Math.random() * 0.8 + 0.2,
      pulse: Math.random() * Math.PI * 2
    });
  }
}

// === GALAXIA: Cometas ===
function initComets() {
  comets = [];
  for (let i = 0; i < 3; i++) {
    comets.push({
      x: -100,
      y: Math.random() * h,
      speed: 2 + Math.random() * 3,
      length: 40 + Math.random() * 60,
      angle: 0,
      life: 0
    });
  }
}

// === GALAXIA: Luciérnagas/meteoritos girando ===
function initFireflies() {
  fireflies = [];
  for (let i = 0; i < 12; i++) {
    fireflies.push({
      x: Math.random() * w,
      y: Math.random() * h,
      radius: 80 + Math.random() * 120,
      angle: Math.random() * Math.PI * 2,
      speed: 0.005 + Math.random() * 0.01,
      size: 2 + Math.random() * 3,
      color: `hsla(${200 + Math.random() * 60}, 80%, 70%, ${0.6 + Math.random() * 0.4})`
    });
  }
}

// Colores de corazón
const heartColors = {
  pink: { fill: "rgba(255, 182, 193, 0.75)", stroke: "rgba(255, 182, 193, 0.95)" },
  purple: { fill: "rgba(216, 180, 248, 0.75)", stroke: "rgba(216, 180, 248, 0.95)" }
};

const loveWords = [
  "❤️ te amo ❤️", "💖 mi reina 💖", "💕 hermosa 💕", "💗 linda 💗", "💞 mi vida 💞",
  "💘 corazón 💘", "💝 preciosa 💝", "💓 mi todo 💓", "💗 amor 💗", "💖 dulce 💖",
  "💕 eterna 💕", "💞 mi sol 💞", "💘 ángel 💘", "💝 mi cielo 💝", "💓 bella 💓"
];

const mouse = {
  x: null,
  y: null,
  touches: function(e) {
    const touches = e.touches;
    if (touches) {
      mouse.x = touches[0].clientX;
      mouse.y = touches[0].clientY;
    } else {
      mouse.x = e.clientX;
      mouse.y = e.clientY;
    }
    e.preventDefault();
  }
};

function random(min, max) {
  return Math.random() * (max - min) + min;
}

function drawHeart(ctx, x, y, size) {
  ctx.save();
  ctx.translate(x, y);
  ctx.scale(size / 20, size / 20);
  ctx.beginPath();
  ctx.moveTo(0, -10);
  ctx.bezierCurveTo(-8, -20, -20, -10, -10, 0);
  ctx.bezierCurveTo(-20, 10, -8, 20, 0, 10);
  ctx.bezierCurveTo(8, 20, 20, 10, 10, 0);
  ctx.bezierCurveTo(20, -10, 8, -20, 0, -10);
  ctx.closePath();
  ctx.restore();
}

function Particle() {}
Particle.prototype = {
  init: function(x, y) {
    this.x = x || w / 2;
    this.y = y || h / 2;
    this.size = random(16, 34);
    const angle = Math.random() * Math.PI * 2;
    const speed = random(2.5, 6);
    this.vx = Math.cos(angle) * speed;
    this.vy = Math.sin(angle) * speed;
    this.life = 0;
    this.maxLife = random(100, 260);
    this.word = loveWords[Math.floor(Math.random() * loveWords.length)];

    if (config.heartColorMode === "both") {
      this.color = Math.random() > 0.5 ? heartColors.pink : heartColors.purple;
    } else {
      this.color = heartColors[config.heartColorMode];
    }
  },
  draw: function() {
    ctx.globalCompositeOperation = "source-over";
    ctx.fillStyle = this.color.fill;
    ctx.strokeStyle = this.color.stroke;
    ctx.lineWidth = this.size / 14;
    drawHeart(ctx, this.x, this.y, this.size);
    ctx.fill();
    ctx.stroke();

    const baseSize = Math.max(14, this.size * 0.45);
    const fontSize = baseSize * config.textSizeScale;
    ctx.font = `bold ${fontSize}px ${config.textFont}, serif`;
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    const textX = this.x;
    const textY = this.y + this.size * 0.32;

    ctx.fillStyle = "rgba(0, 0, 0, 0.35)";
    ctx.fillText(this.word, textX + 1, textY + 1);
    ctx.fillStyle = "rgba(255, 255, 255, 0.96)";
    ctx.fillText(this.word, textX, textY);

    this.update();
  },
  update: function() {
    if (this.life > this.maxLife || this.size < 1) {
      this.init(mouse.x || w/2, mouse.y || h/2);
    } else {
      if (this.y + this.size >= h) {
        this.y = h - this.size;
        this.vy *= -0.75;
      } else if (this.y - this.size <= 0) {
        this.y = this.size;
        this.vy *= -0.75;
      }
      if (this.x + this.size >= w) {
        this.x = w - this.size;
        this.vx *= -0.75;
      } else if (this.x - this.size <= 0) {
        this.x = this.size;
        this.vx *= -0.75;
      }

      this.x += this.vx;
      this.y += this.vy;
      this.vx *= 0.988;
      this.vy *= 0.988;
      this.size *= 0.989;
      this.life++;
    }
  }
};

// === DIBUJAR GALAXIA ===
function drawGalaxy() {
  ctx.fillStyle = `rgba(5, 0, 20, ${config.bgGlow})`;
  ctx.fillRect(0, 0, w, h);

  const time = Date.now() * 0.0005;
  const grad = ctx.createRadialGradient(w/2, h/2, 0, w/2, h/2, Math.max(w, h)/2);
  grad.addColorStop(0, 'rgba(80, 40, 120, 0.08)');
  grad.addColorStop(0.5, 'rgba(40, 20, 80, 0.04)');
  grad.addColorStop(1, 'transparent');
  ctx.globalCompositeOperation = 'source-over';
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, w, h);

  stars.forEach(star => {
    star.pulse += 0.05;
    const opacity = star.opacity + Math.sin(star.pulse) * 0.15;
    ctx.fillStyle = `rgba(255, 255, 255, ${Math.max(0.1, opacity)})`;
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
  });

  comets.forEach(comet => {
    comet.x += comet.speed;
    comet.y += Math.sin(time + comet.y * 0.01) * 0.3;
    if (comet.x > w + 100) {
      comet.x = -100;
      comet.y = Math.random() * h;
    }
    ctx.strokeStyle = `rgba(180, 220, 255, 0.7)`;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(comet.x, comet.y);
    ctx.lineTo(comet.x - comet.length, comet.y - comet.length * 0.3);
    ctx.stroke();

    ctx.fillStyle = `rgba(255, 255, 255, 0.9)`;
    ctx.beginPath();
    ctx.arc(comet.x, comet.y, 3, 0, Math.PI * 2);
    ctx.fill();
  });

  fireflies.forEach(f => {
    f.angle += f.speed;
    f.x = w/2 + Math.cos(f.angle) * f.radius;
    f.y = h/2 + Math.sin(f.angle) * f.radius;
    ctx.fillStyle = f.color;
    ctx.beginPath();
    ctx.arc(f.x, f.y, f.size, 0, Math.PI * 2);
    ctx.fill();
  });
}

// === ACTIVAR MÚSICA Y MENSAJE AL TOCAR ===
function activateOnFirstInteraction() {
  if (hasInteracted) return;
  hasInteracted = true;

  // Reproducir música
  const audio = document.getElementById("bgMusic");
  audio.volume = 0.6;
  audio.play().catch(e => console.warn("No se pudo reproducir el audio:", e));

  // Mostrar mensaje
  const note = document.getElementById("free-note");
  note.classList.add("show");
  setTimeout(() => {
    note.style.opacity = "0";
    note.style.transform = "translateY(-20px)";
  }, 5000);
}

// === EVENTOS DE INTERACCIÓN ===
document.body.addEventListener("click", activateOnFirstInteraction);
document.body.addEventListener("touchstart", activateOnFirstInteraction);

// === EVENTOS ORIGINALES ===
window.addEventListener("mousemove", mouse.touches);
window.addEventListener("touchmove", mouse.touches);
window.addEventListener("mouseout", () => { mouse.x = mouse.y = null; });
window.addEventListener("resize", () => {
  w = c.width = window.innerWidth;
  h = c.height = window.innerHeight;
  initStars();
  initComets();
  initFireflies();
});

c.addEventListener("click", () => {
  const px = mouse.x || w / 2;
  const py = mouse.y || h / 2;
  const count = parseInt(document.getElementById("explosionPower").value) || 40;
  for (let i = 0; i < count; i++) {
    setTimeout(() => {
      const p = new Particle();
      p.init(px, py);
      particles.push(p);
    }, i * 5);
  }
});

// === MENÚ ===
const menuToggle = document.getElementById("menu-toggle");
const configPanel = document.getElementById("config-panel");
menuToggle.addEventListener("click", () => {
  configPanel.style.display = configPanel.style.display === "block" ? "none" : "block";
});

// === CONTROLES ===
document.getElementById("bgGlow").addEventListener("input", (e) => {
  config.bgGlow = parseFloat(e.target.value);
});

document.getElementById("heartColor").addEventListener("change", (e) => {
  config.heartColorMode = e.target.value;
});

document.getElementById("textFont").addEventListener("change", (e) => {
  config.textFont = e.target.value;
});

document.getElementById("textSize").addEventListener("input", (e) => {
  config.textSizeScale = parseInt(e.target.value) / 100;
});

document.getElementById("particleCount").addEventListener("input", (e) => {
  config.particleCount = Math.max(50, Math.min(200, parseInt(e.target.value)));
  if (Math.abs(particles.length - config.particleCount) > 20) {
    particles = [];
    setup();
  }
});

// === INICIALIZAR ===
function setup() {
  initStars();
  initComets();
  initFireflies();
  particles = [];
  for (let i = 0; i < config.particleCount; i++) {
    setTimeout(() => {
      const p = new Particle();
      p.init();
      particles.push(p);
    }, i * 6);
  }
}

function anim() {
  drawGalaxy();
  for (let i = 0; i < particles.length; i++) {
    particles[i].draw();
  }
  requestAnimationFrame(anim);
}

setup();
anim();
</script>
</body>
</html>
