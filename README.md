# new_start
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <title>星空流星螢幕保護程式</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      background: black;
      overflow: hidden;
      height: 100%;
      width: 100%;
    }
    canvas {
      display: block;
      background: radial-gradient(circle at top, #222 0, #000 60%);
    }
  </style>
</head>
<body>
  <canvas id="sky"></canvas>

  <script>
    const canvas = document.getElementById("sky");
    const ctx = canvas.getContext("2d");

    let stars = [];
    let meteors = [];
    let bigDipper = [];
    let orion = [];
    let milkyClouds = [];

    const bigDipperPattern = [
      { x: 0.12, y: 0.18 },
      { x: 0.18, y: 0.20 },
      { x: 0.24, y: 0.23 },
      { x: 0.30, y: 0.26 },
      { x: 0.40, y: 0.28 },
      { x: 0.47, y: 0.32 },
      { x: 0.54, y: 0.36 }
    ];

    const orionPattern = [
      { x: 0.65, y: 0.45 },
      { x: 0.75, y: 0.46 },
      { x: 0.70, y: 0.52 },
      { x: 0.63, y: 0.60 },
      { x: 0.77, y: 0.60 },
      { x: 0.66, y: 0.54 },
      { x: 0.70, y: 0.56 },
      { x: 0.74, y: 0.58 }
    ];

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      createStars();
      createConstellations();
      console.assert(canvas.width > 0 && canvas.height > 0, "Canvas size should be positive");
    }

    window.addEventListener("resize", resize);
    resize();

    function createStars() {
      const starCount = Math.floor((canvas.width * canvas.height) / 6000);
      stars = [];
      for (let i = 0; i < starCount; i++) {
        stars.push({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          r: Math.random() * 1.2 + 0.3,
          twinkleSpeed: Math.random() * 0.03 + 0.01,
          twinklePhase: Math.random() * Math.PI * 2,
          shape: randomStarShape()
        });
      }
      createMilkyWay();
    }

    function createMilkyWay() {
      milkyClouds = [];
      const width = canvas.width;
      const height = canvas.height;
      const tilt = -0.35;
      const bandHalfThickness = height * 0.22;
      const baseCount = 90 + Math.floor((width * height) / 450000);
      for (let i = 0; i < baseCount; i++) {
        const x = Math.random() * width;
        const y = Math.random() * height;
        const cx = x - width / 2;
        const cy = y - height / 2;
        const rx = cx * Math.cos(tilt) - cy * Math.sin(tilt);
        const ry = cx * Math.sin(tilt) + cy * Math.cos(tilt);
        const dist = Math.abs(ry);
        if (dist < bandHalfThickness) {
          const t = 1 - dist / bandHalfThickness;
          const radius = (height * 0.06 + Math.random() * height * 0.08) * (0.5 + Math.random() * 0.5) * (0.4 + 0.6 * t);
          const alpha = (0.04 + 0.16 * Math.random()) * (0.4 + 0.6 * t);
          milkyClouds.push({ x, y, radius, alpha });
        }
      }
      const extraStars = Math.floor((width * height) / 90000);
      for (let i = 0; i < extraStars; i++) {
        const x = Math.random() * width;
        const y = Math.random() * height;
        const cx = x - width / 2;
        const cy = y - height / 2;
        const rx = cx * Math.cos(tilt) - cy * Math.sin(tilt);
        const ry = cx * Math.sin(tilt) + cy * Math.cos(tilt);
        if (Math.abs(ry) < bandHalfThickness) {
          stars.push({
            x,
            y,
            r: Math.random() * 1.3 + 0.4,
            twinkleSpeed: Math.random() * 0.025 + 0.01,
            twinklePhase: Math.random() * Math.PI * 2,
            shape: randomStarShape()
          });
        }
      }
    }

    function randomStarShape() {
      const roll = Math.random();
      if (roll < 0.6) return "dot";
      if (roll < 0.85) return "cross";
      return "star";
    }

    console.assert(["dot", "cross", "star"].includes(randomStarShape()), "randomStarShape should return a valid type");

    function createConstellations() {
      bigDipper = createConstellationPattern(bigDipperPattern, 1.8, 0.8);
      orion = createConstellationPattern(orionPattern, 1.8, 0.8);
    }

    function createConstellationPattern(pattern, radiusBase, radiusVar) {
      const list = [];
      for (const p of pattern) {
        list.push({
          x: p.x * canvas.width,
          y: p.y * canvas.height,
          r: radiusBase + Math.random() * radiusVar,
          twinkleSpeed: Math.random() * 0.02 + 0.01,
          twinklePhase: Math.random() * Math.PI * 2,
          shape: randomStarShape()
        });
      }
      return list;
    }

    function spawnInitialMeteors() {
      const count = Math.floor(Math.random() * 2) + 1;
      for (let i = 0; i < count; i++) {
        spawnMeteor();
      }
    }

    function drawStars(time) {
      drawMilkyWayClouds();
      drawStarList(stars, time, 1);
      drawStarList(bigDipper, time, 1);
      drawStarList(orion, time, 1);
    }

    function drawMilkyWayClouds() {
      if (!milkyClouds.length) return;
      ctx.save();
      for (const c of milkyClouds) {
        const grad = ctx.createRadialGradient(c.x, c.y, 0, c.x, c.y, c.radius);
        grad.addColorStop(0, `rgba(255,255,255,${c.alpha})`);
        grad.addColorStop(1, "rgba(255,255,255,0)");
        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(c.x, c.y, c.radius, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();
    }

    function drawStarList(list, time, brightnessScale) {
      for (const s of list) {
        const twinkle = (Math.sin(time * s.twinkleSpeed + s.twinklePhase) + 1) / 2;
        const alpha = Math.min((0.25 + twinkle * 0.5) * brightnessScale, 0.9);
        const coreRadius = s.r;
        const glowRadius = coreRadius * 1.8;

        ctx.save();
        ctx.translate(s.x, s.y);

        const grad = ctx.createRadialGradient(0, 0, 0, 0, 0, glowRadius);
        grad.addColorStop(0, `rgba(255,255,255,${alpha})`);
        grad.addColorStop(0.2, `rgba(255,255,255,${alpha * 0.4})`);
        grad.addColorStop(1, "rgba(255,255,255,0)");

        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(0, 0, glowRadius, 0, Math.PI * 2);
        ctx.fill();

        const brightnessFactor = twinkle;
        if (brightnessFactor > 0.6) {
          const spikeAlpha = alpha * (0.3 + 0.7 * brightnessFactor);
          const spikeLen = glowRadius * (0.8 + 1.6 * brightnessFactor);
          ctx.strokeStyle = `rgba(255,255,255,${spikeAlpha})`;
          ctx.lineWidth = 0.8 + 0.4 * brightnessFactor;
          ctx.beginPath();
          ctx.moveTo(-spikeLen, 0);
          ctx.lineTo(spikeLen, 0);
          ctx.moveTo(0, -spikeLen);
          ctx.lineTo(0, spikeLen);
          ctx.stroke();
        }

        ctx.restore();
      }
    }

    function spawnMeteor() {
      const fromTop = Math.random() < 0.5;
      let x;
      let y;

      if (fromTop) {
        x = Math.random() * canvas.width * 1.2 - canvas.width * 0.1;
        y = -20;
      } else {
        x = -20;
        y = Math.random() * canvas.height * 0.5;
      }

      const speed = Math.random() * 8 + 10;
      const angle = (Math.random() * 20 + 20) * (Math.PI / 180);

      meteors.push({
        x,
        y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        length: Math.random() * 120 + 80,
        life: 0,
        maxLife: Math.random() * 500 + 600,
        width: Math.random() * 2 + 1.5,
        brightness: Math.random() * 0.5 + 0.5
      });
    }

    let lastTime = 0;
    let meteorTimer = 0;
    let nextMeteorInterval = randomMeteorInterval();
    const MS_PER_FRAME = 16.67;

    function randomMeteorInterval() {
      return Math.random() * 4000 + 1000;
    }

    console.assert(typeof randomMeteorInterval === "function", "randomMeteorInterval should be defined");
    const _testInterval = randomMeteorInterval();
    console.assert(_testInterval >= 1000 && _testInterval <= 5000, "randomMeteorInterval range test failed");
    console.assert(typeof drawStarList === "function", "drawStarList should be a function");

    function update(timestamp) {
      if (!lastTime) lastTime = timestamp;
      const dt = timestamp - lastTime;
      lastTime = timestamp;

      ctx.clearRect(0, 0, canvas.width, canvas.height);

      drawStars(timestamp * 0.001);
      updateMeteors(dt);

      meteorTimer += dt;
      if (meteorTimer > nextMeteorInterval) {
        const count = Math.random() < 0.7 ? 1 : Math.floor(Math.random() * 3) + 2;
        for (let i = 0; i < count; i++) {
          spawnMeteor();
        }
        meteorTimer = 0;
        nextMeteorInterval = randomMeteorInterval();
      }

      requestAnimationFrame(update);
    }

    function updateMeteors(dt) {
      const alive = [];
      for (const m of meteors) {
        m.life += dt;
        m.x += m.vx * (dt / MS_PER_FRAME);
        m.y += m.vy * (dt / MS_PER_FRAME);

        if (
          m.x < -200 ||
          m.y < -200 ||
          m.x > canvas.width + 200 ||
          m.y > canvas.height + 200 ||
          m.life > m.maxLife
        ) {
          continue;
        }

        drawMeteor(m);
        alive.push(m);
      }
      meteors = alive;
    }

    function drawMeteor(m) {
      const angle = Math.atan2(m.vy, m.vx);
      const tailLength = m.length;

      const tailX = m.x - Math.cos(angle) * tailLength;
      const tailY = m.y - Math.sin(angle) * tailLength;

      const alphaHead = 0.9 * m.brightness;
      const alphaTail = 0;

      const grad = ctx.createLinearGradient(m.x, m.y, tailX, tailY);
      grad.addColorStop(0, `rgba(255, 255, 255, ${alphaHead})`);
      grad.addColorStop(1, `rgba(255, 255, 255, ${alphaTail})`);

      ctx.save();
      ctx.beginPath();
      ctx.strokeStyle = grad;
      ctx.lineWidth = m.width;
      ctx.lineCap = "round";
      ctx.moveTo(m.x, m.y);
      ctx.lineTo(tailX, tailY);
      ctx.stroke();
      ctx.restore();
    }

    spawnInitialMeteors();
    requestAnimationFrame(update);
  </script>
</body>
</html>
