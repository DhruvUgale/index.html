<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="robots" content="noindex, nofollow" />
  <meta name="theme-color" content="#0b0d17" />
  <title>A Note from Dhruv</title>
  <style>
    :root {
      --bg: #0b0d17;
      --card: rgba(20, 24, 41, 0.74);
      --border: rgba(255, 255, 255, 0.12);
      --text: #f4f6fb;
      --muted: #a6b0cf;
      --accent-1: #ff5ca8;
      --accent-2: #7c5cff;
      --accent-3: #38bdf8;
      --success: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      min-height: 100%;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100svh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 18px;
      overflow-x: hidden;
      position: relative;
      line-height: 1.55;
    }

    /* Ambient animated glow orbs */
    .bg-orbs {
      position: fixed;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
      z-index: 0;
    }

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(80px);
      opacity: 0.42;
      will-change: transform;
    }

    .orb-1 {
      width: 300px;
      height: 300px;
      background: var(--accent-2);
      top: -80px;
      left: -80px;
      animation: drift1 12s ease-in-out infinite alternate;
    }

    .orb-2 {
      width: 280px;
      height: 280px;
      background: var(--accent-1);
      bottom: -70px;
      right: -70px;
      animation: drift2 14s ease-in-out infinite alternate;
    }

    .orb-3 {
      width: 200px;
      height: 200px;
      background: var(--accent-3);
      top: 45%;
      left: 55%;
      opacity: 0.18;
      animation: drift3 16s ease-in-out infinite alternate;
    }

    @keyframes drift1 {
      from { transform: translate3d(0, 0, 0) scale(1); }
      to { transform: translate3d(40px, 50px, 0) scale(1.12); }
    }

    @keyframes drift2 {
      from { transform: translate3d(0, 0, 0) scale(1); }
      to { transform: translate3d(-45px, -35px, 0) scale(1.15); }
    }

    @keyframes drift3 {
      from { transform: translate3d(-30px, 20px, 0) scale(0.95); }
      to { transform: translate3d(20px, -40px, 0) scale(1.1); }
    }

    /* Confetti canvas */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 20;
    }

    /* Main glass card */
    .card {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 400px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 32px 24px 28px;
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      box-shadow:
        0 24px 60px rgba(0, 0, 0, 0.45),
        inset 0 1px 0 rgba(255, 255, 255, 0.08);
      text-align: center;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: #d6ccff;
      background: rgba(124, 92, 255, 0.16);
      border: 1px solid rgba(124, 92, 255, 0.32);
      padding: 6px 12px;
      border-radius: 999px;
      margin-bottom: 20px;
    }

    h1 {
      font-size: 27px;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.2;
      margin-bottom: 14px;
    }

    .gradient-name {
      background: linear-gradient(120deg, #ffffff 10%, #ffb3d6 55%, #b9a8ff 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .message {
      font-size: 16px;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .question {
      font-size: 17px;
      font-weight: 600;
      color: var(--text);
      margin-bottom: 22px;
    }

    /* Instagram handle pill */
    .ig-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 16px;
      padding: 12px 14px;
      margin-bottom: 24px;
    }

    .ig-info {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .ig-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      flex-shrink: 0;
      background: linear-gradient(135deg, #feda75, #fa7e1e, #d62976, #962fbf, #4f5bd5);
    }

    .ig-text {
      text-align: left;
      min-width: 0;
    }

    .ig-label {
      font-size: 11px;
      color: var(--muted);
      letter-spacing: 0.04em;
      text-transform: uppercase;
      display: block;
      line-height: 1.2;
    }

    .ig-handle {
      font-size: 15px;
      font-weight: 600;
      color: var(--text);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .copy-mini {
      background: rgba(255, 255, 255, 0.09);
      color: var(--text);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 10px;
      padding: 7px 12px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      flex-shrink: 0;
      transition: background 0.2s ease, transform 0.15s ease, border-color 0.2s ease;
    }

    .copy-mini:active {
      transform: scale(0.95);
    }

    .copy-mini.copied {
      background: rgba(52, 211, 153, 0.18);
      border-color: rgba(52, 211, 153, 0.45);
      color: #a7f3d0;
    }

    /* Buttons */
    .actions {
      display: flex;
      flex-direction: column;
      gap: 11px;
    }

    .dodge-slot {
      width: 100%;
      min-height: 52px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .btn {
      width: 100%;
      border: none;
      border-radius: 15px;
      padding: 15px 18px;
      font-size: 15.5px;
      font-weight: 650;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, opacity 0.2s ease;
    }

    .btn:active {
      transform: scale(0.97);
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      color: #ffffff;
      box-shadow: 0 10px 26px rgba(255, 92, 168, 0.28);
    }

    .btn-primary:hover {
      box-shadow: 0 12px 30px rgba(255, 92, 168, 0.42);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.06);
      color: var(--muted);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.1);
      color: var(--text);
    }

    /* Floating runaway state (mounted directly on document.body so fixed works properly) */
    #btn-no.is-floating {
      position: fixed;
      z-index: 30;
      width: auto;
      max-width: calc(100vw - 32px);
      padding: 13px 20px;
      white-space: nowrap;
      background: rgba(20, 24, 41, 0.92);
      color: var(--text);
      border: 1px solid rgba(255, 255, 255, 0.22);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.5);
      transition:
        left 0.3s cubic-bezier(0.22, 1, 0.36, 1),
        top 0.3s cubic-bezier(0.22, 1, 0.36, 1),
        transform 0.22s ease,
        background 0.2s ease,
        border-color 0.2s ease;
    }

    #btn-no.is-floating.is-settled {
      border-color: rgba(255, 255, 255, 0.3);
      animation: gentleBob 2.4s ease-in-out infinite;
    }

    @keyframes gentleBob {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-5px); }
    }

    .prompt-hint {
      font-size: 12.5px;
      color: rgba(166, 176, 207, 0.72);
      margin-top: 16px;
      min-height: 20px;
      transition: color 0.25s ease;
    }

    /* State views */
    .state {
      display: none;
    }

    .state.active {
      display: block;
      animation: popIn 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .emoji-hero {
      font-size: 46px;
      line-height: 1;
      margin-bottom: 14px;
      display: inline-block;
    }

    .back-link {
      margin-top: 18px;
      display: inline-block;
      background: none;
      border: none;
      color: rgba(166, 176, 207, 0.65);
      font-size: 12.5px;
      text-decoration: underline;
      text-underline-offset: 3px;
      cursor: pointer;
    }

    .back-link:hover {
      color: var(--text);
    }

    /* Staggered reveal on initial load */
    .reveal {
      opacity: 0;
      transform: translateY(14px);
      animation: fadeUp 0.58s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .d1 { animation-delay: 0.06s; }
    .d2 { animation-delay: 0.16s; }
    .d3 { animation-delay: 0.28s; }
    .d4 { animation-delay: 0.4s; }
    .d5 { animation-delay: 0.52s; }

    @keyframes fadeUp {
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes popIn {
      from {
        opacity: 0;
        transform: scale(0.95) translateY(8px);
      }
      to {
        opacity: 1;
        transform: scale(1) translateY(0);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .orb, .reveal, .state.active, #btn-no.is-floating.is-settled {
        animation: none !important;
        opacity: 1 !important;
        transform: none !important;
      }
      #btn-no.is-floating {
        transition: none !important;
      }
    }
  </style>
</head>
<body>
  <div class="bg-orbs" aria-hidden="true">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>

  <canvas id="confetti-canvas" aria-hidden="true"></canvas>

  <main class="card">
    <!-- Initial View -->
    <section id="view-main" class="state active">
      <div class="badge reveal d1">✦ A Quick Note</div>

      <h1 class="reveal d2">
        Yo, I'm <span class="gradient-name">Dhruv Ugale</span> 😊
      </h1>

      <p class="message reveal d3">
        Found you pretty and wanted to speak to you for days, so I got this idea.
      </p>

      <p class="question reveal d3">Can we switch our Insta IDs?</p>

      <div class="ig-box reveal d4">
        <div class="ig-info">
          <div class="ig-icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round">
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
              <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
              <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
            </svg>
          </div>
          <div class="ig-text">
            <span class="ig-label">Instagram</span>
            <div class="ig-handle">@dhruvugale._</div>
          </div>
        </div>
        <button class="copy-mini" type="button" data-copy-btn>Copy</button>
      </div>

      <div class="actions reveal d5">
        <button class="btn btn-primary" type="button" id="btn-yes">Interested 😊</button>
        <div class="dodge-slot" id="dodge-slot">
          <button class="btn btn-secondary" type="button" id="btn-no">Not interested</button>
        </div>
      </div>

      <p class="prompt-hint reveal d5" id="prompt-hint">No pressure either way — just be honest.</p>
    </section>

    <!-- Interested View -->
    <section id="view-yes" class="state">
      <div class="emoji-hero" aria-hidden="true">🎉</div>
      <h1>You just made my day!</h1>
      <p class="message">
        Tap below to open my profile and drop a quick hi or follow request so I know it's you.
      </p>
      <div class="actions" style="margin-top: 22px;">
        <a
          class="btn btn-primary"
          href="https://www.instagram.com/dhruvugale._/"
          target="_blank"
          rel="noopener noreferrer"
        >
          Open @dhruvugale._ on Instagram
        </a>
        <button class="btn btn-secondary" type="button" data-copy-btn>Copy @dhruvugale._</button>
      </div>
      <button class="back-link" type="button" data-back>Go back</button>
    </section>

    <!-- Not Interested View -->
    <section id="view-no" class="state">
      <div class="emoji-hero" aria-hidden="true">🙂</div>
      <h1>No worries at all!</h1>
      <p class="message">
        Appreciate you scanning this anyway. Hope you have a great rest of your day!
      </p>
      <button class="back-link" type="button" data-back>Go back</button>
    </section>
  </main>

  <script>
    (function () {
      var HANDLE = "@dhruvugale._";
      // Set to Infinity if you want it to float away forever (not recommended — 5 is playful & respectful)
      var MAX_DODGES = 5;
      var DODGE_LABELS = [
        "Missed me! 😅",
        "Over here 👀",
        "Nice try 😉",
        "Too slow! 🙈",
        "Okay, I'll stay 🙂"
      ];
      var DEFAULT_HINT = "No pressure either way — just be honest.";
      var SETTLED_HINT = "Alright, you caught it — honest answer welcome.";

      var views = {
        main: document.getElementById("view-main"),
        yes: document.getElementById("view-yes"),
        no: document.getElementById("view-no")
      };

      var btnYes = document.getElementById("btn-yes");
      var btnNo = document.getElementById("btn-no");
      var dodgeSlot = document.getElementById("dodge-slot");
      var promptHint = document.getElementById("prompt-hint");

      var dodgeCount = 0;
      var lastDodgeAt = 0;
      var isFloating = false;

      function resetDodgeButton() {
        dodgeCount = 0;
        lastDodgeAt = 0;
        isFloating = false;
        btnNo.classList.remove("is-floating", "is-settled");
        btnNo.style.left = "";
        btnNo.style.top = "";
        btnNo.style.transform = "";
        btnNo.textContent = "Not interested";
        if (btnNo.parentNode !== dodgeSlot) {
          dodgeSlot.appendChild(btnNo);
        }
        dodgeSlot.style.minHeight = "";
        btnYes.style.transform = "";
        promptHint.textContent = DEFAULT_HINT;
      }

      function showView(name) {
        if (name !== "main") {
          resetDodgeButton();
        }
        Object.keys(views).forEach(function (k) {
          views[k].classList.toggle("active", k === name);
        });
      }

      function rectsOverlap(a, b, pad) {
        return !(
          a.right + pad < b.left ||
          a.left - pad > b.right ||
          a.bottom + pad < b.top ||
          a.top - pad > b.bottom
        );
      }

      function clamp(val, min, max) {
        return Math.min(Math.max(val, min), max);
      }

      function dodge(pointerX, pointerY) {
        var now = Date.now();
        if (dodgeCount >= MAX_DODGES || now - lastDodgeAt < 380) {
          return false;
        }
        lastDodgeAt = now;

        var startRect = btnNo.getBoundingClientRect();

        if (!isFloating) {
          // Reserve the slot height so the card doesn't jump
          dodgeSlot.style.minHeight = Math.ceil(startRect.height) + "px";

          // Move button to document.body so backdrop-filter on .card doesn't trap position: fixed
          document.body.appendChild(btnNo);
          btnNo.classList.add("is-floating");
          btnNo.style.left = startRect.left + "px";
          btnNo.style.top = startRect.top + "px";
          isFloating = true;
        }

        btnNo.textContent = DODGE_LABELS[Math.min(dodgeCount, DODGE_LABELS.length - 1)];
        dodgeCount += 1;

        // Re-measure after label change so button always fits inside the screen
        var floatingRect = btnNo.getBoundingClientRect();
        var bw = floatingRect.width;
        var bh = floatingRect.height;

        var vw = window.innerWidth;
        var vh = window.innerHeight;
        var padX = 16;
        var padTop = 24;
        var padBottom = 28;
        var minX = padX;
        var maxX = Math.max(padX, vw - bw - padX);
        var minY = padTop;
        var maxY = Math.max(padTop, vh - bh - padBottom);

        var yesRect = btnYes.getBoundingClientRect();
        var currCenterX = startRect.left + startRect.width / 2;
        var currCenterY = startRect.top + startRect.height / 2;
        var px = typeof pointerX === "number" ? pointerX : currCenterX;
        var py = typeof pointerY === "number" ? pointerY : currCenterY;

        var bestX = clamp(startRect.left, minX, maxX);
        var bestY = clamp(startRect.top, minY, maxY);
        var bestScore = -1;

        for (var i = 0; i < 36; i++) {
          var candX = minX + Math.random() * (maxX - minX);
          var candY = minY + Math.random() * (maxY - minY);
          var candRect = {
            left: candX,
            top: candY,
            right: candX + bw,
            bottom: candY + bh
          };

          var overlapsYes = rectsOverlap(candRect, yesRect, 14);
          var cX = candX + bw / 2;
          var cY = candY + bh / 2;
          var distPrev = Math.hypot(cX - currCenterX, cY - currCenterY);
          var distPtr = Math.hypot(cX - px, cY - py);

          if (!overlapsYes && distPrev >= 90 && distPtr >= 90) {
            bestX = candX;
            bestY = candY;
            break;
          }

          var score = (overlapsYes ? 0 : 1000) + Math.min(distPrev, 220) + Math.min(distPtr, 220);
          if (score > bestScore) {
            bestScore = score;
            bestX = candX;
            bestY = candY;
          }
        }

        // Force reflow on first move so the browser animates from startRect to target spot
        void btnNo.offsetWidth;
        btnNo.style.left = Math.round(bestX) + "px";
        btnNo.style.top = Math.round(bestY) + "px";

        // Subtle playful nudge on the Interested button
        var scale = 1 + Math.min(dodgeCount, 5) * 0.012;
        btnYes.style.transform = "scale(" + scale.toFixed(3) + ")";

        if (dodgeCount >= MAX_DODGES) {
          btnNo.classList.add("is-settled");
          promptHint.textContent = SETTLED_HINT;
        } else {
          promptHint.textContent = "Haha, that one's a little shy…";
        }

        return true;
      }

      // Desktop mouse hover dodge
      btnNo.addEventListener("pointerenter", function (e) {
        if (e.pointerType === "mouse" && dodgeCount < MAX_DODGES) {
          dodge(e.clientX, e.clientY);
        }
      });

      // Mobile touch dodge (prevents immediate ghost click while floating)
      btnNo.addEventListener("touchstart", function (e) {
        var now = Date.now();
        if (dodgeCount < MAX_DODGES) {
          e.preventDefault();
          var t = e.touches && e.touches[0];
          dodge(t ? t.clientX : undefined, t ? t.clientY : undefined);
        } else if (now - lastDodgeAt < 450) {
          // Ignore accidental rapid tap right as it settles
          e.preventDefault();
        }
      }, { passive: false });

      // Click handler (allows clicking once settled, guards against rapid accidental double-tap)
      btnNo.addEventListener("click", function (e) {
        var now = Date.now();
        if (dodgeCount < MAX_DODGES) {
          e.preventDefault();
          dodge(e.clientX, e.clientY);
          return;
        }
        if (now - lastDodgeAt < 450) {
          e.preventDefault();
          return;
        }
        showView("no");
      });

      // Keep floating button inside viewport on resize / phone rotation
      window.addEventListener("resize", function () {
        if (!isFloating) return;
        var rect = btnNo.getBoundingClientRect();
        var maxX = Math.max(16, window.innerWidth - rect.width - 16);
        var maxY = Math.max(24, window.innerHeight - rect.height - 28);
        btnNo.style.left = Math.round(clamp(rect.left, 16, maxX)) + "px";
        btnNo.style.top = Math.round(clamp(rect.top, 24, maxY)) + "px";
      });

      btnYes.addEventListener("click", function () {
        showView("yes");
        launchConfetti();
      });

      document.querySelectorAll("[data-back]").forEach(function (btn) {
        btn.addEventListener("click", function () {
          showView("main");
        });
      });

      function copyText(text, done) {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(done).catch(function () {
            fallbackCopy(text, done);
          });
        } else {
          fallbackCopy(text, done);
        }
      }

      function fallbackCopy(text, done) {
        var ta = document.createElement("textarea");
        ta.value = text;
        ta.setAttribute("readonly", "");
        ta.style.position = "fixed";
        ta.style.opacity = "0";
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand("copy"); } catch (e) {}
        document.body.removeChild(ta);
        done();
      }

      document.querySelectorAll("[data-copy-btn]").forEach(function (btn) {
        var original = btn.textContent;
        btn.addEventListener("click", function () {
          copyText(HANDLE, function () {
            btn.textContent = "Copied ✓";
            btn.classList.add("copied");
            setTimeout(function () {
              btn.textContent = original;
              btn.classList.remove("copied");
            }, 1800);
          });
        });
      });

      /* Lightweight confetti burst */
      var canvas = document.getElementById("confetti-canvas");
      var ctx = canvas.getContext("2d");
      var rafId = null;

      function launchConfetti() {
        if (window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
          return;
        }
        var dpr = Math.min(window.devicePixelRatio || 1, 2);
        var w = window.innerWidth;
        var h = window.innerHeight;
        canvas.width = w * dpr;
        canvas.height = h * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        var colors = ["#ff5ca8", "#7c5cff", "#38bdf8", "#feda75", "#34d399", "#ffffff"];
        var pieces = [];
        for (var i = 0; i < 90; i++) {
          var angle = -Math.PI / 2 + (Math.random() - 0.5) * 1.4;
          var speed = 6 + Math.random() * 9;
          pieces.push({
            x: w / 2 + (Math.random() - 0.5) * 40,
            y: h * 0.52,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed - 2,
            size: 5 + Math.random() * 5,
            rot: Math.random() * Math.PI * 2,
            vr: (Math.random() - 0.5) * 0.25,
            color: colors[i % colors.length],
            alpha: 1
          });
        }

        if (rafId) cancelAnimationFrame(rafId);
        var start = performance.now();

        function tick(now) {
          var elapsed = now - start;
          ctx.clearRect(0, 0, w, h);
          var alive = false;

          for (var i = 0; i < pieces.length; i++) {
            var p = pieces[i];
            p.vy += 0.28;
            p.vx *= 0.99;
            p.x += p.vx;
            p.y += p.vy;
            p.rot += p.vr;
            if (elapsed > 1100) {
              p.alpha = Math.max(0, p.alpha - 0.025);
            }
            if (p.alpha > 0 && p.y < h + 30) {
              alive = true;
              ctx.save();
              ctx.globalAlpha = p.alpha;
              ctx.translate(p.x, p.y);
              ctx.rotate(p.rot);
              ctx.fillStyle = p.color;
              ctx.fillRect(-p.size / 2, -p.size / 4, p.size, p.size * 0.55);
              ctx.restore();
            }
          }

          if (alive && elapsed < 3200) {
            rafId = requestAnimationFrame(tick);
          } else {
            ctx.clearRect(0, 0, w, h);
            rafId = null;
          }
        }

        rafId = requestAnimationFrame(tick);
      }
    })();
  </script>
</body>
</html>
# index.html