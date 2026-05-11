# ARDOR Restaurant Showcase — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page cinematic showcase website for ARDOR, a modern luxury Spanish restaurant, with animated rotating dishes, liquid splash drink effects, scroll reveals, and a glassmorphism navbar.

**Architecture:** Everything lives in one `index.html` file. Tailwind CSS loaded via CDN for utilities. All custom animations, keyframes, and CSS variables in a `<style>` block. All interactivity (navbar blur, scroll reveals, tab switching) in a `<script>` block at the bottom. No build step, no dependencies to install.

**Tech Stack:** HTML5, Tailwind CSS v3 CDN, Google Fonts (Cormorant + Montserrat), Vanilla JS, Inline SVG icons, Unsplash CDN images

---

## File Structure

```
restaurant/
└── index.html        ← entire site: markup + styles + scripts
```

---

### Task 1: Boilerplate + Design System

**Files:**
- Create: `restaurant/index.html`

- [ ] **Step 1: Create the HTML shell with all meta tags, font imports, and Tailwind CDN**

Create `restaurant/index.html` with this exact content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ARDOR — Where Passion Meets the Plate</title>
  <meta name="description" content="ARDOR — Modern Spanish fine dining. Reserve your table today." />

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant:ital,wght@0,400;0,600;0,700;1,400;1,600;1,700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            cormorant: ['Cormorant', 'serif'],
            montserrat: ['Montserrat', 'sans-serif'],
          },
          colors: {
            ardor: {
              red:    '#E63946',
              gold:   '#D4AF37',
              dark:   '#0F0F0F',
              darker: '#0A0A0A',
              mid:    '#111111',
              muted:  '#9CA3AF',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* ─── CSS Variables ─── */
    :root {
      --red:    #E63946;
      --gold:   #D4AF37;
      --dark:   #0F0F0F;
      --darker: #0A0A0A;
      --mid:    #111111;
      --muted:  #9CA3AF;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { background: var(--dark); color: #F5F5F5; font-family: 'Montserrat', sans-serif; overflow-x: hidden; }

    /* ─── Scrollbar ─── */
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: var(--dark); }
    ::-webkit-scrollbar-thumb { background: var(--red); border-radius: 2px; }

    /* ─── Reduced motion override ─── */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body>

  <!-- CONTENT GOES HERE -->

  <script>
    // JS goes here
  </script>
</body>
</html>
```

- [ ] **Step 2: Verify file opens in browser**

Open `restaurant/index.html` in a browser. Expected: blank dark page, no console errors, Tailwind loads (check Network tab).

- [ ] **Step 3: Commit**

```bash
cd restaurant
git init
git add index.html
git commit -m "feat: init ARDOR project with design system and Tailwind config"
```

---

### Task 2: CSS Animations Keyframes

**Files:**
- Modify: `restaurant/index.html` — add keyframes inside `<style>`

- [ ] **Step 1: Add all keyframe animations to the `<style>` block** (paste after the scrollbar rules)

```css
/* ─── Keyframes ─── */

/* Hero dish slow spin */
@keyframes dish-spin {
  from { transform: rotateY(0deg); }
  to   { transform: rotateY(360deg); }
}

/* Ember particle float */
@keyframes ember-float {
  0%   { transform: translateY(0) translateX(0) scale(1); opacity: 0.8; }
  50%  { transform: translateY(-60px) translateX(10px) scale(0.8); opacity: 0.5; }
  100% { transform: translateY(-120px) translateX(-5px) scale(0.4); opacity: 0; }
}

/* Scroll reveal: fade up */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(40px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Bounce arrow */
@keyframes bounce-y {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(10px); }
}

/* Drink ripple */
@keyframes ripple {
  0%   { transform: scale(0);   opacity: 0.6; }
  100% { transform: scale(3.5); opacity: 0; }
}

/* Plate hover spin (used via class) */
.plate-spin:hover img {
  transform: rotate(360deg);
  transition: transform 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.plate-spin img {
  transition: transform 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

/* Scroll reveal class — added by JS */
.reveal {
  opacity: 0;
  transform: translateY(40px);
}
.reveal.visible {
  animation: fade-up 0.6s ease-out forwards;
}

/* Tab content fade */
.tab-panel { display: none; opacity: 0; transition: opacity 0.3s ease; }
.tab-panel.active { display: block; opacity: 1; }
```

- [ ] **Step 2: Verify no syntax errors**

Save and refresh browser. Expected: still blank dark page, no console errors.

---

### Task 3: Navbar

**Files:**
- Modify: `restaurant/index.html` — add navbar markup + JS

- [ ] **Step 1: Add navbar HTML** (replace `<!-- CONTENT GOES HERE -->` comment)

```html
<!-- ═══ NAVBAR ═══ -->
<nav id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 px-6 py-5">
  <div class="max-w-7xl mx-auto flex items-center justify-between">

    <!-- Logo -->
    <a href="#hero" class="font-cormorant text-2xl font-bold tracking-widest text-white cursor-pointer select-none">
      ARD<span class="text-ardor-red">O</span>R
    </a>

    <!-- Desktop nav -->
    <ul class="hidden md:flex items-center gap-8 font-montserrat text-sm font-medium tracking-widest uppercase text-ardor-muted">
      <li><a href="#about"        class="hover:text-white transition-colors duration-200 cursor-pointer">About</a></li>
      <li><a href="#dishes"       class="hover:text-white transition-colors duration-200 cursor-pointer">Dishes</a></li>
      <li><a href="#drinks"       class="hover:text-white transition-colors duration-200 cursor-pointer">Drinks</a></li>
      <li><a href="#menu"         class="hover:text-white transition-colors duration-200 cursor-pointer">Menu</a></li>
      <li><a href="#reservations" class="border border-ardor-red text-ardor-red px-4 py-2 rounded-full hover:bg-ardor-red hover:text-white transition-all duration-200 cursor-pointer">Reserve</a></li>
    </ul>

    <!-- Mobile hamburger -->
    <button id="menu-btn" class="md:hidden flex flex-col gap-1.5 cursor-pointer p-2" aria-label="Open menu">
      <span class="w-6 h-0.5 bg-white block transition-all duration-200"></span>
      <span class="w-6 h-0.5 bg-white block transition-all duration-200"></span>
      <span class="w-4 h-0.5 bg-white block transition-all duration-200"></span>
    </button>
  </div>

  <!-- Mobile drawer -->
  <div id="mobile-drawer" class="hidden md:hidden mt-4 pb-4 border-t border-white/10">
    <ul class="flex flex-col gap-4 pt-4 px-2 font-montserrat text-sm font-medium tracking-widest uppercase text-ardor-muted">
      <li><a href="#about"        class="block hover:text-white transition-colors duration-200 cursor-pointer" onclick="closeMobileMenu()">About</a></li>
      <li><a href="#dishes"       class="block hover:text-white transition-colors duration-200 cursor-pointer" onclick="closeMobileMenu()">Dishes</a></li>
      <li><a href="#drinks"       class="block hover:text-white transition-colors duration-200 cursor-pointer" onclick="closeMobileMenu()">Drinks</a></li>
      <li><a href="#menu"         class="block hover:text-white transition-colors duration-200 cursor-pointer" onclick="closeMobileMenu()">Menu</a></li>
      <li><a href="#reservations" class="inline-block border border-ardor-red text-ardor-red px-4 py-2 rounded-full hover:bg-ardor-red hover:text-white transition-all duration-200 cursor-pointer" onclick="closeMobileMenu()">Reserve</a></li>
    </ul>
  </div>
</nav>
```

- [ ] **Step 2: Add navbar JS** (inside the `<script>` block)

```js
// ─── Navbar: blur on scroll ───
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  if (window.scrollY > 50) {
    navbar.classList.add('bg-black/70', 'backdrop-blur-md', 'shadow-lg');
    navbar.classList.remove('py-5');
    navbar.classList.add('py-3');
  } else {
    navbar.classList.remove('bg-black/70', 'backdrop-blur-md', 'shadow-lg');
    navbar.classList.remove('py-3');
    navbar.classList.add('py-5');
  }
});

// ─── Mobile menu toggle ───
const menuBtn = document.getElementById('menu-btn');
const mobileDrawer = document.getElementById('mobile-drawer');
menuBtn.addEventListener('click', () => {
  mobileDrawer.classList.toggle('hidden');
});
function closeMobileMenu() {
  mobileDrawer.classList.add('hidden');
}
```

- [ ] **Step 3: Verify navbar**

Refresh browser. Expected: navbar visible at top, transparent. Scroll down → frosted glass effect. On mobile viewport (375px) → hamburger button appears, clicking it reveals drawer.

---

### Task 4: Hero Section

**Files:**
- Modify: `restaurant/index.html` — add hero section after navbar

- [ ] **Step 1: Add hero HTML** (after the closing `</nav>` tag)

```html
<!-- ═══ HERO ═══ -->
<section id="hero" class="relative min-h-screen flex flex-col items-center justify-center bg-ardor-dark overflow-hidden">

  <!-- Ember particles -->
  <div id="particles" class="absolute inset-0 pointer-events-none overflow-hidden" aria-hidden="true">
    <!-- JS will inject particle spans here -->
  </div>

  <!-- Background subtle texture -->
  <div class="absolute inset-0 opacity-5" style="background-image: radial-gradient(circle at 20% 50%, #E63946 0%, transparent 50%), radial-gradient(circle at 80% 20%, #D4AF37 0%, transparent 40%);" aria-hidden="true"></div>

  <!-- Hero content -->
  <div class="relative z-10 text-center px-6 flex flex-col items-center">

    <!-- Eyebrow -->
    <p class="font-montserrat text-xs font-500 tracking-[0.4em] uppercase text-ardor-muted mb-6">Madrid · Est. 2018</p>

    <!-- Main title -->
    <h1 class="font-cormorant font-bold italic leading-none text-white mb-4 select-none"
        style="font-size: clamp(5rem, 15vw, 14rem); letter-spacing: -0.02em;">
      ARD<span class="text-ardor-red">O</span>R
    </h1>

    <!-- Tagline -->
    <p class="font-cormorant text-xl md:text-2xl italic text-ardor-muted mb-10 tracking-wide">
      Where Passion Meets the Plate
    </p>

    <!-- 3D Rotating Dish -->
    <div class="relative my-8" style="perspective: 800px;" aria-label="Signature paella dish">
      <div class="w-48 h-48 md:w-64 md:h-64 rounded-full overflow-hidden border-4 border-ardor-gold/40 shadow-2xl"
           style="animation: dish-spin 10s linear infinite; transform-style: preserve-3d; box-shadow: 0 0 60px rgba(230,57,70,0.3), 0 0 120px rgba(212,175,55,0.1);">
        <img src="https://images.unsplash.com/photo-1534080564583-6be75777b70a?w=512&q=80"
             alt="Signature paella dish at ARDOR"
             class="w-full h-full object-cover" />
      </div>
      <!-- Glow ring -->
      <div class="absolute inset-0 rounded-full pointer-events-none"
           style="box-shadow: 0 0 40px rgba(230,57,70,0.4); border-radius: 50%;" aria-hidden="true"></div>
    </div>

    <!-- CTA -->
    <a href="#reservations"
       class="font-montserrat text-sm font-500 tracking-[0.3em] uppercase bg-ardor-red text-white px-10 py-4 rounded-none hover:bg-white hover:text-ardor-dark transition-all duration-300 cursor-pointer mt-4">
      Reserve a Table
    </a>
  </div>

  <!-- Scroll indicator -->
  <div class="absolute bottom-10 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-40" aria-hidden="true">
    <span class="font-montserrat text-xs tracking-widest uppercase text-ardor-muted">Scroll</span>
    <svg style="animation: bounce-y 1.5s ease-in-out infinite;" width="16" height="24" viewBox="0 0 16 24" fill="none">
      <path d="M8 0v18M1 11l7 7 7-7" stroke="#9CA3AF" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  </div>
</section>
```

- [ ] **Step 2: Add ember particle JS** (in the `<script>` block, after navbar JS)

```js
// ─── Ember particles ───
(function createParticles() {
  const container = document.getElementById('particles');
  for (let i = 0; i < 14; i++) {
    const span = document.createElement('span');
    const size = Math.random() * 4 + 2;
    const left = Math.random() * 100;
    const delay = Math.random() * 5;
    const duration = Math.random() * 3 + 3;
    span.style.cssText = `
      position: absolute;
      bottom: ${Math.random() * 40}%;
      left: ${left}%;
      width: ${size}px;
      height: ${size}px;
      border-radius: 50%;
      background: ${Math.random() > 0.5 ? '#E63946' : '#D4AF37'};
      animation: ember-float ${duration}s ease-out ${delay}s infinite;
      pointer-events: none;
    `;
    container.appendChild(span);
  }
})();
```

- [ ] **Step 3: Verify hero**

Refresh browser. Expected: full-screen dark hero, huge "ARDOR" text, spinning dish image (rotateY), floating ember sparks, CTA button, scroll arrow bouncing.

---

### Task 5: About Section

**Files:**
- Modify: `restaurant/index.html` — add about section after hero

- [ ] **Step 1: Add about HTML** (after `</section>` of hero)

```html
<!-- ═══ ABOUT ═══ -->
<section id="about" class="bg-white py-24 md:py-32">
  <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-16 items-center">

    <!-- Left: Quote block -->
    <div class="reveal">
      <div class="flex gap-6 items-start">
        <!-- Red vertical rule -->
        <div class="w-1 self-stretch bg-ardor-red rounded flex-shrink-0"></div>
        <div>
          <p class="font-cormorant italic text-ardor-dark leading-tight mb-6"
             style="font-size: clamp(2rem, 4vw, 3.5rem);">
            "Fire. Flavor.<br/>Feeling."
          </p>
          <p class="font-montserrat text-gray-500 text-sm leading-relaxed mb-8 max-w-md">
            Born in the kitchens of Madrid, ARDOR brings the untamed spirit of Spanish cuisine to every plate. We cook with charcoal, patience, and a relentless obsession with flavour — from the finest Ibérico to the freshest coastal catch.
          </p>
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 rounded-full overflow-hidden border-2 border-ardor-red">
              <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?w=96&q=80"
                   alt="Head chef at ARDOR" class="w-full h-full object-cover" />
            </div>
            <div>
              <p class="font-cormorant font-semibold text-ardor-dark text-lg">Chef Alejandro Vega</p>
              <p class="font-montserrat text-xs text-gray-400 tracking-widest uppercase">Executive Chef & Founder</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Right: Atmospheric image -->
    <div class="reveal" style="animation-delay: 0.15s;">
      <div class="relative">
        <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=800&q=80"
             alt="ARDOR kitchen atmosphere, open fire cooking"
             class="w-full h-96 md:h-[28rem] object-cover" />
        <!-- Overlay caption -->
        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/70 to-transparent p-6">
          <p class="font-montserrat text-xs tracking-[0.3em] uppercase text-white/70">Madrid, Spain</p>
        </div>
      </div>
    </div>

  </div>
</section>
```

- [ ] **Step 2: Add IntersectionObserver JS for scroll reveals** (in `<script>` block)

```js
// ─── Scroll reveals ───
const revealEls = document.querySelectorAll('.reveal');
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });
revealEls.forEach(el => revealObserver.observe(el));
```

- [ ] **Step 3: Verify about section**

Scroll to about. Expected: white section, red vertical rule, quote in Cormorant italic, chef avatar, atmospheric photo. Elements animate in on scroll.

---

### Task 6: Signature Dishes Section

**Files:**
- Modify: `restaurant/index.html` — add dishes section after about

- [ ] **Step 1: Add dishes HTML** (after `</section>` of about)

```html
<!-- ═══ SIGNATURE DISHES ═══ -->
<section id="dishes" class="bg-ardor-mid py-24 md:py-32">
  <div class="max-w-7xl mx-auto px-6">

    <!-- Header -->
    <div class="text-center mb-16 reveal">
      <p class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-3">Our Specialities</p>
      <h2 class="font-cormorant font-bold text-white" style="font-size: clamp(2.5rem, 5vw, 4rem);">Platos Estrella</h2>
      <div class="w-16 h-px bg-ardor-gold mx-auto mt-5"></div>
    </div>

    <!-- Cards grid -->
    <div class="grid md:grid-cols-3 gap-8">

      <!-- Dish 1 -->
      <div class="plate-spin group cursor-pointer reveal" style="animation-delay: 0.1s;">
        <div class="bg-ardor-dark rounded-none overflow-hidden border border-white/5 hover:border-ardor-red/40 transition-colors duration-300">
          <div class="relative overflow-hidden h-64 flex items-center justify-center bg-black/30 p-6">
            <img src="https://images.unsplash.com/photo-1534080564583-6be75777b70a?w=400&q=80"
                 alt="Paella Valenciana at ARDOR"
                 class="w-44 h-44 rounded-full object-cover border-2 border-ardor-gold/30 group-hover:shadow-[0_0_30px_rgba(230,57,70,0.4)]" />
          </div>
          <div class="p-6">
            <div class="flex justify-between items-start mb-2">
              <h3 class="font-cormorant font-semibold text-white text-xl">Paella Valenciana</h3>
              <span class="font-montserrat text-ardor-gold text-sm font-medium">€28</span>
            </div>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Saffron bomba rice, free-range rabbit, green beans, slow-cooked over orange wood fire.</p>
          </div>
        </div>
      </div>

      <!-- Dish 2 -->
      <div class="plate-spin group cursor-pointer reveal" style="animation-delay: 0.2s;">
        <div class="bg-ardor-dark rounded-none overflow-hidden border border-white/5 hover:border-ardor-red/40 transition-colors duration-300">
          <div class="relative overflow-hidden h-64 flex items-center justify-center bg-black/30 p-6">
            <img src="https://images.unsplash.com/photo-1565299585323-38d6b0865b47?w=400&q=80"
                 alt="Ibérico Pork Secreto at ARDOR"
                 class="w-44 h-44 rounded-full object-cover border-2 border-ardor-gold/30 group-hover:shadow-[0_0_30px_rgba(230,57,70,0.4)]" />
          </div>
          <div class="p-6">
            <div class="flex justify-between items-start mb-2">
              <h3 class="font-cormorant font-semibold text-white text-xl">Secreto Ibérico</h3>
              <span class="font-montserrat text-ardor-gold text-sm font-medium">€34</span>
            </div>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Hidden cut of pure-bred Ibérico pork, charcoal grilled, Pedro Ximénez reduction, roasted peppers.</p>
          </div>
        </div>
      </div>

      <!-- Dish 3 -->
      <div class="plate-spin group cursor-pointer reveal" style="animation-delay: 0.3s;">
        <div class="bg-ardor-dark rounded-none overflow-hidden border border-white/5 hover:border-ardor-red/40 transition-colors duration-300">
          <div class="relative overflow-hidden h-64 flex items-center justify-center bg-black/30 p-6">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=400&q=80"
                 alt="Gambas al Ajillo at ARDOR"
                 class="w-44 h-44 rounded-full object-cover border-2 border-ardor-gold/30 group-hover:shadow-[0_0_30px_rgba(230,57,70,0.4)]" />
          </div>
          <div class="p-6">
            <div class="flex justify-between items-start mb-2">
              <h3 class="font-cormorant font-semibold text-white text-xl">Gambas al Ajillo</h3>
              <span class="font-montserrat text-ardor-gold text-sm font-medium">€22</span>
            </div>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Wild Atlantic prawns, sizzling in garlic, guindilla chilli, dry sherry, served in a clay cazuela.</p>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 2: Verify dishes section**

Scroll to dishes. Expected: dark section, 3 circular dish images, hover on a plate image → it spins 360°. Cards fade in on scroll.

---

### Task 7: Drinks & Bar Section

**Files:**
- Modify: `restaurant/index.html` — add drinks section after dishes

- [ ] **Step 1: Add ripple CSS** (in `<style>` block, after the `.tab-panel` rules)

```css
/* ─── Drink card ripple ─── */
.drink-card {
  position: relative;
  overflow: hidden;
  cursor: pointer;
}
.drink-card::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 80px;
  height: 80px;
  margin: -40px 0 0 -40px;
  border-radius: 50%;
  background: rgba(230, 57, 70, 0.25);
  transform: scale(0);
  opacity: 0;
  pointer-events: none;
}
.drink-card:hover::after {
  animation: ripple 0.7s ease-out forwards;
}
```

- [ ] **Step 2: Add drinks HTML** (after `</section>` of dishes)

```html
<!-- ═══ DRINKS & BAR ═══ -->
<section id="drinks" class="bg-ardor-darker py-24 md:py-32">
  <div class="max-w-7xl mx-auto px-6">

    <!-- Header -->
    <div class="text-center mb-16 reveal">
      <p class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-3">Cocktails & Wine</p>
      <h2 class="font-cormorant font-bold text-white" style="font-size: clamp(2.5rem, 5vw, 4rem);">La Barra</h2>
      <div class="w-16 h-px bg-ardor-gold mx-auto mt-5"></div>
      <p class="font-montserrat text-ardor-muted text-sm mt-5 max-w-md mx-auto">Handcrafted cocktails inspired by the flavours of Spain. Each glass tells a story.</p>
    </div>

    <!-- Drink cards -->
    <div class="grid md:grid-cols-3 gap-8">

      <!-- Drink 1 -->
      <div class="drink-card reveal group" style="animation-delay: 0.1s;">
        <div class="border border-white/5 hover:border-ardor-red/30 transition-colors duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?w=500&q=80"
                 alt="Sangria Ardiente cocktail"
                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          </div>
          <div class="p-6 bg-ardor-dark">
            <h3 class="font-cormorant font-semibold text-white text-xl mb-1">Sangria Ardiente</h3>
            <p class="font-montserrat text-ardor-gold text-xs tracking-widest uppercase mb-3">Signature</p>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Tempranillo, blood orange, cinnamon, vanilla, seasonal berries.</p>
          </div>
        </div>
      </div>

      <!-- Drink 2 -->
      <div class="drink-card reveal group" style="animation-delay: 0.2s;">
        <div class="border border-white/5 hover:border-ardor-red/30 transition-colors duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1551538827-9c037cb4f32a?w=500&q=80"
                 alt="Cava Blanco cocktail"
                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          </div>
          <div class="p-6 bg-ardor-dark">
            <h3 class="font-cormorant font-semibold text-white text-xl mb-1">Cava Blanco</h3>
            <p class="font-montserrat text-ardor-gold text-xs tracking-widest uppercase mb-3">Refreshing</p>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Cava Brut, elderflower, cucumber, fresh mint, splash of tonic.</p>
          </div>
        </div>
      </div>

      <!-- Drink 3 -->
      <div class="drink-card reveal group" style="animation-delay: 0.3s;">
        <div class="border border-white/5 hover:border-ardor-red/30 transition-colors duration-300">
          <div class="overflow-hidden h-64">
            <img src="https://images.unsplash.com/photo-1528823872057-9c018a7a7553?w=500&q=80"
                 alt="Fuego Negro cocktail"
                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          </div>
          <div class="p-6 bg-ardor-dark">
            <h3 class="font-cormorant font-semibold text-white text-xl mb-1">Fuego Negro</h3>
            <p class="font-montserrat text-ardor-gold text-xs tracking-widest uppercase mb-3">Bold</p>
            <p class="font-montserrat text-ardor-muted text-xs leading-relaxed">Mezcal, activated charcoal, smoked honey syrup, lime, chilli salt rim.</p>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 3: Verify drinks section**

Scroll to drinks. Expected: very dark section, 3 cocktail cards, hover on a card → red ripple radiates from centre, image scales up subtly.

---

### Task 8: Menu Preview Section

**Files:**
- Modify: `restaurant/index.html` — add menu section after drinks

- [ ] **Step 1: Add menu HTML** (after `</section>` of drinks)

```html
<!-- ═══ MENU PREVIEW ═══ -->
<section id="menu" class="bg-white py-24 md:py-32">
  <div class="max-w-4xl mx-auto px-6">

    <!-- Header -->
    <div class="text-center mb-12 reveal">
      <p class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-3">Explore</p>
      <h2 class="font-cormorant font-bold text-ardor-dark" style="font-size: clamp(2.5rem, 5vw, 4rem);">Nuestra Carta</h2>
      <div class="w-16 h-px bg-ardor-red mx-auto mt-5"></div>
    </div>

    <!-- Tab bar -->
    <div class="flex gap-0 border-b border-gray-200 mb-10 reveal overflow-x-auto">
      <button onclick="switchTab('tapas')"   id="tab-tapas"    class="tab-btn font-montserrat text-xs tracking-[0.3em] uppercase px-6 py-3 border-b-2 border-ardor-red text-ardor-dark font-medium cursor-pointer whitespace-nowrap transition-colors duration-200">Tapas</button>
      <button onclick="switchTab('mains')"   id="tab-mains"    class="tab-btn font-montserrat text-xs tracking-[0.3em] uppercase px-6 py-3 border-b-2 border-transparent text-gray-400 hover:text-ardor-dark cursor-pointer whitespace-nowrap transition-colors duration-200">Mains</button>
      <button onclick="switchTab('postres')" id="tab-postres"  class="tab-btn font-montserrat text-xs tracking-[0.3em] uppercase px-6 py-3 border-b-2 border-transparent text-gray-400 hover:text-ardor-dark cursor-pointer whitespace-nowrap transition-colors duration-200">Postres</button>
      <button onclick="switchTab('bebidas')" id="tab-bebidas"  class="tab-btn font-montserrat text-xs tracking-[0.3em] uppercase px-6 py-3 border-b-2 border-transparent text-gray-400 hover:text-ardor-dark cursor-pointer whitespace-nowrap transition-colors duration-200">Bebidas</button>
    </div>

    <!-- Tab panels -->
    <div id="panel-tapas" class="tab-panel active">
      <ul class="space-y-5">
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Pan con Tomate</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Sourdough, grated heirloom tomato, Arbequina oil, sea salt</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€8</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Patatas Bravas</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Crispy potatoes, smoky bravas sauce, garlic alioli</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€9</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Croquetas de Jamón</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Hand-rolled jamón ibérico croquettes, béchamel, crispy crumb</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€12</span></li>
        <li class="flex justify-between items-baseline pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Pimientos de Padrón</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Blistered Padrón peppers, flor de sal, lemon</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€9</span></li>
      </ul>
    </div>

    <div id="panel-mains" class="tab-panel">
      <ul class="space-y-5">
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Paella Valenciana</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Saffron bomba rice, rabbit, beans, orange wood fire (for 2)</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€56</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Secreto Ibérico</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Charcoal-grilled Ibérico pork, PX reduction, peppers</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€34</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Lubina a la Sal</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Whole sea bass baked in salt crust, garlic butter, capers</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€38</span></li>
        <li class="flex justify-between items-baseline pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Cochinillo Asado</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Segovian suckling pig, slow-roasted 6 hours, apple compote</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€42</span></li>
      </ul>
    </div>

    <div id="panel-postres" class="tab-panel">
      <ul class="space-y-5">
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Crema Catalana</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Classic custard, caramelised crust, orange zest</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€9</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Churros con Chocolate</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Fried dough, cinnamon sugar, thick dark chocolate dipping sauce</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€11</span></li>
        <li class="flex justify-between items-baseline pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Tarta de Santiago</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Almond cake, powdered sugar cross, Pedro Ximénez ice cream</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€10</span></li>
      </ul>
    </div>

    <div id="panel-bebidas" class="tab-panel">
      <ul class="space-y-5">
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Sangria Ardiente</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">House red wine, blood orange, cinnamon, berries</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€14</span></li>
        <li class="flex justify-between items-baseline border-b border-dotted border-gray-200 pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Rioja Reserva</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Bodegas Muga, aged 18 months in oak, deep cherry notes</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€12</span></li>
        <li class="flex justify-between items-baseline pb-4"><div><p class="font-cormorant font-semibold text-ardor-dark text-lg">Agua de Valencia</p><p class="font-montserrat text-gray-500 text-xs mt-0.5">Fresh orange juice, Cava, vodka, gin — Valencia's signature</p></div><span class="font-montserrat text-ardor-red text-sm font-medium ml-6 flex-shrink-0">€13</span></li>
      </ul>
    </div>

  </div>
</section>
```

- [ ] **Step 2: Add tab switching JS** (in `<script>` block)

```js
// ─── Menu tabs ───
function switchTab(name) {
  // Hide all panels
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  // Reset all tab buttons
  document.querySelectorAll('.tab-btn').forEach(b => {
    b.classList.remove('border-ardor-red', 'text-ardor-dark', 'font-medium');
    b.classList.add('border-transparent', 'text-gray-400');
  });
  // Activate selected
  const panel = document.getElementById('panel-' + name);
  const btn   = document.getElementById('tab-' + name);
  if (panel) panel.classList.add('active');
  if (btn) {
    btn.classList.add('border-ardor-red', 'text-ardor-dark', 'font-medium');
    btn.classList.remove('border-transparent', 'text-gray-400');
  }
}
```

- [ ] **Step 3: Verify menu section**

Scroll to menu. Expected: white section, 4 tabs, clicking each tab switches content with a fade. Active tab has red underline. Items show name, description, and red price.

---

### Task 9: Reservations Section

**Files:**
- Modify: `restaurant/index.html` — add reservations section after menu

- [ ] **Step 1: Add reservations HTML** (after `</section>` of menu)

```html
<!-- ═══ RESERVATIONS ═══ -->
<section id="reservations" class="bg-ardor-dark py-24 md:py-32">
  <div class="max-w-xl mx-auto px-6">

    <!-- Header -->
    <div class="text-center mb-12 reveal">
      <p class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-3">Join Us</p>
      <h2 class="font-cormorant font-bold text-white" style="font-size: clamp(2.5rem, 5vw, 4rem);">Haz Tu Reserva</h2>
      <div class="w-16 h-px bg-ardor-gold mx-auto mt-5"></div>
      <p class="font-montserrat text-ardor-muted text-sm mt-5">Reserve your table at ARDOR. We look forward to welcoming you.</p>
    </div>

    <!-- Form -->
    <form class="reveal space-y-6" onsubmit="handleReservation(event)" novalidate>

      <!-- Name + Email row -->
      <div class="grid md:grid-cols-2 gap-6">
        <div>
          <label for="res-name" class="block font-montserrat text-xs tracking-widest uppercase text-ardor-muted mb-2">Full Name</label>
          <input id="res-name" name="name" type="text" required autocomplete="name"
                 placeholder="Ana García"
                 class="w-full bg-transparent border-b border-white/20 focus:border-ardor-red text-white font-montserrat text-sm py-2 outline-none transition-colors duration-200 placeholder:text-white/20 cursor-text" />
        </div>
        <div>
          <label for="res-email" class="block font-montserrat text-xs tracking-widest uppercase text-ardor-muted mb-2">Email</label>
          <input id="res-email" name="email" type="email" required autocomplete="email"
                 placeholder="ana@example.com"
                 class="w-full bg-transparent border-b border-white/20 focus:border-ardor-red text-white font-montserrat text-sm py-2 outline-none transition-colors duration-200 placeholder:text-white/20 cursor-text" />
        </div>
      </div>

      <!-- Date + Time row -->
      <div class="grid md:grid-cols-2 gap-6">
        <div>
          <label for="res-date" class="block font-montserrat text-xs tracking-widest uppercase text-ardor-muted mb-2">Date</label>
          <input id="res-date" name="date" type="date" required
                 class="w-full bg-transparent border-b border-white/20 focus:border-ardor-red text-white font-montserrat text-sm py-2 outline-none transition-colors duration-200 cursor-pointer [color-scheme:dark]" />
        </div>
        <div>
          <label for="res-time" class="block font-montserrat text-xs tracking-widest uppercase text-ardor-muted mb-2">Time</label>
          <select id="res-time" name="time" required
                  class="w-full bg-ardor-dark border-b border-white/20 focus:border-ardor-red text-white font-montserrat text-sm py-2 outline-none transition-colors duration-200 cursor-pointer appearance-none">
            <option value="" disabled selected class="text-ardor-muted">Select time</option>
            <option value="19:00">7:00 PM</option>
            <option value="19:30">7:30 PM</option>
            <option value="20:00">8:00 PM</option>
            <option value="20:30">8:30 PM</option>
            <option value="21:00">9:00 PM</option>
            <option value="21:30">9:30 PM</option>
            <option value="22:00">10:00 PM</option>
          </select>
        </div>
      </div>

      <!-- Guests -->
      <div>
        <label for="res-guests" class="block font-montserrat text-xs tracking-widest uppercase text-ardor-muted mb-2">Guests</label>
        <select id="res-guests" name="guests" required
                class="w-full bg-ardor-dark border-b border-white/20 focus:border-ardor-red text-white font-montserrat text-sm py-2 outline-none transition-colors duration-200 cursor-pointer appearance-none">
          <option value="" disabled selected class="text-ardor-muted">Number of guests</option>
          <option value="1">1 Guest</option>
          <option value="2">2 Guests</option>
          <option value="3">3 Guests</option>
          <option value="4">4 Guests</option>
          <option value="5">5 Guests</option>
          <option value="6">6 Guests</option>
          <option value="7+">7+ Guests (please call)</option>
        </select>
      </div>

      <!-- Submit -->
      <div class="pt-4 text-center">
        <button type="submit"
                class="font-montserrat text-sm tracking-[0.3em] uppercase bg-ardor-gold text-ardor-dark px-12 py-4 font-medium hover:bg-ardor-red hover:text-white transition-all duration-300 cursor-pointer w-full md:w-auto">
          Confirm Reservation
        </button>
      </div>

      <!-- Success message (hidden) -->
      <div id="res-success" class="hidden text-center pt-4">
        <p class="font-cormorant italic text-ardor-gold text-xl">¡Perfecto! Your table is reserved.</p>
        <p class="font-montserrat text-ardor-muted text-xs mt-2">A confirmation will be sent to your email.</p>
      </div>

    </form>
  </div>
</section>
```

- [ ] **Step 2: Add form JS** (in `<script>` block)

```js
// ─── Reservation form ───
function handleReservation(e) {
  e.preventDefault();
  const form = e.target;
  const btn  = form.querySelector('button[type="submit"]');
  btn.textContent = 'Reserving…';
  btn.disabled = true;
  // Simulate async submission
  setTimeout(() => {
    form.querySelectorAll('input, select').forEach(el => { el.disabled = true; });
    btn.style.display = 'none';
    document.getElementById('res-success').classList.remove('hidden');
  }, 1200);
}
```

- [ ] **Step 3: Verify reservations section**

Scroll to reservations. Expected: dark section, underline-only input fields, gold submit button. Fill in form and submit → button shows "Reserving…", then success message appears.

---

### Task 10: Footer

**Files:**
- Modify: `restaurant/index.html` — add footer after reservations

- [ ] **Step 1: Add footer HTML** (after `</section>` of reservations)

```html
<!-- ═══ FOOTER ═══ -->
<footer class="bg-ardor-mid pt-16 pb-8">
  <!-- Red rule -->
  <div class="w-full h-px bg-ardor-red mb-16"></div>

  <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12 mb-16">

    <!-- Brand -->
    <div>
      <p class="font-cormorant font-bold text-white text-3xl tracking-widest mb-3">ARD<span class="text-ardor-red">O</span>R</p>
      <p class="font-cormorant italic text-ardor-muted text-base mb-6">Where Passion Meets the Plate</p>
      <!-- Social icons -->
      <div class="flex gap-4">
        <!-- Instagram -->
        <a href="#" aria-label="ARDOR on Instagram" class="text-ardor-muted hover:text-ardor-red transition-colors duration-200 cursor-pointer">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="0.5" fill="currentColor" stroke="none"/>
          </svg>
        </a>
        <!-- Facebook -->
        <a href="#" aria-label="ARDOR on Facebook" class="text-ardor-muted hover:text-ardor-red transition-colors duration-200 cursor-pointer">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/>
          </svg>
        </a>
        <!-- TripAdvisor (map-pin stand-in) -->
        <a href="#" aria-label="ARDOR on TripAdvisor" class="text-ardor-muted hover:text-ardor-red transition-colors duration-200 cursor-pointer">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="10" r="3"/><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/>
          </svg>
        </a>
      </div>
    </div>

    <!-- Navigation -->
    <div>
      <h4 class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-6">Navigate</h4>
      <ul class="space-y-3 font-montserrat text-sm text-ardor-muted">
        <li><a href="#about"        class="hover:text-white transition-colors duration-200 cursor-pointer">About</a></li>
        <li><a href="#dishes"       class="hover:text-white transition-colors duration-200 cursor-pointer">Signature Dishes</a></li>
        <li><a href="#drinks"       class="hover:text-white transition-colors duration-200 cursor-pointer">Drinks & Bar</a></li>
        <li><a href="#menu"         class="hover:text-white transition-colors duration-200 cursor-pointer">Full Menu</a></li>
        <li><a href="#reservations" class="hover:text-white transition-colors duration-200 cursor-pointer">Reservations</a></li>
      </ul>
    </div>

    <!-- Contact -->
    <div>
      <h4 class="font-montserrat text-xs tracking-[0.4em] uppercase text-ardor-red mb-6">Find Us</h4>
      <address class="not-italic font-montserrat text-sm text-ardor-muted space-y-2">
        <p>Calle de la Pasión, 14</p>
        <p>28001 Madrid, Spain</p>
        <p class="pt-2">+34 91 234 56 78</p>
        <p>hola@ardor.es</p>
      </address>
      <div class="mt-6 font-montserrat text-xs text-ardor-muted space-y-1">
        <p><span class="text-white">Mon–Thu</span> · 7:00 PM – 11:00 PM</p>
        <p><span class="text-white">Fri–Sat</span>  · 7:00 PM – 12:30 AM</p>
        <p><span class="text-white">Sunday</span>  · Closed</p>
      </div>
    </div>

  </div>

  <!-- Bottom bar -->
  <div class="max-w-7xl mx-auto px-6 border-t border-white/5 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
    <p class="font-montserrat text-xs text-ardor-muted">© 2026 ARDOR Madrid. All rights reserved.</p>
    <p class="font-montserrat text-xs text-ardor-muted">Crafted with passion in Madrid</p>
  </div>
</footer>
```

- [ ] **Step 2: Verify footer**

Scroll to bottom. Expected: red top rule, 3-column layout (brand + logo, nav links, contact), social SVG icons visible, hours displayed, copyright bar at bottom.

---

### Task 11: Re-initialise Scroll Reveals

**Files:**
- Modify: `restaurant/index.html` — update JS to capture all `.reveal` elements after full DOM is built

- [ ] **Step 1: Wrap IntersectionObserver in `DOMContentLoaded`** (replace the existing `revealEls` code in `<script>`)

```js
// ─── Scroll reveals (must run after full DOM) ───
document.addEventListener('DOMContentLoaded', () => {
  const revealEls = document.querySelectorAll('.reveal');
  const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        revealObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });
  revealEls.forEach(el => revealObserver.observe(el));
});
```

- [ ] **Step 2: Final full-page verify**

Open `index.html` and scroll through all sections end to end. Verify:
- [ ] Navbar transparent → frosted on scroll
- [ ] Hero dish spins continuously, embers float, CTA scrolls to reservations
- [ ] About text and image reveal on scroll
- [ ] Dish plates spin on hover
- [ ] Drink cards show ripple on hover
- [ ] Menu tabs switch correctly with fade
- [ ] Reservation form submits and shows success
- [ ] Footer renders correctly on desktop and mobile (375px)
- [ ] No console errors

- [ ] **Step 3: Final commit**

```bash
git add index.html
git commit -m "feat: complete ARDOR restaurant showcase with all sections and animations"
```
