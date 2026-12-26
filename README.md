# YuilDanis
Love ❤️ 
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Я тебя люблю — Романтическое сердце</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Inter:wght@300;400;500;600&family=Marck+Script&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #0b040c;
            font-family: 'Inter', sans-serif;
            touch-action: none;
            user-select: none;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .font-romantic {
            font-family: 'Marck Script', cursive;
        }
        .font-poetic {
            font-family: 'Cormorant Garamond', serif;
        }
        /* Frosted glassmorphism */
        .glass-panel {
            background: rgba(24, 10, 26, 0.52);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 165, 195, 0.2);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }
        .glass-letter {
            background: linear-gradient(145deg, rgba(42, 16, 36, 0.88), rgba(20, 8, 22, 0.92));
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid rgba(255, 190, 210, 0.28);
            box-shadow: 0 24px 70px rgba(0, 0, 0, 0.72), 0 0 40px rgba(255, 90, 145, 0.16);
        }
        /* Smooth whisper fade */
        .whisper-text {
            transition: opacity 1.1s ease-in-out, transform 1.1s ease-in-out;
        }
        .whisper-hidden {
            opacity: 0;
            transform: translateY(6px);
        }
        .whisper-visible {
            opacity: 1;
            transform: translateY(0);
        }
        /* Subtle scrollbar for modal */
        ::-webkit-scrollbar {
            width: 5px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255, 140, 180, 0.35);
            border-radius: 9999px;
        }
        /* Smooth UI hide mode */
        .ui-layer {
            transition: opacity 0.6s ease, transform 0.6s ease;
        }
        .ui-hidden {
            opacity: 0 !important;
            pointer-events: none !important;
            transform: translateY(14px);
        }
        .ui-hidden-top {
            opacity: 0 !important;
            pointer-events: none !important;
            transform: translateY(-14px);
        }
        @keyframes modalIn {
            from {
                opacity: 0;
                transform: scale(0.94) translateY(12px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }
        .animate-modal-in {
            animation: modalIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="relative w-screen h-screen bg-[#0b040c] text-rose-50">

    <!-- Main Full-Viewport Interactive Canvas -->
    <canvas id="heartCanvas"></canvas>

    <!-- Romantic Top Header & Rotating Poetic Whisper -->
    <header id="topHeader" class="ui-layer pointer-events-none fixed top-0 left-0 right-0 flex flex-col items-center justify-center pt-5 sm:pt-7 px-4 z-10">
        <h1 class="font-romantic text-4xl sm:text-5xl md:text-6xl text-rose-100 drop-shadow-[0_0_22px_rgba(255,85,140,0.75)] tracking-wide text-center leading-tight">
            Я тебя люблю
        </h1>
        <p id="whisperSubtitle" class="whisper-text whisper-visible font-poetic italic text-lg sm:text-xl md:text-2xl text-rose-100/90 mt-1 text-center drop-shadow-[0_2px_10px_rgba(0,0,0,0.85)] max-w-xl">
            С тобой каждый миг — как волшебство
        </p>
        <p class="text-[10px] sm:text-[11px] text-rose-200/50 mt-1.5 tracking-[0.22em] uppercase">
            Проведи или нажми на экран
        </p>
    </header>

    <!-- Floating Restore UI Pill (Visible when UI is hidden) -->
    <button
        id="restoreUiBtn"
        class="fixed top-4 right-4 z-30 hidden glass-panel rounded-full px-3.5 py-2 text-xs text-rose-100/85 hover:text-white hover:bg-rose-500/25 transition-all cursor-pointer items-center gap-1.5"
        title="Показать панель управления"
    >
        <span>✨</span>
        <span>Меню</span>
    </button>

    <!-- Discreet Collapsible Bottom Control Bar -->
    <div id="bottomControls" class="ui-layer fixed bottom-4 sm:bottom-6 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center gap-2 max-w-[95vw]">
        <!-- Expanded Panel -->
        <div id="controlPanel" class="glass-panel rounded-2xl px-3.5 py-2.5 sm:px-4 sm:py-3 flex flex-wrap items-center justify-center gap-2 sm:gap-2.5 transition-all duration-300">
            
            <!-- Love Letter Modal Trigger -->
            <button
                id="openLetterBtn"
                class="flex items-center gap-1.5 bg-gradient-to-r from-rose-500/35 to-pink-400/25 hover:from-rose-500/50 hover:to-pink-400/40 active:scale-95 border border-rose-300/35 rounded-xl px-3 py-1.5 text-xs sm:text-sm font-medium text-rose-50 transition-all cursor-pointer shadow-[0_0_16px_rgba(255,95,150,0.22)]"
            >
                <span>💌</span>
                <span>Письмо</span>
            </button>

            <div class="hidden sm:block w-px h-5 bg-rose-200/20"></div>

            <!-- Phrase Input + Quick Presets -->
            <div class="flex items-center gap-1.5">
                <input
                    id="phraseInput"
                    type="text"
                    value="Я тебя люблю"
                    maxlength="24"
                    placeholder="Ваша фраза..."
                    class="w-32 sm:w-36 bg-white/5 border border-rose-200/20 focus:border-rose-300/70 rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-rose-50 placeholder-rose-200/40 outline-none transition-all"
                />
                <div class="hidden md:flex items-center gap-1">
                    <button data-phrase="Ты моя вселенная" class="preset-btn text-[11px] px-2 py-1 rounded-lg bg-white/5 hover:bg-rose-400/20 border border-rose-200/15 text-rose-100/80 transition-all cursor-pointer" title="Ты моя вселенная">
                        Вселенная
                    </button>
                    <button data-phrase="Навсегда с тобой" class="preset-btn text-[11px] px-2 py-1 rounded-lg bg-white/5 hover:bg-rose-400/20 border border-rose-200/15 text-rose-100/80 transition-all cursor-pointer" title="Навсегда с тобой">
                        Навсегда
                    </button>
                </div>
            </div>

            <div class="hidden sm:block w-px h-5 bg-rose-200/20"></div>

            <!-- Theme Selector -->
            <div class="flex items-center gap-1.5" role="group" aria-label="Выбор цветовой темы">
                <button data-theme="crimson" title="Алая роза" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-rose-700 via-red-500 to-pink-300 ring-2 ring-white/90 scale-110 transition-transform cursor-pointer"></button>
                <button data-theme="rosegold" title="Розовое золото" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-rose-500 via-amber-300 to-rose-100 opacity-70 hover:opacity-100 transition-all cursor-pointer"></button>
                <button data-theme="lavender" title="Лунная сирень" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-fuchsia-600 via-purple-400 to-pink-200 opacity-70 hover:opacity-100 transition-all cursor-pointer"></button>
                <button data-theme="sunset" title="Закат" class="theme-btn w-6 h-6 rounded-full bg-gradient-to-tr from-orange-600 via-rose-400 to-amber-200 opacity-70 hover:opacity-100 transition-all cursor-pointer"></button>
            </div>

            <div class="hidden sm:block w-px h-5 bg-rose-200/20"></div>

            <!-- Action Controls: Sound, Pulse, Hide UI -->
            <div class="flex items-center gap-1.5">
                <button
                    id="toggleSoundBtn"
                    title="Включить/выключить нежное сердцебиение и мелодию"
                    class="flex items-center justify-center w-8 h-8 rounded-xl bg-white/5 hover:bg-rose-400/25 active:scale-95 border border-rose-200/20 text-sm transition-all cursor-pointer"
                >
                    <span id="soundIcon">🔇</span>
                </button>
                <button
                    id="togglePulseBtn"
                    title="Пауза / Пульс"
                    class="flex items-center gap-1 bg-white/5 hover:bg-rose-400/25 active:scale-95 border border-rose-200/20 rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-rose-100 transition-all cursor-pointer"
                >
                    <span id="pulseIcon">⏸</span>
                    <span id="pulseText" class="hidden sm:inline">Пауза</span>
                </button>
                <button
                    id="hideUiBtn"
                    title="Скрыть интерфейс для чистой атмосферы"
                    class="flex items-center justify-center w-8 h-8 rounded-xl bg-white/5 hover:bg-rose-400/25 active:scale-95 border border-rose-200/20 text-xs text-rose-100/85 transition-all cursor-pointer"
                >
                    👁
                </button>
            </div>
        </div>
    </div>

    <!-- Frosted-Glass "Любовное письмо" Modal -->
    <div id="letterModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
        <div class="glass-letter relative w-full max-w-lg rounded-3xl p-6 sm:p-8 text-rose-50 animate-modal-in max-h-[88vh] overflow-y-auto">
            <!-- Close Button -->
            <button
                id="closeLetterBtn"
                aria-label="Закрыть письмо"
                class="absolute top-4 right-4 w-8 h-8 rounded-full bg-white/10 hover:bg-rose-500/30 flex items-center justify-center text-rose-100 transition-colors cursor-pointer"
            >
                ✕
            </button>

            <div class="flex flex-col items-center text-center mb-5">
                <div class="w-12 h-12 rounded-full bg-gradient-to-tr from-rose-500/40 to-pink-300/30 border border-rose-300/40 flex items-center justify-center text-2xl shadow-[0_0_24px_rgba(255,90,140,0.4)] mb-2">
                    💌
                </div>
                <h2 class="font-romantic text-3xl sm:text-4xl text-rose-100 tracking-wide">
                    Любовное письмо
                </h2>
                <p class="font-poetic italic text-sm sm:text-base text-rose-200/70">
                    Можно прочитать или изменить текст для любимого человека
                </p>
            </div>

            <!-- Editable Letter Area -->
            <div class="relative rounded-2xl bg-black/25 border border-rose-200/15 p-4 sm:p-5">
                <textarea
                    id="letterContent"
                    rows="7"
                    class="w-full bg-transparent outline-none resize-none font-poetic text-lg sm:text-xl leading-relaxed text-rose-50/95 placeholder-rose-200/30"
                >Моя родная душа,

Спасибо тебе за свет, тепло и нежность, которыми ты наполняешь каждый мой день. Рядом с тобой время замедляется, а мир становится удивительно красивым и спокойным.

Пусть это маленькое сияющее сердце напоминает тебе о главном: я люблю тебя бесконечно, трепетно и сильнее с каждым новым мгновением.

Навсегда твой ❤️</textarea>
            </div>

            <div class="mt-5 flex flex-wrap items-center justify-between gap-3">
                <span id="saveStatus" class="text-xs text-rose-200/65 italic">
                    Текст сохраняется автоматически
                </span>
                <div class="flex items-center gap-2">
                    <button
                        id="resetLetterBtn"
                        class="px-3.5 py-2 rounded-xl bg-white/5 hover:bg-white/10 border border-rose-200/20 text-xs sm:text-sm text-rose-100/85 transition-all cursor-pointer"
                    >
                        Сбросить
                    </button>
                    <button
                        id="sendSparkBtn"
                        class="px-4 py-2 rounded-xl bg-gradient-to-r from-rose-500 to-pink-400 hover:from-rose-400 hover:to-pink-300 active:scale-95 text-xs sm:text-sm font-medium text-white shadow-[0_6px_20px_rgba(255,75,130,0.45)] transition-all cursor-pointer"
                    >
                        Закрыть с теплом ✨
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        (function () {
            const canvas = document.getElementById('heartCanvas');
            const ctx = canvas.getContext('2d');

            // UI Elements
            const phraseInput = document.getElementById('phraseInput');
            const presetButtons = document.querySelectorAll('.preset-btn');
            const themeButtons = document.querySelectorAll('.theme-btn');
            const togglePulseBtn = document.getElementById('togglePulseBtn');
            const pulseIcon = document.getElementById('pulseIcon');
            const pulseText = document.getElementById('pulseText');
            const toggleSoundBtn = document.getElementById('toggleSoundBtn');
            const soundIcon = document.getElementById('soundIcon');
            const hideUiBtn = document.getElementById('hideUiBtn');
            const restoreUiBtn = document.getElementById('restoreUiBtn');
            const topHeader = document.getElementById('topHeader');
            const bottomControls = document.getElementById('bottomControls');
            const whisperSubtitle = document.getElementById('whisperSubtitle');

            // Modal Elements
            const letterModal = document.getElementById('letterModal');
            const openLetterBtn = document.getElementById('openLetterBtn');
            const closeLetterBtn = document.getElementById('closeLetterBtn');
            const sendSparkBtn = document.getElementById('sendSparkBtn');
            const resetLetterBtn = document.getElementById('resetLetterBtn');
            const letterContent = document.getElementById('letterContent');
            const saveStatus = document.getElementById('saveStatus');

            const DEFAULT_LETTER = letterContent.value;

            // Load saved letter if available
            try {
                const saved = localStorage.getItem('romantic_love_letter_ru');
                if (saved) letterContent.value = saved;
            } catch (e) {}

            // Rotating Poetic Russian Whispers
            const WHISPERS = [
                'С тобой каждый миг — как волшебство',
                'Ты — моё самое тёплое чудо',
                'Моё сердце бьётся в ритм с твоим',
                'Люблю тебя сильнее с каждым днём',
                'В твоих глазах — целая вселенная',
                'Ты — моя нежность, мой дом, мой свет'
            ];
            let whisperIndex = 0;

            setInterval(() => {
                whisperSubtitle.classList.remove('whisper-visible');
                whisperSubtitle.classList.add('whisper-hidden');
                setTimeout(() => {
                    whisperIndex = (whisperIndex + 1) % WHISPERS.length;
                    whisperSubtitle.textContent = WHISPERS[whisperIndex];
                    whisperSubtitle.classList.remove('whisper-hidden');
                    whisperSubtitle.classList.add('whisper-visible');
                }, 1150);
            }, 5600);

            // Four Romantic Color Themes
            const THEMES = {
                crimson: {
                    name: 'Алая роза',
                    skyTop: '#160512',
                    skyMid: '#0d0410',
                    skyBottom: '#06030b',
                    primary: '#ff4275',
                    secondary: '#ff9ec2',
                    accent: '#ffd6e5',
                    glow: 'rgba(255, 55, 115, 0.9)',
                    halo: 'rgba(195, 25, 80, 0.34)',
                    orbColors: ['rgba(255, 95, 145, 0.14)', 'rgba(255, 175, 195, 0.11)', 'rgba(180, 65, 130, 0.12)'],
                    petalColors: ['#ff5c8a', '#ff85a8', '#d6285a']
                },
                rosegold: {
                    name: 'Розовое золото',
                    skyTop: '#1a0a10',
                    skyMid: '#10060c',
                    skyBottom: '#08040a',
                    primary: '#f6a298',
                    secondary: '#ffe0b5',
                    accent: '#fff3e0',
                    glow: 'rgba(248, 170, 140, 0.85)',
                    halo: 'rgba(215, 115, 95, 0.30)',
                    orbColors: ['rgba(255, 210, 165, 0.14)', 'rgba(245, 145, 145, 0.12)', 'rgba(255, 185, 150, 0.11)'],
                    petalColors: ['#f4a5a0', '#f9c7b8', '#d9787d']
                },
                lavender: {
                    name: 'Лунная сирень',
                    skyTop: '#13071d',
                    skyMid: '#0c0515',
                    skyBottom: '#06030e',
                    primary: '#d96bff',
                    secondary: '#f5b8ff',
                    accent: '#fde4ff',
                    glow: 'rgba(210, 95, 255, 0.88)',
                    halo: 'rgba(145, 45, 195, 0.34)',
                    orbColors: ['rgba(215, 120, 255, 0.14)', 'rgba(255, 160, 220, 0.11)', 'rgba(130, 100, 235, 0.12)'],
                    petalColors: ['#e082ff', '#f3b3ff', '#b552e0']
                },
                sunset: {
                    name: 'Закат',
                    skyTop: '#1e080d',
                    skyMid: '#12060d',
                    skyBottom: '#07030a',
                    primary: '#ff6f61',
                    secondary: '#ffc38b',
                    accent: '#ffe8d1',
                    glow: 'rgba(255, 115, 90, 0.88)',
                    halo: 'rgba(220, 85, 65, 0.32)',
                    orbColors: ['rgba(255, 140, 100, 0.14)', 'rgba(255, 195, 130, 0.12)', 'rgba(255, 95, 125, 0.11)'],
                    petalColors: ['#ff7b6b', '#ffab8c', '#e64d5d']
                }
            };

            let currentTheme = THEMES.crimson;
            let phrase = phraseInput.value.trim() || 'Я тебя люблю';
            let isPulsing = true;

            let width = 0;
            let height = 0;
            let dpr = Math.min(window.devicePixelRatio || 1, 2);

            // Scene Collections
            let heartNodes = [];
            let stars = [];
            let shootingStars = [];
            let bokehOrbs = [];
            let petals = [];
            let miniHearts = [];
            let sparkles = [];
            let waves = [];

            const pointer = { x: -9999, y: -9999, active: false };

            // --- Web Audio API: Gentle Heartbeat & Warm Ambient Chime ---
            let audioCtx = null;
            let soundEnabled = false;
            let lastBeatCycle = 0;
            let chimeTimer = 0;

            function initAudio() {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    if (AudioContext) audioCtx = new AudioContext();
                }
                if (audioCtx && audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
            }

            function playHeartbeatThump(strength = 1) {
                if (!soundEnabled || !audioCtx) return;
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(62, now);
                osc.frequency.exponentialRampToValueAtTime(34, now + 0.14);

                gain.gain.setValueAtTime(0.001, now);
                gain.gain.exponentialRampToValueAtTime(0.16 * strength, now + 0.025);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.22);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(now);
                osc.stop(now + 0.24);
            }

            function playSoftChime(freq) {
                if (!soundEnabled || !audioCtx) return;
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now);

                gain.gain.setValueAtTime(0.0001, now);
                gain.gain.exponentialRampToValueAtTime(0.028, now + 0.08);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + 2.6);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(now);
                osc.stop(now + 2.7);
            }

            const ROMANTIC_NOTES = [261.63, 329.63, 392.00, 493.88, 523.25, 659.25]; // Cmaj7 dreamy arpeggio

            // Parametric Heart Equation
            function getHeartPoint(t, scale) {
                const x = 16 * Math.pow(Math.sin(t), 3);
                const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                return { x: x * scale, y: y * scale };
            }

            // Build layered 3D-like text heart
            function buildHeartNodes() {
                heartNodes = [];
                const minDim = Math.min(width, height);
                const baseScale = minDim / 43;

                // 5 lush concentric shells with depth parallax & subtle rotation phase
                const layers = [
                    { mult: 1.12, count: 36, fontMult: 0.72, alpha: 0.96, depth: 1.0 },
                    { mult: 0.92, count: 29, fontMult: 0.66, alpha: 0.84, depth: 0.75 },
                    { mult: 0.73, count: 22, fontMult: 0.60, alpha: 0.72, depth: 0.5 },
                    { mult: 0.53, count: 15, fontMult: 0.53, alpha: 0.58, depth: 0.25 },
                    { mult: 0.32, count: 9,  fontMult: 0.46, alpha: 0.45, depth: 0.1 }
                ];

                layers.forEach((layer, layerIdx) => {
                    for (let i = 0; i < layer.count; i++) {
                        const t = (i / layer.count) * Math.PI * 2;
                        const pt = getHeartPoint(t, baseScale * layer.mult);
                        heartNodes.push({
                            baseX: pt.x,
                            baseY: pt.y,
                            t,
                            layerIdx,
                            depth: layer.depth,
                            fontSize: Math.max(8.5, Math.min(18, baseScale * layer.fontMult)),
                            alpha: layer.alpha,
                            offsetX: 0,
                            offsetY: 0,
                            vx: 0,
                            vy: 0,
                            phase: Math.random() * Math.PI * 2
                        });
                    }
                });
            }

            // Build background stars
            function buildStars() {
                stars = [];
                const count = Math.min(130, Math.floor((width * height) / 9000));
                for (let i = 0; i < count; i++) {
                    stars.push({
                        x: Math.random() * width,
                        y: Math.random() * height,
                        r: Math.random() * 1.45 + 0.35,
                        alpha: Math.random() * 0.65 + 0.2,
                        twinkleSpeed: Math.random() * 2.2 + 0.8,
                        phase: Math.random() * Math.PI * 2
                    });
                }
            }

            // Build warm out-of-focus bokeh orbs
            function buildBokehOrbs() {
                bokehOrbs = [];
                const count = Math.min(18, Math.max(10, Math.floor(width / 95)));
                for (let i = 0; i < count; i++) {
                    bokehOrbs.push({
                        x: Math.random() * width,
                        y: Math.random() * height,
                        r: Math.random() * 90 + 45,
                        vx: (Math.random() - 0.5) * 0.18,
                        vy: -(Math.random() * 0.22 + 0.08),
                        colorIdx: i % 3,
                        phase: Math.random() * Math.PI * 2
                    });
                }
            }

            // Build delicate drifting rose petals
            function buildPetals() {
                petals = [];
                const count = Math.min(28, Math.max(14, Math.floor(width / 55)));
                for (let i = 0; i < count; i++) {
                    petals.push(createPetal(true));
                }
            }

            function createPetal(randomY = false) {
                return {
                    x: Math.random() * width,
                    y: randomY ? Math.random() * height : -20,
                    size: Math.random() * 7 + 5,
                    speedY: Math.random() * 0.65 + 0.35,
                    speedX: Math.random() * 0.45 - 0.15,
                    swayAmp: Math.random() * 1.2 + 0.5,
                    swayFreq: Math.random() * 0.02 + 0.01,
                    angle: Math.random() * Math.PI * 2,
                    spin: (Math.random() - 0.5) * 0.025,
                    alpha: Math.random() * 0.45 + 0.25,
                    colorIdx: Math.floor(Math.random() * 3),
                    phase: Math.random() * Math.PI * 2
                };
            }

            // Spawn romantic burst on click/tap
            function spawnRomanticBurst(x, y) {
                waves.push({ x, y, radius: 10, maxRadius: Math.min(width, height) * 0.55, alpha: 0.75 });

                for (let i = 0; i < 12; i++) {
                    const angle = (Math.PI * 2 * i) / 12 + (Math.random() - 0.5) * 0.5;
                    const speed = Math.random() * 2.8 + 1.4;
                    miniHearts.push({
                        x, y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 1.6,
                        size: Math.random() * 10 + 7,
                        life: 1,
                        decay: Math.random() * 0.014 + 0.011,
                        color: Math.random() > 0.4 ? currentTheme.primary : currentTheme.secondary
                    });
                }

                for (let i = 0; i < 20; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = Math.random() * 3.8 + 0.8;
                    sparkles.push({
                        x, y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed,
                        size: Math.random() * 2.6 + 1,
                        life: 1,
                        decay: Math.random() * 0.022 + 0.014,
                        color: Math.random() > 0.3 ? currentTheme.accent : currentTheme.secondary
                    });
                }
            }

            function drawMiniHeart(x, y, size, color, alpha) {
                ctx.save();
                ctx.translate(x, y);
                ctx.scale(size / 16, size / 16);
                ctx.globalAlpha = Math.max(0, alpha);
                ctx.fillStyle = color;
                ctx.shadowColor = color;
                ctx.shadowBlur = 12;
                ctx.beginPath();
                ctx.moveTo(0, 4);
                ctx.bezierCurveTo(0, 0, -8, 0, -8, 5);
                ctx.bezierCurveTo(-8, 10, 0, 14, 0, 16);
                ctx.bezierCurveTo(0, 14, 8, 10, 8, 5);
                ctx.bezierCurveTo(8, 0, 0, 0, 0, 4);
                ctx.fill();
                ctx.restore();
            }

            function drawPetal(p) {
                ctx.save();
                ctx.translate(p.x, p.y);
                ctx.rotate(p.angle);
                ctx.globalAlpha = p.alpha;
                ctx.fillStyle = currentTheme.petalColors[p.colorIdx];
                ctx.shadowColor = currentTheme.primary;
                ctx.shadowBlur = 8;
                ctx.beginPath();
                ctx.moveTo(0, -p.size);
                ctx.bezierCurveTo(p.size * 0.9, -p.size * 0.5, p.size * 0.8, p.size * 0.7, 0, p.size);
                ctx.bezierCurveTo(-p.size * 0.8, p.size * 0.7, -p.size * 0.9, -p.size * 0.5, 0, -p.size);
                ctx.fill();
                ctx.restore();
            }

            function resize() {
                width = window.innerWidth;
                height = window.innerHeight;
                dpr = Math.min(window.devicePixelRatio || 1, 2);

                canvas.width = width * dpr;
                canvas.height = height * dpr;
                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

                buildHeartNodes();
                buildStars();
                buildBokehOrbs();
                buildPetals();
            }

            // Realistic double-beat ("lub-dub") heartbeat curve
            function getHeartbeatData(time) {
                if (!isPulsing) return { scale: 1, intensity: 0.3, cycle: 0 };
                const cycle = (time * 0.95) % 1;
                let beat = 0;
                if (cycle < 0.13) {
                    beat = Math.sin((cycle / 0.13) * Math.PI) * 0.095;
                } else if (cycle > 0.21 && cycle < 0.35) {
                    beat = Math.sin(((cycle - 0.21) / 0.14) * Math.PI) * 0.052;
                }
                return { scale: 1 + beat, intensity: 0.3 + beat * 6, cycle };
            }

            let time = 0;
            function animate() {
                time += 0.016;

                // 1. Velvety Midnight Sky Gradient
                const skyGrad = ctx.createLinearGradient(0, 0, 0, height);
                skyGrad.addColorStop(0, currentTheme.skyTop);
                skyGrad.addColorStop(0.55, currentTheme.skyMid);
                skyGrad.addColorStop(1, currentTheme.skyBottom);
                ctx.fillStyle = skyGrad;
                ctx.fillRect(0, 0, width, height);

                const centerX = width / 2;
                const centerY = height / 2 + (height < 640 ? 4 : 10);

                // Heartbeat calculation & audio sync
                const hb = getHeartbeatData(time);
                if (soundEnabled && isPulsing) {
                    if (lastBeatCycle > 0.9 && hb.cycle < 0.15) playHeartbeatThump(1.0);
                    if (lastBeatCycle < 0.21 && hb.cycle >= 0.21) playHeartbeatThump(0.65);

                    chimeTimer += 0.016;
                    if (chimeTimer > 2.4) {
                        chimeTimer = 0;
                        const note = ROMANTIC_NOTES[Math.floor(Math.random() * ROMANTIC_NOTES.length)];
                        playSoftChime(note);
                    }
                }
                lastBeatCycle = hb.cycle;

                // 2. Soft Pulsing Ambient Halo behind the Heart
                const haloRadius = Math.min(width, height) * (0.48 + hb.intensity * 0.08);
                const halo = ctx.createRadialGradient(centerX, centerY, 10, centerX, centerY, haloRadius);
                halo.addColorStop(0, currentTheme.halo);
                halo.addColorStop(1, 'rgba(0, 0, 0, 0)');
                ctx.fillStyle = halo;
                ctx.fillRect(0, 0, width, height);

                // 3. Twinkling Stars
                for (let i = 0; i < stars.length; i++) {
                    const s = stars[i];
                    const twinkle = 0.45 + 0.55 * Math.sin(time * s.twinkleSpeed + s.phase);
                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                    ctx.fillStyle = '#fff5f8';
                    ctx.globalAlpha = s.alpha * twinkle;
                    ctx.fill();
                }
                ctx.globalAlpha = 1;

                // 4. Occasional Delicate Shooting Stars
                if (Math.random() < 0.004 && shootingStars.length < 2) {
                    shootingStars.push({
                        x: Math.random() * width * 0.85,
                        y: Math.random() * height * 0.35,
                        len: Math.random() * 110 + 70,
                        speed: Math.random() * 7 + 5,
                        alpha: 1
                    });
                }
                for (let i = shootingStars.length - 1; i >= 0; i--) {
                    const ss = shootingStars[i];
                    ss.x += ss.speed;
                    ss.y += ss.speed * 0.52;
                    ss.alpha -= 0.018;
                    if (ss.alpha <= 0) {
                        shootingStars.splice(i, 1);
                        continue;
                    }
                    const grad = ctx.createLinearGradient(ss.x, ss.y, ss.x - ss.len, ss.y - ss.len * 0.52);
                    grad.addColorStop(0, `rgba(255, 240, 245, ${ss.alpha})`);
                    grad.addColorStop(1, 'rgba(255, 240, 245, 0)');
                    ctx.strokeStyle = grad;
                    ctx.lineWidth = 1.6;
                    ctx.beginPath();
                    ctx.moveTo(ss.x, ss.y);
                    ctx.lineTo(ss.x - ss.len, ss.y - ss.len * 0.52);
                    ctx.stroke();
                }

                // 5. Drifting Out-of-Focus Bokeh Light Orbs
                for (let i = 0; i < bokehOrbs.length; i++) {
                    const o = bokehOrbs[i];
                    o.x += o.vx + Math.sin(time * 0.4 + o.phase) * 0.12;
                    o.y += o.vy;
                    if (o.y < -o.r * 2) {
                        o.y = height + o.r;
                        o.x = Math.random() * width;
                    }
                    if (o.x < -o.r) o.x = width + o.r;
                    if (o.x > width + o.r) o.x = -o.r;

                    const orbGrad = ctx.createRadialGradient(o.x, o.y, 0, o.x, o.y, o.r);
                    orbGrad.addColorStop(0, currentTheme.orbColors[o.colorIdx]);
                    orbGrad.addColorStop(1, 'rgba(0, 0, 0, 0)');
                    ctx.fillStyle = orbGrad;
                    ctx.beginPath();
                    ctx.arc(o.x, o.y, o.r, 0, Math.PI * 2);
                    ctx.fill();
                }

                // 6. Soft Romantic Shockwave Rings
                for (let i = waves.length - 1; i >= 0; i--) {
                    const w = waves[i];
                    w.radius += 5.5;
                    w.alpha = (1 - w.radius / w.maxRadius) * 0.55;
                    if (w.alpha <= 0) {
                        waves.splice(i, 1);
                        continue;
                    }
                    ctx.save();
                    ctx.strokeStyle = currentTheme.secondary;
                    ctx.globalAlpha = w.alpha;
                    ctx.lineWidth = 2;
                    ctx.shadowColor = currentTheme.primary;
                    ctx.shadowBlur = 14;
                    ctx.beginPath();
                    ctx.arc(w.x, w.y, w.radius, 0, Math.PI * 2);
                    ctx.stroke();
                    ctx.restore();
                }

                // 7. Layered 3D-like Glowing Text Heart
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';

                // Subtle parallax shift based on mouse position
                const parallaxX = pointer.active ? (pointer.x - centerX) * 0.035 : 0;
                const parallaxY = pointer.active ? (pointer.y - centerY) * 0.035 : 0;

                for (let i = 0; i < heartNodes.length; i++) {
                    const node = heartNodes[i];
                    const wave = isPulsing ? Math.sin(time * 2.1 + node.t * 3 + node.layerIdx) * 2.8 : 0;

                    const targetX = centerX + node.baseX * hb.scale + parallaxX * (1 - node.depth);
                    const targetY = centerY + node.baseY * hb.scale + wave + parallaxY * (1 - node.depth);

                    // Silk-like pointer repulsion
                    if (pointer.active) {
                        const dx = targetX + node.offsetX - pointer.x;
                        const dy = targetY + node.offsetY - pointer.y;
                        const dist = Math.hypot(dx, dy);
                        const radius = Math.min(135, Math.max(85, width * 0.13));
                        if (dist < radius && dist > 0.1) {
                            const force = (1 - dist / radius) * 2.6;
                            node.vx += (dx / dist) * force;
                            node.vy += (dy / dist) * force;
                        }
                    }

                    // Gentle wave push on click shockwaves
                    for (let wIdx = 0; wIdx < waves.length; wIdx++) {
                        const w = waves[wIdx];
                        const dx = targetX - w.x;
                        const dy = targetY - w.y;
                        const dist = Math.hypot(dx, dy);
                        if (Math.abs(dist - w.radius) < 26 && dist > 0.1) {
                            node.vx += (dx / dist) * 0.9;
                            node.vy += (dy / dist) * 0.9;
                        }
                    }

                    // Smooth spring physics
                    node.vx += -node.offsetX * 0.075;
                    node.vy += -node.offsetY * 0.075;
                    node.vx *= 0.85;
                    node.vy *= 0.85;
                    node.offsetX += node.vx;
                    node.offsetY += node.vy;

                    const pulseGlow = 0.72 + 0.28 * Math.sin(time * 2.8 + node.phase);
                    ctx.font = `500 ${node.fontSize}px 'Inter', sans-serif`;
                    ctx.fillStyle = node.layerIdx === 0
                        ? currentTheme.accent
                        : (node.layerIdx % 2 === 1 ? currentTheme.primary : currentTheme.secondary);
                    ctx.shadowColor = currentTheme.glow;
                    ctx.shadowBlur = (node.layerIdx === 0 ? 18 : 11) * pulseGlow;
                    ctx.globalAlpha = node.alpha * (0.84 + 0.16 * pulseGlow);

                    ctx.fillText(phrase, targetX + node.offsetX, targetY + node.offsetY);
                }

                ctx.shadowBlur = 0;
                ctx.globalAlpha = 1;

                // 8. Delicate Drifting Rose Petals
                for (let i = 0; i < petals.length; i++) {
                    const p = petals[i];
                    p.y += p.speedY;
                    p.x += p.speedX + Math.sin(time * 1.4 + p.phase) * p.swayAmp * 0.35;
                    p.angle += p.spin;
                    if (p.y > height + 24 || p.x < -30 || p.x > width + 30) {
                        petals[i] = createPetal(false);
                    }
                    drawPetal(p);
                }

                // 9. Interactive Mini-Hearts
                for (let i = miniHearts.length - 1; i >= 0; i--) {
                    const mh = miniHearts[i];
                    mh.x += mh.vx;
                    mh.y += mh.vy;
                    mh.vy += 0.028;
                    mh.life -= mh.decay;
                    if (mh.life <= 0) {
                        miniHearts.splice(i, 1);
                    } else {
                        drawMiniHeart(mh.x, mh.y, mh.size, mh.color, mh.life);
                    }
                }

                // 10. Shimmering Stardust Sparkles
                for (let i = sparkles.length - 1; i >= 0; i--) {
                    const sp = sparkles[i];
                    sp.x += sp.vx;
                    sp.y += sp.vy;
                    sp.vx *= 0.96;
                    sp.vy *= 0.96;
                    sp.life -= sp.decay;
                    if (sp.life <= 0) {
                        sparkles.splice(i, 1);
                    } else {
                        ctx.save();
                        ctx.globalAlpha = sp.life;
                        ctx.fillStyle = sp.color;
                        ctx.shadowColor = sp.color;
                        ctx.shadowBlur = 10;
                        ctx.beginPath();
                        ctx.arc(sp.x, sp.y, sp.size, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.restore();
                    }
                }

                requestAnimationFrame(animate);
            }

            // --- Event Listeners ---
            phraseInput.addEventListener('input', (e) => {
                phrase = e.target.value.trim() || 'Я тебя люблю';
            });

            presetButtons.forEach((btn) => {
                btn.addEventListener('click', () => {
                    phrase = btn.dataset.phrase;
                    phraseInput.value = phrase;
                    spawnRomanticBurst(width / 2, height / 2);
                });
            });

            themeButtons.forEach((btn) => {
                btn.addEventListener('click', () => {
                    const key = btn.dataset.theme;
                    if (THEMES[key]) currentTheme = THEMES[key];
                    themeButtons.forEach((b) => {
                        b.classList.remove('ring-2', 'ring-white/90', 'scale-110');
                        b.classList.add('opacity-70');
                    });
                    btn.classList.add('ring-2', 'ring-white/90', 'scale-110');
                    btn.classList.remove('opacity-70');
                });
            });

            togglePulseBtn.addEventListener('click', () => {
                isPulsing = !isPulsing;
                pulseIcon.textContent = isPulsing ? '⏸' : '▶';
                pulseText.textContent = isPulsing ? 'Пауза' : 'Пульс';
            });

            toggleSoundBtn.addEventListener('click', () => {
                initAudio();
                soundEnabled = !soundEnabled;
                soundIcon.textContent = soundEnabled ? '🎵' : '🔇';
                if (soundEnabled) {
                    playSoftChime(523.25);
                    playHeartbeatThump(0.9);
                }
            });

            hideUiBtn.addEventListener('click', () => {
                topHeader.classList.add('ui-hidden-top');
                bottomControls.classList.add('ui-hidden');
                restoreUiBtn.classList.remove('hidden');
                restoreUiBtn.classList.add('flex');
            });

            restoreUiBtn.addEventListener('click', () => {
                topHeader.classList.remove('ui-hidden-top');
                bottomControls.classList.remove('ui-hidden');
                restoreUiBtn.classList.add('hidden');
                restoreUiBtn.classList.remove('flex');
            });

            // Modal Logic
            function openModal() {
                letterModal.classList.remove('hidden');
                letterModal.classList.add('flex');
            }
            function closeModal() {
                letterModal.classList.add('hidden');
                letterModal.classList.remove('flex');
            }

            openLetterBtn.addEventListener('click', openModal);
            closeLetterBtn.addEventListener('click', closeModal);
            sendSparkBtn.addEventListener('click', () => {
                closeModal();
                spawnRomanticBurst(width / 2, height / 2);
            });
            letterModal.addEventListener('click', (e) => {
                if (e.target === letterModal) closeModal();
            });
            letterContent.addEventListener('input', () => {
                try {
                    localStorage.setItem('romantic_love_letter_ru', letterContent.value);
                    saveStatus.textContent = 'Сохранено ✨';
                } catch (e) {}
            });
            resetLetterBtn.addEventListener('click', () => {
                letterContent.value = DEFAULT_LETTER;
                try {
                    localStorage.removeItem('romantic_love_letter_ru');
                } catch (e) {}
                saveStatus.textContent = 'Возвращён исходный текст';
            });

            // Pointer Events (Mouse + Touch)
            canvas.addEventListener('mousemove', (e) => {
                pointer.x = e.clientX;
                pointer.y = e.clientY;
                pointer.active = true;
            });
            canvas.addEventListener('mouseleave', () => { pointer.active = false; });
            canvas.addEventListener('click', (e) => { spawnRomanticBurst(e.clientX, e.clientY); });

            canvas.addEventListener('touchstart', (e) => {
                if (e.touches.length > 0) {
                    const t = e.touches[0];
                    pointer.x = t.clientX;
                    pointer.y = t.clientY;
                    pointer.active = true;
                    spawnRomanticBurst(t.clientX, t.clientY);
                }
            }, { passive: true });
            canvas.addEventListener('touchmove', (e) => {
                if (e.touches.length > 0) {
                    const t = e.touches[0];
                    pointer.x = t.clientX;
                    pointer.y = t.clientY;
                    pointer.active = true;
                }
            }, { passive: true });
            canvas.addEventListener('touchend', () => { pointer.active = false; });

            window.addEventListener('resize', resize);

            window.onload = function () {
                resize();
                animate();
            };
        })();
    </script>
</body>
</html>
