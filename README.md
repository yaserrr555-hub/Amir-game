# Amir-game
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>رحلة بطل رمضان - لعبة تفاعلية للأطفال</title>
    <!-- تحميل خط عربي جميل ومناسب للأطفال -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;700;800;900&display=swap" rel="stylesheet">
    <!-- Tailwind CSS لتنسيق البطاقات والأزرار بسرعة وأناقة -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: manipulation;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: 'Cairo', sans-serif;
            background-color: #090d24;
        }
        #game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            height: 100dvh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        /* تأثير نبض لطيف للأزرار التفاعلية */
        @keyframes floatPulse {
            0%, 100% { transform: translateY(0px) scale(1); }
            50% { transform: translateY(-4px) scale(1.03); }
        }
        .btn-bounce {
            animation: floatPulse 2.2s infinite ease-in-out;
        }
        /* تصميم أزرار اللمس للجوال */
        .touch-btn {
            background: rgba(255, 255, 255, 0.16);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            border: 2px solid rgba(251, 191, 36, 0.55);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35), inset 0 2px 4px rgba(255, 255, 255, 0.25);
            transition: transform 0.08s ease, background 0.1s ease;
        }
        .touch-btn:active, .touch-btn.pressed {
            transform: scale(0.92);
            background: rgba(251, 191, 36, 0.38);
            border-color: #fde047;
        }
        /* شريط التقدم العلوي */
        .stage-pill {
            transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        /* نافذة البطاقة التعليمية */
        .modal-backdrop {
            background: rgba(7, 11, 30, 0.78);
            backdrop-filter: blur(6px);
            -webkit-backdrop-filter: blur(6px);
        }
        .card-pop {
            animation: popIn 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.85) translateY(20px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- الشريط العلوي: شريط المراحل + زر الصوت + تلميح المهمة الحالية -->
    <header class="absolute top-0 left-0 right-0 z-20 p-2 sm:p-3 pointer-events-none flex flex-col gap-2">
        <div class="flex items-center justify-between gap-2 max-w-4xl mx-auto w-full">
            <!-- شريط المراحل الخمس -->
            <div class="flex items-center gap-1 sm:gap-2 bg-slate-900/80 border border-amber-400/40 rounded-full px-2.5 py-1.5 shadow-lg pointer-events-auto overflow-x-auto max-w-[82vw]">
                <div id="step-1" class="stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold bg-amber-400 text-slate-950">
                    <span>🌙</span><span class="hidden sm:inline">القمر</span>
                </div>
                <span class="text-amber-400/60 text-xs">←</span>
                <div id="step-2" class="stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold text-slate-300">
                    <span>🪢</span><span class="hidden sm:inline">الحبل</span>
                </div>
                <span class="text-amber-400/60 text-xs">←</span>
                <div id="step-3" class="stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold text-slate-300">
                    <span>🌴</span><span class="hidden sm:inline">الإفطار</span>
                </div>
                <span class="text-amber-400/60 text-xs">←</span>
                <div id="step-4" class="stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold text-slate-300">
                    <span>⚡</span><span class="hidden sm:inline">التحدي</span>
                </div>
                <span class="text-amber-400/60 text-xs">←</span>
                <div id="step-5" class="stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold text-slate-300">
                    <span>✨</span><span class="hidden sm:inline">ليلة القدر</span>
                </div>
            </div>

            <!-- عداد النجوم + زر كتم/تشغيل الصوت -->
            <div class="flex items-center gap-2 pointer-events-auto">
                <div class="bg-slate-900/85 border border-amber-400/40 text-amber-300 font-extrabold text-xs sm:text-sm px-3 py-1.5 rounded-full shadow-lg flex items-center gap-1">
                    <span>⭐</span>
                    <span id="star-count">0</span>
                </div>
                <button id="sound-toggle" aria-label="تبديل الصوت" class="bg-slate-900/85 hover:bg-slate-800 border border-amber-400/40 text-amber-300 w-9 h-9 sm:w-10 sm:h-10 rounded-full flex items-center justify-center shadow-lg transition active:scale-90">
                    <span id="sound-icon" class="text-base sm:text-lg">🔊</span>
                </button>
            </div>
        </div>

        <!-- شريط المهمة الحالية -->
        <div class="max-w-xl mx-auto w-full flex justify-center">
            <div id="mission-banner" class="bg-indigo-950/85 border border-amber-300/40 text-amber-100 text-xs sm:text-sm font-bold px-4 py-1.5 rounded-full shadow-md text-center backdrop-blur-sm">
                امشِ نحو منصة القفز المضيئة واقفز إلى القمر! 🌙
            </div>
        </div>
    </header>

    <!-- منطقة الرسم الرئيسية للعبة -->
    <canvas id="gameCanvas"></canvas>

    <!-- شاشة البداية الترحيبية -->
    <div id="start-screen" class="modal-backdrop absolute inset-0 z-30 flex items-center justify-center p-4">
        <div class="card-pop bg-gradient-to-b from-indigo-950 via-slate-900 to-indigo-950 border-2 border-amber-400/70 rounded-3xl max-w-md w-full p-6 sm:p-7 text-center shadow-2xl relative overflow-hidden">
            <div class="text-5xl sm:text-6xl mb-3">🌙✨🕌</div>
            <h1 class="text-2xl sm:text-3xl font-black text-amber-300 mb-2">رحلة بطل رمضان</h1>
            <p class="text-slate-200 text-sm sm:text-base leading-relaxed mb-5">
                مغامرة ممتعة ومفيدة للأطفال! اقفز إلى القمر، انزل بالحبل إلى الأرض، تناول تمرة الإفطار، وتجاوز تحديات مبطلات الصيام حتى تصل إلى ليلة القدر!
            </p>
            <div class="bg-slate-800/70 rounded-2xl p-3 mb-5 text-xs sm:text-sm text-amber-200 border border-amber-400/25">
                <p class="font-bold mb-1">طريقة اللعب:</p>
                <p>📱 <strong>الجوال:</strong> استخدم أزرار اللمس أسفل الشاشة</p>
                <p>💻 <strong>الكمبيوتر:</strong> الأسهم للحركة + مسطرة المسافة (Space) للقفز</p>
            </div>
            <button id="start-btn" class="btn-bounce w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-amber-400 to-yellow-500 hover:from-amber-300 hover:to-yellow-400 text-slate-950 font-black text-lg sm:text-xl shadow-lg shadow-amber-500/30 cursor-pointer">
                ابدأ المغامرة الآن 🚀
            </button>
        </div>
    </div>

    <!-- نافذة البطاقات التعليمية والمعلومات الرمضانية -->
    <div id="info-modal" class="modal-backdrop hidden absolute inset-0 z-30 flex items-center justify-center p-4">
        <div class="card-pop bg-gradient-to-b from-slate-900 via-indigo-950 to-slate-900 border-2 border-amber-400 rounded-3xl max-w-lg w-full p-5 sm:p-7 text-center shadow-2xl relative">
            <div id="modal-badge" class="inline-block bg-amber-400/20 border border-amber-400/50 text-amber-300 text-xs sm:text-sm font-extrabold px-3.5 py-1 rounded-full mb-3">
                معلومة رمضانية
            </div>
            <div id="modal-emoji" class="text-5xl sm:text-6xl mb-2">🌙</div>
            <h2 id="modal-title" class="text-xl sm:text-2xl font-black text-amber-300 mb-3">
                عنوان البطاقة
            </h2>
            <!-- صندوق الآية أو الدعاء إن وجد -->
            <div id="modal-verse-box" class="hidden bg-amber-400/15 border border-amber-300/40 rounded-2xl p-3.5 mb-3">
                <p id="modal-verse" class="text-amber-200 font-extrabold text-base sm:text-lg leading-relaxed"></p>
            </div>
            <p id="modal-body" class="text-slate-100 text-sm sm:text-base leading-relaxed mb-6 font-medium">
                نص المعلومة هنا
            </p>
            <button id="modal-action-btn" class="btn-bounce w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-emerald-400 to-teal-500 hover:from-emerald-300 hover:to-teal-400 text-slate-950 font-black text-base sm:text-lg shadow-lg shadow-emerald-500/25 cursor-pointer">
                متابعة الرحلة ✨
            </button>
        </div>
    </div>

    <!-- أزرار التحكم باللمس للجوال والأجهزة اللوحية (تظهر دائماً لسهولة الاستخدام) -->
    <div id="touch-controls" class="absolute bottom-3 left-3 right-3 z-20 flex items-end justify-between pointer-events-none max-w-5xl mx-auto">
        <!-- أزرار الاتجاه يمين ويسار (مرتبة بشكل مريح للإبهام) -->
        <div class="flex items-center gap-3 pointer-events-auto">
            <button id="btn-right" aria-label="تحرك لليمين" class="touch-btn w-16 h-16 sm:w-18 sm:h-18 rounded-2xl flex items-center justify-center text-white text-2xl sm:text-3xl font-black">
                ▶
            </button>
            <button id="btn-left" aria-label="تحرك لليسار" class="touch-btn w-16 h-16 sm:w-18 sm:h-18 rounded-2xl flex items-center justify-center text-white text-2xl sm:text-3xl font-black">
                ◀
            </button>
        </div>

        <!-- زر القفز / النزول / التفاعل -->
        <div class="flex items-center gap-3 pointer-events-auto">
            <button id="btn-jump" aria-label="اقفز" class="touch-btn px-5 h-16 sm:h-18 rounded-2xl flex items-center justify-center gap-2 text-amber-300 text-lg sm:text-xl font-black">
                <span>اقفز</span>
                <span class="text-2xl">⬆️</span>
            </button>
        </div>
    </div>
</div>

<script>
/**
 * لعبة رحلة بطل رمضان - ملف HTML متكامل
 * المراحل:
 * 1. المشي نحو منصة الانطلاق والقفز إلى القمر -> ترحيب برمضان + آية + معلومة.
 * 2. النزول بالحبل المضيء من القمر إلى الأرض -> معلومة الصيام والأذان والإفطار.
 * 3. التوجه لمائدة الإفطار وتناول التمرة -> دعاء الإفطار ومعلومة السنة.
 * 4. تحدي بأسلوب ألعاب المغامرات (Crash Style) لتجاوز/هزيمة 3 عوائق تمثل مبطلات الصيام ومفسداته.
 * 5. الوصول لبوابة نهاية الشهر الفضيل -> آية ليلة القدر والاحتفال بالفوز.
 */

// ==================== 1. نظام الصوت التوليدي (Web Audio API) ====================
class SoundFX {
    constructor() {
        this.ctx = null;
        this.muted = false;
    }

    init() {
        if (!this.ctx) {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            if (AudioContext) {
                this.ctx = new AudioContext();
            }
        }
        if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume();
        }
    }

    playTone(freq, type, duration, vol = 0.15, slideFreq = null) {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideFreq) {
            osc.frequency.exponentialRampToValueAtTime(slideFreq, now + duration);
        }

        gain.gain.setValueAtTime(vol, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.start(now);
        osc.stop(now + duration);
    }

    jump() {
        this.playTone(280, 'sine', 0.22, 0.18, 620);
    }

    spring() {
        this.playTone(220, 'triangle', 0.45, 0.22, 880);
    }

    collect() {
        this.playTone(523.25, 'sine', 0.12, 0.16);
        setTimeout(() => this.playTone(783.99, 'sine', 0.2, 0.16), 90);
    }

    stomp() {
        this.playTone(180, 'square', 0.14, 0.15, 90);
        setTimeout(() => this.playTone(587.33, 'sine', 0.22, 0.18), 100);
    }

    bump() {
        this.playTone(160, 'sawtooth', 0.2, 0.14, 110);
    }

    cardOpen() {
        const notes = [440, 554.37, 659.25];
        notes.forEach((n, idx) => {
            setTimeout(() => this.playTone(n, 'sine', 0.25, 0.14), idx * 75);
        });
    }

    victory() {
        const fanfare = [523.25, 659.25, 783.99, 1046.5];
        fanfare.forEach((n, idx) => {
            setTimeout(() => this.playTone(n, 'triangle', 0.35, 0.2), idx * 120);
        });
    }
}

const sfx = new SoundFX();

// ==================== 2. تهيئة اللوحة والمتغيرات الأساسية ====================
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

let width = window.innerWidth;
let height = window.innerHeight;

function resizeCanvas() {
    width = window.innerWidth;
    height = window.innerHeight;
    canvas.width = width;
    canvas.height = height;
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

// حالة المدخلات (لوحة المفاتيح + اللمس)
const keys = {
    left: false,
    right: false,
    up: false,
    down: false
};

// ==================== 3. المحتوى التعليمي والقصصي لكل مرحلة ====================
const EDUCATIONAL_CARDS = {
    moonWelcome: {
        step: 1,
        badge: 'المرحلة الأولى • أهلاً برمضان',
        emoji: '🌙✨',
        title: 'مرحباً بك في شهر رمضان المبارك!',
        verse: '﴿ شَهْرُ رَمَضَانَ الَّذِي أُنزِلَ فِيهِ الْقُرْآنُ هُدًى لِّلنَّاسِ ﴾',
        body: 'برؤية الهلال يبدأ أجمل شهور السنة! في رمضان نصوم لله، ونقرأ القرآن، ونتعلم الصبر ومساعدة الآخرين. هل أنت مستعد للنزول بالحبل إلى الأرض لنبدأ رحلة الصيام؟',
        btnText: 'انزل بالحبل إلى الأرض 🪢'
    },
    earthFastingInfo: {
        step: 2,
        badge: 'المرحلة الثانية • وقت الصيام والإفطار',
        emoji: '🕌🌅',
        title: 'متى نصوم ومتى نفطر؟',
        verse: '﴿ وَكُلُوا وَاشْرَبُوا حَتَّىٰ يَتَبَيَّنَ لَكُمُ الْخَيْطُ الْأَبْيَضُ مِنَ الْخَيْطِ الْأَسْوَدِ مِنَ الْفَجْرِ ۖ ثُمَّ أَتِمُّوا الصِّيَامَ إِلَى اللَّيْلِ ﴾',
        body: 'نبدأ الصيام عند سماع أذان الفجر، ونمسك عن الطعام والشراب طوال النهار، وعندما يرتفع أذان المغرب يحين وقت الإفطار! ومن السُّنَّة أن نبدأ إفطارنا بتناول التمر والماء.',
        btnText: 'هيا إلى مائدة الإفطار 🌴'
    },
    iftarDateDua: {
        step: 3,
        badge: 'المرحلة الثالثة • سُنة الإفطار والدعاء',
        emoji: '🌴💧🤲',
        title: 'أحسنت! تناولت التمرة وقلت الدعاء',
        verse: '« ذَهَبَ الظَّمَأُ، وَابْتَلَّتِ الْعُرُوقُ، وَثَبَتَ الْأَجْرُ إِنْ شَاءَ اللَّهُ »',
        body: 'كان النبي ﷺ يفطر على رُطَبات أو تمرات، ويدعو بهذا الدعاء الجميل عند الإفطار. الآن بعد أن استعدت نشاطك، استعد لتحدي المغامرة لتتجنب مبطلات الصيام!',
        btnText: 'ابدأ تحدي الصيام ⚡'
    },
    challenge1: {
        step: 4,
        badge: 'تحدي الصيام (١ من ٣) • مبطلات الصيام',
        emoji: '🍔🚫',
        title: 'تجاوزت وحش الأكل والشرب في النهار!',
        verse: '« مَنْ نَسِيَ وَهُوَ صَائِمٌ، فَأَكَلَ أَوْ شَرِبَ، فَلْيُتِمَّ صَوْمَهُ، فَإِنَّمَا أَطْعَمَهُ اللَّهُ وَسَقَاهُ »',
        body: 'معلومة مهمة: الأكل أو الشرب عمداً في نهار رمضان يبطل الصيام. أما إذا أكل الصائم أو شرب ناسياً، فصيامه صحيح ويكمل صومه ولا شيء عليه!',
        btnText: 'تابع التحدي الثاني 🏃‍♂️'
    },
    challenge2: {
        step: 4,
        badge: 'تحدي الصيام (٢ من ٣) • أخلاق الصائم',
        emoji: '😤❄️',
        title: 'تغلبت على وحش الغضب والكلام السيء!',
        verse: '« فَإِذَا كَانَ يَوْمُ صَوْمِ أَحَدِكُمْ فَلَا يَرْفُثْ وَلَا يَصْخَبْ، فَإِنْ سَابَّهُ أَحَدٌ أَوْ قَاتَلَهُ فَلْيَقُلْ: إِنِّي امْرُؤٌ صَائِمٌ »',
        body: 'الصيام ليس عن الطعام فقط، بل نصوم بألسنتنا وأخلاقنا! الصائم يحافظ على هدوئه، ولا يغضب أو يتلفظ بكلام سيء، ويقول بابتسامة: إني صائم.',
        btnText: 'تابع التحدي الأخير ⚡'
    },
    challenge3: {
        step: 4,
        badge: 'تحدي الصيام (٣ من ٣) • استثمار الوقت',
        emoji: '📱⏰',
        title: 'هزمت وحش الكسل وتضييع الوقت!',
        verse: '« اغْتَنِمْ خَمْسًا قَبْلَ خَمْسٍ: شَبَابَكَ قَبْلَ هَرَمِكَ... وَفَرَاغَكَ قَبْلَ شُغْلِكَ »',
        body: 'وقت رمضان ثمين جداً! البطل الصائم لا يضيع نهاره وليله في الكسل أو الألعاب الطويلة، بل يوازن بين الصلاة، قراءة القرآن، مساعدة والديه، واللعب المفيد.',
        btnText: 'انطلق نحو نهاية الشهر ✨'
    },
    finaleLaylatAlQadr: {
        step: 5,
        badge: 'المرحلة الخامسة • ختام الشهر وليلة القدر',
        emoji: '🌟🕌🎉',
        title: 'مبارك يا بطل! وصلت إلى ليلة القدر ونهاية الشهر',
        verse: '﴿ لَيْلَةُ الْقَدْرِ خَيْرٌ مِّنْ أَلْفِ شَهْرٍ ﴾',
        body: 'في العشر الأواخر من رمضان ليلة عظيمة هي ليلة القدر، العبادة فيها خير من عبادة ألف شهر! وهكذا أتممت رحلة رمضان بالعلم والعمل الصالح استعداداً لفرحة عيد الفطر المبارك.',
        btnText: 'العب الرحلة مرة أخرى 🔄'
    }
};

// ==================== 4. حالة اللعبة والعناصر ====================
const gameState = {
    started: false,
    paused: false,
    stage: 1, // 1: القمر، 2: الحبل، 3: الإفطار، 4: التحديات، 5: النهاية
    stars: 0,
    cameraX: 0,
    worldWidth: 4600,
    groundY: 0, // يُحسب ديناميكياً حسب ارتفاع الشاشة
    ropeProgress: 0, // من 0 (عند القمر) إلى 1 (على الأرض)
    descendingRope: false,
    celebrationParticles: [],
    floatingTexts: []
};

// شخصية الطفل البطل
const player = {
    x: 90,
    y: 0,
    w: 44,
    h: 58,
    vx: 0,
    vy: 0,
    speed: 5.2,
    jumpPower: -13.5,
    onGround: false,
    facing: 1, // 1 يمين، -1 يسار
    animFrame: 0,
    invincibleTimer: 0
};

// مواقع المعالم الرئيسية في العالم
let worldObjects = {};

function setupWorld() {
    gameState.groundY = Math.max(height - 135, height * 0.72);
    const gY = gameState.groundY;

    gameState.started = true;
    gameState.paused = false;
    gameState.stage = 1;
    gameState.stars = 0;
    gameState.cameraX = 0;
    gameState.ropeProgress = 0;
    gameState.descendingRope = false;
    gameState.celebrationParticles = [];
    gameState.floatingTexts = [];

    player.x = 80;
    player.y = gY - player.h;
    player.vx = 0;
    player.vy = 0;
    player.onGround = true;
    player.facing = 1;
    player.invincibleTimer = 0;

    // تعريف جميع عناصر المراحل الخمس
    worldObjects = {
        // المرحلة 1: منصة القفز + القمر الكبير
        springPad: { x: 460, y: gY - 18, w: 68, h: 18, bounceAnim: 0 },
        moon: { x: 640, y: Math.max(130, gY - 260), r: 62, reached: false },

        // المرحلة 2: الحبل الممتد من القمر إلى الأرض
        rope: { x: 640, topY: Math.max(190, gY - 200), bottomY: gY - player.h },

        // المرحلة 3: مائدة الإفطار والتمرة
        iftarTable: { x: 1120, y: gY - 46, w: 120, h: 46, eaten: false },

        // نجوم تشجيعية قابلة للجمع في الطريق
        collectibles: [
            { x: 240, y: gY - 45, collected: false },
            { x: 360, y: gY - 85, collected: false },
            { x: 860, y: gY - 45, collected: false },
            { x: 990, y: gY - 75, collected: false },
            { x: 1450, y: gY - 90, collected: false },
            { x: 2150, y: gY - 100, collected: false },
            { x: 2850, y: gY - 95, collected: false },
            { x: 3450, y: gY - 60, collected: false }
        ],

        // منصات صغيرة بأسلوب Crash Bandicoot في المرحلة 4
        platforms: [
            { x: 1560, y: gY - 75, w: 110, h: 18 },
            { x: 2260, y: gY - 80, w: 110, h: 18 },
            { x: 2960, y: gY - 75, w: 110, h: 18 }
        ],

        // المرحلة 4: الوحوش الكرتونية التي تمثل مبطلات ومفسدات الصيام
        enemies: [
            {
                id: 'challenge1',
                name: 'الأكل في النهار',
                emoji: '🍔',
                x: 1750,
                startX: 1680,
                endX: 1920,
                y: gY - 52,
                w: 52,
                h: 52,
                vx: 1.8,
                defeated: false
            },
            {
                id: 'challenge2',
                name: 'الغضب والكلام السيء',
                emoji: '😤',
                x: 2460,
                startX: 2380,
                endX: 2640,
                y: gY - 52,
                w: 52,
                h: 52,
                vx: -2.1,
                defeated: false
            },
            {
                id: 'challenge3',
                name: 'الكسل وتضييع الوقت',
                emoji: '🦥',
                x: 3160,
                startX: 3080,
                endX: 3340,
                y: gY - 52,
                w: 52,
                h: 52,
                vx: 2.3,
                defeated: false
            }
        ],

        // المرحلة 5: بوابة نهاية الشهر الفضيل وليلة القدر
        finaleArch: { x: 3720, y: gY - 190, w: 160, h: 190, reached: false }
    };

    updateHUD();
}

// ==================== 5. تحديث الواجهة والبطاقات ====================
const starCountEl = document.getElementById('star-count');
const missionBannerEl = document.getElementById('mission-banner');
const infoModal = document.getElementById('info-modal');
const modalBadge = document.getElementById('modal-badge');
const modalEmoji = document.getElementById('modal-emoji');
const modalTitle = document.getElementById('modal-title');
const modalVerseBox = document.getElementById('modal-verse-box');
const modalVerse = document.getElementById('modal-verse');
const modalBody = document.getElementById('modal-body');
const modalActionBtn = document.getElementById('modal-action-btn');

let currentModalCallback = null;

function updateHUD() {
    starCountEl.textContent = gameState.stars;

    // تحديث شريط المراحل الخمس
    for (let i = 1; i <= 5; i++) {
        const pill = document.getElementById(`step-${i}`);
        if (i === gameState.stage) {
            pill.className = 'stage-pill flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs sm:text-sm font-black bg-amber-400 text-slate-950 shadow';
        } else if (i < gameState.stage) {
            pill.className = 'stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold bg-emerald-500/30 text-emerald-300 border border-emerald-400/40';
        } else {
            pill.className = 'stage-pill flex items-center gap-1 px-2 py-0.5 rounded-full text-xs sm:text-sm font-bold text-slate-400';
        }
    }

    // تحديث نص المهمة العلوية
    const missions = {
        1: 'امشِ نحو منصة القفز المضيئة واقفز إلى القمر! 🌙',
        2: 'انزل بالحبل الذهبي من القمر إلى أرض رمضان! 🪢',
        3: 'تقدم نحو مائدة الإفطار لتناول التمرة والدعاء! 🌴',
        4: 'اقفز فوق مبطلات الصيام لتتجاوزها وتتعلم أحكامها! ⚡',
        5: 'تقدم نحو بوابة ليلة القدر المضيئة في نهاية الطريق! ✨'
    };
    missionBannerEl.textContent = missions[gameState.stage] || '';
}

function showCard(cardKey, onCloseCallback) {
    const data = EDUCATIONAL_CARDS[cardKey];
    if (!data) return;

    gameState.paused = true;
    keys.left = false;
    keys.right = false;
    keys.up = false;

    sfx.cardOpen();

    modalBadge.textContent = data.badge;
    modalEmoji.textContent = data.emoji;
    modalTitle.textContent = data.title;

    if (data.verse) {
        modalVerseBox.classList.remove('hidden');
        modalVerse.textContent = data.verse;
    } else {
        modalVerseBox.classList.add('hidden');
    }

    modalBody.textContent = data.body;
    modalActionBtn.textContent = data.btnText;

    currentModalCallback = onCloseCallback;
    infoModal.classList.remove('hidden');
}

modalActionBtn.addEventListener('click', () => {
    infoModal.classList.add('hidden');
    gameState.paused = false;
    if (typeof currentModalCallback === 'function') {
        const cb = currentModalCallback;
        currentModalCallback = null;
        cb();
    }
});

// ==================== 6. تأثيرات بصرية مساعدة (جزيئات ونصوص عائمة) ====================
function spawnParticles(x, y, color, count = 18) {
    for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + Math.random() * 0.4;
        const speed = 2 + Math.random() * 4.5;
        gameState.celebrationParticles.push({
            x,
            y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed - 1.5,
            size: 3 + Math.random() * 4,
            color,
            life: 1.0
        });
    }
}

function spawnFloatingText(x, y, text, color = '#fde047') {
    gameState.floatingTexts.push({
        x,
        y,
        text,
        color,
        life: 1.0
    });
}

// ==================== 7. منطق التحديث والفيزياء (Update Loop) ====================
function update() {
    if (!gameState.started || gameState.paused) return;

    const gY = gameState.groundY;
    const gravity = 0.62;

    if (player.invincibleTimer > 0) player.invincibleTimer--;

    // --- الحالة الخاصة بالمرحلة 2: النزول بالحبل من القمر إلى الأرض ---
    if (gameState.stage === 2 && gameState.descendingRope) {
        const rope = worldObjects.rope;
        player.x = rope.x - player.w / 2;
        gameState.ropeProgress += 0.011; // نزول سلس وواضح للطفل
        player.y = rope.topY + (rope.bottomY - rope.topY) * Math.min(1, gameState.ropeProgress);
        player.animFrame += 0.15;

        // تتبع الكاميرا
        gameState.cameraX += ((player.x - width * 0.35) - gameState.cameraX) * 0.1;
        gameState.cameraX = Math.max(0, Math.min(gameState.worldWidth - width, gameState.cameraX));

        if (gameState.ropeProgress >= 1) {
            gameState.descendingRope = false;
            player.y = gY - player.h;
            player.onGround = true;
            spawnParticles(player.x + player.w / 2, player.y + player.h, '#34d399', 22);
            showCard('earthFastingInfo', () => {
                gameState.stage = 3;
                updateHUD();
            });
        }
        return;
    }

    // --- الحركة الأفقية للاعب ---
    if (keys.left) {
        player.vx = -player.speed;
        player.facing = -1;
        player.animFrame += 0.22;
    } else if (keys.right) {
        player.vx = player.speed;
        player.facing = 1;
        player.animFrame += 0.22;
    } else {
        player.vx *= 0.78;
        if (Math.abs(player.vx) < 0.2) player.vx = 0;
    }

    // --- القفز ---
    if (keys.up && player.onGround) {
        player.vy = player.jumpPower;
        player.onGround = false;
        sfx.jump();
        spawnParticles(player.x + player.w / 2, player.y + player.h, '#93c5fd', 8);
    }

    // تطبيق الجاذبية والحركة
    player.vy += gravity;
    player.x += player.vx;
    player.y += player.vy;

    // حدود العالم
    if (player.x < 20) player.x = 20;
    if (player.x > gameState.worldWidth - player.w - 40) {
        player.x = gameState.worldWidth - player.w - 40;
    }

    // التصادم مع الأرض الرئيسية
    player.onGround = false;
    if (player.y + player.h >= gY) {
        player.y = gY - player.h;
        player.vy = 0;
        player.onGround = true;
    }

    // التصادم مع المنصات المرتفعة في مرحلة التحدي
    if (gameState.stage >= 4) {
        for (const plat of worldObjects.platforms) {
            if (
                player.vy >= 0 &&
                player.x + player.w * 0.75 > plat.x &&
                player.x + player.w * 0.25 < plat.x + plat.w &&
                player.y + player.h >= plat.y &&
                player.y + player.h <= plat.y + plat.h + 14
            ) {
                player.y = plat.y - player.h;
                player.vy = 0;
                player.onGround = true;
            }
        }
    }

    // --- تفاعل المرحلة 1: منصة الانطلاق والقفز إلى القمر ---
    const pad = worldObjects.springPad;
    if (pad.bounceAnim > 0) pad.bounceAnim -= 0.08;

    if (
        gameState.stage === 1 &&
        player.vy >= 0 &&
        player.x + player.w > pad.x &&
        player.x < pad.x + pad.w &&
        player.y + player.h >= pad.y &&
        player.y + player.h <= pad.y + pad.h + 16
    ) {
        // قفزة صاروخية نحو القمر!
        player.vy = -18.5;
        player.vx = 4.6;
        player.onGround = false;
        pad.bounceAnim = 1;
        sfx.spring();
        spawnParticles(pad.x + pad.w / 2, pad.y, '#fbbf24', 24);
        spawnFloatingText(pad.x, pad.y - 30, 'انطلاق نحو القمر! 🚀');
    }

    const moon = worldObjects.moon;
    if (gameState.stage === 1 && !moon.reached) {
        const dx = (player.x + player.w / 2) - moon.x;
        const dy = (player.y + player.h / 2) - moon.y;
        const dist = Math.hypot(dx, dy);
        if (dist < moon.r + 36) {
            moon.reached = true;
            gameState.stars += 5;
            updateHUD();
            spawnParticles(moon.x, moon.y, '#fde047', 32);
            showCard('moonWelcome', () => {
                gameState.stage = 2;
                gameState.descendingRope = true;
                gameState.ropeProgress = 0;
                updateHUD();
            });
        }
    }

    // --- تفاعل المرحلة 3: مائدة الإفطار وتناول التمرة ---
    const table = worldObjects.iftarTable;
    if (gameState.stage === 3 && !table.eaten) {
        if (
            player.x + player.w > table.x - 10 &&
            player.x < table.x + table.w + 10 &&
            player.y + player.h >= table.y - 20
        ) {
            table.eaten = true;
            gameState.stars += 5;
            sfx.collect();
            updateHUD();
            spawnParticles(table.x + table.w / 2, table.y, '#f59e0b', 28);
            showCard('iftarDateDua', () => {
                gameState.stage = 4;
                updateHUD();
            });
        }
    }

    // --- تفاعل المرحلة 4: تحدي مبطلات ومفسدات الصيام (بأسلوب Crash Bandicoot) ---
    if (gameState.stage === 4) {
        let allDefeated = true;
        for (const enemy of worldObjects.enemies) {
            if (enemy.defeated) continue;
            allDefeated = false;

            // حركة الوحش الكرتوني ذهاباً وإياباً
            enemy.x += enemy.vx;
            if (enemy.x <= enemy.startX || enemy.x + enemy.w >= enemy.endX) {
                enemy.vx *= -1;
            }

            // فحص التصادم مع اللاعب
            const overlapX = player.x + player.w - 8 > enemy.x && player.x + 8 < enemy.x + enemy.w;
            const overlapY = player.y + player.h > enemy.y && player.y < enemy.y + enemy.h;

            if (overlapX && overlapY) {
                // إذا قفز الطفل فوق الوحش من الأعلى (أسلوب كراش) -> يهزمه!
                const isStomping = player.vy > 0 && (player.y + player.h - player.vy) <= enemy.y + 24;
                if (isStomping) {
                    enemy.defeated = true;
                    player.vy = -11; // ارتداد لطيف للأعلى
                    gameState.stars += 5;
                    sfx.stomp();
                    updateHUD();
                    spawnParticles(enemy.x + enemy.w / 2, enemy.y + enemy.h / 2, '#a78bfa', 26);

                    // التحقق هل هُزمت جميع الوحوش الثلاثة؟
                    const remaining = worldObjects.enemies.filter(e => !e.defeated).length;
                    showCard(enemy.id, () => {
                        if (remaining === 0) {
                            gameState.stage = 5;
                            updateHUD();
                        }
                    });
                } else if (player.invincibleTimer === 0) {
                    // لمسة جانبية: ارتداد لطيف وتنبيه ودي بدون خسارة محبطة للأطفال
                    player.invincibleTimer = 55;
                    player.vy = -8.5;
                    player.vx = player.x < enemy.x ? -7.5 : 7.5;
                    sfx.bump();
                    spawnFloatingText(player.x, player.y - 20, 'انتبه! اقفز فوقه لتتجاوزه ⬆️', '#fca5a5');
                }
            }
        }
        if (allDefeated && gameState.stage === 4) {
            gameState.stage = 5;
            updateHUD();
        }
    }

    // --- تفاعل المرحلة 5: الوصول لبوابة ليلة القدر ونهاية الشهر ---
    const arch = worldObjects.finaleArch;
    if (gameState.stage === 5 && !arch.reached) {
        if (player.x + player.w > arch.x + 35) {
            arch.reached = true;
            gameState.stars += 10;
            sfx.victory();
            updateHUD();
            spawnParticles(arch.x + arch.w / 2, arch.y + 60, '#fde047', 45);
            showCard('finaleLaylatAlQadr', () => {
                // إعادة تشغيل اللعبة من البداية عند الضغط على "العب مرة أخرى"
                setupWorld();
            });
        }
    }

    // --- جمع النجوم الذهبية في الطريق ---
    for (const star of worldObjects.collectibles) {
        if (!star.collected) {
            const dx = (player.x + player.w / 2) - star.x;
            const dy = (player.y + player.h / 2) - star.y;
            if (Math.hypot(dx, dy) < 38) {
                star.collected = true;
                gameState.stars += 1;
                sfx.collect();
                updateHUD();
                spawnParticles(star.x, star.y, '#fde047', 12);
                spawnFloatingText(star.x - 10, star.y - 15, '+1 ⭐');
            }
        }
    }

    // --- تحديث الجزيئات والنصوص العائمة ---
    for (let i = gameState.celebrationParticles.length - 1; i >= 0; i--) {
        const p = gameState.celebrationParticles[i];
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.12;
        p.life -= 0.025;
        if (p.life <= 0) gameState.celebrationParticles.splice(i, 1);
    }

    for (let i = gameState.floatingTexts.length - 1; i >= 0; i--) {
        const ft = gameState.floatingTexts[i];
        ft.y -= 1.1;
        ft.life -= 0.02;
        if (ft.life <= 0) gameState.floatingTexts.splice(i, 1);
    }

    // --- حركة الكاميرا السلسة ---
    const targetCamX = player.x - width * 0.35;
    gameState.cameraX += (targetCamX - gameState.cameraX) * 0.1;
    gameState.cameraX = Math.max(0, Math.min(gameState.worldWidth - width, gameState.cameraX));
}

// ==================== 8. الرسم البصري الجذاب (Render Loop) ====================
// توليد نجوم خلفية ثابتة لتتلألأ في سماء الليل
const bgStars = Array.from({ length: 75 }, (_, i) => ({
    x: (i * 197) % 2000,
    y: (i * 89) % 420,
    r: (i % 3) + 1.2,
    phase: i * 0.7
}));

function drawBackground() {
    // تدرج سماء الليل الرمضانية
    const skyGrad = ctx.createLinearGradient(0, 0, 0, height);
    skyGrad.addColorStop(0, '#070b24');
    skyGrad.addColorStop(0.55, '#131c4e');
    skyGrad.addColorStop(1, '#1e1b4b');
    ctx.fillStyle = skyGrad;
    ctx.fillRect(0, 0, width, height);

    // النجوم المتلألئة في السماء (Parallax)
    const time = Date.now() * 0.003;
    bgStars.forEach(s => {
        const screenX = ((s.x - gameState.cameraX * 0.18) % width + width) % width;
        const alpha = 0.45 + 0.55 * Math.sin(time + s.phase);
        ctx.fillStyle = `rgba(254, 240, 138, ${alpha})`;
        ctx.beginPath();
        ctx.arc(screenX, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
    });

    // تلال وكثبان رملية بعيدة (Parallax)
    ctx.fillStyle = '#171842';
    ctx.beginPath();
    ctx.moveTo(0, height);
    for (let x = 0; x <= width + 100; x += 80) {
        const worldHillX = x + gameState.cameraX * 0.35;
        const hillY = gameState.groundY - 55 - Math.sin(worldHillX * 0.004) * 35;
        ctx.lineTo(x, hillY);
    }
    ctx.lineTo(width, height);
    ctx.closePath();
    ctx.fill();

    // الأرضية الرملية الدافئة + شريط عشبي/زخرفي علوي
    const gY = gameState.groundY;
    const groundGrad = ctx.createLinearGradient(0, gY, 0, height);
    groundGrad.addColorStop(0, '#d97706');
    groundGrad.addColorStop(0.25, '#92400e');
    groundGrad.addColorStop(1, '#451a03');
    ctx.fillStyle = groundGrad;
    ctx.fillRect(0, gY, width, height - gY);

    // شريط علوي ذهبي مزخرف للأرض
    ctx.fillStyle = '#fbbf24';
    ctx.fillRect(0, gY, width, 7);
}

function drawLantern(x, y, scale = 1) {
    ctx.save();
    ctx.translate(x, y);
    ctx.scale(scale, scale);

    // خيط التعليق
    ctx.strokeStyle = '#fde047';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, -18);
    ctx.lineTo(0, 0);
    ctx.stroke();

    // هالة ضوء الفانوس
    const glow = ctx.createRadialGradient(0, 16, 2, 0, 16, 30);
    glow.addColorStop(0, 'rgba(253, 224, 71, 0.55)');
    glow.addColorStop(1, 'rgba(253, 224, 71, 0)');
    ctx.fillStyle = glow;
    ctx.beginPath();
    ctx.arc(0, 16, 30, 0, Math.PI * 2);
    ctx.fill();

    // جسم الفانوس
    ctx.fillStyle = '#f59e0b';
    ctx.beginPath();
    ctx.moveTo(-8, 4);
    ctx.lineTo(8, 4);
    ctx.lineTo(12, 16);
    ctx.lineTo(7, 28);
    ctx.lineTo(-7, 28);
    ctx.lineTo(-12, 16);
    ctx.closePath();
    ctx.fill();

    // قلب الفانوس المضيء
    ctx.fillStyle = '#fef9c3';
    ctx.fillRect(-5, 9, 10, 14);

    ctx.restore();
}

function drawPlayer(p) {
    ctx.save();
    // وميض خفيف عند الحماية المؤقتة
    if (p.invincibleTimer > 0 && Math.floor(p.invincibleTimer / 4) % 2 === 0) {
        ctx.globalAlpha = 0.5;
    }

    const centerX = p.x + p.w / 2;
    const centerY = p.y + p.h / 2;
    ctx.translate(centerX, centerY);
    ctx.scale(p.facing, 1);

    const walkOffset = p.onGround && Math.abs(p.vx) > 0.4 ? Math.sin(p.animFrame) * 5 : 0;

    // الأرجل
    ctx.fillStyle = '#1e293b';
    ctx.beginPath();
    ctx.roundRect(-11, 14 + walkOffset, 8, 14, 4);
    ctx.roundRect(3, 14 - walkOffset, 8, 14, 4);
    ctx.fill();

    // الثوب العربي الأبيض الأنيق
    ctx.fillStyle = '#f8fafc';
    ctx.beginPath();
    ctx.roundRect(-15, -6, 30, 25, 8);
    ctx.fill();

    // سديري (سترة) رمضاني مطرز باللون الأخضر والذهبي
    ctx.fillStyle = '#059669';
    ctx.beginPath();
    ctx.roundRect(-14, -6, 11, 20, 4);
    ctx.roundRect(3, -6, 11, 20, 4);
    ctx.fill();

    // الرأس
    ctx.fillStyle = '#fed7aa';
    ctx.beginPath();
    ctx.arc(0, -16, 13, 0, Math.PI * 2);
    ctx.fill();

    // الطاقية الرمضانية البيضاء
    ctx.fillStyle = '#ffffff';
    ctx.beginPath();
    ctx.arc(0, -20, 12.5, Math.PI, 0);
    ctx.fill();
    ctx.strokeStyle = '#fbbf24';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(-12, -20);
    ctx.lineTo(12, -20);
    ctx.stroke();

    // العين والابتسامة
    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.arc(5, -17, 2.2, 0, Math.PI * 2);
    ctx.fill();

    ctx.strokeStyle = '#9a3412';
    ctx.lineWidth = 1.8;
    ctx.beginPath();
    ctx.arc(4, -13, 4, 0.1 * Math.PI, 0.85 * Math.PI);
    ctx.stroke();

    ctx.restore();
}

function drawWorld() {
    if (!gameState.started) return;

    drawBackground();

    ctx.save();
    ctx.translate(-gameState.cameraX, 0);

    const gY = gameState.groundY;

    // 1. فوانيس تزيينية على طول الطريق
    for (let lx = 200; lx < gameState.worldWidth - 150; lx += 380) {
        // عمود الفانوس
        ctx.fillStyle = '#334155';
        ctx.fillRect(lx - 2, gY - 95, 4, 95);
        drawLantern(lx, gY - 92, 0.85);
    }

    // 2. رسم الحبل الذهبي بين القمر والأرض (يظهر بقوة في المرحلة 1 و 2)
    const rope = worldObjects.rope;
    ctx.save();
    ctx.strokeStyle = gameState.stage >= 2 ? '#fbbf24' : 'rgba(251, 191, 36, 0.35)';
    ctx.lineWidth = 6;
    ctx.setLineDash([10, 6]);
    ctx.beginPath();
    ctx.moveTo(rope.x, rope.topY);
    ctx.lineTo(rope.x, gY);
    ctx.stroke();
    ctx.restore();

    // 3. رسم القمر الكبير المبتسم (المرحلة 1)
    const moon = worldObjects.moon;
    ctx.save();
    const moonGlow = ctx.createRadialGradient(moon.x, moon.y, moon.r * 0.4, moon.x, moon.y, moon.r * 1.9);
    moonGlow.addColorStop(0, 'rgba(253, 224, 71, 0.65)');
    moonGlow.addColorStop(1, 'rgba(253, 224, 71, 0)');
    ctx.fillStyle = moonGlow;
    ctx.beginPath();
    ctx.arc(moon.x, moon.y, moon.r * 1.9, 0, Math.PI * 2);
    ctx.fill();

    // قرص القمر الذهبي
    ctx.fillStyle = '#fde047';
    ctx.beginPath();
    ctx.arc(moon.x, moon.y, moon.r, 0, Math.PI * 2);
    ctx.fill();

    // ملامح القمر اللطيفة
    ctx.fillStyle = '#854d0e';
    ctx.beginPath();
    ctx.arc(moon.x - 16, moon.y - 8, 4.5, 0, Math.PI * 2);
    ctx.arc(moon.x + 16, moon.y - 8, 4.5, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = '#854d0e';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.arc(moon.x, moon.y + 4, 16, 0.15 * Math.PI, 0.85 * Math.PI);
    ctx.stroke();

    // لافتة فوق القمر
    ctx.fillStyle = '#fef08a';
    ctx.font = 'bold 15px Cairo';
    ctx.textAlign = 'center';
    ctx.fillText('قمر رمضان 🌙', moon.x, moon.y - moon.r - 14);
    ctx.restore();

    // 4. منصة القفز المضيئة تحت القمر
    const pad = worldObjects.springPad;
    const bounceOffset = Math.sin(pad.bounceAnim * Math.PI) * 10;
    ctx.fillStyle = '#f59e0b';
    ctx.beginPath();
    ctx.roundRect(pad.x, pad.y - bounceOffset, pad.w, pad.h + bounceOffset, 8);
    ctx.fill();
    ctx.fillStyle = '#fef08a';
    ctx.font = 'bold 13px Cairo';
    ctx.textAlign = 'center';
    ctx.fillText('اقفز هنا ⬆️', pad.x + pad.w / 2, pad.y - 10 - bounceOffset);

    // 5. مائدة الإفطار والتمرة (المرحلة 3)
    const table = worldObjects.iftarTable;
    ctx.save();
    // أرجل الطاولة
    ctx.fillStyle = '#78350f';
    ctx.fillRect(table.x + 12, table.y + 12, 10, table.h - 12);
    ctx.fillRect(table.x + table.w - 22, table.y + 12, 10, table.h - 12);
    // سطح الطاولة
    ctx.fillStyle = '#b45309';
    ctx.beginPath();
    ctx.roundRect(table.x, table.y, table.w, 14, 6);
    ctx.fill();

    // طبق التمر والماء
    ctx.font = '28px sans-serif';
    ctx.textAlign = 'center';
    if (!table.eaten) {
        ctx.fillText('🌴💧', table.x + table.w / 2, table.y - 6);
        ctx.fillStyle = '#6ee7b7';
        ctx.font = 'bold 14px Cairo';
        ctx.fillText('مائدة الإفطار (تناول التمرة)', table.x + table.w / 2, table.y - 38);
    } else {
        ctx.fillText('✨🍽️✨', table.x + table.w / 2, table.y - 6);
    }
    ctx.restore();

    // 6. المنصات المرتفعة في المرحلة 4
    for (const plat of worldObjects.platforms) {
        ctx.fillStyle = '#4f46e5';
        ctx.strokeStyle = '#fbbf24';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.roundRect(plat.x, plat.y, plat.w, plat.h, 8);
        ctx.fill();
        ctx.stroke();
    }

    // 7. وحوش تحدي مبطلات الصيام (المرحلة 4)
    for (const enemy of worldObjects.enemies) {
        if (enemy.defeated) continue;
        ctx.save();
        const wobble = Math.sin(Date.now() * 0.01) * 3;
        // هالة حمراء خفيفة حول العائق
        ctx.fillStyle = 'rgba(239, 68, 68, 0.25)';
        ctx.beginPath();
        ctx.arc(enemy.x + enemy.w / 2, enemy.y + enemy.h / 2, 32, 0, Math.PI * 2);
        ctx.fill();

        ctx.font = '40px sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText(enemy.emoji, enemy.x + enemy.w / 2, enemy.y + enemy.h - 8 + wobble);

        // اسم المبطل فوقه
        ctx.fillStyle = '#fca5a5';
        ctx.font = 'bold 13px Cairo';
        ctx.fillText(enemy.name, enemy.x + enemy.w / 2, enemy.y - 12);
        ctx.restore();
    }

    // 8. بوابة نهاية الشهر وليلة القدر (المرحلة 5)
    const arch = worldObjects.finaleArch;
    ctx.save();
    // أعمدة البوابة الذهبية
    ctx.fillStyle = '#047857';
    ctx.strokeStyle = '#fbbf24';
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.roundRect(arch.x, arch.y + 40, 24, arch.h - 40, 6);
    ctx.roundRect(arch.x + arch.w - 24, arch.y + 40, 24, arch.h - 40, 6);
    ctx.fill();
    ctx.stroke();

    // قبة/قوس البوابة العلوي
    ctx.fillStyle = '#065f46';
    ctx.beginPath();
    ctx.arc(arch.x + arch.w / 2, arch.y + 45, arch.w / 2, Math.PI, 0);
    ctx.fill();
    ctx.stroke();

    // هلال كبير أعلى البوابة
    ctx.font = '44px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('🌙✨', arch.x + arch.w / 2, arch.y - 14);
    ctx.fillStyle = '#fde047';
    ctx.font = 'bold 16px Cairo';
    ctx.fillText('بوابة ليلة القدر والعيد', arch.x + arch.w / 2, arch.y + 32);
    ctx.restore();

    // 9. النجوم التشجيعية القابلة للجمع
    const starPulse = Math.sin(Date.now() * 0.008) * 4;
    ctx.font = '24px sans-serif';
    ctx.textAlign = 'center';
    for (const star of worldObjects.collectibles) {
        if (!star.collected) {
            ctx.fillText('⭐', star.x, star.y + starPulse);
        }
    }

    // 10. رسم الطفل البطل
    drawPlayer(player);

    // 11. رسم الجزيئات والنصوص العائمة
    for (const p of gameState.celebrationParticles) {
        ctx.globalAlpha = Math.max(0, p.life);
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fill();
    }
    ctx.globalAlpha = 1;

    for (const ft of gameState.floatingTexts) {
        ctx.globalAlpha = Math.max(0, ft.life);
        ctx.fillStyle = ft.color;
        ctx.font = 'bold 15px Cairo';
        ctx.textAlign = 'center';
        ctx.fillText(ft.text, ft.x, ft.y);
    }
    ctx.globalAlpha = 1;

    ctx.restore();
}

function gameLoop() {
    update();
    drawWorld();
    requestAnimationFrame(gameLoop);
}

// ==================== 9. ربط أزرار التحكم (لوحة المفاتيح + شاشة اللمس) ====================
window.addEventListener('keydown', (e) => {
    if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
    if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
    if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') {
        e.preventDefault();
        keys.up = true;
    }
});

window.addEventListener('keyup', (e) => {
    if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
    if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
    if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') keys.up = false;
});

function bindTouchButton(btnId, keyName) {
    const btn = document.getElementById(btnId);
    if (!btn) return;

    const press = (e) => {
        e.preventDefault();
        sfx.init();
        keys[keyName] = true;
        btn.classList.add('pressed');
    };
    const release = (e) => {
        e.preventDefault();
        keys[keyName] = false;
        btn.classList.remove('pressed');
    };

    btn.addEventListener('touchstart', press, { passive: false });
    btn.addEventListener('touchend', release, { passive: false });
    btn.addEventListener('touchcancel', release, { passive: false });
    btn.addEventListener('mousedown', press);
    btn.addEventListener('mouseup', release);
    btn.addEventListener('mouseleave', release);
}

bindTouchButton('btn-left', 'left');
bindTouchButton('btn-right', 'right');
bindTouchButton('btn-jump', 'up');

// زر تشغيل/كتم الصوت
const soundToggleBtn = document.getElementById('sound-toggle');
const soundIconEl = document.getElementById('sound-icon');
soundToggleBtn.addEventListener('click', () => {
    sfx.muted = !sfx.muted;
    soundIconEl.textContent = sfx.muted ? '🔇' : '🔊';
});

// زر بدء اللعبة من شاشة البداية
const startScreen = document.getElementById('start-screen');
const startBtn = document.getElementById('start-btn');
startBtn.addEventListener('click', () => {
    sfx.init();
    sfx.collect();
    startScreen.classList.add('hidden');
    setupWorld();
});

// بدء حلقة الرسم فور تحميل الصفحة
window.onload = function () {
    resizeCanvas();
    gameLoop();
};
</script>
</body>
</html>