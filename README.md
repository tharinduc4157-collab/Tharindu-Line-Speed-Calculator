# Tharindu-Line-Speed-!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Line Speed Calculator</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter & JetBrains Mono Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>
</head>
<body class="bg-slate-100 dark:bg-slate-950 text-slate-900 dark:text-slate-100 min-h-screen flex flex-col justify-between transition-colors duration-200 selection:bg-cyan-500/30">
  
  <!-- Top Navigation / Header -->
  <header class="border-b border-slate-200 dark:border-slate-800/80 bg-white/80 dark:bg-slate-900/80 backdrop-blur-md sticky top-0 z-20">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-4 flex items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center shadow-lg shadow-cyan-500/20 text-white shrink-0">
          <!-- Speedometer / Gauge Icon -->
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-bold tracking-tight text-slate-900 dark:text-white leading-tight">Line Speed Calculator</h1>
          <p class="text-xs text-slate-500 dark:text-slate-400 font-mono hidden sm:block">((Input ÷ D₁) ÷ D₂) × Factor × Scale</p>
        </div>
      </div>

      <!-- Theme Toggle & Reset Controls -->
      <div class="flex items-center gap-2">
        <button
          id="resetBtn"
          type="button"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-200/70 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition flex items-center gap-1.5 active:scale-95"
          title="Reset all fields to default values"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          <span>Reset (28.5)</span>
        </button>

        <button
          id="themeToggleBtn"
          type="button"
          aria-label="Toggle Light/Dark Theme"
          class="p-2.5 rounded-xl bg-slate-200/70 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 transition active:scale-95"
        >
          <!-- Sun Icon (shown in dark mode) -->
          <svg id="sunIcon" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <!-- Moon Icon (shown in light mode) -->
          <svg id="moonIcon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="max-w-5xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 flex-1 space-y-6">
    
    <!-- Mode Switcher & Precision Bar -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white dark:bg-slate-900 p-3 sm:p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
      <!-- Calculation Mode Toggle -->
      <div class="flex items-center gap-1 p-1 bg-slate-100 dark:bg-slate-950 rounded-xl border border-slate-200/70 dark:border-slate-800">
        <button
          id="modeForwardBtn"
          type="button"
          class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white dark:bg-slate-800 text-cyan-600 dark:text-cyan-400 shadow-sm"
        >
          Standard: Solve Line Speed
        </button>
        <button
          id="modeReverseBtn"
          type="button"
          class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200"
        >
          Reverse: Solve Input (x)
        </button>
      </div>

      <!-- Decimal Precision Selector -->
      <div class="flex items-center justify-between sm:justify-end gap-3 px-1">
        <span class="text-xs font-medium uppercase tracking-wider text-slate-500 dark:text-slate-400">Precision</span>
        <div class="inline-flex rounded-xl bg-slate-100 dark:bg-slate-950 p-1 border border-slate-200/70 dark:border-slate-800" role="group">
          <button type="button" data-precision="2" class="precision-btn px-3 py-1.5 rounded-lg text-xs font-mono font-semibold bg-cyan-600 text-white shadow-sm transition">2 dec</button>
          <button type="button" data-precision="3" class="precision-btn px-3 py-1.5 rounded-lg text-xs font-mono font-semibold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition">3 dec</button>
          <button type="button" data-precision="4" class="precision-btn px-3 py-1.5 rounded-lg text-xs font-mono font-semibold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition">4 dec</button>
        </div>
      </div>
    </div>

    <!-- Primary Output Readout Card -->
    <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-slate-900 via-slate-900 to-slate-800 dark:from-slate-900 dark:via-slate-900 dark:to-cyan-950/40 text-white p-6 sm:p-8 border border-slate-800 shadow-xl">
      <!-- Decorative subtle grid pattern -->
      <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#38bdf8 1px, transparent 1px); background-size: 20px 20px;"></div>

      <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div class="space-y-2">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-xs font-semibold tracking-wide uppercase">
            <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
            <span id="resultBadgeText">Calculated Line Speed</span>
          </div>

          <div class="flex items-baseline gap-3 flex-wrap">
            <div id="mainResultDisplay" class="text-4xl sm:text-6xl font-bold font-mono tracking-tight text-white">
              19.95
            </div>
            <span id="resultUnitLabel" class="text-sm sm:text-base font-mono text-slate-400">units/min</span>
          </div>

          <!-- Live Equation Preview String -->
          <p id="liveEquationBanner" class="text-xs sm:text-sm font-mono text-slate-300/90 pt-1 break-all">
            28.5 ÷ 0.4 ÷ 125 × 0.35 × 100 = 19.95
          </p>
        </div>

        <!-- Copy Action & Status -->
        <div class="flex flex-col sm:flex-row md:flex-col items-stretch sm:items-center md:items-end gap-3 shrink-0">
          <button
            id="copyResultBtn"
            type="button"
            class="px-5 py-3.5 rounded-2xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm shadow-lg shadow-cyan-500/25 transition flex items-center justify-center gap-2 active:scale-95"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3" />
            </svg>
            <span id="copyBtnLabel">Copy Result</span>
          </button>

          <button
            id="copyEquationBtn"
            type="button"
            class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-slate-200 font-medium text-xs transition flex items-center justify-center gap-1.5 active:scale-95"
          >
            <span>Copy Full Equation</span>
          </button>
        </div>
      </div>

      <!-- Error Alert Banner (Hidden unless invalid divisor / NaN) -->
      <div id="errorBanner" class="hidden relative z-10 mt-4 p-3 rounded-xl bg-rose-500/20 border border-rose-500/40 text-rose-200 text-xs sm:text-sm font-medium flex items-center gap-2">
        <svg class="w-4 h-4 shrink-0 text-rose-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
        </svg>
        <span id="errorMessageText">Divisors and multipliers cannot be zero.</span>
      </div>
    </section>

    <!-- Parameters Input Grid -->
    <section class="bg-white dark:bg-slate-900 rounded-3xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm space-y-5">
      <div class="flex items-center justify-between">
        <h2 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">Formula Parameters</h2>
        <span id="modeHelperHint" class="text-xs text-cyan-600 dark:text-cyan-400 font-medium">
          Editing Primary Input → Auto-calculates Line Speed
        </span>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
        
        <!-- 1. Primary Input OR Target Line Speed (Swaps cleanly in Reverse Mode) -->
        <div id="primaryFieldWrapper" class="p-4 rounded-2xl bg-cyan-50/70 dark:bg-cyan-950/25 border-2 border-cyan-500/60 transition-all">
          <div class="flex items-center justify-between mb-1.5">
            <label id="primaryFieldLabel" for="primaryInput" class="text-xs font-bold uppercase tracking-wide text-cyan-700 dark:text-cyan-300">
              1. Primary Value
            </label>
            <span class="text-[11px] font-mono px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-700 dark:text-cyan-300">Start</span>
          </div>
          <input
            id="primaryInput"
            type="number"
            step="any"
            value="28.5"
            class="w-full bg-white dark:bg-slate-950 border border-cyan-300 dark:border-cyan-800 rounded-xl px-3 py-2.5 text-lg font-mono font-bold text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-cyan-500"
          />
          <p id="primaryFieldSub" class="text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">Default: 28.5</p>
        </div>

        <!-- 2. First Divisor -->
        <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800 focus-within:border-cyan-500 transition-all">
          <div class="flex items-center justify-between mb-1.5">
            <label for="divisor1Input" class="text-xs font-bold uppercase tracking-wide text-slate-600 dark:text-slate-300">
              2. First Divisor
            </label>
            <span class="text-xs font-mono font-bold px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">÷ D₁</span>
          </div>
          <input
            id="divisor1Input"
            type="number"
            step="any"
            value="0.4"
            class="w-full bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-cyan-500"
          />
          <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">Default: 0.4</p>
        </div>

        <!-- 3. Second Divisor -->
        <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800 focus-within:border-cyan-500 transition-all">
          <div class="flex items-center justify-between mb-1.5">
            <label for="divisor2Input" class="text-xs font-bold uppercase tracking-wide text-slate-600 dark:text-slate-300">
              3. Second Divisor
            </label>
            <span class="text-xs font-mono font-bold px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">÷ D₂</span>
          </div>
          <input
            id="divisor2Input"
            type="number"
            step="any"
            value="125"
            class="w-full bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-cyan-500"
          />
          <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">Default: 125</p>
        </div>

        <!-- 4. Factor / Multiplier -->
        <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800 focus-within:border-cyan-500 transition-all">
          <div class="flex items-center justify-between mb-1.5">
            <label for="multiplierInput" class="text-xs font-bold uppercase tracking-wide text-slate-600 dark:text-slate-300">
              4. Multiplier
            </label>
            <span class="text-xs font-mono font-bold px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">× M</span>
          </div>
          <input
            id="multiplierInput"
            type="number"
            step="any"
            value="0.35"
            class="w-full bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-cyan-500"
          />
          <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">Default: 0.35</p>
        </div>

        <!-- 5. Percentage Scale (Lockable) -->
        <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800 focus-within:border-cyan-500 transition-all">
          <div class="flex items-center justify-between mb-1.5">
            <label for="scaleInput" class="text-xs font-bold uppercase tracking-wide text-slate-600 dark:text-slate-300">
              5. Scale (%)
            </label>
            <button
              id="toggleLockScaleBtn"
              type="button"
              class="text-[11px] font-mono px-2 py-0.5 rounded bg-amber-500/15 text-amber-600 dark:text-amber-400 hover:bg-amber-500/25 transition flex items-center gap-1"
              title="Lock or unlock percentage scale"
            >
              <span id="lockIconText">Locked</span>
            </button>
          </div>
          <input
            id="scaleInput"
            type="number"
            step="any"
            value="100"
            readonly
            class="w-full bg-slate-200/60 dark:bg-slate-800/60 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-500 dark:text-slate-400 cursor-not-allowed focus:outline-none"
          />
          <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">Default: × 100</p>
        </div>

      </div>
    </section>

    <!-- Step-by-Step Breakdown Card -->
    <section class="bg-white dark:bg-slate-900 rounded-3xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
        <div>
          <h2 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">Step-by-Step Evaluation</h2>
          <p class="text-xs text-slate-500 dark:text-slate-400">Sequential left-to-right operational pipeline</p>
        </div>
        <span class="text-xs font-mono px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 self-start sm:self-auto">
          Order of Operations: Left → Right
        </span>
      </div>

      <!-- Steps Grid -->
      <div id="stepsContainer" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 pt-1">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

  </main>

  <!-- Toast Notification (Replaces alert) -->
  <div
    id="toastNotification"
    class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 pointer-events-none transition-all duration-300 bg-slate-900 dark:bg-white text-white dark:text-slate-900 px-4 py-3 rounded-2xl shadow-2xl border border-slate-700 dark:border-slate-200 flex items-center gap-2.5 text-sm font-medium"
  >
    <svg class="w-4 h-4 text-emerald-400 dark:text-emerald-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
    </svg>
    <span id="toastMessage">Copied to clipboard!</span>
  </div>

  <!-- Footer -->
  <footer class="max-w-5xl w-full mx-auto px-4 sm:px-6 py-4 text-center text-xs text-slate-400 dark:text-slate-500">
    Precision Line Speed Utility &bull; Supports Forward &amp; Reverse Equation Solving
  </footer>

  <script>
    /**
     * Line Speed Calculator Application Logic
     * Formula: Line Speed = ((Input / Divisor1) / Divisor2) * Multiplier * Scale
     */
    (function () {
      // Default constants matching user specification
      const DEFAULTS = {
        input: 28.5,
        divisor1: 0.4,
        divisor2: 125,
        multiplier: 0.35,
        scale: 100,
        targetSpeed: 19.95,
      };

      // Application State
      const state = {
        mode: 'forward', // 'forward' (solve Line Speed) | 'reverse' (solve Input x)
        precision: 2,
        scaleLocked: true,
        lastCalculatedPrimary: DEFAULTS.targetSpeed,
        lastEquationString: '',
      };

      // DOM Elements
      const els = {
        primaryInput: document.getElementById('primaryInput'),
        divisor1Input: document.getElementById('divisor1Input'),
        divisor2Input: document.getElementById('divisor2Input'),
        multiplierInput: document.getElementById('multiplierInput'),
        scaleInput: document.getElementById('scaleInput'),
        toggleLockScaleBtn: document.getElementById('toggleLockScaleBtn'),
        lockIconText: document.getElementById('lockIconText'),

        modeForwardBtn: document.getElementById('modeForwardBtn'),
        modeReverseBtn: document.getElementById('modeReverseBtn'),
        primaryFieldLabel: document.getElementById('primaryFieldLabel'),
        primaryFieldSub: document.getElementById('primaryFieldSub'),
        modeHelperHint: document.getElementById('modeHelperHint'),

        resultBadgeText: document.getElementById('resultBadgeText'),
        mainResultDisplay: document.getElementById('mainResultDisplay'),
        resultUnitLabel: document.getElementById('resultUnitLabel'),
        liveEquationBanner: document.getElementById('liveEquationBanner'),
        stepsContainer: document.getElementById('stepsContainer'),

        errorBanner: document.getElementById('errorBanner'),
        errorMessageText: document.getElementById('errorMessageText'),

        copyResultBtn: document.getElementById('copyResultBtn'),
        copyBtnLabel: document.getElementById('copyBtnLabel'),
        copyEquationBtn: document.getElementById('copyEquationBtn'),
        resetBtn: document.getElementById('resetBtn'),
        themeToggleBtn: document.getElementById('themeToggleBtn'),

        precisionBtns: document.querySelectorAll('.precision-btn'),
        toastNotification: document.getElementById('toastNotification'),
        toastMessage: document.getElementById('toastMessage'),
      };

      let toastTimeout = null;

      /**
       * Show non-blocking toast notification
       */
      function showToast(msg) {
        els.toastMessage.textContent = msg;
        els.toastNotification.classList.remove('translate-y-20', 'opacity-0');
        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => {
          els.toastNotification.classList.add('translate-y-20', 'opacity-0');
        }, 2200);
      }

      /**
       * Format number cleanly: trims redundant trailing zeros up to precision,
       * or keeps exact precision when needed.
       */
      function formatDisplay(num, decimals = state.precision) {
        if (!Number.isFinite(num)) return '—';
        // Avoid "-0.00"
        const normalized = Math.abs(num) < 1e-12 ? 0 : num;
        return parseFloat(normalized.toFixed(decimals)).toString();
      }

      /**
       * Format number with high intermediate precision so step-by-step math stays transparent
       */
      function formatIntermediate(num) {
        if (!Number.isFinite(num)) return '—';
        const normalized = Math.abs(num) < 1e-12 ? 0 : num;
        return parseFloat(normalized.toFixed(6)).toString();
      }

      /**
       * Core calculation engine for both Forward and Reverse modes
       */
      function calculate() {
        const primaryVal = parseFloat(els.primaryInput.value);
        const d1 = parseFloat(els.divisor1Input.value);
        const d2 = parseFloat(els.divisor2Input.value);
        const mult = parseFloat(els.multiplierInput.value);
        const scale = parseFloat(els.scaleInput.value);

        // Validate inputs
        if ([primaryVal, d1, d2, mult, scale].some((v) => Number.isNaN(v))) {
          showError('Please enter valid numeric values in all fields.');
          return;
        }

        if (d1 === 0 || d2 === 0) {
          showError('Divisors (D₁ and D₂) cannot be zero.');
          return;
        }

        if (state.mode === 'reverse' && (mult === 0 || scale === 0)) {
          showError('Multiplier and Scale cannot be zero when solving in Reverse Mode.');
          return;
        }

        hideError();

        let inputX, lineSpeed;

        if (state.mode === 'forward') {
          inputX = primaryVal;
          lineSpeed = ((inputX / d1) / d2) * mult * scale;
          state.lastCalculatedPrimary = lineSpeed;

          els.mainResultDisplay.textContent = formatDisplay(lineSpeed);
          els.resultUnitLabel.textContent = 'line speed';
        } else {
          // Reverse solve: LineSpeed = ((x / d1) / d2) * mult * scale
          // Therefore: x = (LineSpeed / scale / mult) * d2 * d1
          lineSpeed = primaryVal;
          inputX = (((lineSpeed / scale) / mult) * d2) * d1;
          state.lastCalculatedPrimary = inputX;

          els.mainResultDisplay.textContent = formatDisplay(inputX);
          els.resultUnitLabel.textContent = 'input value (x)';
        }

        // Compute left-to-right intermediate steps for the forward equation
        const step1 = inputX / d1;
        const step2 = step1 / d2;
        const step3 = step2 * mult;
        const step4 = step3 * scale;

        const inputStr = state.mode === 'forward' ? formatIntermediate(inputX) : formatDisplay(inputX);
        const speedStr = state.mode === 'forward' ? formatDisplay(lineSpeed) : formatIntermediate(lineSpeed);

        const eqString = `${inputStr} ÷ ${d1} ÷ ${d2} × ${mult} × ${scale} = ${speedStr}`;
        state.lastEquationString = eqString;
        els.liveEquationBanner.textContent = eqString;

        renderSteps([
          {
            stepNum: 'Step 1',
            label: 'Divide by D₁',
            expr: `${inputStr} ÷ ${d1}`,
            val: formatIntermediate(step1),
          },
          {
            stepNum: 'Step 2',
            label: 'Divide by D₂',
            expr: `${formatIntermediate(step1)} ÷ ${d2}`,
            val: formatIntermediate(step2),
          },
          {
            stepNum: 'Step 3',
            label: 'Multiply by Factor',
            expr: `${formatIntermediate(step2)} × ${mult}`,
            val: formatIntermediate(step3),
          },
          {
            stepNum: 'Step 4',
            label: 'Apply Scale (%)',
            expr: `${formatIntermediate(step3)} × ${scale}`,
            val: formatDisplay(step4),
            highlight: true,
          },
        ]);
      }

      /**
       * Render the 4 intermediate step cards
       */
      function renderSteps(steps) {
        els.stepsContainer.innerHTML = steps
          .map(
            (s) => `
          <div class="p-4 rounded-2xl border ${
            s.highlight
              ? 'bg-cyan-50/60 dark:bg-cyan-950/25 border-cyan-300 dark:border-cyan-800/80'
              : 'bg-slate-50 dark:bg-slate-950/50 border-slate-200/80 dark:border-slate-800'
          } flex flex-col justify-between gap-2">
            <div class="flex items-center justify-between">
              <span class="text-[11px] font-bold uppercase tracking-wider ${
                s.highlight ? 'text-cyan-600 dark:text-cyan-400' : 'text-slate-400 dark:text-slate-500'
              }">${s.stepNum}</span>
              <span class="text-[11px] text-slate-500 dark:text-slate-400">${s.label}</span>
            </div>
            <div class="text-xs font-mono text-slate-600 dark:text-slate-300 truncate" title="${s.expr}">
              ${s.expr}
            </div>
            <div class="text-base sm:text-lg font-mono font-bold ${
              s.highlight ? 'text-cyan-700 dark:text-cyan-300' : 'text-slate-900 dark:text-white'
            }">
              = ${s.val}
            </div>
          </div>
        `
          )
          .join('');
      }

      function showError(msg) {
        els.errorMessageText.textContent = msg;
        els.errorBanner.classList.remove('hidden');
        els.mainResultDisplay.textContent = 'Error';
        els.stepsContainer.innerHTML = '';
      }

      function hideError() {
        els.errorBanner.classList.add('hidden');
      }

      /**
       * Switch between Forward (Input -> Line Speed) and Reverse (Target Line Speed -> Input x)
       */
      function setMode(newMode) {
        if (state.mode === newMode) return;
        const currentResult = state.lastCalculatedPrimary;
        state.mode = newMode;

        if (newMode === 'forward') {
          els.modeForwardBtn.className =
            'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white dark:bg-slate-800 text-cyan-600 dark:text-cyan-400 shadow-sm';
          els.modeReverseBtn.className =
            'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200';

          els.primaryFieldLabel.textContent = '1. Primary Value';
          els.primaryFieldSub.textContent = 'Default: 28.5';
          els.resultBadgeText.textContent = 'Calculated Line Speed';
          els.modeHelperHint.textContent = 'Editing Primary Input → Auto-calculates Line Speed';

          if (Number.isFinite(currentResult)) {
            els.primaryInput.value = formatDisplay(currentResult, 4);
          }
        } else {
          els.modeReverseBtn.className =
            'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white dark:bg-slate-800 text-cyan-600 dark:text-cyan-400 shadow-sm';
          els.modeForwardBtn.className =
            'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200';

          els.primaryFieldLabel.textContent = 'Target Line Speed';
          els.primaryFieldSub.textContent = 'Solves for Primary Input (x)';
          els.resultBadgeText.textContent = 'Required Input Value (x)';
          els.modeHelperHint.textContent = 'Editing Target Line Speed → Solves for Primary Input (x)';

          if (Number.isFinite(currentResult)) {
            els.primaryInput.value = formatDisplay(currentResult, 4);
          }
        }

        calculate();
      }

      /**
       * Toggle lock state of the Percentage Scale input
       */
      function toggleScaleLock() {
        state.scaleLocked = !state.scaleLocked;
        if (state.scaleLocked) {
          els.scaleInput.setAttribute('readonly', true);
          els.scaleInput.className =
            'w-full bg-slate-200/60 dark:bg-slate-800/60 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-500 dark:text-slate-400 cursor-not-allowed focus:outline-none';
          els.lockIconText.textContent = 'Locked';
        } else {
          els.scaleInput.removeAttribute('readonly');
          els.scaleInput.className =
            'w-full bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl px-3 py-2.5 text-lg font-mono font-semibold text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-cyan-500';
          els.lockIconText.textContent = 'Unlocked';
          els.scaleInput.focus();
        }
      }

      /**
       * Copy helper using execCommand fallback for seamless iframe compatibility
       */
      function copyTextToClipboard(text, label) {
        const tempInput = document.createElement('textarea');
        tempInput.value = text;
        tempInput.style.position = 'fixed';
        tempInput.style.opacity = '0';
        document.body.appendChild(tempInput);
        tempInput.select();
        try {
          document.execCommand('copy');
          showToast(label);
        } catch (err) {
          showToast('Unable to copy');
        }
        document.body.removeChild(tempInput);
      }

      /**
       * Reset all parameters to default values
       */
      function resetToDefaults() {
        state.mode = 'forward';
        els.modeForwardBtn.className =
          'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white dark:bg-slate-800 text-cyan-600 dark:text-cyan-400 shadow-sm';
        els.modeReverseBtn.className =
          'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200';

        els.primaryFieldLabel.textContent = '1. Primary Value';
        els.primaryFieldSub.textContent = 'Default: 28.5';
        els.resultBadgeText.textContent = 'Calculated Line Speed';
        els.modeHelperHint.textContent = 'Editing Primary Input → Auto-calculates Line Speed';

        els.primaryInput.value = DEFAULTS.input;
        els.divisor1Input.value = DEFAULTS.divisor1;
        els.divisor2Input.value = DEFAULTS.divisor2;
        els.multiplierInput.value = DEFAULTS.multiplier;
        els.scaleInput.value = DEFAULTS.scale;

        if (!state.scaleLocked) {
          toggleScaleLock();
        }

        calculate();
        showToast('Reset to default values (28.5)');
      }

      // Event Listeners
      [els.primaryInput, els.divisor1Input, els.divisor2Input, els.multiplierInput, els.scaleInput].forEach((input) => {
        input.addEventListener('input', calculate);
      });

      els.modeForwardBtn.addEventListener('click', () => setMode('forward'));
      els.modeReverseBtn.addEventListener('click', () => setMode('reverse'));
      els.toggleLockScaleBtn.addEventListener('click', toggleScaleLock);

      els.precisionBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          state.precision = parseInt(btn.dataset.precision, 10);
          els.precisionBtns.forEach((b) => {
            b.className =
              'precision-btn px-3 py-1.5 rounded-lg text-xs font-mono font-semibold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition';
          });
          btn.className =
            'precision-btn px-3 py-1.5 rounded-lg text-xs font-mono font-semibold bg-cyan-600 text-white shadow-sm transition';
          calculate();
        });
      });

      els.copyResultBtn.addEventListener('click', () => {
        const val = els.mainResultDisplay.textContent.trim();
        if (val && val !== 'Error' && val !== '—') {
          copyTextToClipboard(val, `Copied result: ${val}`);
        }
      });

      els.copyEquationBtn.addEventListener('click', () => {
        if (state.lastEquationString) {
          copyTextToClipboard(state.lastEquationString, 'Copied full equation!');
        }
      });

      els.resetBtn.addEventListener('click', resetToDefaults);

      els.themeToggleBtn.addEventListener('click', () => {
        document.documentElement.classList.toggle('dark');
      });

      // Initial render on load
      calculate();
    })();
  </script>
</body>
</html>
