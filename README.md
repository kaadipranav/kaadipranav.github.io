<div align="center">
  <img src="https://raw.githubusercontent.com/kaadipranav/kaadipranav/refs/heads/main/assets/1.png"/>
</div>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KAADZ — Deterministic Runtime Governance</title>
  <meta name="description" content="Kaadz — Founder of WatchLLM. Agents are probabilistic. Infrastructure cannot be." />
  
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=JetBrains+Mono:wght@400;700;800&family=Space+Grotesk:wght@400;700&display=swap" rel="stylesheet">
  
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --bg:     #050505;
      --fg:     #F4F4F4;
      --red:    #FF2200;
      --volt:   #CCFF00;
      --blue:   #0033FF;
      --grid:   rgba(255,255,255,0.06);
      
      --font-display: 'Anton', sans-serif;
      --font-mono: 'JetBrains Mono', monospace;
      --font-body: 'Space Grotesk', sans-serif;
    }

    html { scroll-behavior: smooth; background: var(--bg); }
    body {
      font-family: var(--font-body);
      background: var(--bg); color: var(--fg);
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }
    ::selection { background: var(--volt); color: var(--bg); }

    /* ═══════════════════════════════════════════
       CUSTOM SCROLLBAR & CURSOR
    ═══════════════════════════════════════════ */
    ::-webkit-scrollbar { width: 10px; }
    ::-webkit-scrollbar-track { background: var(--bg); border-left: 1px solid var(--grid); }
    ::-webkit-scrollbar-thumb { background: var(--red); }
    ::-webkit-scrollbar-thumb:hover { background: var(--volt); }

    /* Volt Yellow Crosshair */
    body, html {
      cursor: url("data:image/svg+xml,%3Csvg width='24' height='24' viewBox='0 0 24 24' xmlns='http://www.w3.org/2000/svg'%3E%3Crect x='11' y='0' width='2' height='24' fill='%23CCFF00'/%3E%3Crect x='0' y='11' width='24' height='2' fill='%23CCFF00'/%3E%3C/svg%3E") 12 12, crosshair;
    }
    
    /* Acid Red Solid Block for links */
    a, a *, button, button *, .work-row {
      cursor: url("data:image/svg+xml,%3Csvg width='16' height='16' viewBox='0 0 16 16' xmlns='http://www.w3.org/2000/svg'%3E%3Crect x='0' y='0' width='16' height='16' fill='%23FF2200'/%3E%3C/svg%3E") 8 8, pointer !important;
    }

    /* Subtle print grain */
    body::after {
      content: ''; position: fixed; inset: 0; z-index: 9999;
      pointer-events: none; opacity: 0.03;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    /* ═══════════════════════════════════════════
       THE MONOLITH: BACKGROUND ARCHITECTURE
    ═══════════════════════════════════════════ */
    .bg-layer {
      position: fixed; inset: 0; z-index: 0;
      pointer-events: none;
    }

    /* The Relentless Grid */
    .grid-layer {
      position: absolute; inset: 0; z-index: 1;
    }
    .gl-v { position: absolute; top: 0; bottom: 0; width: 1px; background: var(--grid); }
    .gl-h { position: absolute; left: 0; right: 0; height: 1px; background: var(--grid); }

    /* The Massive Sticky Type */
    .type-layer {
      position: absolute; inset: 4vw; z-index: 2;
      display: flex; flex-direction: column; justify-content: space-between;
    }
    .tl-row {
      font-family: var(--font-display);
      text-transform: uppercase; white-space: nowrap;
      line-height: 0.8; letter-spacing: -0.01em;
    }
    .c-white { color: rgba(255,255,255,0.85); }
    .c-stroke { color: transparent; -webkit-text-stroke: 3px rgba(255,255,255,0.4); }
    .c-red { color: var(--red); }
    .c-volt { color: var(--volt); }

    /* ═══════════════════════════════════════════
       THE CONTENT LAYER
    ═══════════════════════════════════════════ */
    .content-layer {
      position: relative; z-index: 10;
      width: 100%;
    }
    
    /* Pushes content down so the user sees the massive text on load */
    .hero-spacer { height: 80vh; }

    .flow-container {
      display: flex; flex-direction: column; gap: 15vh;
      padding: 0 4vw 15vh 4vw;
    }

    /* Structural Architectural Blocks */
    .c-block {
      padding: 4vw; width: 85%; max-width: 1200px;
      box-shadow: 16px 16px 0px rgba(0,0,0,0.5);
      position: relative;
    }
    .block-dark { background: rgba(10,10,10,0.95); backdrop-filter: blur(10px); color: var(--fg); border: 2px solid rgba(255,255,255,0.1); margin-left: 0; }
    .block-red { background: var(--red); color: var(--bg); border: 2px solid var(--red); align-self: flex-end; margin-right: 0; box-shadow: -16px 16px 0px rgba(0,0,0,0.8); }
    .block-white { background: var(--fg); color: var(--bg); border: 2px solid var(--fg); margin-left: 0; box-shadow: 16px 16px 0px rgba(0,0,0,0.8); }
    .block-volt { background: var(--volt); color: var(--bg); border: 2px solid var(--volt); align-self: flex-end; margin-right: 0; box-shadow: -16px 16px 0px rgba(0,0,0,0.8); }

    .b-label {
      font-family: var(--font-mono); font-size: 13px; font-weight: 800;
      letter-spacing: 0.15em; border-bottom: 2px solid currentColor;
      padding-bottom: 1vw; margin-bottom: 3vw; display: inline-block;
    }

    /* Bio specific */
    .bio-text {
      font-family: var(--font-mono); font-size: clamp(14px, 2vw, 24px);
      line-height: 1.7; font-weight: 700; text-transform: uppercase;
      letter-spacing: 0.04em; max-width: 800px;
    }
    .bio-text strong { color: var(--red); }
    .b-link {
      display: inline-block; margin-top: 3vw;
      font-family: var(--font-mono); font-size: 14px; font-weight: 800;
      letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--bg); background: var(--fg);
      padding: 16px 32px; text-decoration: none; transition: background 0.2s;
    }
    .b-link:hover { background: var(--red); color: var(--fg); }

    /* Axiom specific */
    .axiom-head {
      font-family: var(--font-display); font-size: clamp(60px, 12vw, 180px);
      line-height: 0.8; text-transform: uppercase; margin-bottom: 4vw;
    }
    .axiom-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 4vw;
    }
    .ax-item { border-top: 2px solid currentColor; padding-top: 2vw; }
    .ax-num { font-family: var(--font-display); font-size: 40px; margin-bottom: 1vw; }
    .ax-desc {
      font-family: var(--font-mono); font-size: 13px; font-weight: 700;
      line-height: 1.6; text-transform: uppercase; letter-spacing: 0.05em;
    }
    .ax-desc em { font-style: normal; background: var(--bg); color: var(--red); padding: 2px 6px; }

    /* Works specific */
    .works-head {
      font-family: var(--font-display); font-size: clamp(50px, 10vw, 150px);
      line-height: 0.8; text-transform: uppercase; margin-bottom: 4vw;
    }
    .work-row {
      display: flex; justify-content: space-between; align-items: center;
      padding: 2vw 0; border-bottom: 2px solid currentColor;
      text-decoration: none; color: inherit; transition: padding 0.2s;
    }
    .work-row:last-child { border-bottom: none; }
    .work-row:hover { padding-left: 2vw; padding-right: 2vw; background: var(--blue); color: var(--fg); border-color: transparent; }
    
    .w-name { font-family: var(--font-display); font-size: clamp(32px, 6vw, 80px); line-height: 0.9; text-transform: uppercase; }
    .w-desc {
      font-family: var(--font-mono); font-size: 12px; font-weight: 700;
      text-transform: uppercase; letter-spacing: 0.05em;
      text-align: right; max-width: 320px; line-height: 1.5;
    }

    /* Connect specific */
    .conn-head {
      font-family: var(--font-display); font-size: clamp(50px, 11vw, 160px);
      line-height: 0.8; text-transform: uppercase; margin-bottom: 4vw;
    }
    .conn-links { display: flex; flex-wrap: wrap; gap: 1vw; }
    .c-link {
      background: var(--bg); color: var(--fg);
      font-family: var(--font-mono); font-size: 14px; font-weight: 800;
      letter-spacing: 0.15em; text-transform: uppercase; text-decoration: none;
      padding: 20px 32px; transition: transform 0.2s, background 0.2s;
    }
    .c-link:hover { transform: translateY(-4px); background: var(--red); color: var(--fg); box-shadow: 8px 8px 0px rgba(0,0,0,1); }

    /* ═══════════════════════════════════════════
       RESPONSIVE
    ═══════════════════════════════════════════ */
    @media (max-width: 900px) {
      .c-block { width: 100%; padding: 6vw; margin-left: 0; margin-right: 0; align-self: center; box-shadow: 8px 8px 0px rgba(0,0,0,1); }
      .work-row { flex-direction: column; align-items: flex-start; gap: 2vw; }
      .w-desc { text-align: left; max-width: 100%; }
      .conn-links { flex-direction: column; width: 100%; }
      .c-link { text-align: center; }
    }
  </style>
</head>
<body>

<!-- THE MONOLITH CANVAS -->
<div class="bg-layer">
  <div class="grid-layer">
    <!-- Vertical structural lines -->
    <div class="gl-v" style="left: 4vw;"></div>
    <div class="gl-v" style="left: 20vw;"></div>
    <div class="gl-v" style="left: 50vw;"></div>
    <div class="gl-v" style="left: 80vw;"></div>
    <div class="gl-v" style="right: 4vw;"></div>
    
    <!-- Horizontal structural lines -->
    <div class="gl-h" style="top: 4vw;"></div>
    <div class="gl-h" style="top: 25vh;"></div>
    <div class="gl-h" style="top: 50vh;"></div>
    <div class="gl-h" style="top: 75vh;"></div>
    <div class="gl-h" style="bottom: 4vw;"></div>
  </div>

  <div class="type-layer" id="bgType">
    <div class="tl-row c-white">AGENTS ARE</div>
    <div class="tl-row c-stroke">PROBABILISTIC.</div>
    <div class="tl-row c-red">INFRASTRUCTURE</div>
    <div class="tl-row c-volt">CANNOT BE.</div>
  </div>
</div>

<!-- THE CONTENT OVERLAY -->
<div class="content-layer">
  
  <div class="hero-spacer"></div>

  <div class="flow-container">
    
    <!-- 01 IDENTITY -->
    <div class="c-block block-dark reveal">
      <div class="b-label">01 // IDENTITY</div>
      <div class="bio-text">
        <strong>Founder of WatchLLM.</strong> Engineering deterministic runtime governance and static AST interceptors for autonomous coding agents. Zero ML inference in the enforcement loop.
      </div>
      <a href="https://watchllm.dev" target="_blank" class="b-link">WATCHLLM.DEV ↗</a>
    </div>

    <!-- 02 AXIOMS -->
    <div class="c-block block-red reveal">
      <div class="b-label">02 // AXIOMS</div>
      <h2 class="axiom-head">GOVERNANCE<br>PRIMITIVES.</h2>
      
      <div class="axiom-grid">
        <div class="ax-item">
          <div class="ax-num">01</div>
          <div class="ax-desc">
            <strong>STATIC AST INTERCEPTION</strong><br><br>
            Parses agent-generated code into strict syntax trees. <em>Zero ML hallucination</em> in the verification loop. Identical syntax yields identical evaluation.
          </div>
        </div>
        <div class="ax-item">
          <div class="ax-num">02</div>
          <div class="ax-desc">
            <strong>ZERO-GC WASM RUNTIME</strong><br><br>
            Policies compile to ultra-lightweight WebAssembly sandboxes in Rust. <em>Sub-millisecond latency.</em> Air-gapped from the LLM.
          </div>
        </div>
        <div class="ax-item">
          <div class="ax-num">03</div>
          <div class="ax-desc">
            <strong>ARCHITECTURAL MEMORY</strong><br><br>
            Every decision and policy evaluation recorded into an <em>auditable SQLite ledger</em> via Klyd Studio. Zero ephemeral context loss.
          </div>
        </div>
      </div>
    </div>

    <!-- 03 ARCHIVE -->
    <div class="c-block block-white reveal">
      <div class="b-label">03 // ARCHIVE</div>
      <h2 class="works-head">SELECTED WORKS.</h2>
      
      <div class="works-list">
        <a href="https://watchllm.dev" target="_blank" class="work-row">
          <div class="w-name">WATCHLLM</div>
          <div class="w-desc">DETERMINISTIC RUNTIME GOVERNANCE.<br>AST INTERCEPTOR · WASM SANDBOX</div>
        </a>
        <a href="https://github.com/klyd-studio/klyd-harness" target="_blank" class="work-row">
          <div class="w-name">KLYD-HARNESS</div>
          <div class="w-desc">ARCHITECTURAL MEMORY LAYER.<br>SQLITE DECISION LEDGER</div>
        </a>
        <a href="https://github.com/Codify-PSBB/CODIFY-WEBAPP-CORE" target="_blank" class="work-row">
          <div class="w-name">CODIFY ENGINE</div>
          <div class="w-desc">CODE EVALUATION PLATFORM.<br>SANDBOXED EXECUTION SYSTEM</div>
        </a>
        <a href="https://github.com/kaadipranav" target="_blank" class="work-row">
          <div class="w-name">SCRIPTBOOST</div>
          <div class="w-desc">SCRIPTING UTILITIES.<br>SYSTEM EXECUTION HARNESSES</div>
        </a>
      </div>
    </div>

    <!-- 04 INITIATE -->
    <div class="c-block block-volt reveal">
      <div class="b-label">04 // INITIATE</div>
      <h2 class="conn-head">INFRASTRUCTURE<br>IS THE PRODUCT.</h2>
      
      <div class="conn-links">
        <a href="https://github.com/kaadipranav" target="_blank" class="c-link">GITHUB ↗</a>
        <a href="https://twitter.com/kaad_zz" target="_blank" class="c-link">TWITTER / X ↗</a>
        <a href="https://linkedin.com/in/kaadz" target="_blank" class="c-link">LINKEDIN ↗</a>
        <a href="mailto:kaadz@protonmail.com" class="c-link">EMAIL →</a>
      </div>
    </div>

  </div>
</div>

<script>
  // Dynamically fit the background text to perfectly span the viewport width
  function fitBgType() {
    const box = document.getElementById('bgType');
    if (!box) return;
    const w = box.clientWidth;
    box.querySelectorAll('.tl-row').forEach(line => {
      let lo = 10, hi = 800, best = 10;
      while (hi - lo > 0.5) {
        const mid = (lo + hi) / 2;
        line.style.fontSize = mid + 'px';
        if (line.scrollWidth <= w) { best = mid; lo = mid; }
        else { hi = mid; }
      }
      line.style.fontSize = best + 'px';
    });
  }
  fitBgType();
  window.addEventListener('resize', fitBgType);

  // Scroll reveal for structural blocks
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.style.opacity = '1';
        e.target.style.transform = 'translateY(0)';
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(40px)';
    el.style.transition = 'opacity 0.6s ease-out, transform 0.6s cubic-bezier(0.16, 1, 0.3, 1)';
    io.observe(el);
  });
</script>

</body>
</html>
