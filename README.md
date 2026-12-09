<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>رحلة بطل رمضان الكبرى</title>
<style>
  :root {
    --bg-dark: #070d24;
    --bg-mid: #101c44;
    --gold: #ffd166;
    --gold-deep: #e09f1f;
    --teal: #2ec4b6;
    --coral: #ff595e;
    --purple: #7b2cbf;
    --card-bg: rgba(14, 24, 58, 0.94);
    --text: #f8fafc;
    --muted: #cbd5e1;
  }

  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at top, #17285e 0%, #091029 65%, #050816 100%);
    color: var(--text);
    font-family: "Segoe UI", Tahoma, Arial, sans-serif;
    overflow: hidden;
  }

  #app {
    position: relative;
    width: 100vw;
    height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* Top HUD */
  #hud {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 8px 14px;
    background: rgba(7, 13, 36, 0.88);
    border-bottom: 1px solid rgba(255, 209, 102, 0.25);
    z-index: 20;
  }

  .hud-group {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 5px 11px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.14);
    font-size: 13px;
    font-weight: 700;
  }

  .badge.gold {
    border-color: rgba(255, 209, 102, 0.5);
    color: var(--gold);
  }

  .btn {
    border: none;
    border-radius: 12px;
    padding: 7px 13px;
    font-family: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: transform 0.12s ease, opacity 0.15s ease, filter 0.15s ease;
    color: #091029;
    background: linear-gradient(135deg, #ffe08a, #f59e0b);
    box-shadow: 0 3px 10px rgba(245, 158, 11, 0.3);
  }

  .btn:hover { filter: brightness(1.06); }
  .btn:active { transform: scale(0.96); }

  .btn.secondary {
    background: rgba(255, 255, 255, 0.12);
    color: var(--text);
    border: 1px solid rgba(255, 255, 255, 0.22);
    box-shadow: none;
  }

  .btn.teal {
    background: linear-gradient(135deg, #5eead4, #14b8a6);
    color: #052024;
    box-shadow: 0 3px 10px rgba(20, 184, 166, 0.3);
  }

  .btn.purple {
    background: linear-gradient(135deg, #c084fc, #7e22ce);
    color: #fff;
    box-shadow: 0 3px 10px rgba(126, 34, 206, 0.35);
  }

  /* Main Stage Area */
  #stage-wrap {
    position: relative;
    flex: 1;
    width: 100%;
    overflow: hidden;
  }

  canvas#gameCanvas {
    display: block;
    width: 100%;
    height: 100%;
  }

  /* Interactive Mini-Stage Overlay (for Observatory, Market, Village, Finale) */
  #miniStage {
    display: none;
    position: absolute;
    inset: 0;
    padding: 16px;
    overflow-y: auto;
    background: linear-gradient(180deg, rgba(11, 20, 49, 0.96) 0%, rgba(6, 11, 28, 0.98) 100%);
    z-index: 15;
  }

  #miniStage.active {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
  }

  .panel {
    width: 100%;
    max-width: 820px;
    background: var(--card-bg);
    border: 1.5px solid rgba(255, 209, 102, 0.35);
    border-radius: 22px;
    padding: 20px;
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.55);
    margin: auto 0;
  }

  .panel-title {
    margin: 0 0 6px;
    font-size: 22px;
    color: var(--gold);
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .panel-sub {
    margin: 0 0 16px;
    color: var(--muted);
    font-size: 14px;
    line-height: 1.6;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 12px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
    gap: 12px;
  }

  .choice-card {
    background: rgba(255, 255, 255, 0.06);
    border: 1.5px solid rgba(255, 255, 255, 0.14);
    border-radius: 16px;
    padding: 14px;
    cursor: pointer;
    transition: transform 0.14s ease, border-color 0.14s ease, background 0.14s ease;
    text-align: right;
  }

  .choice-card:hover {
    transform: translateY(-2px);
    border-color: var(--gold);
    background: rgba(255, 209, 102, 0.1);
  }

  .choice-card.selected {
    border-color: var(--teal);
    background: rgba(46, 196, 182, 0.16);
  }

  .choice-card .icon {
    font-size: 28px;
    display: block;
    margin-bottom: 6px;
  }

  .choice-card .title {
    font-weight: 700;
    font-size: 15px;
    margin-bottom: 4px;
    color: #fff;
  }

  .choice-card .desc {
    font-size: 12.5px;
    color: var(--muted);
    line-height: 1.45;
  }

  /* Maze Grid for Village Neighbor Delivery */
  .maze-board {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
    max-width: 380px;
    margin: 12px auto;
    background: rgba(0,0,0,0.35);
    padding: 8px;
    border-radius: 14px;
    border: 1px solid rgba(255,255,255,0.12);
  }

  .maze-cell {
    aspect-ratio: 1;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 20px;
    background: rgba(255,255,255,0.06);
  }

  .maze-cell.wall {
    background: #334155;
  }

  .maze-cell.goal {
    background: rgba(46, 196, 182, 0.25);
    border: 1px dashed var(--teal);
  }

  /* Touch Controls for Mobile / Tablet */
  #touchControls {
    display: none;
    position: absolute;
    bottom: 12px;
    left: 12px;
    right: 12px;
    justify-content: space-between;
    align-items: flex-end;
    pointer-events: none;
    z-index: 12;
  }

  #touchControls.visible {
    display: flex;
  }

  .touch-pad {
    display: flex;
    gap: 10px;
    pointer-events: auto;
  }

  .touch-btn {
    width: 58px;
    height: 58px;
    border-radius: 18px;
    border: 1.5px solid rgba(255, 255, 255, 0.25);
    background: rgba(15, 26, 62, 0.78);
    color: #fff;
    font-size: 22px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    backdrop-filter: blur(6px);
  }

  .touch-btn:active {
    background: rgba(255, 209, 102, 0.35);
    transform: scale(0.94);
  }

  /* Modal (Info Cards, Questions, Start Menu, Album, Certificate) */
  #modalOverlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(4, 8, 20, 0.82);
    backdrop-filter: blur(5px);
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 40;
    overflow-y: auto;
  }

  #modalOverlay.open {
    display: flex;
  }

  .modal-box {
    width: 100%;
    max-width: 620px;
    max-height: 88vh;
    overflow-y: auto;
    background: linear-gradient(160deg, #13214f 0%, #09112b 100%);
    border: 2px solid rgba(255, 209, 102, 0.55);
    border-radius: 24px;
    padding: 22px;
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.7);
    animation: popIn 0.2s ease-out;
  }

  @keyframes popIn {
    from { opacity: 0; transform: scale(0.94); }
    to { opacity: 1; transform: scale(1); }
  }

  .modal-tag {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 999px;
    background: rgba(255, 209, 102, 0.16);
    color: var(--gold);
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .modal-title {
    margin: 0 0 10px;
    font-size: 21px;
    color: #fff;
  }

  .modal-body {
    font-size: 15px;
    line-height: 1.75;
    color: #e2e8f0;
    margin-bottom: 16px;
  }

  .quote-box {
    background: rgba(255, 209, 102, 0.1);
    border-right: 4px solid var(--gold);
    padding: 12px 14px;
    border-radius: 12px;
    margin: 12px 0;
    color: #fef3c7;
    font-weight: 700;
  }

  .option-btn {
    width: 100%;
    text-align: right;
    padding: 12px 14px;
    margin-bottom: 8px;
    border-radius: 14px;
    border: 1.5px solid rgba(255, 255, 255, 0.16);
    background: rgba(255, 255, 255, 0.06);
    color: #fff;
    font-family: inherit;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.14s ease;
  }

  .option-btn:hover {
    border-color: var(--gold);
    background: rgba(255, 209, 102, 0.14);
  }

  .option-btn.correct {
    border-color: #22c55e;
    background: rgba(34, 197, 94, 0.25);
  }

  .option-btn.wrong {
    border-color: #ef4444;
    background: rgba(239, 68, 68, 0.25);
  }

  .feedback-text {
    min-height: 22px;
    font-size: 13.5px;
    font-weight: 700;
    margin: 8px 0 12px;
  }

  .album-item {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 209, 102, 0.25);
    border-radius: 14px;
    padding: 12px;
    margin-bottom: 10px;
  }

  .album-item.locked {
    opacity: 0.45;
    border-style: dashed;
  }

  .modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    flex-wrap: wrap;
  }

  .toast {
    position: fixed;
    bottom: 84px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(16, 185, 129, 0.95);
    color: #042018;
    font-weight: 800;
    padding: 8px 16px;
    border-radius: 999px;
    font-size: 13px;
    z-index: 60;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
  }

  .toast.show { opacity: 1; }
</style>
</head>
<body>
<div id="app">
  <!-- Top Bar HUD -->
  <header id="hud">
    <div class="hud-group">
      <span class="badge gold" id="hudStage">المرحلة 1/6</span>
      <span class="badge" id="hudHearts">❤️❤️❤️</span>
      <span class="badge gold" id="hudStars">⭐ 0</span>
      <span class="badge" id="hudCards">🃏 0</span>
      <span class="badge" id="hudTimer">⏱️ 00:00</span>
    </div>
    <div class="hud-group">
      <button class="btn purple" id="btnAlbum">ألبوم البطاقات</button>
      <button class="btn secondary" id="btnSound">🔊 الصوت</button>
      <button class="btn secondary" id="btnMenu">القائمة</button>
    </div>
  </header>

  <!-- Main Game Viewport -->
  <main id="stage-wrap">
    <canvas id="gameCanvas"></canvas>

    <!-- Interactive Mini-Stage Overlay -->
    <section id="miniStage"></section>

    <!-- Mobile / Touch Controls -->
    <div id="touchControls">
      <div class="touch-pad">
        <button class="touch-btn" id="btnLeft">◀</button>
        <button class="touch-btn" id="btnRight">▶</button>
      </div>
      <div class="touch-pad">
        <button class="touch-btn" id="btnJump">⬆</button>
      </div>
    </div>
  </main>

  <!-- Modals -->
  <div id="modalOverlay">
    <div class="modal-box" id="modalBox"></div>
  </div>

  <div class="toast" id="toast"></div>
</div>

<script>
(() => {
  const STORAGE_KEY = "ramadan_grand_adventure_v1";

  // ===================== SOUND ENGINE (Web Audio API) =====================
  const Sound = (() => {
    let ctx = null;
    let enabled = true;

    function ensureCtx() {
      if (!ctx && (window.AudioContext || window.webkitAudioContext)) {
        ctx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (ctx && ctx.state === "suspended") {
        ctx.resume().catch(() => {});
      }
    }

    function playTone(freq, dur = 0.14, type = "sine", vol = 0.12, delay = 0) {
      if (!enabled) return;
      ensureCtx();
      if (!ctx) return;
      const now = ctx.currentTime + delay;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, now);
      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(vol, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + dur);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + dur + 0.02);
    }

    return {
      toggle() {
        enabled = !enabled;
        if (enabled) playTone(660, 0.12, "triangle", 0.12);
        return enabled;
      },
      isEnabled() { return enabled; },
      jump() { playTone(380, 0.14, "sine", 0.12); playTone(560, 0.12, "sine", 0.09, 0.06); },
      star() { playTone(740, 0.11, "triangle", 0.12); playTone(980, 0.16, "triangle", 0.12, 0.08); },
      hit() { playTone(210, 0.22, "sawtooth", 0.12); playTone(145, 0.24, "sawtooth", 0.1, 0.09); },
      win() {
        [523.25, 659.25, 783.99, 1046.5].forEach((n, idx) => {
          playTone(n, 0.18, "triangle", 0.13, idx * 0.1);
        });
      },
      drum(high = false) {
        playTone(high ? 320 : 150, 0.15, "sine", 0.22);
      }
    };
  })();

  // ===================== QUESTION & KNOWLEDGE BANK =====================
  const KNOWLEDGE_CARDS = [
    {
      id: "hilal_sighting",
      stage: "المرحلة 1: مرصد الهلال",
      title: "لماذا نراقب الهلال في رمضان؟",
      quote: "«صُومُوا لِرُؤْيَتِهِ وَأَفْطِرُوا لِرُؤْيَتِهِ» — متفق عليه",
      text: "الشهر الهجري يعتمد على القمر، ورؤية الهلال تعلن دخول شهر رمضان المبارك بكل فرحة واستعداد."
    },
    {
      id: "hijri_calendar",
      stage: "المرحلة 1: مرصد الهلال",
      title: "لماذا يتغير موعد رمضان كل سنة؟",
      text: "السنة الهجرية أقصر من السنة الميلادية بحوالي 11 يوماً، لذلك يزورنا رمضان في فصول مختلفة من السنة عبر الأعوام."
    },
    {
      id: "ramadan_quran",
      stage: "المرحلة 2: محطة القمر",
      title: "شهر القرآن والرحمة",
      quote: "«شَهْرُ رَمَضَانَ الَّذِي أُنزِلَ فِيهِ الْقُرْآنُ هُدًى لِّلنَّاسِ» — سورة البقرة: 185",
      text: "في رمضان نكثر من قراءة القرآن وتدبر معانيه، وتُفتح أبواب الرحمة والخير."
    },
    {
      id: "ramadan_gates",
      stage: "المرحلة 2: محطة القمر",
      title: "فضل الصيام في الحديث الشريف",
      quote: "«إِذَا جَاءَ رَمَضَانُ فُتِّحَتْ أَبْوَابُ الْجَنَّةِ» — متفق عليه",
      text: "الصيام يعوّدنا الصبر والأخلاق الجميلة، ويقرّبنا من الله بالطاعات."
    },
    {
      id: "iftar_time",
      stage: "المرحلة 3: سوق رمضان",
      title: "متى يبدأ وقت الإفطار وعلى أي أساس؟",
      text: "يبدأ الصيام من أذان الفجر الصادق وينتهي عند غروب الشمس وأذان المغرب؛ فنفطر مباشرة عند أذان المغرب."
    },
    {
      id: "start_with_dates",
      stage: "المرحلة 3: سوق رمضان",
      title: "بماذا نبدأ الإفطار ولماذا؟",
      quote: "كان النبي ﷺ يُفطر على رطبات أو تمرات، فإن لم يجد فحسوات من ماء.",
      text: "التمر والماء يعطيان الجسم طاقة سريعة وسهلة ولطيفة بعد ساعات الصيام قبل تناول الوجبة الرئيسية."
    },
    {
      id: "iftar_dua",
      stage: "المرحلة 3: سوق رمضان",
      title: "دعاء الإفطار بعد شرب الماء والتمر",
      quote: "«ذَهَبَ الظَّمَأُ وَابْتَلَّتِ الْعُرُوقُ وَثَبَتَ الْأَجْرُ إِنْ شَاءَ اللَّهُ» — رواه أبو داود",
      text: "نقول هذا الدعاء الجميل عند الإفطار اعترافاً بنعمة الله وشكرنا له على إتمام الصيام."
    },
    {
      id: "fast_eating_drinking",
      stage: "المرحلة 4: حارس الصيام",
      title: "الأكل والشرب عمداً في نهار رمضان",
      text: "الأكل أو الشرب عمداً أثناء الصيام يفسد الصوم؛ أما من أكل أو شرب ناسياً فصيامه صحيح ويتم صومه."
    },
    {
      id: "fast_anger",
      stage: "المرحلة 4: حارس الصيام",
      title: "الغضب والخصام وقت الصيام",
      quote: "«فَإِنْ سَابَّهُ أَحَدٌ أَوْ قَاتَلَهُ، فَلْيَقُلْ: إِنِّي امْرُؤٌ صَائِمٌ»",
      text: "الصائم يحفظ لسانه وأخلاقه ولا يغضب أو يشتم؛ فالصيام جُنّة (وقاية) من الخصام والأذى."
    },
    {
      id: "fast_laziness",
      stage: "المرحلة 4: حارس الصيام",
      title: "الكسل وتضييع الصلاة",
      text: "الصيام لا يعني الكسل عن الصلاة أو واجباتنا اليومية، بل هو وقت للنشاط الطيب والالتزام."
    },
    {
      id: "suhoor_blessing",
      stage: "المرحلة 5: قرية الخير",
      title: "بركة السحور قبل الفجر",
      quote: "«تَسَحَّرُوا فَإِنَّ فِي السَّحُورِ بَرَكَةً» — متفق عليه",
      text: "وجبة السحور تعين الصائم على النشاط والقوة خلال النهار، وفيها بركة وأجر."
    },
    {
      id: "laylat_al_qadr",
      stage: "المرحلة 6: ليلة القدر",
      title: "ليلة القدر خير من ألف شهر",
      quote: "«لَيْلَةُ الْقَدْرِ خَيْرٌ مِّنْ أَلْفِ شَهْرٍ * تَنَزَّلُ الْمَلَائِكَةُ وَالرُّوحُ فِيهَا» — سورة القدر",
      text: "في العشر الأواخر من رمضان نتحرى ليلة القدر المباركة بالدعاء والقرآن والعمل الصالح، لتختم رحلتنا بالخير والعيد."
    }
  ];

  const QUESTION_BANK = [
    {
      q: "متى يبدأ وقت الإفطار للصائم؟",
      opts: ["عند غروب الشمس وأذان المغرب", "عند أذان الظهر", "قبل أذان الفجر"],
      ans: 0,
      explain: "يبدأ الإفطار عند غروب الشمس وأذان المغرب بعد انتهاء وقت الصيام."
    },
    {
      q: "ماذا يقول الصائم إذا نسي وأكل أو شرب في نهار رمضان؟",
      opts: ["يتم صومه فالله أطعمه وسقاه", "يبطل صومه فوراً ويترك اللعب", "يأكل بقية اليوم"],
      ans: 0,
      explain: "من أكل أو شرب ناسياً فليتم صومه؛ فإنما أطعمه الله وسقاه."
    },
    {
      q: "ما هو الدعاء المستحب عند الإفطار؟",
      opts: ["ذهب الظمأ وابتلت العروق وثبت الأجر إن شاء الله", "سبحانك اللهم وبحمدك فقط", "الحمد لله الذي أطعمني هذا من غير حول مني"],
      ans: 0,
      explain: "هذا الدعاء ثابت عند الإفطار ويعبر عن زوال العطش وثبوت الأجر."
    },
    {
      q: "إذا ضايقك أحد وأنت صائم، ما التصرف الأفضل؟",
      opts: ["أتحلى بالهدوء وأقول: إني صائم", "أرد عليه بالغضب والصراخ", "أكسر ألعابي"],
      ans: 0,
      explain: "الصائم يضبط نفسه ويتحلى بالحلم والأخلاق الطيبة."
    },
    {
      q: "في أي جزء من رمضان نتحرى ليلة القدر؟",
      opts: ["في العشر الأواخر من رمضان", "في أول يوم من محرم", "في منتصف شوال"],
      ans: 0,
      explain: "تُلتمس ليلة القدر في العشر الأواخر من شهر رمضان المبارك."
    },
    {
      q: "لماذا نبدأ الإفطار بالتمر والماء؟",
      opts: ["لأنها سنة نبوية وتعطي طاقة خفيفة وسريعة", "لأنها لا تحتاج إلى مضغ أبداً", "لأنها تمنع شرب الماء لاحقاً"],
      ans: 0,
      explain: "البدء بالتمر والماء سنة ويمد الجسم بطاقة لطيفة بعد الصيام."
    },
    {
      q: "ما الوجبة التي تُؤكل قبل الفجر وتُسمّى مباركة؟",
      opts: ["السحور", "الغداء", "العشاء المبكر"],
      ans: 0,
      explain: "السحور وجبة مباركة تعين الصائم على صيام يومه بنشاط."
    },
    {
      q: "كم مدة «ليلة القدر» كما ورد في القرآن الكريم؟",
      opts: ["خير من ألف شهر", "عشر دقائق فقط", "ساعة واحدة"],
      ans: 0,
      explain: "قال تعالى: «لَيْلَةُ الْقَدْرِ خَيْرٌ مِّنْ أَلْفِ شَهْرٍ»."
    }
  ];

  // ===================== DEFAULT STATE & PERSISTENCE =====================
  function createFreshState() {
    return {
      stage: 1, // 1..6
      hearts: 3,
      stars: 0,
      cardsUnlocked: [],
      elapsedSec: 0,
      correctAnswers: 0,
      checkpoint: 0, // for stage 4
      marketDone: false,
      marketBonusHearts: 0,
      marketBonusStars: 0,
      villageTasks: { prayer: false, maze: false, musaharati: false },
      finaleKeys: 0
    };
  }

  let state = loadState();
  let lastQuestionIdx = -1;

  function loadState() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) return createFreshState();
      const parsed = JSON.parse(raw);
      return { ...createFreshState(), ...parsed };
    } catch {
      return createFreshState();
    }
  }

  function saveState() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {}
  }

  function resetProgress() {
    state = createFreshState();
    saveState();
  }

  function unlockCard(cardId) {
    if (!state.cardsUnlocked.includes(cardId)) {
      state.cardsUnlocked.push(cardId);
      state.stars += 2;
      saveState();
      updateHUD();
      const card = KNOWLEDGE_CARDS.find(c => c.id === cardId);
      if (card) showToast(`بطاقة جديدة في الألبوم: ${card.title}`);
    }
  }

  function showToast(msg) {
    const el = document.getElementById("toast");
    el.textContent = msg;
    el.classList.add("show");
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => el.classList.remove("show"), 2400);
  }

  // ===================== DOM REFERENCES =====================
  const canvas = document.getElementById("gameCanvas");
  const ctx = canvas.getContext("2d");
  const miniStage = document.getElementById("miniStage");
  const modalOverlay = document.getElementById("modalOverlay");
  const modalBox = document.getElementById("modalBox");
  const touchControls = document.getElementById("touchControls");

  const hudStage = document.getElementById("hudStage");
  const hudHearts = document.getElementById("hudHearts");
  const hudStars = document.getElementById("hudStars");
  const hudCards = document.getElementById("hudCards");
  const hudTimer = document.getElementById("hudTimer");

  const STAGE_NAMES = {
    1: "المرحلة 1/6: مرصد الهلال",
    2: "المرحلة 2/6: محطة القمر",
    3: "المرحلة 3/6: سوق رمضان",
    4: "المرحلة 4/6: حارس الصيام",
    5: "المرحلة 5/6: قرية الخير",
    6: "المرحلة 6/6: بوابة ليلة القدر"
  };

  function updateHUD() {
    hudStage.textContent = STAGE_NAMES[state.stage] || `المرحلة ${state.stage}/6`;
    const h = Math.max(0, Math.min(3, state.hearts));
    hudHearts.textContent = "❤️".repeat(h) + "🖤".repeat(3 - h);
    hudStars.textContent = `⭐ ${state.stars}`;
    hudCards.textContent = `🃏 ${state.cardsUnlocked.length}/${KNOWLEDGE_CARDS.length}`;
    const mins = String(Math.floor(state.elapsedSec / 60)).padStart(2, "0");
    const secs = String(state.elapsedSec % 60).padStart(2, "0");
    hudTimer.textContent = `⏱️ ${mins}:${secs}`;
  }

  // Timer tick every second when playing and no modal is open
  setInterval(() => {
    if (!modalOverlay.classList.contains("open") && state.stage >= 1 && state.stage <= 6) {
      state.elapsedSec += 1;
      saveState();
      updateHUD();
    }
  }, 1000);

  // ===================== MODAL & QUESTION ENGINE =====================
  function openModal(html) {
    modalBox.innerHTML = html;
    modalOverlay.classList.add("open");
  }

  function closeModal() {
    modalOverlay.classList.remove("open");
    modalBox.innerHTML = "";
  }

  function showInfoCard(cardId, onDone) {
    const card = KNOWLEDGE_CARDS.find(c => c.id === cardId);
    if (!card) {
      if (onDone) onDone();
      return;
    }
    unlockCard(cardId);
    Sound.star();
    openModal(`
      <span class="modal-tag">${card.stage} • بطاقة معلومة</span>
      <h2 class="modal-title">${card.title}</h2>
      <div class="modal-body">
        <p style="margin-top:0;">${card.text}</p>
        ${card.quote ? `<div class="quote-box">${card.quote}</div>` : ""}
      </div>
      <div class="modal-footer">
        <button class="btn teal" id="btnCardContinue">متابعة الرحلة ◀</button>
      </div>
    `);
    document.getElementById("btnCardContinue").onclick = () => {
      closeModal();
      if (onDone) onDone();
    };
  }

  function askQuestion(onSuccess, onFail, customTitle = "سؤال تحدّي رمضاني") {
    let idx = Math.floor(Math.random() * QUESTION_BANK.length);
    if (idx === lastQuestionIdx) idx = (idx + 1) % QUESTION_BANK.length;
    lastQuestionIdx = idx;
    const item = QUESTION_BANK[idx];

    openModal(`
      <span class="modal-tag">تفكير واختيار</span>
      <h2 class="modal-title">${customTitle}</h2>
      <p class="modal-body" style="margin-bottom:10px;font-weight:700;">${item.q}</p>
      <div id="qOptions">
        ${item.opts.map((opt, i) => `
          <button class="option-btn" data-idx="${i}">${opt}</button>
        `).join("")}
      </div>
      <div class="feedback-text" id="qFeedback"></div>
      <div class="modal-footer" id="qFooter"></div>
    `);

    const buttons = modalBox.querySelectorAll(".option-btn");
    const feedback = document.getElementById("qFeedback");
    const footer = document.getElementById("qFooter");

    buttons.forEach(btn => {
      btn.onclick = () => {
        const chosen = Number(btn.dataset.idx);
        buttons.forEach(b => (b.disabled = true));
        if (chosen === item.ans) {
          btn.classList.add("correct");
          state.stars += 3;
          state.correctAnswers += 1;
          saveState();
          updateHUD();
          Sound.star();
          feedback.style.color = "#4ade80";
          feedback.textContent = `أحسنت! +3 نجوم — ${item.explain}`;
          const nextBtn = document.createElement("button");
          nextBtn.className = "btn teal";
          nextBtn.textContent = "رائع، أكمل ◀";
          nextBtn.onclick = () => {
            closeModal();
            if (onSuccess) onSuccess();
          };
          footer.appendChild(nextBtn);
        } else {
          btn.classList.add("wrong");
          buttons[item.ans].classList.add("correct");
          Sound.hit();
          feedback.style.color = "#f87171";
          feedback.textContent = `ليست الإجابة الصحيحة — ${item.explain}`;
          const retryBtn = document.createElement("button");
          retryBtn.className = "btn secondary";
          retryBtn.textContent = "متابعة";
          retryBtn.onclick = () => {
            closeModal();
            if (onFail) onFail();
          };
          footer.appendChild(retryBtn);
        }
      };
    });
  }

  function showAlbumModal() {
    const itemsHtml = KNOWLEDGE_CARDS.map(card => {
      const unlocked = state.cardsUnlocked.includes(card.id);
      return `
        <div class="album-item ${unlocked ? "" : "locked"}">
          <div style="font-size:12px;color:var(--gold);font-weight:700;">${card.stage}</div>
          <div style="font-size:15px;font-weight:800;margin:3px 0;">
            ${unlocked ? "✨ " + card.title : "🔒 بطاقة لم تُفتح بعد"}
          </div>
          ${
            unlocked
              ? `<div style="font-size:13px;color:var(--muted);line-height:1.55;">${card.text}</div>
                 ${card.quote ? `<div style="font-size:12.5px;color:#fde68a;margin-top:5px;">${card.quote}</div>` : ""}`
              : `<div style="font-size:12.5px;color:var(--muted);">واصل التقدم في المراحل لفتح هذه المعلومة.</div>`
          }
        </div>
      `;
    }).join("");

    openModal(`
      <span class="modal-tag">سجل المعرفة</span>
      <h2 class="modal-title">ألبوم بطاقات رمضان (${state.cardsUnlocked.length}/${KNOWLEDGE_CARDS.length})</h2>
      <div class="modal-body" style="max-height:56vh;overflow-y:auto;padding-left:4px;">
        ${itemsHtml}
      </div>
      <div class="modal-footer">
        <button class="btn" id="btnCloseAlbum">إغلاق</button>
      </div>
    `);
    document.getElementById("btnCloseAlbum").onclick = closeModal;
  }

  function showStartMenu() {
    const hasSaved = state.stage > 1 || state.stars > 0 || state.cardsUnlocked.length > 0 || state.elapsedSec > 0;
    openModal(`
      <span class="modal-tag">أهلاً بكم في رحلة رمضان</span>
      <h2 class="modal-title">🌙 رحلة بطل رمضان الكبرى</h2>
      <div class="modal-body">
        <div class="quote-box">
          أنا زميلكم <strong>أمير المزيني</strong>، واليوم عندي لعبة وتحديات لرمضان!
        </div>
        <p style="margin-top:10px;">
          رحلة ممتعة من <strong>6 مراحل</strong> تبدأ برصد الهلال، ثم القفز للقمر والنزول للحي الرمضاني، وتجهيز الإفطار، وتحدي حارس الصيام، وقرية الخير، وصولاً إلى ليلة القدر!
        </p>
        <p style="font-size:13.5px;color:var(--muted);margin-bottom:0;">
          تُحفظ خطواتك ونجومك تلقائياً على هذا الجهاز لتكمل اللعب في أي وقت.
        </p>
      </div>
      <div class="modal-footer" style="justify-content:space-between;">
        <button class="btn secondary" id="btnNewGame">بدء مغامرة جديدة</button>
        ${hasSaved ? `<button class="btn teal" id="btnResumeGame">إكمال المغامرة ◀</button>` : `<button class="btn" id="btnResumeGame">ابدأ اللعب الآن ◀</button>`}
      </div>
    `);

    document.getElementById("btnNewGame").onclick = () => {
      resetProgress();
      updateHUD();
      closeModal();
      enterStage(1);
    };
    document.getElementById("btnResumeGame").onclick = () => {
      closeModal();
      enterStage(state.stage);
    };
  }

  // ===================== CANVAS PLATFORMER / ACTION ENGINE =====================
  const keys = { left: false, right: false, jump: false };
  let touchJumpPressed = false;

  window.addEventListener("keydown", e => {
    if (e.code === "ArrowLeft" || e.code === "KeyA") keys.left = true;
    if (e.code === "ArrowRight" || e.code === "KeyD") keys.right = true;
    if (e.code === "Space" || e.code === "ArrowUp" || e.code === "KeyW") {
      if (!keys.jump) touchJumpPressed = true;
      keys.jump = true;
    }
  });

  window.addEventListener("keyup", e => {
    if (e.code === "ArrowLeft" || e.code === "KeyA") keys.left = false;
    if (e.code === "ArrowRight" || e.code === "KeyD") keys.right = false;
    if (e.code === "Space" || e.code === "ArrowUp" || e.code === "KeyW") keys.jump = false;
  });

  function bindHold(btnId, keyName) {
    const el = document.getElementById(btnId);
    const down = e => { e.preventDefault(); keys[keyName] = true; };
    const up = e => { e.preventDefault(); keys[keyName] = false; };
    el.addEventListener("touchstart", down, { passive: false });
    el.addEventListener("touchend", up, { passive: false });
    el.addEventListener("mousedown", down);
    el.addEventListener("mouseup", up);
    el.addEventListener("mouseleave", up);
  }
  bindHold("btnLeft", "left");
  bindHold("btnRight", "right");

  const btnJumpEl = document.getElementById("btnJump");
  const triggerJumpTouch = e => {
    e.preventDefault();
    touchJumpPressed = true;
    keys.jump = true;
  };
  const releaseJumpTouch = e => {
    e.preventDefault();
    keys.jump = false;
  };
  btnJumpEl.addEventListener("touchstart", triggerJumpTouch, { passive: false });
  btnJumpEl.addEventListener("touchend", releaseJumpTouch, { passive: false });
  btnJumpEl.addEventListener("mousedown", triggerJumpTouch);
  btnJumpEl.addEventListener("mouseup", releaseJumpTouch);

  // World state for canvas stages (2 and 4)
  let world = null;
  let stageBusy = false;

  function resizeCanvas() {
    const rect = canvas.parentElement.getBoundingClientRect();
    canvas.width = Math.max(320, Math.floor(rect.width));
    canvas.height = Math.max(280, Math.floor(rect.height));
  }
  window.addEventListener("resize", resizeCanvas);
  resizeCanvas();

  function setupMoonStage() {
    miniStage.classList.remove("active");
    touchControls.classList.add("visible");
    stageBusy = false;
    const h = canvas.height;
    const groundY = h - 76;

    const crates = [
      { x: 260, y: groundY - 46, w: 46, h: 46, opened: false, label: "صندوق 1" },
      { x: 470, y: groundY - 125, w: 46, h: 46, opened: false, label: "صندوق 2" },
      { x: 680, y: groundY - 46, w: 46, h: 46, opened: false, label: "صندوق 3" },
      { x: 880, y: groundY - 135, w: 46, h: 46, opened: false, label: "صندوق 4" }
    ];

    world = {
      mode: "moon",
      width: 1180,
      camX: 0,
      groundY,
      player: { x: 70, y: groundY - 48, w: 36, h: 48, vx: 0, vy: 0, onGround: false, facing: 1 },
      platforms: [
        { x: 435, y: groundY - 75, w: 120, h: 16 },
        { x: 845, y: groundY - 85, w: 125, h: 16 }
      ],
      crates,
      stars: [
        { x: 190, y: groundY - 95, collected: false },
        { x: 565, y: groundY - 155, collected: false },
        { x: 765, y: groundY - 100, collected: false },
        { x: 1000, y: groundY - 140, collected: false }
      ],
      rope: { x: 1090, topY: 70, bottomY: groundY, active: false },
      hint: "امشِ واقفز لفتح الصناديق الأربعة وتكوين حبل النزول الذهبي نحو الأرض!"
    };
  }

  function setupCrashStage() {
    miniStage.classList.remove("active");
    touchControls.classList.add("visible");
    stageBusy = false;
    const h = canvas.height;
    const groundY = h - 76;

    const startX = state.checkpoint >= 1 ? 820 : 80;

    world = {
      mode: "crash",
      width: 1750,
      camX: Math.max(0, startX - 180),
      groundY,
      player: { x: startX, y: groundY - 48, w: 36, h: 48, vx: 0, vy: 0, onGround: false, facing: 1, invuln: 0 },
      platforms: [
        { x: 360, y: groundY - 80, w: 130, h: 16 },
        { x: 960, y: groundY - 85, w: 140, h: 16 },
        { x: 1330, y: groundY - 90, w: 135, h: 16 }
      ],
      obstacles: [
        { x: 280, y: groundY - 34, w: 36, h: 34, vx: -1.3, minX: 220, maxX: 350, icon: "😠", name: "وحش الغضب", card: "fast_anger", cleared: false },
        { x: 610, y: groundY - 34, w: 36, h: 34, vx: 1.5, minX: 540, maxX: 720, icon: "🍔", name: "فخ الأكل نهاراً", card: "fast_eating_drinking", cleared: false },
        { x: 1140, y: groundY - 34, w: 36, h: 34, vx: -1.6, minX: 1050, maxX: 1260, icon: "😴", name: "سحابة الكسل", card: "fast_laziness", cleared: false },
        { x: 1490, y: groundY - 34, w: 36, h: 34, vx: 1.7, minX: 1410, maxX: 1610, icon: "🗣️", name: "كلام مؤذٍ", card: "fast_anger", cleared: false }
      ],
      checkpointX: 820,
      checkpointReached: state.checkpoint >= 1,
      goalX: 1665,
      stars: [
        { x: 420, y: groundY - 125, collected: false },
        { x: 770, y: groundY - 110, collected: false },
        { x: 1030, y: groundY - 130, collected: false },
        { x: 1395, y: groundY - 135, collected: false }
      ],
      hint: "تحدي حارس الصيام: اقفز فوق العوائق أو اهبط عليها من الأعلى، واجمع النجوم للوصول إلى قرية الخير!"
    };
  }

  function handleObstacleHit(obs) {
    if (stageBusy || world.player.invuln > 0) return;
    stageBusy = true;
    world.player.invuln = 90;
    world.player.vy = -8;
    Sound.hit();

    const finishHandling = () => {
      stageBusy = false;
      if (state.hearts <= 0) {
        state.hearts = 3;
        saveState();
        updateHUD();
        showInfoCard(obs.card, () => {
          setupCrashStage();
        });
      }
    };

    askQuestion(
      () => {
        obs.cleared = true;
        showInfoCard(obs.card, finishHandling);
      },
      () => {
        state.hearts = Math.max(0, state.hearts - 1);
        saveState();
        updateHUD();
        showInfoCard(obs.card, finishHandling);
      },
      `إنقاذ الصائم من (${obs.name})`
    );
  }

  function updateWorld() {
    if (!world || modalOverlay.classList.contains("open") || stageBusy) return;

    const p = world.player;
    const speed = state.marketBonusHearts > 0 ? 4.8 : 4.2;
    const jumpForce = -12.4;
    const gravity = 0.56;

    if (keys.left) {
      p.vx = -speed;
      p.facing = -1;
    } else if (keys.right) {
      p.vx = speed;
      p.facing = 1;
    } else {
      p.vx *= 0.75;
      if (Math.abs(p.vx) < 0.15) p.vx = 0;
    }

    if (touchJumpPressed && p.onGround) {
      p.vy = jumpForce;
      p.onGround = false;
      Sound.jump();
    }
    touchJumpPressed = false;

    p.vy += gravity;
    p.x += p.vx;
    p.y += p.vy;

    if (p.x < 12) p.x = 12;
    if (p.x + p.w > world.width - 12) p.x = world.width - 12 - p.w;

    p.onGround = false;
    for (const plat of world.platforms) {
      const withinX = p.x + p.w > plat.x + 4 && p.x < plat.x + plat.w - 4;
      const prevBottom = p.y + p.h - p.vy;
      if (withinX && p.vy >= 0 && prevBottom <= plat.y + 8 && p.y + p.h >= plat.y) {
        p.y = plat.y - p.h;
        p.vy = 0;
        p.onGround = true;
      }
    }

    if (p.y + p.h >= world.groundY) {
      p.y = world.groundY - p.h;
      p.vy = 0;
      p.onGround = true;
    }

    if (p.invuln > 0) p.invuln--;

    for (const st of world.stars) {
      if (!st.collected) {
        const dx = (p.x + p.w / 2) - st.x;
        const dy = (p.y + p.h / 2) - st.y;
        if (Math.hypot(dx, dy) < 28) {
          st.collected = true;
          state.stars += 1;
          saveState();
          updateHUD();
          Sound.star();
        }
      }
    }

    const targetCam = Math.max(0, Math.min(world.width - canvas.width, p.x - canvas.width * 0.35));
    world.camX += (targetCam - world.camX) * 0.12;

    if (world.mode === "moon") {
      for (const c of world.crates) {
        if (!c.opened) {
          const overlaps =
            p.x + p.w > c.x - 8 &&
            p.x < c.x + c.w + 8 &&
            p.y + p.h > c.y - 8 &&
            p.y < c.y + c.h + 8;
          if (overlaps) {
            c.opened = true;
            stageBusy = true;
            askQuestion(
              () => {
                stageBusy = false;
                const openedCount = world.crates.filter(x => x.opened).length;
                if (openedCount === 2) showInfoCard("ramadan_quran");
                if (openedCount === 4) {
                  world.rope.active = true;
                  showInfoCard("ramadan_gates", () => {
                    showToast("اكتمل حبل النزول الذهبي! اتجه إلى يمين القمر للنزول للأرض");
                  });
                }
              },
              () => {
                c.opened = false;
                stageBusy = false;
              },
              `فتح ${c.label} على سطح القمر`
            );
            break;
          }
        }
      }

      if (world.rope.active && Math.abs((p.x + p.w / 2) - world.rope.x) < 38) {
        stageBusy = true;
        state.stage = 3;
        saveState();
        updateHUD();
        Sound.win();
        showInfoCard("iftar_time", () => {
          stageBusy = false;
          enterStage(3);
        });
      }
    } else if (world.mode === "crash") {
      if (!world.checkpointReached && p.x >= world.checkpointX) {
        world.checkpointReached = true;
        state.checkpoint = 1;
        saveState();
        Sound.star();
        showToast("نقطة حفظ (Checkpoint): تم حفظ تقدمك في تحدي حارس الصيام!");
      }

      for (const obs of world.obstacles) {
        if (obs.cleared) continue;
        obs.x += obs.vx;
        if (obs.x <= obs.minX || obs.x + obs.w >= obs.maxX) obs.vx *= -1;

        const hitX = p.x + p.w - 6 > obs.x && p.x + 6 < obs.x + obs.w;
        const hitY = p.y + p.h - 4 > obs.y && p.y + 6 < obs.y + obs.h;
        if (hitX && hitY) {
          const prevBottom = p.y + p.h - p.vy;
          if (p.vy > 0 && prevBottom <= obs.y + 12) {
            obs.cleared = true;
            p.vy = -8.5;
            state.stars += 2;
            saveState();
            updateHUD();
            Sound.star();
            showInfoCard(obs.card);
          } else {
            handleObstacleHit(obs);
          }
          break;
        }
      }

      if (p.x + p.w >= world.goalX) {
        stageBusy = true;
        state.stage = 5;
        saveState();
        updateHUD();
        Sound.win();
        enterStage(5);
      }
    }
  }

  function drawWorld() {
    const w = canvas.width;
    const h = canvas.height;
    ctx.clearRect(0, 0, w, h);

    if (!world) return;

    ctx.save();
    ctx.translate(-world.camX, 0);

    if (world.mode === "moon") {
      const grad = ctx.createLinearGradient(0, 0, 0, h);
      grad.addColorStop(0, "#070c22");
      grad.addColorStop(1, "#1b2754");
      ctx.fillStyle = grad;
      ctx.fillRect(world.camX, 0, w, h);

      for (let i = 0; i < 45; i++) {
        const sx = ((i * 97) % world.width);
        const sy = 25 + ((i * 53) % Math.max(80, world.groundY - 120));
        ctx.fillStyle = i % 3 === 0 ? "#fde68a" : "#ffffff";
        ctx.beginPath();
        ctx.arc(sx, sy, (i % 2) + 1.2, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.fillStyle = "#cbd5e1";
      ctx.fillRect(0, world.groundY, world.width, h - world.groundY);
      ctx.fillStyle = "#94a3b8";
      for (let cx = 60; cx < world.width; cx += 140) {
        ctx.beginPath();
        ctx.ellipse(cx, world.groundY + 26, 26, 9, 0, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.strokeStyle = world.rope.active ? "#ffd166" : "rgba(255,209,102,0.25)";
      ctx.lineWidth = world.rope.active ? 5 : 2;
      ctx.setLineDash(world.rope.active ? [] : [6, 6]);
      ctx.beginPath();
      ctx.moveTo(world.rope.x, world.rope.topY);
      ctx.lineTo(world.rope.x, world.rope.bottomY);
      ctx.stroke();
      ctx.setLineDash([]);

      ctx.font = "34px sans-serif";
      ctx.fillText(world.rope.active ? "🌍" : "🔒", world.rope.x - 18, world.groundY - 10);
    } else {
      const grad = ctx.createLinearGradient(0, 0, 0, h);
      grad.addColorStop(0, "#0b1330");
      grad.addColorStop(1, "#24194a");
      ctx.fillStyle = grad;
      ctx.fillRect(world.camX, 0, w, h);

      ctx.fillStyle = "#1e293b";
      ctx.fillRect(0, world.groundY, world.width, h - world.groundY);
      ctx.fillStyle = "#2ec4b6";
      ctx.fillRect(0, world.groundY, world.width, 5);

      ctx.font = "28px sans-serif";
      ctx.fillText(world.checkpointReached ? "🚩" : "🏳️", world.checkpointX, world.groundY - 6);

      ctx.font = "36px sans-serif";
      ctx.fillText("🕌", world.goalX - 10, world.groundY - 8);
    }

    for (const plat of world.platforms) {
      ctx.fillStyle = "#f59e0b";
      ctx.beginPath();
      ctx.roundRect(plat.x, plat.y, plat.w, plat.h, 8);
      ctx.fill();
    }

    if (world.crates) {
      for (const c of world.crates) {
        ctx.fillStyle = c.opened ? "rgba(46, 196, 182, 0.25)" : "#fbbf24";
        ctx.strokeStyle = "#fef08a";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.roundRect(c.x, c.y, c.w, c.h, 10);
        ctx.fill();
        ctx.stroke();
        ctx.font = "22px sans-serif";
        ctx.fillText(c.opened ? "✅" : "📦", c.x + 10, c.y + 30);
      }
    }

    if (world.obstacles) {
      for (const obs of world.obstacles) {
        if (obs.cleared) continue;
        ctx.fillStyle = "rgba(239, 68, 68, 0.25)";
        ctx.beginPath();
        ctx.arc(obs.x + obs.w / 2, obs.y + obs.h / 2, 22, 0, Math.PI * 2);
        ctx.fill();
        ctx.font = "26px sans-serif";
        ctx.fillText(obs.icon, obs.x + 4, obs.y + 27);
      }
    }

    for (const st of world.stars) {
      if (!st.collected) {
        ctx.font = "22px sans-serif";
        ctx.fillText("⭐", st.x - 11, st.y + 8);
      }
    }

    const p = world.player;
    if (p.invuln % 8 < 5) {
      ctx.fillStyle = "#38bdf8";
      ctx.beginPath();
      ctx.roundRect(p.x, p.y + 14, p.w, p.h - 14, 10);
      ctx.fill();

      ctx.fillStyle = "#fde68a";
      ctx.beginPath();
      ctx.arc(p.x + p.w / 2, p.y + 10, 12, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#0f172a";
      ctx.beginPath();
      ctx.arc(p.x + p.w / 2 + (p.facing * 4), p.y + 9, 2.2, 0, Math.PI * 2);
      ctx.fill();
    }

    ctx.restore();

    ctx.fillStyle = "rgba(7, 13, 36, 0.78)";
    ctx.beginPath();
    ctx.roundRect(12, 12, Math.min(w - 24, 620), 34, 10);
    ctx.fill();
    ctx.fillStyle = "#fde68a";
    ctx.font = "bold 13px Tahoma, Arial, sans-serif";
    ctx.textAlign = "right";
    ctx.fillText(world.hint, Math.min(w - 24, 620), 34);
    ctx.textAlign = "left";
  }

  function loop() {
    updateWorld();
    drawWorld();
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);

  // ===================== INTERACTIVE STAGES (1, 3, 5, 6) =====================
  function enterStage(stageNum) {
    state.stage = stageNum;
    saveState();
    updateHUD();

    if (stageNum === 1) renderStage1Observatory();
    else if (stageNum === 2) setupMoonStage();
    else if (stageNum === 3) renderStage3Market();
    else if (stageNum === 4) setupCrashStage();
    else if (stageNum === 5) renderStage5Village();
    else if (stageNum === 6) renderStage6Finale();
  }

  // Stage 1: Observatory & Crescent Sighting
  function renderStage1Observatory() {
    world = null;
    touchControls.classList.remove("visible");
    miniStage.classList.add("active");

    let hilalPicked = false;
    let calendarDone = false;

    function refresh() {
      miniStage.innerHTML = `
        <div class="panel">
          <h2 class="panel-title">🔭 المرحلة 1: مرصد الهلال الليلي</h2>
          <p class="panel-sub">
            الطفل يراقب السماء قبل دخول رمضان! اختر <strong>هلال بداية الشهر</strong> الصحيح، ثم أجب على لغز التقويم الهجري للقفز نحو القمر.
          </p>

          <div style="font-weight:700;margin-bottom:8px;color:var(--gold);">1) أي شكل يمثل هلال الشهر القمري؟</div>
          <div class="grid-3" style="margin-bottom:16px;">
            <div class="choice-card ${hilalPicked ? "selected" : ""}" id="pickHilalRight">
              <span class="icon">🌙</span>
              <div class="title">هلال واضح ومضيء</div>
              <div class="desc">قوس رفيع يظهر في الأفق بعد الغروب</div>
            </div>
            <div class="choice-card" id="pickFullMoon">
              <span class="icon">🌕</span>
              <div class="title">بدر مكتمل</div>
              <div class="desc">يكون في منتصف الشهر وليس بدايته</div>
            </div>
            <div class="choice-card" id="pickStarOnly">
              <span class="icon">☀️</span>
              <div class="title">شمس ساطعة</div>
              <div class="desc">تظهر نهاراً ولا تحدد بداية الشهر الهجري</div>
            </div>
          </div>

          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;">
            <div style="font-size:13.5px;color:var(--muted);">
              ${hilalPicked ? "✅ تم رصد الهلال" : "⏳ اختر الهلال أولاً"} •
              ${calendarDone ? "✅ تم حل اللغز" : "⏳ لغز التقويم بانتظارك"}
            </div>
            <button class="btn" id="btnStage1Next" ${hilalPicked && calendarDone ? "" : "disabled style='opacity:0.45;cursor:not-allowed;'"}>
              القفز إلى القمر 🌙 ◀
            </button>
          </div>
        </div>
      `;

      document.getElementById("pickHilalRight").onclick = () => {
        if (!hilalPicked) {
          hilalPicked = true;
          state.stars += 2;
          saveState();
          updateHUD();
          Sound.star();
          showInfoCard("hilal_sighting", refresh);
        } else {
          refresh();
        }
      };

      const wrongMsg = () => {
        Sound.hit();
        showToast("جرّب مرة أخرى: نبحث عن الهلال الرفيع في بداية الشهر!");
      };
      document.getElementById("pickFullMoon").onclick = wrongMsg;
      document.getElementById("pickStarOnly").onclick = wrongMsg;

      const nextBtn = document.getElementById("btnStage1Next");
      if (hilalPicked && !calendarDone) {
        calendarDone = true;
        askQuestion(
          () => {
            showInfoCard("hijri_calendar", refresh);
          },
          () => {
            calendarDone = false;
            refresh();
          },
          "لغز التقويم الهجري ورمضان"
        );
      }

      if (hilalPicked && calendarDone && nextBtn) {
        nextBtn.onclick = () => {
          Sound.jump();
          enterStage(2);
        };
      }
    }

    refresh();
  }

  // Stage 3: Ramadan Market & Iftar Choices
  function renderStage3Market() {
    world = null;
    touchControls.classList.remove("visible");
    miniStage.classList.add("active");

    let step = 0;

    function renderStep() {
      if (step === 0) {
        miniStage.innerHTML = `
          <div class="panel">
            <h2 class="panel-title">🕌 سوق رمضان وتجهيز الإفطار (1/3)</h2>
            <p class="panel-sub">
              نزلت إلى حيّ رمضان وأذّن المغرب! بماذا تبدأ إفطارك أولاً قبل الوجبة الرئيسية؟
            </p>
            <div class="grid-3">
              <div class="choice-card" id="optDatesWater">
                <span class="icon">🌴💧</span>
                <div class="title">تمر وماء</div>
                <div class="desc">بداية لطيفة وسريعة بعد الصيام</div>
              </div>
              <div class="choice-card" id="optHeavySweets">
                <span class="icon">🍰🥤</span>
                <div class="title">حلويات كثيرة ومشروبات باردة</div>
                <div class="desc">إفطار ثقيل دفعة واحدة</div>
              </div>
              <div class="choice-card" id="optSkipFood">
                <span class="icon">💤</span>
                <div class="title">النوم دون إفطار</div>
                <div class="desc">تأجيل الإفطار بلا سبب</div>
              </div>
            </div>
          </div>
        `;
        document.getElementById("optDatesWater").onclick = () => {
          state.stars += 3;
          state.marketBonusHearts = 1;
          saveState();
          updateHUD();
          step = 1;
          showInfoCard("start_with_dates", renderStep);
        };
        const bad = () => {
          Sound.hit();
          showToast("الأفضل أن نبدأ بالتمر والماء عند أذان المغرب!");
        };
        document.getElementById("optHeavySweets").onclick = bad;
        document.getElementById("optSkipFood").onclick = bad;
      } else if (step === 1) {
        miniStage.innerHTML = `
          <div class="panel">
            <h2 class="panel-title">🍲 سوق رمضان وتجهيز الإفطار (2/3)</h2>
            <p class="panel-sub">
              اختر سفرة متوازنة تساعدك على النشاط في صلاة التراويح واللعب:
            </p>
            <div class="grid-2">
              <div class="choice-card" id="optBalanced">
                <span class="icon">🥣🥗</span>
                <div class="title">شوربة دافئة وسلطة وطبق متوازن</div>
                <div class="desc">مفيد ومعتدل دون إثقال</div>
              </div>
              <div class="choice-card" id="optTooMuch">
                <span class="icon">🍕🍔🍟</span>
                <div class="title">إسراف ومقليات كثيرة جداً</div>
                <div class="desc">يسبب الكسل والثقل</div>
              </div>
            </div>
          </div>
        `;
        document.getElementById("optBalanced").onclick = () => {
          state.stars += 3;
          saveState();
          updateHUD();
          Sound.star();
          step = 2;
          renderStep();
        };
        document.getElementById("optTooMuch").onclick = () => {
          Sound.hit();
          showToast("الاعتدال في الطعام يبقينا نشيطين ومرتاحين!");
        };
      } else {
        miniStage.innerHTML = `
          <div class="panel">
            <h2 class="panel-title">🤲 دعاء الإفطار والانطلاق لتحدي حارس الصيام (3/3)</h2>
            <p class="panel-sub">
              بعد أن أفطرت وقلت دعاء الإفطار، أصبحت جاهزاً لدخول مسار <strong>«حارس الصيام»</strong> وتفادي مفسدات ومكروهات الصيام!
            </p>
            <div class="quote-box">
              «ذَهَبَ الظَّمَأُ وَابْتَلَّتِ الْعُرُوقُ وَثَبَتَ الْأَجْرُ إِنْ شَاءَ اللَّهُ»
            </div>
            <div class="modal-footer">
              <button class="btn teal" id="btnToCrash">ابدأ تحدي حارس الصيام ⚡ ◀</button>
            </div>
          </div>
        `;
        document.getElementById("btnToCrash").onclick = () => {
          state.marketDone = true;
          saveState();
          showInfoCard("iftar_dua", () => enterStage(4));
        };
      }
    }

    renderStep();
  }

  // Stage 5: Village of الخير
  function renderStage5Village() {
    world = null;
    touchControls.classList.remove("visible");
    miniStage.classList.add("active");

    const doneCount = Object.values(state.villageTasks).filter(Boolean).length;

    miniStage.innerHTML = `
      <div class="panel">
        <h2 class="panel-title">🏮 قرية الخير والفعاليات الرمضانية (${doneCount}/3)</h2>
        <p class="panel-sub">
          أكمل المهام الثلاث في الحيّ الرمضاني لفتح بوابة العشر الأواخر وليلة القدر:
        </p>

        <div class="grid-3" style="margin-bottom:16px;">
          <div class="choice-card ${state.villageTasks.prayer ? "selected" : ""}" id="taskPrayer">
            <span class="icon">🕌</span>
            <div class="title">1) الاستعداد للتراويح</div>
            <div class="desc">${state.villageTasks.prayer ? "✅ مكتملة" : "إجابة سؤال عن آداب الصلاة والقرآن"}</div>
          </div>

          <div class="choice-card ${state.villageTasks.maze ? "selected" : ""}" id="taskMaze">
            <span class="icon">🍲</span>
            <div class="title">2) توصيل طبق الجار</div>
            <div class="desc">${state.villageTasks.maze ? "✅ مكتملة" : "متاهة صغيرة لإيصال الطبق للجار"}</div>
          </div>

          <div class="choice-card ${state.villageTasks.musaharati ? "selected" : ""}" id="taskMusaharati">
            <span class="icon">🥁</span>
            <div class="title">3) إيقاع المسحراتي للسحور</div>
            <div class="desc">${state.villageTasks.musaharati ? "✅ مكتملة" : "اضغط الطبل 4 نقرات لإيقاظ الحيّ"}</div>
          </div>
        </div>

        <div class="modal-footer" style="justify-content:space-between;">
          <span style="font-size:13.5px;color:var(--muted);">
            ${doneCount === 3 ? "🎉 كل مهام القرية جاهزة!" : "أكمل المهام الثلاث للمتابعة"}
          </span>
          <button class="btn" id="btnToFinale" ${doneCount === 3 ? "" : "disabled style='opacity:0.45;cursor:not-allowed;'"}>
            التوجه إلى العشر الأواخر ✨ ◀
          </button>
        </div>
      </div>
    `;

    document.getElementById("taskPrayer").onclick = () => {
      askQuestion(() => {
        state.villageTasks.prayer = true;
        saveState();
        updateHUD();
        renderStage5Village();
      }, null, "مهمة الاستعداد للتراويح");
    };

    document.getElementById("taskMaze").onclick = () => {
      openMazeModal(() => {
        state.villageTasks.maze = true;
        state.stars += 3;
        saveState();
        updateHUD();
        Sound.star();
        renderStage5Village();
      });
    };

    document.getElementById("taskMusaharati").onclick = () => {
      openMusaharatiModal(() => {
        state.villageTasks.musaharati = true;
        state.stars += 3;
        saveState();
        updateHUD();
        showInfoCard("suhoor_blessing", renderStage5Village);
      });
    };

    const btnFinale = document.getElementById("btnToFinale");
    if (doneCount === 3 && btnFinale) {
      btnFinale.onclick = () => enterStage(6);
    }
  }

  function openMazeModal(onComplete) {
    const grid = [
      [0, 0, 1, 0, 0, 0, 0],
      [1, 0, 1, 0, 1, 1, 0],
      [0, 0, 0, 0, 0, 1, 0],
      [0, 1, 1, 1, 0, 0, 0],
      [0, 0, 0, 1, 1, 1, 2]
    ];
    let pr = 0, pc = 0;

    function drawMaze() {
      const cellsHtml = grid.map((row, r) =>
        row.map((val, c) => {
          let icon = "";
          let cls = "maze-cell";
          if (val === 1) { cls += " wall"; icon = "🧱"; }
          if (val === 2) { cls += " goal"; icon = "🏠"; }
          if (r === pr && c === pc) icon = "🧒";
          return `<div class="${cls}">${icon}</div>`;
        }).join("")
      ).join("");

      openModal(`
        <span class="modal-tag">مهمة الجيران</span>
        <h2 class="modal-title">أوصل طبق الإفطار إلى بيت الجار 🏠</h2>
        <div class="maze-board">${cellsHtml}</div>
        <div style="display:flex;justify-content:center;gap:8px;margin-top:8px;">
          <button class="btn secondary" id="mUp">⬆</button>
          <button class="btn secondary" id="mDown">⬇</button>
          <button class="btn secondary" id="mLeft">◀</button>
          <button class="btn secondary" id="mRight">▶</button>
        </div>
        <div class="modal-footer" style="margin-top:12px;">
          <button class="btn secondary" id="mCancel">إغلاق</button>
        </div>
      `);

      const move = (dr, dc) => {
        const nr = pr + dr;
        const nc = pc + dc;
        if (nr >= 0 && nr < grid.length && nc >= 0 && nc < grid[0].length && grid[nr][nc] !== 1) {
          pr = nr;
          pc = nc;
          Sound.jump();
          if (grid[pr][pc] === 2) {
            closeModal();
            onComplete();
          } else {
            drawMaze();
          }
        }
      };

      document.getElementById("mUp").onclick = () => move(-1, 0);
      document.getElementById("mDown").onclick = () => move(1, 0);
      document.getElementById("mLeft").onclick = () => move(0, -1);
      document.getElementById("mRight").onclick = () => move(0, 1);
      document.getElementById("mCancel").onclick = closeModal;
    }

    drawMaze();
  }

  function openMusaharatiModal(onComplete) {
    let beats = 0;
    openModal(`
      <span class="modal-tag">نداء السحور</span>
      <h2 class="modal-title">🥁 نقرات المسحراتي قبل الفجر</h2>
      <p class="modal-body">اضغط على الطبل <strong>4 مرات</strong> لإيقاظ الأهل لتناول السحور المبارك!</p>
      <div style="text-align:center;margin:14px 0;">
        <button class="btn" id="btnDrum" style="font-size:20px;padding:14px 26px;border-radius:20px;">
          🥁 اطرق الطبل (<span id="beatCount">0</span>/4)
        </button>
      </div>
      <div class="modal-footer">
        <button class="btn secondary" id="btnDrumClose">إغلاق</button>
      </div>
    `);

    document.getElementById("btnDrum").onclick = () => {
      beats += 1;
      Sound.drum(beats % 2 === 0);
      const counter = document.getElementById("beatCount");
      if (counter) counter.textContent = String(beats);
      if (beats >= 4) {
        closeModal();
        onComplete();
      }
    };
    document.getElementById("btnDrumClose").onclick = closeModal;
  }

  // Stage 6: Ten Nights & Laylat al-Qadr Finale
  function renderStage6Finale() {
    world = null;
    touchControls.classList.remove("visible");
    miniStage.classList.add("active");

    const keysNeeded = 3;
    const unlockedAll = state.finaleKeys >= keysNeeded;

    miniStage.innerHTML = `
      <div class="panel">
        <h2 class="panel-title">✨ بوابة العشر الأواخر وليلة القدر</h2>
        <p class="panel-sub">
          اجمع <strong>3 مفاتيح نورانية</strong> بالإجابة على الأسئلة لفتح بوابة ليلة القدر والحصول على شهادة بطل رمضان!
        </p>

        <div style="margin-bottom:14px;font-weight:700;color:var(--gold);">
          المفاتيح النورانية: ${"🗝️".repeat(state.finaleKeys)} (${state.finaleKeys}/${keysNeeded})
        </div>

        <div class="grid-3" style="margin-bottom:16px;">
          <button class="btn teal" id="btnKey1" ${state.finaleKeys >= 1 ? "disabled" : ""}>
            ${state.finaleKeys >= 1 ? "✅ مفتاح القرآن" : "مفتاح القرآن 🗝️"}
          </button>
          <button class="btn teal" id="btnKey2" ${state.finaleKeys >= 2 ? "disabled" : ""}>
            ${state.finaleKeys >= 2 ? "✅ مفتاح الصيام والأخلاق" : "مفتاح الصيام 🗝️"}
          </button>
          <button class="btn teal" id="btnKey3" ${state.finaleKeys >= 3 ? "disabled" : ""}>
            ${state.finaleKeys >= 3 ? "✅ مفتاح ليلة القدر" : "مفتاح ليلة القدر 🗝️"}
          </button>
        </div>

        <div class="modal-footer">
          <button class="btn" id="btnOpenQadr" ${unlockedAll ? "" : "disabled style='opacity:0.45;cursor:not-allowed;'"}>
            فتح بوابة ليلة القدر 🌙 ◀
          </button>
        </div>
      </div>
    `;

    const takeKey = () => {
      askQuestion(() => {
        state.finaleKeys = Math.min(keysNeeded, state.finaleKeys + 1);
        saveState();
        updateHUD();
        renderStage6Finale();
      }, null, "سؤال مفتاح العشر الأواخر");
    };

    document.getElementById("btnKey1").onclick = takeKey;
    document.getElementById("btnKey2").onclick = takeKey;
    document.getElementById("btnKey3").onclick = takeKey;

    const openBtn = document.getElementById("btnOpenQadr");
    if (unlockedAll && openBtn) {
      openBtn.onclick = () => {
        Sound.win();
        showInfoCard("laylat_al_qadr", showCertificateModal);
      };
    }
  }

  function showCertificateModal() {
    const mins = Math.floor(state.elapsedSec / 60);
    const secs = state.elapsedSec % 60;
    openModal(`
      <span class="modal-tag">ختام الرحلة الرمضانية</span>
      <h2 class="modal-title">🏆 شهادة بطل رمضان الكبرى</h2>
      <div class="modal-body">
        <p style="margin-top:0;">
          مبارك لك إتمام رحلة رمضان مع <strong>أمير المزيني</strong> من مرصد الهلال والقمر وسوق الإفطار وتحدي حارس الصيام وقرية الخير وصولاً إلى ليلة القدر!
        </p>
        <div class="quote-box">
          ⭐ مجموع النجوم: <strong>${state.stars}</strong><br/>
          🃏 البطاقات المكتشفة: <strong>${state.cardsUnlocked.length} من ${KNOWLEDGE_CARDS.length}</strong><br/>
          ✅ الإجابات الصحيحة: <strong>${state.correctAnswers}</strong><br/>
          ⏱️ وقت الرحلة: <strong>${mins} د و ${secs} ث</strong>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn secondary" id="btnCertAlbum">استعراض الألبوم</button>
        <button class="btn teal" id="btnCertRestart">لعب رحلة جديدة 🔄</button>
      </div>
    `);

    document.getElementById("btnCertAlbum").onclick = showAlbumModal;
    document.getElementById("btnCertRestart").onclick = () => {
      resetProgress();
      updateHUD();
      closeModal();
      enterStage(1);
    };
  }

  // ===================== TOP BAR BUTTONS =====================
  document.getElementById("btnAlbum").onclick = showAlbumModal;
  document.getElementById("btnMenu").onclick = showStartMenu;
  document.getElementById("btnSound").onclick = e => {
    const on = Sound.toggle();
    e.currentTarget.textContent = on ? "🔊 الصوت" : "🔇 صامت";
  };

  // Initial HUD & Welcome
  updateHUD();
  showStartMenu();
})();
</script>
</body>
</html>