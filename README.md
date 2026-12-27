<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Our Moments — Birthday Gift Builder</title>
  <style>
    :root {
      --bg: #faf6f1;
      --peach: #f6e4d6;
      --peach-deep: #e6c6ad;
      --accent: #c95b36;
      --ink: #2a211b;
      --muted: #6e5e53;
      --card: #ffffff;
      --border: #ead9cc;
      --pink: #eb6fa6;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--ink);
      min-height: 100vh;
    }
    .topbar {
      position: sticky;
      top: 0;
      z-index: 20;
      background: var(--peach);
      padding: 14px 18px 12px;
      border-bottom: 1px solid var(--border);
    }
    .dots {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-bottom: 8px;
    }
    .dot {
      width: 8px; height: 8px; border-radius: 999px;
      background: #d8b9a3; transition: .25s;
    }
    .dot.active { width: 26px; background: var(--accent); }
    .topbar-row {
      display: flex; align-items: center; justify-content: space-between;
      max-width: 480px; margin: 0 auto;
    }
    .title { font-weight: 700; font-size: 1.05rem; margin: 0; }
    .music-btn {
      border: none; background: rgba(42,33,27,.12); color: var(--ink);
      padding: 7px 12px; border-radius: 999px; font-weight: 600; font-size: .82rem;
      cursor: pointer;
    }
    .wrap {
      max-width: 480px;
      margin: 0 auto;
      padding: 18px 16px 110px;
    }
    .step { display: none; animation: fade .25s ease; }
    .step.active { display: block; }
    @keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

    .field-group { margin-bottom: 18px; }
    .tab-label {
      display: inline-block; background: var(--peach); color: var(--accent);
      font-weight: 700; font-size: .8rem; padding: 5px 12px;
      border-radius: 10px 10px 0 0; border: 1px solid var(--border); border-bottom: none;
    }
    input[type="text"], textarea, select {
      width: 100%; padding: 14px; border-radius: 0 14px 14px 14px;
      border: 1.5px solid var(--border); background: var(--card);
      font-size: 1rem; color: var(--ink); outline: none;
    }
    textarea { border-radius: 14px; min-height: 92px; resize: vertical; }
    input:focus, textarea:focus, select:focus { border-color: var(--accent); }

    .grid-4 {
      display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px;
    }
    .choice {
      position: relative; background: var(--card); border: 1.5px solid var(--border);
      border-radius: 16px; padding: 14px 10px; text-align: center; cursor: pointer;
      transition: .2s;
    }
    .choice.selected { border-color: var(--accent); background: #fff7f2; box-shadow: 0 6px 18px rgba(201,91,54,.12); }
    .choice .emoji { font-size: 2rem; display: block; margin-bottom: 6px; }
    .choice .name { font-weight: 700; font-size: .92rem; }
    .check {
      display: none; position: absolute; top: -7px; right: -7px;
      width: 22px; height: 22px; border-radius: 999px; background: var(--accent);
      color: #fff; font-size: .75rem; line-height: 22px; font-weight: 700;
    }
    .choice.selected .check { display: block; }

    .peek {
      display: flex; gap: 12px; align-items: center;
      background: var(--peach); border-radius: 16px; padding: 12px; margin: 16px 0;
    }
    .peek-badge {
      background: #fff; border: 2px dashed var(--accent); border-radius: 12px;
      padding: 10px; font-weight: 800; font-size: .78rem; color: var(--accent);
      min-width: 96px; text-align: center;
    }
    .cake-card {
      display: flex; gap: 14px; align-items: center;
      background: var(--card); border: 1.5px solid var(--border);
      border-radius: 16px; padding: 14px; margin-bottom: 12px; cursor: pointer;
    }
    .cake-card.selected { border-color: var(--accent); background: #fff7f2; }
    .cake-icon {
      width: 58px; height: 58px; border-radius: 14px;
      display: grid; place-items: center; font-size: 1.8rem;
      background: var(--peach);
    }

    .song-box {
      background: var(--card); border: 1.5px solid var(--border);
      border-radius: 16px; padding: 14px; margin-top: 14px;
    }
    .song-box small { color: var(--muted); display: block; margin-top: 8px; }

    .phone-frame {
      background: #171412; border-radius: 34px; padding: 12px;
      box-shadow: 0 20px 45px rgba(0,0,0,.18);
    }
    .screen {
      background: #fff9f5; border-radius: 24px; padding: 18px 14px; text-align: center;
    }
    .tag {
      display: inline-block; background: #ffe4ef; color: #b8326a;
      font-size: .75rem; font-weight: 700; padding: 4px 10px; border-radius: 999px;
    }
    .polaroid {
      background: #fff; padding: 10px 10px 26px; border-radius: 10px;
      box-shadow: 0 10px 24px rgba(0,0,0,.1); margin: 14px auto; max-width: 280px;
      transform: rotate(-1.5deg);
    }
    .polaroid img {
      width: 100%; height: 220px; object-fit: cover; border-radius: 6px; background: #f2e6dc;
    }
    .caption {
      font-family: Georgia, serif; font-style: italic; color: var(--muted);
      margin-top: 10px; font-size: .95rem;
    }
    .pill-btn {
      width: 100%; border: none; border-radius: 999px; padding: 14px;
      font-weight: 700; font-size: 1rem; color: #fff; cursor: pointer;
      background: linear-gradient(90deg, var(--pink), var(--accent));
      margin-top: 10px;
    }
    .footer-bar {
      position: fixed; left: 0; right: 0; bottom: 0;
      background: rgba(250,246,241,.95); backdrop-filter: blur(8px);
      border-top: 1px solid var(--border); padding: 12px 16px;
    }
    .footer-inner {
      max-width: 480px; margin: 0 auto; display: flex; gap: 10px;
    }
    .btn-sec {
      padding: 14px 16px; border-radius: 14px; border: 1.5px solid var(--border);
      background: #fff; font-weight: 700; cursor: pointer;
    }
    .btn-pri {
      flex: 1; padding: 14px; border-radius: 14px; border: none;
      background: var(--peach-deep); color: var(--ink); font-weight: 800; font-size: 1rem;
      cursor: pointer;
    }
    .btn-pri.ready { background: var(--accent); color: #fff; }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="dots">
      <div class="dot active" id="d0"></div>
      <div class="dot" id="d1"></div>
      <div class="dot" id="d2"></div>
    </div>
    <div class="topbar-row">
      <h1 class="title" id="stepTitle">Who's the birthday star?</h1>
      <button class="music-btn" id="musicToggle" type="button">♪ Play Song</button>
    </div>
  </div>

  <div class="wrap">
    <!-- STEP 1 -->
    <section class="step active" id="step0">
      <div class="field-group">
        <div class="tab-label">Their name</div>
        <input type="text" id="theirName" placeholder="e.g. Pawandeep" />
      </div>

      <div class="field-group">
        <p style="font-weight:700; margin:0 0 10px;">Who is this gift for?</p>
        <div class="grid-4" id="relationGrid">
          <div class="choice" data-val="Best friend"><span class="check">✓</span><span class="emoji">🦊🐶</span><span class="name">Best friend</span></div>
          <div class="choice selected" data-val="Partner"><span class="check">✓</span><span class="emoji">🐰🧸</span><span class="name">Partner</span></div>
          <div class="choice" data-val="Crush"><span class="check">✓</span><span class="emoji">🐱✈️</span><span class="name">Crush</span></div>
          <div class="choice" data-val="Brother / sister"><span class="check">✓</span><span class="emoji">🐱🎉</span><span class="name">Brother / sister</span></div>
        </div>
      </div>

      <div class="peek">
        <div class="peek-badge">EXHIBIT A<br/>your year</div>
        <div>
          <strong>A peek at their gift</strong>
          <div style="font-size:.88rem; color:var(--muted);">Warm memories, cake reveal &amp; their favourite song.</div>
        </div>
      </div>

      <div class="field-group">
        <div class="tab-label">Your name</div>
        <input type="text" id="yourName" placeholder="e.g. Ekam" />
      </div>
    </section>

    <!-- STEP 2 -->
    <section class="step" id="step1">
      <div id="cakeList">
        <div class="cake-card selected" data-cake="Midnight Chocolate 🍫">
          <div class="cake-icon">🍫</div>
          <div><strong>Midnight Chocolate</strong><div style="color:var(--muted); font-size:.88rem;">Rich, dark &amp; dreamy</div></div>
        </div>
        <div class="cake-card" data-cake="Strawberry Blush 🍓">
          <div class="cake-icon">🍓</div>
          <div><strong>Strawberry Blush</strong><div style="color:var(--muted); font-size:.88rem;">Soft, sweet &amp; rosy</div></div>
        </div>
        <div class="cake-card" data-cake="Vanilla Gold ✨">
          <div class="cake-icon">🎂</div>
          <div><strong>Vanilla Gold</strong><div style="color:var(--muted); font-size:.88rem;">Classic, warm &amp; glowing</div></div>
        </div>
      </div>

      <div class="song-box">
        <label for="songSelect" style="font-weight:700; display:block; margin-bottom:8px;">Favourite song</label>
        <select id="songSelect">
          <option value="lofi">Soft Piano Lofi (Built-in)</option>
          <option value="warm">Warm Acoustic Chords (Built-in)</option>
          <option value="custom">Custom MP3 / Audio File</option>
        </select>
        <input type="file" id="songFile" accept="audio/*" style="margin-top:10px; display:none;" />
        <small>Tip: Upload a client's MP3/voice note or pick a built-in tune.</small>
      </div>

      <div class="field-group" style="margin-top:14px;">
        <div class="tab-label">Love note</div>
        <textarea id="loveNote" placeholder="Write a short birthday wish..."></textarea>
      </div>

      <div class="field-group">
        <div class="tab-label">Upload photos (up to 3 for preview)</div>
        <input type="file" id="photoInput" accept="image/*" multiple style="background:#fff; padding:10px; border-radius:12px; width:100%;" />
      </div>
    </section>

    <!-- STEP 3: PREVIEW -->
    <section class="step" id="step2">
      <div class="phone-frame">
        <div class="screen">
          <span class="tag" id="previewTag">♥ Made for Partner</span>
          <h2 id="previewHeading" style="margin:10px 0 4px;">Happy Birthday!</h2>
          <div id="previewCake" style="font-size:.88rem; color:var(--muted);">Cake: Midnight Chocolate 🍫</div>

          <div class="polaroid">
            <img id="previewImg" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='300'%3E%3Crect fill='%23f6e4d6' width='400' height='300'/%3E%3Ctext x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='%238c6d56' font-family='sans-serif' font-size='22'%3EAdd Photos in Step 2%3C/text%3E%3C/svg%3E" alt="Memory" />
            <div class="caption" id="previewCaption">us being us</div>
          </div>

          <button class="pill-btn" type="button" id="nextPhotoBtn">Next memory →</button>
          <p id="previewNote" style="margin-top:14px; font-size:.94rem; line-height:1.5;"></p>
          <div id="previewFrom" style="font-size:.84rem; color:var(--muted); margin-top:8px;"></div>
        </div>
      </div>
    </section>
  </div>

  <div class="footer-bar">
    <div class="footer-inner">
      <button class="btn-sec" id="backBtn" type="button" style="display:none;">←</button>
      <button class="btn-pri ready" id="nextBtn" type="button">Let's begin →</button>
    </div>
  </div>

  <audio id="audioEl" loop></audio>
  <script>
    const titles = ["Who's the birthday star?", "Pick their cake & song", "Live gift preview"];
    let step = 0, relation = "Partner", cake = "Midnight Chocolate 🍫";
    let photos = [], photoIdx = 0, playing = false, audioCtx, oscInterval;

    const stepEls = [0,1,2].map(i => document.getElementById("step"+i));
    const dotEls = [0,1,2].map(i => document.getElementById("d"+i));
    const backBtn = document.getElementById("backBtn");
    const nextBtn = document.getElementById("nextBtn");
    const audioEl = document.getElementById("audioEl");
    const songSelect = document.getElementById("songSelect");
    const songFile = document.getElementById("songFile");

    document.querySelectorAll(".choice").forEach(el => {
      el.onclick = () => {
        document.querySelectorAll(".choice").forEach(c => c.classList.remove("selected"));
        el.classList.add("selected");
        relation = el.dataset.val;
      };
    });

    document.querySelectorAll(".cake-card").forEach(el => {
      el.onclick = () => {
        document.querySelectorAll(".cake-card").forEach(c => c.classList.remove("selected"));
        el.classList.add("selected");
        cake = el.dataset.cake;
      };
    });

    songSelect.onchange = () => {
      songFile.style.display = songSelect.value === "custom" ? "block" : "none";
    };

    songFile.onchange = e => {
      const f = e.target.files[0];
      if (!f) return;
      stopSynth();
      audioEl.src = URL.createObjectURL(f);
      audioEl.play().catch(()=>{});
      playing = true;
      document.getElementById("musicToggle").textContent = "❚❚ Pause";
    };

    document.getElementById("photoInput").onchange = e => {
      const files = [...e.target.files].slice(0, 3);
      photos = files.map(f => URL.createObjectURL(f));
      photoIdx = 0;
    };

    function startSynth(mode) {
      stopSynth();
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      audioCtx = audioCtx || new Ctx();
      const notes = mode === "warm" ? [261.63, 329.63, 392.0, 493.88] : [220, 261.63, 329.63, 392];
      let i = 0;
      oscInterval = setInterval(() => {
        const o = audioCtx.createOscillator();
        const g = audioCtx.createGain();
        o.type = "sine";
        o.frequency.value = notes[i++ % notes.length];
        g.gain.setValueAtTime(0.04, audioCtx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 1.1);
        o.connect(g); g.connect(audioCtx.destination);
        o.start(); o.stop(audioCtx.currentTime + 1.15);
      }, 950);
    }

    function stopSynth() {
      clearInterval(oscInterval);
      audioEl.pause();
    }

    document.getElementById("musicToggle").onclick = () => {
      const btn = document.getElementById("musicToggle");
      if (!playing) {
        if (songSelect.value === "custom" && audioEl.src) {
          audioEl.play().catch(()=>{});
        } else {
          startSynth(songSelect.value);
        }
        playing = true; btn.textContent = "❚❚ Pause";
      } else {
        stopSynth();
        playing = false; btn.textContent = "♪ Play Song";
      }
    };

    function renderPreview() {
      const their = document.getElementById("theirName").value.trim() || "You";
      const yours = document.getElementById("yourName").value.trim() || "Someone Special";
      const note = document.getElementById("loveNote").value.trim() || "Every moment with you feels like a celebration.";
      document.getElementById("previewTag").textContent = `♥ Made for ${relation}`;
      document.getElementById("previewHeading").textContent = `Happy Birthday, ${their}!`;
      document.getElementById("previewCake").textContent = `Cake: ${cake}`;
      document.getElementById("previewNote").textContent = `“${note}”`;
      document.getElementById("previewFrom").textContent = `With love — ${yours}`;
      if (photos.length) {
        document.getElementById("previewImg").src = photos[photoIdx % photos.length];
        document.getElementById("previewCaption").textContent = `memory ${ (photoIdx % photos.length) + 1 } of ${photos.length}`;
      }
    }

    document.getElementById("nextPhotoBtn").onclick = () => {
      if (!photos.length) return;
      photoIdx = (photoIdx + 1) % photos.length;
      renderPreview();
    };

    function updateUI() {
      stepEls.forEach((el, i) => el.classList.toggle("active", i === step));
      dotEls.forEach((el, i) => el.classList.toggle("active", i === step));
      document.getElementById("stepTitle").textContent = titles[step];
      backBtn.style.display = step > 0 ? "inline-block" : "none";
      nextBtn.textContent = step === 0 ? "Continue →" : step === 1 ? "Preview gift →" : "Copy summary";
      if (step === 2) renderPreview();
    }

    backBtn.onclick = () => { if (step > 0) { step--; updateUI(); } };
    nextBtn.onclick = () => {
      if (step < 2) { step++; updateUI(); }
      else {
        const text = `${document.getElementById("previewHeading").textContent} (${cake}) — ${document.getElementById("previewFrom").textContent}`;
        navigator.clipboard?.writeText(text);
        nextBtn.textContent = "Copied ✓";
      }
    };
  </script>
</body>
</html>