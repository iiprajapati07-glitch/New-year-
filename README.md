<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Interactive Electric Field Visualizer</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { background-color: #0d1117; color: #f0f6fc; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; overflow: hidden; }
    #ui-container {
      position: absolute; top: 15px; left: 15px; z-index: 10;
      background: rgba(22, 27, 34, 0.85); backdrop-filter: blur(8px);
      padding: 12px 16px; border-radius: 10px; border: 1px solid #30363d;
      display: flex; gap: 8px; flex-wrap: wrap; align-items: center;
      box-shadow: 0 4px 12px rgba(0,0,0,0.5);
    }
    button {
      background: #21262d; color: #c9d1d9; border: 1px solid #30363d;
      padding: 6px 12px; border-radius: 6px; font-weight: 600; cursor: pointer;
      font-size: 13px; transition: all 0.2s ease;
    }
    button:hover { background: #30363d; color: #fff; border-color: #8b949e; }
    button.active { background: #238636; border-color: #2ea043; color: white; }
    canvas { display: block; width: 100vw; height: 100vh; cursor: crosshair; }
  </style>
</head>
<body>

  <div id="ui-container">
    <button onclick="addCharge(1)">+ Pos Charge</button>
    <button onclick="addCharge(-1)">- Neg Charge</button>
    <button onclick="toggleVectors()" id="vecBtn" class="active">Vectors: ON</button>
    <button onclick="toggleMotion()" id="motionBtn">Auto-Motion: OFF</button>
    <button onclick="clearCharges()">Clear All</button>
  </div>

  <canvas id="fieldCanvas"></canvas>

  <script>
    const canvas = document.getElementById('fieldCanvas');
    const ctx = canvas.getContext('2d');
    
    let width, height;
    let charges = [];
    let showVectors = true;
    let autoMotion = false;
    let draggedCharge = null;

    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);

    function addCharge(q) {
      charges.push({
        x: width / 2 + (Math.random() - 0.5) * 200,
        y: height / 2 + (Math.random() - 0.5) * 200,
        vx: (Math.random() - 0.5) * 2,
        vy: (Math.random() - 0.5) * 2,
        q: q,
        radius: 16
      });
    }

    function clearCharges() { charges = []; }

    function toggleVectors() {
      showVectors = !showVectors;
      const btn = document.getElementById('vecBtn');
      btn.classList.toggle('active', showVectors);
      btn.innerText = `Vectors: ${showVectors ? 'ON' : 'OFF'}`;
    }

    function toggleMotion() {
      autoMotion = !autoMotion;
      const btn = document.getElementById('motionBtn');
      btn.classList.toggle('active', autoMotion);
      btn.innerText = `Auto-Motion: ${autoMotion ? 'ON' : 'OFF'}`;
    }

    function calculateField(x, y) {
      let Ex = 0, Ey = 0;
      const k = 10000;
      for (let c of charges) {
        let dx = x - c.x;
        let dy = y - c.y;
        let r2 = dx * dx + dy * dy;
        let r = Math.sqrt(r2);
        if (r < 15) r = 15;
        let E = (k * c.q) / (r * r);
        Ex += E * (dx / r);
        Ey += E * (dy / r);
      }
      return { Ex, Ey, mag: Math.sqrt(Ex * Ex + Ey * Ey) };
    }

    function updatePhysics() {
      if (!autoMotion) return;
      
      const k = 50;
      for (let i = 0; i < charges.length; i++) {
        if (charges[i] === draggedCharge) continue;
        let fx = 0, fy = 0;

        for (let j = 0; j < charges.length; j++) {
          if (i === j) continue;
          let dx = charges[i].x - charges[j].x;
          let dy = charges[i].y - charges[j].y;
          let r2 = dx * dx + dy * dy;
          let r = Math.sqrt(r2);
          if (r < 30) r = 30;

          let force = (k * charges[i].q * charges[j].q) / (r * r);
          fx += force * (dx / r);
          fy += force * (dy / r);
        }

        charges[i].vx = (charges[i].vx + fx) * 0.95;
        charges[i].vy = (charges[i].vy + fy) * 0.95;

        charges[i].x += charges[i].vx;
        charges[i].y += charges[i].vy;

        if (charges[i].x < 20 || charges[i].x > width - 20) charges[i].vx *= -1;
        if (charges[i].y < 20 || charges[i].y > height - 20) charges[i].vy *= -1;
      }
    }

    function render() {
      updatePhysics();

      ctx.fillStyle = '#0d1117';
      ctx.fillRect(0, 0, width, height);

      if (showVectors && charges.length > 0) {
        const spacing = 32;
        for (let x = spacing / 2; x < width; x += spacing) {
          for (let y = spacing / 2; y < height; y += spacing) {
            let f = calculateField(x, y);
            if (f.mag === 0) continue;

            let angle = Math.atan2(f.Ey, f.Ex);
            let len = Math.min(spacing * 0.75, f.mag * 1.5);

            ctx.save();
            ctx.translate(x, y);
            ctx.rotate(angle);
            ctx.strokeStyle = `hsla(${Math.max(0, 240 - f.mag * 15)}, 85%, 60%, 0.65)`;
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(0, 0);
            ctx.lineTo(len, 0);
            ctx.stroke();

            ctx.beginPath();
            ctx.moveTo(len, 0);
            ctx.lineTo(len - 4, -3);
            ctx.lineTo(len - 4, 3);
            ctx.fillStyle = `hsla(${Math.max(0, 240 - f.mag * 15)}, 85%, 60%, 0.65)`;
            ctx.fill();
            ctx.restore();
          }
        }
      }

      for (let c of charges) {
        ctx.beginPath();
        ctx.arc(c.x, c.y, c.radius, 0, Math.PI * 2);
        ctx.fillStyle = c.q > 0 ? '#f85149' : '#58a6ff';
        ctx.fill();
        ctx.lineWidth = 3;
        ctx.strokeStyle = '#ffffff';
        ctx.stroke();

        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 18px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(c.q > 0 ? '+' : '−', c.x, c.y);
      }

      requestAnimationFrame(render);
    }

    function handlePointerDown(e) {
      const rect = canvas.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;

      for (let c of charges) {
        if (Math.hypot(x - c.x, y - c.y) < c.radius + 8) {
          draggedCharge = c;
          break;
        }
      }
    }

    function handlePointerMove(e) {
      if (draggedCharge) {
        const rect = canvas.getBoundingClientRect();
        draggedCharge.x = e.clientX - rect.left;
        draggedCharge.y = e.clientY - rect.top;
        draggedCharge.vx = 0;
        draggedCharge.vy = 0;
      }
    }

    function handlePointerUp() { draggedCharge = null; }

    canvas.addEventListener('mousedown', handlePointerDown);
    canvas.addEventListener('mousemove', handlePointerMove);
    window.addEventListener('mouseup', handlePointerUp);

    canvas.addEventListener('touchstart', (e) => handlePointerDown(e.touches[0]));
    canvas.addEventListener('touchmove', (e) => handlePointerMove(e.touches[0]));
    window.addEventListener('touchend', handlePointerUp);

    resize();
    addCharge(1);
    addCharge(-1);
    requestAnimationFrame(render);
  </script>
</body>
</html>
