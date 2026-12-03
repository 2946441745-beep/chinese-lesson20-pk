```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>第20课《请把电脑拿出来》线上双语 AR 手势词卡 PK | Batalla AR Lección 20</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- PeerJS for Serverless WebRTC Online PK -->
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <!-- MediaPipe Hands & Camera Utils -->
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;600;700;900&display=swap');

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      font-family: 'Noto Sans SC', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background-color: #070913;
      color: #f8fafc;
    }

    /* Full-screen mirrored webcam video (active on student screens) */
    #webcam-video {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      object-fit: cover;
      transform: scaleX(-1);
      z-index: 1;
      opacity: 0;
      transition: opacity 0.4s ease;
    }
    #webcam-video.active {
      opacity: 0.48;
    }

    /* Airport / Boarding Gold, Crimson & Sky-Blue atmospheric overlay */
    .bg-arena-overlay {
      position: fixed;
      inset: 0;
      z-index: 2;
      pointer-events: none;
      background:
        radial-gradient(circle at 18% 18%, rgba(225, 29, 72, 0.32), transparent 46%),
        radial-gradient(circle at 82% 18%, rgba(37, 99, 235, 0.34), transparent 46%),
        radial-gradient(circle at 50% 0%, rgba(245, 158, 11, 0.22), transparent 44%),
        linear-gradient(180deg, rgba(7, 9, 19, 0.82) 0%, rgba(10, 14, 28, 0.56) 50%, rgba(7, 9, 19, 0.92) 100%);
    }

    /* Hand skeleton & landmarks canvas */
    #landmark-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 45;
      pointer-events: none;
    }

    /* Glowing SVG Palm Cursor with 2-second circular progress ring */
    #palm-cursor {
      position: fixed;
      width: 96px;
      height: 96px;
      margin-left: -48px;
      margin-top: -48px;
      z-index: 65;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.14s ease;
      will-change: transform;
    }
    #palm-cursor.visible {
      opacity: 1;
    }

    /* Glassmorphism panels */
    .glass-panel {
      background: rgba(11, 16, 32, 0.86);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1.5px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.58), inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }

    .boarding-gold-border {
      border: 1.5px solid rgba(251, 191, 36, 0.48);
      box-shadow: 0 22px 60px rgba(0, 0, 0, 0.68), inset 0 1px 0 rgba(254, 240, 138, 0.22);
    }

    /* Student AR Option Cards & Host Mirrored Mini Option Cards */
    .option-card, .host-opt-card {
      position: relative;
      overflow: hidden;
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 2.5px solid rgba(251, 191, 36, 0.38);
      transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .option-card.hovered, .host-opt-card.hovered {
      transform: scale(1.03);
      border-color: #fde047;
      box-shadow: 0 0 26px rgba(251, 191, 36, 0.55);
    }

    .option-card.correct, .host-opt-card.correct {
      background: rgba(21, 128, 61, 0.94) !important;
      border-color: #4ade80 !important;
      box-shadow: 0 0 28px rgba(74, 222, 128, 0.78) !important;
      transform: scale(1.03);
    }

    .option-card.wrong, .host-opt-card.wrong {
      background: rgba(185, 28, 28, 0.94) !important;
      border-color: #f87171 !important;
      box-shadow: 0 0 28px rgba(248, 113, 113, 0.78) !important;
      animation: shake 0.34s ease;
    }

    .dwell-fill {
      position: absolute;
      inset: 0;
      width: 0%;
      pointer-events: none;
      z-index: 0;
      background: linear-gradient(90deg, rgba(245, 158, 11, 0.22), rgba(253, 224, 71, 0.42));
    }

    .dwell-bar {
      position: absolute;
      bottom: 0;
      left: 0;
      height: 6px;
      width: 0%;
      pointer-events: none;
      z-index: 2;
      background: linear-gradient(90deg, #f59e0b, #fde047);
    }

    /* Host Mirrored Live Video & Remote AR Palm Cursor */
    .host-remote-video {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scaleX(-1);
      opacity: 0;
      transition: opacity 0.35s ease;
      pointer-events: none;
    }
    .host-remote-video.active {
      opacity: 0.42;
    }

    .host-mini-cursor {
      position: absolute;
      width: 38px;
      height: 38px;
      margin-left: -19px;
      margin-top: -19px;
      z-index: 30;
      pointer-events: none;
      opacity: 0;
      transition: left 0.08s linear, top 0.08s linear, opacity 0.15s ease;
    }
    .host-mini-cursor.visible {
      opacity: 1;
    }

    /* Host Projection Mode (Clean Full-View Broadcast for Everyone) */
    #screen-host.projection-mode .host-hide-in-proj {
      display: none !important;
    }
    #screen-host.projection-mode .host-arena-stage {
      min-height: 410px;
    }

    /* Custom Scrollbar */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: rgba(15, 23, 42, 0.5);
      border-radius: 999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(251, 191, 36, 0.45);
      border-radius: 999px;
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-7px); }
      50% { transform: translateX(7px); }
      75% { transform: translateX(-4px); }
    }

    @keyframes popIn {
      0% { transform: scale(0.35); opacity: 0; }
      60% { transform: scale(1.16); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }

    .countdown-pop {
      animation: popIn 0.42s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .hidden-screen {
      display: none !important;
    }

    input[type="text"], input[type="number"], select {
      user-select: text;
      -webkit-user-select: text;
    }
  </style>
</head>
<body>

  <!-- Background Webcam & Arena Overlay -->
  <video id="webcam-video" autoplay playsinline muted></video>
  <div class="bg-arena-overlay"></div>
  <canvas id="landmark-canvas"></canvas>

  <!-- Glowing AR Palm Cursor (Student Mode) -->
  <div id="palm-cursor">
    <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-[0_0_16px_rgba(251,191,36,0.95)]">
      <circle cx="50" cy="50" r="40" fill="rgba(245,158,11,0.16)" stroke="rgba(251,191,36,0.55)" stroke-width="3.5" />
      <circle id="palm-cursor-ring" cx="50" cy="50" r="40" fill="none" stroke="#fde047" stroke-width="8" stroke-linecap="round"
        stroke-dasharray="251.33" stroke-dashoffset="251.33" transform="rotate(-90 50 50)" />
      <circle id="palm-cursor-dot" cx="50" cy="50" r="10" fill="#fbbf24" stroke="#ffffff" stroke-width="3" />
    </svg>
  </div>

  <!-- ==================== TOP TOOLBAR ==================== -->
  <header class="fixed top-2 left-1/2 -translate-x-1/2 z-50 w-[96vw] max-w-7xl flex items-center justify-between gap-2 px-3 sm:px-4 py-1.5 rounded-2xl bg-slate-950/90 border border-amber-400/40 backdrop-blur-md shadow-2xl">
    <!-- Left: Home + Status -->
    <div class="flex items-center gap-2 sm:gap-3 min-w-0">
      <button id="btn-go-home" class="px-2.5 py-1 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-amber-200 border border-slate-600 transition cursor-pointer shrink-0">
        🏠 首页 / Inicio
      </button>
      <div class="hidden md:flex items-center gap-1.5 text-xs font-bold text-slate-300 truncate">
        <span id="status-dot" class="w-2.5 h-2.5 rounded-full bg-amber-400 shrink-0"></span>
        <span id="status-text" class="truncate">第20课 线上双语 AR 词卡 PK / Lección 20</span>
      </div>
    </div>

    <!-- Right: Mode Toggle + Mute -->
    <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
      <button id="btn-toggle-control" class="hidden px-2.5 py-1 rounded-xl text-xs font-bold bg-slate-800 hover:bg-amber-400 hover:text-slate-950 text-amber-300 border border-amber-400/45 transition cursor-pointer">
        🖱️ 鼠标/键盘 / Ratón y Teclado
      </button>
      <button id="btn-toggle-mute" class="px-2.5 py-1 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-600 transition cursor-pointer">
        🔊 音效 / Sonido
      </button>
    </div>
  </header>

  <!-- Bilingual Toast Notification -->
  <div id="toast-box" class="fixed top-14 left-1/2 -translate-x-1/2 z-[80] px-5 py-2.5 rounded-xl bg-amber-400 text-slate-950 font-black text-xs sm:text-sm shadow-2xl opacity-0 pointer-events-none transition-opacity duration-300 text-center max-w-[92vw]">
    提示信息 / Aviso
  </div>

  <!-- ==================== SCREEN 0: ROLE SELECTION LANDING ==================== -->
  <section id="screen-landing" class="fixed inset-0 z-30 flex items-center justify-center p-3 sm:p-6 pt-16 overflow-y-auto custom-scroll">
    <div class="glass-panel boarding-gold-border rounded-3xl p-5 sm:p-8 w-full max-w-5xl my-auto text-center">
      <div class="inline-flex flex-wrap items-center justify-center gap-2 px-4 py-1 rounded-full bg-blue-950/80 border border-amber-400/50 text-amber-300 text-xs sm:text-sm font-bold mb-3">
        <span>✈️ 第20课《请把电脑拿出来》</span>
        <span>·</span>
        <span>Lección 20 · 51 词四组接力 / 4 Rondas</span>
      </div>

      <h1 class="text-2xl sm:text-4xl lg:text-5xl font-black tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-rose-400 via-amber-300 to-blue-400 mb-2">
        线上 AR 手势词卡 PK 大作战
      </h1>
      <p class="text-amber-100/90 font-bold text-sm sm:text-base mb-1">
        Batalla Online de Vocabulario Chino con Realidad Aumentada (AR)
      </p>
      <p class="text-slate-400 text-xs sm:text-sm mb-6">
        请选择你的身份进入 / Elige tu rol para comenzar
      </p>

      <!-- 3 Mode Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-left">
        <!-- Card 1: Host -->
        <button id="btn-role-host" class="group glass-panel hover:border-amber-400/90 rounded-2xl p-5 flex flex-col justify-between transition hover:-translate-y-1 cursor-pointer border-amber-500/35 bg-gradient-to-b from-amber-950/35 to-slate-900/90">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="text-4xl">🏆</span>
              <span class="px-2.5 py-0.5 rounded-full bg-amber-500/20 border border-amber-400/50 text-amber-300 text-[11px] font-black">HOST · 实时观战直播</span>
            </div>
            <h2 class="text-xl font-black text-amber-200 mb-0.5">教师裁判大屏</h2>
            <div class="text-sm font-bold text-amber-400/90 mb-3">Pantalla del Profesor</div>
            <p class="text-xs text-slate-300 leading-relaxed">
              创建 4 位房间号，大屏实时同步直播红蓝双方 PK 画面、摄像头与手势光标、题目与得分，支持投影全班观战！
            </p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-700/70 text-amber-300 font-black text-sm flex items-center justify-between">
            <span>创建联机房间 / Crear Sala</span>
            <span class="group-hover:translate-x-1 transition">→</span>
          </div>
        </button>

        <!-- Card 2: Student Online -->
        <button id="btn-role-online" class="group glass-panel hover:border-rose-400/90 rounded-2xl p-5 flex flex-col justify-between transition hover:-translate-y-1 cursor-pointer border-rose-500/35 bg-gradient-to-b from-rose-950/35 to-slate-900/90">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="text-4xl">✋</span>
              <span class="px-2.5 py-0.5 rounded-full bg-rose-500/20 border border-rose-400/50 text-rose-300 text-[11px] font-black">ONLINE · 联机 PK</span>
            </div>
            <h2 class="text-xl font-black text-rose-200 mb-0.5">学生联机参赛</h2>
            <div class="text-sm font-bold text-rose-300/90 mb-3">Estudiante - Sala en Vivo</div>
            <p class="text-xs text-slate-300 leading-relaxed">
              输入老师的 4 位房间号，选择红队或蓝队，开启摄像头挥手答题（防偷窥独立乱序），实时同步至大屏！<br>
              <span class="text-slate-400">Ingresa el código de sala y compite en vivo con tu cámara.</span>
            </p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-700/70 text-rose-300 font-black text-sm flex items-center justify-between">
            <span>加入房间 / Unirse a Sala</span>
            <span class="group-hover:translate-x-1 transition">→</span>
          </div>
        </button>

        <!-- Card 3: Solo Backup -->
        <button id="btn-role-solo" class="group glass-panel hover:border-blue-400/90 rounded-2xl p-5 flex flex-col justify-between transition hover:-translate-y-1 cursor-pointer border-blue-500/35 bg-gradient-to-b from-blue-950/35 to-slate-900/90">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="text-4xl">🎯</span>
              <span class="px-2.5 py-0.5 rounded-full bg-blue-500/20 border border-blue-400/50 text-blue-300 text-[11px] font-black">OFFLINE · 100% 稳定</span>
            </div>
            <h2 class="text-xl font-black text-blue-200 mb-0.5">单人兜底模式</h2>
            <div class="text-sm font-bold text-blue-300/90 mb-3">Modo Individual (Respaldo)</div>
            <p class="text-xs text-slate-300 leading-relaxed">
              无需联机房间！自选第 1~4 组独立完成全屏 AR 答题，结束后一键复制战绩发给老师计入总分。<br>
              <span class="text-slate-400">Sin sala en vivo. Juega tu ronda y copia tu resultado.</span>
            </p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-700/70 text-blue-300 font-black text-sm flex items-center justify-between">
            <span>直接开始 / Jugar Solo</span>
            <span class="group-hover:translate-x-1 transition">→</span>
          </div>
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 1: HOST (TEACHER) DASHBOARD & LIVE PK ARENA ==================== -->
  <section id="screen-host" class="fixed inset-0 z-30 hidden-screen flex flex-col pt-14 pb-3 px-3 sm:px-5 overflow-y-auto custom-scroll">
    <div class="w-full max-w-[1440px] mx-auto flex flex-col gap-3">
      <!-- Host Top Bar: Room Code + Round Controller + Projection & Podium Triggers -->
      <div class="glass-panel boarding-gold-border rounded-2xl p-3 sm:p-3.5 flex flex-wrap items-center justify-between gap-2.5">
        <!-- Room Code -->
        <div class="flex items-center gap-3">
          <div class="bg-slate-950/90 border-2 border-amber-400/70 rounded-xl px-3.5 py-1.5 text-center">
            <div class="text-[10px] font-bold text-amber-300 uppercase tracking-wider">房间号 / Código</div>
            <div id="host-room-code" class="text-2xl sm:text-3xl font-black tracking-widest text-white tabular-nums">----</div>
          </div>
          <div class="flex flex-col gap-1">
            <button id="btn-copy-room" class="px-3 py-1 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-xs cursor-pointer transition">
              📋 复制房间号 / Copiar
            </button>
            <span id="host-peer-status" class="text-[11px] font-bold text-emerald-400">正在创建房间...</span>
          </div>
        </div>

        <!-- 4 Round Selector Pills -->
        <div class="host-hide-in-proj flex flex-wrap items-center gap-1.5">
          <button data-round="0" class="host-round-btn px-3 py-2 rounded-xl text-xs font-black border transition cursor-pointer">第一组 (13题)</button>
          <button data-round="1" class="host-round-btn px-3 py-2 rounded-xl text-xs font-black border transition cursor-pointer">第二组 (13题)</button>
          <button data-round="2" class="host-round-btn px-3 py-2 rounded-xl text-xs font-black border transition cursor-pointer">第三组 (13题)</button>
          <button data-round="3" class="host-round-btn px-3 py-2 rounded-xl text-xs font-black border transition cursor-pointer">第四组 (12题)</button>
        </div>

        <!-- Right Actions -->
        <div class="flex flex-wrap items-center gap-2">
          <button id="btn-host-projection" class="px-3 py-2 rounded-xl bg-purple-600/80 hover:bg-purple-500 border border-purple-300/60 text-white font-black text-xs cursor-pointer transition">
            📺 全屏观战投影 / Proyección
          </button>
          <button id="btn-host-manual" class="host-hide-in-proj px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-amber-400/45 text-amber-200 font-bold text-xs cursor-pointer transition">
            ✍️ 手动录入 / Manual
          </button>
          <button id="btn-host-podium" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-400 hover:brightness-110 text-slate-950 font-black text-xs cursor-pointer transition">
            🏆 最终总榜 / Podio
          </button>
        </div>
      </div>

      <!-- Team Cumulative Banner -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
        <!-- Red Team Cumulative -->
        <div class="glass-panel rounded-2xl px-4 py-2.5 border-rose-500/50 bg-rose-950/30 flex items-center justify-between gap-3">
          <div class="flex items-center gap-2.5 min-w-0">
            <span class="px-2.5 py-1 rounded-lg bg-rose-600 text-white font-black text-xs shrink-0">红队 / ROJO</span>
            <input id="host-t0-name" type="text" value="红队" maxlength="12"
              class="bg-slate-900/80 border border-rose-400/40 rounded-lg px-2.5 py-1 text-base font-black text-white w-28 sm:w-36 focus:outline-none focus:border-amber-400" />
          </div>
          <div class="flex items-center gap-4 text-right shrink-0">
            <div>
              <div class="text-[10px] text-rose-200 font-bold">团队总分 / Total</div>
              <div id="host-t0-cum-score" class="text-2xl font-black text-amber-300 tabular-nums">0<span class="text-xs text-slate-400">/51</span></div>
            </div>
            <div>
              <div class="text-[10px] text-rose-200 font-bold">团队总时长 / Tiempo</div>
              <div id="host-t0-cum-time" class="text-lg font-black text-white tabular-nums">0.0s</div>
            </div>
          </div>
        </div>

        <!-- Blue Team Cumulative -->
        <div class="glass-panel rounded-2xl px-4 py-2.5 border-blue-500/50 bg-blue-950/30 flex items-center justify-between gap-3">
          <div class="flex items-center gap-2.5 min-w-0">
            <span class="px-2.5 py-1 rounded-lg bg-blue-600 text-white font-black text-xs shrink-0">蓝队 / AZUL</span>
            <input id="host-t1-name" type="text" value="蓝队" maxlength="12"
              class="bg-slate-900/80 border border-blue-400/40 rounded-lg px-2.5 py-1 text-base font-black text-white w-28 sm:w-36 focus:outline-none focus:border-cyan-300" />
          </div>
          <div class="flex items-center gap-4 text-right shrink-0">
            <div>
              <div class="text-[10px] text-blue-200 font-bold">团队总分 / Total</div>
              <div id="host-t1-cum-score" class="text-2xl font-black text-cyan-300 tabular-nums">0<span class="text-xs text-slate-400">/51</span></div>
            </div>
            <div>
              <div class="text-[10px] text-blue-200 font-bold">团队总时长 / Tiempo</div>
              <div id="host-t1-cum-time" class="text-lg font-black text-white tabular-nums">0.0s</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Relay Handoff Summary Banner -->
      <div id="host-handoff-banner" class="hidden glass-panel rounded-2xl p-3 border-amber-400/60 bg-amber-950/30 flex flex-wrap items-center justify-between gap-3">
        <div>
          <div id="host-handoff-title" class="text-sm sm:text-base font-black text-amber-300">✅ 第一组已完成！请第二组队员上场</div>
          <div id="host-handoff-detail" class="text-xs text-slate-200 mt-0.5">上组战绩与累计总分已自动更新。</div>
        </div>
        <button id="btn-host-next-round" class="px-4 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-xs sm:text-sm cursor-pointer transition">
          ➡️ 切换至下一组 / Siguiente Ronda
        </button>
      </div>

      <!-- ==================== DUAL-SCREEN LIVE PK SPECTATOR ARENA ==================== -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-3.5">
        <!-- RED TEAM LIVE PK SCREEN -->
        <div class="glass-panel rounded-3xl p-3.5 sm:p-4 border-2 border-rose-500/60 flex flex-col gap-2.5 relative overflow-hidden">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <span class="px-2 py-0.5 rounded-md bg-rose-600 text-white font-black text-[11px]">🔴 红队</span>
              <span id="spec-p0-name" class="text-lg sm:text-xl font-black text-white truncate">红队1号</span>
              <span id="spec-p0-ctrl" class="px-2 py-0.5 rounded-md bg-slate-800 text-slate-300 text-[10px] font-bold">📷 AR</span>
            </div>
            <div class="flex items-center gap-2">
              <span id="spec-r-label-0" class="text-[11px] font-bold text-rose-300">第一组 (13题)</span>
              <span id="spec-p0-conn" class="px-2.5 py-0.5 rounded-full text-[11px] font-black bg-slate-800 text-slate-400 border border-slate-600">
                ⚪ 等待连接
              </span>
            </div>
          </div>

          <div class="grid grid-cols-4 gap-2 bg-slate-950/80 rounded-2xl p-2 border border-rose-500/30 text-center">
            <div>
              <div class="text-[10px] text-slate-400">进度 / Prog.</div>
              <div id="spec-p0-prog-text" class="text-sm sm:text-base font-black text-white tabular-nums">0 / 13</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">本组得分 / Pts</div>
              <div id="spec-p0-score" class="text-sm sm:text-base font-black text-amber-400 tabular-nums">0</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">用时 / Tiempo</div>
              <div id="spec-p0-time" class="text-sm sm:text-base font-black text-rose-300 tabular-nums">0.0s</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">正确率 / Prec.</div>
              <div id="spec-p0-acc" class="text-sm sm:text-base font-black text-emerald-400 tabular-nums">0%</div>
            </div>
          </div>
          <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden border border-rose-500/35">
            <div id="spec-p0-prog-bar" class="h-full w-0 bg-gradient-to-r from-rose-600 to-amber-400 transition-all duration-300"></div>
          </div>

          <!-- MIRRORED STUDENT AR QUIZ STAGE (RED) -->
          <div id="host-stage-0" class="host-arena-stage relative rounded-2xl border border-rose-400/40 bg-slate-950/90 overflow-hidden min-h-[300px] sm:min-h-[330px] flex flex-col justify-between p-3">
            <video id="host-video-0" class="host-remote-video" autoplay playsinline muted></video>
            <div class="absolute inset-0 bg-gradient-to-b from-rose-950/45 via-slate-950/55 to-slate-950/85 pointer-events-none"></div>

            <div id="host-cursor-0" class="host-mini-cursor">
              <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-[0_0_10px_rgba(251,191,36,0.95)]">
                <circle cx="50" cy="50" r="38" fill="rgba(245,158,11,0.2)" stroke="#fde047" stroke-width="5" />
                <circle cx="50" cy="50" r="11" fill="#fbbf24" stroke="#fff" stroke-width="3" />
              </svg>
            </div>

            <div id="host-overlay-0" class="relative z-20 flex-1 flex flex-col items-center justify-center text-center p-4">
              <div class="text-4xl mb-2">✈️</div>
              <div id="host-overlay-title-0" class="text-base sm:text-lg font-black text-rose-200">等待红队选手连入并开赛...</div>
              <div id="host-overlay-sub-0" class="text-xs text-slate-400 mt-1">Esperando al jugador del Equipo Rojo</div>
            </div>

            <div id="host-live-quiz-0" class="hidden relative z-10 flex-1 flex flex-col justify-between gap-2">
              <div>
                <div class="flex items-center justify-between text-xs font-bold mb-1">
                  <span id="host-q-badge-0" class="px-2.5 py-0.5 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-[11px] font-black">🇪🇸 选西语</span>
                  <span class="px-2 py-0.5 rounded-lg bg-slate-900/90 border border-amber-400/40 text-white font-black tabular-nums">
                    ⏱️ <span id="host-q-timer-0">10.0</span>s
                  </span>
                </div>
                <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                  <div id="host-q-timerbar-0" class="h-full w-full bg-gradient-to-r from-amber-400 to-rose-500 transition-all duration-75"></div>
                </div>
              </div>

              <div class="text-center py-1">
                <div id="host-q-hanzi-0" class="text-3xl sm:text-4xl font-black text-white tracking-wider drop-shadow">电脑</div>
                <div id="host-q-fb-0" class="h-5 text-xs font-black text-amber-200 mt-0.5">✋ 答题中 / Respondiendo...</div>
              </div>

              <div class="grid grid-cols-3 gap-2">
                <div id="host-opt-0-0" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-0-0" class="dwell-fill"></div>
                  <div id="host-bar-0-0" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-rose-600 text-white font-black text-xs flex items-center justify-center mb-1">A</span>
                  <span id="host-text-0-0" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
                <div id="host-opt-0-1" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-0-1" class="dwell-fill"></div>
                  <div id="host-bar-0-1" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-rose-600 text-white font-black text-xs flex items-center justify-center mb-1">B</span>
                  <span id="host-text-0-1" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
                <div id="host-opt-0-2" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-0-2" class="dwell-fill"></div>
                  <div id="host-bar-0-2" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-rose-600 text-white font-black text-xs flex items-center justify-center mb-1">C</span>
                  <span id="host-text-0-2" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- BLUE TEAM LIVE PK SCREEN -->
        <div class="glass-panel rounded-3xl p-3.5 sm:p-4 border-2 border-blue-500/60 flex flex-col gap-2.5 relative overflow-hidden">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <span class="px-2 py-0.5 rounded-md bg-blue-600 text-white font-black text-[11px]">🔵 蓝队</span>
              <span id="spec-p1-name" class="text-lg sm:text-xl font-black text-white truncate">蓝队1号</span>
              <span id="spec-p1-ctrl" class="px-2 py-0.5 rounded-md bg-slate-800 text-slate-300 text-[10px] font-bold">📷 AR</span>
            </div>
            <div class="flex items-center gap-2">
              <span id="spec-r-label-1" class="text-[11px] font-bold text-blue-300">第一组 (13题)</span>
              <span id="spec-p1-conn" class="px-2.5 py-0.5 rounded-full text-[11px] font-black bg-slate-800 text-slate-400 border border-slate-600">
                ⚪ 等待连接
              </span>
            </div>
          </div>

          <div class="grid grid-cols-4 gap-2 bg-slate-950/80 rounded-2xl p-2 border border-blue-500/30 text-center">
            <div>
              <div class="text-[10px] text-slate-400">进度 / Prog.</div>
              <div id="spec-p1-prog-text" class="text-sm sm:text-base font-black text-white tabular-nums">0 / 13</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">本组得分 / Pts</div>
              <div id="spec-p1-score" class="text-sm sm:text-base font-black text-cyan-300 tabular-nums">0</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">用时 / Tiempo</div>
              <div id="spec-p1-time" class="text-sm sm:text-base font-black text-blue-300 tabular-nums">0.0s</div>
            </div>
            <div>
              <div class="text-[10px] text-slate-400">正确率 / Prec.</div>
              <div id="spec-p1-acc" class="text-sm sm:text-base font-black text-emerald-400 tabular-nums">0%</div>
            </div>
          </div>
          <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden border border-blue-500/35">
            <div id="spec-p1-prog-bar" class="h-full w-0 bg-gradient-to-r from-blue-600 to-cyan-400 transition-all duration-300"></div>
          </div>

          <!-- MIRRORED STUDENT AR QUIZ STAGE (BLUE) -->
          <div id="host-stage-1" class="host-arena-stage relative rounded-2xl border border-blue-400/40 bg-slate-950/90 overflow-hidden min-h-[300px] sm:min-h-[330px] flex flex-col justify-between p-3">
            <video id="host-video-1" class="host-remote-video" autoplay playsinline muted></video>
            <div class="absolute inset-0 bg-gradient-to-b from-blue-950/45 via-slate-950/55 to-slate-950/85 pointer-events-none"></div>

            <div id="host-cursor-1" class="host-mini-cursor">
              <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-[0_0_10px_rgba(251,191,36,0.95)]">
                <circle cx="50" cy="50" r="38" fill="rgba(245,158,11,0.2)" stroke="#fde047" stroke-width="5" />
                <circle cx="50" cy="50" r="11" fill="#fbbf24" stroke="#fff" stroke-width="3" />
              </svg>
            </div>

            <div id="host-overlay-1" class="relative z-20 flex-1 flex flex-col items-center justify-center text-center p-4">
              <div class="text-4xl mb-2">✈️</div>
              <div id="host-overlay-title-1" class="text-base sm:text-lg font-black text-blue-200">等待蓝队选手连入并开赛...</div>
              <div id="host-overlay-sub-1" class="text-xs text-slate-400 mt-1">Esperando al jugador del Equipo Azul</div>
            </div>

            <div id="host-live-quiz-1" class="hidden relative z-10 flex-1 flex flex-col justify-between gap-2">
              <div>
                <div class="flex items-center justify-between text-xs font-bold mb-1">
                  <span id="host-q-badge-1" class="px-2.5 py-0.5 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-[11px] font-black">🇪🇸 选西语</span>
                  <span class="px-2 py-0.5 rounded-lg bg-slate-900/90 border border-amber-400/40 text-white font-black tabular-nums">
                    ⏱️ <span id="host-q-timer-1">10.0</span>s
                  </span>
                </div>
                <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                  <div id="host-q-timerbar-1" class="h-full w-full bg-gradient-to-r from-amber-400 to-cyan-400 transition-all duration-75"></div>
                </div>
              </div>

              <div class="text-center py-1">
                <div id="host-q-hanzi-1" class="text-3xl sm:text-4xl font-black text-white tracking-wider drop-shadow">电脑</div>
                <div id="host-q-fb-1" class="h-5 text-xs font-black text-amber-200 mt-0.5">✋ 答题中 / Respondiendo...</div>
              </div>

              <div class="grid grid-cols-3 gap-2">
                <div id="host-opt-1-0" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-1-0" class="dwell-fill"></div>
                  <div id="host-bar-1-0" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-blue-600 text-white font-black text-xs flex items-center justify-center mb-1">A</span>
                  <span id="host-text-1-0" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
                <div id="host-opt-1-1" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-1-1" class="dwell-fill"></div>
                  <div id="host-bar-1-1" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-blue-600 text-white font-black text-xs flex items-center justify-center mb-1">B</span>
                  <span id="host-text-1-1" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
                <div id="host-opt-1-2" class="host-opt-card rounded-xl p-2 text-center flex flex-col items-center justify-center min-h-[78px]">
                  <div id="host-fill-1-2" class="dwell-fill"></div>
                  <div id="host-bar-1-2" class="dwell-bar"></div>
                  <span class="relative z-10 w-6 h-6 rounded-full bg-blue-600 text-white font-black text-xs flex items-center justify-center mb-1">C</span>
                  <span id="host-text-1-2" class="relative z-10 text-xs sm:text-sm font-extrabold text-white leading-tight break-words">-</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Start Current Round Button -->
      <button id="btn-host-start-round" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-rose-600 via-amber-500 to-blue-600 hover:brightness-110 active:scale-[0.99] text-white font-black text-base sm:text-xl tracking-wider shadow-[0_0_32px_rgba(245,158,11,0.45)] border border-white/30 transition cursor-pointer">
        🚀 开始本组 PK / Iniciar Ronda 1
      </button>

      <!-- Collapsible 4-Player Roster & Round Score Table -->
      <div class="host-hide-in-proj glass-panel rounded-2xl p-4">
        <div class="flex items-center justify-between mb-2.5">
          <h3 class="text-sm font-black text-amber-300">📋 四组接力名单与各轮战绩 / Alineación y Marcador por Ronda</h3>
          <span class="text-[11px] text-slate-400">学生连入时将自动更新本轮姓名，老师也可随时编辑</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-700 text-slate-400">
                <th class="py-2 px-2 text-left">组别 / Ronda</th>
                <th class="py-2 px-2 text-left text-rose-300">红队队员 / Equipo Rojo</th>
                <th class="py-2 px-2 text-center text-rose-300">得分 / 用时</th>
                <th class="py-2 px-2 text-left text-blue-300">蓝队队员 / Equipo Azul</th>
                <th class="py-2 px-2 text-center text-blue-300">得分 / 用时</th>
              </tr>
            </thead>
            <tbody id="host-roster-body" class="divide-y divide-slate-800/80">
              <!-- Rendered by JS -->
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== MODAL: HOST MANUAL SCORE ENTRY ==================== -->
  <div id="modal-manual" class="fixed inset-0 z-[70] hidden-screen flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
    <div class="glass-panel boarding-gold-border rounded-3xl p-6 w-full max-w-md">
      <h3 class="text-xl font-black text-amber-300 mb-1">✍️ 手动录入兜底成绩</h3>
      <p class="text-xs text-slate-300 mb-4">Ingreso Manual (para estudiantes en Modo Individual)</p>

      <div class="space-y-3 text-sm">
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">选择组别 / Ronda</label>
          <select id="manual-round" class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-600 text-white font-bold">
            <option value="0">第一组 / Ronda 1 (13题)</option>
            <option value="1">第二组 / Ronda 2 (13题)</option>
            <option value="2">第三组 / Ronda 3 (13题)</option>
            <option value="3">第四组 / Ronda 4 (12题)</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">选择队伍 / Equipo</label>
          <select id="manual-team" class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-600 text-white font-bold">
            <option value="0">红队 / Equipo Rojo</option>
            <option value="1">蓝队 / Equipo Azul</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">学生姓名 / Nombre del Estudiante</label>
          <input id="manual-name" type="text" maxlength="14" placeholder="选填 / Opcional"
            class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-600 text-white font-bold" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-300 mb-1">本组得分 / Puntos</label>
            <input id="manual-score" type="number" min="0" max="13" value="11"
              class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-600 text-amber-300 font-black" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-300 mb-1">答题用时(秒) / Segundos</label>
            <input id="manual-time" type="number" min="0" max="130" step="0.1" value="48.0"
              class="w-full px-3 py-2 rounded-xl bg-slate-900 border border-slate-600 text-cyan-300 font-black" />
          </div>
        </div>
      </div>

      <div class="flex gap-3 mt-6">
        <button id="btn-manual-cancel" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-sm cursor-pointer">
          取消 / Cancelar
        </button>
        <button id="btn-manual-save" class="flex-1 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-sm cursor-pointer">
          💾 保存计入总榜 / Guardar
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== SCREEN 2: HOST FINAL PODIUM ==================== -->
  <section id="screen-podium" class="fixed inset-0 z-40 hidden-screen flex items-center justify-center p-3 sm:p-5 pt-16 bg-slate-950/80 backdrop-blur-md overflow-y-auto custom-scroll">
    <div class="glass-panel boarding-gold-border rounded-3xl p-5 sm:p-8 w-full max-w-4xl my-auto text-center">
      <div class="text-5xl mb-1">🏆</div>
      <h2 id="podium-winner-banner" class="text-2xl sm:text-4xl font-black text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-400 to-amber-500 mb-1">
        恭喜 红队 荣获总冠军！
      </h2>
      <p class="text-slate-300 text-xs sm:text-sm mb-5">
        全51词四组接力总榜 · 规则：总分高者胜；同分则答题总时长更短者胜 / Regla: Más puntos gana (desempate por menor tiempo)
      </p>

      <!-- Two Team Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-5">
        <div id="podium-card-0" class="bg-slate-900/90 rounded-2xl p-4 sm:p-5 border-2 border-rose-500/50 text-left relative">
          <div id="podium-crown-0" class="hidden absolute -top-3 right-4 px-3 py-0.5 rounded-full bg-amber-400 text-slate-950 font-black text-xs shadow">👑 总冠军 / Campeón</div>
          <div class="flex items-center gap-2 mb-3">
            <span class="px-2.5 py-0.5 rounded-md bg-rose-600 text-white font-black text-xs">ROJO</span>
            <span id="podium-name-0" class="text-xl font-black text-white truncate">红队</span>
          </div>
          <div class="grid grid-cols-3 gap-2 text-center bg-slate-950/75 rounded-xl p-3 border border-slate-800">
            <div>
              <div class="text-[11px] text-slate-400">总分 / Puntos</div>
              <div id="podium-score-0" class="text-2xl sm:text-3xl font-black text-amber-400">0<span class="text-xs text-slate-400">/51</span></div>
            </div>
            <div class="border-x border-slate-800">
              <div class="text-[11px] text-slate-400">总时长 / Tiempo</div>
              <div id="podium-time-0" class="text-xl sm:text-2xl font-black text-rose-300">0.0s</div>
            </div>
            <div>
              <div class="text-[11px] text-slate-400">正确率 / Precisión</div>
              <div id="podium-acc-0" class="text-xl sm:text-2xl font-black text-emerald-400">0%</div>
            </div>
          </div>
        </div>

        <div id="podium-card-1" class="bg-slate-900/90 rounded-2xl p-4 sm:p-5 border-2 border-blue-500/50 text-left relative">
          <div id="podium-crown-1" class="hidden absolute -top-3 right-4 px-3 py-0.5 rounded-full bg-amber-400 text-slate-950 font-black text-xs shadow">👑 总冠军 / Campeón</div>
          <div class="flex items-center gap-2 mb-3">
            <span class="px-2.5 py-0.5 rounded-md bg-blue-600 text-white font-black text-xs">AZUL</span>
            <span id="podium-name-1" class="text-xl font-black text-white truncate">蓝队</span>
          </div>
          <div class="grid grid-cols-3 gap-2 text-center bg-slate-950/75 rounded-xl p-3 border border-slate-800">
            <div>
              <div class="text-[11px] text-slate-400">总分 / Puntos</div>
              <div id="podium-score-1" class="text-2xl sm:text-3xl font-black text-amber-400">0<span class="text-xs text-slate-400">/51</span></div>
            </div>
            <div class="border-x border-slate-800">
              <div class="text-[11px] text-slate-400">总时长 / Tiempo</div>
              <div id="podium-time-1" class="text-xl sm:text-2xl font-black text-cyan-300">0.0s</div>
            </div>
            <div>
              <div class="text-[11px] text-slate-400">正确率 / Precisión</div>
              <div id="podium-acc-1" class="text-xl sm:text-2xl font-black text-emerald-400">0%</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 4-Round Relay Breakdown -->
      <div class="bg-slate-900/85 border border-slate-700/80 rounded-2xl p-4 mb-5 text-left">
        <h3 class="text-sm font-black text-amber-300 mb-2.5">📋 四组接力明细表 / Detalle de las 4 Rondas</h3>
        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-700 text-slate-400">
                <th class="py-2 px-2 text-left">组别 / Ronda</th>
                <th id="podium-th-0" class="py-2 px-2 text-left text-rose-300">红队选手</th>
                <th class="py-2 px-2 text-center text-rose-300">得分 / 用时</th>
                <th id="podium-th-1" class="py-2 px-2 text-left text-blue-300">蓝队选手</th>
                <th class="py-2 px-2 text-center text-blue-300">得分 / 用时</th>
              </tr>
            </thead>
            <tbody id="podium-breakdown-body" class="divide-y divide-slate-800/80"></tbody>
          </table>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row gap-3">
        <button id="btn-podium-back" class="flex-1 py-3.5 rounded-2xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-sm sm:text-base border border-slate-600 cursor-pointer">
          ← 返回裁判大屏 / Volver al Panel
        </button>
        <button id="btn-podium-reset" class="flex-1 py-3.5 rounded-2xl bg-gradient-to-r from-rose-600 via-amber-500 to-blue-600 hover:brightness-110 text-white font-black text-sm sm:text-base cursor-pointer">
          🔄 清空成绩开始新赛 / Nueva Partida
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 3: STUDENT ONLINE JOIN ==================== -->
  <section id="screen-student-join" class="fixed inset-0 z-30 hidden-screen flex items-center justify-center p-4 pt-16 overflow-y-auto custom-scroll">
    <div class="glass-panel boarding-gold-border rounded-3xl p-6 sm:p-8 w-full max-w-lg my-auto">
      <div class="text-center mb-5">
        <span class="inline-block px-3 py-1 rounded-full bg-rose-500/20 border border-rose-400/50 text-rose-300 text-xs font-black mb-2">
          ✋ 学生联机参赛 / Sala en Vivo
        </span>
        <h2 class="text-2xl sm:text-3xl font-black text-white">加入教师房间 / Unirse a la Sala</h2>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-amber-300 mb-1">4 位房间号 / Código de Sala (4 dígitos)</label>
          <input id="join-room-code" type="text" maxlength="4" inputmode="numeric" placeholder="例如 / Ej: 5280"
            class="w-full px-4 py-3 rounded-2xl bg-slate-900/90 border-2 border-amber-400/50 focus:border-amber-300 focus:outline-none text-center text-2xl font-black tracking-[0.35em] text-amber-200" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">你的名字 / Tu Nombre</label>
          <input id="join-player-name" type="text" maxlength="14" placeholder="输入姓名 / Escribe tu nombre"
            class="w-full px-4 py-3 rounded-2xl bg-slate-900/90 border border-slate-600 focus:border-amber-400 focus:outline-none text-white font-bold text-base" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1.5">选择你的队伍 / Elige tu Equipo</label>
          <div class="grid grid-cols-2 gap-3">
            <button type="button" data-team="0" class="join-team-btn py-3 px-3 rounded-2xl border-2 border-rose-500 bg-rose-600/35 text-white font-black text-sm cursor-pointer transition">
              🔴 红队<br><span class="text-xs font-bold text-rose-200">Equipo Rojo</span>
            </button>
            <button type="button" data-team="1" class="join-team-btn py-3 px-3 rounded-2xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-sm cursor-pointer transition">
              🔵 蓝队<br><span class="text-xs font-bold text-slate-400">Equipo Azul</span>
            </button>
          </div>
        </div>

        <button id="btn-join-connect" class="w-full py-4 mt-2 rounded-2xl bg-gradient-to-r from-rose-600 via-amber-500 to-blue-600 hover:brightness-110 text-white font-black text-base sm:text-lg shadow-xl border border-white/25 cursor-pointer transition">
          🚀 连接房间并开启摄像头 / Conectar y Activar Cámara
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 4: STUDENT ONLINE WAITING LOBBY ==================== -->
  <section id="screen-student-lobby" class="fixed inset-0 z-30 hidden-screen flex flex-col items-center justify-center p-4 pt-16">
    <div class="glass-panel boarding-gold-border rounded-3xl p-6 sm:p-7 w-full max-w-xl text-center">
      <div class="inline-flex items-center gap-2 px-4 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/50 text-emerald-300 text-xs font-black mb-3">
        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
        <span id="lobby-conn-badge">已连接房间 / Conectado a la sala</span>
      </div>

      <h2 class="text-2xl sm:text-3xl font-black text-white mb-1">
        等待老师开始本组 PK...
      </h2>
      <p class="text-amber-300 font-bold text-sm mb-4">
        Conectado, esperando a que el profesor inicie la ronda...
      </p>

      <div class="bg-slate-900/85 border border-slate-700 rounded-2xl p-4 mb-4 text-xs sm:text-sm text-slate-200 space-y-1.5">
        <div>👤 参赛者 / Jugador: <strong id="lobby-info-name" class="text-amber-300">-</strong> · <strong id="lobby-info-team" class="text-white">-</strong></div>
        <div class="text-slate-300">✋ 现在可以举起手掌，测试金色光标悬停下方按钮 2 秒！</div>
        <div class="text-slate-400 text-xs">Levanta tu mano ahora para probar el cursor AR en el botón de prueba.</div>
      </div>

      <!-- Interactive AR Hand Test Target -->
      <div id="lobby-test-target" class="option-card rounded-2xl py-4 px-5 mx-auto max-w-sm cursor-pointer">
        <div id="lobby-test-fill" class="dwell-fill"></div>
        <div id="lobby-test-bar" class="dwell-bar"></div>
        <div class="relative z-10 font-black text-base text-amber-200">
          🎯 掌心悬停此处测试 (2秒)
        </div>
        <div id="lobby-test-sub" class="relative z-10 text-xs text-slate-300 mt-0.5">
          Mantén tu mano aquí 2s para probar
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 5: SOLO BACKUP SETUP ==================== -->
  <section id="screen-solo-setup" class="fixed inset-0 z-30 hidden-screen flex items-center justify-center p-4 pt-16 overflow-y-auto custom-scroll">
    <div class="glass-panel boarding-gold-border rounded-3xl p-6 sm:p-8 w-full max-w-lg my-auto">
      <div class="text-center mb-5">
        <span class="inline-block px-3 py-1 rounded-full bg-blue-500/20 border border-blue-400/50 text-blue-300 text-xs font-black mb-2">
          🎯 单人兜底模式 / Modo Individual
        </span>
        <h2 class="text-2xl sm:text-3xl font-black text-white">独立参赛设置 / Configuración</h2>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">你的名字 / Tu Nombre</label>
          <input id="solo-player-name" type="text" maxlength="14" placeholder="输入姓名 / Escribe tu nombre"
            class="w-full px-4 py-3 rounded-2xl bg-slate-900/90 border border-slate-600 focus:border-amber-400 focus:outline-none text-white font-bold text-base" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1.5">所属队伍 / Tu Equipo</label>
          <div class="grid grid-cols-2 gap-3">
            <button type="button" data-team="0" class="solo-team-btn py-2.5 px-3 rounded-2xl border-2 border-rose-500 bg-rose-600/35 text-white font-black text-sm cursor-pointer transition">
              🔴 红队 / Equipo Rojo
            </button>
            <button type="button" data-team="1" class="solo-team-btn py-2.5 px-3 rounded-2xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-sm cursor-pointer transition">
              🔵 蓝队 / Equipo Azul
            </button>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-300 mb-1.5">选择组别 / Elige tu Ronda</label>
          <div class="grid grid-cols-2 gap-2.5">
            <button type="button" data-round="0" class="solo-round-btn py-2.5 px-3 rounded-xl border-2 border-amber-400 bg-amber-500/25 text-amber-200 font-black text-xs sm:text-sm cursor-pointer">
              第一组 / Ronda 1 (13题)
            </button>
            <button type="button" data-round="1" class="solo-round-btn py-2.5 px-3 rounded-xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-xs sm:text-sm cursor-pointer">
              第二组 / Ronda 2 (13题)
            </button>
            <button type="button" data-round="2" class="solo-round-btn py-2.5 px-3 rounded-xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-xs sm:text-sm cursor-pointer">
              第三组 / Ronda 3 (13题)
            </button>
            <button type="button" data-round="3" class="solo-round-btn py-2.5 px-3 rounded-xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-xs sm:text-sm cursor-pointer">
              第四组 / Ronda 4 (12题)
            </button>
          </div>
        </div>

        <button id="btn-solo-start" class="w-full py-4 mt-2 rounded-2xl bg-gradient-to-r from-blue-600 via-amber-500 to-rose-600 hover:brightness-110 text-white font-black text-base sm:text-lg shadow-xl border border-white/25 cursor-pointer transition">
          📷 开启摄像头并开始 / Iniciar con Cámara AR
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 6: STUDENT FULL-SCREEN AR QUIZ ==================== -->
  <section id="screen-quiz" class="fixed inset-0 z-20 hidden-screen flex flex-col justify-between pt-14 pb-4 px-3 sm:px-6 max-w-6xl mx-auto w-full h-screen">
    <!-- Top HUD -->
    <div class="glass-panel rounded-2xl px-4 py-2.5 border-amber-400/40">
      <div class="flex items-center justify-between gap-2 flex-wrap">
        <div class="flex items-center gap-2 min-w-0">
          <span id="quiz-team-pill" class="px-2.5 py-0.5 rounded-lg bg-rose-600 text-white font-black text-xs shrink-0">红队</span>
          <span id="quiz-player-name" class="font-black text-base sm:text-lg text-amber-200 truncate">玩家</span>
          <span id="quiz-round-pill" class="hidden sm:inline-block px-2 py-0.5 rounded-md bg-slate-800 text-slate-300 text-xs font-bold">第一组</span>
        </div>

        <div class="flex items-center gap-3 sm:gap-5 shrink-0">
          <div class="text-xs sm:text-sm font-bold text-slate-300">
            进度 <span id="quiz-qnum" class="text-white text-base sm:text-xl font-black">1</span>/<span id="quiz-qtotal">13</span>
          </div>
          <div class="text-xs sm:text-sm font-bold text-amber-300">
            得分 <span id="quiz-score" class="text-lg sm:text-2xl font-black">0</span>
          </div>
          <div class="bg-slate-950/90 px-3 py-1 rounded-xl border border-amber-400/50 min-w-[78px] text-center">
            <span id="quiz-timer" class="text-lg sm:text-2xl font-black text-white tabular-nums">10.0</span><span class="text-xs text-slate-400 ml-0.5">s</span>
          </div>
        </div>
      </div>
      <!-- 10-second countdown bar -->
      <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden mt-2">
        <div id="quiz-timer-bar" class="h-full w-full bg-gradient-to-r from-amber-400 via-orange-400 to-rose-500 transition-all duration-75 ease-linear"></div>
      </div>
    </div>

    <!-- Center Question Card -->
    <div class="glass-panel boarding-gold-border rounded-3xl px-5 py-4 sm:py-6 my-3 text-center">
      <div id="quiz-type-badge" class="inline-block px-4 py-1 rounded-full bg-amber-500/20 border border-amber-400/50 text-amber-200 text-xs sm:text-base font-black mb-2">
        🇪🇸 选出正确的西语意思 / Elige el significado en español
      </div>
      <div id="quiz-hanzi" class="text-5xl sm:text-7xl font-black text-white tracking-wider drop-shadow-lg my-1">
        登机牌
      </div>
      <div id="quiz-feedback" class="h-6 mt-1 text-xs sm:text-base font-bold text-slate-300">
        ✋ 掌心悬停 2.0 秒锁定 / Mantén tu mano 2.0s sobre la opción
      </div>
    </div>

    <!-- Lower/Middle 3 Large Spaced Option Cards (A, B, C) -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-3 sm:gap-5 flex-1 max-h-[38vh] min-h-[180px]">
      <!-- Option A -->
      <div id="quiz-opt-0" data-idx="0" class="option-card rounded-3xl p-4 sm:p-5 flex md:flex-col items-center justify-start md:justify-center gap-3 text-left md:text-center cursor-pointer">
        <div id="quiz-fill-0" class="dwell-fill"></div>
        <div id="quiz-bar-0" class="dwell-bar"></div>
        <span class="relative z-10 w-11 h-11 sm:w-14 sm:h-14 rounded-full bg-gradient-to-br from-amber-400 to-rose-600 border-2 border-white/70 flex items-center justify-center font-black text-xl sm:text-2xl text-white shadow-lg shrink-0">A</span>
        <span id="quiz-text-0" class="relative z-10 text-lg sm:text-2xl font-extrabold text-white leading-snug break-words">-</span>
        <span class="relative z-10 hidden md:inline-block text-[11px] font-bold text-slate-400 mt-1">键盘快捷键 [1]</span>
      </div>

      <!-- Option B -->
      <div id="quiz-opt-1" data-idx="1" class="option-card rounded-3xl p-4 sm:p-5 flex md:flex-col items-center justify-start md:justify-center gap-3 text-left md:text-center cursor-pointer">
        <div id="quiz-fill-1" class="dwell-fill"></div>
        <div id="quiz-bar-1" class="dwell-bar"></div>
        <span class="relative z-10 w-11 h-11 sm:w-14 sm:h-14 rounded-full bg-gradient-to-br from-amber-400 to-rose-600 border-2 border-white/70 flex items-center justify-center font-black text-xl sm:text-2xl text-white shadow-lg shrink-0">B</span>
        <span id="quiz-text-1" class="relative z-10 text-lg sm:text-2xl font-extrabold text-white leading-snug break-words">-</span>
        <span class="relative z-10 hidden md:inline-block text-[11px] font-bold text-slate-400 mt-1">键盘快捷键 [2]</span>
      </div>

      <!-- Option C -->
      <div id="quiz-opt-2" data-idx="2" class="option-card rounded-3xl p-4 sm:p-5 flex md:flex-col items-center justify-start md:justify-center gap-3 text-left md:text-center cursor-pointer">
        <div id="quiz-fill-2" class="dwell-fill"></div>
        <div id="quiz-bar-2" class="dwell-bar"></div>
        <span class="relative z-10 w-11 h-11 sm:w-14 sm:h-14 rounded-full bg-gradient-to-br from-amber-400 to-rose-600 border-2 border-white/70 flex items-center justify-center font-black text-xl sm:text-2xl text-white shadow-lg shrink-0">C</span>
        <span id="quiz-text-2" class="relative z-10 text-lg sm:text-2xl font-extrabold text-white leading-snug break-words">-</span>
        <span class="relative z-10 hidden md:inline-block text-[11px] font-bold text-slate-400 mt-1">键盘快捷键 [3]</span>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 7: STUDENT RESULT CARD ==================== -->
  <section id="screen-student-result" class="fixed inset-0 z-40 hidden-screen flex items-center justify-center p-4 pt-16 bg-slate-950/75 backdrop-blur-md">
    <div class="glass-panel boarding-gold-border rounded-3xl p-6 sm:p-8 w-full max-w-lg text-center">
      <div class="text-5xl mb-2">🎉</div>
      <h2 class="text-2xl sm:text-3xl font-black text-amber-300 mb-1">本组答题完成！</h2>
      <p class="text-sm font-bold text-slate-300 mb-5">¡Ronda Completada!</p>

      <div class="bg-slate-900/90 border border-slate-700 rounded-2xl p-4 mb-5 text-left space-y-2 text-sm">
        <div class="flex justify-between">
          <span class="text-slate-400">参赛者 / Jugador:</span>
          <strong id="sres-name" class="text-white">-</strong>
        </div>
        <div class="flex justify-between">
          <span class="text-slate-400">队伍与组别 / Equipo y Ronda:</span>
          <strong id="sres-meta" class="text-amber-200">-</strong>
        </div>
      </div>

      <div class="grid grid-cols-3 gap-3 mb-6">
        <div class="bg-slate-900/90 rounded-2xl p-3 border border-amber-400/40">
          <div class="text-[11px] text-slate-400">得分 / Puntos</div>
          <div id="sres-score" class="text-2xl sm:text-3xl font-black text-amber-400 mt-0.5">0/13</div>
        </div>
        <div class="bg-slate-900/90 rounded-2xl p-3 border border-cyan-400/40">
          <div class="text-[11px] text-slate-400">总时长 / Tiempo</div>
          <div id="sres-time" class="text-2xl sm:text-3xl font-black text-cyan-300 mt-0.5">0.0s</div>
        </div>
        <div class="bg-slate-900/90 rounded-2xl p-3 border border-emerald-400/40">
          <div class="text-[11px] text-slate-400">正确率 / Precisión</div>
          <div id="sres-acc" class="text-2xl sm:text-3xl font-black text-emerald-400 mt-0.5">0%</div>
        </div>
      </div>

      <div id="sres-sync-note" class="hidden text-xs font-bold text-emerald-400 mb-4">
        ✅ 成绩已实时同步至老师裁判大屏！/ ¡Resultado enviado al profesor!
      </div>

      <div class="space-y-3">
        <button id="btn-copy-result" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-yellow-400 hover:brightness-110 text-slate-950 font-black text-base shadow-xl cursor-pointer transition">
          📋 一键复制战绩 / Copiar Resultado
        </button>
        <div class="grid grid-cols-2 gap-3">
          <button id="btn-sres-again" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-amber-200 font-bold text-xs sm:text-sm border border-slate-600 cursor-pointer">
            🔄 再玩一次 / Repetir
          </button>
          <button id="btn-sres-home" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-xs sm:text-sm border border-slate-600 cursor-pointer">
            🏠 返回首页 / Inicio
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== OVERLAY: 3-2-1-GO COUNTDOWN ==================== -->
  <div id="overlay-countdown" class="fixed inset-0 z-[75] hidden-screen flex flex-col items-center justify-center bg-slate-950/80 backdrop-blur-md text-center px-4">
    <div id="countdown-label" class="text-amber-300 font-black text-lg sm:text-2xl tracking-widest mb-2">
      第一组即将开始 / ¡Prepárate!
    </div>
    <div id="countdown-number" class="text-8xl sm:text-9xl font-black text-transparent bg-clip-text bg-gradient-to-b from-amber-200 via-amber-400 to-rose-500 drop-shadow-[0_0_45px_rgba(251,191,36,0.8)]">
      3
    </div>
  </div>

  <!-- ==================== MODAL: CAMERA CONFLICT BILINGUAL ALERT ==================== -->
  <div id="modal-camera-error" class="fixed inset-0 z-[85] hidden-screen flex items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md">
    <div class="glass-panel border-2 border-rose-500/70 rounded-3xl p-6 w-full max-w-lg text-center">
      <div class="text-5xl mb-2">📷⚠️</div>
      <h3 class="text-xl sm:text-2xl font-black text-rose-300 mb-1">
        摄像头无法启动 / Error de Cámara
      </h3>
      <p id="cam-err-reason" class="text-xs font-bold text-amber-300 mb-3"></p>

      <div class="bg-slate-900/90 border border-slate-700 rounded-2xl p-4 text-left text-xs sm:text-sm space-y-2.5 mb-5">
        <p class="text-slate-200 leading-relaxed">
          <strong class="text-amber-300">🇨🇳 中文提示：</strong>如果您正在使用 Zoom、Teams 或腾讯会议，摄像头可能被会议软件占用。请先在会议中<strong>暂时关闭摄像头</strong>，再点击下方“重试摄像头”；或者直接切换为“鼠标/触屏/键盘模式”照常比赛！
        </p>
        <p class="text-slate-300 leading-relaxed">
          <strong class="text-cyan-300">🇪🇸 Español:</strong> Si estás en Zoom, Teams o Meet, la cámara puede estar ocupada. <strong>Apaga temporalmente tu cámara</strong> en la videollamada y pulsa "Reintentar Cámara", o cambia al "Modo Ratón y Teclado" para jugar sin cámara.
        </p>
      </div>

      <div class="flex flex-col sm:flex-row gap-3">
        <button id="btn-retry-camera" class="flex-1 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black text-sm cursor-pointer">
          🔄 重试摄像头 / Reintentar Cámara
        </button>
        <button id="btn-use-fallback" class="flex-1 py-3 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-black text-sm cursor-pointer">
          🖱️ 鼠标/触屏/键盘 / Modo Ratón
        </button>
      </div>
    </div>
  </div>

  <script>
    /**
     * =========================================================================
     * 1. EXACT 51-WORD VOCABULARY POOL (Lección 20 生词表 1 & 2, NO 补充词语)
     *    Fixed into 4 rounds: 13 + 13 + 13 + 12 = 51
     *    Balanced types: 26 Spanish-meaning ('es') + 25 Pinyin ('pinyin')
     * =========================================================================
     */
    const VOCAB_ROUNDS = [
      // Round 1 (13 words: 7 es, 6 pinyin)
      [
        { hanzi: "背包", pinyin: "bēibāo", es: "mochila", type: "es" },
        { hanzi: "靠", pinyin: "kào", es: "(sentarse) junto a; recostarse; apoyarse en", type: "pinyin" },
        { hanzi: "窗户", pinyin: "chuānghu", es: "ventana", type: "es" },
        { hanzi: "座位", pinyin: "zuòwèi", es: "asiento", type: "pinyin" },
        { hanzi: "过道", pinyin: "guòdào", es: "pasillo", type: "es" },
        { hanzi: "行李箱", pinyin: "xínglixiāng", es: "maleta; valija; equipaje", type: "pinyin" },
        { hanzi: "行李", pinyin: "xíngli", es: "equipaje", type: "es" },
        { hanzi: "托运", pinyin: "tuōyùn", es: "facturar; despachar (el equipaje)", type: "pinyin" },
        { hanzi: "超重", pinyin: "chāozhòng", es: "exceder el peso", type: "es" },
        { hanzi: "超", pinyin: "chāo", es: "exceder; sobrepasar", type: "pinyin" },
        { hanzi: "公斤", pinyin: "gōngjīn", es: "kilogramo", type: "es" },
        { hanzi: "登机牌", pinyin: "dēngjīpái", es: "tarjeta de embarque", type: "pinyin" },
        { hanzi: "登机", pinyin: "dēngjī", es: "abordar el avión", type: "es" }
      ],
      // Round 2 (13 words: 6 es, 7 pinyin)
      [
        { hanzi: "牌", pinyin: "pái", es: "tarjeta; pase; licencia", type: "pinyin" },
        { hanzi: "电脑", pinyin: "diànnǎo", es: "computadora", type: "es" },
        { hanzi: "外衣", pinyin: "wàiyī", es: "chaqueta", type: "pinyin" },
        { hanzi: "鞋子", pinyin: "xiézi", es: "zapatos", type: "es" },
        { hanzi: "鞋", pinyin: "xié", es: "zapatos", type: "pinyin" },
        { hanzi: "脱", pinyin: "tuō", es: "quitar (zapatos, ropa, etc.)", type: "es" },
        { hanzi: "筐", pinyin: "kuāng", es: "cesto; canasta", type: "pinyin" },
        { hanzi: "瓶子", pinyin: "píngzi", es: "botella", type: "es" },
        { hanzi: "瓶", pinyin: "píng", es: "botella", type: "pinyin" },
        { hanzi: "哎呀", pinyin: "āiyā", es: "oh; ay (expresión de sorpresa)", type: "es" },
        { hanzi: "哎", pinyin: "āi", es: "ah; sí", type: "pinyin" },
        { hanzi: "广播", pinyin: "guǎngbō", es: "altavoz / emitir (radio)", type: "es" },
        { hanzi: "航班", pinyin: "hángbān", es: "vuelo", type: "pinyin" }
      ],
      // Round 3 (13 words: 7 es, 6 pinyin)
      [
        { hanzi: "班", pinyin: "bān", es: "turno de vuelo", type: "es" },
        { hanzi: "白小燕", pinyin: "Bái Xiǎoyàn", es: "Bai Xiaoyan", type: "pinyin" },
        { hanzi: "巧", pinyin: "qiǎo", es: "casual; fortuito", type: "es" },
        { hanzi: "俩", pinyin: "liǎ", es: "dos; (nosotros, vosotros, ellos) dos", type: "pinyin" },
        { hanzi: "称呼", pinyin: "chēnghu", es: "llamar a alguien / tratamiento", type: "es" },
        { hanzi: "经理", pinyin: "jīnglǐ", es: "gerente; director", type: "pinyin" },
        { hanzi: "父母", pinyin: "fùmǔ", es: "padres", type: "es" },
        { hanzi: "国际", pinyin: "guójì", es: "internacional / el mundo", type: "pinyin" },
        { hanzi: "贸易", pinyin: "màoyì", es: "comercio", type: "es" },
        { hanzi: "经济", pinyin: "jīngjì", es: "economía", type: "pinyin" },
        { hanzi: "机会", pinyin: "jīhuì", es: "oportunidad", type: "es" },
        { hanzi: "越来越", pinyin: "yuèláiyuè", es: "cada vez más", type: "pinyin" },
        { hanzi: "联系", pinyin: "liánxì", es: "contactar", type: "es" }
      ],
      // Round 4 (12 words: 6 es, 6 pinyin)
      [
        { hanzi: "希望", pinyin: "xīwàng", es: "esperar; desear / esperanza", type: "pinyin" },
        { hanzi: "待", pinyin: "dāi", es: "quedarse (en)", type: "es" },
        { hanzi: "了解", pinyin: "liǎojiě", es: "conocer; entender", type: "pinyin" },
        { hanzi: "更", pinyin: "gèng", es: "más; incluso más", type: "es" },
        { hanzi: "业务", pinyin: "yèwù", es: "negocio; trabajo profesional", type: "pinyin" },
        { hanzi: "习惯", pinyin: "xíguàn", es: "acostumbrarse a / costumbre", type: "es" },
        { hanzi: "生活", pinyin: "shēnghuó", es: "vida", type: "pinyin" },
        { hanzi: "微信", pinyin: "wēixìn", es: "WeChat", type: "es" },
        { hanzi: "说不定", pinyin: "shuōbudìng", es: "tal vez; quizás", type: "pinyin" },
        { hanzi: "出门", pinyin: "chūmén", es: "salir; ir de viaje", type: "es" },
        { hanzi: "中国通", pinyin: "zhōngguótōng", es: "sinólogo; experto en los asuntos de China", type: "pinyin" },
        { hanzi: "小燕子", pinyin: "Xiǎoyànzi", es: "Xiaoyanzi (pequeña golondrina)", type: "es" }
      ]
    ];

    const ALL_51_WORDS = VOCAB_ROUNDS.flat();
    const ROUND_LABELS = [
      "第一组 / Ronda 1",
      "第二组 / Ronda 2",
      "第三组 / Ronda 3",
      "第四组 / Ronda 4"
    ];
    const ROUND_SIZES = [13, 13, 13, 12];
    const TOTAL_WORDS = 51;
    const QUESTION_TIME_LIMIT = 10.0;
    const DWELL_MS = 2000;
    const RING_CIRCUMFERENCE = 2 * Math.PI * 40;

    const HAND_CONNECTIONS = [
      [0, 1], [1, 2], [2, 3], [3, 4],
      [0, 5], [5, 6], [6, 7], [7, 8],
      [5, 9], [9, 10], [10, 11], [11, 12],
      [9, 13], [13, 14], [14, 15], [15, 16],
      [13, 17], [17, 18], [18, 19], [19, 20],
      [0, 17]
    ];

    /**
     * =========================================================================
     * 2. GLOBAL APPLICATION STATE
     * =========================================================================
     */
    const state = {
      role: null,          // 'host' | 'online' | 'solo'
      screen: "landing",
      muted: false,
      fallbackMode: false, // true = Mouse / Touch / Keyboard; false = AR Camera

      // Camera & MediaPipe
      cameraActive: false,
      cameraStream: null,
      mpHands: null,
      mpBusy: false,
      latestLandmarks: [],
      pointer: { x: -200, y: -200, active: false },

      // Host State
      host: {
        peer: null,
        roomCode: "",
        currentRound: 0,
        projectionMode: false,
        conns: [null, null],
        mediaCalls: [null, null],
        live: [
          { phase: "idle", fallbackMode: false, qStartAt: 0, frozen: false, hanzi: "", badge: "", options: ["-", "-", "-"], hoveredOpt: -1, dwellProgress: 0, cursorX: -1, cursorY: -1, cursorActive: false, fbText: "", fbClass: "" },
          { phase: "idle", fallbackMode: false, qStartAt: 0, frozen: false, hanzi: "", badge: "", options: ["-", "-", "-"], hoveredOpt: -1, dwellProgress: 0, cursorX: -1, cursorY: -1, cursorActive: false, fbText: "", fbClass: "" }
        ],
        teams: [
          {
            name: "红队",
            players: ["红队1号", "红队2号", "红队3号", "红队4号"],
            rounds: [0, 1, 2, 3].map(r => ({ score: 0, time: 0, currentQ: 0, total: ROUND_SIZES[r], finished: false, played: false }))
          },
          {
            name: "蓝队",
            players: ["蓝队1号", "蓝队2号", "蓝队3号", "蓝队4号"],
            rounds: [0, 1, 2, 3].map(r => ({ score: 0, time: 0, currentQ: 0, total: ROUND_SIZES[r], finished: false, played: false }))
          }
        ]
      },

      // Student (Online & Solo) State
      student: {
        peer: null,
        conn: null,
        mediaCall: null,
        roomCode: "",
        name: "",
        teamIdx: 0,
        roundIdx: 0,
        questions: [],
        qIndex: 0,
        score: 0,
        totalTime: 0,
        qStartTime: 0,
        remainingTime: QUESTION_TIME_LIMIT,
        locked: false,
        finished: false,
        hoveredOpt: -1,
        dwellStart: 0,
        dwellProgress: 0,
        lastHoverSyncAt: 0,
        lobbyHover: false,
        lobbyDwellStart: 0
      }
    };

    const videoEl = document.getElementById("webcam-video");
    const lmCanvas = document.getElementById("landmark-canvas");
    const lmCtx = lmCanvas.getContext("2d");
    const cursorEl = document.getElementById("palm-cursor");
    const cursorRing = document.getElementById("palm-cursor-ring");

    /**
     * =========================================================================
     * 3. WEB AUDIO API SOUND EFFECTS
     * =========================================================================
     */
    let audioCtx = null;
    function ensureAudio() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AC();
      }
      if (audioCtx.state === "suspended") audioCtx.resume();
      return audioCtx;
    }

    function playSound(kind) {
      if (state.muted) return;
      try {
        const ctx = ensureAudio();
        const now = ctx.currentTime;
        if (kind === "tick") {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(660, now);
          gain.gain.setValueAtTime(0.05, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(now); osc.stop(now + 0.055);
        } else if (kind === "correct") {
          [523.25, 659.25, 783.99].forEach((f, i) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = "sine";
            osc.frequency.setValueAtTime(f, now + i * 0.055);
            gain.gain.setValueAtTime(0.14, now + i * 0.055);
            gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.055 + 0.22);
            osc.connect(gain); gain.connect(ctx.destination);
            osc.start(now + i * 0.055); osc.stop(now + i * 0.055 + 0.24);
          });
        } else if (kind === "wrong" || kind === "timeout") {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(240, now);
          osc.frequency.linearRampToValueAtTime(135, now + 0.25);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(now); osc.stop(now + 0.28);
        } else if (kind === "countdown") {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(440, now);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(now); osc.stop(now + 0.18);
        } else if (kind === "go") {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(880, now);
          gain.gain.setValueAtTime(0.2, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.34);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(now); osc.stop(now + 0.35);
        } else if (kind === "win") {
          [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = "sine";
            osc.frequency.setValueAtTime(f, now + i * 0.1);
            gain.gain.setValueAtTime(0.15, now + i * 0.1);
            gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.1 + 0.4);
            osc.connect(gain); gain.connect(ctx.destination);
            osc.start(now + i * 0.1); osc.stop(now + i * 0.1 + 0.42);
          });
        }
      } catch (e) {}
    }

    /**
     * =========================================================================
     * 4. UTILITIES: TOAST, CLIPBOARD, SHUFFLE, ANTI-PEEK QUESTION BUILDER
     * =========================================================================
     */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById("toast-box");
      box.textContent = msg;
      box.classList.remove("opacity-0");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add("opacity-0"), 3000);
    }

    function copyTextToClipboard(text) {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.left = "-9999px";
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
      } catch (e) {}
      document.body.removeChild(ta);
    }

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function buildAntiPeekRoundQuestions(roundIdx) {
      const roundWords = shuffle(VOCAB_ROUNDS[roundIdx]);
      return roundWords.map(word => {
        const isEs = word.type === "es";
        const correctVal = isEs ? word.es : word.pinyin;

        const distractorPool = shuffle(ALL_51_WORDS.filter(w => {
          const val = isEs ? w.es : w.pinyin;
          return w.hanzi !== word.hanzi && val !== correctVal;
        }));

        const distractors = [];
        const used = new Set([correctVal]);
        for (const candidate of distractorPool) {
          const val = isEs ? candidate.es : candidate.pinyin;
          if (!used.has(val)) {
            used.add(val);
            distractors.push(val);
            if (distractors.length === 2) break;
          }
        }

        const options = shuffle([
          { text: correctVal, isCorrect: true },
          { text: distractors[0], isCorrect: false },
          { text: distractors[1], isCorrect: false }
        ]);

        return {
          hanzi: word.hanzi,
          type: word.type,
          badge: isEs
            ? "🇪🇸 选出正确的西语意思 / Elige el significado en español"
            : "🔤 选出正确的拼音 / Elige el pinyin correcto",
          options
        };
      });
    }

    /**
     * =========================================================================
     * 5. SCREEN NAVIGATION & CLEANUP
     * =========================================================================
     */
    const ALL_SCREENS = [
      "landing", "host", "podium",
      "student-join", "student-lobby", "solo-setup",
      "quiz", "student-result"
    ];

    function showScreen(name) {
      state.screen = name;
      ALL_SCREENS.forEach(s => {
        const el = document.getElementById(`screen-${s}`);
        if (el) el.classList.toggle("hidden-screen", s !== name);
      });

      const isStudentActive = ["student-lobby", "quiz"].includes(name);
      document.getElementById("btn-toggle-control").classList.toggle("hidden", !isStudentActive);

      if (!isStudentActive) {
        cursorEl.classList.remove("visible");
        lmCtx.clearRect(0, 0, lmCanvas.width, lmCanvas.height);
      }
    }

    function stopWebcam() {
      if (state.cameraStream) {
        state.cameraStream.getTracks().forEach(t => t.stop());
        state.cameraStream = null;
      }
      videoEl.srcObject = null;
      videoEl.classList.remove("active");
      state.cameraActive = false;
      state.latestLandmarks = [];
      lmCtx.clearRect(0, 0, lmCanvas.width, lmCanvas.height);
    }

    function destroyPeers() {
      if (state.host.peer) {
        try { state.host.peer.destroy(); } catch (e) {}
        state.host.peer = null;
        state.host.conns = [null, null];
        state.host.mediaCalls = [null, null];
      }
      if (state.student.peer) {
        try { state.student.peer.destroy(); } catch (e) {}
        state.student.peer = null;
        state.student.conn = null;
        state.student.mediaCall = null;
      }
      [0, 1].forEach(t => {
        const hv = document.getElementById(`host-video-${t}`);
        if (hv) {
          hv.srcObject = null;
          hv.classList.remove("active");
        }
      });
    }

    function goHome() {
      stopWebcam();
      destroyPeers();
      state.role = null;
      state.host.projectionMode = false;
      document.getElementById("screen-host").classList.remove("projection-mode");
      document.getElementById("overlay-countdown").classList.add("hidden-screen");
      document.getElementById("modal-camera-error").classList.add("hidden-screen");
      document.getElementById("modal-manual").classList.add("hidden-screen");
      document.getElementById("status-text").textContent = "第20课 线上双语 AR 词卡 PK / Lección 20";
      showScreen("landing");
    }

    /**
     * =========================================================================
     * 6. WEBCAM + MEDIAPIPE HANDS (maxNumHands: 1) + HOST VIDEO STREAMING
     * =========================================================================
     */
    function callHostWithVideo() {
      if (state.role !== "online" || !state.student.peer || !state.cameraStream || state.fallbackMode) return;
      try {
        if (state.student.mediaCall) {
          try { state.student.mediaCall.close(); } catch (e) {}
        }
        const call = state.student.peer.call(
          `l20-pk-${state.student.roomCode}`,
          state.cameraStream,
          { metadata: { teamIdx: state.student.teamIdx } }
        );
        state.student.mediaCall = call;
      } catch (e) {}
    }

    async function startStudentCamera() {
      if (state.fallbackMode) return false;
      if (state.cameraActive) {
        videoEl.classList.add("active");
        callHostWithVideo();
        return true;
      }

      document.getElementById("status-text").textContent = "正在开启摄像头... / Activando cámara...";
      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          video: { width: { ideal: 1280 }, height: { ideal: 720 }, facingMode: "user" },
          audio: false
        });
        state.cameraStream = stream;
        videoEl.srcObject = stream;
        await videoEl.play();
        videoEl.classList.add("active");

        if (!state.mpHands && typeof Hands !== "undefined") {
          state.mpHands = new Hands({
            locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
          });
          state.mpHands.setOptions({
            maxNumHands: 1,
            modelComplexity: 1,
            minDetectionConfidence: 0.6,
            minTrackingConfidence: 0.5
          });
          state.mpHands.onResults(onHandsResults);
        }

        state.cameraActive = true;
        document.getElementById("modal-camera-error").classList.add("hidden-screen");
        document.getElementById("status-dot").className = "w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse shrink-0";
        document.getElementById("status-text").textContent = "AR 摄像头追踪中 / Cámara AR Activa";
        updateControlToggleUI();
        callHostWithVideo();
        return true;
      } catch (err) {
        console.warn("Camera error:", err);
        state.cameraActive = false;
        const reasonMap = {
          NotReadableError: "摄像头可能正被 Zoom / Teams / 腾讯会议占用 (Cámara ocupada por videollamada)",
          NotAllowedError: "浏览器未获得摄像头权限 (Permiso de cámara denegado)",
          NotFoundError: "未检测到摄像头设备 (No se encontró cámara)"
        };
        document.getElementById("cam-err-reason").textContent = reasonMap[err.name] || `错误详情 / Detalle: ${err.name || "Camera unavailable"}`;
        document.getElementById("modal-camera-error").classList.remove("hidden-screen");
        return false;
      }
    }

    function onHandsResults(results) {
      if (state.fallbackMode) return;
      const list = results.multiHandLandmarks || [];
      state.latestLandmarks = list;

      if (list.length > 0) {
        const lm = list[0];
        const cx = (lm[0].x + lm[9].x) / 2;
        const cy = (lm[0].y + lm[9].y) / 2;
        const screenX = (1 - cx) * window.innerWidth;
        const screenY = cy * window.innerHeight;

        if (!state.pointer.active) {
          state.pointer.x = screenX;
          state.pointer.y = screenY;
        } else {
          state.pointer.x += (screenX - state.pointer.x) * 0.42;
          state.pointer.y += (screenY - state.pointer.y) * 0.42;
        }
        state.pointer.active = true;
      } else {
        state.pointer.active = false;
      }
    }

    function setFallbackMode(enabled) {
      state.fallbackMode = enabled;
      if (enabled) {
        stopWebcam();
        document.getElementById("modal-camera-error").classList.add("hidden-screen");
        document.getElementById("status-dot").className = "w-2.5 h-2.5 rounded-full bg-amber-400 shrink-0";
        document.getElementById("status-text").textContent = "鼠标/触屏/键盘模式 / Modo Ratón y Teclado";
      } else {
        state.pointer.active = false;
        startStudentCamera();
      }
      if (state.role === "online" && state.student.conn && state.student.conn.open) {
        state.student.conn.send({
          type: "CONTROL_MODE",
          teamIdx: state.student.teamIdx,
          fallbackMode: state.fallbackMode
        });
      }
      updateControlToggleUI();
    }

    function updateControlToggleUI() {
      const btn = document.getElementById("btn-toggle-control");
      btn.textContent = state.fallbackMode
        ? "📷 切回AR摄像头 / Cámara AR"
        : "🖱️ 鼠标/键盘 / Ratón y Teclado";
    }

    window.addEventListener("mousemove", (e) => {
      if (!state.fallbackMode) return;
      if (state.screen === "quiz" || state.screen === "student-lobby") {
        state.pointer = { x: e.clientX, y: e.clientY, active: true };
      }
    });

    [0, 1, 2].forEach(idx => {
      document.getElementById(`quiz-opt-${idx}`).addEventListener("click", () => {
        if (state.fallbackMode && state.screen === "quiz" && !state.student.locked) {
          submitStudentAnswer(idx);
        }
      });
    });

    document.addEventListener("keydown", (e) => {
      if (!state.fallbackMode || state.screen !== "quiz" || state.student.locked) return;
      if (e.key === "1") submitStudentAnswer(0);
      else if (e.key === "2") submitStudentAnswer(1);
      else if (e.key === "3") submitStudentAnswer(2);
    });

    /**
     * =========================================================================
     * 7. HOST (TEACHER) MODE: PEERJS ROOM, DUAL-SCREEN ARENA, RELAY & PODIUM
     * =========================================================================
     */
    function initHostMode() {
      state.role = "host";
      showScreen("host");
      createHostPeer();
      renderHostUI();
    }

    function createHostPeer() {
      destroyPeers();
      const code = String(Math.floor(1000 + Math.random() * 9000));
      state.host.roomCode = code;
      document.getElementById("host-room-code").textContent = code;
      document.getElementById("host-peer-status").textContent = "正在连接联机服务器... / Conectando...";
      document.getElementById("host-peer-status").className = "text-[11px] font-bold text-amber-300";

      try {
        const peer = new Peer(`l20-pk-${code}`);
        state.host.peer = peer;

        peer.on("open", () => {
          document.getElementById("host-peer-status").textContent = "✅ 房间已就绪，可共享大屏给所有人观看";
          document.getElementById("host-peer-status").className = "text-[11px] font-bold text-emerald-400";
          document.getElementById("status-text").textContent = `教师裁判大屏 · 房间号 ${code}`;
        });

        peer.on("connection", (conn) => {
          conn.on("data", (msg) => handleHostMessage(conn, msg));
          conn.on("close", () => {
            [0, 1].forEach(t => {
              if (state.host.conns[t] === conn) {
                state.host.conns[t] = null;
                renderHostUI();
              }
            });
          });
        });

        peer.on("call", (call) => {
          call.answer();
          const t = call.metadata && call.metadata.teamIdx === 1 ? 1 : 0;
          state.host.mediaCalls[t] = call;
          call.on("stream", (remoteStream) => {
            const vid = document.getElementById(`host-video-${t}`);
            if (vid) {
              vid.srcObject = remoteStream;
              vid.play().catch(() => {});
              vid.classList.add("active");
            }
          });
          call.on("close", () => {
            const vid = document.getElementById(`host-video-${t}`);
            if (vid) {
              vid.srcObject = null;
              vid.classList.remove("active");
            }
          });
        });

        peer.on("error", (err) => {
          console.warn("Host Peer error:", err);
          document.getElementById("host-peer-status").textContent = "⚠️ 联机波动，可使用兜底手动录入";
          document.getElementById("host-peer-status").className = "text-[11px] font-bold text-rose-400";
        });
      } catch (e) {
        document.getElementById("host-peer-status").textContent = "⚠️ 无法创建在线房间，请使用手动录入";
      }
    }

    function resetHostLiveSide(t, phase = "idle") {
      const lv = state.host.live[t];
      lv.phase = phase;
      lv.frozen = false;
      lv.hoveredOpt = -1;
      lv.dwellProgress = 0;
      lv.cursorActive = false;
      lv.fbText = "";
      for (let i = 0; i < 3; i++) {
        const card = document.getElementById(`host-opt-${t}-${i}`);
        if (card) card.classList.remove("hovered", "correct", "wrong");
        const fill = document.getElementById(`host-fill-${t}-${i}`);
        const bar = document.getElementById(`host-bar-${t}-${i}`);
        if (fill) fill.style.width = "0%";
        if (bar) bar.style.width = "0%";
      }
      renderHostLiveStage(t);
    }

    function renderHostLiveStage(t) {
      const lv = state.host.live[t];
      const overlay = document.getElementById(`host-overlay-${t}`);
      const liveQuiz = document.getElementById(`host-live-quiz-${t}`);
      const ovTitle = document.getElementById(`host-overlay-title-${t}`);
      const ovSub = document.getElementById(`host-overlay-sub-${t}`);
      const teamName = state.host.teams[t].name;
      const rIdx = state.host.currentRound;
      const rd = state.host.teams[t].rounds[rIdx];
      const cursor = document.getElementById(`host-cursor-${t}`);

      document.getElementById(`spec-p${t}-ctrl`).textContent = lv.fallbackMode ? "🖱️ 鼠键" : "📷 AR";

      if (lv.phase === "playing") {
        overlay.classList.add("hidden");
        liveQuiz.classList.remove("hidden");

        document.getElementById(`host-q-badge-${t}`).textContent = lv.badge || "答题中";
        document.getElementById(`host-q-hanzi-${t}`).textContent = lv.hanzi || "-";
        const fbEl = document.getElementById(`host-q-fb-${t}`);
        fbEl.textContent = lv.fbText || "✋ 答题中 / Respondiendo...";
        fbEl.className = `h-5 text-xs font-black mt-0.5 ${lv.fbClass || "text-amber-200"}`;

        for (let i = 0; i < 3; i++) {
          document.getElementById(`host-text-${t}-${i}`).textContent = lv.options[i] || "-";
        }

        if (lv.cursorActive && lv.cursorX >= 0 && lv.cursorY >= 0) {
          cursor.classList.add("visible");
          cursor.style.left = `${(lv.cursorX * 100).toFixed(1)}%`;
          cursor.style.top = `${(lv.cursorY * 100).toFixed(1)}%`;
        } else {
          cursor.classList.remove("visible");
        }
      } else {
        overlay.classList.remove("hidden");
        liveQuiz.classList.add("hidden");
        cursor.classList.remove("visible");

        if (lv.phase === "lobby") {
          ovTitle.textContent = `🟢 ${state.host.teams[t].players[rIdx]} 已准备就绪！`;
          ovSub.textContent = lv.fbText || "正在候战区测试手势 / Probando gesto AR...";
        } else if (lv.phase === "countdown") {
          ovTitle.textContent = "⏳ 3 - 2 - 1 倒计时准备中！";
          ovSub.textContent = "¡Prepárate! La ronda está por iniciar...";
        } else if (lv.phase === "finished" || rd.finished) {
          ovTitle.textContent = `🏁 ${state.host.teams[t].players[rIdx]} 已完赛！`;
          ovSub.textContent = `本组战绩：${rd.score}/${rd.total} 分 · 用时 ${rd.time.toFixed(1)}s`;
        } else {
          ovTitle.textContent = `等待 ${teamName} 选手连入并开赛...`;
          ovSub.textContent = t === 0 ? "Esperando al jugador del Equipo Rojo" : "Esperando al jugador del Equipo Azul";
        }
      }
    }

    function handleHostMessage(conn, msg) {
      if (!msg || typeof msg !== "object") return;
      const rIdx = state.host.currentRound;
      const t = msg.teamIdx === 1 ? 1 : 0;
      const lv = state.host.live[t];

      if (msg.type === "JOIN") {
        state.host.conns[t] = conn;
        if (msg.name) {
          state.host.teams[t].players[rIdx] = msg.name;
        }
        lv.fallbackMode = !!msg.fallbackMode;
        lv.phase = "lobby";
        lv.fbText = "已进入候战大厅 / En sala de espera";
        conn.send({
          type: "WELCOME",
          roundIdx: rIdx,
          teamName: state.host.teams[t].name
        });
        showToast(`${state.host.teams[t].name}「${state.host.teams[t].players[rIdx]}」已连入房间！`);
        renderHostUI();
        renderHostLiveStage(t);
      } else if (msg.type === "CONTROL_MODE") {
        lv.fallbackMode = !!msg.fallbackMode;
        renderHostLiveStage(t);
      } else if (msg.type === "LOBBY_TEST") {
        lv.phase = "lobby";
        lv.fbText = "✅ 手势测试通过！准备开赛 / ¡Prueba exitosa!";
        renderHostLiveStage(t);
      } else if (msg.type === "QUESTION_SYNC") {
        lv.phase = "playing";
        lv.frozen = false;
        lv.qStartAt = performance.now();
        lv.hanzi = msg.hanzi;
        lv.badge = msg.badge;
        lv.options = msg.options || ["-", "-", "-"];
        lv.hoveredOpt = -1;
        lv.dwellProgress = 0;
        lv.fbText = "✋ 答题中 / Respondiendo...";
        lv.fbClass = "text-amber-200";
        for (let i = 0; i < 3; i++) {
          const card = document.getElementById(`host-opt-${t}-${i}`);
          card.classList.remove("hovered", "correct", "wrong");
          document.getElementById(`host-fill-${t}-${i}`).style.width = "0%";
          document.getElementById(`host-bar-${t}-${i}`).style.width = "0%";
        }
        renderHostLiveStage(t);
      } else if (msg.type === "HOVER_SYNC") {
        if (lv.phase !== "playing" || lv.frozen) return;
        lv.hoveredOpt = msg.hoveredOpt;
        lv.dwellProgress = msg.dwellProgress || 0;
        if (typeof msg.nx === "number" && typeof msg.ny === "number" && msg.nx >= 0) {
          lv.cursorX = msg.nx;
          lv.cursorY = msg.ny;
          lv.cursorActive = true;
        } else {
          lv.cursorActive = false;
        }
        for (let i = 0; i < 3; i++) {
          const card = document.getElementById(`host-opt-${t}-${i}`);
          const fill = document.getElementById(`host-fill-${t}-${i}`);
          const bar = document.getElementById(`host-bar-${t}-${i}`);
          if (i === lv.hoveredOpt) {
            card.classList.add("hovered");
            const pct = `${(lv.dwellProgress * 100).toFixed(1)}%`;
            fill.style.width = pct;
            bar.style.width = pct;
          } else {
            card.classList.remove("hovered");
            fill.style.width = "0%";
            bar.style.width = "0%";
          }
        }
        const cursor = document.getElementById(`host-cursor-${t}`);
        if (lv.cursorActive) {
          cursor.classList.add("visible");
          cursor.style.left = `${(lv.cursorX * 100).toFixed(1)}%`;
          cursor.style.top = `${(lv.cursorY * 100).toFixed(1)}%`;
        } else {
          cursor.classList.remove("visible");
        }
      } else if (msg.type === "PROGRESS") {
        const roundTarget = typeof msg.roundIdx === "number" ? msg.roundIdx : rIdx;
        const rd = state.host.teams[t].rounds[roundTarget];
        rd.currentQ = msg.currentQ;
        rd.score = msg.score;
        rd.time = msg.elapsedTime;
        rd.finished = !!msg.finished;
        rd.played = true;

        lv.frozen = true;
        for (let i = 0; i < 3; i++) {
          const card = document.getElementById(`host-opt-${t}-${i}`);
          card.classList.remove("hovered");
          document.getElementById(`host-fill-${t}-${i}`).style.width = "0%";
          document.getElementById(`host-bar-${t}-${i}`).style.width = "0%";
        }

        if (msg.isTimeout) {
          lv.fbText = "⏰ 超时未答 / Tiempo agotado";
          lv.fbClass = "text-rose-400";
          if (msg.correctIdx >= 0) document.getElementById(`host-opt-${t}-${msg.correctIdx}`).classList.add("correct");
        } else if (msg.isCorrect) {
          lv.fbText = "✅ 回答正确！+1分 / ¡Correcto!";
          lv.fbClass = "text-emerald-400";
          if (msg.selectedIdx >= 0) document.getElementById(`host-opt-${t}-${msg.selectedIdx}`).classList.add("correct");
        } else {
          lv.fbText = "❌ 答错了 / Incorrecto";
          lv.fbClass = "text-rose-400";
          if (msg.selectedIdx >= 0) document.getElementById(`host-opt-${t}-${msg.selectedIdx}`).classList.add("wrong");
          if (msg.correctIdx >= 0) document.getElementById(`host-opt-${t}-${msg.correctIdx}`).classList.add("correct");
        }
        renderHostLiveStage(t);

        if (rd.finished) {
          playSound("correct");
          setTimeout(() => {
            if (state.host.currentRound === roundTarget && state.host.teams[t].rounds[roundTarget].finished) {
              lv.phase = "finished";
              renderHostLiveStage(t);
            }
          }, 750);
        }
        renderHostUI();
        checkHostRoundComplete(roundTarget);
      }
    }

    function checkHostRoundComplete(rIdx) {
      const r0 = state.host.teams[0].rounds[rIdx];
      const r1 = state.host.teams[1].rounds[rIdx];
      const banner = document.getElementById("host-handoff-banner");

      if (r0.finished && r1.finished) {
        banner.classList.remove("hidden");
        const nextBtn = document.getElementById("btn-host-next-round");
        if (rIdx < 3) {
          document.getElementById("host-handoff-title").textContent =
            `✅ ${ROUND_LABELS[rIdx]} 已全部完赛！请下一组队员接力 / Ronda Completada`;
          document.getElementById("host-handoff-detail").textContent =
            `${state.host.teams[0].name} 本组 ${r0.score}分(${r0.time.toFixed(1)}s)  VS  ${state.host.teams[1].name} 本组 ${r1.score}分(${r1.time.toFixed(1)}s)`;
          nextBtn.textContent = `➡️ 切换至 ${ROUND_LABELS[rIdx + 1]}`;
        } else {
          document.getElementById("host-handoff-title").textContent =
            `🏆 四组 51 题全部完赛！点击查看总冠军颁奖台 / ¡Todas las rondas terminadas!`;
          document.getElementById("host-handoff-detail").textContent =
            `红蓝两队四组接力总分与用时已统计完成。`;
          nextBtn.textContent = "🏆 打开最终总榜 / Ver Podio Final";
        }
      }
    }

    function hostBroadcastStartRound() {
      const rIdx = state.host.currentRound;
      const c0 = state.host.conns[0];
      const c1 = state.host.conns[1];

      if (!c0 && !c1) {
        showToast("当前尚无学生连入房间！可等待学生加入，或使用「手动录入兜底成绩」。");
        return;
      }

      [0, 1].forEach(t => {
        if (state.host.conns[t]) {
          state.host.teams[t].rounds[rIdx] = {
            score: 0, time: 0, currentQ: 0, total: ROUND_SIZES[rIdx], finished: false, played: true
          };
          resetHostLiveSide(t, "countdown");
          state.host.conns[t].send({ type: "START_ROUND", roundIdx: rIdx });
        }
      });

      document.getElementById("host-handoff-banner").classList.add("hidden");
      renderHostUI();
      playSound("go");
      showToast(`已向已连接学生发送「${ROUND_LABELS[rIdx]}」同步开赛指令！大屏已进入观战直播`);
    }

    function getTeamCumulative(t) {
      const rounds = state.host.teams[t].rounds;
      let score = 0;
      let time = 0;
      rounds.forEach(r => {
        score += r.score;
        time += r.time;
      });
      return { score, time };
    }

    function renderHostUI() {
      const rIdx = state.host.currentRound;

      document.querySelectorAll(".host-round-btn").forEach(btn => {
        const idx = Number(btn.dataset.round);
        if (idx === rIdx) {
          btn.className = "host-round-btn px-3 py-2 rounded-xl text-xs font-black border border-amber-300 bg-amber-400 text-slate-950 shadow cursor-pointer";
        } else {
          btn.className = "host-round-btn px-3 py-2 rounded-xl text-xs font-black border border-slate-600 bg-slate-800/90 text-slate-300 hover:border-amber-400/60 cursor-pointer";
        }
      });

      document.getElementById("btn-host-start-round").textContent =
        `🚀 开始本组 PK / Iniciar ${ROUND_LABELS[rIdx]} (${ROUND_SIZES[rIdx]}题)`;

      [0, 1].forEach(t => {
        const team = state.host.teams[t];
        const cum = getTeamCumulative(t);
        const rd = team.rounds[rIdx];
        const conn = state.host.conns[t];

        document.getElementById(`host-t${t}-cum-score`).innerHTML = `${cum.score}<span class="text-xs text-slate-400">/${TOTAL_WORDS}</span>`;
        document.getElementById(`host-t${t}-cum-time`).textContent = `${cum.time.toFixed(1)}s`;

        document.getElementById(`spec-r-label-${t}`).textContent = `${ROUND_LABELS[rIdx]} (${ROUND_SIZES[rIdx]}题)`;
        document.getElementById(`spec-p${t}-name`).textContent = team.players[rIdx];

        const connEl = document.getElementById(`spec-p${t}-conn`);
        if (rd.finished) {
          connEl.textContent = "🏁 已完赛";
          connEl.className = "px-2.5 py-0.5 rounded-full text-[11px] font-black bg-amber-400 text-slate-950";
        } else if (conn && conn.open) {
          connEl.textContent = "🟢 已在线";
          connEl.className = "px-2.5 py-0.5 rounded-full text-[11px] font-black bg-emerald-500/25 text-emerald-300 border border-emerald-400/60";
        } else {
          connEl.textContent = "⚪ 等待连接";
          connEl.className = "px-2.5 py-0.5 rounded-full text-[11px] font-black bg-slate-800 text-slate-400 border border-slate-600";
        }

        const pct = Math.min(100, Math.round((rd.currentQ / rd.total) * 100));
        document.getElementById(`spec-p${t}-prog-text`).textContent = `${rd.currentQ} / ${rd.total}`;
        document.getElementById(`spec-p${t}-prog-bar`).style.width = `${pct}%`;
        document.getElementById(`spec-p${t}-score`).textContent = rd.score;
        document.getElementById(`spec-p${t}-time`).textContent = `${rd.time.toFixed(1)}s`;
        const acc = rd.currentQ > 0 ? Math.round((rd.score / rd.currentQ) * 100) : 0;
        document.getElementById(`spec-p${t}-acc`).textContent = `${acc}%`;

        renderHostLiveStage(t);
      });

      const tbody = document.getElementById("host-roster-body");
      tbody.innerHTML = "";
      for (let r = 0; r < 4; r++) {
        const r0 = state.host.teams[0].rounds[r];
        const r1 = state.host.teams[1].rounds[r];
        const tr = document.createElement("tr");
        tr.className = r === rIdx ? "bg-amber-500/10" : "hover:bg-slate-800/40";
        tr.innerHTML = `
          <td class="py-2 px-2 font-black text-amber-300 whitespace-nowrap">${ROUND_LABELS[r]}</td>
          <td class="py-2 px-2">
            <input type="text" data-t="0" data-r="${r}" value="${state.host.teams[0].players[r]}" maxlength="12"
              class="roster-input bg-slate-900/80 border border-rose-500/35 rounded-lg px-2 py-1 text-white font-bold w-28 sm:w-36 text-xs" />
          </td>
          <td class="py-2 px-2 text-center font-bold text-rose-200 whitespace-nowrap">
            ${r0.played ? `${r0.score}/${r0.total}分 · ${r0.time.toFixed(1)}s` : `<span class="text-slate-500">待赛</span>`}
          </td>
          <td class="py-2 px-2">
            <input type="text" data-t="1" data-r="${r}" value="${state.host.teams[1].players[r]}" maxlength="12"
              class="roster-input bg-slate-900/80 border border-blue-500/35 rounded-lg px-2 py-1 text-white font-bold w-28 sm:w-36 text-xs" />
          </td>
          <td class="py-2 px-2 text-center font-bold text-blue-200 whitespace-nowrap">
            ${r1.played ? `${r1.score}/${r1.total}分 · ${r1.time.toFixed(1)}s` : `<span class="text-slate-500">待赛</span>`}
          </td>
        `;
        tbody.appendChild(tr);
      }

      tbody.querySelectorAll(".roster-input").forEach(inp => {
        inp.addEventListener("change", (e) => {
          const t = Number(e.target.dataset.t);
          const r = Number(e.target.dataset.r);
          state.host.teams[t].players[r] = e.target.value.trim() || `${state.host.teams[t].name}${r + 1}号`;
          if (r === state.host.currentRound) {
            document.getElementById(`spec-p${t}-name`).textContent = state.host.teams[t].players[r];
          }
        });
      });
    }

    function tickHostLiveTimers(now) {
      [0, 1].forEach(t => {
        const lv = state.host.live[t];
        if (lv.phase === "playing" && !lv.frozen && lv.qStartAt > 0) {
          const elapsed = (now - lv.qStartAt) / 1000;
          const rem = Math.max(0, QUESTION_TIME_LIMIT - elapsed);
          const timerEl = document.getElementById(`host-q-timer-${t}`);
          const barEl = document.getElementById(`host-q-timerbar-${t}`);
          if (timerEl) {
            timerEl.textContent = rem.toFixed(1);
            timerEl.classList.toggle("text-rose-400", rem <= 3);
          }
          if (barEl) {
            barEl.style.width = `${(rem / QUESTION_TIME_LIMIT) * 100}%`;
          }
        }
      });
    }

    function openHostPodium() {
      playSound("win");
      const c0 = getTeamCumulative(0);
      const c1 = getTeamCumulative(1);
      const n0 = state.host.teams[0].name;
      const n1 = state.host.teams[1].name;

      [0, 1].forEach(t => {
        const c = t === 0 ? c0 : c1;
        document.getElementById(`podium-name-${t}`).textContent = state.host.teams[t].name;
        document.getElementById(`podium-score-${t}`).innerHTML = `${c.score}<span class="text-xs text-slate-400">/${TOTAL_WORDS}</span>`;
        document.getElementById(`podium-time-${t}`).textContent = `${c.time.toFixed(1)}s`;
        document.getElementById(`podium-acc-${t}`).textContent = `${Math.round((c.score / TOTAL_WORDS) * 100)}%`;
        document.getElementById(`podium-crown-${t}`).classList.add("hidden");
        document.getElementById(`podium-card-${t}`).classList.remove("ring-2", "ring-amber-400");
      });

      document.getElementById("podium-th-0").textContent = `${n0} 选手`;
      document.getElementById("podium-th-1").textContent = `${n1} 选手`;

      let winner = -1;
      if (c0.score > c1.score) winner = 0;
      else if (c1.score > c0.score) winner = 1;
      else if (c0.time < c1.time) winner = 0;
      else if (c1.time < c0.time) winner = 1;

      const banner = document.getElementById("podium-winner-banner");
      if (winner === 0 || winner === 1) {
        banner.textContent = `恭喜 ${state.host.teams[winner].name} 荣获总冠军！/ ¡Gana ${state.host.teams[winner].name}!`;
        document.getElementById(`podium-crown-${winner}`).classList.remove("hidden");
        document.getElementById(`podium-card-${winner}`).classList.add("ring-2", "ring-amber-400");
      } else {
        banner.textContent = "势均力敌！双方总成绩平局 / ¡Empate Técnico!";
      }

      const tbody = document.getElementById("podium-breakdown-body");
      tbody.innerHTML = "";
      for (let r = 0; r < 4; r++) {
        const s0 = state.host.teams[0].rounds[r];
        const s1 = state.host.teams[1].rounds[r];
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td class="py-2.5 px-2 font-black text-amber-300 whitespace-nowrap">${ROUND_LABELS[r]}</td>
          <td class="py-2.5 px-2 font-bold text-white">${state.host.teams[0].players[r]}</td>
          <td class="py-2.5 px-2 text-center font-bold text-rose-200">${s0.score}/${s0.total}分 · ${s0.time.toFixed(1)}s</td>
          <td class="py-2.5 px-2 font-bold text-white">${state.host.teams[1].players[r]}</td>
          <td class="py-2.5 px-2 text-center font-bold text-blue-200">${s1.score}/${s1.total}分 · ${s1.time.toFixed(1)}s</td>
        `;
        tbody.appendChild(tr);
      }

      showScreen("podium");
    }

    /**
     * =========================================================================
     * 8. STUDENT ONLINE CONNECTION & SOLO START
     * =========================================================================
     */
    async function connectStudentToRoom() {
      const code = document.getElementById("join-room-code").value.trim();
      const name = document.getElementById("join-player-name").value.trim() || (state.student.teamIdx === 0 ? "红队选手" : "蓝队选手");

      if (!/^\d{4}$/.test(code)) {
        showToast("请输入正确的 4 位数字房间号 / Ingresa un código de 4 dígitos");
        return;
      }

      ensureAudio();
      state.role = "online";
      state.student.roomCode = code;
      state.student.name = name;

      destroyPeers();
      showToast("正在连接教师房间... / Conectando a la sala...");

      try {
        const peer = new Peer();
        state.student.peer = peer;

        peer.on("open", () => {
          const conn = peer.connect(`l20-pk-${code}`, { reliable: true });
          state.student.conn = conn;

          conn.on("open", async () => {
            conn.send({
              type: "JOIN",
              name: state.student.name,
              teamIdx: state.student.teamIdx,
              fallbackMode: state.fallbackMode
            });

            document.getElementById("lobby-conn-badge").textContent = `已连接房间 ${code} / Conectado a ${code}`;
            document.getElementById("lobby-info-name").textContent = state.student.name;
            document.getElementById("lobby-info-team").textContent =
              state.student.teamIdx === 0 ? "🔴 红队 / Equipo Rojo" : "🔵 蓝队 / Equipo Azul";

            showScreen("student-lobby");
            if (!state.fallbackMode) {
              await startStudentCamera();
            }
          });

          conn.on("data", (msg) => {
            if (!msg) return;
            if (msg.type === "START_ROUND") {
              startStudentQuizWithCountdown(msg.roundIdx);
            }
          });

          conn.on("error", () => {
            showToast("连接房间失败，请检查房间号或改用单人兜底模式 / Error de conexión");
          });
        });

        peer.on("error", () => {
          showToast("无法连接到该房间号，请核对数字或使用「单人兜底模式」/ Sala no encontrada");
        });
      } catch (e) {
        showToast("网络受限，建议使用「单人兜底模式」/ Usa Modo Individual");
      }
    }

    async function startSoloGame() {
      ensureAudio();
      state.role = "solo";
      state.student.name = document.getElementById("solo-player-name").value.trim() || (state.student.teamIdx === 0 ? "红队选手" : "蓝队选手");

      showScreen("quiz");
      if (!state.fallbackMode) {
        await startStudentCamera();
      }
      startStudentQuizWithCountdown(state.student.roundIdx);
    }

    /**
     * =========================================================================
     * 9. STUDENT FULL-SCREEN AR QUIZ ENGINE (2s Dwell + 10s Timer + Host Sync)
     * =========================================================================
     */
    function startStudentQuizWithCountdown(roundIdx) {
      const st = state.student;
      st.roundIdx = roundIdx;
      st.questions = buildAntiPeekRoundQuestions(roundIdx);
      st.qIndex = 0;
      st.score = 0;
      st.totalTime = 0;
      st.locked = true;
      st.finished = false;

      const teamPill = document.getElementById("quiz-team-pill");
      teamPill.textContent = st.teamIdx === 0 ? "红队 / ROJO" : "蓝队 / AZUL";
      teamPill.className = st.teamIdx === 0
        ? "px-2.5 py-0.5 rounded-lg bg-rose-600 text-white font-black text-xs shrink-0"
        : "px-2.5 py-0.5 rounded-lg bg-blue-600 text-white font-black text-xs shrink-0";

      document.getElementById("quiz-player-name").textContent = st.name;
      document.getElementById("quiz-round-pill").textContent = ROUND_LABELS[roundIdx];
      document.getElementById("quiz-qtotal").textContent = st.questions.length;
      document.getElementById("quiz-score").textContent = "0";

      showScreen("quiz");
      renderStudentQuestion(0, false);
      st.locked = true;

      const overlay = document.getElementById("overlay-countdown");
      const numEl = document.getElementById("countdown-number");
      document.getElementById("countdown-label").textContent = `${ROUND_LABELS[roundIdx]} · 准备 / ¡Prepárate!`;
      overlay.classList.remove("hidden-screen");

      const seq = ["3", "2", "1", "GO!"];
      let step = 0;

      function nextStep() {
        if (step >= seq.length) {
          overlay.classList.add("hidden-screen");
          st.locked = false;
          st.qStartTime = performance.now();
          syncQuestionToHost(0);
          return;
        }
        numEl.textContent = seq[step];
        numEl.classList.remove("countdown-pop");
        void numEl.offsetWidth;
        numEl.classList.add("countdown-pop");
        playSound(seq[step] === "GO!" ? "go" : "countdown");
        step++;
        setTimeout(nextStep, step === seq.length ? 550 : 800);
      }
      nextStep();
    }

    function syncQuestionToHost(idx) {
      const st = state.student;
      if (state.role !== "online" || !st.conn || !st.conn.open) return;
      const q = st.questions[idx];
      st.conn.send({
        type: "QUESTION_SYNC",
        teamIdx: st.teamIdx,
        roundIdx: st.roundIdx,
        qIndex: idx,
        totalQ: st.questions.length,
        hanzi: q.hanzi,
        badge: q.type === "es" ? "🇪🇸 选西语 / Español" : "🔤 选拼音 / Pinyin",
        options: q.options.map(o => o.text)
      });
    }

    function renderStudentQuestion(idx, shouldSyncHost = true) {
      const st = state.student;
      const q = st.questions[idx];
      st.qIndex = idx;
      st.locked = false;
      st.qStartTime = performance.now();
      st.remainingTime = QUESTION_TIME_LIMIT;
      resetStudentDwell();

      document.getElementById("quiz-qnum").textContent = idx + 1;
      document.getElementById("quiz-type-badge").textContent = q.badge;
      document.getElementById("quiz-hanzi").textContent = q.hanzi;
      const fb = document.getElementById("quiz-feedback");
      fb.textContent = state.fallbackMode
        ? "🖱️ 鼠标悬停2秒 / 点击 / 按键盘 1-2-3 答题"
        : "✋ 掌心悬停 2.0 秒锁定 / Mantén tu mano 2.0s sobre la opción";
      fb.className = "h-6 mt-1 text-xs sm:text-base font-bold text-slate-300";

      q.options.forEach((opt, i) => {
        const card = document.getElementById(`quiz-opt-${i}`);
        card.classList.remove("hovered", "correct", "wrong");
        document.getElementById(`quiz-text-${i}`).textContent = opt.text;
        document.getElementById(`quiz-fill-${i}`).style.width = "0%";
        document.getElementById(`quiz-bar-${i}`).style.width = "0%";
      });

      if (shouldSyncHost) {
        syncQuestionToHost(idx);
      }
    }

    function resetStudentDwell() {
      const st = state.student;
      st.hoveredOpt = -1;
      st.dwellStart = 0;
      st.dwellProgress = 0;
      for (let i = 0; i < 3; i++) {
        document.getElementById(`quiz-opt-${i}`).classList.remove("hovered");
        document.getElementById(`quiz-fill-${i}`).style.width = "0%";
        document.getElementById(`quiz-bar-${i}`).style.width = "0%";
      }
    }

    function submitStudentAnswer(selectedIdx) {
      const st = state.student;
      if (st.locked || st.finished) return;
      st.locked = true;

      const q = st.questions[st.qIndex];
      const now = performance.now();
      const elapsed = selectedIdx === -1
        ? QUESTION_TIME_LIMIT
        : Math.min(QUESTION_TIME_LIMIT, (now - st.qStartTime) / 1000);

      st.totalTime += elapsed;
      st.dwellProgress = 0;

      const correctIdx = q.options.findIndex(o => o.isCorrect);
      const isTimeout = selectedIdx === -1;
      const isCorrect = !isTimeout && q.options[selectedIdx].isCorrect;
      const fb = document.getElementById("quiz-feedback");
      let delayMs = 700;

      if (isTimeout) {
        delayMs = 800;
        playSound("timeout");
        fb.textContent = "⏰ 时间到！/ ¡Tiempo agotado!";
        fb.className = "h-6 mt-1 text-xs sm:text-base font-black text-rose-400";
        if (correctIdx >= 0) document.getElementById(`quiz-opt-${correctIdx}`).classList.add("correct");
      } else if (isCorrect) {
        st.score += 1;
        document.getElementById("quiz-score").textContent = st.score;
        document.getElementById(`quiz-opt-${selectedIdx}`).classList.add("correct");
        playSound("correct");
        fb.textContent = "✅ 回答正确！+1 分 / ¡Correcto!";
        fb.className = "h-6 mt-1 text-xs sm:text-base font-black text-emerald-400";
      } else {
        document.getElementById(`quiz-opt-${selectedIdx}`).classList.add("wrong");
        if (correctIdx >= 0) document.getElementById(`quiz-opt-${correctIdx}`).classList.add("correct");
        playSound("wrong");
        fb.textContent = "❌ 答错了 / Incorrecto";
        fb.className = "h-6 mt-1 text-xs sm:text-base font-black text-rose-400";
      }

      const isLast = st.qIndex + 1 >= st.questions.length;
      if (state.role === "online" && st.conn && st.conn.open) {
        st.conn.send({
          type: "PROGRESS",
          teamIdx: st.teamIdx,
          roundIdx: st.roundIdx,
          currentQ: st.qIndex + 1,
          score: st.score,
          elapsedTime: Number(st.totalTime.toFixed(1)),
          finished: isLast,
          selectedIdx,
          correctIdx,
          isCorrect,
          isTimeout
        });
      }

      setTimeout(() => {
        if (state.screen !== "quiz") return;
        if (!isLast) {
          renderStudentQuestion(st.qIndex + 1, true);
        } else {
          finishStudentRound();
        }
      }, delayMs);
    }

    function finishStudentRound() {
      const st = state.student;
      st.finished = true;
      resetStudentDwell();
      playSound("win");

      const totalQ = st.questions.length;
      const acc = Math.round((st.score / totalQ) * 100);
      const teamLabel = st.teamIdx === 0 ? "红队 / Equipo Rojo" : "蓝队 / Equipo Azul";

      document.getElementById("sres-name").textContent = st.name;
      document.getElementById("sres-meta").textContent = `${teamLabel} · ${ROUND_LABELS[st.roundIdx]}`;
      document.getElementById("sres-score").textContent = `${st.score}/${totalQ}`;
      document.getElementById("sres-time").textContent = `${st.totalTime.toFixed(1)}s`;
      document.getElementById("sres-acc").textContent = `${acc}%`;

      document.getElementById("sres-sync-note").classList.toggle("hidden", state.role !== "online");
      showScreen("student-result");
    }

    /**
     * =========================================================================
     * 10. ANIMATION LOOP: MEDIAPIPE SEND, SKELETON DRAW, 2s DWELL & 10s TIMER
     * =========================================================================
     */
    function resizeCanvas() {
      lmCanvas.width = window.innerWidth;
      lmCanvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    function drawHandSkeleton() {
      lmCtx.clearRect(0, 0, lmCanvas.width, lmCanvas.height);
      if (state.fallbackMode || state.latestLandmarks.length === 0) return;
      if (state.screen !== "quiz" && state.screen !== "student-lobby") return;

      const w = lmCanvas.width;
      const h = lmCanvas.height;
      const lm = state.latestLandmarks[0];

      lmCtx.strokeStyle = "rgba(251, 191, 36, 0.45)";
      lmCtx.lineWidth = 2.5;
      lmCtx.beginPath();
      for (const [a, b] of HAND_CONNECTIONS) {
        lmCtx.moveTo((1 - lm[a].x) * w, lm[a].y * h);
        lmCtx.lineTo((1 - lm[b].x) * w, lm[b].y * h);
      }
      lmCtx.stroke();

      lmCtx.fillStyle = "rgba(254, 240, 138, 0.85)";
      for (let i = 0; i < lm.length; i++) {
        lmCtx.beginPath();
        lmCtx.arc((1 - lm[i].x) * w, lm[i].y * h, 3, 0, Math.PI * 2);
        lmCtx.fill();
      }
    }

    function updateCursorVisual(progress) {
      if ((state.screen === "quiz" || state.screen === "student-lobby") && state.pointer.active) {
        cursorEl.classList.add("visible");
        cursorEl.style.transform = `translate3d(${state.pointer.x}px, ${state.pointer.y}px, 0)`;
        cursorRing.style.strokeDashoffset = (RING_CIRCUMFERENCE * (1 - progress)).toFixed(2);
      } else {
        cursorEl.classList.remove("visible");
      }
    }

    function tickLobbyTest(now) {
      const st = state.student;
      const target = document.getElementById("lobby-test-target");
      const rect = target.getBoundingClientRect();
      const hit = state.pointer.active &&
        state.pointer.x >= rect.left && state.pointer.x <= rect.right &&
        state.pointer.y >= rect.top && state.pointer.y <= rect.bottom;

      let prog = 0;
      if (hit) {
        if (!st.lobbyHover) {
          st.lobbyHover = true;
          st.lobbyDwellStart = now;
          target.classList.add("hovered");
          playSound("tick");
        } else {
          prog = Math.min(1, (now - st.lobbyDwellStart) / DWELL_MS);
          document.getElementById("lobby-test-fill").style.width = `${(prog * 100).toFixed(1)}%`;
          document.getElementById("lobby-test-bar").style.width = `${(prog * 100).toFixed(1)}%`;
          if (prog >= 1) {
            playSound("correct");
            target.classList.add("correct");
            document.getElementById("lobby-test-sub").textContent = "✅ 手势测试成功！等待老师开赛 / ¡Prueba exitosa!";
            if (state.role === "online" && st.conn && st.conn.open) {
              st.conn.send({ type: "LOBBY_TEST", teamIdx: st.teamIdx });
            }
            st.lobbyDwellStart = now + 1000;
            setTimeout(() => target.classList.remove("correct"), 900);
          }
        }
      } else if (st.lobbyHover) {
        st.lobbyHover = false;
        target.classList.remove("hovered");
        document.getElementById("lobby-test-fill").style.width = "0%";
        document.getElementById("lobby-test-bar").style.width = "0%";
      }
      updateCursorVisual(prog);
    }

    function sendHoverSyncToHost(now) {
      const st = state.student;
      if (state.role !== "online" || !st.conn || !st.conn.open) return;
      if (now - st.lastHoverSyncAt < 90) return;
      st.lastHoverSyncAt = now;

      const nx = state.pointer.active ? Number((state.pointer.x / window.innerWidth).toFixed(3)) : -1;
      const ny = state.pointer.active ? Number((state.pointer.y / window.innerHeight).toFixed(3)) : -1;

      st.conn.send({
        type: "HOVER_SYNC",
        teamIdx: st.teamIdx,
        hoveredOpt: st.hoveredOpt,
        dwellProgress: Number(st.dwellProgress.toFixed(2)),
        nx,
        ny
      });
    }

    function tickQuiz(now) {
      const st = state.student;
      if (st.locked || st.finished) {
        updateCursorVisual(0);
        return;
      }

      const elapsed = (now - st.qStartTime) / 1000;
      st.remainingTime = Math.max(0, QUESTION_TIME_LIMIT - elapsed);
      const timerEl = document.getElementById("quiz-timer");
      timerEl.textContent = st.remainingTime.toFixed(1);
      document.getElementById("quiz-timer-bar").style.width = `${(st.remainingTime / QUESTION_TIME_LIMIT) * 100}%`;
      timerEl.classList.toggle("text-rose-400", st.remainingTime <= 3);

      if (st.remainingTime <= 0) {
        submitStudentAnswer(-1);
        return;
      }

      let hitIdx = -1;
      if (state.pointer.active) {
        for (let i = 0; i < 3; i++) {
          const rect = document.getElementById(`quiz-opt-${i}`).getBoundingClientRect();
          if (
            state.pointer.x >= rect.left && state.pointer.x <= rect.right &&
            state.pointer.y >= rect.top && state.pointer.y <= rect.bottom
          ) {
            hitIdx = i;
            break;
          }
        }
      }

      if (hitIdx !== -1) {
        if (st.hoveredOpt !== hitIdx) {
          resetStudentDwell();
          st.hoveredOpt = hitIdx;
          st.dwellStart = now;
          document.getElementById(`quiz-opt-${hitIdx}`).classList.add("hovered");
          playSound("tick");
        } else {
          st.dwellProgress = Math.min(1, (now - st.dwellStart) / DWELL_MS);
          const pct = `${(st.dwellProgress * 100).toFixed(1)}%`;
          document.getElementById(`quiz-fill-${hitIdx}`).style.width = pct;
          document.getElementById(`quiz-bar-${hitIdx}`).style.width = pct;

          if (st.dwellProgress >= 1) {
            submitStudentAnswer(hitIdx);
          }
        }
      } else if (st.hoveredOpt !== -1) {
        resetStudentDwell();
      }

      sendHoverSyncToHost(now);
      updateCursorVisual(st.dwellProgress);
    }

    function mainLoop(now) {
      if (state.cameraActive && !state.fallbackMode && state.mpHands && !state.mpBusy && videoEl.readyState >= 2) {
        state.mpBusy = true;
        state.mpHands.send({ image: videoEl })
          .catch(() => {})
          .finally(() => { state.mpBusy = false; });
      }

      drawHandSkeleton();

      if (state.screen === "host") {
        tickHostLiveTimers(now);
      } else if (state.screen === "student-lobby") {
        tickLobbyTest(now);
      } else if (state.screen === "quiz") {
        tickQuiz(now);
      }

      requestAnimationFrame(mainLoop);
    }

    /**
     * =========================================================================
     * 11. EVENT LISTENERS
     * =========================================================================
     */
    document.getElementById("btn-go-home").addEventListener("click", goHome);
    document.getElementById("btn-toggle-mute").addEventListener("click", (e) => {
      state.muted = !state.muted;
      e.target.textContent = state.muted ? "🔇 静音 / Silencio" : "🔊 音效 / Sonido";
    });
    document.getElementById("btn-toggle-control").addEventListener("click", () => {
      setFallbackMode(!state.fallbackMode);
      showToast(state.fallbackMode
        ? "已切换：鼠标悬停2秒 / 点击 / 键盘 1-2-3 答题"
        : "已切换：AR 摄像头手掌追踪模式");
    });

    document.getElementById("btn-role-host").addEventListener("click", () => {
      ensureAudio();
      initHostMode();
    });
    document.getElementById("btn-role-online").addEventListener("click", () => {
      ensureAudio();
      showScreen("student-join");
    });
    document.getElementById("btn-role-solo").addEventListener("click", () => {
      ensureAudio();
      showScreen("solo-setup");
    });

    document.getElementById("btn-copy-room").addEventListener("click", () => {
      copyTextToClipboard(state.host.roomCode);
      showToast(`已复制房间号 ${state.host.roomCode}！发给学生即可加入`);
    });

    document.getElementById("btn-host-projection").addEventListener("click", (e) => {
      state.host.projectionMode = !state.host.projectionMode;
      document.getElementById("screen-host").classList.toggle("projection-mode", state.host.projectionMode);
      e.target.textContent = state.host.projectionMode
        ? "🔙 退出全屏投影 / Salir Proyección"
        : "📺 全屏观战投影 / Proyección";
    });

    document.getElementById("host-t0-name").addEventListener("input", (e) => {
      state.host.teams[0].name = e.target.value.trim() || "红队";
    });
    document.getElementById("host-t1-name").addEventListener("input", (e) => {
      state.host.teams[1].name = e.target.value.trim() || "蓝队";
    });

    document.querySelectorAll(".host-round-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        state.host.currentRound = Number(btn.dataset.round);
        document.getElementById("host-handoff-banner").classList.add("hidden");
        [0, 1].forEach(t => {
          const rd = state.host.teams[t].rounds[state.host.currentRound];
          if (rd.finished) resetHostLiveSide(t, "finished");
          else if (state.host.conns[t] && state.host.conns[t].open) resetHostLiveSide(t, "lobby");
          else resetHostLiveSide(t, "idle");
        });
        renderHostUI();
      });
    });

    document.getElementById("btn-host-start-round").addEventListener("click", () => {
      ensureAudio();
      hostBroadcastStartRound();
    });

    document.getElementById("btn-host-next-round").addEventListener("click", () => {
      if (state.host.currentRound < 3) {
        state.host.currentRound += 1;
        document.getElementById("host-handoff-banner").classList.add("hidden");
        [0, 1].forEach(t => {
          if (state.host.conns[t] && state.host.conns[t].open) resetHostLiveSide(t, "lobby");
          else resetHostLiveSide(t, "idle");
        });
        renderHostUI();
      } else {
        openHostPodium();
      }
    });

    document.getElementById("btn-host-podium").addEventListener("click", openHostPodium);
    document.getElementById("btn-podium-back").addEventListener("click", () => showScreen("host"));
    document.getElementById("btn-podium-reset").addEventListener("click", () => {
      [0, 1].forEach(t => {
        state.host.teams[t].rounds = [0, 1, 2, 3].map(r => ({
          score: 0, time: 0, currentQ: 0, total: ROUND_SIZES[r], finished: false, played: false
        }));
        resetHostLiveSide(t, state.host.conns[t] && state.host.conns[t].open ? "lobby" : "idle");
      });
      state.host.currentRound = 0;
      document.getElementById("host-handoff-banner").classList.add("hidden");
      renderHostUI();
      showScreen("host");
      showToast("四组成绩已清空，可开始新一轮比赛！");
    });

    document.getElementById("btn-host-manual").addEventListener("click", () => {
      document.getElementById("manual-round").value = String(state.host.currentRound);
      document.getElementById("manual-score").max = String(ROUND_SIZES[state.host.currentRound]);
      document.getElementById("modal-manual").classList.remove("hidden-screen");
    });
    document.getElementById("manual-round").addEventListener("change", (e) => {
      const r = Number(e.target.value);
      document.getElementById("manual-score").max = String(ROUND_SIZES[r]);
    });
    document.getElementById("btn-manual-cancel").addEventListener("click", () => {
      document.getElementById("modal-manual").classList.add("hidden-screen");
    });
    document.getElementById("btn-manual-save").addEventListener("click", () => {
      const r = Number(document.getElementById("manual-round").value);
      const t = Number(document.getElementById("manual-team").value);
      const name = document.getElementById("manual-name").value.trim();
      const maxQ = ROUND_SIZES[r];
      const score = Math.max(0, Math.min(maxQ, Number(document.getElementById("manual-score").value) || 0));
      const time = Math.max(0, Number(document.getElementById("manual-time").value) || 0);

      if (name) state.host.teams[t].players[r] = name;
      state.host.teams[t].rounds[r] = {
        score, time, currentQ: maxQ, total: maxQ, finished: true, played: true
      };

      if (r === state.host.currentRound) {
        resetHostLiveSide(t, "finished");
      }

      document.getElementById("modal-manual").classList.add("hidden-screen");
      renderHostUI();
      checkHostRoundComplete(r);
      showToast(`已手动录入 ${state.host.teams[t].name} ${ROUND_LABELS[r]} 成绩：${score}分 / ${time.toFixed(1)}s`);
    });

    document.querySelectorAll(".join-team-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        const t = Number(btn.dataset.team);
        state.student.teamIdx = t;
        document.querySelectorAll(".join-team-btn").forEach(b => {
          const isSel = Number(b.dataset.team) === t;
          if (isSel && t === 0) b.className = "join-team-btn py-3 px-3 rounded-2xl border-2 border-rose-500 bg-rose-600/35 text-white font-black text-sm cursor-pointer transition";
          else if (isSel && t === 1) b.className = "join-team-btn py-3 px-3 rounded-2xl border-2 border-blue-500 bg-blue-600/35 text-white font-black text-sm cursor-pointer transition";
          else b.className = "join-team-btn py-3 px-3 rounded-2xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-sm cursor-pointer transition";
        });
      });
    });
    document.getElementById("btn-join-connect").addEventListener("click", connectStudentToRoom);

    document.querySelectorAll(".solo-team-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        const t = Number(btn.dataset.team);
        state.student.teamIdx = t;
        document.querySelectorAll(".solo-team-btn").forEach(b => {
          const isSel = Number(b.dataset.team) === t;
          if (isSel && t === 0) b.className = "solo-team-btn py-2.5 px-3 rounded-2xl border-2 border-rose-500 bg-rose-600/35 text-white font-black text-sm cursor-pointer transition";
          else if (isSel && t === 1) b.className = "solo-team-btn py-2.5 px-3 rounded-2xl border-2 border-blue-500 bg-blue-600/35 text-white font-black text-sm cursor-pointer transition";
          else b.className = "solo-team-btn py-2.5 px-3 rounded-2xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-sm cursor-pointer transition";
        });
      });
    });

    document.querySelectorAll(".solo-round-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        const r = Number(btn.dataset.round);
        state.student.roundIdx = r;
        document.querySelectorAll(".solo-round-btn").forEach(b => {
          const isSel = Number(b.dataset.round) === r;
          b.className = isSel
            ? "solo-round-btn py-2.5 px-3 rounded-xl border-2 border-amber-400 bg-amber-500/25 text-amber-200 font-black text-xs sm:text-sm cursor-pointer"
            : "solo-round-btn py-2.5 px-3 rounded-xl border-2 border-slate-600 bg-slate-900/80 text-slate-300 font-black text-xs sm:text-sm cursor-pointer";
        });
      });
    });
    document.getElementById("btn-solo-start").addEventListener("click", startSoloGame);

    document.getElementById("btn-copy-result").addEventListener("click", () => {
      const st = state.student;
      const totalQ = st.questions.length;
      const acc = Math.round((st.score / totalQ) * 100);
      const teamLabel = st.teamIdx === 0 ? "红队 (Equipo Rojo)" : "蓝队 (Equipo Azul)";
      const summary = `✈️ 第20课 AR 词卡 PK 战绩\n👤 姓名: ${st.name}\n🚩 队伍: ${teamLabel}\n📋 组别: ${ROUND_LABELS[st.roundIdx]}\n🏆 得分: ${st.score}/${totalQ} (${acc}%)\n⏱️ 总时长: ${st.totalTime.toFixed(1)}s`;
      copyTextToClipboard(summary);
      showToast("✅ 战绩已复制！请粘贴发给老师 / ¡Resultado copiado!");
    });
    document.getElementById("btn-sres-again").addEventListener("click", () => {
      if (state.role === "online") {
        showScreen("student-lobby");
      } else {
        showScreen("solo-setup");
      }
    });
    document.getElementById("btn-sres-home").addEventListener("click", goHome);

    document.getElementById("btn-retry-camera").addEventListener("click", () => {
      state.fallbackMode = false;
      startStudentCamera();
    });
    document.getElementById("btn-use-fallback").addEventListener("click", () => {
      setFallbackMode(true);
    });

    window.onload = () => {
      requestAnimationFrame(mainLoop);
    };
  </script>
</body>
</html>
```
