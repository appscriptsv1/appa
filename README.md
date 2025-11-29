<!DOCTYPE html>
<html>
<head>
  <title>My Arc Game</title>
  <style>
    body {
      margin: 0;
      background: #111;
      color: #fff;
      text-align: center;
      font-family: Arial, sans-serif;
    }
    canvas {
      display: block;
      margin: 20px auto;
      background: #222;
      border: 2px solid #fff;
    }
    #score {
      font-size: 24px;
    }
  </style>
</head>
<body>
  <h1>My Arc Game</h1>
  <div id="score">Score: 0</div>
  <canvas id="gameCanvas" width="400" height="600"></canvas>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // Player
    const player = { x: 180, y: 550, width: 40, height: 40, speed: 5 };

    // Enemies
    const enemies = [];
    const enemySpeed = 2;
    const spawnInterval = 2000;

    let score = 0;
    let gameOver = false;

    // Handle input
    const keys = {};
    document.addEventListener('keydown', e => keys[e.key] = true);
    document.addEventListener('keyup', e => keys[e.key] = false);

    // Spawn enemies
    function spawnEnemy() {
      const x = Math.random() * (canvas.width - 30);
      enemies.push({ x: x, y: -30, width: 30, height: 30 });
    }
    setInterval(() => { if (!gameOver) spawnEnemy(); }, spawnInterval);

    function update() {
      if (gameOver) return;

      // Move player
      if (keys['ArrowLeft'] && player.x > 0) player.x -= player.speed;
      if (keys['ArrowRight'] && player.x < canvas.width - player.width) player.x += player.speed;

      // Move enemies
      for (let i = enemies.length - 1; i >= 0; i--) {
        enemies[i].y += enemySpeed;

        // Check collision
        if (
          player.x < enemies[i].x + enemies[i].width &&
          player.x + player.width > enemies[i].x &&
          player.y < enemies[i].y + enemies[i].height &&
          player.y + player.height > enemies[i].y
        ) {
          gameOver = true;
        }

        // Remove off-screen enemies & add score
        if (enemies[i].y > canvas.height) {
          enemies.splice(i, 1);
          score++;
          document.getElementById('score').innerText = 'Score: ' + score;
        }
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Player
      ctx.fillStyle = 'lime';
      ctx.fillRect(player.x, player.y, player.width, player.height);

      // Enemies
      ctx.fillStyle = 'red';
      enemies.forEach(e => ctx.fillRect(e.x, e.y, e.width, e.height));

      if (gameOver) {
        ctx.fillStyle = 'white';
        ctx.font = '40px Arial';
        ctx.fillText('GAME OVER', 80, 300);
      }
    }

    function gameLoop() {
      update();
      draw();
      requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
