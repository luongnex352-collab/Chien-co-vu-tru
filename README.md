<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Chiến Cơ Vũ Trụ - Vòng Quay & Shop</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; touch-action: none; }
    body {
      background: #070b19;
      color: #fff;
      font-family: system-ui, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
      gap: 8px;
    }
    #hud {
      width: 100%;
      max-width: 410px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      padding: 6px 10px;
      font-size: 13px;
      font-weight: 700;
      background: rgba(20, 32, 66, 0.85);
      border-radius: 8px;
    }
    .hud-btn {
      padding: 4px 8px;
      font-size: 12px;
      font-weight: 700;
      border: 1px solid #4d7cff;
      border-radius: 6px;
      background: #142247;
      color: #fff;
      cursor: pointer;
    }
    .hud-btn.spin {
      background: linear-gradient(135deg, #ff9f1c, #ff595e);
      border-color: #ffd166;
    }
    .hud-btn.shop {
      background: #1d6f42;
      border-color: #4ef2a1;
    }
    canvas#game {
      background: radial-gradient(circle at top, #15254d, #070b19 75%);
      border: 1px solid #28407a;
      border-radius: 10px;
      max-width: 96vw;
      max-height: 66vh;
    }
    #controls {
      width: 100%;
      max-width: 410px;
      display: flex;
      gap: 12px;
      padding: 0 8px;
    }
    .ctrl-btn {
      flex: 1;
      padding: 12px 0;
      font-size: 20px;
      font-weight: 700;
      border: 1px solid #3c5ca8;
      border-radius: 10px;
      background: #111c3a;
      color: #fff;
      user-select: none;
    }
    .ctrl-btn:active { background: #264285; }

    /* Modal chung */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(4, 7, 18, 0.86);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 20;
      padding: 16px;
    }
    .modal-box {
      width: 100%;
      max-width: 350px;
      background: #0d1630;
      border: 1px solid #4d7cff;
      border-radius: 14px;
      padding: 16px;
      text-align: center;
    }
    .wheel-wrap {
      position: relative;
      width: 230px;
      height: 230px;
      margin: 12px auto;
    }
    .pointer {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 11px solid transparent;
      border-right: 11px solid transparent;
      border-top: 22px solid #ffd166;
      z-index: 5;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.7));
    }
    canvas#wheelCanvas {
      width: 230px;
      height: 230px;
      border-radius: 50%;
      transition: transform 3.2s cubic-bezier(0.17, 0.89, 0.25, 1);
    }
    .status-text {
      min-height: 22px;
      margin: 8px 0;
      font-size: 13px;
      font-weight: 700;
      color: #4ef2a1;
    }
    .shop-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #142247;
      border: 1px solid #2e488a;
      border-radius: 10px;
      padding: 10px 12px;
      margin-top: 8px;
      text-align: left;
      font-size: 13px;
    }
    .modal-actions {
      display: flex;
      gap: 8px;
      justify-content: center;
      margin-top: 12px;
    }
    .action-btn {
      padding: 7px 14px;
      border: none;
      border-radius: 8px;
      font-weight: 700;
      font-size: 13px;
      color: #fff;
      background: #4d7cff;
      cursor: pointer;
    }
    .action-btn.secondary { background: #26355e; }
    .action-btn:disabled { opacity: 0.45; cursor: not-allowed; }

    #msg {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(10, 16, 34, 0.95);
      border: 1px solid #4d7cff;
      padding: 20px 24px;
      border-radius: 12px;
      text-align: center;
      display: none;
      z-index: 15;
    }
    #msg button {
      margin-top: 12px;
      padding: 8px 18px;
      border: none;
      border-radius: 8px;
      background: #4d7cff;
      color: #fff;
      font-weight: 700;
    }
  </style>
</head>
<body>
  <div id="hud">
    <span>Điểm: <b id="score">0</b></span>
    <span>Kỷ lục: <b id="best">0</b></span>
    <span>Tiền: <b id="money" style="color:#ffd166;">0$</b></span>
    <span>Mạng: <b id="lives">3</b></span>
    <button class="hud-btn spin" id="openWheelBtn" onclick="openWheel()">🎡 Quay (<b id="spinsCount">2</b>)</button>
    <button class="hud-btn shop" onclick="openShop()">🛒 Shop</button>
    <button class="hud-btn" id="skinBtn" onclick="toggleSkin()">Skin: Thường</button>
    <button class="hud-btn" id="soundBtn" onclick="toggleSound()">🔊</button>
  </div>

  <canvas id="game" width="380" height="480"></canvas>

  <div id="controls">
    <button class="ctrl-btn" id="btnLeft">◀</button>
    <button class="ctrl-btn" id="btnRight">▶</button>
  </div>

  <div id="msg">
    <div id="msgText">Hết mạng!</div>
    <button onclick="resetGame()">Chơi lại</button>
  </div>

  <!-- Modal Vòng Quay -->
  <div id="wheelModal" class="modal-overlay">
    <div class="modal-box">
      <h3>Vòng Quay May Mắn</h3>
      <div style="font-size:12px; color:#9fb3e8; margin-top:2px;">
        Lượt quay còn: <b id="modalSpins" style="color:#ffd166;">2</b> (Đạt mỗi 200 điểm +1 lượt)
      </div>
      <div class="wheel-wrap">
        <div class="pointer"></div>
        <canvas id="wheelCanvas" width="230" height="230"></canvas>
      </div>
      <div id="wheelResult" class="status-text">Nhấn Quay để thử vận may!</div>
      <div class="modal-actions">
        <button class="action-btn" id="spinBtn" onclick="startSpin()">Quay ngay</button>
        <button class="action-btn secondary" onclick="closeModal('wheelModal')">Đóng</button>
      </div>
    </div>
  </div>

  <!-- Modal Shop -->
  <div id="shopModal" class="modal-overlay">
    <div class="modal-box">
      <h3>Cửa Hàng Nâng Cấp</h3>
      <div style="font-size:12px; color:#ffd166; margin-top:2px;">
        Số dư hiện tại: <b id="shopMoney">0$</b>
      </div>

      <div class="shop-item">
        <div>
          <b>❤️ +1 Mạng sống</b><br>
          <span style="font-size:11px; color:#9fb3e8;">Tối đa 5 mạng</span>
        </div>
        <button class="action-btn" onclick="buyItem('life')">500$</button>
      </div>

      <div class="shop-item">
        <div>
          <b>⚡ Đạn Đôi (10s)</b><br>
          <span style="font-size:11px; color:#9fb3e8;">Bắn 2 tia đạn cực mạnh</span>
        </div>
        <button class="action-btn" onclick="buyItem('double')">800$</button>
      </div>

      <div class="shop-item">
        <div>
          <b>🎡 +1 Lượt Quay</b><br>
          <span style="font-size:11px; color:#9fb3e8;">Thử vận may trúng 10000$</span>
        </div>
        <button class="action-btn" onclick="buyItem('spin')">1200$</button>
      </div>

      <div id="shopResult" class="status-text"></div>
      <div class="modal-actions">
        <button class="action-btn secondary" onclick="closeModal('shopModal')">Quay lại game</button>
      </div>
    </div>
  </div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const bestEl = document.getElementById("best");
    const moneyEl = document.getElementById("money");
    const livesEl = document.getElementById("lives");
    const spinsCountEl = document.getElementById("spinsCount");
    const modalSpinsEl = document.getElementById("modalSpins");
    const shopMoneyEl = document.getElementById("shopMoney");
    const soundBtn = document.getElementById("soundBtn");
    const skinBtn = document.getElementById("skinBtn");
    const msgEl = document.getElementById("msg");
    const msgTextEl = document.getElementById("msgText");

    const BEST_KEY = "chien_co_vu_tru_best";
    const MONEY_KEY = "chien_co_vu_tru_money";
    const SPINS_KEY = "chien_co_vu_tru_spins";
    const SKIN_UNLOCK_KEY = "chien_co_vu_tru_color_skin_unlocked";
    const SKIN_USE_KEY = "chien_co_vu_tru_use_color_skin";

    let bestScore = Number(localStorage.getItem(BEST_KEY) || 0);
    let money = Number(localStorage.getItem(MONEY_KEY) || 0);
    let spins = localStorage.getItem(SPINS_KEY) === null ? 2 : Number(localStorage.getItem(SPINS_KEY));
    let colorSkinUnlocked = localStorage.getItem(SKIN_UNLOCK_KEY) === "1";
    let useColorSkin = colorSkinUnlocked && localStorage.getItem(SKIN_USE_KEY) === "1";

    bestEl.textContent = bestScore;

    function syncWalletUI() {
      localStorage.setItem(MONEY_KEY, String(money));
      localStorage.setItem(SPINS_KEY, String(spins));
      localStorage.setItem(SKIN_UNLOCK_KEY, colorSkinUnlocked ? "1" : "0");
      localStorage.setItem(SKIN_USE_KEY, useColorSkin ? "1" : "0");
      moneyEl.textContent = money + "$";
      shopMoneyEl.textContent = money + "$";
      spinsCountEl.textContent = spins;
      modalSpinsEl.textContent = spins;
      skinBtn.textContent = colorSkinUnlocked && useColorSkin ? "Skin: Màu sắc" : "Skin: Thường";
    }
    syncWalletUI();

    function toggleSkin() {
      if (!colorSkinUnlocked) {
        openWheel();
        document.getElementById("wheelResult").textContent = "Quay ô Skin Màu (10%) để mở khóa!";
        return;
      }
      useColorSkin = !useColorSkin;
      syncWalletUI();
    }

    let soundOn = true;
    let audioCtx = null;

    function playTone(freq, duration, type = "square", gainVal = 0.04) {
      if (!soundOn) return;
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.value = freq;
      gain.gain.value = gainVal;
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + duration);
    }

    function toggleSound() {
      soundOn = !soundOn;
      soundBtn.textContent = soundOn ? "🔊" : "🔇";
    }

    // --- VÒNG QUAY 4 Ô ---
    const segments = [
      { id: "100", label: "100$", weight: 0.40, color: "#2b6cb0" },
      { id: "1000", label: "1000$", weight: 0.40, color: "#2f855a" },
      { id: "skin", label: "Skin Màu", weight: 0.10, color: "#805ad5" },
      { id: "10000", label: "10000$", weight: 0.10, color: "#d69e2e" }
    ];

    const wheelCanvas = document.getElementById("wheelCanvas");
    const wctx = wheelCanvas.getContext("2d");
    const spinBtn = document.getElementById("spinBtn");
    const wheelResult = document.getElementById("wheelResult");
    const shopResult = document.getElementById("shopResult");
    let currentRotation = 0;
    let isSpinning = false;
    let isPaused = false;

    function drawWheel() {
      const cx = wheelCanvas.width / 2;
      const cy = wheelCanvas.height / 2;
      const r = cx - 4;
      const slice = (Math.PI * 2) / segments.length;

      wctx.clearRect(0, 0, wheelCanvas.width, wheelCanvas.height);
      segments.forEach((seg, i) => {
        const start = i * slice - Math.PI / 2;
        const end = start + slice;

        wctx.beginPath();
        wctx.moveTo(cx, cy);
        wctx.arc(cx, cy, r, start, end);
        wctx.closePath();
        wctx.fillStyle = seg.color;
        wctx.fill();
        wctx.lineWidth = 2;
        wctx.strokeStyle = "#070b19";
        wctx.stroke();

        wctx.save();
        wctx.translate(cx, cy);
        wctx.rotate(start + slice / 2);
        wctx.textAlign = "right";
        wctx.fillStyle = "#fff";
        wctx.font = "bold 14px system-ui, sans-serif";
        wctx.fillText(seg.label, r - 14, 5);
        wctx.restore();
      });
    }
    drawWheel();

    function pickWeightedIndex() {
      const roll = Math.random();
      let acc = 0;
      for (let i = 0; i < segments.length; i++) {
        acc += segments[i].weight;
        if (roll < acc) return i;
      }
      return 0;
    }

    function openWheel() {
      if (isSpinning) return;
      isPaused = true;
      syncWalletUI();
      spinBtn.disabled = spins <= 0;
      wheelResult.textContent = spins > 0 ? "Nhấn Quay để thử vận may!" : "Hết lượt! Đạt 200 điểm hoặc vào Shop mua lượt.";
      document.getElementById("wheelModal").style.display = "flex";
    }

    function openShop() {
      if (isSpinning) return;
      isPaused = true;
      syncWalletUI();
      shopResult.textContent = "";
      document.getElementById("shopModal").style.display = "flex";
    }

    function closeModal(id) {
      if (isSpinning) return;
      document.getElementById(id).style.display = "none";
      if (isPaused) {
        isPaused = false;
        if (!gameOver) requestAnimationFrame(loop);
      }
    }

    function buyItem(type) {
      if (type === "life") {
        if (money < 500) { shopResult.textContent = "Không đủ 500$!"; return; }
        if (lives >= 5) { shopResult.textContent = "Mạng đã đạt tối đa (5)!"; return; }
        money -= 500;
        lives += 1;
        livesEl.textContent = lives;
        shopResult.textContent = "Đã mua +1 Mạng!";
      } else if (type === "double") {
        if (money < 800) { shopResult.textContent = "Không đủ 800$!"; return; }
        money -= 800;
        doubleShotTimer = 600;
        shopResult.textContent = "Đã kích hoạt Đạn Đôi 10 giây!";
      } else if (type === "spin") {
        if (money < 1200) { shopResult.textContent = "Không đủ 1200$!"; return; }
        money -= 1200;
        spins += 1;
        shopResult.textContent = "Đã mua +1 Lượt Quay!";
      }
      playTone(760, 0.12, "triangle", 0.04);
      syncWalletUI();
    }

    function startSpin() {
      if (isSpinning || spins <= 0) return;
      spins -= 1;
      syncWalletUI();
      isSpinning = true;
      spinBtn.disabled = true;
      wheelResult.textContent = "Đang quay...";
      playTone(520, 0.12, "triangle", 0.04);

      const chosenIdx = pickWeightedIndex();
      const seg = segments[chosenIdx];
      const sliceDeg = 360 / segments.length;

      const centerAngle = chosenIdx * sliceDeg + sliceDeg / 2;
      const jitter = (Math.random() - 0.5) * (sliceDeg * 0.5);
      const targetMod = (360 - ((centerAngle + jitter) % 360)) % 360;
      const currentMod = ((currentRotation % 360) + 360) % 360;
      let delta = targetMod - currentMod;
      if (delta < 0) delta += 360;

      currentRotation += 360 * 6 + delta;
      wheelCanvas.style.transform = `rotate(${currentRotation}deg)`;

      setTimeout(() => {
        if (seg.id === "100") {
          money += 100;
          wheelResult.textContent = "Chúc mừng! Trúng 100$ (40%)";
        } else if (seg.id === "1000") {
          money += 1000;
          wheelResult.textContent = "Chúc mừng! Trúng 1000$ (40%)";
        } else if (seg.id === "skin") {
          colorSkinUnlocked = true;
          useColorSkin = true;
          wheelResult.textContent = "Tuyệt vời! Mở khóa Skin Màu Sắc (10%)";
        } else if (seg.id === "10000") {
          money += 10000;
          wheelResult.textContent = "NỔ LỚN! Trúng 10000$ (10%)";
        }
        syncWalletUI();
        playTone(880, 0.18, "triangle", 0.05);
        isSpinning = false;
        spinBtn.disabled = spins <= 0;
      }, 3250);
    }

    // --- GAME LOGIC ---
    let player, bullets, enemies, powerups, stars, score, lives, gameOver, frame, doubleShotTimer, nextSpinMilestone;
    let moveLeft = false, moveRight = false;

    function resetGame() {
      player = { x: canvas.width / 2, y: canvas.height - 46, w: 34, h: 38 };
      bullets = [];
      enemies = [];
      powerups = [];
      stars = Array.from({ length: 35 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        s: 1 + Math.random() * 2,
        v: 1 + Math.random() * 2
      }));
      score = 0;
      nextSpinMilestone = 200;
      lives = 3;
      doubleShotTimer = 0;
      gameOver = false;
      isPaused = false;
      frame = 0;
      scoreEl.textContent = score;
      livesEl.textContent = lives;
      msgEl.style.display = "none";
      requestAnimationFrame(loop);
    }

    function moveToClientX(clientX) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = canvas.width / rect.width;
      const x = (clientX - rect.left) * scaleX;
      player.x = Math.max(player.w / 2, Math.min(canvas.width - player.w / 2, x));
    }

    canvas.addEventListener("touchmove", (e) => {
      if (e.touches[0]) moveToClientX(e.touches[0].clientX);
    }, { passive: false });

    canvas.addEventListener("mousemove", (e) => {
      if (e.buttons === 1) moveToClientX(e.clientX);
    });

    function bindHold(btn, setFlag) {
      btn.addEventListener("pointerdown", () => setFlag(true));
      ["pointerup", "pointerleave", "pointercancel"].forEach((ev) =>
        btn.addEventListener(ev, () => setFlag(false))
      );
    }
    bindHold(document.getElementById("btnLeft"), (v) => (moveLeft = v));
    bindHold(document.getElementById("btnRight"), (v) => (moveRight = v));

    window.addEventListener("keydown", (e) => {
      if (e.key === "ArrowLeft" || e.key === "a") moveLeft = true;
      if (e.key === "ArrowRight" || e.key === "d") moveRight = true;
    });
    window.addEventListener("keyup", (e) => {
      if (e.key === "ArrowLeft" || e.key === "a") moveLeft = false;
      if (e.key === "ArrowRight" || e.key === "d") moveRight = false;
    });

    function updateScore(add) {
      score += add;
      scoreEl.textContent = score;
      if (score >= nextSpinMilestone) {
        spins += 1;
        nextSpinMilestone += 200;
        syncWalletUI();
        playTone(980, 0.14, "triangle", 0.05);
      }
      if (score > bestScore) {
        bestScore = score;
        bestEl.textContent = bestScore;
        localStorage.setItem(BEST_KEY, String(bestScore));
      }
    }

    function getPlayerColor() {
      if (useColorSkin) {
        const hue = (frame * 4) % 360;
        return `hsl(${hue}, 95%, 60%)`;
      }
      return doubleShotTimer > 0 ? "#4ef2a1" : "#56ccf2";
    }

    function loop() {
      if (gameOver || isPaused) return;
      frame++;
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = "rgba(255,255,255,0.65)";
      stars.forEach((st) => {
        st.y += st.v;
        if (st.y > canvas.height) { st.y = 0; st.x = Math.random() * canvas.width; }
        ctx.fillRect(st.x, st.y, st.s, st.s);
      });

      if (moveLeft) player.x -= 5;
      if (moveRight) player.x += 5;
      player.x = Math.max(player.w / 2, Math.min(canvas.width - player.w / 2, player.x));

      if (doubleShotTimer > 0) doubleShotTimer--;

      if (frame % 14 === 0) {
        if (doubleShotTimer > 0) {
          bullets.push({ x: player.x - 10, y: player.y - 12, r: 4, vy: -7.5 });
          bullets.push({ x: player.x + 10, y: player.y - 12, r: 4, vy: -7.5 });
        } else {
          bullets.push({ x: player.x, y: player.y - player.h / 2, r: 4, vy: -7.5 });
        }
        playTone(680, 0.04, "square", 0.025);
      }

      const spawnInterval = Math.max(22, 42 - Math.floor(score / 120));
      if (frame % spawnInterval === 0) {
        enemies.push({
          x: 24 + Math.random() * (canvas.width - 48),
          y: -20,
          r: 16,
          vy: 2.3 + Math.min(3.5, score / 160)
        });
      }

      ctx.fillStyle = getPlayerColor();
      ctx.beginPath();
      ctx.moveTo(player.x, player.y - player.h / 2);
      ctx.lineTo(player.x - player.w / 2, player.y + player.h / 2);
      ctx.lineTo(player.x + player.w / 2, player.y + player.h / 2);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = "#ffd166";
      bullets.forEach((b) => {
       
