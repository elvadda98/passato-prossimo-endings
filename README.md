<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="slides-format" content="viewport">
  <title>Passato Prossimo Endings Lesson</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  <style type="text/tailwindcss">
    @theme {
      --color-bg: #f0f7ff;
      --color-bg-deep: #e8f4fd;
      --color-surface: #ffffff;
      --color-text: #17324d;
      --color-text-secondary: #36516d;
      --color-text-muted: #6b8299;
      --color-accent-1: #2563eb;
      --color-accent-2: #f97066;
      --color-accent-3: #d4a574;
      --color-glass-bg: rgba(255,255,255,0.82);
      --color-glass-border: rgba(23,50,77,0.08);
      --color-vignette: rgba(0,0,0,0.04);
      --font-display: 'DM Serif Display', serif;
      --font-body: 'Plus Jakarta Sans', sans-serif;
    }
  </style>
  <style>
    :root { --color-bg: #f0f7ff; --color-text: #17324d; --glow-color-rgb: 37,99,235; --color-glass-bg: rgba(255,255,255,0.82); --color-glass-border: rgba(23,50,77,0.08); --color-accent-1: #2563eb; --color-accent-2: #f97066; --color-accent-3: #d4a574; }
    *, *::before, *::after { box-sizing: border-box; }
    html, body { background: var(--color-bg); margin: 0; }
    body { font-family: 'Plus Jakarta Sans', sans-serif; color: var(--color-text); overflow: hidden; height: 100vh; width: 100vw; }
    .deck { width: 100vw; height: 100vh; position: relative; }
    .slide { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: var(--color-bg); display: flex; flex-direction: column; align-items: center; justify-content: center; opacity: 0; transform: scale(0.95); transition: opacity 0.7s ease, transform 0.7s ease; pointer-events: none; overflow: hidden; }
    .slide.active { opacity: 1; transform: scale(1); pointer-events: all; }
    .slide > .content { position: relative; z-index: 2; width: 100%; max-width: 1200px; padding: clamp(1.5rem, 4vw, 4rem); }
    .nav-controls { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%); display: flex; align-items: center; gap: 16px; z-index: 100; background: rgba(255,255,255,0.8); backdrop-filter: blur(10px); padding: 10px 24px; border-radius: 40px; border: 1px solid rgba(23,50,77,0.08); box-shadow: 0 10px 30px rgba(23,50,77,0.08); }
    .nav-btn { width: 40px; height: 40px; border: none; background: rgba(255,255,255,0.85); color: var(--color-accent-1); border-radius: 50%; font-size: 1.2rem; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: background 0.3s; }
    .nav-btn:hover { background: rgba(37,99,235,0.08); }
    .slide-dots { display: flex; gap: 8px; }
    .slide-dots .dot { width: 10px; height: 10px; border-radius: 50%; background: rgba(23,50,77,0.12); cursor: pointer; transition: background 0.3s, transform 0.3s; }
    .slide-dots .dot.active { background: var(--color-accent-1); transform: scale(1.3); }
    .slide-counter { font-size: 0.8rem; color: #6b8299; min-width: 40px; text-align: center; }
    .reveal { opacity: 0; transform: translateY(20px); }
    @keyframes float-slow { 0%{transform:translate(0,0) scale(1);} 25%{transform:translate(60px,-50px) scale(1.12);} 50%{transform:translate(-40px,40px) scale(0.9);} 75%{transform:translate(50px,20px) scale(1.08);} 100%{transform:translate(0,0) scale(1);} }
    @keyframes float-drift { 0%{transform:translate(0,0) scale(1) rotate(0deg);} 33%{transform:translate(-50px,-60px) scale(1.15) rotate(3deg);} 66%{transform:translate(40px,30px) scale(0.88) rotate(-2deg);} 100%{transform:translate(0,0) scale(1) rotate(0deg);} }
    @keyframes float { 0%,100%{transform:translateY(0);} 50%{transform:translateY(-15px);} }
    .gradient-mesh { position: absolute; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; }
    .blob { position: absolute; border-radius: 50%; filter: blur(80px); animation: float-slow 10s ease-in-out infinite; }
    .blob:nth-child(2) { animation: float-drift 14s ease-in-out infinite; }
    .blob:nth-child(3) { animation: float-slow 18s ease-in-out infinite reverse; }
    .slide::before { content:''; position:absolute; inset:0; z-index:1; pointer-events:none; background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.7' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E"); background-repeat:repeat; background-size:256px 256px; opacity:0.02; }
    .slide::after { content:''; position:absolute; inset:0; z-index:1; pointer-events:none; background: radial-gradient(ellipse at center, transparent 55%, rgba(0,0,0,0.04) 100%); }
    .glass-card { background: rgba(255,255,255,0.84); backdrop-filter: blur(10px); border: 1px solid rgba(23,50,77,0.08); border-radius: 24px; box-shadow: 0 12px 35px rgba(23,50,77,0.08); }
    .hero-emoji { font-size: 110px; margin-bottom: 1rem; animation: float 3s ease-in-out infinite; }
    .table-grid { display: grid; grid-template-columns: 1.2fr 1fr 1fr 1.5fr; gap: 1px; background: rgba(23,50,77,0.08); border-radius: 22px; overflow: hidden; }
    .table-grid > div { background: rgba(255,255,255,0.92); padding: 0.95rem 1rem; font-size: 0.98rem; }
    .table-grid .th { font-weight: 800; color: var(--color-accent-1); background: rgba(37,99,235,0.08); }
    .exercise-box input, .exercise-box select { width: 100%; padding: 0.8rem 0.9rem; border-radius: 14px; border: 1px solid rgba(23,50,77,0.12); background: rgba(255,255,255,0.95); font: inherit; }
    .exercise-box button { border: none; background: linear-gradient(135deg, var(--color-accent-1), #4f87ef); color: white; padding: 0.8rem 1rem; border-radius: 999px; font-weight: 700; cursor: pointer; }
    .exercise-box button:hover { filter: brightness(1.04); }
    .feedback { min-height: 1.5em; font-weight: 700; }
    .feedback.ok { color: #1f7a37; }
    .feedback.no { color: #c43d52; }
    .tiny-note { font-size: 0.86rem; color: #6b8299; }
    .mouse-spotlight { position: fixed; inset: 0; z-index: 99; pointer-events: none; }
    @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.2s !important; } }
  </style>
</head>
<body>
<div class="mouse-spotlight"></div>
<div class="deck">
  <div class="slide slide-1 active" data-slide="1">
    <div class="gradient-mesh">
      <div class="blob" style="width: 440px; height: 440px; top: -80px; right: -80px; background: var(--color-accent-1); opacity: 0.12;"></div>
      <div class="blob" style="width: 280px; height: 280px; bottom: -60px; left: -30px; background: var(--color-accent-2); opacity: 0.1;"></div>
      <div class="blob" style="width: 220px; height: 220px; top: 40%; left: 16%; background: var(--color-accent-3); opacity: 0.08;"></div>
    </div>
    <canvas class="particle-canvas" style="position:absolute; inset:0; z-index:1;"></canvas>
    <div class="content text-center">
      <div class="hero-emoji reveal">🇮🇹</div>
      <h1 class="font-display text-[clamp(2.8rem,6vw,5rem)] font-black bg-linear-to-br from-accent-1 via-accent-2 to-accent-1 bg-clip-text text-transparent tracking-tight mb-4 reveal">Passato prossimo endings</h1>
      <p class="text-[clamp(0.95rem,1.5vw,1.35rem)] text-text-muted tracking-[4px] uppercase reveal">Table first, interactive practice next</p>
    </div>
  </div>

  <div class="slide slide-2" data-slide="2">
    <div class="gradient-mesh">
      <div class="blob" style="width: 330px; height: 330px; top: -60px; right: -40px; background: var(--color-accent-1); opacity: 0.08;"></div>
      <div class="blob" style="width: 240px; height: 240px; bottom: -50px; left: -20px; background: var(--color-accent-3); opacity: 0.08;"></div>
    </div>
    <div class="content">
      <div class="reveal tiny-note uppercase tracking-[0.18em] mb-3">Reference slide</div>
      <h2 class="font-display text-[clamp(2rem,4.2vw,3.2rem)] mb-4 reveal">The endings table</h2>
      <div class="glass-card p-6 reveal">
        <div class="table-grid">
          <div class="th">Pattern</div>
          <div class="th">With avere</div>
          <div class="th">With essere</div>
          <div class="th">Example</div>

          <div>Regular <strong>-are</strong> verbs</div>
          <div><strong>-ato</strong></div>
          <div><strong>-ato / -ata / -ati / -ate</strong></div>
          <div>parlare → <strong>parlato</strong>, arrivare → <strong>arrivata</strong></div>

          <div>Regular <strong>-ere</strong> verbs</div>
          <div><strong>-uto</strong></div>
          <div><strong>-uto / -uta / -uti / -ute</strong></div>
          <div>credere → <strong>creduto</strong></div>

          <div>Regular <strong>-ire</strong> verbs</div>
          <div><strong>-ito</strong></div>
          <div><strong>-ito / -ita / -iti / -ite</strong></div>
          <div>dormire → <strong>dormito</strong>, partire → <strong>partita</strong></div>
        </div>
        <div class="grid grid-cols-2 gap-5 mt-5">
          <div class="glass-card p-5 reveal">
            <div class="font-bold text-accent-1 mb-2">Rule 1</div>
            <div>With <strong>avere</strong>, the participle usually stays in one form: <strong>ho parlato</strong>.</div>
          </div>
          <div class="glass-card p-5 reveal">
            <div class="font-bold text-accent-1 mb-2">Rule 2</div>
            <div>With <strong>essere</strong>, the participle agrees with gender and number: <strong>è arrivata</strong>, <strong>sono partiti</strong>.</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="slide slide-3" data-slide="3">
    <div class="gradient-mesh">
      <div class="blob" style="width: 300px; height: 300px; top: 0; right: 0; background: var(--color-accent-2); opacity: 0.07;"></div>
      <div class="blob" style="width: 220px; height: 220px; bottom: 0; left: 0; background: var(--color-accent-1); opacity: 0.06;"></div>
    </div>
    <div class="content">
      <div class="reveal tiny-note uppercase tracking-[0.18em] mb-3">Recognition practice</div>
      <h2 class="font-display text-[clamp(2rem,4.2vw,3rem)] mb-5 reveal">Choose the correct ending</h2>
      <div class="grid grid-cols-2 gap-6">
        <div class="glass-card p-6 exercise-box reveal" data-answer="parlato">
          <div class="font-bold text-lg mb-2">1. parlare</div>
          <div class="mb-3">Io ho ______ con mia madre.</div>
          <input type="text" id="ex1" placeholder="Type the participle">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex1">Check</button><div class="feedback" id="fb-ex1"></div></div>
        </div>
        <div class="glass-card p-6 exercise-box reveal" data-answer="creduto">
          <div class="font-bold text-lg mb-2">2. credere</div>
          <div class="mb-3">Noi abbiamo ______ alla storia.</div>
          <input type="text" id="ex2" placeholder="Type the participle">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex2">Check</button><div class="feedback" id="fb-ex2"></div></div>
        </div>
        <div class="glass-card p-6 exercise-box reveal" data-answer="dormito">
          <div class="font-bold text-lg mb-2">3. dormire</div>
          <div class="mb-3">Loro hanno ______ poco.</div>
          <input type="text" id="ex3" placeholder="Type the participle">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex3">Check</button><div class="feedback" id="fb-ex3"></div></div>
        </div>
        <div class="glass-card p-6 reveal">
          <div class="font-bold text-lg mb-2">Reminder</div>
          <div class="leading-relaxed">For regular verbs, ask the student to spot the infinitive ending first: <strong>-are</strong>, <strong>-ere</strong>, or <strong>-ire</strong>. Then add <strong>-ato</strong>, <strong>-uto</strong>, or <strong>-ito</strong>.</div>
        </div>
      </div>
    </div>
  </div>

  <div class="slide slide-4" data-slide="4">
    <div class="gradient-mesh">
      <div class="blob" style="width: 320px; height: 320px; top: -20px; right: -40px; background: var(--color-accent-1); opacity: 0.08;"></div>
      <div class="blob" style="width: 250px; height: 250px; bottom: -40px; left: -40px; background: var(--color-accent-2); opacity: 0.08;"></div>
    </div>
    <canvas class="particle-canvas-ambient" style="position:absolute; inset:0; z-index:1;"></canvas>
    <div class="content">
      <div class="reveal tiny-note uppercase tracking-[0.18em] mb-3">Agreement practice</div>
      <h2 class="font-display text-[clamp(2rem,4vw,3rem)] mb-5 reveal">Match the ending to the subject</h2>
      <div class="grid grid-cols-3 gap-5">
        <div class="glass-card p-6 exercise-box reveal" data-answer="arrivata">
          <div class="font-bold text-lg mb-2">1. Anna</div>
          <div class="mb-3">Anna è ______.</div>
          <input type="text" id="ex4" placeholder="Type the ending form">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex4">Check</button><div class="feedback" id="fb-ex4"></div></div>
        </div>
        <div class="glass-card p-6 exercise-box reveal" data-answer="partiti">
          <div class="font-bold text-lg mb-2">2. Marco e Luca</div>
          <div class="mb-3">Marco e Luca sono ______.</div>
          <input type="text" id="ex5" placeholder="Type the ending form">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex5">Check</button><div class="feedback" id="fb-ex5"></div></div>
        </div>
        <div class="glass-card p-6 exercise-box reveal" data-answer="andate">
          <div class="font-bold text-lg mb-2">3. Maria e Anna</div>
          <div class="mb-3">Maria e Anna sono ______.</div>
          <input type="text" id="ex6" placeholder="Type the ending form">
          <div class="flex items-center gap-3 mt-4"><button data-target="ex6">Check</button><div class="feedback" id="fb-ex6"></div></div>
        </div>
      </div>
      <div class="glass-card p-5 mt-5 reveal">
        <strong class="text-accent-1">Fast prompt:</strong> ask your student why each answer is masculine, feminine, singular, or plural before moving on.
      </div>
    </div>
  </div>

  <div class="slide slide-5" data-slide="5">
    <div class="gradient-mesh">
      <div class="blob" style="width: 300px; height: 300px; top: 0; right: -30px; background: var(--color-accent-3); opacity: 0.08;"></div>
      <div class="blob" style="width: 230px; height: 230px; bottom: -30px; left: 20px; background: var(--color-accent-1); opacity: 0.07;"></div>
    </div>
    <div class="content">
      <div class="reveal tiny-note uppercase tracking-[0.18em] mb-3">Teacher prompt</div>
      <h2 class="font-display text-[clamp(2rem,4vw,3rem)] mb-5 reveal">Quick production task</h2>
      <div class="grid grid-cols-2 gap-6">
        <div class="glass-card p-7 reveal">
          <div class="font-bold text-lg mb-3">Ask the student to complete:</div>
          <ul class="space-y-3 text-[1.05rem] leading-relaxed">
            <li>1. Ieri ho ______.</li>
            <li>2. Stamattina sono ______.</li>
            <li>3. I miei amici sono ______.</li>
            <li>4. Noi abbiamo ______.</li>
          </ul>
        </div>
        <div class="glass-card p-7 reveal">
          <div class="font-bold text-lg mb-3">Model answers</div>
          <ul class="space-y-3 text-[1.05rem] leading-relaxed">
            <li>Ho parlato con un'amica.</li>
            <li>Sono arrivata tardi.</li>
            <li>Sono partiti presto.</li>
            <li>Abbiamo dormito poco.</li>
          </ul>
        </div>
      </div>
    </div>
  </div>

  <div class="slide slide-6" data-slide="6">
    <div class="gradient-mesh">
      <div class="blob" style="width: 420px; height: 420px; top: -60px; right: -60px; background: var(--color-accent-1); opacity: 0.12;"></div>
      <div class="blob" style="width: 280px; height: 280px; bottom: -60px; left: -20px; background: var(--color-accent-2); opacity: 0.1;"></div>
      <div class="blob" style="width: 220px; height: 220px; top: 45%; left: 18%; background: var(--color-accent-3); opacity: 0.08;"></div>
    </div>
    <canvas class="particle-canvas" style="position:absolute; inset:0; z-index:1;"></canvas>
    <div class="content text-center">
      <div class="hero-emoji reveal">✍️</div>
      <h2 class="font-display text-[clamp(2.5rem,5vw,4rem)] bg-linear-to-br from-accent-1 via-accent-2 to-accent-1 bg-clip-text text-transparent mb-4 reveal">Ready for the lesson</h2>
      <p class="text-[clamp(1rem,1.6vw,1.3rem)] text-text-secondary max-w-3xl mx-auto reveal">Use slide 2 as the handout table, then move through the exercises one by one. The student sees the pattern, applies the endings, and finishes with short personal sentences.</p>
    </div>
  </div>
</div>

<div class="nav-controls">
  <button class="nav-btn" aria-label="Previous slide" onclick="changeSlide(-1)">&#8249;</button>
  <div class="slide-dots" id="dots"></div>
  <button class="nav-btn" aria-label="Next slide" onclick="changeSlide(1)">&#8250;</button>
  <span class="slide-counter" id="counter">1 / 6</span>
</div>

<script>
  let current = 1;
  const total = document.querySelectorAll('.slide').length;
  const dotsContainer = document.getElementById('dots');
  const counter = document.getElementById('counter');
  for (let i = 1; i <= total; i++) { const dot = document.createElement('div'); dot.className = 'dot' + (i === 1 ? ' active' : ''); dot.onclick = () => goToSlide(i); dotsContainer.appendChild(dot); }
  function goToSlide(n) {
    const prev = document.querySelector('.slide.active');
    const next = document.querySelector(`.slide[data-slide="${n}"]`);
    if (prev) prev.classList.remove('active');
    if (next) { next.classList.add('active'); animateSlide(next); }
    current = n; updateNav();
  }
  function changeSlide(dir) { let next = current + dir; if (next < 1) next = total; if (next > total) next = 1; goToSlide(next); }
  function updateNav() { document.querySelectorAll('.dot').forEach((d, i) => d.classList.toggle('active', i + 1 === current)); counter.textContent = current + ' / ' + total; }
  document.addEventListener('keydown', (e) => { if (e.key === 'ArrowRight' || e.key === ' ') { e.preventDefault(); changeSlide(1); } if (e.key === 'ArrowLeft') { e.preventDefault(); changeSlide(-1); } });
  let touchStartX = 0;
  document.addEventListener('touchstart', (e) => { touchStartX = e.touches[0].clientX; });
  document.addEventListener('touchend', (e) => { const diff = touchStartX - e.changedTouches[0].clientX; if (Math.abs(diff) > 50) changeSlide(diff > 0 ? 1 : -1); });
  function animateSlide(slide) {
    slide.querySelectorAll('.reveal').forEach((el, i) => {
      el.style.transition = 'none'; el.style.opacity = '0'; el.style.transform = 'translateY(20px)'; el.offsetHeight;
      const delay = i * 0.08;
      el.style.transition = `opacity 0.35s ease ${delay}s, transform 0.35s ease ${delay}s`;
      el.style.opacity = '1'; el.style.transform = 'translateY(0px)';
    });
  }
  document.addEventListener('mousemove', (e) => {
    const spotlight = document.querySelector('.mouse-spotlight');
    spotlight.style.background = `radial-gradient(600px circle at ${e.clientX}px ${e.clientY}px, rgba(37,99,235,0.06), transparent 40%)`;
  });
  window.initParticles = function(canvas, options) {
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    canvas.width = canvas.offsetWidth; canvas.height = canvas.offsetHeight;
    const interactive = options.interactive !== false;
    const count = options.count || (interactive ? 55 : 18);
    let mx = -1000, my = -1000;
    const particles = Array.from({ length: count }, () => ({ x: Math.random() * canvas.width, y: Math.random() * canvas.height, vx: (Math.random()-0.5)*0.3, vy: (Math.random()-0.5)*0.3, size: Math.random()*2.5+0.8, alpha: Math.random()*0.35+0.1 }));
    if (interactive) {
      canvas.addEventListener('mousemove', (e) => { const rect = canvas.getBoundingClientRect(); mx = e.clientX - rect.left; my = e.clientY - rect.top; });
      canvas.addEventListener('mouseleave', () => { mx = -1000; my = -1000; });
    }
    (function animate(){
      ctx.clearRect(0,0,canvas.width,canvas.height);
      particles.forEach(p => {
        if (interactive) {
          const dx = p.x - mx, dy = p.y - my, dist = Math.sqrt(dx*dx + dy*dy);
          if (dist < 120 && dist > 0) { const force = (120 - dist)/120*2; p.vx += (dx/dist)*force*0.1; p.vy += (dy/dist)*force*0.1; }
        }
        p.vx *= 0.98; p.vy *= 0.98; p.x += p.vx; p.y += p.vy;
        if (p.x < 0) p.x = canvas.width; if (p.x > canvas.width) p.x = 0;
        if (p.y < 0) p.y = canvas.height; if (p.y > canvas.height) p.y = 0;
        ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI*2); ctx.fillStyle = `rgba(37,99,235,${p.alpha})`; ctx.fill();
      });
      requestAnimationFrame(animate);
    })();
  };
  document.querySelectorAll('.particle-canvas').forEach(c => window.initParticles(c, { interactive: true, count: 55 }));
  document.querySelectorAll('.particle-canvas-ambient').forEach(c => window.initParticles(c, { interactive: false, count: 18 }));

  const normalize = s => s.trim().toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
  document.querySelectorAll('.exercise-box button[data-target]').forEach(btn => {
    btn.addEventListener('click', () => {
      const id = btn.dataset.target;
      const input = document.getElementById(id);
      const card = btn.closest('.exercise-box');
      const answer = normalize(card.dataset.answer || '');
      const value = normalize(input.value || '');
      const fb = document.getElementById('fb-' + id);
      if (!value) { fb.textContent = 'Write an answer first.'; fb.className = 'feedback no'; return; }
      if (value === answer) { fb.textContent = 'Correct.'; fb.className = 'feedback ok'; }
      else { fb.textContent = 'Try again.'; fb.className = 'feedback no'; }
    });
  });
  try { animateSlide(document.querySelector('.slide.active')); } catch(e) {}
</script>
</body>
</html>
