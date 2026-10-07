Welcome to the my-game wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Neon Shooter</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: #050816;
      color: white;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    #game {
      width: min(900px, 96vw);
      position: relative;
    }

    canvas {
      width: 100%;
      display: block;
      background: linear-gradient(#071326, #02050c);
      border: 2px solid #1c9cff;
      border-radius: 15px;
      box-shadow: 0 0 35px #0066ff55;
    }

    #hud {
      position: absolute;
      top: 12px;
      left: 12px;
      right: 12px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      pointer-events: none;
    }

    .box {
      background: #07101dcc;
      border: 1px solid #ffffff22;
      border-radius: 10px;
      padding: 8px 12px;
      font-weight: bold;
    }

    #menu {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #02050cdd;
      border-radius: 15px;
      text-align: center;
    }

    .panel {
      width: min(420px, 90%);
      padding: 30px;
      background: #0b1427;
      border: 1px solid #2196ff55;
      border-radius: 20px;
      box-shadow: 0 0 40px #0066ff22;
    }

    h1 {
      color: #54c7ff;
      text-shadow: 0 0 15px #008cff;
    }

    button {
      border: none;
      padding: 13px 22px;
      margin: 5px;
      border-radius: 10px;
      background: #2196ff;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #42b4ff;
    }

    .help {
      color: #9aa8bd;
      font-size: 13px;
      line-height: 1.6;
    }

    #weapon {
      color: #55eaff;
    }
  </style>
</head>

<body>

<div id="game">

  <canvas id="canvas" width="900" height="550"></canvas>

  <div id="hud">
    <div class="box">
      ❤️ HP: <span id="hp">100</span>
    </div>

    <div class="box">
      ⭐ Score: <span id="score">0</span>
    </div>

    <div class="box">
      🪙 Coins: <span id="coins">0</span>
    </div>

    <div class="box">
      🌊 Wave: <span id="wave">1</span>
    </div>

    <div class="box">
      🔫 <span id="weapon">Blaster</span>
    </div>
  </div>

  <div id="menu">
    <div class="panel">

      <h1 id="title">NEON SHOOTER</h1>

      <p id="message">
        Survive the enemy waves.
      </p>

      <button id="startBtn">
        START GAME
      </button>

      <button id="upgradeBtn">
        UPGRADE WEAPON 🪙10
      </button>

      <p class="help">
        WASD / Arrow Keys → Move<br>
        SPACE → Shoot<br>
        Mouse Click → Shoot<br>
        1 → Blaster | 2 → Spread | 3 → Laser
      </p>

    </div>
  </div>

</div>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

const hpText = document.getElementById("hp");
const scoreText = document.getElementById("score");
const coinsText = document.getElementById("coins");
const waveText = document.getElementById("wave");
const weaponText = document.getElementById("weapon");

const menu = document.getElementById("menu");
const title = document.getElementById("title");
const message = document.getElementById("message");

const startBtn = document.getElementById("startBtn");
const upgradeBtn = document.getElementById("upgradeBtn");

let gameRunning = false;

let score = 0;
let coins = 0;
let hp = 100;
let wave = 1;

let weapon = 1;
let upgradeLevel = 0;

let bullets = [];
let enemies = [];
let enemyBullets = [];
let particles = [];

let keys = {};

let spawnTimer = 0;
let bossSpawned = false;

let lastTime = 0;


/* PLAYER */

const player = {
  x: canvas.width / 2,
  y: canvas.height - 70,
  size: 18,
  speed: 320
};


/* STARS */

const stars = [];

for (let i = 0; i < 100; i++) {

  stars.push({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    speed: 20 + Math.random() * 70,
    size: Math.random() * 2
  });

}


/* RESET */

function resetGame() {

  score = 0;
  coins = 0;
  hp = 100;
  wave = 1;

  weapon = 1;
  upgradeLevel = 0;

  bullets = [];
  enemies = [];
  enemyBullets = [];
  particles = [];

  spawnTimer = 0;
  bossSpawned = false;

  player.x = canvas.width / 2;
  player.y = canvas.height - 70;

  updateHUD();

}


/* HUD */

function updateHUD() {

  hpText.textContent = Math.max(0, Math.floor(hp));
  scoreText.textContent = score;
  coinsText.textContent = coins;
  waveText.textContent = wave;

  if (weapon === 1) {
    weaponText.textContent = "Blaster";
  }

  if (weapon === 2) {
    weaponText.textContent = "Spread";
  }

  if (weapon === 3) {
    weaponText.textContent = "Laser";
  }

}


/* SHOOT */

function shoot(targetX, targetY) {

  if (!gameRunning) return;

  const dx = targetX - player.x;
  const dy = targetY - player.y;

  const angle = Math.atan2(dy, dx);

  let angles = [0];

  if (weapon === 2) {
    angles = [-0.2, 0, 0.2];
  }

  for (const offset of angles) {

    const a = angle + offset;

    bullets.push({
      x: player.x,
      y: player.y,
      vx: Math.cos(a) * 650,
      vy: Math.sin(a) * 650,
      size: weapon === 3 ? 6 : 4,
      damage: weapon === 3 ? 3 : 1,
      life: 1
    });

  }

}


/* ENEMY */

function spawnEnemy() {

  const random = Math.random();

  let enemy;

  if (random < 0.4) {

    enemy = {
      type: "fast",
      x: Math.random() * canvas.width,
      y: -30,
      radius: 13,
      hp: 1,
      speed: 140,
      color: "#ffd23f",
      damage: 8
    };

  } else if (random < 0.75) {

    enemy = {
      type: "tank",
      x: Math.random() * canvas.width,
      y: -40,
      radius: 25,
      hp: 7 + wave,
      speed: 35,
      color: "#a66cff",
      damage: 20
    };

  } else {

    enemy = {
      type: "shooter",
      x: Math.random() * canvas.width,
      y: -30,
      radius: 17,
      hp: 2,
      speed: 55,
      color: "#ff426d",
      damage: 10,
      cooldown: 1.5
    };

  }

  enemies.push(enemy);

}


/* BOSS */

function spawnBoss() {

  enemies.push({

    type: "boss",

    x: canvas.width / 2,

    y: -100,

    radius: 60,

    hp: 80 + wave * 15,

    speed: 25,

    color: "#ff1744",

    damage: 35,

    cooldown: 1

  });

  bossSpawned = true;

}


/* PARTICLES */

function explosion(x, y, color) {

  for (let i = 0; i < 12; i++) {

    particles.push({

      x,
      y,

      vx: (Math.random() - 0.5) * 180,

      vy: (Math.random() - 0.5) * 180,

      life: 0.5,

      color

    });

  }

}


/* DAMAGE */

function takeDamage(amount) {

  hp -= amount;

  if (hp <= 0) {

    hp = 0;

    gameOver();

  }

  updateHUD();

}


/* GAME OVER */

function gameOver() {

  gameRunning = false;

  menu.style.display = "flex";

  title.textContent = "GAME OVER";

  message.textContent =
    "Score: " + score +
    " | Wave: " + wave +
    " | Coins: " + coins;

  startBtn.textContent = "PLAY AGAIN";

}


/* UPDATE */

function update(dt) {

  /* PLAYER MOVEMENT */

  if (keys["ArrowLeft"] || keys["a"]) {
    player.x -= player.speed * dt;
  }

  if (keys["ArrowRight"] || keys["d"]) {
    player.x += player.speed * dt;
  }

  if (keys["ArrowUp"] || keys["w"]) {
    player.y -= player.speed * dt;
  }

  if (keys["ArrowDown"] || keys["s"]) {
    player.y += player.speed * dt;
  }

  player.x = Math.max(20, Math.min(canvas.width - 20, player.x));
  player.y = Math.max(70, Math.min(canvas.height - 20, player.y));


  /* STARS */

  for (const star of stars) {

    star.y += star.speed * dt;

    if (star.y > canvas.height) {
      star.y = 0;
    }

  }


  /* SPAWN */

  spawnTimer -= dt;

  if (spawnTimer <= 0) {

    spawnEnemy();

    spawnTimer =
      Math.max(0.25, 0.9 - wave * 0.04);

  }


  /* BOSS EVERY 5 WAVES */

  if (
    wave % 5 === 0 &&
    !bossSpawned &&
    enemies.length === 0
  ) {

    spawnBoss();

  }


  /* BULLETS */

  for (const bullet of bullets) {

    bullet.x += bullet.vx * dt;
    bullet.y += bullet.vy * dt;

    bullet.life -= dt;

  }

  bullets = bullets.filter(
    b =>
      b.life > 0 &&
      b.x > -30 &&
      b.x < canvas.width + 30 &&
      b.y > -30 &&
      b.y < canvas.height + 30
  );


  /* ENEMIES */

  for (const enemy of enemies) {

    enemy.y += enemy.speed * dt;

    if (
      enemy.type === "shooter" ||
      enemy.type === "boss"
    ) {

      enemy.cooldown -= dt;

      if (enemy.cooldown <= 0) {

        const angle = Math.atan2(
          player.y - enemy.y,
          player.x - enemy.x
        );

        enemyBullets.push({

          x: enemy.x,

          y: enemy.y,

          vx: Math.cos(angle) * 180,

          vy: Math.sin(angle) * 180,

          radius: enemy.type === "boss" ? 8 : 5

        });

        enemy.cooldown =
          enemy.type === "boss" ? 0.7 : 1.5;

      }

    }

  }


  /* ENEMY BULLETS */

  for (const bullet of enemyBullets) {

    bullet.x += bullet.vx * dt;
    bullet.y += bullet.vy * dt;

    const distance =
      Math.hypot(
        bullet.x - player.x,
        bullet.y - player.y
      );

    if (distance < bullet.radius + player.size) {

      takeDamage(8);

      bullet.x = -999;

    }

  }

  enemyBullets = enemyBullets.filter(
    b =>
      b.x > -30 &&
      b.x < canvas.width + 30 &&
      b.y > -30 &&
      b.y < canvas.height + 30
  );


  /* BULLET / ENEMY COLLISION */

  for (let i = enemies.length - 1; i >= 0; i--) {

    const enemy = enemies[i];

    for (let j = bullets.length - 1; j >= 0; j--) {

      const bullet = bullets[j];

      const distance =
        Math.hypot(
          enemy.x - bullet.x,
          enemy.y - bullet.y
        );

      if (distance < enemy.radius + bullet.size) {

        enemy.hp -= bullet.damage;

        bullets.splice(j, 1);

        if (enemy.hp <= 0) {

          explosion(
            enemy.x,
            enemy.y,
            enemy.color
          );

          if (enemy.type === "boss") {

            score += 1000;
            coins += 20;

            bossSpawned = true;

          } else {

            score +=
              enemy.type === "tank"
                ? 50
                : enemy.type === "shooter"
                ? 30
                : 15;

            coins +=
              enemy.type === "tank"
                ? 3
                : 1;

          }

          enemies.splice(i, 1);

        }

        break;

      }

    }

  }


  /* ENEMY REACH PLAYER */

  for (let i = enemies.length - 1; i >= 0; i--) {

    const enemy = enemies[i];

    if (enemy.y > canvas.height + 50) {

      takeDamage(enemy.damage);

      enemies.splice(i, 1);

    }

  }


  /* WAVE */

  if (
    score > 0 &&
    score % 500 < 10 &&
    enemies.length === 0
  ) {

    wave++;

    bossSpawned = false;

    hp = Math.min(100, hp + 15);

  }


  /* PARTICLES */

  for (const p of particles) {

    p.x += p.vx * dt;

    p.y += p.vy * dt;

    p.life -= dt;

  }

  particles =
    particles.filter(p => p.life > 0);


  updateHUD();

}


/* DRAW */

function draw() {

  ctx.clearRect(
    0,
    0,
    canvas.width,
    canvas.height
  );


  /* BACKGROUND */

  ctx.fillStyle = "#050816";

  ctx.fillRect(
    0,
    0,
    canvas.width,
    canvas.height
  );


  /* STARS */

  for (const star of stars) {

    ctx.fillStyle = "#7ec8ff88";

    ctx.fillRect(
      star.x,
      star.y,
      star.size,
      star.size
    );

  }


  /* GRID */

  ctx.strokeStyle = "#1484ff12";

  for (let x = 0; x < canvas.width; x += 50) {

    ctx.beginPath();

    ctx.moveTo(x, 0);
    ctx.lineTo(x, canvas.height);

    ctx.stroke();

  }

  for (let y = 60; y < canvas.height; y += 50) {

    ctx.beginPath();

    ctx.moveTo(0, y);
    ctx.lineTo(canvas.width, y);

    ctx.stroke();

  }


  /* BULLETS */

  for (const bullet of bullets) {

    ctx.fillStyle =
      weapon === 3
        ? "#ffffff"
        : "#4de8ff";

    ctx.shadowBlur = 15;
    ctx.shadowColor = ctx.fillStyle;

    ctx.beginPath();

    ctx.arc(
      bullet.x,
      bullet.y,
      bullet.size,
      0,
      Math.PI * 2
    );

    ctx.fill();

    ctx.shadowBlur = 0;

  }


  /* ENEMY BULLETS */

  for (const bullet of enemyBullets) {

    ctx.fillStyle = "#ff527c";

    ctx.beginPath();

    ctx.arc(
      bullet.x,
      bullet.y,
      bullet.radius,
      0,
      Math.PI * 2
    );

    ctx.fill();

  }


  /* ENEMIES */

  for (const enemy of enemies) {

    ctx.fillStyle = enemy.color;

    ctx.shadowBlur = 20;
    ctx.shadowColor = enemy.color;

    ctx.beginPath();

    ctx.arc(
      enemy.x,
      enemy.y,
      enemy.radius,
      0,
      Math.PI * 2
    );

    ctx.fill();

    ctx.shadowBlur = 0;


    /* HP BAR */

    const width =
      enemy.radius * 2;

    const hpWidth =
      width * (enemy.hp / enemy.maxHp || 1);

    ctx.fillStyle = "#222";

    ctx.fillRect(
      enemy.x - enemy.radius,
      enemy.y - enemy.radius - 10,
      width,
      4
    );

    ctx.fillStyle = "#42f5a7";

    ctx.fillRect(
      enemy.x - enemy.radius,
      enemy.y - enemy.radius - 10,
      hpWidth,
      4
    );

  }


  /* PLAYER */

  ctx.save();

  ctx.translate(
    player.x,
    player.y
  );

  ctx.fillStyle = "#54c7ff";

  ctx.shadowBlur = 25;
  ctx.shadowColor = "#008cff";

  ctx.beginPath();

  ctx.moveTo(0, -25);

  ctx.lineTo(20, 20);

  ctx.lineTo(0, 12);

  ctx.lineTo(-20, 20);

  ctx.closePath();

  ctx.fill();

  ctx.restore();

  ctx.shadowBlur = 0;


  /* PARTICLES */

  for (const p of particles) {

    ctx.globalAlpha = Math.max(0, p.life * 2);

    ctx.fillStyle = p.color;

    ctx.fillRect(
      p.x,
      p.y,
      4,
      4
    );

  }

  ctx.globalAlpha = 1;

}


/* GAME LOOP */

function loop(time) {

  if (!gameRunning) return;

  const dt =
    Math.min(
      0.033,
      (time - lastTime) / 1000
    );

  lastTime = time;

  update(dt);

  draw();

  requestAnimationFrame(loop);

}


/* START */

startBtn.addEventListener(
  "click",
  () => {

    resetGame();

    gameRunning = true;

    menu.style.display = "none";

    lastTime = performance.now();

    requestAnimationFrame(loop);

  }
);


/* UPGRADE */

upgradeBtn.addEventListener(
  "click",
  () => {

    const price =
      10 + upgradeLevel * 10;

    if (coins >= price) {

      coins -= price;

      upgradeLevel++;

      if (weapon < 3) {
        weapon++;
      }

      updateHUD();

    }

  }
);


/* KEYBOARD */

window.addEventListener(
  "keydown",
  event => {

    keys[event.key] = true;

    if (event.key === "1") {
      weapon = 1;
      updateHUD();
    }

    if (event.key === "2") {
      weapon = 2;
      updateHUD();
    }

    if (event.key === "3") {
      weapon = 3;
      updateHUD();
    }

    if (
      event.code === "Space" &&
      gameRunning
    ) {

      event.preventDefault();

      shoot(
        player.x,
        player.y - 300
      );

    }

  }
);


window.addEventListener(
  "keyup",
  event => {

    keys[event.key] = false;

  }
);


/* MOUSE SHOOT */

canvas.addEventListener(
  "mousedown",
  event => {

    if (!gameRunning) return;

    const rect =
      canvas.getBoundingClientRect();

    const x =
      (event.clientX - rect.left)
      * canvas.width
      / rect.width;

    const y =
      (event.clientY - rect.top)
      * canvas.height
      / rect.height;

    shoot(x, y);

  }
);


updateHUD();

draw();

</script>

</body>
</html>
 


