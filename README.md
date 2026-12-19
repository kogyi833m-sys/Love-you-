<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cu + Te = Cute ✨</title>
  <style>
    :root {
      --bg1: #fff1f6;
      --bg2: #eef2ff;
      --ink: #2b1829;
      --muted: #6f556d;
      --pink: #ff4d8d;
      --pink2: #ff85b3;
      --card: rgba(255, 255, 255, 0.84);
      --line: rgba(255, 77, 141, 0.2);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 18px;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 12% 18%, rgba(255, 133, 179, 0.42), transparent 45%),
        radial-gradient(circle at 88% 82%, rgba(167, 139, 250, 0.34), transparent 48%),
        linear-gradient(155deg, var(--bg1), var(--bg2));
      overflow-x: hidden;
    }

    .app {
      width: 100%;
      max-width: 400px;
      background: var(--card);
      backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 255, 255, 0.9);
      border-radius: 30px;
      padding: 22px 20px 26px;
      box-shadow: 0 24px 60px rgba(84, 24, 62, 0.16);
      position: relative;
    }

    .topbar {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 18px;
    }

    .dots {
      display: flex;
      gap: 6px;
      flex: 1;
    }

    .dot {
      height: 6px;
      flex: 1;
      border-radius: 999px;
      background: rgba(255, 77, 141, 0.18);
      transition: background 0.3s ease;
    }

    .dot.active {
      background: linear-gradient(90deg, var(--pink), var(--pink2));
    }

    .sound-btn {
      border: 1px solid var(--line);
      background: #fff;
      color: var(--ink);
      border-radius: 999px;
      padding: 5px 11px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
    }

    .screen {
      display: none;
      animation: fadeUp 0.4s ease;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .sticker-box {
      width: 136px;
      height: 136px;
      margin: 4px auto 16px;
      border-radius: 26px;
      background: #fff;
      display: grid;
      place-items: center;
      box-shadow: 0 14px 30px rgba(255, 77, 141, 0.14);
      animation: bob 2.6s ease-in-out infinite;
    }

    @keyframes bob {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }

    h1, h2 {
      text-align: center;
      font-size: 1.25rem;
      line-height: 1.55;
      margin-bottom: 10px;
    }

    .hint {
      text-align: center;
      font-size: 0.9rem;
      color: var(--muted);
      line-height: 1.7;
      margin-bottom: 16px;
    }

    .choices {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .choice {
      display: flex;
      align-items: center;
      gap: 12px;
      width: 100%;
      padding: 12px 14px;
      border-radius: 18px;
      border: 1.5px solid var(--line);
      background: #fff;
      text-align: left;
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .choice:active { transform: scale(0.98); }

    .choice .icon {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      display: grid;
      place-items: center;
      font-size: 1.3rem;
      background: #fff0f6;
      flex-shrink: 0;
    }

    .choice strong { display: block; font-size: 0.96rem; color: var(--ink); }
    .choice small { font-size: 0.8rem; color: var(--muted); }

    .choice.wrong {
      border-color: #fb7185;
      background: #fff1f2;
      animation: shake 0.35s ease;
    }

    .choice.right {
      border-color: #ec4899;
      background: #fdf2f8;
      box-shadow: 0 10px 24px rgba(236, 72, 153, 0.18);
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      75% { transform: translateX(6px); }
    }

    .feedback {
      min-height: 28px;
      text-align: center;
      font-size: 0.88rem;
      font-weight: 700;
      color: var(--pink);
      margin-top: 12px;
    }

    .elements {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin: 14px 0 16px;
    }

    .elem {
      border-radius: 22px;
      padding: 18px 12px;
      color: #fff;
      text-align: center;
      background: linear-gradient(145deg, #a855f7, #ec4899);
      box-shadow: 0 14px 28px rgba(168, 85, 247, 0.25);
      transform: scale(0.92);
      opacity: 0;
      transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
    }

    .elem.show {
      transform: scale(1);
      opacity: 1;
    }

    .elem .num { font-size: 0.78rem; opacity: 0.85; }
    .elem .sym { font-size: 2.3rem; font-weight: 900; line-height: 1.1; margin: 4px 0; }
    .elem .name { font-size: 0.92rem; font-weight: 700; }

    .meter {
      background: rgba(255, 255, 255, 0.95);
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 12px 14px;
      margin: 14px 0 18px;
    }

    .meter-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--pink);
      margin-bottom: 8px;
    }

    .bar {
      height: 10px;
      border-radius: 999px;
      background: #ffe4ef;
      overflow: hidden;
    }

    .fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, #ff4d8d, #a855f7);
      transition: width 1.1s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .btn-primary {
      width: 100%;
      margin-top: 14px;
      border: none;
      border-radius: 18px;
      padding: 14px 18px;
      font-size: 0.98rem;
      font-weight: 800;
      color: #fff;
      cursor: pointer;
      background: linear-gradient(135deg, #ff4d8d, #ff7eb3);
      box-shadow: 0 12px 26px rgba(255, 77, 141, 0.35);
    }

    .confess-card {
      background: #fff;
      border: 1.5px solid var(--line);
      border-radius: 22px;
      padding: 20px 16px;
      line-height: 1.9;
      font-size: 0.96rem;
      color: var(--ink);
    }

    .hearts-row {
      text-align: center;
      font-size: 1.5rem;
      letter-spacing: 6px;
      margin-bottom: 10px;
    }

    .accent-line {
      text-align: center;
      margin-top: 12px;
      font-weight: 800;
      color: var(--pink);
      font-size: 1.05rem;
    }

    .pill-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
      margin-top: 14px;
    }

    .chip {
      border: 1.5px solid var(--line);
      background: #fff;
      color: var(--ink);
      border-radius: 999px;
      padding: 8px 13px;
      font-size: 0.84rem;
      font-weight: 700;
      cursor: pointer;
    }

    .chip.selected {
      background: #ff4d8d;
      color: #fff;
      border-color: #ff4d8d;
    }

    .copy-note {
      text-align: center;
      font-size: 0.82rem;
      color: var(--muted);
      margin-top: 10px;
      min-height: 20px;
    }

    .float-spark {
      position: fixed;
      bottom: -24px;
      pointer-events: none;
      z-index: 30;
      animation: riseSpark linear forwards;
    }

    @keyframes riseSpark {
      to { transform: translateY(-105vh) scale(1.3); opacity: 0; }
    }
  </style>
</head>
<body>
  <main class="app">
    <div class="topbar">
      <div class="dots" id="dots">
        <span class="dot active"></span>
        <span class="dot"></span>
        <span class="dot"></span>
        <span class="dot"></span>
        <span class="dot"></span>
      </div>
      <button class="sound-btn" id="soundBtn" type="button">🔊 Sound</button>
    </div>

    <!-- Step 1: Intro -->
    <section class="screen active" data-step="0">
      <div class="sticker-box">
        <svg viewBox="0 0 120 120" width="112" height="112">
          <circle cx="60" cy="66" r="34" fill="#6366f1" />
          <path d="M24 54 Q60 22 96 54 Z" fill="#38bdf8" />
          <ellipse cx="60" cy="54" rx="44" ry="8" fill="#7dd3fc" />
          <circle cx="48" cy="66" r="4.5" fill="#fff" />
          <circle cx="72" cy="66" r="4.5" fill="#fff" />
          <path d="M52 79 Q60 85 68 79" stroke="#fff" stroke-width="3.5" fill="none" stroke-linecap="round" />
        </svg>
      </div>
      <h2>ဟေး... မေးစရာလေးရှိတယ်</h2>
      <p class="hint">ခဏလေးပဲ အချိန်ပေးပါ။ အဖြေမှန်ရင် နောက်တစ်ဆင့် ပွင့်လာမယ်။</p>
      <button class="btn-primary" id="toQuizBtn">Next →</button>
    </section>

    <!-- Step 2: Quiz -->
    <section class="screen" data-step="1">
      <h2>အချိုဆုံးဟာ ဘာဖြစ်မလဲ?</h2>
      <div class="choices">
        <button class="choice" data-correct="false" type="button">
          <span class="icon">🧊</span>
          <span><strong>Advantame</strong><small>အကုန်တိုင်း</small></span>
        </button>
        <button class="choice" data-correct="false" type="button">
          <span class="icon">🍯</span>
          <span><strong>Honey</strong><small>ပျားရည်</small></span>
        </button>
        <button class="choice" data-correct="true" type="button">
          <span class="icon">🎋</span>
          <span><strong>Sugar Cane</strong><small>ကြံ</small></span>
        </button>
      </div>
      <div class="feedback" id="quizFeedback"></div>
    </section>

    <!-- Step 3: Tease -->
    <section class="screen" data-step="2">
      <div class="sticker-box">
        <svg viewBox="0 0 120 120" width="112" height="112">
          <circle cx="60" cy="64" r="36" fill="#94a3b8" />
          <path d="M26 42 Q60 28 94 42" stroke="#1e293b" stroke-width="7" fill="none" stroke-linecap="round" />
          <path d="M40 60 Q48 56 54 60" stroke="#0f172a" stroke-width="3.5" fill="none" stroke-linecap="round" />
          <path d="M66 60 Q72 56 80 60" stroke="#0f172a" stroke-width="3.5" fill="none" stroke-linecap="round" />
          <path d="M45 76 Q60 71 75 76" stroke="#0f172a" stroke-width="4" fill="none" stroke-linecap="round" />
          <circle cx="60" cy="54" r="6" fill="#fecdd3" opacity="0.7" />
        </svg>
      </div>
      <p class="hint" style="color: var(--ink); font-weight: 600;">
        အဖြေများနေသေးတယ်လား... ဒါတော့ ကိုယ်တိုင်ဆိုတာ မမ ရဲ့ အပြုံးကို မမှီသေးဘူးနာ
      </p>
      <button class="btn-primary" id="toChemBtn">Next →</button>
    </section>

    <!-- Step 4: Cu + Te -->
    <section class="screen" data-step="3">
      <p class="hint" style="color: var(--ink); font-weight: 700;">
        မမ နဲ့မကော ကြံရရာ Copper (ကြေး) နဲ့ Tellurium (တယ်လူရီယမ်) တွေ ခွဲပြီးမွေးခဲ့တာလား?
      </p>
      <div class="elements">
        <div class="elem" id="cuCard">
          <div class="num">29</div>
          <div class="sym">Cu</div>
          <div class="name">Copper</div>
        </div>
        <div class="elem" id="teCard">
          <div class="num">52</div>
          <div class="sym">Te</div>
          <div class="name">Tellurium</div>
        </div>
      </div>

      <div class="meter">
        <div class="meter-top">
          <span>Sweetness Level</span>
          <span id="sweetVal">0%</span>
        </div>
        <div class="bar"><div class="fill" id="sweetFill"></div></div>
      </div>

      <p class="hint" style="font-size: 0.86rem;">
        ဒီထဲကမှ သက်တောင့် Cute လို့ဖြစ်နေတယ်လေ... ဒါကြောင့် မမ က ဒီလောက် ချစ်ဖို့ကောင်းတာကိုး...
      </p>
      <button class="btn-primary" id="toFinalBtn">Next →</button>
    </section>

    <!-- Step 5: Final Confession + Interactive Reply -->
    <section class="screen" data-step="4">
      <div class="confess-card">
        <div class="hearts-row">💗 🤍 💙</div>
        <p id="typeText"></p>
        <div class="accent-line" id="accentLine" style="opacity: 0; transition: opacity 0.5s ease;">
          အရမ်းချစ်တယ်နော် 🫐
        </div>
      </div>

      <div class="pill-row" id="planChips">
        <button class="chip" data-plan="Bubble Tea ☕" type="button">Bubble Tea</button>
        <button class="chip" data-plan="Ice Cream 🍨" type="button">Ice Cream</button>
        <button class="chip" data-plan="Photo Walk 📸" type="button">Photo Walk</button>
      </div>

      <button class="btn-primary" id="copyBtn">Reply စာ Copy ယူမယ် ✨</button>
      <div class="copy-note" id="copyNote"></div>
    </section>
  </main>

  <script>
    const screens = [...document.querySelectorAll(".screen")];
    const dots = [...document.querySelectorAll(".dot")];
    const soundBtn = document.getElementById("soundBtn");
    let soundOn = true;
    let selectedPlan = "Bubble Tea ☕";

    function playChime(freq = 587, dur = 0.14) {
      if (!soundOn) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(0.08, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + dur);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + dur);
      } catch (_) {}
    }

    soundBtn.addEventListener("click", () => {
      soundOn = !soundOn;
      soundBtn.textContent = soundOn ? "🔊 Sound" : "🔇 Muted";
    });

    function spawnSparks(count = 12) {
      const icons = ["💖", "✨", "🫐", "🌸"];
      for (let i = 0; i < count; i++) {
        const el = document.createElement("div");
        el.className = "float-spark";
        el.textContent = icons[i % icons.length];
        el.style.left = Math.random() * 100 + "vw";
        el.style.fontSize = (15 + Math.random() * 14) + "px";
        el.style.animationDuration = (2.6 + Math.random() * 2.2) + "s";
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 4900);
      }
    }

    function goStep(index) {
      screens.forEach((s, i) => s.classList.toggle("active", i === index));
      dots.forEach((d, i) => d.classList.toggle("active", i <= index));
      playChime(520 + index * 65, 0.15);

      if (index === 3) {
        setTimeout(() => document.getElementById("cuCard").classList.add("show"), 120);
        setTimeout(() => document.getElementById("teCard").classList.add("show"), 320);
        setTimeout(() => {
          document.getElementById("sweetFill").style.width = "100%";
          document.getElementById("sweetVal").textContent = "100% ∞";
        }, 450);
      }

      if (index === 4) {
        startTyping();
        spawnSparks(18);
      }
    }

    document.getElementById("toQuizBtn").addEventListener("click", () => goStep(1));
    document.getElementById("toChemBtn").addEventListener("click", () => goStep(3));
    document.getElementById("toFinalBtn").addEventListener("click", () => goStep(4));

    const quizFeedback = document.getElementById("quizFeedback");
    document.querySelectorAll(".choice").forEach((btn) => {
      btn.addEventListener("click", () => {
        const isCorrect = btn.dataset.correct === "true";
        if (!isCorrect) {
          btn.classList.add("wrong");
          quizFeedback.textContent = "အဖြေမမှန်နေပါလို့ 🙈 နောက်တစ်ခု စမ်းကြည့်ဦး";
          playChime(280, 0.16);
          setTimeout(() => btn.classList.remove("wrong"), 450);
        } else {
          btn.classList.add("right");
          quizFeedback.textContent = "မှန်တယ်! မမက အချိုဆုံးပဲ ✨";
          spawnSparks(10);
          setTimeout(() => goStep(2), 750);
        }
      });
    });

    let typedDone = false;
    function startTyping() {
      if (typedDone) return;
      typedDone = true;
      const fullText = "ပျော်သွားပြီးမလား မမ ရေ... ဒါတော့ မောင် က မမ ကို ပျော်ချင်လို့ လုပ်ပေးထားတာလေးပါနော် 🤍🩶";
      const target = document.getElementById("typeText");
      let i = 0;
      const timer = setInterval(() => {
        target.textContent += fullText[i];
        i++;
        if (i >= fullText.length) {
          clearInterval(timer);
          document.getElementById("accentLine").style.opacity = "1";
        }
      }, 36);
    }

    const chips = [...document.querySelectorAll(".chip")];
    chips[0].classList.add("selected");
    chips.forEach((chip) => {
      chip.addEventListener("click", () => {
        chips.forEach((c) => c.classList.remove("selected"));
        chip.classList.add("selected");
        selectedPlan = chip.dataset.plan;
        playChime(660, 0.1);
      });
    });

    document.getElementById("copyBtn").addEventListener("click", async () => {
      const msg = `Cu + Te = Cute ပါနော် 🥰 ဒီနေ့ ${selectedPlan} အတူသွားကြမယ်`;
      const note = document.getElementById("copyNote");
      try {
        await navigator.clipboard.writeText(msg);
        note.textContent = `Copy ယူပြီးပါပြီ — "${msg}"`;
      } catch (_) {
        note.textContent = `ဒီစာကို ပို့လိုက်ပါ — "${msg}"`;
      }
      spawnSparks(14);
    });
  </script>
</body>
</html>
