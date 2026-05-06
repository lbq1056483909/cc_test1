# Cyberpunk Glitch Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page cyberpunk glitch-style personal portfolio with pure HTML/CSS/JS.

**Architecture:** Single `index.html` file containing embedded CSS in `<style>` and embedded JS in `<script>`. A full-viewport `<canvas>` for the particle background sits behind a centered content layer. All visual effects (glitch, scanlines, neon glow) are CSS-only; JS handles only the canvas particles and glitch hover randomization.

**Tech Stack:** HTML5, CSS3, vanilla JavaScript (Canvas API). Zero dependencies.

---

### Task 1: Create the HTML structure

**Files:**
- Create: `index.html`

- [ ] **Step 1: Write the base HTML skeleton**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfolio</title>
  <style>
    /* CSS will go here in Task 2 */
  </style>
</head>
<body>
  <!-- Canvas for particle background -->
  <canvas id="particles"></canvas>

  <!-- Scanline overlay -->
  <div class="scanlines"></div>

  <!-- Corner decorations -->
  <div class="corners">
    <div class="corner corner-tl"></div>
    <div class="corner corner-tr"></div>
    <div class="corner corner-bl"></div>
    <div class="corner corner-br"></div>
  </div>

  <!-- Main content -->
  <main class="content">
    <h1 class="glitch" data-text="HELLO, I'M">HELLO, I'M</h1>
    <h2 class="glitch name" data-text="YOUR NAME">YOUR NAME</h2>
    <div class="divider"></div>
    <p class="subtitle">CREATIVE DEVELOPER</p>

    <div class="actions">
      <a href="#" class="btn btn-primary">PROJECTS</a>
      <a href="#" class="btn btn-secondary">CONTACT</a>
    </div>

    <div class="socials">
      <a href="#" class="social-link" title="GitHub">GH</a>
      <a href="#" class="social-link" title="Twitter">TW</a>
      <a href="#" class="social-link" title="Email">EM</a>
    </div>

    <div class="status-bar">
      <span>SYS.ONLINE</span>
      <span>LAT: 31.23&deg;N / 121.47&deg;E</span>
      <span>UTC+8</span>
    </div>
  </main>

  <script>
    // JS will go here in Task 3
  </script>
</body>
</html>
```

- [ ] **Step 2: Open index.html in a browser to verify the raw HTML renders**

---

### Task 2: Add CSS — base, layout, and typography

**Files:**
- Modify: `index.html` (replace the empty `<style>` block)

- [ ] **Step 1: Add CSS reset, background, and layout styles**

Replace `/* CSS will go here */` with:

```css
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #08080f;
  font-family: system-ui, -apple-system, sans-serif;
  color: #ffffff;
}

body {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

/* Canvas fills the viewport behind everything */
#particles {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
}

/* Main content layer */
.content {
  position: relative;
  z-index: 5;
  text-align: center;
  padding: 2rem;
}

h1, h2 {
  font-family: 'Courier New', Courier, monospace;
  font-weight: 900;
  letter-spacing: 4px;
  line-height: 1.2;
}

h1 { font-size: clamp(1.5rem, 5vw, 2.5rem); }
h2.name { font-size: clamp(2rem, 8vw, 4rem); letter-spacing: 6px; }

.subtitle {
  font-size: clamp(0.7rem, 1.5vw, 0.85rem);
  color: #888;
  letter-spacing: 6px;
  margin-bottom: 2rem;
}

.divider {
  width: 120px;
  height: 1px;
  background: linear-gradient(90deg, transparent, #ff00ff, #00ffff, transparent);
  margin: 1rem auto;
}
```

- [ ] **Step 2: Open index.html in a browser — verify content is centered, dark background**

---

### Task 3: Add CSS — glitch text effect

**Files:**
- Modify: `index.html` (add glitch CSS after the typography styles)

- [ ] **Step 1: Add glitch effect styles**

```css
/* ===== Glitch Text ===== */
.glitch {
  position: relative;
  color: #fff;
}

.glitch::before,
.glitch::after {
  content: attr(data-text);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  transition: opacity 0.15s ease;
  pointer-events: none;
}

.glitch::before {
  color: #ff00ff;
  z-index: -1;
}

.glitch::after {
  color: #00ffff;
  z-index: -2;
}

/* Always-visible subtle glitch on the name */
.glitch.name::before {
  opacity: 0.5;
  clip-path: inset(0 0 55% 0);
  transform: translate(2px, 0);
}

.glitch.name::after {
  opacity: 0.5;
  clip-path: inset(45% 0 0 0);
  transform: translate(-2px, 0);
}

/* Hover: intensify glitch */
.glitch:hover::before {
  opacity: 0.8;
  animation: glitch-shift 0.3s infinite;
}

.glitch:hover::after {
  opacity: 0.8;
  animation: glitch-shift 0.3s infinite reverse;
}

@keyframes glitch-shift {
  0%   { transform: translate(0); }
  20%  { transform: translate(-3px, 2px); }
  40%  { transform: translate(3px, -1px); }
  60%  { transform: translate(-2px, 1px); }
  80%  { transform: translate(1px, -2px); }
  100% { transform: translate(0); }
}
```

- [ ] **Step 2: Open in browser — hover over the main title and name to verify glitch animation**

---

### Task 4: Add CSS — scanlines, grid, corners, status bar

**Files:**
- Modify: `index.html` (add more CSS)

- [ ] **Step 1: Add scanline overlay, background grid, corners, and status bar styles**

```css
/* ===== Scanline Overlay ===== */
.scanlines {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 10;
  pointer-events: none;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.08) 2px,
    rgba(0, 0, 0, 0.08) 4px
  );
}

/* Subtle background grid via body pseudo-element */
body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  background-image:
    linear-gradient(rgba(255, 0, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 0, 255, 0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  pointer-events: none;
}

/* Vignette */
body::after {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  pointer-events: none;
  background: radial-gradient(ellipse at center, transparent 50%, rgba(0,0,0,0.6) 100%);
}

/* ===== Corner Decorations ===== */
.corner {
  position: fixed;
  width: 24px;
  height: 24px;
  z-index: 10;
  pointer-events: none;
}

.corner-tl { top: 20px; left: 20px;  border-top: 1px solid rgba(255,0,255,0.35); border-left: 1px solid rgba(255,0,255,0.35); }
.corner-tr { top: 20px; right: 20px; border-top: 1px solid rgba(0,255,255,0.35); border-right: 1px solid rgba(0,255,255,0.35); }
.corner-bl { bottom: 20px; left: 20px; border-bottom: 1px solid rgba(0,255,255,0.35); border-left: 1px solid rgba(0,255,255,0.35); }
.corner-br { bottom: 20px; right: 20px; border-bottom: 1px solid rgba(255,0,255,0.35); border-right: 1px solid rgba(255,0,255,0.35); }

/* ===== Status Bar ===== */
.status-bar {
  position: fixed;
  bottom: 20px;
  left: 32px;
  right: 32px;
  display: flex;
  justify-content: space-between;
  font-family: 'Courier New', monospace;
  font-size: 0.55rem;
  color: #444;
  z-index: 10;
  pointer-events: none;
}
```

- [ ] **Step 2: Open in browser — verify scanlines, corners, vignette, and status bar all render**

---

### Task 5: Add CSS — buttons and social links

**Files:**
- Modify: `index.html` (add more CSS)

- [ ] **Step 1: Add button and social link styles**

```css
/* ===== Buttons ===== */
.actions {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 2rem;
}

.btn {
  padding: 0.5rem 1.4rem;
  font-family: 'Courier New', monospace;
  font-size: 0.7rem;
  letter-spacing: 3px;
  text-decoration: none;
  background: transparent;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.btn-primary {
  color: #ff00ff;
  border: 1px solid rgba(255, 0, 255, 0.4);
  box-shadow: 0 0 8px rgba(255, 0, 255, 0.15), inset 0 0 8px rgba(255, 0, 255, 0.05);
}

.btn-primary:hover {
  border-color: #ff00ff;
  box-shadow: 0 0 20px rgba(255, 0, 255, 0.4), 0 0 40px rgba(255, 0, 255, 0.1),
              inset 0 0 12px rgba(255, 0, 255, 0.1);
  transform: scale(1.05);
}

.btn-secondary {
  color: #00ffff;
  border: 1px solid rgba(0, 255, 255, 0.4);
  box-shadow: 0 0 8px rgba(0, 255, 255, 0.15), inset 0 0 8px rgba(0, 255, 255, 0.05);
}

.btn-secondary:hover {
  border-color: #00ffff;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.4), 0 0 40px rgba(0, 255, 255, 0.1),
              inset 0 0 12px rgba(0, 255, 255, 0.1);
  transform: scale(1.05);
}

/* ===== Social Links ===== */
.socials {
  display: flex;
  gap: 18px;
  justify-content: center;
}

.social-link {
  color: rgba(255, 0, 255, 0.5);
  text-decoration: none;
  font-family: 'Courier New', monospace;
  font-size: 0.7rem;
  letter-spacing: 2px;
  transition: all 0.3s ease;
}

.social-link:hover {
  color: #ff00ff;
  text-shadow: 0 0 10px rgba(255, 0, 255, 0.6);
}

.social-link:nth-child(2) { color: rgba(0, 255, 255, 0.5); }
.social-link:nth-child(2):hover { color: #00ffff; text-shadow: 0 0 10px rgba(0, 255, 255, 0.6); }
.social-link:nth-child(3):hover { color: #ff00ff; text-shadow: 0 0 10px rgba(255, 0, 255, 0.6); }
```

- [ ] **Step 2: Open in browser — hover over buttons and social links to verify glow effects**

---

### Task 6: Add CSS — entrance animation

**Files:**
- Modify: `index.html` (add more CSS)

- [ ] **Step 1: Add staggered entrance animation for content elements**

```css
/* ===== Entrance Animation ===== */
.content > * {
  opacity: 0;
  transform: translateY(20px);
  animation: fade-up 0.8s ease forwards;
}

.content > *:nth-child(1) { animation-delay: 0.1s; }  /* HELLO, I'M */
.content > *:nth-child(2) { animation-delay: 0.25s; }  /* NAME */
.content > *:nth-child(3) { animation-delay: 0.4s; }  /* divider */
.content > *:nth-child(4) { animation-delay: 0.5s; }  /* subtitle */
.content > *:nth-child(5) { animation-delay: 0.6s; }  /* buttons */
.content > *:nth-child(6) { animation-delay: 0.7s; }  /* socials */
.content > *:nth-child(7) { animation-delay: 0.8s; }  /* status bar */

@keyframes fade-up {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

- [ ] **Step 2: Refresh browser — content should fade-slide up in sequence on load**

---

### Task 7: Add JavaScript — Canvas particle background

**Files:**
- Modify: `index.html` (replace the empty `<script>` block)

- [ ] **Step 1: Add particle system JavaScript**

Replace `// JS will go here` with:

```javascript
(function() {
  var canvas = document.getElementById('particles');
  var ctx = canvas.getContext('2d');

  var particles = [];
  var PARTICLE_COUNT = 60;
  var mouse = { x: -1000, y: -1000 };

  function resize() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resize);
  resize();

  document.addEventListener('mousemove', function(e) {
    mouse.x = e.clientX;
    mouse.y = e.clientY;
  });

  function randomColor() {
    var colors = [
      'rgba(255, 0, 255, OPACITY)',
      'rgba(0, 255, 255, OPACITY)',
      'rgba(255, 255, 255, OPACITY)'
    ];
    return colors[Math.floor(Math.random() * colors.length)];
  }

  function Particle() {
    this.x = Math.random() * canvas.width;
    this.y = Math.random() * canvas.height;
    this.vx = (Math.random() - 0.5) * 0.4;
    this.vy = (Math.random() - 0.5) * 0.4;
    this.size = Math.random() * 2 + 0.5;
    this.opacity = Math.random() * 0.5 + 0.1;
    this.color = randomColor();
  }

  Particle.prototype.update = function() {
    // Mouse repulsion
    var dx = this.x - mouse.x;
    var dy = this.y - mouse.y;
    var dist = Math.sqrt(dx * dx + dy * dy);
    if (dist < 120) {
      var force = (120 - dist) / 120;
      this.vx += (dx / dist) * force * 0.03;
      this.vy += (dy / dist) * force * 0.03;
    }

    // Damping
    this.vx *= 0.999;
    this.vy *= 0.999;

    // Move
    this.x += this.vx;
    this.y += this.vy;

    // Wrap around edges
    if (this.x < -10) this.x = canvas.width + 10;
    if (this.x > canvas.width + 10) this.x = -10;
    if (this.y < -10) this.y = canvas.height + 10;
    if (this.y > canvas.height + 10) this.y = -10;
  };

  Particle.prototype.draw = function() {
    ctx.beginPath();
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
    ctx.fillStyle = this.color.replace('OPACITY', this.opacity);
    ctx.fill();
  };

  // Initialize particles
  for (var i = 0; i < PARTICLE_COUNT; i++) {
    particles.push(new Particle());
  }

  function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    for (var i = 0; i < particles.length; i++) {
      particles[i].update();
      particles[i].draw();
    }
    requestAnimationFrame(animate);
  }

  animate();
})();
```

- [ ] **Step 2: Open in browser — verify particles float slowly, move away from cursor, wrap around edges**

---

### Task 8: Add JavaScript — glitch hover randomization

**Files:**
- Modify: `index.html` (add JS after the particle system, before the closing `</script>`)

- [ ] **Step 1: Add random glitch intensity on hover**

```javascript
// Glitch hover randomization
(function() {
  var glitchEls = document.querySelectorAll('.glitch');

  glitchEls.forEach(function(el) {
    var interval;
    var beforeEl = el.querySelector('::before'); // not directly accessible

    el.addEventListener('mouseenter', function() {
      // Randomly vary the glitch offset via CSS custom property
      interval = setInterval(function() {
        var x = (Math.random() - 0.5) * 6;
        var y = (Math.random() - 0.5) * 4;
        el.style.setProperty('--gx', x + 'px');
        el.style.setProperty('--gy', y + 'px');
      }, 80);
    });

    el.addEventListener('mouseleave', function() {
      clearInterval(interval);
      el.style.setProperty('--gx', '0px');
      el.style.setProperty('--gy', '0px');
    });
  });
})();
```

Then, update the glitch `::before`/`::after` transform declarations in CSS to use these custom properties. Replace the `transform` lines in the `.glitch::before` and `.glitch::after` selectors:

In the `.glitch.name::before` rule, replace `transform: translate(2px, 0);` with:
```css
transform: translate(calc(2px + var(--gx, 0px)), var(--gy, 0px));
```

In the `.glitch.name::after` rule, replace `transform: translate(-2px, 0);` with:
```css
transform: translate(calc(-2px + var(--gx, 0px)), var(--gy, 0px));
```

- [ ] **Step 2: Open in browser — hover over the glitch text, the RGB channels should jitter randomly**

---

### Task 9: Final polish and verification

**Files:**
- Modify: `index.html` (final tweaks)

- [ ] **Step 1: Verify all features against the spec**

Open `index.html` in Chrome/Firefox/Edge and check:

| Check | Expected |
|-------|----------|
| Full viewport, no scrollbar | Content fits 1920x1080 |
| Glitch hover on title + name | RGB split jitter animation |
| Scanlines visible | Subtle horizontal lines across screen |
| Grid visible | Faint 40px grid on background |
| Corner decorations | L-shapes in all four corners |
| Button hover glow | Neon glow intensifies + scale |
| Particle background | 60 particles, mouse repulsion |
| Entrance animation | Staggered fade-up on load |
| Status bar | Three-part text at bottom |
| Responsive at 375px | Content readable, no overflow |

- [ ] **Step 2: File size check**

Run: check file size of `index.html` — should be under 20KB.

- [ ] **Step 3: Fill in user content**

Replace placeholder text:
- `YOUR NAME` → user's actual name
- `CREATIVE DEVELOPER` → user's actual title
- Social links `#` → actual URLs
- Button `#` → actual links

- [ ] **Step 4: Done**

The portfolio page is complete and ready to deploy (static HTML, host anywhere).
