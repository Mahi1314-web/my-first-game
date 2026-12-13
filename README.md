<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Shadow Blade: Ninja vs Dinos</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #050811;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #f8fafc;
    }

    #game-wrapper {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #050811;
    }

    canvas {
      display: block;
      border-radius: 18px;
      box-shadow: 0 25px 75px rgba(0, 0, 0, 0.85);
      background: #0d1324;
    }

    #hud {
      position: fixed;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      width: min(94%, 440px);
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
      z-index: 10;
      gap: 8px;
    }

    .score-card {
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid rgba(148, 163, 184, 0.22);
      backdrop-filter: blur(8px);
      padding: 8px 14px;
      border-radius: 14px;
      display: flex;
      gap: 16px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    .stat-col {
      display: flex;
      flex-direction: column;
      line-height: 1.15;
    }

    .stat-label {
      font-size: 9px;
      font-weight: 800;
      letter-spacing: 0.8px;
      color: #94a3b8;
    }

    .stat-num {
      font-size: 16px;
      font-weight: 900;
      font-variant-numeric: tabular-nums;
      color: #f8fafc;
    }

    .hud-right {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .coin-pill {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(251, 191, 36, 0.35);
      border-radius: 999px;
      padding: 6px 12px 6px 7px;
      display: flex;
      align-items: center;
      gap: 7px;
      font-weight: 900;
      font-size: 14px;
      color: #fde047;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    .coin-badge {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: linear-gradient(145deg, #facc15, #d97706);
      color: #451a03;
      font-size: 11px;
      font-weight: 900;
      display: grid;
      place-items: center;
      box-shadow: inset 0 1px 2px rgba(255,255,255,0.6);
    }

    .icon-btn {
      pointer-events: auto;
      width: 36px;
      height: 36px;
      border-radius: 11px;
      border: 1px solid rgba(148, 163, 184, 0.25);
      background: rgba(15, 23, 42, 0.85);
      color: #e2e8f0;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      display: grid;
      place-items: center;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    .icon-btn:active {
      transform: scale(0.94);
    }

    #controls {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%);
      width: min(92%, 440px);
      display: flex;
      justify-content: space-between;
      align-items: center;
      z-index: 15;
      pointer-events: none;
    }

    .ctrl-btn {
      pointer-events: auto;
      width: 104px;
      height: 104px;
      border-radius: 26px;
      border: 2px solid rgba(255, 255, 255, 0.22);
      color: #ffffff;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      font-weight: 900;
      font-size: 12px;
      letter-spacing: 0.8px;
      transition: transform 0.08s ease;
    }

    .ctrl-btn:active {
      transform: scale(0.92);
    }

    .ctrl-symbol {
      font-size: 28px;
      line-height: 1;
    }

    #jump-btn {
      background: linear-gradient(155deg, #3b82f6, #1d4ed8);
      box-shadow: 0 14px 30px rgba(37, 99, 235, 0.45);
    }

    #slash-btn {
      background: linear-gradient(155deg, #fb7185, #e11d48);
      box-shadow: 0 14px 30px rgba(225, 29, 72, 0.45);
    }

    #overlay, #mall-modal {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(5, 8, 16, 0.68);
      backdrop-filter: blur(5px);
      z-index: 25;
      padding: 16px;
    }

    .hidden {
      display: none !important;
    }

    .start-card, .mall-card {
      width: 100%;
      max-width: 390px;
      background: linear-gradient(180deg, rgba(24, 34, 56, 0.96), rgba(14, 21, 36, 0.98));
      border: 1px solid rgba(148, 163, 184, 0.22);
      border-radius: 24px;
      padding: 22px 20px;
      text-align: center;
      box-shadow: 0 28px 70px rgba(0, 0, 0, 0.75);
    }

    .runner-pill {
      display: inline-block;
      background: rgba(244, 63, 94, 0.16);
      border: 1px solid rgba(244, 63, 94, 0.35);
      color: #fda4af;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 1.1px;
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero-title {
      margin: 0;
      font-size: 30px;
      font-weight: 900;
      line-height: 1.08;
      letter-spacing: 0.4px;
      background: linear-gradient(90deg, #facc15, #fb923c, #f43f5e);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-sub {
      margin: 6px 0 18px;
      font-size: 13px;
      color: #cbd5e1;
      font-weight: 500;
    }

    .feature-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 18px;
    }

    .feat-box {
      background: rgba(15, 23, 42, 0.72);
      border: 1px solid rgba(148, 163, 184, 0.16);
      border-radius: 14px;
      padding: 11px 6px;
    }

    .feat-icon {
      width: 34px;
      height: 34px;
      margin: 0 auto 7px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      font-size: 17px;
      font-weight: 900;
    }

    .feat-jump .feat-icon { background: rgba(249, 115, 22, 0.18); color: #fb923c; }
    .feat-slash .feat-icon { background: rgba(34, 197, 94, 0.18); color: #4ade80; }
    .feat-coin .feat-icon { background: rgba(250, 204, 21, 0.18); color: #facc15; }

    .feat-title {
      font-size: 10px;
      font-weight: 900;
      letter-spacing: 0.5px;
      color: #f8fafc;
      margin-bottom: 3px;
    }

    .feat-desc {
      font-size: 10px;
      line-height: 1.25;
      color: #94a3b8;
    }

    .play-now-btn {
      width: 100%;
      padding: 14px 18px;
      border: none;
      border-radius: 14px;
      background: linear-gradient(90deg, #f59e0b, #f43f5e);
      color: #ffffff;
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 0.8px;
      cursor: pointer;
      box-shadow: 0 12px 28px rgba(244, 63, 94, 0.4);
    }

    .play-now-btn:active {
      transform: scale(0.98);
    }

    .mall-open-btn {
      width: 100%;
      margin-top: 10px;
      padding: 12px 16px;
      border-radius: 14px;
      border: 1px solid rgba(251, 191, 36, 0.45);
      background: rgba(251, 191, 36, 0.14);
      color: #fde047;
      font-size: 13.5px;
      font-weight: 900;
      cursor: pointer;
    }

    .mall-open-btn:active {
      transform: scale(0.98);
    }

    .hint-line {
      margin: 12px 0 0;
      font-size: 10.5px;
      color: #64748b;
    }

    .mall-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .mall-title {
      margin: 0;
      font-size: 19px;
      font-weight: 900;
      color: #fde047;
    }

    .shop-list {
      display: flex;
      flex-direction: column;
      gap: 9px;
      max-height: 62vh;
      overflow-y: auto;
      text-align: left;
    }

    .shop-item {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 14px;
      padding: 11px 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .shop-name {
      font-size: 13px;
      font-weight: 800;
      color: #f8fafc;
    }

    .shop-sub {
      font-size: 11px;
      color: #94a3b8;
      margin-top: 2px;
    }

    .buy-btn {
      border: none;
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 11.5px;
      font-weight: 900;
      cursor: pointer;
      background: linear-gradient(135deg, #facc15, #f59e0b);
      color: #1e1b08;
      white-space: nowrap;
    }

    .buy-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    } </style>
</head>
<body>
  <div id="game-wrapper">
    <canvas id="gameCanvas" width="440" height="780"></canvas>
  </div>

  <div id="hud">
    <div class="score-card">
      <div class="stat-col">
        <span class="stat-label">SCORE</span>
        <span class="stat-num" id="scoreVal">00000</span>
      </div>
      <div class="stat-col">
        <span class="stat-label">BEST</span>
        <span class="stat-num" id="bestVal">00000</span>
      </div>
    </div>

    <div class="hud-right">
      <div class="coin-pill">
        <span class="coin-badge">S</span>
        <span id="coinsVal">0</span>
      </div>
      <button id="muteBtn" class="icon-btn" type="button" title="Sound">🔊</button>
    </div>
  </div>

  <div id="controls">
    <button id="jump-btn" class="ctrl-btn" type="button">
      <span class="ctrl-symbol">↑</span>
      <span>JUMP</span>
    </button>
    <button id="slash-btn" class="ctrl-btn" type="button">
      <span class="ctrl-symbol">✂</span>
      <span>SLASH</span>
    </button>
  </div>

  <div id="overlay">
    <div class="start-card">
      <div class="runner-pill">ENDLESS ACTION RUNNER</div>
      <h1 class="hero-title">SHADOW BLADE</h1>
      <p class="hero-sub" id="heroSub">Ninja vs Dinosaurs</p>

      <div class="feature-grid">
        <div class="feat-box feat-jump">
          <div class="feat-icon">🔥</div>
          <div class="feat-title">JUMP TRAPS</div>
          <div class="feat-desc">Double jump over spikes &amp; fire</div>
        </div>
        <div class="feat-box feat-slash">
          <div class="feat-icon">🦖</div>
          <div class="feat-title">SLASH DINOS</div>
          <div class="feat-desc">Cut dinos with your katana!</div>
        </div>
        <div class="feat-box feat-coin">
          <div class="feat-icon">🪙</div>
          <div class="feat-title">GOLD COINS</div>
          <div class="feat-desc">Buy upgrades in the Mall!</div>
        </div>
      </div>

      <button id="startBtn" class="play-now-btn" type="button">▶ PLAY NOW</button>
      <button id="openMallBtn" class="mall-open-btn hidden" type="button">🛍️ MALL / SHOP (ITEM KINO)</button>
      <p class="hint-line">Mobile: Tap JUMP &amp; SLASH buttons • PC: Space / Up &amp; Right / F</p>
    </div>
  </div>

  <div id="mall-modal" class="hidden">
    <div class="mall-card">
      <div class="mall-header">
        <h2 class="mall-title">🛍️ NINJA MALL</h2>
        <div class="coin-pill">
          <span class="coin-badge">S</span>
          <span id="mallCoinsVal">0</span>
        </div>
      </div>

      <div class="shop-list" id="shopList"></div>

      <button id="closeMallBtn" class="play-now-btn" style="margin-top: 14px;" type="button">
        ← BACK TO GAME
      </button>
    </div>
  </div>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    const BASE_WIDTH = 440;
    const BASE_HEIGHT = 780;
    const GROUND_Y = 548;
    const GRAVITY = 2150;
    const JUMP_VELOCITY = -760;

    function fitCanvas() {
      const ratio = BASE_WIDTH / BASE_HEIGHT;
      const vw = window.innerWidth;
      const vh = window.innerHeight;
      let w, h;
      if (vw / vh > ratio) {
        h = vh;
        w = h * ratio;
      } else {
        w = vw;
        h = w / ratio;
      }
      canvas.style.width = `${Math.floor(w)}px`;
      canvas.style.height = `${Math.floor(h)}px`;
    }
    fitCanvas();
    window.addEventListener("resize", fitCanvas);

    // Elements
    const scoreEl = document.getElementById("scoreVal");
    const bestEl = document.getElementById("bestVal");
    const coinsEl = document.getElementById("coinsVal");
    const mallCoinsEl = document.getElementById("mallCoinsVal");
    const muteBtn = document.getElementById("muteBtn");
    const overlay = document.getElementById("overlay");
    const heroSub = document.getElementById("heroSub");
    const startBtn = document.getElementById("startBtn");
    const openMallBtn = document.getElementById("openMallBtn");
    const mallModal = document.getElementById("mall-modal");
    const closeMallBtn = document.getElementById("closeMallBtn");
    const shopListEl = document.getElementById("shopList");
    const jumpBtn = document.getElementById("jump-btn");
    const slashBtn = document.getElementById("slash-btn");

    function padScore(n) {
      return String(Math.max(0, Math.floor(n))).padStart(5, "0");
    }

    // Persistent data
    let bestScore = Number(localStorage.getItem("sb_best_v2") || 0);
    let totalCoins = Number(localStorage.getItem("sb_coins_v2") || 0);
    let swordLevel = Number(localStorage.getItem("sb_sword_lvl") || 1);
    let ownedShield = localStorage.getItem("sb_has_shield") === "1";
    let ownedMagnet = localStorage.getItem("sb_has_magnet") === "1";
    let goldenStyle = localStorage.getItem("sb_golden_style") === "1";
    let muted = false;

    bestEl.textContent = padScore(bestScore);
    coinsEl.textContent = totalCoins;
    mallCoinsEl.textContent = totalCoins;

    function saveProgress() {
      localStorage.setItem("sb_best_v2", String(bestScore));
      localStorage.setItem("sb_coins_v2", String(totalCoins));
      localStorage.setItem("sb_sword_lvl", String(swordLevel));
      localStorage.setItem("sb_has_shield", ownedShield ? "1" : "0");
      localStorage.setItem("sb_has_magnet", ownedMagnet ? "1" : "0");
      localStorage.setItem("sb_golden_style", goldenStyle ? "1" : "0");
      coinsEl.textContent = totalCoins;
      mallCoinsEl.textContent = totalCoins;
    }

    // Audio
    let audioCtx = null;
    function ensureAudio() {
      if (muted) return null;
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AC();
      }
      if (audioCtx.state === "suspended") audioCtx.resume();
      return audioCtx;
    }

    function playSfx(type) {
      if (muted) return;
      try {
        const ctxA = ensureAudio();
        if (!ctxA) return;
        const now = ctxA.currentTime;
        const osc = ctxA.createOscillator();
        const gain = ctxA.createGain();

        if (type === "jump1" || type === "jump2") {
          osc.type = type === "jump1" ? "triangle" : "sine";
          osc.frequency.setValueAtTime(type === "jump1" ? 300 : 450, now);
          osc.frequency.exponentialRampToValueAtTime(type === "jump1" ? 660 : 900, now + 0.12);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.13);
        } else if (type === "slash") {
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(140, now + 0.11);
          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.12);
        } else if (type === "armor") {
          osc.type = "triangle";
          osc.frequency.setValueAtTime(210, now);
          osc.frequency.exponentialRampToValueAtTime(380, now + 0.08);
          gain.gain.setValueAtTime(0.1, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.09);
        } else if (type === "kill") {
          osc.type = "square";
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(980, now + 0.12);
          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.13);
        } else if (type === "coin") {
          osc.type = "sine";
          osc.frequency.setValueAtTime(960, now);
          osc.frequency.setValueAtTime(1280, now + 0.05);
          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.13);
        } else if (type === "over") {
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(220, now);
          osc.frequency.exponentialRampToValueAtTime(65, now + 0.34);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
          osc.connect(gain); gain.connect(ctxA.destination);
          osc.start(now); osc.stop(now + 0.35);
        }
      } catch (_) {}
    }

    muteBtn.addEventListener("click", () => {
      muted = !muted;
      muteBtn.textContent = muted ? "🔇" : "🔊";
    });

    // Game state
    let state = "menu"; // menu | playing | gameover
    let score = 0;
    let runCoins = 0;
    let speed = 285;
    let spawnTimer = 1.0;
    let coinTimer = 0.8;
    let lastTime = 0;
    let dayCycle = 0; // 0 night -> 0.5 day -> 1 night

    const stars = Array.from({ length: 34 }, (_, i) => ({
      x: (i * 59) % BASE_WIDTH,
      y: 85 + ((i * 41) % 270),
      r: i % 3 === 0 ? 2 : 1.3,
      phase: i * 0.8
    }));

    const player = {
      x: 74,
      y: GROUND_Y,
      w: 36,
      h: 48,
      vy: 0,
      jumps: 0,
      maxJumps: 2,
      slashTimer: 0,
      slashCd: 0,
      runPhase: 0,
      shieldActive: false,
      magnetActive: false
    };

    let obstacles = [];
    let coins = [];
    let particles = [];
    let popups = [];

    function renderShop() {
      mallCoinsEl.textContent = totalCoins;
      const items = [
        {
          id: "sword",
          name: `⚔️ Katana Power (Lv.${swordLevel})`,
          sub: swordLevel >= 3 ? "MAX LEVEL (3 DMG)" : `Hits per slash: ${swordLevel} → ${swordLevel + 1}`,
          cost: swordLevel * 35,
          owned: swordLevel >= 3,
          buy: () => {
            if (swordLevel < 3 && totalCoins >= swordLevel * 35) {
              totalCoins -= swordLevel * 35;
              swordLevel++;
              saveProgress();
              renderShop();
            }
          }
        },
        {
          id: "shield",
          name: "🛡️ Rescue Shield",
          sub: "Survive 1 trap or dino hit automatically",
          cost: 30,
          owned: ownedShield,
          buy: () => {
            if (!ownedShield && totalCoins >= 30) {
              totalCoins -= 30;
              ownedShield = true;
              saveProgress();
              renderShop();
            }
          }
        },
        {
          id: "magnet",
          name: "🧲 Gold Magnet",
          sub: "Pulls nearby gold coins toward your ninja",
          cost: 40,
          owned: ownedMagnet,
          buy: () => {
            if (!ownedMagnet && totalCoins >= 40) {
              totalCoins -= 40;
              ownedMagnet = true;
              saveProgress();
              renderShop();
            }
          }
        },
        {
          id: "golden",
          name: "👑 Royal Gold Ninja",
          sub: "Golden scarf & glowing blade look",
          cost: 60,
          owned: goldenStyle,
          buy: () => {
            if (!goldenStyle && totalCoins >= 60) {
              totalCoins -= 60;
              goldenStyle = true;
              saveProgress();
              renderShop();
            }
          }
        }
      ];

      shopListEl.innerHTML = "";
      for (const it of items) {
        const div = document.createElement("div");
        div.className = "shop-item";
        div.innerHTML = `
          <div>
            <div class="shop-name">${it.name}</div>
            <div class="shop-sub">${it.sub}</div>
          </div>
          <button class="buy-btn" ${it.owned || totalCoins < it.cost ? "disabled" : ""}>
            ${it.owned ? "OWNED ✓" : `🪙 ${it.cost}`}
          </button>
        `;
        const btn = div.querySelector("button");
        btn.addEventListener("click", it.buy);
        shopListEl.appendChild(div);
      }
    }

    openMallBtn.addEventListener("click", () => {
      renderShop();
      mallModal.classList.remove("hidden");
    });

    closeMallBtn.addEventListener("click", () => {
      mallModal.classList.add("hidden");
    });

    function startGame() {
      ensureAudio();
      score = 0;
      runCoins = 0;
      speed = 285;
      spawnTimer = 1.05;
      coinTimer = 0.75;
      dayCycle = 0;

      obstacles = [];
      coins = [];
      particles = [];
      popups = [];

      player.x = 74;
      player.y = GROUND_Y;
      player.vy = 0;
      player.jumps = 0;
      player.slashTimer = 0;
      player.slashCd = 0;
      player.shieldActive = ownedShield;
      player.magnetActive = ownedMagnet;

      scoreEl.textContent = padScore(0);
      state = "playing";
      overlay.classList.add("hidden");
      mallModal.classList.add("hidden");
    }

    function doJump() {
      if (state !== "playing") return;
      if (player.jumps < player.maxJumps) {
        const isDouble = player.jumps === 1;
        player.vy = JUMP_VELOCITY * (isDouble ? 0.9 : 1);
        player.jumps++;
        playSfx(isDouble ? "jump2" : "jump1");
        spawnSparks(player.x + player.w / 2, player.y, isDouble ? "#fde047" : "#38bdf8", 7);
      }
    }

    function doSlash() {
      if (state !== "playing") return;
      if (player.slashCd <= 0) {
        player.slashTimer = 0.18;
        player.slashCd = 0.28;
        playSfx("slash");

        const box = {
          x: player.x + player.w - 4,
          y: player.y - player.h - 10,
          w: 72,
          h: player.h + 18
        };

        for (let i = obstacles.length - 1; i >= 0; i--) {
          const obs = obstacles[i];
          if (obs.isDino && !obs.hitLock && rectsOverlap(box, obs)) {
            obs.hitLock = true;
            obs.hp -= swordLevel;
            obs.flash = 0.12;

            if (obs.hp <= 0) {
              score += obs.maxHp * 25;
              scoreEl.textContent = padScore(score);
              playSfx("kill");
              spawnSparks(obs.x + obs.w / 2, obs.y + obs.h / 2, "#4ade80", 14);
              popups.push({
                x: obs.x + obs.w / 2,
                y: obs.y - 8,
                text: `+${obs.maxHp * 25}`,
                color: "#4ade80",
                life: 0.65
              });
              obstacles.splice(i, 1);
            } else {
              obs.x += 16;
              playSfx("armor");
              spawnSparks(obs.x + 8, obs.y + obs.h / 2, "#fbbf24", 8);
              popups.push({
                x: obs.x + obs.w / 2,
                y: obs.y - 10,
                text: `${obs.hp} HIT LEFT`,
                color: "#fbbf24",
                life: 0.6
              });
            }
          }
        }
      }
    }

    function spawnSparks(x, y, color, count) {
      for (let i = 0; i < count; i++) {
        const ang = (Math.PI * 2 * i) / count + Math.random() * 0.4;
        const spd = 70 + Math.random() * 150;
        particles.push({
          x, y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 45,
          life: 0.32 + Math.random() * 0.16,
          color
        });
      }
    }

    // Clear progression:
    // - Early (score < 120): Green 1-HP dinos, spikes, fire
    // - Mid (score >= 120): Purple 2-HP dinos + Flying dinos
    // - Late (score >= 250): Armored 3-HP strong dinos
    function spawnObstacle() {
      const r = Math.random();

      if (r < 0.28) {
        const count = Math.random() < 0.4 ? 2 : 1;
        obstacles.push({
          kind: "spike",
          isDino: false,
          x: BASE_WIDTH + 25,
          y: GROUND_Y - 22,
          w: count * 22,
          h: 22,
          count
        });
      } else if (r < 0.48) {
        obstacles.push({
          kind: "fire",
          isDino: false,
          x: BASE_WIDTH + 25,
          y: GROUND_Y - 30,
          w: 28,
          h: 30,
          flick: Math.random() * 6
        });
      } else if (score >= 120 && r < 0.66) {
        // Flying dino (1 HP, clear purple flyer)
        const baseY = GROUND_Y - (Math.random() < 0.5 ? 92 : 64);
        obstacles.push({
          kind: "fly",
          isDino: true,
          x: BASE_WIDTH + 30,
          y: baseY,
          baseY,
          w: 44,
          h: 28,
          hp: 1,
          maxHp: 1,
          flap: 0,
          flash: 0,
          hitLock: false
        });
      } else if (score >= 250 && r > 0.78) {
        // Strong Armored Dino (3 HP, appears only after score 250)
        obstacles.push({
          kind: "armored",
          isDino: true,
          x: BASE_WIDTH + 30,
          y: GROUND_Y - 54,
          w: 50,
          h: 54,
          hp: 3,
          maxHp: 3,
          step: 0,
          flash: 0,
          hitLock: false
        });
      } else if (score >= 120 && r > 0.66) {
        // Tough Purple Dino (2 HP)
        obstacles.push({
          kind: "purple",
          isDino: true,
          x: BASE_WIDTH + 30,
          y: GROUND_Y - 46,
          w: 42,
          h: 46,
          hp: 2,
          maxHp: 2,
          step: 0,
          flash: 0,
          hitLock: false
        });
      } else {
        // Standard Green Dino (1 HP)
        obstacles.push({
          kind: "green",
          isDino: true,
          x: BASE_WIDTH + 25,
          y: GROUND_Y - 40,
          w: 38,
          h: 40,
          hp: 1,
          maxHp: 1,
          step: 0,
          flash: 0,
          hitLock: false
        });
      }
    }

    function spawnCoinArch() {
      const topY = GROUND_Y - (Math.random() < 0.5 ? 64 : 115);
      for (let i = 0; i < 3; i++) {
        coins.push({
          x: BASE_WIDTH + 30 + i * 28,
          y: topY - Math.sin((i / 2) * Math.PI) * 14,
          r: 10,
          spin: i * 0.5,
          collected: false
        });
      }
    }

    function rectsOverlap(a, b) {
      return (
        a.x < b.x + b.w &&
        a.x + a.w > b.x &&
        a.y < b.y + b.h &&
        a.y + a.h > b.y
      );
    }

    function circleRect(cx, cy, cr, rect) {
      const nx = Math.max(rect.x, Math.min(cx, rect.x + rect.w));
      const ny = Math.max(rect.y, Math.min(cy, rect.y + rect.h));
      const dx = cx - nx;
      const dy = cy - ny;
      return dx * dx + dy * dy < cr * cr;
    }

    function gameOver() {
      state = "gameover";
      playSfx("over");
      spawnSparks(player.x + player.w / 2, player.y - player.h / 2, "#ef4444", 18);

      const finalScore = Math.floor(score);
      if (finalScore > bestScore) {
        bestScore = finalScore;
      }
      totalCoins += runCoins;
      saveProgress();
      bestEl.textContent = padScore(bestScore);

      heroSub.innerHTML = `Score: <b>${padScore(finalScore)}</b> • Coins Earned: <b>+${runCoins}</b>`;
      startBtn.textContent = "↻ PLAY AGAIN";
      openMallBtn.classList.remove("hidden");
      overlay.classList.remove("hidden");
    }

    function update(dt) {
      if (state !== "playing") return;

      // Smooth day & night cycle
      dayCycle = (dayCycle + dt * 0.015) % 1;

      speed = Math.min(540, speed + dt * 6.5);
      score += dt * 11;
      scoreEl.textContent = padScore(score);

      player.vy += GRAVITY * dt;
      player.y += player.vy * dt;
      if (player.y >= GROUND_Y) {
        player.y = GROUND_Y;
        player.vy = 0;
        player.jumps = 0;
      }

      player.runPhase += dt * (speed * 0.05);
      if (player.slashTimer > 0) {
        player.slashTimer -= dt;
      } else {
        for (const o of obstacles) o.hitLock = false;
      }
      if (player.slashCd > 0) player.slashCd -= dt;

      spawnTimer -= dt;
      if (spawnTimer <= 0) {
        spawnObstacle();
        spawnTimer = Math.max(0.95, 1.55 - (speed - 285) / 520) + Math.random() * 0.55;
      }

      coinTimer -= dt;
      if (coinTimer <= 0) {
        spawnCoinArch();
        coinTimer = 1.65 + Math.random() * 1.1;
      }

      const pBox = {
        x: player.x + 7,
        y: player.y - player.h + 5,
        w: player.w - 14,
        h: player.h - 7
      };

      for (let i = obstacles.length - 1; i >= 0; i--) {
        const obs = obstacles[i];
        const mult = obs.kind === "fly" ? 1.15 : 1;
        obs.x -= speed * mult * dt;
        if (obs.flash > 0) obs.flash -= dt;
        if (obs.step !== undefined) obs.step += dt * 13;
        if (obs.flick !== undefined) obs.flick += dt * 20;
        if (obs.kind === "fly") {
          obs.flap += dt * 15;
          obs.y = obs.baseY + Math.sin(obs.flap * 0.5) * 10;
        }

        if (rectsOverlap(pBox, obs)) {
          if (player.shieldActive) {
            player.shieldActive = false;
            ownedShield = false;
            saveProgress();
            spawnSparks(player.x + 18, player.y - 24, "#38bdf8", 16);
            popups.push({ x: player.x + 20, y: player.y - 56, text: "SHIELD USED!", color: "#38bdf8", life: 0.75 });
            obstacles.splice(i, 1);
            continue;
          } else {
            gameOver();
            return;
          }
        }

        if (obs.x + obs.w < -60) obstacles.splice(i, 1);
      }

      const pxC = player.x + player.w / 2;
      const pyC = player.y - player.h / 2;

      for (let i = coins.length - 1; i >= 0; i--) {
        const c = coins[i];
        c.x -= speed * dt;
        c.spin += dt * 7;

        if (player.magnetActive) {
          const dx = pxC - c.x;
          const dy = pyC - c.y;
          const dist = Math.hypot(dx, dy);
          if (dist < 190 && dist > 1) {
            c.x += (dx / dist) * 380 * dt;
            c.y += (dy / dist) * 380 * dt;
          }
        }

        if (!c.collected && circleRect(c.x, c.y, c.r, pBox)) {
          c.collected = true;
          runCoins += 1;
          score += 10;
          scoreEl.textContent = padScore(score);
          playSfx("coin");
          spawnSparks(c.x, c.y, "#fde047", 7);
          coins.splice(i, 1);
          continue;
        }

        if (c.x < -30) coins.splice(i, 1);
      }

      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 620 * dt;
        p.life -= dt;
        if (p.life <= 0) particles.splice(i, 1);
      }

      for (let i = popups.length - 1; i >= 0; i--) {
        const pop = popups[i];
        pop.y -= 36 * dt;
        pop.life -= dt;
        if (pop.life <= 0) popups.splice(i, 1);
      }
    }

    function mixHex(a, b, t) {
      const ha = parseInt(a.slice(1), 16);
      const hb = parseInt(b.slice(1), 16);
      const r = Math.round(((ha >> 16) & 255) * (1 - t) + ((hb >> 16) & 255) * t);
      const g = Math.round(((ha >> 8) & 255) * (1 - t) + ((hb >> 8) & 255) * t);
      const bl = Math.round((ha & 255) * (1 - t) + (hb & 255) * t);
      return `rgb(${r},${g},${bl})`;
    }

    function drawScene() {
      // Day/Night sky interpolation
      const dayFactor = Math.sin(dayCycle * Math.PI); // 0 = night, 1 = bright day
      const topCol = mixHex("#0b0f24", "#0ea5e9", dayFactor);
      const midCol = mixHex("#1e1b4b", "#7dd3fc", dayFactor);
      const botCol = mixHex("#2a1638", "#e0f2fe", dayFactor);

      const grad = ctx.createLinearGradient(0, 60, 0, GROUND_Y);
      grad.addColorStop(0, topCol);
      grad.addColorStop(0.58, midCol);
      grad.addColorStop(1, botCol);
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, BASE_WIDTH, GROUND_Y);

      // Stars fade out in daytime
      const starAlpha = Math.max(0, 1 - dayFactor * 1.4);
      if (starAlpha > 0.02) {
        const nowS = performance.now() * 0.004;
        for (const s of stars) {
          const a = starAlpha * (0.35 + 0.65 * Math.abs(Math.sin(nowS + s.phase)));
          ctx.fillStyle = `rgba(248, 250, 252, ${a.toFixed(2)})`;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      // Moon (night) & Sun (day)
      if (starAlpha > 0.05) {
        ctx.save();
        ctx.globalAlpha = starAlpha;
        const mg = ctx.createRadialGradient(335, 225, 12, 335, 225, 68);
        mg.addColorStop(0, "rgba(254, 243, 199, 0.45)");
        mg.addColorStop(1, "rgba(254, 243, 199, 0)");
        ctx.fillStyle = mg;
        ctx.beginPath(); ctx.arc(335, 225, 68, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#fef3c7";
        ctx.beginPath(); ctx.arc(335, 225, 32, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
      }

      if (dayFactor > 0.1) {
        ctx.save();
        ctx.globalAlpha = dayFactor;
        const sunX = 95 + dayFactor * 190;
        const sunY = 175;
        const sg = ctx.createRadialGradient(sunX, sunY, 12, sunX, sunY, 65);
        sg.addColorStop(0, "rgba(254, 240, 138, 0.7)");
        sg.addColorStop(1, "rgba(254, 240, 138, 0)");
        ctx.fillStyle = sg;
        ctx.beginPath(); ctx.arc(sunX, sunY, 65, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#fde047";
        ctx.beginPath(); ctx.arc(sunX, sunY, 28, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
      }

      // Triangular background peaks
      const peakShift = (performance.now() * 0.02 * (speed / 285)) % 220;
      ctx.fillStyle = mixHex("#161533", "#0284c7", dayFactor * 0.6);
      for (let x = -220 - peakShift; x < BASE_WIDTH + 220; x += 220) {
        ctx.beginPath();
        ctx.moveTo(x, GROUND_Y);
        ctx.lineTo(x + 110, GROUND_Y - 165);
        ctx.lineTo(x + 220, GROUND_Y);
        ctx.closePath();
        ctx.fill();
      }

      // Ground
      ctx.fillStyle = "#0b1120";
      ctx.fillRect(0, GROUND_Y, BASE_WIDTH, BASE_HEIGHT - GROUND_Y);

      ctx.fillStyle = "#38bdf8";
      ctx.fillRect(0, GROUND_Y, BASE_WIDTH, 3);

      const dashShift = (performance.now() * 0.28 * (speed / 285)) % 44;
      ctx.fillStyle = "#1e293b";
      for (let dx = -dashShift; dx < BASE_WIDTH + 44; dx += 44) {
        ctx.fillRect(dx, GROUND_Y + 24, 22, 4);
        ctx.fillRect(dx + 14, GROUND_Y + 46, 18, 3);
      }

      // Coins
      for (const c of coins) {
        const sx = Math.max(0.28, Math.abs(Math.cos(c.spin)));
        ctx.save();
        ctx.translate(c.x, c.y);
        ctx.scale(sx, 1);

        const cg = ctx.createRadialGradient(0, 0, 2, 0, 0, 18);
        cg.addColorStop(0, "rgba(250, 204, 21, 0.45)");
        cg.addColorStop(1, "rgba(250, 204, 21, 0)");
        ctx.fillStyle = cg;
        ctx.beginPath(); ctx.arc(0, 0, 18, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = "#facc15";
        ctx.beginPath(); ctx.arc(0, 0, c.r, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = "#fef08a";
        ctx.lineWidth = 2;
        ctx.beginPath(); ctx.arc(0, 0, c.r - 4, 0, Math.PI * 2); ctx.stroke();
        ctx.restore();
      }
// Obstacles & Dinos (with clear HP indicator)
      for (const obs of obstacles) {
        if (obs.kind === "spike") {
          ctx.fillStyle = "#e2e8f0";
          for (let i = 0; i < obs.count; i++) {
            const sx = obs.x + i * 22;
            ctx.beginPath();
            ctx.moveTo(sx, obs.y + obs.h);
            ctx.lineTo(sx + 11, obs.y);
            ctx.lineTo(sx + 22, obs.y + obs.h);
            ctx.closePath();
            ctx.fill();
          }
        } else if (obs.kind === "fire") {
          const b = Math.sin(obs.flick) * 4;
          ctx.fillStyle = "#f97316";
          ctx.beginPath();
          ctx.moveTo(obs.x, obs.y + obs.h);
          ctx.quadraticCurveTo(obs.x + obs.w / 2, obs.y - 10 + b, obs.x + obs.w, obs.y + obs.h);
          ctx.fill();
          ctx.fillStyle = "#fde047";
          ctx.beginPath();
          ctx.moveTo(obs.x + 6, obs.y + obs.h);
          ctx.quadraticCurveTo(obs.x + obs.w / 2, obs.y + 4 - b, obs.x + obs.w - 6, obs.y + obs.h);
          ctx.fill();
        } else if (obs.kind === "fly") {
          const wy = Math.sin(obs.flap) * 12;
          ctx.fillStyle = obs.flash > 0 ? "#ffffff" : "#a855f7";
          ctx.beginPath();
          ctx.ellipse(obs.x + obs.w * 0.5, obs.y + obs.h * 0.55, 18, 8, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#fbbf24";
          ctx.beginPath();
          ctx.moveTo(obs.x + 6, obs.y + 12);
          ctx.lineTo(obs.x - 10, obs.y + 16);
          ctx.lineTo(obs.x + 6, obs.y + 20);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#e9d5ff";
          ctx.beginPath();
          ctx.moveTo(obs.x + 18, obs.y + 14);
          ctx.lineTo(obs.x + 28, obs.y + 12 - wy);
          ctx.lineTo(obs.x + 36, obs.y + 15);
          ctx.closePath();
          ctx.fill();
        } else {
          // Ground dinos: green (1 HP), purple (2 HP), armored (3 HP)
          let bodyCol = "#22c55e";
          let tailCol = "#16a34a";
          if (obs.kind === "purple") { bodyCol = "#a855f7"; tailCol = "#7e22ce"; }
          if (obs.kind === "armored") { bodyCol = "#ef4444"; tailCol = "#b91c1c"; }
          if (obs.flash > 0) bodyCol = "#ffffff";

          ctx.fillStyle = bodyCol;
          ctx.beginPath();
          ctx.roundRect(obs.x, obs.y, obs.w, obs.h - 9, 7);
          ctx.fill();

          if (obs.kind === "armored") {
            ctx.strokeStyle = "#facc15";
            ctx.lineWidth = 2.5;
            ctx.stroke();
          }

          ctx.fillStyle = tailCol;
          ctx.beginPath();
          ctx.moveTo(obs.x, obs.y + 14);
          ctx.lineTo(obs.x - 12, obs.y + 7);
          ctx.lineTo(obs.x, obs.y + 26);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#fef08a";
          ctx.beginPath();
          ctx.arc(obs.x + obs.w - 9, obs.y + 11, 3.5, 0, Math.PI * 2);
          ctx.fill();

          const ls = Math.sin(obs.step) * 5;
          ctx.strokeStyle = "#e2e8f0";
          ctx.lineWidth = 3.5;
          ctx.beginPath();
          ctx.moveTo(obs.x + 10, obs.y + obs.h - 9);
          ctx.lineTo(obs.x + 10 + ls, obs.y + obs.h);
          ctx.moveTo(obs.x + obs.w - 10, obs.y + obs.h - 9);
          ctx.lineTo(obs.x + obs.w - 10 - ls, obs.y + obs.h);
          ctx.stroke();

          // Show HP bar for multi-hit dinos so player knows when it dies
          if (obs.maxHp > 1) {
            ctx.fillStyle = "rgba(15, 23, 42, 0.85)";
            ctx.fillRect(obs.x, obs.y - 12, obs.w, 5);
            ctx.fillStyle = "#facc15";
            ctx.fillRect(obs.x, obs.y - 12, obs.w * Math.max(0, obs.hp / obs.maxHp), 5);
          }
        }
      }

      // Ninja player
      const px = player.x;
      const py = player.y;

      if (player.shieldActive) {
        ctx.strokeStyle = "#38bdf8";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(px + player.w / 2, py - player.h / 2, 34, 0, Math.PI * 2);
        ctx.stroke();
      }

      const scarfWave = Math.sin(player.runPhase * 1.3) * 5;
      ctx.fillStyle = goldenStyle ? "#facc15" : "#ef4444";
      ctx.beginPath();
      ctx.moveTo(px + 10, py - 36);
      ctx.lineTo(px - 16, py - 42 + scarfWave);
      ctx.lineTo(px - 12, py - 29 + scarfWave);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = "#0f172a";
      ctx.fillRect(px + 7, py - 36, 22, 22);

      ctx.fillStyle = "#1e293b";
      ctx.beginPath();
      ctx.roundRect(px + 6, py - 50, 24, 17, 5);
      ctx.fill();

      ctx.fillStyle = goldenStyle ? "#fef08a" : "#38bdf8";
      ctx.fillRect(px + 17, py - 44, 10, 4.5);

      const legS = player.y < GROUND_Y ? 6 : Math.sin(player.runPhase) * 8;
      ctx.strokeStyle = "#f8fafc";
      ctx.lineWidth = 4;
      ctx.lineCap = "round";
      ctx.beginPath();
      ctx.moveTo(px + 13, py - 14);
      ctx.lineTo(px + 13 + legS, py);
      ctx.moveTo(px + 23, py - 14);
      ctx.lineTo(px + 23 - legS, py);
      ctx.stroke();

      if (player.slashTimer > 0) {
        ctx.strokeStyle = goldenStyle ? "#fde047" : "#fef08a";
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.arc(px + player.w + 2, py - player.h / 2, 42, -0.9, 0.9);
        ctx.stroke();
      } else {
        ctx.strokeStyle = goldenStyle ? "#fde047" : "#e2e8f0";
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(px + 20, py - 24);
        ctx.lineTo(px + 42, py - 33);
        ctx.stroke();
      }

      // Sparks & popups
      for (const p of particles) {
        ctx.globalAlpha = Math.max(0, p.life * 2.5);
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x - 2.5, p.y - 2.5, 5, 5);
      }
      ctx.globalAlpha = 1;

      for (const pop of popups) {
        ctx.globalAlpha = Math.max(0, pop.life * 1.5);
        ctx.fillStyle = pop.color;
        ctx.font = "900 13px system-ui, sans-serif";
        ctx.textAlign = "center";
        ctx.fillText(pop.text, pop.x, pop.y);
      }
      ctx.globalAlpha = 1;
      ctx.textAlign = "left";
    }

    function loop(now) {
      if (!lastTime) lastTime = now;
      const dt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;

      update(dt);
      ctx.clearRect(0, 0, BASE_WIDTH, BASE_HEIGHT);
      drawScene();
      requestAnimationFrame(loop);
    }

    startBtn.addEventListener("click", startGame);
    jumpBtn.addEventListener("pointerdown", (e) => { e.preventDefault(); doJump(); });
    slashBtn.addEventListener("pointerdown", (e) => { e.preventDefault(); doSlash(); });

    window.addEventListener("keydown", (e) => {
      if (e.code === "Space" || e.code === "ArrowUp" || e.code === "KeyW") {
        e.preventDefault();
        if (state !== "playing") startGame();
        else doJump();
      } else if (e.code === "ArrowRight" || e.code === "KeyF" || e.code === "Enter") {
        if (state === "playing") {
          e.preventDefault();
          doSlash();
        }
      }
    });

    requestAnimationFrame(loop);
  </script>
</body>
</html>
