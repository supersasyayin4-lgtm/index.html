```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ajedrez Arcoíris — Duelo de Facciones</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Cinzel -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #0b0f19;
      --bg-card: #131a2a;
      --bg-elevated: #1c253b;
      --border-subtle: rgba(255, 255, 255, 0.08);
    }

    body {
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at 20% 20%, #172038 0%, #0b0f19 55%, #070a12 100%);
      color: #f3f4f6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    h1, h2, h3, .font-display {
      font-family: 'Cinzel', serif;
    }

    /* Tablero de ajedrez responsivo */
    .chess-board {
      display: grid;
      grid-template-columns: repeat(8, minmax(0, 1fr));
      grid-template-rows: repeat(8, minmax(0, 1fr));
      aspect-ratio: 1 / 1;
      width: 100%;
      max-width: 620px;
      border-radius: 0.9rem;
      overflow: hidden;
      box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.75), 0 0 0 1px rgba(255,255,255,0.12);
    }

    .square {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      height: 100%;
      overflow: hidden;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      transition: background-color 0.15s ease, transform 0.1s ease;
    }

    .sq-light { background-color: #24304a; }
    .sq-dark  { background-color: #161e30; }

    .square.selected {
      box-shadow: inset 0 0 0 3px #facc15;
      background-color: rgba(250, 204, 21, 0.22) !important;
    }

    .square.last-move {
      background-color: rgba(96, 165, 250, 0.2) !important;
    }

    .square.in-check {
      background: radial-gradient(circle, rgba(239, 68, 68, 0.85) 0%, rgba(185, 28, 28, 0.4) 70%, transparent 100%) !important;
    }

    .move-dot {
      width: 28%;
      height: 28%;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.55);
      box-shadow: 0 0 10px rgba(255,255,255,0.4);
      pointer-events: none;
    }

    .move-dot.special {
      background: #facc15;
      box-shadow: 0 0 12px rgba(250, 204, 21, 0.9);
      width: 34%;
      height: 34%;
    }

    .capture-ring {
      position: absolute;
      inset: 6%;
      border-radius: 9999px;
      border: 4px solid rgba(248, 113, 113, 0.85);
      box-shadow: 0 0 12px rgba(248, 113, 113, 0.5);
      pointer-events: none;
    }

    .piece-glyph {
      font-size: clamp(1.7rem, 5.2vw, 3.1rem);
      line-height: 1;
      transition: transform 0.15s ease, filter 0.15s ease;
      z-index: 2;
    }

    .square:hover .piece-glyph {
      transform: scale(1.08);
    }

    .piece-mine::after {
      content: '✦';
      position: absolute;
      top: 4px;
      right: 5px;
      font-size: 0.75rem;
      color: #ff6b6b;
      text-shadow: 0 0 8px #ef4444;
      animation: pulseGlow 1.5s infinite;
    }

    .piece-fulgor::after {
      content: '◈';
      position: absolute;
      top: 3px;
      right: 5px;
      font-size: 0.75rem;
      color: #f9a8d4;
      text-shadow: 0 0 8px #ec4899;
      animation: pulseGlow 1.4s infinite;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.55; transform: scale(1.2); }
    }

    /* Tarjetas de selección de facción */
    .faction-card {
      transition: transform 0.18s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .faction-card:hover {
      transform: translateY(-2px);
    }

    .badge-matagigantes {
      background: linear-gradient(90deg, #f59e0b, #ef4444, #ec4899);
      background-size: 200% 200%;
      animation: gradientShift 3s ease infinite;
    }

    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Scrollbar sutil */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
  </style>
</head>
<body class="p-3 sm:p-5 md:p-6">

  <!-- CONTENEDOR PRINCIPAL -->
  <div class="max-w-7xl mx-auto">

    <!-- HEADER -->
    <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-5 pb-4 border-b border-white/10">
      <div>
        <h1 class="text-2xl sm:text-3xl font-bold tracking-wide bg-gradient-to-r from-purple-400 via-pink-400 to-amber-300 bg-clip-text text-transparent">
          AJEDREZ ARCOÍRIS
        </h1>
        <p class="text-xs sm:text-sm text-slate-400">
          7 facciones • Sistema piedra-papel-tijera • Modo Matagigantes
        </p>
      </div>
      <div id="header-actions" class="hidden flex items-center gap-2">
        <button id="btn-change-factions" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-xs sm:text-sm font-medium transition">
          ← Elegir Facciones
        </button>
        <button id="btn-reset-game" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs sm:text-sm font-semibold shadow-lg shadow-indigo-900/40 transition">
          ↻ Reiniciar Duelo
        </button>
      </div>
    </header>

    <!-- ========================================================= -->
    <!-- PANTALLA 1: SELECCIÓN DE FACCIONES                        -->
    <!-- ========================================================= -->
    <section id="setup-screen" class="space-y-6">
      <!-- Banner de Matchup en vivo -->
      <div id="matchup-banner" class="rounded-2xl bg-[#131a2a]/90 border border-white/10 p-4 sm:p-5 shadow-2xl">
        <div class="flex flex-col lg:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-3 w-full lg:w-auto justify-center lg:justify-start">
            <div id="p1-preview" class="flex items-center gap-2.5 px-4 py-2 rounded-xl bg-slate-900/80 border border-white/10">
              <span class="text-xl" id="p1-preview-icon">♛</span>
              <div>
                <div class="text-[10px] uppercase tracking-wider text-slate-400">Jugador 1 (Abajo)</div>
                <div class="font-bold text-sm" id="p1-preview-name">Morado</div>
              </div>
            </div>
            <span class="font-display text-lg font-bold text-slate-500">VS</span>
            <div id="p2-preview" class="flex items-center gap-2.5 px-4 py-2 rounded-xl bg-slate-900/80 border border-white/10">
              <span class="text-xl" id="p2-preview-icon">♟</span>
              <div>
                <div class="text-[10px] uppercase tracking-wider text-slate-400">Jugador 2 (Arriba)</div>
                <div class="font-bold text-sm" id="p2-preview-name">Rojo</div>
              </div>
            </div>
          </div>

          <div id="matchup-analysis" class="text-center lg:text-right flex-1">
            <!-- Dinámico por JS -->
          </div>

          <button id="btn-start-game" class="w-full lg:w-auto px-7 py-3 rounded-xl bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 hover:brightness-110 font-bold text-sm tracking-wide shadow-xl shadow-purple-900/40 transition transform active:scale-95">
            INICIAR PARTIDA ⚔
          </button>
        </div>
      </div>

      <!-- Dos columnas: J1 y J2 -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <!-- Jugador 1 -->
        <div class="rounded-2xl bg-[#131a2a]/80 border border-white/10 p-4 sm:p-5">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-bold text-white flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 inline-block"></span>
              Jugador 1 (Blancas / Abajo)
            </h2>
            <span class="text-xs text-slate-400">Mueve primero</span>
          </div>
          <div id="p1-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>

        <!-- Jugador 2 -->
        <div class="rounded-2xl bg-[#131a2a]/80 border border-white/10 p-4 sm:p-5">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-bold text-white flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-rose-400 inline-block"></span>
              Jugador 2 (Negras / Arriba)
            </h2>
            <span class="text-xs text-slate-400">Responde</span>
          </div>
          <div id="p2-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- PANTALLA 2: TABLERO DE JUEGO                              -->
    <!-- ========================================================= -->
    <section id="game-screen" class="hidden">
      <div class="grid grid-cols-1 xl:grid-cols-12 gap-5 items-start">

        <!-- Columna izquierda: Tablero -->
        <div class="xl:col-span-7 flex flex-col items-center gap-3">
          <!-- Barra superior: Jugador 2 -->
          <div id="hud-p2" class="w-full max-w-[620px] flex items-center justify-between px-4 py-2.5 rounded-xl bg-[#131a2a] border border-white/10">
            <div class="flex items-center gap-3">
              <span id="hud-p2-dot" class="w-3.5 h-3.5 rounded-full"></span>
              <div>
                <div class="text-sm font-bold flex items-center gap-2">
                  <span id="hud-p2-name">Jugador 2</span>
                  <span id="hud-p2-badge" class="hidden text-[10px] px-2 py-0.5 rounded-full badge-matagigantes text-white font-bold">MATAGIGANTES</span>
                </div>
                <div id="hud-p2-passive" class="text-[11px] text-slate-400">Pasiva</div>
              </div>
            </div>
            <div id="hud-p2-turn" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-800 text-slate-400">En espera</div>
          </div>

          <!-- El Tablero 8x8 -->
          <div id="chess-board" class="chess-board"></div>

          <!-- Barra inferior: Jugador 1 -->
          <div id="hud-p1" class="w-full max-w-[620px] flex items-center justify-between px-4 py-2.5 rounded-xl bg-[#131a2a] border border-white/10">
            <div class="flex items-center gap-3">
              <span id="hud-p1-dot" class="w-3.5 h-3.5 rounded-full"></span>
              <div>
                <div class="text-sm font-bold flex items-center gap-2">
                  <span id="hud-p1-name">Jugador 1</span>
                  <span id="hud-p1-badge" class="hidden text-[10px] px-2 py-0.5 rounded-full badge-matagigantes text-white font-bold">MATAGIGANTES</span>
                </div>
                <div id="hud-p1-passive" class="text-[11px] text-slate-400">Pasiva</div>
              </div>
            </div>
            <div id="hud-p1-turn" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-800 text-slate-400">Tu turno</div>
          </div>
        </div>

        <!-- Columna derecha: Panel táctico y Registro -->
        <aside class="xl:col-span-5 space-y-4">
          <!-- Estado de la partida -->
          <div class="rounded-2xl bg-[#131a2a] border border-white/10 p-4 shadow-xl">
            <div class="flex items-center justify-between mb-2">
              <h3 class="font-display text-sm font-bold tracking-wider text-slate-300">ESTADO DEL DUELO</h3>
              <span id="turn-counter" class="text-xs text-slate-400">Turno 1</span>
            </div>
            <div id="game-status-text" class="text-sm font-medium text-amber-300">
              Selecciona una pieza para comenzar.
            </div>
            <div id="special-legend" class="mt-3 flex flex-wrap gap-2 text-[11px] text-slate-300">
              <span class="flex items-center gap-1.5 bg-slate-900/70 px-2.5 py-1 rounded-lg border border-white/5">
                <span class="w-2.5 h-2.5 rounded-full bg-white/70 inline-block"></span> Movimiento normal
              </span>
              <span class="flex items-center gap-1.5 bg-slate-900/70 px-2.5 py-1 rounded-lg border border-white/5">
                <span class="w-2.5 h-2.5 rounded-full bg-yellow-400 inline-block"></span> Pasiva Arcoíris
              </span>
              <span class="flex items-center gap-1.5 bg-slate-900/70 px-2.5 py-1 rounded-lg border border-white/5">
                <span class="text-red-400">✦</span> Mina Roja
              </span>
              <span class="flex items-center gap-1.5 bg-slate-900/70 px-2.5 py-1 rounded-lg border border-white/5">
                <span class="text-pink-400">◈</span> Fulgor Rosa
              </span>
            </div>
          </div>

          <!-- Guía rápida de los 2 colores en juego -->
          <div class="rounded-2xl bg-[#131a2a] border border-white/10 p-4 space-y-3">
            <h3 class="font-display text-sm font-bold tracking-wider text-slate-300">REGLAS ACTIVAS</h3>
            <div id="active-rules-p1" class="p-3 rounded-xl bg-slate-900/60 border border-white/5 text-xs"></div>
            <div id="active-rules-p2" class="p-3 rounded-xl bg-slate-900/60 border border-white/5 text-xs"></div>
          </div>

          <!-- Historial de jugadas -->
          <div class="rounded-2xl bg-[#131a2a] border border-white/10 p-4">
            <h3 class="font-display text-sm font-bold tracking-wider text-slate-300 mb-2">BITÁCORA</h3>
            <div id="move-log" class="h-44 overflow-y-auto space-y-1.5 pr-1 text-xs font-mono text-slate-300">
              <div class="text-slate-500 italic">La partida aún no comienza...</div>
            </div>
          </div>
        </aside>

      </div>
    </section>

    <!-- MODAL DE FIN DE PARTIDA / AVISO -->
    <div id="modal-overlay" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
      <div class="max-w-md w-full rounded-2xl bg-[#131a2a] border border-white/15 p-6 text-center shadow-2xl space-y-4">
        <div id="modal-icon" class="text-5xl">🏆</div>
        <h2 id="modal-title" class="font-display text-2xl font-bold text-white">¡Victoria!</h2>
        <p id="modal-message" class="text-sm text-slate-300"></p>
        <div class="flex gap-3 justify-center pt-2">
          <button id="modal-btn-factions" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold transition">
            Cambiar Facciones
          </button>
          <button id="modal-btn-rematch" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs font-bold shadow-lg transition">
            Revancha
          </button>
        </div>
      </div>
    </div>

    <!-- MODAL DE CORONACIÓN -->
    <div id="promo-overlay" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
      <div class="max-w-sm w-full rounded-2xl bg-[#131a2a] border border-white/15 p-6 text-center shadow-2xl space-y-4">
        <h2 class="font-display text-xl font-bold text-white">¡CORONACIÓN!</h2>
        <p class="text-xs text-slate-300">Elige en qué pieza deseas transformar tu peón:</p>
        <div class="grid grid-cols-4 gap-3 pt-1">
          <button type="button" data-promo="Q" class="promo-btn p-3 rounded-xl bg-slate-800 hover:bg-indigo-600 border border-white/10 transition flex flex-col items-center gap-1">
            <span class="text-3xl">♛</span>
            <span class="text-[11px] font-semibold">Dama</span>
          </button>
          <button type="button" data-promo="R" class="promo-btn p-3 rounded-xl bg-slate-800 hover:bg-indigo-600 border border-white/10 transition flex flex-col items-center gap-1">
            <span class="text-3xl">♜</span>
            <span class="text-[11px] font-semibold">Torre</span>
          </button>
          <button type="button" data-promo="B" class="promo-btn p-3 rounded-xl bg-slate-800 hover:bg-indigo-600 border border-white/10 transition flex flex-col items-center gap-1">
            <span class="text-3xl">♝</span>
            <span class="text-[11px] font-semibold">Alfil</span>
          </button>
          <button type="button" data-promo="N" class="promo-btn p-3 rounded-xl bg-slate-800 hover:bg-indigo-600 border border-white/10 transition flex flex-col items-center gap-1">
            <span class="text-3xl">♞</span>
            <span class="text-[11px] font-semibold">Caballo</span>
          </button>
        </div>
      </div>
    </div>

  </div>

  <script>
    // =========================================================================
    // 1. DEFINICIÓN DE LAS 7 FACCIONES DEL AJEDREZ ARCOÍRIS
    // =========================================================================
    const FACTIONS = {
      morado: {
        id: 'morado',
        name: 'Morado',
        icon: '♚',
        hex: '#a855f7',
        glow: 'rgba(168, 85, 247, 0.85)',
        border: 'border-purple-500/60',
        bgSoft: 'bg-purple-500/15',
        title: 'Rey de Paso Doble',
        short: 'El Rey puede moverse 1 o 2 casillas en línea recta (sin saltar).',
        beats: ['rojo', 'amarillo'],
        losesTo: ['rosa', 'naranja']
      },
      rojo: {
        id: 'rojo',
        name: 'Rojo',
        icon: '♟',
        hex: '#ef4444',
        glow: 'rgba(239, 68, 68, 0.85)',
        border: 'border-red-500/60',
        bgSoft: 'bg-red-500/15',
        title: 'Peón-Mina',
        short: 'Al avanzar 2 casillas, el peón se carga (✦) y puede capturar 1 casilla al frente.',
        beats: ['rosa', 'verde'],
        losesTo: ['morado']
      },
      naranja: {
        id: 'naranja',
        name: 'Naranja',
        icon: '♞',
        hex: '#f97316',
        glow: 'rgba(249, 115, 22, 0.85)',
        border: 'border-orange-500/60',
        bgSoft: 'bg-orange-500/15',
        title: 'L Extendida (3+1)',
        short: 'El Caballo puede dar un salto extra de 3+1 casillas (solo movimiento, sin captura).',
        beats: ['verde'],
        losesTo: ['amarillo']
      },
      amarillo: {
        id: 'amarillo',
        name: 'Amarillo',
        icon: '♛',
        hex: '#eab308',
        glow: 'rgba(234, 179, 8, 0.85)',
        border: 'border-yellow-500/60',
        bgSoft: 'bg-yellow-500/15',
        title: 'Dama-Escolta',
        short: 'Mientras la Dama esté dentro del anillo del Rey (1 casilla), puede saltar a rodearlo en otra casilla vacía (sin captura). Si sale del rango, pierde la pasiva.',
        beats: ['naranja'],
        losesTo: ['azul', 'morado']
      },
      verde: {
        id: 'verde',
        name: 'Verde',
        icon: '♟',
        hex: '#22c55e',
        glow: 'rgba(34, 197, 94, 0.85)',
        border: 'border-green-500/60',
        bgSoft: 'bg-green-500/15',
        title: 'Sprint de Coronación',
        short: 'El peón puede avanzar 2 casillas al principio y también cuando está en la fila previa a coronar (sprint final).',
        beats: ['azul'],
        losesTo: ['rojo', 'naranja']
      },
      azul: {
        id: 'azul',
        name: 'Azul',
        icon: '♝',
        hex: '#3b82f6',
        glow: 'rgba(59, 130, 246, 0.85)',
        border: 'border-blue-500/60',
        bgSoft: 'bg-blue-500/15',
        title: 'Rebote en Bordes',
        short: 'Al tocar un borde: 1 rebote si recorrió 3+ casillas, o 2 rebotes si recorrió 5+ casillas.',
        beats: ['amarillo'],
        losesTo: ['verde']
      },
      rosa: {
        id: 'rosa',
        name: 'Rosa',
        icon: '♜',
        hex: '#ec4899',
        glow: 'rgba(236, 72, 153, 0.85)',
        border: 'border-pink-500/60',
        bgS
