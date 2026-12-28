<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quotex AI Signal Bot — Pro Dashboard</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        :root {
            --neon-cyan: #00f0ff;
            --neon-green: #00ff88;
            --neon-red: #ff2e55;
            --bg-dark: #06090e;
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: #e2e8f0;
            overflow-x: hidden;
        }
        .font-mono {
            font-family: 'JetBrains Mono', monospace;
        }
        /* Subtle animated neon grid background */
        .bg-grid {
            background-size: 40px 40px;
            background-image: 
                linear-gradient(to right, rgba(0, 240, 255, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(0, 240, 255, 0.04) 1px, transparent 1px);
        }
        /* Glassmorphism cards */
        .glass {
            background: rgba(13, 20, 31, 0.72);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(0, 240, 255, 0.14);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.45);
        }
        .glow-cyan {
            box-shadow: 0 0 25px rgba(0, 240, 255, 0.22);
        }
        .glow-green {
            box-shadow: 0 0 28px rgba(0, 255, 136, 0.35);
            border-color: rgba(0, 255, 136, 0.6);
        }
        .glow-red {
            box-shadow: 0 0 28px rgba(255, 46, 85, 0.35);
            border-color: rgba(255, 46, 85, 0.6);
        }
        /* Radial ambient glows */
        .ambient-blob {
            position: fixed;
            border-radius: 50%;
            filter: blur(110px);
            pointer-events: none;
            z-index: 0;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0f18;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(0, 240, 255, 0.25);
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(0, 240, 255, 0.45);
        }
        @keyframes pulse-ring {
            0% { transform: scale(0.95); opacity: 0.8; }
            50% { transform: scale(1.03); opacity: 1; }
            100% { transform: scale(0.95); opacity: 0.8; }
        }
        .animate-pulse-slow {
            animation: pulse-ring 2.4s infinite ease-in-out;
        }
    </style>
</head>
<body class="bg-grid min-h-screen relative selection:bg-cyan-500/30 selection:text-cyan-200">

    <!-- Ambient Background Glows -->
    <div class="ambient-blob w-96 h-96 bg-cyan-500/15 -top-24 -left-24"></div>
    <div class="ambient-blob w-96 h-96 bg-rose-600/10 bottom-0 -right-24"></div>
    <div class="ambient-blob w-72 h-72 bg-emerald-500/10 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"></div>

    <!-- Custom Toast / Message Box (Replaces alert) -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================== -->
    <!-- 1. OPTIONAL ACTIVATION / LOCK SCREEN       -->
    <!-- ========================================== -->
    <div id="lock-screen" class="fixed inset-0 z-40 flex items-center justify-center p-4 bg-[#05080d]/90 backdrop-blur-md transition-opacity duration-500">
        <div class="glass glow-cyan rounded-2xl w-full max-w-md p-6 sm:p-8 relative overflow-hidden">
            <!-- Top Accent Bar -->
            <div class="absolute top-0 left-0 right-0 h-1 bg-gradient-to-r from-transparent via-cyan-400 to-transparent"></div>

            <!-- Brand Logo -->
            <div class="flex flex-col items-center text-center mb-6">
                <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-cyan-500/20 to-blue-600/20 border border-cyan-400/40 flex items-center justify-center mb-3 shadow-lg shadow-cyan-500/20">
                    <i data-lucide="activity" class="w-8 h-8 text-cyan-400"></i>
                </div>
                <span class="text-[11px] font-bold tracking-[0.2em] text-cyan-400 uppercase bg-cyan-500/10 px-3 py-1 rounded-full border border-cyan-500/20 mb-2">
                    Official AI Signal Engine
                </span>
                <h1 class="text-2xl font-extrabold text-white tracking-tight">
                    QUOTEX <span class="text-cyan-400">AI BOT</span>
                </h1>
                <p class="text-xs text-slate-400 mt-1">
                    Access ke liye license key darj karein ya Demo use karein.
                </p>
            </div>

            <!-- Quick Steps -->
            <div class="space-y-2 mb-5 text-xs">
                <div class="flex items-center justify-between bg-slate-900/60 border border-slate-800 rounded-xl px-3.5 py-2.5">
                    <div class="flex items-center gap-2.5">
                        <span class="w-5 h-5 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center font-bold text-[10px]">1</span>
                        <span class="text-slate-300 font-medium">Select OTC Pair & Timeframe</span>
                    </div>
                    <span class="text-rose-400 font-semibold">5s - 5m</span>
                </div>
                <div class="flex items-center justify-between bg-slate-900/60 border border-slate-800 rounded-xl px-3.5 py-2.5">
                    <div class="flex items-center gap-2.5">
                        <span class="w-5 h-5 rounded-full bg-cyan-500/20 text-cyan-400 flex items-center justify-center font-bold text-[10px]">2</span>
                        <span class="text-slate-300 font-medium">Next Candle Signal Timing</span>
                    </div>
                    <span class="text-cyan-400 font-semibold">Auto Sync</span>
                </div>
            </div>

            <!-- License Key Input -->
            <div class="space-y-3">
                <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400">
                    Enter License Key
                </label>
                <div class="relative">
                    <i data-lucide="key-round" class="w-4 h-4 text-cyan-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                    <input
                        id="license-input"
                        type="text"
                        value="QTX-DEMO-2026-FREE"
                        placeholder="QTX-XXXX-XXXX-XXXX"
                        class="w-full bg-slate-950/80 border border-cyan-500/30 focus:border-cyan-400 rounded-xl py-3 pl-10 pr-4 text-sm font-mono text-white placeholder-slate-500 outline-none transition"
                    >
                </div>

                <!-- Unlock Button -->
                <button
                    id="unlock-btn"
                    class="w-full py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 font-bold text-sm tracking-wide flex items-center justify-center gap-2 shadow-lg shadow-cyan-500/25 transition active:scale-[0.98]"
                >
                    <i data-lucide="unlock" class="w-4 h-4"></i>
                    ACTIVATE BOT
                </button>

                <!-- Instant Demo / Free Access Button -->
                <button
                    id="demo-btn"
                    class="w-full py-2.5 rounded-xl bg-emerald-500/10 hover:bg-emerald-500/20 border border-emerald-500/30 text-emerald-400 font-semibold text-xs flex items-center justify-center gap-2 transition active:scale-[0.98]"
                >
                    <i data-lucide="zap" class="w-3.5 h-3.5"></i>
                    Demo / Free Access (Instant Unlock)
                </button>

                <!-- Telegram Link Button -->
                <a
                    href="https://t.me/telegram"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-400/30 text-sky-300 font-semibold text-xs flex items-center justify-center gap-2 transition"
                >
                    <i data-lucide="send" class="w-3.5 h-3.5"></i>
                    Contact on Telegram
                </a>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- 2. MAIN SIGNAL GENERATOR DASHBOARD         -->
    <!-- ========================================== -->
    <div id="dashboard" class="relative z-10 max-w-6xl mx-auto px-4 py-5 sm:py-7 flex flex-col min-h-screen opacity-0 pointer-events-none transition-opacity duration-500">

        <!-- Header Bar -->
        <header class="glass rounded-2xl px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-4 mb-6">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-400/40 flex items-center justify-center">
                    <i data-lucide="candlestick-chart" class="w-5 h-5 text-cyan-400"></i>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-extrabold text-white leading-tight flex items-center gap-2">
                        QUOTEX <span class="text-cyan-400">AI</span>
                        <span class="hidden sm:inline-block text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 uppercase tracking-wider">
                            Demo Active
                        </span>
                    </h1>
                    <p class="text-[11px] text-slate-400">Next-Candle Signal Simulator</p>
                </div>
            </div>

            <!-- Live Clock & Controls -->
            <div class="flex items-center gap-2 sm:gap-3 flex-wrap">
                <!-- Synchronized Clock -->
                <div class="bg-slate-950/70 border border-slate-800 rounded-xl px-3 py-1.5 flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span id="live-clock" class="font-mono text-xs sm:text-sm font-bold text-white">--:--:--</span>
                </div>

                <!-- Voice Alert Toggle -->
                <button
                    id="voice-toggle"
                    title="Toggle Voice Alert (English/Urdu)"
                    class="bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-400/30 text-cyan-300 rounded-xl px-3 py-1.5 text-xs font-semibold flex items-center gap-1.5 transition"
                >
                    <i data-lucide="volume-2" class="w-3.5 h-3.5" id="voice-icon"></i>
                    <span id="voice-label" class="hidden sm:inline">Voice: ON</span>
                </button>

                <!-- Lock Button -->
                <button
                    id="lock-btn"
                    title="Lock Dashboard"
                    class="bg-slate-800/70 hover:bg-slate-700 border border-slate-700 text-slate-300 rounded-xl p-2 transition"
                >
                    <i data-lucide="lock" class="w-4 h-4"></i>
                </button>
            </div>
        </header>

        <!-- Main Grid Layout -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 flex-1">

            <!-- LEFT COLUMN: Controls & Signal Output (7 cols on lg) -->
            <div class="lg:col-span-7 flex flex-col gap-5">

                <!-- Configuration Card -->
                <div class="glass rounded-2xl p-5 space-y-5">
                    <div class="flex items-center justify-between">
                        <h2 class="text-sm font-bold uppercase tracking-wider text-slate-300 flex items-center gap-2">
                            <i data-lucide="sliders-horizontal" class="w-4 h-4 text-cyan-400"></i>
                            Signal Settings
                        </h2>
                        <span class="text-[11px] text-cyan-400 font-mono bg-cyan-500/10 px-2.5 py-0.5 rounded-full border border-cyan-500/20">
                            OTC & Live Market
                        </span>
                    </div>

                    <!-- Pair Selector & Trade Time -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 mb-1.5">Asset / Currency Pair</label>
                            <select
                                id="pair-select"
                                class="w-full bg-slate-950/80 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2.5 text-sm font-semibold text-white outline-none transition"
                            >
                                <option value="EUR/USD (OTC)">EUR/USD (OTC)</option>
                                <option value="GBP/USD (OTC)">GBP/USD (OTC)</option>
                                <option value="USD/JPY (OTC)">USD/JPY (OTC)</option>
                                <option value="USD/BRL (OTC)">USD/BRL (OTC)</option>
                                <option value="AUD/CAD (OTC)">AUD/CAD (OTC)</option>
                                <option value="EUR/GBP (OTC)">EUR/GBP (OTC)</option>
                                <option value="Crypto IDX">Crypto IDX</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 mb-1.5">Trade Time / Expiry</label>
                            <select
                                id="trade-time-select"
                                class="w-full bg-slate-950/80 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2.5 text-sm font-semibold text-white outline-none transition"
                            >
                                <option value="Next Candle">Next Candle (Auto)</option>
                                <option value="5s">5 Seconds</option>
                                <option value="10s">10 Seconds</option>
                                <option value="15s">15 Seconds</option>
                                <option value="30s">30 Seconds</option>
                                <option value="1m">1 Minute</option>
                                <option value="5m">5 Minutes</option>
                            </select>
                        </div>
                    </div>

                    <!-- Timeframe Selector Buttons -->
                    <div>
                        <div class="flex items-center justify-between mb-1.5">
                            <label class="text-xs font-semibold text-slate-400">Candle Timeframe</label>
                            <span class="text-[11px] text-slate-400 font-mono">
                                Next candle in: <span id="candle-countdown" class="text-cyan-400 font-bold">--s</span>
                            </span>
                        </div>
                        <div id="timeframe-buttons" class="grid grid-cols-4 sm:grid-cols-7 gap-2">
                            <button data-tf="5" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-cyan-500/20 border-cyan-400 text-cyan-300 shadow-sm shadow-cyan-500/20">5s</button>
                            <button data-tf="10" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">10s</button>
                            <button data-tf="15" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">15s</button>
                            <button data-tf="30" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">30s</button>
                            <button data-tf="60" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">1m</button>
                            <button data-tf="120" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">2m</button>
                            <button data-tf="300" class="tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500">5m</button>
                        </div>
                    </div>

                    <!-- Generate Signal Button -->
                    <button
                        id="generate-btn"
                        class="w-full py-3.5 rounded-xl bg-gradient-to-r from-cyan-500 via-sky-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 font-extrabold text-sm tracking-wide flex items-center justify-center gap-2 shadow-lg shadow-cyan-500/25 transition active:scale-[0.99] disabled:opacity-60"
                    >
                        <i data-lucide="radar" class="w-4 h-4"></i>
                        GENERATE NEXT CANDLE SIGNAL
                    </button>
                </div>

                <!-- Live Signal Output Card -->
                <div id="signal-card" class="glass rounded-2xl p-5 sm:p-6 min-h-[210px] flex flex-col items-center justify-center text-center transition-all duration-300 relative overflow-hidden">
                    <!-- Idle State -->
                    <div id="signal-idle" class="space-y-2">
                        <div class="w-12 h-12 rounded-full bg-slate-800/80 border border-slate-700 flex items-center justify-center mx-auto text-slate-400">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                        <p class="text-sm font-semibold text-slate-300">Ready to Analyze</p>
                        <p class="text-xs text-slate-500 max-w-xs">
                            Select your Quotex pair, timeframe (5s, 10s, etc.), and trade time, then click Generate.
                        </p>
                    </div>

                    <!-- Scanning State -->
                    <div id="signal-scanning" class="hidden w-full max-w-sm space-y-3">
                        <div class="flex items-center justify-center gap-2 text-cyan-400 font-bold text-sm">
                            <i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i>
                            <span id="scan-status-text">Scanning RSI & EMA Momentum...</span>
                        </div>
                        <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden border border-slate-800">
                            <div id="scan-progress" class="h-full bg-gradient-to-r from-cyan-400 to-emerald-400 w-0 transition-all duration-200"></div>
                        </div>
                        <div class="flex justify-between text-[10px] font-mono text-slate-400">
                            <span>RSI(14)</span>
                            <span>EMA(9/21)</span>
                            <span>MACD</span>
                            <span>Candle Vol</span>
                        </div>
                    </div>

                    <!-- Result State -->
                    <div id="signal-result" class="hidden w-full space-y-4">
                        <div class="flex flex-wrap items-center justify-center gap-2 text-xs">
                            <span id="res-pair" class="font-bold text-white bg-slate-800/90 px-3 py-1 rounded-full border border-slate-700">EUR/USD (OTC)</span>
                            <span id="res-tf" class="font-mono font-bold text-cyan-400 bg-cyan-500/10 px-3 py-1 rounded-full border border-cyan-500/20">5s TF</span>
                            <span id="res-expiry" class="font-mono text-slate-300 bg-slate-800/60 px-3 py-1 rounded-full">Expiry: Next Candle</span>
                        </div>

                        <div id="res-direction-badge" class="inline-flex items-center gap-3 px-7 py-3 rounded-2xl border font-extrabold text-2xl sm:text-3xl tracking-wider animate-pulse-slow">
                            <i id="res-arrow" data-lucide="trending-up" class="w-8 h-8"></i>
                            <span id="res-direction-text">CALL (UP)</span>
                        </div>

                        <div class="grid grid-cols-3 gap-2 sm:gap-3 pt-2 border-t border-slate-800/80 text-center">
                            <div class="bg-slate-950/50 rounded-xl p-2.5 border border-slate-800/70">
                                <p class="text-[10px] uppercase text-slate-400 font-semibold">Entry Time</p>
                                <p id="res-entry-time" class="font-mono text-sm sm:text-base font-bold text-white mt-0.5">--:--:--</p>
                            </div>
                            <div class="bg-slate-950/50 rounded-xl p-2.5 border border-slate-800/70">
                                <p class="text-[10px] uppercase text-slate-400 font-semibold">Confidence</p>
                                <p id="res-confidence" class="font-mono text-sm sm:text-base font-bold text-emerald-400 mt-0.5">88%</p>
                            </div>
                            <div class="bg-slate-950/50 rounded-xl p-2.5 border border-slate-800/70">
                                <p class="text-[10px] uppercase text-slate-400 font-semibold">Opens In</p>
                                <p id="res-opens-in" class="font-mono text-sm sm:text-base font-bold text-cyan-400 mt-0.5">0s</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- RIGHT COLUMN: Mini Live Candlestick Chart & History (5 cols on lg) -->
            <div class="lg:col-span-5 flex flex-col gap-5">

                <!-- Mini Live Candlestick Chart -->
                <div class="glass rounded-2xl p-4 sm:p-5 flex flex-col">
                    <div class="flex items-center justify-between mb-3">
                        <div class="flex items-center gap-2">
                            <i data-lucide="bar-chart-3" class="w-4 h-4 text-cyan-400"></i>
                            <h2 class="text-sm font-bold text-slate-200">Live Simulated Chart</h2>
                        </div>
                        <span id="chart-pair-label" class="text-[11px] font-mono text-slate-400">EUR/USD (OTC)</span>
                    </div>
                    <div class="w-full h-48 sm:h-52 bg-slate-950/80 border border-slate-800/80 rounded-xl overflow-hidden relative">
                        <canvas id="candle-chart" class="w-full h-full block"></canvas>
                        <div id="chart-pred-badge" class="hidden absolute top-2 right-2 text-[10px] font-bold px-2 py-0.5 rounded-full border">
                            NEXT: CALL
                        </div>
                    </div>
                </div>

                <!-- Signal History Log -->
                <div class="glass rounded-2xl p-4 sm:p-5 flex-1 flex flex-col min-h-[260px]">
                    <div class="flex items-center justify-between mb-3">
                        <h2 class="text-sm font-bold text-slate-200 flex items-center gap-2">
                            <i data-lucide="history" class="w-4 h-4 text-cyan-400"></i>
                            Signal History Log
                        </h2>
                        <button id="clear-history-btn" class="text-[11px] text-slate-400 hover:text-rose-400 transition">
                            Clear All
                        </button>
                    </div>
                    <div class="overflow-y-auto max-h-64 pr-1 space-y-2" id="history-list">
                        <p id="history-empty" class="text-xs text-slate-500 text-center py-8">
                            No signals generated yet.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 4. Clear Disclaimer Footer -->
        <footer class="mt-6 glass rounded-xl px-4 py-3 text-center">
            <p class="text-[11px] text-slate-400 leading-relaxed">
                <strong class="text-amber-400">Disclaimer:</strong>
                Educational & Simulated Signal Interface only. Not connected to live Quotex APIs and not financial advice. Trading involves risk.
            </p>
        </footer>
    </div>

    <script>
        // Initialize Lucide icons
        lucide.createIcons();

        // State
        let selectedTfSeconds = 5;
        let voiceEnabled = true;
        let lastPrediction = null; // 'CALL' or 'PUT'
        let historyData = [];
        let candles = [];
        let chartCanvas = document.getElementById('candle-chart');
        let ctx = chartCanvas.getContext('2d');

        // Toast notification (No alert())
        function showToast(msg, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = {
                info: 'border-cyan-500/40 bg-slate-900/95 text-cyan-300',
                success: 'border-emerald-500/40 bg-slate-900/95 text-emerald-300',
                error: 'border-rose-500/40 bg-slate-900/95 text-rose-300'
            };
            toast.className = `pointer-events-auto border rounded-xl px-4 py-2.5 text-xs font-semibold shadow-lg backdrop-blur-md transition-all duration-300 ${colors[type] || colors.info}`;
            toast.textContent = msg;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(20px)';
                setTimeout(() => toast.remove(), 300);
            }, 2800);
        }

        // Unlock / Lock Screen Logic
        const lockScreen = document.getElementById('lock-screen');
        const dashboard = document.getElementById('dashboard');

        function unlockDashboard(modeText) {
            lockScreen.classList.add('opacity-0', 'pointer-events-none');
            dashboard.classList.remove('opacity-0', 'pointer-events-none');
            showToast(modeText, 'success');
            resizeCanvas();
            drawChart();
        }

        document.getElementById('unlock-btn').addEventListener('click', () => {
            const key = document.getElementById('license-input').value.trim();
            if (!key) {
                showToast('Please enter a license key or click Demo Access.', 'error');
                return;
            }
            unlockDashboard('Bot Activated! Welcome to Quotex AI.');
        });

        document.getElementById('demo-btn').addEventListener('click', () => {
            unlockDashboard('Demo / Free Access Unlocked!');
        });

        document.getElementById('lock-btn').addEventListener('click', () => {
            lockScreen.classList.remove('opacity-0', 'pointer-events-none');
            dashboard.classList.add('opacity-0', 'pointer-events-none');
        });

        // Voice Alert Toggle (Web Speech API)
        const voiceToggle = document.getElementById('voice-toggle');
        const voiceLabel = document.getElementById('voice-label');
        const voiceIcon = document.getElementById('voice-icon');

        voiceToggle.addEventListener('click', () => {
            voiceEnabled = !voiceEnabled;
            voiceLabel.textContent = voiceEnabled ? 'Voice: ON' : 'Voice: OFF';
            voiceIcon.setAttribute('data-lucide', voiceEnabled ? 'volume-2' : 'volume-x');
            lucide.createIcons();
            showToast(voiceEnabled ? 'Voice Alerts Enabled' : 'Voice Alerts Muted', 'info');
        });

        function speakSignal(pair, direction, tfLabel) {
            if (!voiceEnabled || !('speechSynthesis' in window)) return;
            try {
                window.speechSynthesis.cancel();
                const dirWord = direction === 'CALL' ? 'Call, up signal' : 'Put, down signal';
                const cleanPair = pair.replace('(OTC)', 'OTC');
                const utter = new SpeechSynthesisUtterance(
                    `Next candle ${tfLabel}. ${cleanPair}. ${dirWord}.`
                );
                utter.rate = 1.0;
                utter.pitch = 1.0;
                window.speechSynthesis.speak(utter);
            } catch (e) {
                // Fail silently if speech synthesis is blocked
            }
        }

        // Timeframe Buttons
        document.querySelectorAll('.tf-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.tf-btn').forEach(b => {
                    b.className = 'tf-btn py-2 rounded-xl text-xs font-bold border transition bg-slate-900/70 border-slate-700 text-slate-300 hover:border-slate-500';
                });
                btn.className = 'tf-btn py-2 rounded-xl text-xs font-bold border transition bg-cyan-500/20 border-cyan-400 text-cyan-300 shadow-sm shadow-cyan-500/20';
                selectedTfSeconds = parseInt(btn.dataset.tf, 10);
                updateClockAndCountdown();
            });
        });

        // Pair Change updates chart label
        document.getElementById('pair-select').addEventListener('change', (e) => {
            document.getElementById('chart-pair-label').textContent = e.target.value;
            initCandles();
            lastPrediction = null;
            document.getElementById('chart-pred-badge').classList.add('hidden');
            drawChart();
        });

        // Clock & Next Candle Countdown
        function formatTime(date) {
            return date.toTimeString().split(' ')[0];
        }

        function getSecondsToNextCandle(tfSec) {
            const nowSec = Math.floor(Date.now() / 1000);
            const rem = nowSec % tfSec;
            return tfSec - rem;
        }

        function updateClockAndCountdown() {
            const now = new Date();
            document.getElementById('live-clock').textContent = formatTime(now);
            const left = getSecondsToNextCandle(selectedTfSeconds);
            document.getElementById('candle-countdown').textContent = `${left}s`;
            const opensInEl = document.getElementById('res-opens-in');
            if (opensInEl && !document.getElementById('signal-result').classList.contains('hidden')) {
                opensInEl.textContent = `${left}s`;
            }
        }
        setInterval(updateClockAndCountdown, 500);
        updateClockAndCountdown();

        // Simulated Candlestick Chart
        function initCandles() {
            candles = [];
            let price = 1.0850;
            for (let i = 0; i < 24; i++) {
                const open = price;
                const change = (Math.random() - 0.49) * 0.0040;
                const close = open + change;
                const high = Math.max(open, close) + Math.random() * 0.0018;
                const low = Math.min(open, close) - Math.random() * 0.0018;
                candles.push({ open, high, low, close });
                price = close;
            }
        }

        function resizeCanvas() {
            const rect = chartCanvas.parentElement.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            chartCanvas.width = rect.width * dpr;
            chartCanvas.height = rect.height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        window.addEventListener('resize', () => {
            resizeCanvas();
            drawChart();
        });

        function drawChart() {
            const w = chartCanvas.parentElement.clientWidth;
            const h = chartCanvas.parentElement.clientHeight;
            if (w === 0 || h === 0) return;

            ctx.clearRect(0, 0, w, h);

            // Grid lines
            ctx.strokeStyle = 'rgba(0, 240, 255, 0.06)';
            ctx.lineWidth = 1;
            for (let y = 20; y < h; y += 36) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(w, y);
                ctx.stroke();
            }

            if (candles.length === 0) return;
            const prices = candles.flatMap(c => [c.high, c.low]);
            const minP = Math.min(...prices);
            const maxP = Math.max(...prices);
            const range = (maxP - minP) || 0.001;
            const padY = 18;
            const toY = (p) => h - padY - ((p - minP) / range) * (h - padY * 2);

            const totalSlots = candles.length + (lastPrediction ? 2 : 1);
            const stepX = (w - 24) / totalSlots;
            const bodyW = Math.max(4, stepX * 0.58);

            candles.forEach((c, idx) => {
                const cx = 14 + idx * stepX + stepX / 2;
                const isUp = c.close >= c.open;
                const color = isUp ? '#00ff88' : '#ff2e55';

                // Wick
                ctx.strokeStyle = color;
                ctx.lineWidth = 1.4;
                ctx.beginPath();
                ctx.moveTo(cx, toY(c.high));
                ctx.lineTo(cx, toY(c.low));
                ctx.stroke();

                // Body
                const yOpen = toY(c.open);
                const yClose = toY(c.close);
                const bodyH = Math.max(2, Math.abs(yClose - yOpen));
                ctx.fillStyle = color;
                ctx.fillRect(cx - bodyW / 2, Math.min(yOpen, yClose), bodyW, bodyH);
            });

            // Predicted Next Candle Ghost
            if (lastPrediction) {
                const last = candles[candles.length - 1];
                const cx = 14 + candles.length * stepX + stepX / 2;
                const yStart = toY(last.close);
                const isCall = lastPrediction === 'CALL';
                const pColor = isCall ? '#00ff88' : '#ff2e55';
                const ghostH = 26;
                const yTop = isCall ? Math.max(padY, yStart - ghostH) : yStart;

                ctx.save();
                ctx.setLineDash([4, 3]);
                ctx.strokeStyle = pColor;
                ctx.fillStyle = isCall ? 'rgba(0, 255, 136, 0.22)' : 'rgba(255, 46, 85, 0.22)';
                ctx.lineWidth = 1.8;
                ctx.fillRect(cx - bodyW / 2, yTop, bodyW, ghostH);
                ctx.strokeRect(cx - bodyW / 2, yTop, bodyW, ghostH);
                ctx.restore();
            }
        }

        // Subtle live candle tick animation
        setInterval(() => {
            if (candles.length === 0) return;
            const last = candles[candles.length - 1];
            const delta = (Math.random() - 0.5) * 0.0009;
            last.close += delta;
            if (last.close > last.high) last.high = last.close;
            if (last.close < last.low) last.low = last.close;
            drawChart();
        }, 1200);

        // Generate Signal Logic
        const generateBtn = document.getElementById('generate-btn');
        const signalCard = document.getElementById('signal-card');
        const signalIdle = document.getElementById('signal-idle');
        const signalScanning = document.getElementById('signal-scanning');
        const signalResult = document.getElementById('signal-result');
        const scanProgress = document.getElementById('scan-progress');
        const scanText = document.getElementById('scan-status-text');

        generateBtn.addEventListener('click', () => {
            const pair = document.getElementById('pair-select').value;
            const expiry = document.getElementById('trade-time-select').value;
            const tfLabel = selectedTfSeconds >= 60 ? `${selectedTfSeconds / 60}m` : `${selectedTfSeconds}s`;

            // UI to scanning state
            generateBtn.disabled = true;
            signalCard.classList.remove('glow-green', 'glow-red');
            signalIdle.classList.add('hidden');
            signalResult.classList.add('hidden');
            signalScanning.classList.remove('hidden');
            scanProgress.style.width = '10%';
            scanText.textContent = 'Analyzing RSI(14) & EMA(9/21)...';

            setTimeout(() => {
                scanProgress.style.width = '50%';
                scanText.textContent = 'Checking MACD & Candle Momentum...';
            }, 600);

            setTimeout(() => {
                scanProgress.style.width = '90%';
                scanText.textContent = 'Finalizing Next-Candle Entry...';
            }, 1200);

            setTimeout(() => {
                // Output simulated signal
                const isCall = Math.random() > 0.5;
                const direction = isCall ? 'CALL' : 'PUT';
                const confidence = Math.floor(78 + Math.random() * 17); // 78% - 94%
                const secToNext = getSecondsToNextCandle(selectedTfSeconds);
                const entryDate = new Date(Date.now() + secToNext * 1000);
                const entryTimeStr = formatTime(entryDate);

                // Update card UI
                document.getElementById('res-pair').textContent = pair;
                document.getElementById('res-tf').textContent = `${tfLabel} TF`;
                document.getElementById('res-expiry').textContent = `Expiry: ${expiry}`;
                document.getElementById('res-entry-time').textContent = entryTimeStr;
                document.getElementById('res-confidence').textContent = `${confidence}%`;
                document.getElementById('res-opens-in').textContent = `${secToNext}s`;

                const badge = document.getElementById('res-direction-badge');
                const dirText = document.getElementById('res-direction-text');
                const arrow = document.getElementById('res-arrow');

                if (isCall) {
                    badge.className = 'inline-flex items-center gap-3 px-7 py-3 rounded-2xl border border-emerald-400/60 bg-emerald-500/15 text-emerald-400 font-extrabold text-2xl sm:text-3xl tracking-wider glow-green animate-pulse-slow';
                    dirText.textContent = 'CALL (UP)';
                    arrow.setAttribute('data-lucide', 'trending-up');
                    signalCard.classList.add('glow-green');
                } else {
                    badge.className = 'inline-flex items-center gap-3 px-7 py-3 rounded-2xl border border-rose-400/60 bg-rose-500/15 text-rose-400 font-extrabold text-2xl sm:text-3xl tracking-wider glow-red animate-pulse-slow';
                    dirText.textContent = 'PUT (DOWN)';
                    arrow.setAttribute('data-lucide', 'trending-down');
                    signalCard.classList.add('glow-red');
                }
                lucide.createIcons();

                // Show prediction on chart
                lastPrediction = direction;
                const predBadge = document.getElementById('chart-pred-badge');
                predBadge.classList.remove('hidden');
                predBadge.textContent = `NEXT: ${direction}`;
                predBadge.className = `absolute top-2 right-2 text-[10px] font-bold px-2 py-0.5 rounded-full border ${
                    isCall ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40' : 'bg-rose-500/20 text-rose-300 border-rose-500/40'
                }`;
                drawChart();

                // Swap UI states
                signalScanning.classList.add('hidden');
                signalResult.classList.remove('hidden');
                generateBtn.disabled = false;

                // Voice Alert
                speakSignal(pair, direction, tfLabel);

                // Push to history
                addHistoryItem({
                    id: Date.now(),
                    pair,
                    tf: tfLabel,
                    entryTime: entryTimeStr,
                    direction,
                    confidence,
                    status: null
                });
            }, 1750);
        });

        // History Log Rendering
        function addHistoryItem(item) {
            historyData.unshift(item);
            if (historyData.length > 15) historyData.pop();
            renderHistory();
        }

        function setHistoryStatus(id, status) {
            const target = historyData.find(h => h.id === id);
            if (target) {
                target.status = status;
                renderHistory();
            }
        }

        function renderHistory() {
            const list = document.getElementById('history-list');
            const empty = document.getElementById('history-empty');
            if (historyData.length === 0) {
                list.innerHTML = '';
                list.appendChild(empty);
                empty.classList.remove('hidden');
                return;
            }
            list.innerHTML = historyData.map(item => {
                const isCall = item.direction === 'CALL';
                const dirClass = isCall ? 'text-emerald-400 bg-emerald-500/15 border-emerald-500/30' : 'text-rose-400 bg-rose-500/15 border-rose-500/30';
                const statusBadge = item.status
                    ? `<span class="text-[10px] font-bold px-2 py-0.5 rounded-full ${
                        item.status === 'WIN' ? 'bg-emerald-500/20 text-emerald-300' :
                        item.status === 'LOSS' ? 'bg-rose-500/20 text-rose-300' :
                        'bg-amber-500/20 text-amber-300'
                    }">${item.status}</span>`
                    : '';

                return `
                    <div class="bg-slate-950/60 border border-slate-800/80 rounded-xl p-2.5 flex flex-col gap-2">
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <span class="text-xs font-bold text-white truncate">${item.pair}</span>
                                <span class="text-[10px] font-mono text-cyan-400 bg-cyan-500/10 px-1.5 py-0.5 rounded">${item.tf}</span>
                            </div>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full border ${dirClass}">${item.direction}</span>
                        </div>
                        <div class="flex items-center justify-between text-[11px] font-mono text-slate-400">
                            <span>Entry: <strong class="text-slate-200">${item.entryTime}</strong> • ${item.confidence}%</span>
                            <div class="flex items-center gap-1">
                                ${statusBadge || `
                                    <button onclick="setHistoryStatus(${item.id}, 'WIN')" class="px-1.5 py-0.5 rounded bg-emerald-500/15 hover:bg-emerald-500/30 text-emerald-300 text-[10px] font-bold transition">W</button>
                                    <button onclick="setHistoryStatus(${item.id}, 'LOSS')" class="px-1.5 py-0.5 rounded bg-rose-500/15 hover:bg-rose-500/30 text-rose-300 text-[10px] font-bold transition">L</button>
                                    <button onclick="setHistoryStatus(${item.id}, 'MTG')" class="px-1.5 py-0.5 rounded bg-amber-500/15 hover:bg-amber-500/30 text-amber-300 text-[10px] font-bold transition">MTG</button>
                                `}
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        document.getElementById('clear-history-btn').addEventListener('click', () => {
            historyData = [];
            renderHistory();
            showToast('History cleared', 'info');
        });

        // Initial Boot
        initCandles();
        resizeCanvas();
        drawChart();
    </script>
</body>
</html>
