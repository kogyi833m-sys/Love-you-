<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For Someone Special ✨</title>
  <style>
    :root {
      --bg1: #16081d;
      --bg2: #3b0d2c;
      --accent: #ff4d8d;
      --accent2: #ffb3c6;
      --glass: rgba(255, 255, 255, 0.12);
      --border: rgba(255, 255, 255, 0.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 20px;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      color: #fff;
      background:
        radial-gradient(circle at 20% 20%, rgba(255, 77, 141, 0.35), transparent 45%),
        radial-gradient(circle at 80% 80%, rgba(168, 85, 247, 0.35), transparent 45%),
        linear-gradient(155deg, var(--bg1), var(--bg2));
      overflow-x: hidden;
      overflow-y: auto;
    }

    .hearts-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .float-heart {
      position: absolute;
      bottom: -40px;
      color: rgba(255, 179, 198, 0.55);
      animation: rise linear infinite;
    }

    @keyframes rise {
      0% { transform: translateY(0) scale(0.8) rotate(0deg); opacity: 0; }
      15% { opacity: 1; }
      85% { opacity: 0.9; }
      100% { transform: translateY(-110vh) scale(1.25) rotate(25deg); opacity: 0; }
    }

    .stage {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 390px;
    }

    .glass-card {
      background: var(--glass);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border);
      border-radius: 28px;
      padding: 28px 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
      text-align: center;
    }

    .pill {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.75rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      background: rgba(255, 77, 141, 0.22);
      border: 1px solid rgba(255, 179, 198, 0.45);
      color: var(--accent2);
      margin-bottom: 14px;
    }

    .envelope-wrap {
      margin: 14px auto 20px;
      width: 140px;
      height: 96px;
      position: relative;
      cursor: pointer;
      perspective: 800px;
      transition: transform 0.3s ease;
    }

    .envelope-wrap:hover {
      transform: scale(1.05);
    }

    .envelope {
      width: 100%;
      height: 100%;
      background: linear-gradient(145deg, #ff6b9d, #d6286f);
      border-radius: 14px;
      position: relative;
      box-shadow: 0 14px 30px rgba(214, 40, 111, 0.45);
      transform-style: preserve-3d;
    }

    .flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 0;
      height: 0;
      border-left: 70px solid transparent;
      border-right: 70px solid transparent;
      border-top: 56px solid #ff9ebb;
      transform-origin: top;
      backface-visibility: hidden;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .envelope-wrap.open .flap {
      transform: rotateX(180deg);
    }

    .seal {
      position: absolute;
      top: 34px;
      left: 50%;
      transform: translateX(-50%);
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: #fff;
      color: #d6286f;
      display: grid;
      place-items: center;
      font-weight: 800;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
      pointer-events: none;
      transition: opacity 0.3s ease, transform 0.3s ease;
    }

    .envelope-wrap.open .seal {
      opacity: 0;
      transform: translateX(-50%) scale(0.7);
    }

    h1 {
      font-size: 1.4rem;
      line-height: 1.45;
      margin-bottom: 10px;
    }

    .sub {
      font-size: 0.92rem;
      color: rgba(255, 255, 255, 0.82);
      line-height: 1.7;
      margin-bottom: 18px;
    }

    .meter-box {
      background: rgba(0, 0, 0, 0.25);
      border-radius: 18px;
      padding: 14px;
      margin-bottom: 20px;
    }

    .meter-label {
      display: flex;
      justify-content: space-between;
      font-size: 0.82rem;
      color: var(--accent2);
      margin-bottom: 8px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .actions {
      display: flex;
      gap: 10px;
      justify-content: center;
    }

    button {
      border: none;
      border-radius: 16px;
      padding: 12px 20px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }

    button:active {
      transform: scale(0.96);
    }

    .btn-primary {
      flex: 1;
      background: linear-gradient(135deg, #ff4d8d, #ff85a1);
      color: #fff;
      box-shadow: 0 10px 24px rgba(255, 77, 141, 0.4);
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.14);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.22);
    }

    .secret {
      display: none;
      margin-top: 20px;
      padding: 18px;
      border-radius: 20px;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 179, 198, 0.45);
      text-align: left;
      animation: pop 0.45s ease;
    }

    .secret.show {
      display: block;
    }

    @keyframes pop {
      from { opacity: 0; transform: translateY(12px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .secret p {
      font-size: 0.93rem;
      line-height: 1.8;
      color: #fff5f8;
      margin-bottom: 10px;
    }

    .sign {
      text-align: right;
      font-style: italic;
      color: var(--accent2);
      font-size: 0.88rem;
    }

    .burst {
      position: fixed;
      pointer-events: none;
      font-size: 1.4rem;
      z-index: 20;
      animation: burstFly 0.95s ease-out forwards;
    }

    @keyframes burstFly {
      0% { opacity: 1; transform: translate(0, 0) scale(0.6); }
      100% { opacity: 0; transform: translate(var(--dx), var(--dy)) scale(1.5); }
    }
  </style>
</head>
<body>
  <div class="hearts-bg" id="heartsBg"></div>

  <main class="stage">
    <section class="glass-card">
      <span class="pill">Midnight Confession</span>

      <div class="envelope-wrap" id="envelopeWrap" role="button" tabindex="0" aria-label="စာအိတ်ဖွင့်ရန် နှိပ်ပါ">
        <div class="envelope">
          <div class="flap"></div>
          <div class="seal">♥</div>
        </div>
      </div>

      <h1 id="headline">ဒီစာလေးကို ဖွင့်ကြည့်ဖို့ သတ္တိရှိလား?</h1>
      <p class="sub" id="subtext">
        အပေါ်က စာအိတ်လေးကို နှိပ်ကြည့်ပါ။ တကယ်တော့ ကိုယ်ပြောချင်တာက ရိုးရိုးမဟုတ်ဘူး။
      </p>

      <div class="meter-box">
        <div class="meter-label">
          <span>Crush Level</span>
          <span id="meterVal">88%</span>
        </div>
        <input type="range" id="loveMeter" min="1" max="100" value="88" />
      </div>

      <div class="actions">
        <button class="btn-primary" id="acceptBtn">လက်ခံတယ် ♥</button>
        <button class="btn-ghost" id="teaseBtn">စဉ်းစားဦးမယ်</button>
      </div>

      <div class="secret" id="secretBox">
        <p>
          အမှန်အတိုင်းပြောရရင် ကိုယ့်နေ့ရက်တွေထဲမှာ မင်းရယ်လိုက်တဲ့ အချိန်လေးတွေက အလှဆုံးပဲ။
          ဒီစာမျက်နှာလေးကို ဖွင့်ဖြစ်သွားပြီဆိုတော့ ကိုယ့်ဘက်က တစ်ခုပဲ တောင်းဆိုချင်တယ်—
          ဒီညနေ Coffee ဒါမှမဟုတ် Bubble Tea အတူတူ သွားသောက်ရအောင်လား။
        </p>
        <div class="sign">— Yours, always ✨</div>
      </div>
    </section>
  </main>

  <script>
    const heartsBg = document.getElementById("heartsBg");
    const envelopeWrap = document.getElementById("envelopeWrap");
    const headline = document.getElementById("headline");
    const subtext = document.getElementById("subtext");
    const loveMeter = document.getElementById("loveMeter");
    const meterVal = document.getElementById("meterVal");
    const acceptBtn = document.getElementById("acceptBtn");
    const teaseBtn = document.getElementById("teaseBtn");
    const secretBox = document.getElementById("secretBox");

    const symbols = ["♥", "♡", "✦", "✿"];
    for (let i = 0; i < 18; i++) {
      const span = document.createElement("span");
      span.className = "float-heart";
      span.textContent = symbols[i % symbols.length];
      span.style.left = Math.random() * 100 + "%";
      span.style.fontSize = (14 + Math.random() * 18) + "px";
      span.style.animationDuration = (7 + Math.random() * 8) + "s";
      span.style.animationDelay = (-Math.random() * 10) + "s";
      heartsBg.appendChild(span);
    }

    function getOrigin(e, fallbackEl) {
      if (e && e.clientX && e.clientY) {
        return { x: e.clientX, y: e.clientY };
      }
      const rect = fallbackEl.getBoundingClientRect();
      return { x: rect.left + rect.width / 2, y: rect.top + rect.height / 2 };
    }

    function burstHearts(x, y) {
      for (let i = 0; i < 14; i++) {
        const el = document.createElement("div");
        el.className = "burst";
        el.textContent = i % 2 === 0 ? "💖" : "✨";
        const angle = (Math.PI * 2 * i) / 14;
        const dist = 70 + Math.random() * 80;
        el.style.left = x + "px";
        el.style.top = y + "px";
        el.style.setProperty("--dx", Math.cos(angle) * dist + "px");
        el.style.setProperty("--dy", Math.sin(angle) * dist + "px");
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 950);
      }
    }

    function updateMeterDisplay(val) {
      meterVal.textContent = Number(val) === 100 ? "100% ∞" : val + "%";
    }

    function toggleEnvelope(e) {
      const isOpen = envelopeWrap.classList.toggle("open");
      if (isOpen) {
        headline.textContent = "မိသွားပြီ ... ကိုယ်မင်းကို သဘောကျနေတာ";
        subtext.textContent = "အောက်က Meter ကို 100% ထိ ဆွဲကြည့်လိုက်ပါဦး။";
      } else {
        headline.textContent = "ဒီစာလေးကို ဖွင့်ကြည့်ဖို့ သတ္တိရှိလား?";
        subtext.textContent = "အပေါ်က စာအိတ်လေးကို နှိပ်ကြည့်ပါ။ တကယ်တော့ ကိုယ်ပြောချင်တာက ရိုးရိုးမဟုတ်ဘူး။";
      }
      const { x, y } = getOrigin(e, envelopeWrap);
      burstHearts(x, y);
    }

    envelopeWrap.addEventListener("click", toggleEnvelope);
    envelopeWrap.addEventListener("keydown", (e) => {
      if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        toggleEnvelope(e);
      }
    });

    loveMeter.addEventListener("input", () => {
      updateMeterDisplay(loveMeter.value);
    });

    const teaseLines = [
      "စဉ်းစားနေရင်းနဲ့ ပိုကြွေသွားမယ်နော် 😌",
      "No ခလုတ်တောင် မထည့်ထားဘူး — ကိုယ့်ဘက်က အသေချာပဲ",
      "ကဲပါ၊ 'လက်ခံတယ်' ကိုသာ နှိပ်လိုက်တော့ ✨"
    ];
    let teaseIdx = 0;

    teaseBtn.addEventListener("click", () => {
      subtext.textContent = teaseLines[teaseIdx % teaseLines.length];
      teaseIdx++;
      loveMeter.value = Math.min(100, Number(loveMeter.value) + 4);
      updateMeterDisplay(loveMeter.value);
    });

    acceptBtn.addEventListener("click", (e) => {
      envelopeWrap.classList.add("open");
      loveMeter.value = 100;
      updateMeterDisplay(100);
      headline.textContent = "Official ဖြစ်သွားပြီနော် 🎉";
      subtext.textContent = "Screenshot ရိုက်ပြီး ပို့လိုက်လို့ ရပြီ။";
      secretBox.classList.add("show");
      const { x, y } = getOrigin(e, acceptBtn);
      burstHearts(x, y);
    });
  </script>
</body>
</html>
