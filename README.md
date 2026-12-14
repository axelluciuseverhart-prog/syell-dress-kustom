# syell-dress-kustom
kreasikan dressmu sendiri!! ✨️✨️✨️
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Atelier Dress Kustom — Desain, Potong Kain &amp; Patung 3D</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-atelier: #151115;
      --surface-atelier: #211920;
      --rose-accent: #f43f5e;
      --gold-accent: #eab308;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background:
        radial-gradient(circle at 15% 12%, rgba(244, 63, 94, 0.14), transparent 44%),
        radial-gradient(circle at 86% 18%, rgba(234, 179, 8, 0.12), transparent 45%),
        linear-gradient(160deg, #110d11 0%, #1b141a 55%, #120e12 100%);
      color: #faf5f7;
      min-height: 100dvh;
      overflow-x: hidden;
    }

    .font-display-atelier {
      font-family: 'Playfair Display', serif;
    }

    .atelier-card {
      background: rgba(33, 25, 32, 0.86);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(251, 207, 232, 0.14);
    }

    .choice-btn {
      transition: transform 0.14s ease, border-color 0.15s ease, background-color 0.15s ease, box-shadow 0.15s ease;
    }

    .choice-btn:hover {
      transform: translateY(-1px);
      border-color: rgba(251, 113, 133, 0.55);
    }

    .choice-btn.is-selected {
      background: linear-gradient(135deg, rgba(225, 29, 72, 0.28), rgba(202, 138, 4, 0.18));
      border-color: #fb7185;
      box-shadow: 0 0 0 1px rgba(251, 113, 133, 0.4), 0 8px 18px rgba(190, 18, 60, 0.2);
    }

    .action-btn {
      transition: transform 0.14s ease, filter 0.16s ease, box-shadow 0.16s ease;
    }

    .action-btn:hover:not(:disabled) {
      transform: translateY(-1px);
      filter: brightness(1.06);
    }

    .action-btn:active:not(:disabled) {
      transform: translateY(1px) scale(0.98);
    }

    #cut-canvas {
      touch-action: none;
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
    }

    #mannequin-3d-canvas {
      touch-action: none;
      display: block;
      width: 100%;
      height: 100%;
      cursor: grab;
    }

    #mannequin-3d-canvas:active {
      cursor: grabbing;
    }

    .studio-backdrop-3d {
      background:
        radial-gradient(circle at 50% 22%, rgba(255, 255, 255, 0.28), rgba(210, 214, 220, 0.12) 48%, rgba(82, 86, 94, 0.34) 100%),
        linear-gradient(180deg, #b6bbc2 0%, #9da2ab 58%, #858a93 100%);
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(17, 13, 17, 0.45);
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(251, 113, 133, 0.36);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-dvh flex flex-col">
  <!-- Non-blocking Toast Banner -->
  <div id="atelier-toast" class="fixed top-4 right-4 z-50 max-w-sm pointer-events-none opacity-0 -translate-y-2 transition-all duration-300">
    <div class="rounded-2xl bg-[#2c1923]/95 border border-rose-400/45 px-4 py-3 shadow-2xl text-xs sm:text-sm text-rose-50 flex items-center gap-2.5">
      <span class="w-2.5 h-2.5 rounded-full bg-rose-400 shrink-0"></span>
      <span id="atelier-toast-text">Info</span>
    </div>
  </div>

  <!-- Top Header & Stage Navigation -->
  <header class="w-full max-w-6xl mx-auto px-3 sm:px-6 pt-4 pb-2 z-20">
    <div class="atelier-card rounded-3xl px-4 py-3.5 sm:px-6 sm:py-4 flex flex-col md:flex-row md:items-center md:justify-between gap-3 shadow-xl">
      <div class="flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-gradient-to-br from-rose-500/30 to-amber-400/25 border border-rose-300/30 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 text-rose-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 2l2.6 5.4L20 8.2l-4 3.9.9 5.5L12 15l-4.9 2.6.9-5.5-4-3.9 5.4-.8L12 2z" />
            </svg>
          </div>
          <div>
            <h1 class="font-display-atelier text-xl sm:text-2xl font-bold text-rose-50 leading-tight">
              Atelier Dress Kustom
            </h1>
            <p class="text-xs text-rose-200/70">
              Desain gaun, selesaikan 3 sesi potong kain, lalu putar patung 3D 360°
            </p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <button id="toggle-sound-btn" type="button" class="action-btn px-3 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-rose-200/15 text-xs font-semibold text-rose-100 flex items-center gap-1.5 cursor-pointer">
            <span id="sound-dot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="sound-label">Suara: ON</span>
          </button>
          <button id="reset-all-btn" type="button" class="action-btn px-3 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-rose-200/15 text-xs font-semibold text-rose-100 cursor-pointer">
            Reset
          </button>
        </div>
      </div>

      <!-- 3 Stage Step Buttons -->
      <div class="grid grid-cols-3 gap-2">
        <button id="nav-stage-1" type="button" class="stage-nav-btn px-3 py-2 rounded-xl border text-left transition-all cursor-pointer flex items-center gap-2">
          <span class="w-6 h-6 rounded-full text-xs font-bold flex items-center justify-center bg-rose-500/25 text-rose-200 border border-rose-300/30 shrink-0">1</span>
          <span class="text-xs sm:text-sm font-semibold truncate">Desain Dress</span>
        </button>

        <button id="nav-stage-2" type="button" class="stage-nav-btn px-3 py-2 rounded-xl border text-left transition-all cursor-pointer flex items-center gap-2">
          <span id="stage2-badge" class="w-6 h-6 rounded-full text-xs font-bold flex items-center justify-center bg-white/10 text-rose-200 border border-white/15 shrink-0">2</span>
          <span class="text-xs sm:text-sm font-semibold truncate">Potong (<span id="nav-cut-count">0/3</span>)</span>
        </button>

        <button id="nav-stage-3" type="button" class="stage-nav-btn px-3 py-2 rounded-xl border text-left transition-all cursor-pointer flex items-center gap-2">
          <span class="w-6 h-6 rounded-full text-xs font-bold flex items-center justify-center bg-white/10 text-rose-200 border border-white/15 shrink-0">3</span>
          <span class="text-xs sm:text-sm font-semibold truncate">Patung 3D</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="w-full max-w-6xl mx-auto flex-1 px-3 sm:px-6 py-3 sm:py-5">
    <!-- ======================================================= -->
    <!-- TAHAP 1: DESAIN & BENTUK DRESS                          -->
    <!-- ======================================================= -->
    <section id="stage-1-panel" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
      <!-- Live 2D Sketch Preview Column -->
      <div id="preview-column" class="lg:col-span-5 atelier-card rounded-3xl p-4 sm:p-5 shadow-2xl flex flex-col items-center">
        <div class="w-full flex items-center justify-between gap-2 mb-3">
          <div>
            <span class="text-[11px] uppercase tracking-wider font-semibold text-rose-300/85">Preview Sketsa 2D</span>
            <h2 id="sketch-title" class="font-display-atelier text-xl sm:text-2xl font-bold text-rose-50">
              A-Line • Sweetheart
            </h2>
          </div>
          <button id="toggle-panel-btn" type="button" class="action-btn px-3 py-1.5 rounded-xl bg-rose-500/20 hover:bg-rose-500/30 border border-rose-300/40 text-xs font-semibold text-rose-100 cursor-pointer">
            Sembunyikan Pilihan
          </button>
        </div>

        <div class="w-full max-w-[330px] aspect-[3/4] rounded-2xl bg-gradient-to-b from-[#2b1a24] via-[#1c1118] to-[#120b0f] border border-rose-200/15 relative overflow-hidden flex items-center justify-center p-3 shadow-inner">
          <svg id="sketch-svg" viewBox="0 0 300 420" class="w-full h-full drop-shadow-[0_12px_20px_rgba(0,0,0,0.5)]" role="img" aria-label="Preview sketsa dress kustom">
            <defs>
              <linearGradient id="sketchFabricGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop id="sketch-stop-1" offset="0%" stop-color="#f472b6" />
                <stop id="sketch-stop-2" offset="55%" stop-color="#db2777" />
                <stop id="sketch-stop-3" offset="100%" stop-color="#831843" />
              </linearGradient>

              <pattern id="sketchMotifPattern" width="32" height="32" patternUnits="userSpaceOnUse"></pattern>

              <clipPath id="clipBodice2D">
                <path id="clip-bodice-path" d="M 118 120 L 182 120 L 176 186 L 124 186 Z" />
              </clipPath>
              <clipPath id="clipSkirt2D">
                <path id="clip-skirt-path" d="M 124 186 L 176 186 L 232 365 L 68 365 Z" />
              </clipPath>
              <clipPath id="clipSleeveL2D">
                <path id="clip-sleeve-l-path" d="M 118 122 L 88 164 L 118 160 Z" />
              </clipPath>
              <clipPath id="clipSleeveR2D">
                <path id="clip-sleeve-r-path" d="M 182 122 L 212 164 L 182 160 Z" />
              </clipPath>
            </defs>

            <!-- Subtle Mannequin Stand Guide -->
            <line x1="150" y1="365" x2="150" y2="402" stroke="#f5d0fe" stroke-opacity="0.22" stroke-width="3" stroke-linecap="round" />
            <ellipse cx="150" cy="404" rx="44" ry="7" fill="none" stroke="#f5d0fe" stroke-opacity="0.24" stroke-width="2" />
            <ellipse cx="150" cy="76" rx="18" ry="22" fill="none" stroke="#f5d0fe" stroke-opacity="0.18" stroke-width="1.8" stroke-dasharray="3 3" />
            <path d="M 138 96 L 138 116 L 162 116 L 162 96" fill="none" stroke="#f5d0fe" stroke-opacity="0.18" stroke-width="1.8" />

            <!-- Sleeves -->
            <g id="sketch-sleeves">
              <path id="sketch-sleeve-l" d="M 118 122 L 88 164 L 118 160 Z" fill="url(#sketchFabricGrad)" stroke="#fce7f3" stroke-width="1.6" stroke-linejoin="round" />
              <path id="sketch-sleeve-r" d="M 182 122 L 212 164 L 182 160 Z" fill="url(#sketchFabricGrad)" stroke="#fce7f3" stroke-width="1.6" stroke-linejoin="round" />
              <path id="sketch-sleeve-l-motif" d="M 118 122 L 88 164 L 118 160 Z" fill="url(#sketchMotifPattern)" clip-path="url(#clipSleeveL2D)" opacity="0.85" />
              <path id="sketch-sleeve-r-motif" d="M 182 122 L 212 164 L 182 160 Z" fill="url(#sketchMotifPattern)" clip-path="url(#clipSleeveR2D)" opacity="0.85" />
              <g id="sketch-sleeve-extra"></g>
            </g>

            <!-- Skirt -->
            <g id="sketch-skirt">
              <path id="sketch-skirt-main" d="M 124 186 L 176 186 L 232 365 L 68 365 Z" fill="url(#sketchFabricGrad)" stroke="#fce7f3" stroke-width="1.8" stroke-linejoin="round" />
              <path id="sketch-skirt-motif" d="M 124 186 L 176 186 L 232 365 L 68 365 Z" fill="url(#sketchMotifPattern)" clip-path="url(#clipSkirt2D)" opacity="0.86" />
              <g id="sketch-skirt-extra"></g>
            </g>

            <!-- Bodice -->
            <g id="sketch-bodice">
              <path id="sketch-bodice-main" d="M 118 122 Q 134 134 150 122 Q 166 134 182 122 L 176 186 L 124 186 Z" fill="url(#sketchFabricGrad)" stroke="#fce7f3" stroke-width="1.8" stroke-linejoin="round" />
              <path id="sketch-bodice-motif" d="M 118 122 Q 134 134 150 122 Q 166 134 182 122 L 176 186 L 124 186 Z" fill="url(#sketchMotifPattern)" clip-path="url(#clipBodice2D)" opacity="0.86" />
              <g id="sketch-bodice-extra"></g>
            </g>

            <!-- Accents -->
            <g id="sketch-accents"></g>
          </svg>
        </div>

        <!-- Selected Spec Badges -->
        <div id="sketch-tags" class="w-full flex flex-wrap gap-1.5 mt-3 text-[11px] text-rose-100/90"></div>

        <!-- Continue to Stage 2 -->
        <button id="to-stage-2-btn" type="button" class="action-btn w-full mt-4 py-3 px-5 rounded-2xl bg-gradient-to-r from-rose-600 via-rose-500 to-amber-500 text-white font-bold text-sm shadow-lg shadow-rose-950/60 flex items-center justify-center gap-2 cursor-pointer">
          <span>Lanjut ke Sesi Potong Kain (3 Sesi)</span>
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M5 12h14" />
            <path d="M12 5l7 7-7 7" />
          </svg>
        </button>
      </div>

      <!-- Customization Options Column -->
      <div id="options-column" class="lg:col-span-7 atelier-card rounded-3xl p-4 sm:p-5 shadow-2xl space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-rose-200/10 pb-3">
          <div>
            <h2 class="font-display-atelier text-2xl font-bold text-rose-50">Pilih Model &amp; Bahan Dress</h2>
            <p class="text-xs text-rose-200/70">Setiap bagian terpisah agar mudah dikombinasikan dan dilihat langsung.</p>
          </div>
          <div class="flex items-center gap-2">
            <button id="random-dress-btn" type="button" class="action-btn px-3 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-rose-200/20 text-xs font-semibold text-rose-100 cursor-pointer">
              Acak Desain
            </button>
            <button id="hide-options-btn" type="button" class="action-btn px-3 py-2 rounded-xl bg-rose-500/20 hover:bg-rose-500/30 border border-rose-300/40 text-xs font-semibold text-rose-100 cursor-pointer">
              Sembunyikan
            </button>
          </div>
        </div>

        <div id="options-scroll-area" class="space-y-4 max-h-[520px] overflow-y-auto pr-1">
          <!-- Bentuk Dress / Silhouette -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">1. Bentuk Dress (Silhouette)</h3>
            <div id="grid-silhouette" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Bagian Atasan / Bodice -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">2. Bagian Atasan (Bodice)</h3>
            <div id="grid-bodice" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Lengan / Sleeve -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">3. Lengan (Sleeve)</h3>
            <div id="grid-sleeve" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Rok / Skirt -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">4. Rok (Skirt)</h3>
            <div id="grid-skirt" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Motif / Pattern -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">5. Motif Kain (Pattern)</h3>
            <div id="grid-motif" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Bahan & Warna Kain -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">6. Bahan &amp; Warna Kain</h3>
            <div id="grid-fabric" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>

          <!-- Aksen / Accents -->
          <div>
            <h3 class="text-xs uppercase tracking-wider font-bold text-rose-300 mb-2">7. Aksen &amp; Detail</h3>
            <div id="grid-accent" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
          </div>
        </div>
      </div>

      <!-- Floating Show Options Button when Hidden -->
      <button id="floating-show-options-btn" type="button" class="hidden fixed bottom-5 right-5 z-40 action-btn px-4 py-3 rounded-2xl bg-gradient-to-r from-rose-600 to-amber-500 text-white font-bold text-xs sm:text-sm shadow-2xl border border-rose-200/40 cursor-pointer">
        Tampilkan Pilihan Dress
      </button>
    </section>

    <!-- ======================================================= -->
    <!-- TAHAP 2: 3 SESI PEMOTONGAN KAIN                         -->
    <!-- ======================================================= -->
    <section id="stage-2-panel" class="hidden grid-cols-1 lg:grid-cols-12 gap-5 items-start">
      <!-- Session Status & Actions -->
      <div class="lg:col-span-4 atelier-card rounded-3xl p-4 sm:p-5 shadow-2xl space-y-4">
        <div>
          <span class="text-[11px] uppercase tracking-wider font-semibold text-rose-300/85">Tahap 2 • Pemotongan Kain</span>
          <h2 class="font-display-atelier text-2xl font-bold text-rose-50 mt-0.5">3 Sesi Pola Kain</h2>
          <p class="text-xs sm:text-sm text-rose-200/75 mt-1">
            Seret kursor atau jari mengikuti garis pola putus-putus hingga selesai di tiap sesi.
          </p>
        </div>

        <div id="session-cards" class="space-y-2"></div>

        <div class="rounded-2xl bg-black/30 border border-rose-200/15 p-3.5 space-y-2">
          <div class="flex items-center justify-between text-xs font-semibold">
            <span id="active-session-title" class="text-rose-100">Sesi 1: Pola Atasan</span>
            <span id="active-session-pct" class="text-rose-300 font-bold">0%</span>
          </div>
          <div class="w-full h-3 rounded-full bg-stone-950 overflow-hidden p-0.5 border border-white/10">
            <div id="session-bar" class="h-full rounded-full bg-gradient-to-r from-rose-500 to-amber-400 transition-all duration-150" style="width: 0%;"></div>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2">
          <button id="repeat-session-btn" type="button" class="action-btn py-2.5 px-3 rounded-xl bg-white/5 hover:bg-white/10 border border-rose-200/20 text-xs font-semibold text-rose-100 cursor-pointer">
            Ulangi Sesi
          </button>
          <button id="assist-cut-btn" type="button" class="action-btn py-2.5 px-3 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-300/40 text-xs font-semibold text-amber-100 cursor-pointer">
            Potong Otomatis
          </button>
        </div>

        <button id="to-stage-3-btn" type="button" disabled class="action-btn w-full py-3 px-4 rounded-2xl bg-gradient-to-r from-rose-600 to-amber-500 text-white font-bold text-sm shadow-lg disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer">
          <span id="to-stage-3-label">Selesaikan 3/3 Sesi ke Patung 3D</span>
        </button>

        <button id="back-to-stage-1-btn" type="button" class="action-btn w-full py-2.5 px-4 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 text-xs font-semibold text-rose-200 cursor-pointer">
          ← Kembali ke Desain Dress
        </button>
      </div>

      <!-- Interactive Cutting Canvas -->
      <div class="lg:col-span-8 atelier-card rounded-3xl p-3 sm:p-5 shadow-2xl flex flex-col">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3 px-1">
          <span id="session-badge-label" class="px-3 py-1 rounded-full text-xs font-bold bg-rose-500/25 border border-rose-400/40 text-rose-100">
            Sesi 1 dari 3
          </span>
          <span class="text-xs text-rose-200/70">
            Tekan &amp; geser di sepanjang garis pola
          </span>
        </div>

        <div class="w-full h-[380px] sm:h-[470px] rounded-2xl overflow-hidden border border-rose-200/20 bg-[#1a1117] relative shadow-inner">
          <canvas id="cut-canvas"></canvas>
        </div>
      </div>
    </section>

    <!-- ======================================================= -->
    <!-- TAHAP 3: SHOWCASE PATUNG 3D (MODEL 46031.JPG)           -->
    <!-- ======================================================= -->
    <section id="stage-3-panel" class="hidden grid-cols-1 lg:grid-cols-12 gap-5 items-start">
      <!-- 3D Mannequin Viewport -->
      <div class="lg:col-span-8 atelier-card rounded-3xl p-3 sm:p-5 shadow-2xl flex flex-col">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3 px-1">
          <div>
            <span class="text-[11px] uppercase tracking-wider font-semibold text-amber-300/90">Tahap 3 • Etalase Patung 3D</span>
            <h2 class="font-display-atelier text-2xl font-bold text-rose-50 leading-tight">
              Patung Manekin 3D — Putar 360° &amp; Cek Detail
            </h2>
          </div>
          <span class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/20 border border-emerald-400/35 text-emerald-200">
            3/3 Sesi Selesai
          </span>
        </div>

        <div class="w-full h-[420px] sm:h-[530px] rounded-2xl overflow-hidden border border-rose-200/20 studio-backdrop-3d relative shadow-inner">
          <canvas id="mannequin-3d-canvas"></canvas>

          <div class="absolute top-3 left-3 pointer-events-none px-3 py-1.5 rounded-xl bg-black/55 backdrop-blur-md border border-white/10 text-[11px] text-rose-50/90">
            Drag untuk memutar patung • Scroll untuk zoom
          </div>

          <div id="no-webgl-box" class="hidden absolute inset-0 bg-[#1b1218]/95 p-6 flex-col items-center justify-center text-center">
            <p class="font-display-atelier text-2xl font-bold text-rose-200 mb-2">WebGL Tidak Tersedia</p>
            <p class="text-xs sm:text-sm text-rose-100/75 max-w-md">
              Browser Anda tidak mendukung atau menonaktifkan WebGL. Detail lengkap dress Anda tetap tampil di panel kanan.
            </p>
          </div>
        </div>

        <!-- Angle & Camera Buttons -->
        <div class="mt-3.5 flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
            <button type="button" data-view-angle="front" class="cam-angle-btn action-btn px-3 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-rose-200/20 text-xs font-semibold text-rose-50 cursor-pointer">
              Depan
            </button>
            <button type="button" data-view-angle="left" class="cam-angle-btn action-btn px-3 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-rose-200/20 text-xs font-semibold text-rose-50 cursor-pointer">
              Kiri
            </button>
            <button type="button" data-view-angle="back" class="cam-angle-btn action-btn px-3 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-rose-200/20 text-xs font-semibold text-rose-50 cursor-pointer">
              Belakang
            </button>
            <button type="button" data-view-angle="right" class="cam-angle-btn action-btn px-3 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-rose-200/20 text-xs font-semibold text-rose-50 cursor-pointer">
              Kanan
            </button>
          </div>

          <div class="flex items-center gap-2">
            <button id="spin-toggle-btn" type="button" class="action-btn px-3.5 py-2 rounded-xl bg-rose-500/25 hover:bg-rose-500/35 border border-rose-300/40 text-xs font-semibold text-rose-100 cursor-pointer">
              Putar Otomatis: ON
            </button>
            <button id="reset-cam-btn" type="button" class="action-btn px-3 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-xs font-semibold text-rose-200 cursor-pointer">
              Reset Posisi
            </button>
          </div>
        </div>
      </div>

      <!-- Dress Summary & Actions -->
      <div class="lg:col-span-4 atelier-card rounded-3xl p-4 sm:p-5 shadow-2xl space-y-4">
        <div>
          <span class="text-[11px] uppercase tracking-wider font-semibold text-rose-300/85">Ringkasan Dress</span>
          <h3 id="final-dress-heading" class="font-display-atelier text-2xl font-bold text-rose-50 mt-0.5">
            Dress Kustom Anda
          </h3>
          <p class="text-xs sm:text-sm text-rose-200/75 mt-1">
            Terpasang pas di tubuh patung manekin putih mengilap setelah 3 sesi pemotongan.
          </p>
        </div>

        <div id="final-spec-rows" class="rounded-2xl bg-black/30 border border-rose-200/15 p-3.5 space-y-2 text-xs sm:text-sm"></div>

        <div class="space-y-2.5 pt-1">
          <button id="edit-design-btn" type="button" class="action-btn w-full py-3 px-4 rounded-2xl bg-gradient-to-r from-rose-600 to-amber-500 text-white font-bold text-sm shadow-lg cursor-pointer">
            Ubah Desain Dress
          </button>
          <button id="start-fresh-btn" type="button" class="action-btn w-full py-2.5 px-4 rounded-2xl bg-white/10 hover:bg-white/15 border border-rose-200/25 text-xs sm:text-sm font-semibold text-rose-100 cursor-pointer">
            Buat Dress Baru
          </button>
        </div>
      </div>
    </section>
  </main>

  <script>
    (function () {
      'use strict';

      // =====================================================================
      // 1. OPTIONS CATALOG (SEPARATE SILHOUETTE, BODICE, SLEEVE, SKIRT, MOTIF, FABRIC, ACCENT)
      // =====================================================================
      const OPTIONS = {
        silhouette: [
          { id: 'a-line', label: 'A-Line', hint: 'Melebar halus seperti huruf A' },
          { id: 'mermaid', label: 'Mermaid', hint: 'Pas di pinggul & mekar di bawah' },
          { id: 'ballgown', label: 'Ballgown', hint: 'Rok mengembang bervolume mewah' },
          { id: 'sheath', label: 'Sheath / Column', hint: 'Lurus ramping mengikuti garis tubuh' },
          { id: 'empire', label: 'Empire', hint: 'Potongan tinggi di bawah dada' }
        ],
        bodice: [
          { id: 'sweetheart', label: 'Sweetheart', hint: 'Lekuk leher manis menyerupai hati' },
          { id: 'v-neck', label: 'V-Neck', hint: 'Garis leher V yang elegan' },
          { id: 'halter', label: 'Halter', hint: 'Mengait anggun di sekitar leher' },
          { id: 'off-shoulder', label: 'Off-Shoulder', hint: 'Jatuh santai di bawah bahu' },
          { id: 'high-neck', label: 'High-Neck', hint: 'Garis leher tinggi rapi berkelas' }
        ],
        sleeve: [
          { id: 'sleeveless', label: 'Tanpa Lengan', hint: 'Bahu & lengan bebas terbuka' },
          { id: 'puff', label: 'Puff Sleeve', hint: 'Lengan menggelembung lembut' },
          { id: 'bell', label: 'Bell Sleeve', hint: 'Melebar menyerupai lonceng' },
          { id: 'long-fitted', label: 'Long Fitted', hint: 'Lengan panjang pas mengikuti tangan' },
          { id: 'flutter', label: 'Flutter', hint: 'Aksen sayap tipis melambai' }
        ],
        skirt: [
          { id: 'midi-flare', label: 'Midi Flare', hint: 'Panjang pertengahan betis & mengembang' },
          { id: 'floor-flowing', label: 'Floor Flowing', hint: 'Jatuh panjang menjuntai ke lantai' },
          { id: 'tiered-ruffle', label: 'Tiered Ruffle', hint: 'Bertingkat dengan gelombang ruffle' },
          { id: 'high-low', label: 'High-Low', hint: 'Depan lebih pendek, belakang panjang' },
          { id: 'pleated', label: 'Pleated', hint: 'Lipit plisket halus berirama' }
        ],
        motif: [
          { id: 'solid', label: 'Polos Elegan', hint: 'Kilau kain murni tanpa motif' },
          { id: 'floral', label: 'Floral', hint: 'Motif bunga & daun botani' },
          { id: 'stripes', label: 'Garis / Stripes', hint: 'Garis-garis rapi bergaya modern' },
          { id: 'polkadot', label: 'Polkadot', hint: 'Bintik-bintik manis berjarak teratur' },
          { id: 'brokat', label: 'Brokat / Lace Mesh', hint: 'Jalinan renda & ornamen klasik' }
        ],
        fabric: [
          {
            id: 'rose-satin',
            label: 'Rose Satin',
            material: 'Satin',
            light: '#fda4af',
            base: '#e11d48',
            dark: '#881337',
            trim: '#ffe4e6',
            roughness: 0.22,
            metalness: 0.18
          },
          {
            id: 'royal-velvet',
            label: 'Royal Velvet',
            material: 'Velvet',
            light: '#c084fc',
            base: '#6b21a8',
            dark: '#3b0764',
            trim: '#f3e8ff',
            roughness: 0.84,
            metalness: 0.05
          },
          {
            id: 'champagne-silk',
            label: 'Champagne Silk',
            material: 'Silk',
            light: '#fef3c7',
            base: '#d97706',
            dark: '#78350f',
            trim: '#fffbeb',
            roughness: 0.28,
            metalness: 0.16
          },
          {
            id: 'sapphire-organza',
            label: 'Sapphire Organza',
            material: 'Organza',
            light: '#7dd3fc',
            base: '#0284c7',
            dark: '#0c4a6e',
            trim: '#e0f2fe',
            roughness: 0.34,
            metalness: 0.2
          },
          {
            id: 'sage-cotton',
            label: 'Sage Cotton',
            material: 'Cotton',
            light: '#86efac',
            base: '#16a34a',
            dark: '#14532d',
            trim: '#dcfce7',
            roughness: 0.72,
            metalness: 0.04
          },
          {
            id: 'pearl-ivory',
            label: 'Pearl Ivory',
            material: 'Silk',
            light: '#ffffff',
            base: '#e5dec9',
            dark: '#9c927d',
            trim: '#fde68a',
            roughness: 0.3,
            metalness: 0.12
          }
        ],
        accent: [
          { id: 'ribbon', label: 'Pita Pinggang', hint: 'Pita manis di bagian pinggang' },
          { id: 'lace-trim', label: 'Renda / Lace Trim', hint: 'Lis renda halus pada tepi busana' },
          { id: 'pearls', label: 'Kancing Mutiara', hint: 'Barisan mutiara berkilau' },
          { id: 'belt', label: 'Sabuk / Belt', hint: 'Sabuk ramping pengikat pinggang' },
          { id: 'none', label: 'Tanpa Aksen', hint: 'Tampilan bersih tanpa tambahan' }
        ]
      };

      const CUT_SESSIONS_META = [
        {
          id: 0,
          title: 'Sesi 1: Pola Atasan',
          desc: 'Potong lekuk pola bodice atasan sepanjang garis putus-putus.'
        },
        {
          id: 1,
          title: 'Sesi 2: Pola Rok & Detail',
          desc: 'Potong lekuk pola rok utama & garis lipit kain.'
        },
        {
          id: 2,
          title: 'Sesi 3: Potongan Lengan & Aksen',
          desc: 'Potong potongan lengan & aksen akhir sebelum ke patung 3D.'
        }
      ];

      // =====================================================================
      // 2. STATE
      // =====================================================================
      const appState = {
        stage: 1,
        panelVisible: true,
        soundOn: true,
        audioCtx: null,
        design: {
          silhouette: 'a-line',
          bodice: 'sweetheart',
          sleeve: 'puff',
          skirt: 'floor-flowing',
          motif: 'floral',
          fabric: 'rose-satin',
          accent: 'ribbon'
        },
        cut: {
          active: 0,
          done: [false, false, false],
          pct: [0, 0, 0],
          paths: [[], [], []],
          flags: [[], [], []],
          pointerDown: false,
          pointerPos: null,
          scraps: []
        }
      };

      // =====================================================================
      // 3. DOM ELEMENTS
      // =====================================================================
      const stage1Panel = document.getElementById('stage-1-panel');
      const stage2Panel = document.getElementById('stage-2-panel');
      const stage3Panel = document.getElementById('stage-3-panel');
      const previewColumn = document.getElementById('preview-column');
      const optionsColumn = document.getElementById('options-column');
      const floatingShowOptionsBtn = document.getElementById('floating-show-options-btn');

      const toastEl = document.getElementById('atelier-toast');
      const toastTextEl = document.getElementById('atelier-toast-text');
      let toastTimeout = null;

      // =====================================================================
      // 4. SOUND & TOAST
      // =====================================================================
      function getAudioContext() {
        if (!appState.soundOn) return null;
        try {
          if (!appState.audioCtx) {
            const Ctx = window.AudioContext || window.webkitAudioContext;
            if (Ctx) appState.audioCtx = new Ctx();
          }
          if (appState.audioCtx && appState.audioCtx.state === 'suspended') {
            appState.audioCtx.resume();
          }
          return appState.audioCtx;
        } catch (e) {
          return null;
        }
      }

      function playSnipSfx() {
        const ctx = getAudioContext();
        if (!ctx) return;
        try {
          const now = ctx.currentTime;
          const len = Math.floor(ctx.sampleRate * 0.04);
          const buf = ctx.createBuffer(1, len, ctx.sampleRate);
          const ch = buf.getChannelData(0);
          for (let i = 0; i < len; i++) {
            ch[i] = (Math.random() * 2 - 1) * Math.exp(-i / (len * 0.35));
          }
          const src = ctx.createBufferSource();
          src.buffer = buf;

          const filter = ctx.createBiquadFilter();
          filter.type = 'bandpass';
          filter.frequency.setValueAtTime(2500 + Math.random() * 800, now);

          const gain = ctx.createGain();
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.04);

          src.connect(filter);
          filter.connect(gain);
          gain.connect(ctx.destination);
          src.start(now);
        } catch (e) {
          // Ignore
        }
      }

      function playCompleteSfx(allFinished) {
        const ctx = getAudioContext();
        if (!ctx) return;
        try {
          const now = ctx.currentTime;
          const freqs = allFinished ? [523.25, 659.25, 783.99, 1046.5] : [523.25, 659.25, 783.99];
          freqs.forEach((f, i) => {
            const osc = ctx.createOscillator();
            const g = ctx.createGain();
            osc.type = 'triangle';
            const t = now + i * 0.075;
            osc.frequency.setValueAtTime(f, t);
            g.gain.setValueAtTime(0.001, t);
            g.gain.linearRampToValueAtTime(0.1, t + 0.015);
            g.gain.exponentialRampToValueAtTime(0.001, t + 0.22);
            osc.connect(g);
            g.connect(ctx.destination);
            osc.start(t);
            osc.stop(t + 0.23);
          });
        } catch (e) {
          // Ignore
        }
      }

      function notify(msg) {
        toastTextEl.textContent = msg;
        toastEl.classList.remove('opacity-0', '-translate-y-2');
        toastEl.classList.add('opacity-100', 'translate-y-0');
        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
          toastEl.classList.remove('opacity-100', 'translate-y-0');
          toastEl.classList.add('opacity-0', '-translate-y-2');
        }, 2500);
      }

      // =====================================================================
      // 5. HELPERS & STAGE SWITCHING
      // =====================================================================
      function currentDesignSpec() {
        const find = (cat) => OPTIONS[cat].find((o) => o.id === appState.design[cat]) || OPTIONS[cat][0];
        return {
          silhouette: find('silhouette'),
          bodice: find('bodice'),
          sleeve: find('sleeve'),
          skirt: find('skirt'),
          motif: find('motif'),
          fabric: find('fabric'),
          accent: find('accent')
        };
      }

      function completedCutCount() {
        return appState.cut.done.filter(Boolean).length;
      }

      function goToStage(num) {
        if (num === 3 && completedCutCount() < 3) {
          notify('Selesaikan dulu 3 sesi pemotongan kain untuk melihat Patung 3D!');
          return;
        }

        appState.stage = num;
        stage1Panel.classList.toggle('hidden', num !== 1);
        stage1Panel.classList.toggle('grid', num === 1);

        stage2Panel.classList.toggle('hidden', num !== 2);
        stage2Panel.classList.toggle('grid', num === 2);

        stage3Panel.classList.toggle('hidden', num !== 3);
        stage3Panel.classList.toggle('grid', num === 3);

        const navBtns = [document.getElementById('nav-stage-1'), document.getElementById('nav-stage-2'), document.getElementById('nav-stage-3')];
        navBtns.forEach((btn, idx) => {
          const active = idx + 1 === num;
          btn.classList.toggle('bg-rose-500/20', active);
          btn.classList.toggle('border-rose-400/60', active);
          btn.classList.toggle('bg-white/5', !active);
          btn.classList.toggle('border-white/10', !active);
        });

        if (num === 1) {
          render2DSketch();
        } else if (num === 2) {
          requestAnimationFrame(() => {
            setupCutCanvas();
            renderCutUI();
          });
        } else if (num === 3) {
          renderShowcaseDetails();
          requestAnimationFrame(() => {
            initOrRefresh3D();
          });
        }
      }

      // =====================================================================
      // 6. STAGE 1: OPTIONS & 2D SKETCH PREVIEW
      // =====================================================================
      function renderOptionGrids() {
        const categories = ['silhouette', 'bodice', 'sleeve', 'skirt', 'motif', 'fabric', 'accent'];
        categories.forEach((cat) => {
          const grid = document.getElementById(`grid-${cat}`);
          if (!grid) return;
          grid.innerHTML = '';

          OPTIONS[cat].forEach((item) => {
            const selected = appState.design[cat] === item.id;
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = `choice-btn text-left rounded-xl p-2.5 border bg-white/[0.03] cursor-pointer ${selected ? 'is-selected' : 'border-white/10'}`;

            if (cat === 'fabric') {
              btn.innerHTML = `
                <div class="flex items-center gap-2">
                  <span class="w-4 h-4 rounded-full border border-white/40 shrink-0" style="background: linear-gradient(135deg, ${item.light}, ${item.base}, ${item.dark});"></span>
                  <div class="min-w-0">
                    <div class="text-xs font-semibold text-rose-50 truncate">${item.label}</div>
                    <div class="text-[10px] text-rose-200/60">${item.material}</div>
                  </div>
                </div>
              `;
            } else {
              btn.innerHTML = `
                <div class="text-xs font-semibold text-rose-50 leading-tight">${item.label}</div>
                <div class="text-[10px] text-rose-200/60 mt-0.5 line-clamp-1">${item.hint}</div>
              `;
            }

            btn.addEventListener('click', () => {
              appState.design[cat] = item.id;
              renderOptionGrids();
              render2DSketch();
            });

            grid.appendChild(btn);
          });
        });
      }

      function applyMotifPattern2D(motifId, trimHex) {
        const pat = document.getElementById('sketchMotifPattern');
        if (!pat) return;

        if (motifId === 'solid') {
          pat.innerHTML = '';
        } else if (motifId === 'floral') {
          pat.innerHTML = `
            <circle cx="16" cy="16" r="3" fill="none" stroke="${trimHex}" stroke-width="1.2" stroke-opacity="0.55" />
            <circle cx="16" cy="10.5" r="2" fill="${trimHex}" fill-opacity="0.38" />
            <circle cx="21.5" cy="16" r="2" fill="${trimHex}" fill-opacity="0.38" />
            <circle cx="16" cy="21.5" r="2" fill="${trimHex}" fill-opacity="0.38" />
            <circle cx="10.5" cy="16" r="2" fill="${trimHex}" fill-opacity="0.38" />
          `;
        } else if (motifId === 'stripes') {
          pat.innerHTML = `
            <line x1="8" y1="0" x2="8" y2="32" stroke="${trimHex}" stroke-opacity="0.4" stroke-width="1.6" />
            <line x1="24" y1="0" x2="24" y2="32" stroke="${trimHex}" stroke-opacity="0.4" stroke-width="1.6" />
          `;
        } else if (motifId === 'polkadot') {
          pat.innerHTML = `
            <circle cx="9" cy="9" r="2.4" fill="${trimHex}" fill-opacity="0.52" />
            <circle cx="23" cy="23" r="2.4" fill="${trimHex}" fill-opacity="0.52" />
          `;
        } else if (motifId === 'brokat') {
          pat.innerHTML = `
            <path d="M 16 2 L 30 16 L 16 30 L 2 16 Z" fill="none" stroke="${trimHex}" stroke-opacity="0.45" stroke-width="1.2" />
            <circle cx="16" cy="16" r="2.5" fill="none" stroke="${trimHex}" stroke-opacity="0.5" stroke-width="1.1" />
          `;
        }
      }

      function render2DSketch() {
        const spec = currentDesignSpec();
        document.getElementById('sketch-title').textContent = `${spec.silhouette.label} • ${spec.bodice.label}`;

        document.getElementById('sketch-stop-1').setAttribute('stop-color', spec.fabric.light);
        document.getElementById('sketch-stop-2').setAttribute('stop-color', spec.fabric.base);
        document.getElementById('sketch-stop-3').setAttribute('stop-color', spec.fabric.dark);
        applyMotifPattern2D(spec.motif.id, spec.fabric.trim);

        const waistY = spec.silhouette.id === 'empire' ? 164 : 186;
        const waistW = 26;
        const wL = 150 - waistW;
        const wR = 150 + waistW;

        let bodiceD = `M 118 122 Q 134 134 150 122 Q 166 134 182 122 L ${wR} ${waistY} L ${wL} ${waistY} Z`;
        if (spec.bodice.id === 'v-neck') {
          bodiceD = `M 116 118 L 150 156 L 184 118 L ${wR} ${waistY} L ${wL} ${waistY} Z`;
        } else if (spec.bodice.id === 'halter') {
          bodiceD = `M 128 120 L 172 120 L ${wR} ${waistY} L ${wL} ${waistY} Z`;
        } else if (spec.bodice.id === 'off-shoulder') {
          bodiceD = `M 106 136 Q 150 144 194 136 L ${wR} ${waistY} L ${wL} ${waistY} Z`;
        } else if (spec.bodice.id === 'high-neck') {
          bodiceD = `M 134 104 L 166 104 L 182 122 L ${wR} ${waistY} L ${wL} ${waistY} L 118 122 Z`;
        }

        document.getElementById('sketch-bodice-main').setAttribute('d', bodiceD);
        document.getElementById('sketch-bodice-motif').setAttribute('d', bodiceD);
        document.getElementById('clip-bodice-path').setAttribute('d', bodiceD);

        const bodiceExtra = document.getElementById('sketch-bodice-extra');
        bodiceExtra.innerHTML =
          spec.bodice.id === 'halter'
            ? `<path d="M 128 120 L 150 96 L 172 120" fill="none" stroke="${spec.fabric.trim}" stroke-width="2.2" />`
            : '';

        let leftSleeveD = '';
        let rightSleeveD = '';
        if (spec.sleeve.id === 'puff') {
          leftSleeveD = `M 118 122 C 88 122, 82 156, 94 166 L 118 160 Z`;
          rightSleeveD = `M 182 122 C 212 122, 218 156, 206 166 L 182 160 Z`;
        } else if (spec.sleeve.id === 'bell') {
          leftSleeveD = `M 118 124 L 96 176 L 72 224 L 106 226 L 116 174 Z`;
          rightSleeveD = `M 182 124 L 204 176 L 228 224 L 194 226 L 184 174 Z`;
        } else if (spec.sleeve.id === 'long-fitted') {
          leftSleeveD = `M 118 124 L 92 238 L 106 240 L 118 154 Z`;
          rightSleeveD = `M 182 124 L 208 238 L 194 240 L 182 154 Z`;
        } else if (spec.sleeve.id === 'flutter') {
          leftSleeveD = `M 118 124 C 94 134, 78 164, 74 186 C 92 182, 106 172, 118 156 Z`;
          rightSleeveD = `M 182 124 C 206 134, 222 164, 226 186 C 208 182, 194 172, 182 156 Z`;
        }

        ['sketch-sleeve-l', 'sketch-sleeve-l-motif', 'clip-sleeve-l-path'].forEach((id) =>
          document.getElementById(id).setAttribute('d', leftSleeveD)
        );
        ['sketch-sleeve-r', 'sketch-sleeve-r-motif', 'clip-sleeve-r-path'].forEach((id) =>
          document.getElementById(id).setAttribute('d', rightSleeveD)
        );

        let hemL = 72;
        let hemR = 228;
        let hemY = spec.skirt.id === 'midi-flare' ? 318 : 365;
        let skirtD = `M ${wL} ${waistY} L ${wR} ${waistY} L ${hemR} ${hemY} L ${hemL} ${hemY} Z`;

        if (spec.silhouette.id === 'ballgown') {
          hemL = 38;
          hemR = 262;
          skirtD = `M ${wL} ${waistY} L ${wR} ${waistY} C ${wR + 68} 252, ${hemR + 12} 325, ${hemR} ${hemY} L ${hemL} ${hemY} C ${hemL - 12} 325, ${wL - 68} 252, ${wL} ${waistY} Z`;
        } else if (spec.silhouette.id === 'mermaid') {
          hemL = 64;
          hemR = 236;
          skirtD = `M ${wL} ${waistY} L ${wR} ${waistY} C ${wR + 10} 235, ${wR + 6} 275, ${wR - 2} 296 C ${hemR + 12} 325, ${hemR + 6} 350, ${hemR} ${hemY} L ${hemL} ${hemY} C ${hemL - 6} 350, ${hemL - 12} 325, ${wL + 2} 296 C ${wL - 6} 275, ${wL - 10} 235, ${wL} ${waistY} Z`;
        } else if (spec.silhouette.id === 'sheath') {
          hemL = 116;
          hemR = 184;
          skirtD = `M ${wL} ${waistY} L ${wR} ${waistY} L ${hemR} ${hemY} L ${hemL} ${hemY} Z`;
        }

        if (spec.skirt.id === 'high-low') {
          skirtD = `M ${wL} ${waistY} L ${wR} ${waistY} L ${hemR + 16} 366 Q 165 344 ${hemL} 324 Z`;
        }

        ['sketch-skirt-main', 'sketch-skirt-motif', 'clip-skirt-path'].forEach((id) =>
          document.getElementById(id).setAttribute('d', skirtD)
        );

        const skirtExtra = document.getElementById('sketch-skirt-extra');
        skirtExtra.innerHTML = '';
        if (spec.skirt.id === 'pleated') {
          for (let i = 1; i <= 5; i++) {
            const t = i / 6;
            const x1 = wL + (wR - wL) * t;
            const x2 = hemL + (hemR - hemL) * t;
            skirtExtra.innerHTML += `<line x1="${x1.toFixed(1)}" y1="${waistY}" x2="${x2.toFixed(1)}" y2="${hemY}" stroke="#fce7f3" stroke-opacity="0.34" stroke-width="1.3" />`;
          }
        } else if (spec.skirt.id === 'tiered-ruffle') {
          [0.35, 0.7].forEach((r) => {
            const yP = waistY + (hemY - waistY) * r;
            const xL = wL + (hemL - wL) * r - 5;
            const xR = wR + (hemR - wR) * r + 5;
            skirtExtra.innerHTML += `<path d="M ${xL.toFixed(1)} ${yP.toFixed(1)} Q 150 ${(yP + 12).toFixed(1)} ${xR.toFixed(1)} ${yP.toFixed(1)}" fill="none" stroke="#fff1f2" stroke-opacity="0.5" stroke-width="1.7" />`;
          });
        }

        const accEl = document.getElementById('sketch-accents');
        accEl.innerHTML = '';
        if (spec.accent.id === 'ribbon') {
          accEl.innerHTML = `
            <rect x="${wL - 2}" y="${waistY - 3}" width="${wR - wL + 4}" height="6.5" rx="3" fill="${spec.fabric.trim}" stroke="#881337" stroke-width="1" />
            <path d="M 150 ${waistY + 1} L 135 ${waistY + 24} L 144 ${waistY + 21} L 150 ${waistY + 5} L 156 ${waistY + 21} L 165 ${waistY + 24} Z" fill="${spec.fabric.trim}" opacity="0.9" />
          `;
        } else if (spec.accent.id === 'lace-trim') {
          accEl.innerHTML = `<path d="M ${wL} ${waistY} Q 150 ${waistY + 6} ${wR} ${waistY}" fill="none" stroke="#fff1f2" stroke-width="3" stroke-dasharray="3 2.5" />`;
        } else if (spec.accent.id === 'pearls') {
          let pearls = '';
          for (let px = wL + 4; px <= wR - 4; px += 7) {
            pearls += `<circle cx="${px.toFixed(1)}" cy="${waistY}" r="3" fill="#ffffff" stroke="#cbd5e1" stroke-width="0.8" />`;
          }
          accEl.innerHTML = pearls;
        } else if (spec.accent.id === 'belt') {
          accEl.innerHTML = `<rect x="${wL - 2}" y="${waistY - 3.5}" width="${wR - wL + 4}" height="7" rx="2" fill="${spec.fabric.trim}" stroke="#334155" stroke-width="1.2" />`;
        }

        document.getElementById('sketch-tags').innerHTML = [
          spec.silhouette.label,
          spec.bodice.label,
          spec.sleeve.label,
          spec.skirt.label,
          spec.motif.label,
          spec.accent.label
        ]
          .map((t) => `<span class="px-2.5 py-1 rounded-lg bg-white/[0.06] border border-white/10">${t}</span>`)
          .join('');
      }

      function toggleOptionsPanel(forceVisible) {
        const next = typeof forceVisible === 'boolean' ? forceVisible : !appState.panelVisible;
        appState.panelVisible = next;
        optionsColumn.classList.toggle('hidden', !next);
        floatingShowOptionsBtn.classList.toggle('hidden', next);
        if (next) {
          previewColumn.classList.remove('lg:col-span-12', 'max-w-md', 'mx-auto');
          previewColumn.classList.add('lg:col-span-5');
        } else {
          previewColumn.classList.remove('lg:col-span-5');
          previewColumn.classList.add('lg:col-span-12', 'max-w-md', 'mx-auto');
        }
      }

      function randomizeAllOptions() {
        const pick = (arr) => arr[Math.floor(Math.random() * arr.length)].id;
        appState.design = {
          silhouette: pick(OPTIONS.silhouette),
          bodice: pick(OPTIONS.bodice),
          sleeve: pick(OPTIONS.sleeve),
          skirt: pick(OPTIONS.skirt),
          motif: pick(OPTIONS.motif),
          fabric: pick(OPTIONS.fabric),
          accent: pick(OPTIONS.accent)
        };
        renderOptionGrids();
        render2DSketch();
        if (threeCtx.ready) {
          buildCustomDressOnMannequin();
        }
        notify('Desain dress diacak!');
      }

      // =====================================================================
      // 7. STAGE 2: 3 FABRIC CUTTING SESSIONS
      // =====================================================================
      const cutCanvas = document.getElementById('cut-canvas');
      const cutCtx = cutCanvas.getContext('2d');

      function buildCutPattern(idx, w, h) {
        const pts = [];
        const padX = Math.max(44, w * 0.14);
        const padY = Math.max(44, h * 0.15);
        const spanW = w - padX * 2;
        const spanH = h - padY * 2;
        const count = 42;

        for (let i = 0; i <= count; i++) {
          const t = i / count;
          const x = padX + spanW * t;
          let y = padY + spanH * 0.5;
          if (idx === 0) {
            y = padY + spanH * 0.5 - Math.sin(t * Math.PI * 2) * (spanH * 0.24);
          } else if (idx === 1) {
            const flare = Math.pow(t - 0.5, 2) * 1.5;
            y = padY + spanH * 0.35 + flare * (spanH * 0.45);
          } else {
            y = padY + spanH * 0.5 + Math.sin(t * Math.PI * 3) * (spanH * 0.24);
          }
          pts.push({ x, y });
        }
        return pts;
      }

      function setupCutCanvas() {
        const rect = cutCanvas.getBoundingClientRect();
        if (rect.width < 10 || rect.height < 10) return;

        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        cutCanvas.width = Math.floor(rect.width * dpr);
        cutCanvas.height = Math.floor(rect.height * dpr);
        cutCtx.setTransform(dpr, 0, 0, dpr, 0, 0);

        for (let s = 0; s < 3; s++) {
          const pts = buildCutPattern(s, rect.width, rect.height);
          const prevFlags = appState.cut.flags[s];
          appState.cut.paths[s] = pts;
          if (appState.cut.done[s]) {
            appState.cut.flags[s] = new Array(pts.length).fill(true);
          } else if (prevFlags && prevFlags.length === pts.length) {
            appState.cut.flags[s] = prevFlags;
          } else {
            appState.cut.flags[s] = new Array(pts.length).fill(false);
          }
        }
        drawCutCanvas();
      }

      function addCutScrap(x, y, hex) {
        appState.cut.scraps.push({
          x,
          y,
          vx: (Math.random() - 0.5) * 3.4,
          vy: 1.2 + Math.random() * 2.2,
          rot: Math.random() * Math.PI * 2,
          vr: (Math.random() - 0.5) * 0.16,
          w: 8 + Math.random() * 7,
          h: 5 + Math.random() * 4,
          color: hex,
          alpha: 1
        });
      }

      function drawCutCanvas() {
        const rect = cutCanvas.getBoundingClientRect();
        const w = rect.width;
        const h = rect.height;
        if (w < 10 || h < 10) return;

        const spec = currentDesignSpec();
        const sIdx = appState.cut.active;
        const pts = appState.cut.paths[sIdx] || [];
        const flags = appState.cut.flags[sIdx] || [];

        cutCtx.clearRect(0, 0, w, h);

        // Fabric sheet
        const grad = cutCtx.createLinearGradient(0, 0, w, h);
        grad.addColorStop(0, spec.fabric.light);
        grad.addColorStop(0.55, spec.fabric.base);
        grad.addColorStop(1, spec.fabric.dark);

        cutCtx.save();
        cutCtx.globalAlpha = 0.28;
        cutCtx.fillStyle = grad;
        cutCtx.beginPath();
        cutCtx.roundRect(16, 16, w - 32, h - 32, 18);
        cutCtx.fill();
        cutCtx.restore();

        if (pts.length > 1) {
          // Dashed guide
          cutCtx.save();
          cutCtx.setLineDash([8, 7]);
          cutCtx.lineWidth = 4;
          cutCtx.lineCap = 'round';
          cutCtx.strokeStyle = 'rgba(255, 241, 242, 0.45)';
          cutCtx.beginPath();
          cutCtx.moveTo(pts[0].x, pts[0].y);
          for (let i = 1; i < pts.length; i++) cutCtx.lineTo(pts[i].x, pts[i].y);
          cutCtx.stroke();
          cutCtx.restore();

          // Cut line
          cutCtx.save();
          cutCtx.lineWidth = 5;
          cutCtx.lineCap = 'round';
          cutCtx.strokeStyle = '#fb7185';
          for (let i = 0; i < pts.length - 1; i++) {
            if (flags[i] && flags[i + 1]) {
              cutCtx.beginPath();
              cutCtx.moveTo(pts[i].x, pts[i].y);
              cutCtx.lineTo(pts[i + 1].x, pts[i + 1].y);
              cutCtx.stroke();
            }
          }
          cutCtx.restore();

          // Start & End nodes
          cutCtx.fillStyle = '#fde047';
          cutCtx.beginPath();
          cutCtx.arc(pts[0].x, pts[0].y, 7, 0, Math.PI * 2);
          cutCtx.fill();

          cutCtx.fillStyle = '#34d399';
          cutCtx.beginPath();
          cutCtx.arc(pts[pts.length - 1].x, pts[pts.length - 1].y, 7, 0, Math.PI * 2);
          cutCtx.fill();
        }

        // Falling scraps
        for (let i = appState.cut.scraps.length - 1; i >= 0; i--) {
          const sc = appState.cut.scraps[i];
          sc.x += sc.vx;
          sc.y += sc.vy;
          sc.vy += 0.06;
          sc.rot += sc.vr;
          sc.alpha -= 0.022;
          if (sc.alpha <= 0) {
            appState.cut.scraps.splice(i, 1);
            continue;
          }
          cutCtx.save();
          cutCtx.translate(sc.x, sc.y);
          cutCtx.rotate(sc.rot);
          cutCtx.globalAlpha = Math.max(0, sc.alpha);
          cutCtx.fillStyle = sc.color;
          cutCtx.fillRect(-sc.w / 2, -sc.h / 2, sc.w, sc.h);
          cutCtx.restore();
        }
      }

      function cutAtPointer(clientX, clientY) {
        const rect = cutCanvas.getBoundingClientRect();
        const x = clientX - rect.left;
        const y = clientY - rect.top;
        appState.cut.pointerPos = { x, y };

        const sIdx = appState.cut.active;
        const pts = appState.cut.paths[sIdx];
        const flags = appState.cut.flags[sIdx];
        if (!pts || !pts.length) return;

        const radius = Math.max(26, Math.min(rect.width, rect.height) * 0.085);
        let didCut = false;
        const spec = currentDesignSpec();

        for (let i = 0; i < pts.length; i++) {
          if (!flags[i] && Math.hypot(pts[i].x - x, pts[i].y - y) <= radius) {
            flags[i] = true;
            didCut = true;
            if (Math.random() < 0.65) addCutScrap(pts[i].x, pts[i].y, spec.fabric.base);
          }
        }

        if (didCut) {
          playSnipSfx();
          const pct = Math.min(100, Math.round((flags.filter(Boolean).length / pts.length) * 100));
          appState.cut.pct[sIdx] = pct;

          if (pct >= 92 && !appState.cut.done[sIdx]) {
            for (let i = 0; i < flags.length; i++) flags[i] = true;
            appState.cut.pct[sIdx] = 100;
            appState.cut.done[sIdx] = true;

            const total = completedCutCount();
            playCompleteSfx(total === 3);

            if (total < 3) {
              const nextUndone = appState.cut.done.findIndex((d) => !d);
              if (nextUndone !== -1) {
                appState.cut.active = nextUndone;
                notify(`${CUT_SESSIONS_META[sIdx].title} selesai! Lanjut ke ${CUT_SESSIONS_META[nextUndone].title}.`);
              }
            } else {
              notify('Semua 3 sesi potong kain selesai! Patung 3D siap diputar.');
            }
          }
          renderCutUI();
        }
      }

      function completeActiveSessionAuto() {
        const sIdx = appState.cut.active;
        const pts = appState.cut.paths[sIdx] || [];
        const flags = appState.cut.flags[sIdx] || [];
        const spec = currentDesignSpec();

        for (let i = 0; i < flags.length; i++) {
          flags[i] = true;
          if (i % 4 === 0 && pts[i]) addCutScrap(pts[i].x, pts[i].y, spec.fabric.base);
        }
        appState.cut.pct[sIdx] = 100;
        appState.cut.done[sIdx] = true;

        const total = completedCutCount();
        playCompleteSfx(total === 3);

        if (total < 3) {
          const nextUndone = appState.cut.done.findIndex((d) => !d);
          if (nextUndone !== -1) appState.cut.active = nextUndone;
        }
        renderCutUI();
        notify('Pola sesi ini selesai dipotong!');
      }

      function resetActiveSession() {
        const sIdx = appState.cut.active;
        const len = (appState.cut.paths[sIdx] || []).length;
        appState.cut.done[sIdx] = false;
        appState.cut.pct[sIdx] = 0;
        appState.cut.flags[sIdx] = new Array(len).fill(false);
        renderCutUI();
      }

      function renderCutUI() {
        const sIdx = appState.cut.active;
        const meta = CUT_SESSIONS_META[sIdx];
        const pct = appState.cut.pct[sIdx] || 0;
        const totalDone = completedCutCount();

        document.getElementById('active-session-title').textContent = meta.title;
        document.getElementById('active-session-pct').textContent = `${pct}%`;
        document.getElementById('session-bar').style.width = `${pct}%`;
        document.getElementById('session-badge-label').textContent = `Sesi ${sIdx + 1} dari 3`;
        document.getElementById('nav-cut-count').textContent = `${totalDone}/3`;
        document.getElementById('stage2-badge').textContent = totalDone === 3 ? '✓' : '2';

        const cardsEl = document.getElementById('session-cards');
        cardsEl.innerHTML = '';
        CUT_SESSIONS_META.forEach((m, idx) => {
          const isDone = appState.cut.done[idx];
          const isAct = idx === sIdx;
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = `w-full text-left rounded-2xl p-3 border transition-all cursor-pointer flex items-center justify-between gap-2 ${
            isAct
              ? 'bg-rose-500/20 border-rose-400/60'
              : isDone
              ? 'bg-emerald-500/10 border-emerald-400/35'
              : 'bg-white/[0.03] border-white/10 hover:border-white/20'
          }`;
          btn.innerHTML = `
            <div>
              <div class="text-xs font-bold text-rose-50">${m.title}</div>
              <div class="text-[11px] text-rose-200/65 mt-0.5">${isDone ? 'Selesai (100%)' : `${appState.cut.pct[idx]}% terpotong`}</div>
            </div>
            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold ${
              isDone ? 'bg-emerald-500/25 text-emerald-200' : isAct ? 'bg-rose-500/30 text-rose-100' : 'bg-white/10 text-rose-200/60'
            }">${isDone ? 'Selesai' : isAct ? 'Aktif' : 'Siap'}</span>
          `;
          btn.addEventListener('click', () => {
            appState.cut.active = idx;
            renderCutUI();
          });
          cardsEl.appendChild(btn);
        });

        const nextBtn = document.getElementById('to-stage-3-btn');
        const nextLabel = document.getElementById('to-stage-3-label');
        if (totalDone === 3) {
          nextBtn.disabled = false;
          nextLabel.textContent = 'Lihat di Patung 3D →';
        } else {
          nextBtn.disabled = true;
          nextLabel.textContent = `Selesaikan ${totalDone}/3 Sesi ke Patung 3D`;
        }

        drawCutCanvas();
      }

      cutCanvas.addEventListener('pointerdown', (e) => {
        appState.cut.pointerDown = true;
        cutCanvas.setPointerCapture(e.pointerId);
        cutAtPointer(e.clientX, e.clientY);
      });

      cutCanvas.addEventListener('pointermove', (e) => {
        if (appState.cut.pointerDown) cutAtPointer(e.clientX, e.clientY);
      });

      cutCanvas.addEventListener('pointerup', (e) => {
        appState.cut.pointerDown = false;
        if (cutCanvas.hasPointerCapture(e.pointerId)) cutCanvas.releasePointerCapture(e.pointerId);
      });

      cutCanvas.addEventListener('pointercancel', () => {
        appState.cut.pointerDown = false;
      });

      setInterval(() => {
        if (appState.stage === 2 && appState.cut.scraps.length > 0) drawCutCanvas();
      }, 28);

      // =====================================================================
      // 8. STAGE 3: 3D STUDIO MANNEQUIN (46031.JPG) & DRESS FITTING
      // =====================================================================
      const canvas3D = document.getElementById('mannequin-3d-canvas');
      const noWebglBox = document.getElementById('no-webgl-box');
      const spinToggleBtn = document.getElementById('spin-toggle-btn');

      const threeCtx = {
        ready: false,
        renderer: null,
        scene: null,
        camera: null,
        rootGroup: null,
        dressGroup: null,
        autoSpin: true,
        yaw: 0.25,
        targetYaw: 0.25,
        pitch: 0.12,
        targetPitch: 0.12,
        dist: 4.9,
        targetDist: 4.9,
        dragging: false,
        lastX: 0,
        lastY: 0,
        raf: null
      };

      function makeMotifTexture(spec) {
        const c = document.createElement('canvas');
        c.width = 256;
        c.height = 256;
        const ctx = c.getContext('2d');

        const g = ctx.createLinearGradient(0, 0, 256, 256);
        g.addColorStop(0, spec.fabric.light);
        g.addColorStop(0.55, spec.fabric.base);
        g.addColorStop(1, spec.fabric.dark);
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, 256, 256);

        ctx.strokeStyle = spec.fabric.trim;
        ctx.fillStyle = spec.fabric.trim;
        ctx.globalAlpha = 0.45;

        if (spec.motif.id === 'floral') {
          for (let y = 32; y < 256; y += 64) {
            for (let x = 32; x < 256; x += 64) {
              ctx.beginPath();
              ctx.arc(x, y, 5, 0, Math.PI * 2);
              ctx.stroke();
              for (let k = 0; k < 4; k++) {
                const ang = (k * Math.PI) / 2;
                ctx.beginPath();
                ctx.arc(x + Math.cos(ang) * 8, y + Math.sin(ang) * 8, 3, 0, Math.PI * 2);
                ctx.fill();
              }
            }
          }
        } else if (spec.motif.id === 'stripes') {
          ctx.lineWidth = 3;
          for (let x = 16; x < 256; x += 32) {
            ctx.beginPath();
            ctx.moveTo(x, 0);
            ctx.lineTo(x, 256);
            ctx.stroke();
          }
        } else if (spec.motif.id === 'polkadot') {
          for (let y = 24; y < 256; y += 48) {
            for (let x = 24; x < 256; x += 48) {
              ctx.beginPath();
              ctx.arc(x, y, 4.5, 0, Math.PI * 2);
              ctx.fill();
            }
          }
        } else if (spec.motif.id === 'brokat') {
          ctx.lineWidth = 1.8;
          for (let y = 0; y < 256; y += 64) {
            for (let x = 0; x < 256; x += 64) {
              ctx.beginPath();
              ctx.moveTo(x + 32, y + 6);
              ctx.lineTo(x + 58, y + 32);
              ctx.lineTo(x + 32, y + 58);
              ctx.lineTo(x + 6, y + 32);
              ctx.closePath();
              ctx.stroke();
            }
          }
        }

        const tex = new THREE.CanvasTexture(c);
        tex.wrapS = THREE.RepeatWrapping;
        tex.wrapT = THREE.RepeatWrapping;
        tex.repeat.set(2, 2);
        return tex;
      }

      function buildStudioMannequin46031(group) {
        // Glossy white studio mannequin modeled after 46031.jpg
        const whiteGloss = new THREE.MeshStandardMaterial({
          color: 0xf8f9fb,
          roughness: 0.15,
          metalness: 0.08
        });

        const jointLineMat = new THREE.MeshBasicMaterial({
          color: 0x8d929c
        });

        const steelRodMat = new THREE.MeshStandardMaterial({
          color: 0x6b6f78,
          roughness: 0.3,
          metalness: 0.84
        });

        const basePlateMat = new THREE.MeshStandardMaterial({
          color: 0xaab0ba,
          roughness: 0.22,
          metalness: 0.88
        });

        // Rectangular metallic floor base & vertical metal rod (as in 46031.jpg)
        const basePlate = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.035, 0.56), basePlateMat);
        basePlate.position.set(0, -1.96, 0.02);
        group.add(basePlate);

        const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.023, 0.023, 2.26, 18), steelRodMat);
        pole.position.set(0, -0.83, -0.02);
        group.add(pole);

        // Sculpted smooth head
        const headGeo = new THREE.SphereGeometry(0.165, 28, 28);
        headGeo.scale(0.86, 1.18, 0.96);
        const head = new THREE.Mesh(headGeo, whiteGloss);
        head.position.set(0, 1.54, 0.02);
        group.add(head);

        const nose = new THREE.Mesh(new THREE.ConeGeometry(0.017, 0.052, 8), whiteGloss);
        nose.position.set(0, 1.51, 0.175);
        nose.rotation.x = Math.PI * 0.42;
        group.add(nose);

        // Neck
        const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.086, 0.104, 0.24, 24), whiteGloss);
        neck.position.set(0, 1.28, 0.01);
        group.add(neck);

        // Shoulders & upper torso
        const shoulders = new THREE.Mesh(new THREE.SphereGeometry(0.285, 32, 24), whiteGloss);
        shoulders.scale.set(1.18, 0.72, 0.68);
        shoulders.position.set(0, 1.03, 0.01);
        group.add(shoulders);

        // Bust curve
        [-1, 1].forEach((side) => {
          const bust = new THREE.Mesh(new THREE.SphereGeometry(0.114, 24, 24), whiteGloss);
          bust.scale.set(1.02, 0.96, 0.92);
          bust.position.set(side * 0.125, 0.93, 0.13);
          group.add(bust);
        });

        // Waist & hips
        const upperWaist = new THREE.Mesh(new THREE.CylinderGeometry(0.222, 0.174, 0.34, 28), whiteGloss);
        upperWaist.scale.set(1.06, 1, 0.76);
        upperWaist.position.set(0, 0.72, 0.01);
        group.add(upperWaist);

        const lowerWaist = new THREE.Mesh(new THREE.CylinderGeometry(0.174, 0.252, 0.28, 28), whiteGloss);
        lowerWaist.scale.set(1.12, 1, 0.84);
        lowerWaist.position.set(0, 0.45, 0.01);
        group.add(lowerWaist);

        const hips = new THREE.Mesh(new THREE.CylinderGeometry(0.252, 0.218, 0.32, 28), whiteGloss);
        hips.scale.set(1.14, 1, 0.88);
        hips.position.set(0, 0.16, 0.01);
        group.add(hips);

        const hipLine = new THREE.Mesh(new THREE.TorusGeometry(0.266, 0.0035, 8, 40), jointLineMat);
        hipLine.position.set(0, 0.31, 0.01);
        hipLine.rotation.x = Math.PI / 2;
        hipLine.scale.set(1.14, 0.88, 1);
        group.add(hipLine);

        // Arms & hands resting slightly away from torso
        [-1, 1].forEach((side) => {
          const shoulderCap = new THREE.Mesh(new THREE.SphereGeometry(0.072, 18, 18), whiteGloss);
          shoulderCap.position.set(side * 0.355, 1.04, 0.01);
          group.add(shoulderCap);

          const upperArm = new THREE.Mesh(new THREE.CylinderGeometry(0.064, 0.052, 0.46, 20), whiteGloss);
          upperArm.position.set(side * 0.405, 0.8, 0.01);
          upperArm.rotation.z = side * 0.14;
          group.add(upperArm);

          const foreArm = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.038, 0.44, 20), whiteGloss);
          foreArm.position.set(side * 0.455, 0.37, 0.02);
          foreArm.rotation.z = side * 0.08;
          group.add(foreArm);

          const hand = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.11, 0.072), whiteGloss);
          hand.position.set(side * 0.482, 0.11, 0.025);
          hand.rotation.z = side * 0.06;
          group.add(hand);
        });

        // Slender legs & feet
        [-1, 1].forEach((side) => {
          const thigh = new THREE.Mesh(new THREE.CylinderGeometry(0.118, 0.084, 0.82, 24), whiteGloss);
          thigh.position.set(side * 0.125, -0.36, 0.01);
          thigh.rotation.z = side * 0.025;
          group.add(thigh);

          const calf = new THREE.Mesh(new THREE.CylinderGeometry(0.082, 0.054, 0.84, 24), whiteGloss);
          calf.position.set(side * 0.142, -1.16, 0.01);
          calf.rotation.z = side * -0.015;
          group.add(calf);

          const foot = new THREE.Mesh(new THREE.BoxGeometry(0.072, 0.055, 0.21), whiteGloss);
          foot.position.set(side * 0.145, -1.91, 0.055);
          group.add(foot);
        });
      }

      function buildCustomDressOnMannequin() {
        if (!threeCtx.dressGroup) return;
        while (threeCtx.dressGroup.children.length > 0) {
          threeCtx.dressGroup.remove(threeCtx.dressGroup.children[0]);
        }

        const spec = currentDesignSpec();
        const tex = makeMotifTexture(spec);

        const clothMat = new THREE.MeshStandardMaterial({
          map: tex,
          roughness: spec.fabric.roughness,
          metalness: spec.fabric.metalness,
          side: THREE.DoubleSide
        });

        const trimMat = new THREE.MeshStandardMaterial({
          color: spec.fabric.trim,
          roughness: 0.25,
          metalness: 0.35
        });

        const isEmpire = spec.silhouette.id === 'empire';
        const waistY = isEmpire ? 0.68 : 0.46;

        // Bodice fitted over mannequin bust & waist
        const topY = spec.bodice.id === 'off-shoulder' ? 0.96 : spec.bodice.id === 'high-neck' ? 1.15 : 1.07;
        const bodiceH = Math.max(0.28, topY - waistY);
        const topR = spec.bodice.id === 'halter' ? 0.24 : 0.312;
        const botR = isEmpire ? 0.212 : 0.204;

        const bodiceGeo = new THREE.CylinderGeometry(topR, botR, bodiceH, 36, 6, true);
        bodiceGeo.scale(1.15, 1, 0.84);
        const bPos = bodiceGeo.attributes.position;
        for (let i = 0; i < bPos.count; i++) {
          const bx = bPos.getX(i);
          const by = bPos.getY(i);
          const bz = bPos.getZ(i);
          const hRatio = (by + bodiceH / 2) / bodiceH;
          if (bz > 0) {
            bPos.setZ(i, bz + Math.sin(hRatio * Math.PI) * 0.04);
            if (spec.bodice.id === 'v-neck' && hRatio > 0.55) {
              const centerPull = 1 - Math.min(1, Math.abs(bx) / 0.24);
              bPos.setY(i, by - centerPull * 0.085);
            }
          }
        }
        bodiceGeo.computeVertexNormals();

        const bodiceMesh = new THREE.Mesh(bodiceGeo, clothMat);
        bodiceMesh.position.set(0, waistY + bodiceH / 2, 0.01);
        threeCtx.dressGroup.add(bodiceMesh);

        if (spec.bodice.id === 'halter') {
          const halterBand = new THREE.Mesh(new THREE.TorusGeometry(0.135, 0.015, 10, 24, Math.PI), trimMat);
          halterBand.position.set(0, 1.18, 0.01);
          halterBand.rotation.x = Math.PI / 2;
          threeCtx.dressGroup.add(halterBand);
        }

        // Sleeves
        if (spec.sleeve.id !== 'sleeveless') {
          const longArm = spec.sleeve.id === 'long-fitted' || spec.sleeve.id === 'bell';
          const len = longArm ? 0.78 : 0.26;
          const rTop = spec.sleeve.id === 'puff' ? 0.115 : 0.082;
          const rBot = spec.sleeve.id === 'bell' ? 0.15 : spec.sleeve.id === 'puff' ? 0.092 : 0.068;

          [-1, 1].forEach((side) => {
            const sGeo = new THREE.CylinderGeometry(rTop, rBot, len, 22, 1, true);
            const sMesh = new THREE.Mesh(sGeo, clothMat);
            sMesh.position.set(side * (longArm ? 0.425 : 0.385), longArm ? 0.62 : 0.88, 0.01);
            sMesh.rotation.z = side * (longArm ? 0.12 : 0.26);
            threeCtx.dressGroup.add(sMesh);
          });
        }

        // Skirt
        let skirtBotR = 0.66;
        let skirtH = isEmpire ? 1.56 : 1.34;
        if (spec.skirt.id === 'midi-flare') skirtH = 0.96;

        if (spec.silhouette.id === 'ballgown') skirtBotR = 1.16;
        else if (spec.silhouette.id === 'mermaid') skirtBotR = 0.82;
        else if (spec.silhouette.id === 'sheath') skirtBotR = 0.34;

        const skirtGeo = new THREE.CylinderGeometry(0.214, skirtBotR, skirtH, 48, 10, true);
        skirtGeo.scale(1.15, 1, 0.94);

        const sPos = skirtGeo.attributes.position;
        for (let i = 0; i < sPos.count; i++) {
          const vx = sPos.getX(i);
          const vy = sPos.getY(i);
          const vz = sPos.getZ(i);
          const vNorm = (vy + skirtH / 2) / skirtH;
          const ang = Math.atan2(vz, vx);

          let rScale = 1.0;
          if (spec.silhouette.id === 'mermaid') {
            rScale = vNorm > 0.35 ? 0.86 + (1 - vNorm) * 0.2 : 0.86 + (0.35 - vNorm) * 0.62;
          } else if (spec.silhouette.id === 'ballgown') {
            rScale = 0.88 + Math.pow(1 - vNorm, 0.78) * 0.22;
          }

          if (spec.skirt.id === 'high-low' && vz > 0) {
            sPos.setY(i, vy + (1 - vNorm) * 0.22);
          }
          if (spec.skirt.id === 'tiered-ruffle') {
            rScale += Math.sin(vNorm * Math.PI * 6) * 0.04;
          } else if (spec.skirt.id === 'pleated') {
            rScale += Math.sin(ang * 20) * 0.02;
          }

          sPos.setX(i, vx * rScale);
          sPos.setZ(i, vz * rScale);
        }
        skirtGeo.computeVertexNormals();

        const skirtMesh = new THREE.Mesh(skirtGeo, clothMat);
        skirtMesh.position.set(0, waistY - skirtH / 2, 0.01);
        threeCtx.dressGroup.add(skirtMesh);

        // Accent at waist
        if (spec.accent.id !== 'none') {
          const waistAccent = new THREE.Mesh(new THREE.TorusGeometry(0.242, 0.02, 12, 36), trimMat);
          waistAccent.position.set(0, waistY, 0.01);
          waistAccent.rotation.x = Math.PI / 2;
          waistAccent.scale.set(1.15, 0.94, 1);
          threeCtx.dressGroup.add(waistAccent);
        }
      }

      function initOrRefresh3D() {
        if (typeof THREE === 'undefined') {
          noWebglBox.classList.remove('hidden');
          noWebglBox.classList.add('flex');
          return;
        }

        if (!threeCtx.ready) {
          try {
            const renderer = new THREE.WebGLRenderer({ canvas: canvas3D, antialias: true, alpha: true });
            renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));

            const scene = new THREE.Scene();
            const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 100);
            camera.position.set(0, 0.35, threeCtx.dist);

            scene.add(new THREE.AmbientLight(0xffe4e6, 0.78));

            const keyLight = new THREE.DirectionalLight(0xfff7ed, 1.15);
            keyLight.position.set(3.2, 4.5, 4.2);
            scene.add(keyLight);

            const rimLight = new THREE.DirectionalLight(0xfb7185, 0.72);
            rimLight.position.set(-3.4, 2.2, -3.0);
            scene.add(rimLight);

            const rootGroup = new THREE.Group();
            scene.add(rootGroup);

            buildStudioMannequin46031(rootGroup);

            const dressGroup = new THREE.Group();
            rootGroup.add(dressGroup);

            threeCtx.renderer = renderer;
            threeCtx.scene = scene;
            threeCtx.camera = camera;
            threeCtx.rootGroup = rootGroup;
            threeCtx.dressGroup = dressGroup;
            threeCtx.ready = true;

            bind3DControls();
            run3DLoop();
          } catch (e) {
            noWebglBox.classList.remove('hidden');
            noWebglBox.classList.add('flex');
            return;
          }
        }

        resize3DViewport();
        buildCustomDressOnMannequin();
      }

      function resize3DViewport() {
        if (!threeCtx.ready || !threeCtx.renderer || !threeCtx.camera) return;
        const rect = canvas3D.getBoundingClientRect();
        if (rect.width < 10 || rect.height < 10) return;
        threeCtx.camera.aspect = rect.width / rect.height;
        threeCtx.camera.updateProjectionMatrix();
        threeCtx.renderer.setSize(rect.width, rect.height, false);
      }

      function bind3DControls() {
        canvas3D.addEventListener('pointerdown', (e) => {
          threeCtx.dragging = true;
          threeCtx.lastX = e.clientX;
          threeCtx.lastY = e.clientY;
          canvas3D.setPointerCapture(e.pointerId);
        });

        canvas3D.addEventListener('pointermove', (e) => {
          if (!threeCtx.dragging) return;
          const dx = e.clientX - threeCtx.lastX;
          const dy = e.clientY - threeCtx.lastY;
          threeCtx.lastX = e.clientX;
          threeCtx.lastY = e.clientY;
          threeCtx.targetYaw += dx * 0.012;
          threeCtx.targetPitch = Math.max(-0.45, Math.min(0.65, threeCtx.targetPitch + dy * 0.008));
        });

        canvas3D.addEventListener('pointerup', (e) => {
          threeCtx.dragging = false;
          if (canvas3D.hasPointerCapture(e.pointerId)) canvas3D.releasePointerCapture(e.pointerId);
        });

        canvas3D.addEventListener('pointercancel', () => {
          threeCtx.dragging = false;
        });

        canvas3D.addEventListener(
          'wheel',
          (e) => {
            e.preventDefault();
            threeCtx.targetDist = Math.max(2.8, Math.min(7.5, threeCtx.targetDist + e.deltaY * 0.003));
          },
          { passive: false }
        );

        document.querySelectorAll('.cam-angle-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const v = btn.getAttribute('data-view-angle');
            if (v === 'front') threeCtx.targetYaw = 0;
            else if (v === 'left') threeCtx.targetYaw = -Math.PI / 2;
            else if (v === 'back') threeCtx.targetYaw = Math.PI;
            else if (v === 'right') threeCtx.targetYaw = Math.PI / 2;
            threeCtx.targetPitch = 0.12;
          });
        });

        spinToggleBtn.addEventListener('click', () => {
          threeCtx.autoSpin = !threeCtx.autoSpin;
          spinToggleBtn.textContent = `Putar Otomatis: ${threeCtx.autoSpin ? 'ON' : 'OFF'}`;
        });

        document.getElementById('reset-cam-btn').addEventListener('click', () => {
          threeCtx.targetYaw = 0.25;
          threeCtx.targetPitch = 0.12;
          threeCtx.targetDist = 4.9;
        });
      }

      function run3DLoop() {
        if (threeCtx.raf) cancelAnimationFrame(threeCtx.raf);
        const frame = () => {
          threeCtx.raf = requestAnimationFrame(frame);
          if (appState.stage !== 3 || !threeCtx.ready) return;

          if (threeCtx.autoSpin && !threeCtx.dragging) {
            threeCtx.targetYaw += 0.006;
          }

          threeCtx.yaw += (threeCtx.targetYaw - threeCtx.yaw) * 0.1;
          threeCtx.pitch += (threeCtx.targetPitch - threeCtx.pitch) * 0.1;
          threeCtx.dist += (threeCtx.targetDist - threeCtx.dist) * 0.12;

          if (threeCtx.rootGroup) threeCtx.rootGroup.rotation.y = threeCtx.yaw;
          if (threeCtx.camera) {
            threeCtx.camera.position.y = 0.35 + Math.sin(threeCtx.pitch) * 2.3;
            threeCtx.camera.position.z = threeCtx.dist;
            threeCtx.camera.lookAt(0, 0.25, 0);
          }

          threeCtx.renderer.render(threeCtx.scene, threeCtx.camera);
        };
        frame();
      }

      function renderShowcaseDetails() {
        const spec = currentDesignSpec();
        document.getElementById('final-dress-heading').textContent = `${spec.silhouette.label} • ${spec.fabric.label}`;
        const pairs = [
          ['Bentuk Dress', spec.silhouette.label],
          ['Bagian Atasan', spec.bodice.label],
          ['Lengan', spec.sleeve.label],
          ['Rok', spec.skirt.label],
          ['Motif Kain', spec.motif.label],
          ['Bahan & Warna', `${spec.fabric.label} (${spec.fabric.material})`],
          ['Aksen', spec.accent.label]
        ];
        document.getElementById('final-spec-rows').innerHTML = pairs
          .map(
            ([k, v]) => `
            <div class="flex items-center justify-between gap-2 py-1 border-b border-white/[0.06] last:border-b-0">
              <span class="text-rose-200/70">${k}</span>
              <span class="font-semibold text-rose-50 text-right">${v}</span>
            </div>
          `
          )
          .join('');
      }

      function resetEverythingFresh() {
        appState.cut = {
          active: 0,
          done: [false, false, false],
          pct: [0, 0, 0],
          paths: [[], [], []],
          flags: [[], [], []],
          pointerDown: false,
          pointerPos: null,
          scraps: []
        };
        randomizeAllOptions();
        goToStage(1);
        notify('Atelier direset untuk membuat dress baru.');
      }

      // =====================================================================
      // 9. EVENT LISTENERS & INIT
      // =====================================================================
      document.getElementById('nav-stage-1').addEventListener('click', () => goToStage(1));
      document.getElementById('nav-stage-2').addEventListener('click', () => goToStage(2));
      document.getElementById('nav-stage-3').addEventListener('click', () => goToStage(3));

      document.getElementById('to-stage-2-btn').addEventListener('click', () => goToStage(2));
      document.getElementById('back-to-stage-1-btn').addEventListener('click', () => goToStage(1));
      document.getElementById('to-stage-3-btn').addEventListener('click', () => goToStage(3));

      document.getElementById('toggle-panel-btn').addEventListener('click', () => toggleOptionsPanel());
      document.getElementById('hide-options-btn').addEventListener('click', () => toggleOptionsPanel(false));
      floatingShowOptionsBtn.addEventListener('click', () => toggleOptionsPanel(true));
      document.getElementById('random-dress-btn').addEventListener('click', randomizeAllOptions);

      document.getElementById('repeat-session-btn').addEventListener('click', resetActiveSession);
      document.getElementById('assist-cut-btn').addEventListener('click', completeActiveSessionAuto);

      document.getElementById('edit-design-btn').addEventListener('click', () => goToStage(1));
      document.getElementById('start-fresh-btn').addEventListener('click', resetEverythingFresh);
      document.getElementById('reset-all-btn').addEventListener('click', resetEverythingFresh);

      document.getElementById('toggle-sound-btn').addEventListener('click', () => {
        appState.soundOn = !appState.soundOn;
        document.getElementById('sound-label').textContent = `Suara: ${appState.soundOn ? 'ON' : 'OFF'}`;
        document.getElementById('sound-dot').className = `w-2 h-2 rounded-full ${appState.soundOn ? 'bg-emerald-400' : 'bg-rose-400/60'}`;
        if (appState.soundOn) getAudioContext();
      });

      window.addEventListener('resize', () => {
        if (appState.stage === 2) setupCutCanvas();
        else if (appState.stage === 3) resize3DViewport();
      });

      renderOptionGrids();
      render2DSketch();
      renderCutUI();
      goToStage(1);
    })();
  </script>
</body>
</html>
```
