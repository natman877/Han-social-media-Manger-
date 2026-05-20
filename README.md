<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
<title>HAN - Social Media Manager</title>
<script src="https://cdn.tailwindcss.com"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Great+Vibes&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --gold: #C9A96E;
  --gold-light: #E8D5A3;
  --gold-dark: #8B7340;
  --cream: #FDF8F0;
  --cream-dark: #F5EDE0;
  --text-dark: #2C2416;
  --text-mid: #5C4E3A;
}

html { scroll-behavior: smooth; }

body {
  font-family: 'Inter', sans-serif;
  background: var(--cream);
  color: var(--text-dark);
  overflow-x: hidden;
  -webkit-tap-highlight-color: transparent;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom cursor - desktop only */
@media (hover: hover) and (pointer: fine) {
  .custom-cursor, .cursor-dot { display: block; }
}
@media (hover: none) {
  .custom-cursor, .cursor-dot { display: none !important; }
}

.custom-cursor {
  width: 20px; height: 20px;
  border: 2px solid var(--gold); border-radius: 50%;
  position: fixed; pointer-events: none; z-index: 9999;
  transition: transform 0.15s ease, background 0.15s ease;
  mix-blend-mode: difference;
}
.custom-cursor.hover { transform: scale(2.5); background: rgba(201,169,110,0.2); }
.cursor-dot { width: 5px; height: 5px; background: var(--gold); border-radius: 50%; position: fixed; pointer-events: none; z-index: 9999; }

/* Preloader */
.preloader {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: var(--cream); z-index: 10000;
  display: flex; align-items: center; justify-content: center;
  flex-direction: column;
  transition: opacity 0.8s ease, visibility 0.8s ease;
}
.preloader.hidden { opacity: 0; visibility: hidden; }
.preloader-text {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 8vw, 3rem);
  color: var(--gold); letter-spacing: clamp(0.3rem, 3vw, 1rem);
  animation: preloaderPulse 1.5s ease-in-out infinite;
}
.preloader-line {
  width: 0; height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  margin-top: 2rem;
  animation: preloaderLine 2s ease-in-out forwards;
}
@keyframes preloaderPulse { 0%,100%{opacity:0.3} 50%{opacity:1} }
@keyframes preloaderLine { 0%{width:0} 100%{width:min(200px, 50vw)} }

/* Gold shimmer */
.gold-shimmer {
  background: linear-gradient(110deg, var(--gold-dark) 0%, var(--gold) 20%, var(--gold-light) 40%, var(--gold) 60%, var(--gold-dark) 80%, var(--gold) 100%);
  background-size: 200% 100%;
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  animation: shimmer 4s linear infinite;
}
@keyframes shimmer { 0%{background-position:200% center} 100%{background-position:-200% center} }

/* Particles - reduced on mobile */
.particles-container { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }
.particle {
  position: absolute; width: 3px; height: 3px;
  background: var(--gold-light); border-radius: 50%; opacity: 0;
  animation: floatParticle linear infinite;
}
@keyframes floatParticle {
  0%{opacity:0;transform:translateY(100vh) scale(0)}
  10%{opacity:0.5} 90%{opacity:0.5}
  100%{opacity:0;transform:translateY(-10vh) scale(1)}
}

/* Scroll reveal */
.reveal { opacity: 0; transform: translateY(50px); transition: all 0.9s cubic-bezier(0.22, 1, 0.36, 1); }
.reveal.active { opacity: 1; transform: translateY(0); }
.reveal-scale { opacity: 0; transform: scale(0.85); transition: all 0.9s cubic-bezier(0.22, 1, 0.36, 1); }
.reveal-scale.active { opacity: 1; transform: scale(1); }
.stagger-children > * {
  opacity: 0; transform: translateY(30px);
  transition: all 0.6s cubic-bezier(0.22, 1, 0.36, 1);
}
.stagger-children.active > *:nth-child(1){transition-delay:0.1s;opacity:1;transform:translateY(0)}
.stagger-children.active > *:nth-child(2){transition-delay:0.2s;opacity:1;transform:translateY(0)}
.stagger-children.active > *:nth-child(3){transition-delay:0.3s;opacity:1;transform:translateY(0)}
.stagger-children.active > *:nth-child(4){transition-delay:0.4s;opacity:1;transform:translateY(0)}
.stagger-children.active > *:nth-child(5){transition-delay:0.5s;opacity:1;transform:translateY(0)}
.stagger-children.active > *:nth-child(6){transition-delay:0.6s;opacity:1;transform:translateY(0)}

/* HERO - Perfect mobile */
.hero {
  min-height: 100svh; position: relative;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden; background: var(--cream);
  padding: clamp(5rem, 15vh, 8rem) clamp(1rem, 4vw, 2rem) clamp(4rem, 10vh, 6rem);
}
.hero-bg {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  opacity: 0.1; background-size: cover;
  background-position: center;
  animation: slowZoom 30s ease-in-out infinite alternate;
}
@keyframes slowZoom { 0%{transform:scale(1)} 100%{transform:scale(1.1)} }
.hero-glow {
  position: absolute;
  width: clamp(200px, 50vw, 600px);
  height: clamp(200px, 50vw, 600px);
  border-radius: 50%;
  background: radial-gradient(circle, rgba(201,169,110,0.12) 0%, transparent 70%);
  animation: glowPulse 6s ease-in-out infinite;
}
@keyframes glowPulse { 0%,100%{transform:scale(1);opacity:0.5} 50%{transform:scale(1.2);opacity:1} }
.crown-icon {
  width: clamp(40px, 10vw, 80px);
  height: clamp(40px, 10vw, 80px);
  animation: crownFloat 3s ease-in-out infinite;
}
@keyframes crownFloat { 0%,100%{transform:translateY(0) rotate(0)} 50%{transform:translateY(-8px) rotate(2deg)} }
.hero-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(3rem, 18vw, 10rem);
  font-weight: 600; letter-spacing: 0.05em; line-height: 1;
}
.hero-subtitle {
  font-family: 'Great Vibes', cursive;
  font-size: clamp(1.3rem, 5vw, 3rem);
  color: var(--gold); margin-top: -0.3rem;
}
.hero-tagline {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(0.7rem, 2.5vw, 1.1rem);
  color: var(--text-mid); letter-spacing: 0.12em; text-transform: uppercase;
}
.animated-line {
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  width: 0; animation: lineExpand 1.5s ease forwards; animation-delay: 1s;
  max-width: min(300px, 70vw); margin-left: auto; margin-right: auto;
}
@keyframes lineExpand { to{width:100%} }

/* Section divider */
.section-divider { display: flex; align-items: center; justify-content: center; gap: 0.75rem; margin: 0 auto; }
.divider-line { height: 1px; width: clamp(40px, 15vw, 80px); background: linear-gradient(90deg, transparent, var(--gold), transparent); }
.divider-diamond { width: clamp(6px, 1.5vw, 8px); height: clamp(6px, 1.5vw, 8px); background: var(--gold); transform: rotate(45deg); }

/* Magnetic button */
.magnetic-btn {
  display: inline-flex; align-items: center; gap: 0.5rem;
  background: linear-gradient(135deg, var(--gold), var(--gold-dark));
  color: white; padding: clamp(0.8rem, 2vw, 1rem) clamp(1.5rem, 5vw, 2.5rem);
  border-radius: 50px; text-decoration: none;
  font-weight: 600; font-size: clamp(0.7rem, 2.2vw, 0.85rem);
  letter-spacing: 0.08em; text-transform: uppercase;
  transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
  position: relative; overflow: hidden; border: none; cursor: pointer;
  touch-action: manipulation; -webkit-tap-highlight-color: transparent;
}
.magnetic-btn::before {
  content: ''; position: absolute; top: 0; left: -100%;
  width: 100%; height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
  transition: left 0.6s ease;
}
.magnetic-btn:hover::before { left: 100%; }
@media (hover: hover) {
  .magnetic-btn:hover { transform: translateY(-3px); box-shadow: 0 15px 40px rgba(201,169,110,0.4); }
}
.magnetic-btn:active { transform: translateY(-1px) scale(0.97); }

/* Marquee */
.marquee-container {
  overflow: hidden; padding: clamp(1rem, 3vw, 2rem) 0;
  border-top: 1px solid rgba(201,169,110,0.15);
  border-bottom: 1px solid rgba(201,169,110,0.15);
}
.marquee-track { display: flex; animation: marquee 22s linear infinite; width: max-content; }
.marquee-item {
  font-family: 'Playfair Display', serif;
  font-size: clamp(0.8rem, 3vw, 1.5rem);
  color: rgba(201,169,110,0.25); white-space: nowrap;
  padding: 0 clamp(1rem, 4vw, 3rem); font-weight: 600; letter-spacing: 0.08em;
}
.marquee-dot { color: var(--gold); padding: 0 0.5rem; font-size: 0.6rem; }
@keyframes marquee { 0%{transform:translateX(0)} 100%{transform:translateX(-50%)} }

/* Navigation */
.nav {
  position: fixed; top: 0; left: 0; width: 100%; z-index: 1000;
  padding: clamp(0.8rem, 2vw, 1.5rem) clamp(1rem, 3vw, 3rem);
  transition: all 0.5s ease;
  display: flex; justify-content: space-between; align-items: center;
}
.nav.scrolled {
  background: rgba(253,248,240,0.95);
  backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
  box-shadow: 0 4px 30px rgba(201,169,110,0.08);
  padding: clamp(0.6rem, 1.5vw, 1rem) clamp(1rem, 3vw, 3rem);
}
.nav-logo {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.3rem, 4vw, 1.8rem);
  font-weight: 700; color: var(--gold);
  text-decoration: none; letter-spacing: 0.1em;
}

/* Desktop nav links */
.nav-links { display: none; gap: 2rem; list-style: none; }
.nav-links a {
  text-decoration: none; color: var(--text-dark);
  font-size: 0.85rem; font-weight: 500;
  letter-spacing: 0.08em; text-transform: uppercase;
  position: relative; padding: 0.3rem 0; transition: color 0.3s ease;
}
.nav-links a::after {
  content: ''; position: absolute; bottom: 0; left: 0;
  width: 0; height: 1.5px; background: var(--gold);
  transition: width 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}
.nav-links a:hover { color: var(--gold); }
.nav-links a:hover::after { width: 100%; }

/* Mobile menu - full screen */
.nav-links.mobile-open {
  display: flex; position: fixed; top: 0; left: 0;
  width: 100%; height: 100dvh;
  background: rgba(253,248,240,0.98);
  backdrop-filter: blur(30px); -webkit-backdrop-filter: blur(30px);
  flex-direction: column; align-items: center; justify-content: center;
  gap: clamp(1.5rem, 5vh, 2.5rem); z-index: 1000;
}
.nav-links.mobile-open a {
  font-size: clamp(1.3rem, 5vw, 1.8rem);
  font-weight: 600; letter-spacing: 0.1em;
}
.nav-links.mobile-open a::after { display: none; }

.mobile-toggle {
  display: flex; flex-direction: column; gap: 5px; cursor: pointer;
  padding: 8px; z-index: 1001; touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}
.mobile-toggle span {
  width: clamp(20px, 5vw, 25px); height: 2px;
  background: var(--gold); transition: all 0.3s ease; border-radius: 2px;
}
.mobile-toggle.active span:nth-child(1){transform:rotate(45deg) translate(5px,5px)}
.mobile-toggle.active span:nth-child(2){opacity:0}
.mobile-toggle.active span:nth-child(3){transform:rotate(-45deg) translate(5px,-5px)}

/* Show desktop nav only on larger screens */
@media (min-width: 768px) {
  .nav-links { display: flex; }
  .mobile-toggle { display: none; }
  .nav-links.mobile-open { display: none !important; }
}

/* SERVICES - Perfect mobile grid */
.services-section {
  position: relative; padding: clamp(4rem, 8vw, 8rem) clamp(1rem, 3vw, 2rem);
  overflow: hidden;
}

.service-grid {
  display: grid;
  gap: clamp(0.75rem, 2vw, 1.5rem);
  max-width: 1100px;
  margin: 0 auto;
  width: 100%;
}

/* Mobile: 1 column */
@media (max-width: 479px) {
  .service-grid { grid-template-columns: 1fr; }
}
/* Tablet: 2 columns */
@media (min-width: 480px) and (max-width: 767px) {
  .service-grid { grid-template-columns: repeat(2, 1fr); }
}
/* Desktop: 4 columns */
@media (min-width: 768px) {
  .service-grid { grid-template-columns: repeat(4, 1fr); gap: 1.5rem; }
}

.service-simple-card {
  position: relative; background: white;
  border-radius: clamp(1rem, 3vw, 1.5rem);
  padding: clamp(1.25rem, 3vw, 2.5rem) clamp(1rem, 3vw, 2rem);
  border: 1px solid rgba(201,169,110,0.1);
  transition: all 0.5s cubic-bezier(0.22, 1, 0.36, 1);
  overflow: hidden; touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}
.service-simple-card::before {
  content: ''; position: absolute; top: 0; left: 0;
  width: 100%; height: 100%;
  background: linear-gradient(145deg, rgba(201,169,110,0.04), transparent 60%);
  opacity: 0; transition: opacity 0.5s ease;
}
.service-simple-card:active { transform: scale(0.97); }
@media (hover: hover) {
  .service-simple-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 25px 60px rgba(201,169,110,0.12);
    border-color: rgba(201,169,110,0.3);
  }
  .service-simple-card:hover::before { opacity: 1; }
}
.service-simple-card .card-number {
  position: absolute; top: clamp(10px, 2vw, 16px); right: clamp(12px, 3vw, 20px);
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 8vw, 4rem);
  font-weight: 700; color: rgba(201,169,110,0.06);
  line-height: 1; user-select: none;
  transition: all 0.5s ease;
}
.service-simple-card .icon-wrap {
  width: clamp(44px, 8vw, 60px);
  height: clamp(44px, 8vw, 60px);
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(201,169,110,0.1), rgba(201,169,110,0.04));
  display: flex; align-items: center; justify-content: center;
  margin-bottom: clamp(0.875rem, 2vw, 1.5rem);
  position: relative; z-index: 1;
  transition: all 0.5s cubic-bezier(0.22, 1, 0.36, 1);
}
@media (hover: hover) {
  .service-simple-card:hover .icon-wrap {
    background: linear-gradient(135deg, var(--gold), var(--gold-light));
    transform: scale(1.08);
    box-shadow: 0 10px 30px rgba(201,169,110,0.25);
  }
}
.service-simple-card .icon-wrap svg {
  width: clamp(20px, 5vw, 28px);
  height: clamp(20px, 5vw, 28px);
  stroke: var(--gold); fill: none; stroke-width: 1.5;
  stroke-linecap: round; stroke-linejoin: round;
  transition: all 0.5s ease;
}
@media (hover: hover) {
  .service-simple-card:hover .icon-wrap svg { stroke: white; }
}
.service-simple-card .card-heading {
  font-family: 'Playfair Display', serif;
  font-size: clamp(0.95rem, 3vw, 1.25rem);
  font-weight: 600; color: var(--text-dark);
  margin-bottom: 0.3rem; position: relative; z-index: 1;
}
.service-simple-card .card-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(0.8rem, 2.5vw, 1rem);
  line-height: 1.6; color: var(--text-mid); opacity: 0.8;
  position: relative; z-index: 1;
}
.service-simple-card:nth-child(2) { border-color: rgba(201,169,110,0.2); }
.service-simple-card:nth-child(2)::before { opacity: 1; }

/* PACKAGES - Perfect mobile */
.packages-section {
  position: relative;
  padding: clamp(4rem, 8vw, 8rem) clamp(1rem, 3vw, 2rem);
  background: linear-gradient(180deg, var(--cream) 0%, var(--cream-dark) 100%);
}

.packages-grid {
  display: grid;
  gap: clamp(0.875rem, 2vw, 1.5rem);
  max-width: 1100px;
  margin: 0 auto;
  width: 100%;
  align-items: start;
}

/* Mobile: 1 column */
@media (max-width: 639px) {
  .packages-grid { grid-template-columns: 1fr; max-width: 420px; }
}
/* Tablet: 3 columns */
@media (min-width: 640px) and (max-width: 1023px) {
  .packages-grid { grid-template-columns: repeat(3, 1fr); gap: 1rem; }
}
/* Desktop */
@media (min-width: 1024px) {
  .packages-grid { grid-template-columns: repeat(3, 1fr); gap: 1.5rem; }
}

.package-card {
  position: relative; background: white;
  border-radius: clamp(1rem, 3vw, 1.5rem);
  padding: clamp(1.5rem, 4vw, 3rem) clamp(1.25rem, 3vw, 2.5rem);
  border: 1px solid rgba(201,169,110,0.12);
  transition: all 0.5s cubic-bezier(0.22, 1, 0.36, 1);
  overflow: hidden; min-height: auto;
  display: flex; flex-direction: column;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}
.package-card.featured {
  border: 2px solid var(--gold);
  box-shadow: 0 10px 40px rgba(201,169,110,0.12);
}
@media (hover: hover) {
  .package-card:hover { transform: translateY(-12px); box-shadow: 0 30px 60px rgba(201,169,110,0.12); }
  .package-card.featured { transform: scale(1.03); box-shadow: 0 20px 60px rgba(201,169,110,0.15); }
  .package-card.featured:hover { transform: scale(1.03) translateY(-12px); box-shadow: 0 35px 70px rgba(201,169,110,0.2); }
}
.popular-badge {
  position: absolute; top: 0; right: clamp(15px, 4vw, 30px);
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: white; padding: 0.3rem clamp(0.5rem, 2vw, 1.2rem);
  border-radius: 0 0 10px 10px;
  font-size: clamp(0.55rem, 1.8vw, 0.7rem);
  font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase;
  animation: badgePulse 2s ease-in-out infinite;
}
@keyframes badgePulse { 0%,100%{box-shadow:0 4px 15px rgba(201,169,110,0.3)} 50%{box-shadow:0 4px 25px rgba(201,169,110,0.5)} }
.package-number {
  width: clamp(34px, 8vw, 45px);
  height: clamp(34px, 8vw, 45px);
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: white; display: flex; align-items: center; justify-content: center;
  font-family: 'Playfair Display', serif;
  font-size: clamp(0.8rem, 2.5vw, 1.1rem);
  font-weight: 600; margin-bottom: clamp(1rem, 2.5vw, 1.5rem);
}
.package-name {
  font-family: 'Great Vibes', cursive;
  font-size: clamp(1.3rem, 5vw, 1.8rem);
  color: var(--gold);
}
.package-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.1rem, 3.5vw, 1.5rem);
  font-weight: 600;
}
.package-tag {
  display: inline-block;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: white; padding: 0.2rem clamp(0.5rem, 2vw, 1rem);
  border-radius: 100px;
  font-size: clamp(0.55rem, 2vw, 0.7rem);
  font-weight: 600; letter-spacing: 0.04em; text-transform: uppercase;
  margin: 0.4rem 0 clamp(1rem, 2.5vw, 1.5rem); line-height: 1.4;
}
.package-feature {
  display: flex; align-items: flex-start; gap: 0.5rem;
  margin-bottom: 0.5rem;
  font-size: clamp(0.75rem, 2.2vw, 0.9rem);
  color: var(--text-mid); line-height: 1.4;
}
.feature-check {
  width: clamp(16px, 4vw, 20px);
  height: clamp(16px, 4vw, 20px);
  min-width: clamp(16px, 4vw, 20px);
  border-radius: 50%;
  background: rgba(201,169,110,0.12);
  display: flex; align-items: center; justify-content: center; margin-top: 1px;
}
.feature-check svg { width: clamp(9px, 2.5vw, 12px); height: clamp(9px, 2.5vw, 12px); stroke: var(--gold); fill: none; stroke-width: 3; }
.package-price {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.8rem, 8vw, 2.8rem);
  font-weight: 700; color: var(--gold);
  margin-top: auto; padding-top: clamp(1.25rem, 3vw, 2rem);
}
.package-price span { font-size: clamp(0.7rem, 2vw, 1rem); font-weight: 400; color: var(--text-mid); }

/* CONTACT */
.contact-section {
  position: relative; padding: clamp(4rem, 8vw, 8rem) clamp(1rem, 3vw, 2rem);
  text-align: center; overflow: hidden;
}
.contact-card {
  max-width: clamp(280px, 90vw, 500px);
  margin: 0 auto; background: white;
  border-radius: clamp(1rem, 3vw, 1.5rem);
  padding: clamp(1.5rem, 5vw, 3rem) clamp(1.25rem, 4vw, 3rem);
  border: 1px solid rgba(201,169,110,0.15);
  position: relative; overflow: hidden;
}
.contact-card::before {
  content: ''; position: absolute; top: -50%; left: -50%;
  width: 200%; height: 200%;
  background: conic-gradient(from 0deg, transparent, rgba(201,169,110,0.08), transparent, rgba(201,169,110,0.08), transparent);
  animation: rotateBorder 8s linear infinite;
}
.contact-card::after {
  content: ''; position: absolute; inset: 2px;
  background: white; border-radius: calc(1.5rem - 2px); z-index: 0;
}
.contact-card > * { position: relative; z-index: 1; }
@keyframes rotateBorder { to{transform:rotate(360deg)} }
.cta-brush {
  display: inline-block;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: white; padding: 0.4rem 1.5rem;
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(0.75rem, 2.5vw, 1rem);
  letter-spacing: 0.12em; text-transform: uppercase;
  clip-path: polygon(2% 0%, 98% 5%, 100% 50%, 98% 100%, 2% 95%, 0% 50%);
}
.phone-link {
  display: inline-flex; align-items: center; gap: 0.75rem;
  background: white; border: 1.5px solid rgba(201,169,110,0.2);
  border-radius: 100px; padding: clamp(0.75rem, 2vw, 1rem) clamp(1rem, 3vw, 1.5rem);
  text-decoration: none; transition: all 0.4s ease;
  touch-action: manipulation; -webkit-tap-highlight-color: transparent;
  width: 100%; max-width: 320px;
  justify-content: center;
}
@media (hover: hover) {
  .phone-link:hover { border-color: rgba(201,169,110,0.5); box-shadow: 0 15px 40px rgba(201,169,110,0.15); }
}
.phone-link:active { transform: scale(0.97); }
.phone-icon-wrap {
  width: 40px; height: 40px; min-width: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 4px 15px rgba(201,169,110,0.25);
}
.phone-icon-wrap svg { width: 18px; height: 18px; }
.glow-effect {
  position: absolute;
  width: clamp(150px, 30vw, 300px);
  height: clamp(150px, 30vw, 300px);
  border-radius: 50%;
  background: radial-gradient(circle, rgba(201,169,110,0.06) 0%, transparent 70%);
  pointer-events: none;
}

/* Progress bar */
.progress-container { position: fixed; top: 0; left: 0; width: 100%; height: 3px; z-index: 10001; }
.progress-bar { height: 100%; background: linear-gradient(90deg, var(--gold-dark), var(--gold), var(--gold-light)); width: 0%; transition: width 0.1s linear; }

/* Back to top */
.back-to-top {
  position: fixed; bottom: clamp(1rem, 3vw, 2rem); right: clamp(1rem, 3vw, 2rem);
  width: 44px; height: 44px; border-radius: 50%;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: white; display: flex; align-items: center; justify-content: center;
  cursor: pointer; opacity: 0; visibility: hidden;
  transition: all 0.4s ease; z-index: 100; border: none;
  box-shadow: 0 5px 20px rgba(201,169,110,0.3);
  touch-action: manipulation; -webkit-tap-highlight-color: transparent;
}
.back-to-top.visible { opacity: 1; visibility: visible; }
.back-to-top:active { transform: scale(0.9); }
@media (hover: hover) {
  .back-to-top:hover { transform: translateY(-5px); box-shadow: 0 10px 30px rgba(201,169,110,0.4); }
}

footer { padding: clamp(1.5rem, 4vw, 2rem) clamp(1rem, 3vw, 2rem); text-align: center; border-top: 1px solid rgba(201,169,110,0.1); }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; }
}
::selection { background: var(--gold); color: white; }
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--cream); }
::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 4px; }
</style>
</head>
<body>

<!-- Preloader -->
<div class="preloader" id="preloader">
  <div class="preloader-text">HAN</div>
  <div class="preloader-line"></div>
</div>

<div class="progress-container"><div class="progress-bar" id="progressBar"></div></div>
<div class="custom-cursor" id="cursor"></div>
<div class="cursor-dot" id="cursorDot"></div>
<div class="particles-container" id="particles"></div>

<nav class="nav" id="nav">
  <a href="#" class="nav-logo">HAN</a>
  <ul class="nav-links" id="navLinks">
    <li><a href="#services">Services</a></li>
    <li><a href="#packages">Packages</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#contact" class="magnetic-btn" style="padding:0.6rem 1.5rem;font-size:0.75rem;">Let's Talk</a></li>
  </ul>
  <div class="mobile-toggle" id="mobileToggle" onclick="toggleMenu()">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- Hero -->
<section class="hero" id="hero">
  <div class="hero-glow" style="top:15%;left:20%;"></div>
  <div class="hero-glow" style="bottom:10%;right:15%;animation-delay:3s;"></div>
  <div class="text-center relative z-10 px-4 w-full max-w-3xl mx-auto">
    <div class="mb-4 md:mb-6 reveal" style="transition-delay:0.2s;">
      <svg class="crown-icon mx-auto" viewBox="0 0 100 80" fill="none">
        <path d="M10 60L25 20L40 40L50 10L60 40L75 20L90 60Z" stroke="url(#gG)" stroke-width="2.5" fill="none" stroke-linejoin="round"/>
        <path d="M5 65Q50 75 95 65" stroke="url(#gG)" stroke-width="2.5" fill="none"/>
        <defs><linearGradient id="gG" x1="0" y1="0" x2="100" y2="0"><stop offset="0%" stop-color="#8B7340"/><stop offset="50%" stop-color="#C9A96E"/><stop offset="100%" stop-color="#E8D5A3"/></linearGradient></defs>
      </svg>
    </div>
    <h1 class="hero-title gold-shimmer reveal" style="transition-delay:0.4s;">HAN</h1>
    <p class="hero-subtitle reveal" style="transition-delay:0.6s;">Social Media Manager</p>
    <div class="animated-line my-4 md:my-6"></div>
    <p class="hero-tagline reveal" style="transition-delay:0.8s;">Filming · Editing · Content Strategy · Content Creator</p>
    <p class="mt-4 md:mt-6 max-w-xl mx-auto text-gray-600 leading-relaxed reveal" style="transition-delay:1s;font-family:'Cormorant Garamond',serif;font-size:clamp(0.9rem,2.8vw,1.15rem);">
      I help brands and businesses create clean, engaging and high-quality content that <span class="text-yellow-700 font-semibold">attracts attention</span> and <span class="text-yellow-700 font-semibold">drives results</span>.
    </p>
    <div class="mt-6 md:mt-10 reveal" style="transition-delay:1.2s;">
      <a href="#packages" class="magnetic-btn"><span>View Packages</span><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg></a>
    </div>
  </div>
  <div class="absolute bottom-4 md:bottom-8 left-1/2 -translate-x-1/2 z-10" style="animation:floatParticle 2s ease-in-out infinite;">
    <div class="flex flex-col items-center gap-1.5 opacity-40">
      <span style="font-size:0.6rem;letter-spacing:0.2em;text-transform:uppercase;">Scroll</span>
      <svg width="16" height="26" viewBox="0 0 18 28" fill="none" stroke="var(--gold)" stroke-width="1.5"><rect x="1" y="1" width="16" height="26" rx="8"/><circle cx="9" cy="8" r="3" fill="var(--gold)"><animate attributeName="cy" values="8;16;8" dur="2s" repeatCount="indefinite"/><animate attributeName="opacity" values="1;0.3;1" dur="2s" repeatCount="indefinite"/></circle></svg>
    </div>
  </div>
</section>

<!-- Marquee -->
<div class="marquee-container">
  <div class="marquee-track">
    <span class="marquee-item">FILMING</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">VIDEO EDITING</span><span class="marquee-dot"></span>
    <span class="marquee-item">CONTENT STRATEGY</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">SOCIAL MEDIA</span><span class="marquee-dot"></span>
    <span class="marquee-item">BRAND GROWTH</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">CREATIVE IDEAS</span><span class="marquee-dot"></span>
    <span class="marquee-item">HIGH QUALITY</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">ENGAGING CONTENT</span><span class="marquee-dot"></span>
    <span class="marquee-item">FILMING</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">VIDEO EDITING</span><span class="marquee-dot"></span>
    <span class="marquee-item">CONTENT STRATEGY</span><span class="marquee-dot"></span>
    <span class="marquee-item">SOCIAL MEDIA</span><span class="marquee-dot"></span>
    <span class="marquee-item">BRAND GROWTH</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">CREATIVE IDEAS</span><span class="marquee-dot"></span>
    <span class="marquee-item">HIGH QUALITY</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">ENGAGING CONTENT</span><span class="marquee-dot"></span>
  </div>
</div>

<!-- Services -->
<section class="services-section" id="services">
  <div class="text-center mb-10 md:mb-16">
    <p class="text-xs tracking-[0.3em] uppercase text-yellow-700/60 mb-2.5 reveal" style="font-family:'Cormorant Garamond',serif;">What I Offer</p>
    <h2 class="text-3xl md:text-5xl font-bold mb-3 reveal" style="font-family:'Playfair Display',serif;transition-delay:0.1s;">
      <span class="gold-shimmer">SERVICES</span>
    </h2>
    <div class="section-divider mt-3 reveal" style="transition-delay:0.2s;">
      <div class="divider-line"></div><div class="divider-diamond"></div><div class="divider-line"></div>
    </div>
    <p class="mt-4 text-gray-500 max-w-md mx-auto reveal" style="transition-delay:0.3s;font-family:'Cormorant Garamond',serif;font-size:clamp(0.85rem,2.5vw,1.1rem);">
      Turning ideas into content that stands out.
    </p>
  </div>

  <div class="service-grid stagger-children" id="servicesGrid">
    <div class="service-simple-card">
      <span class="card-number">01</span>
      <div class="icon-wrap">
        <svg viewBox="0 0 24 24"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
      </div>
      <h3 class="card-heading">Filming</h3>
      <p class="card-text">High-quality shooting for brands & businesses that captures your essence perfectly.</p>
    </div>
    <div class="service-simple-card">
      <span class="card-number">02</span>
      <div class="icon-wrap">
        <svg viewBox="0 0 24 24"><rect x="2" y="6" width="20" height="14" rx="2" ry="2"/><line x1="2" y1="10" x2="22" y2="10"/><line x1="8" y1="20" x2="8" y2="14"/><line x1="16" y1="20" x2="16" y2="14"/></svg>
      </div>
      <h3 class="card-heading">Video Editing</h3>
      <p class="card-text">Clean, trendy & engaging edits that keep your audience hooked from start to finish.</p>
    </div>
    <div class="service-simple-card">
      <span class="card-number">03</span>
      <div class="icon-wrap">
        <svg viewBox="0 0 24 24"><path d="M9 18h6"/><path d="M10 22h4"/><path d="M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2z"/><line x1="9" y1="2" x2="9" y2="4"/><line x1="15" y1="2" x2="15" y2="4"/></svg>
      </div>
      <h3 class="card-heading">Content Strategy</h3>
      <p class="card-text">Creative ideas that match your brand vision and amplify your unique story.</p>
    </div>
    <div class="service-simple-card">
      <span class="card-number">04</span>
      <div class="icon-wrap">
        <svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2" ry="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/><polyline points="7 13 10 10 13 13 17 9"/></svg>
      </div>
      <h3 class="card-heading">Social Media Content</h3>
      <p class="card-text">Optimized content that drives engagement and grows your audience organically.</p>
    </div>
  </div>
</section>

<!-- Packages -->
<section class="packages-section" id="packages">
  <div class="max-w-7xl mx-auto">
    <div class="text-center mb-10 md:mb-16">
      <p class="text-xs tracking-[0.3em] uppercase text-yellow-700/60 mb-2.5 reveal" style="font-family:'Cormorant Garamond',serif;">Choose Your Plan</p>
      <h2 class="text-3xl md:text-5xl font-bold mb-3 reveal" style="font-family:'Playfair Display',serif;transition-delay:0.1s;">
        <span class="gold-shimmer">CONTENT CREATION</span> PACKAGES
      </h2>
      <div class="section-divider mt-3 reveal" style="transition-delay:0.2s;">
        <div class="divider-line"></div><div class="divider-diamond"></div><div class="divider-line"></div>
      </div>
    </div>

    <div class="packages-grid stagger-children" id="packagesGrid">
      <div class="package-card" style="transition-delay:0.2s;">
        <div class="package-number">01</div>
        <div class="package-name">Daily</div>
        <div class="package-title">PACKAGE</div>
        <div class="package-tag">Perfect for Daily Content Needs</div>
        <div class="mt-3 space-y-2.5">
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>1 filming session</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>2-3 edited videos</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Editing included</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Ready-to-post videos</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>High quality + trendy style</span></div>
        </div>
        <div class="package-price"><span class="count-up" data-target="3000">0</span> <span>ETB</span></div>
      </div>

      <div class="package-card featured" style="transition-delay:0.35s;">
        <div class="popular-badge">MOST POPULAR</div>
        <div class="package-number" style="background:linear-gradient(135deg,#8B7340,#C9A96E);">02</div>
        <div class="package-name">Monthly</div>
        <div class="package-title">PACKAGE</div>
        <div class="package-tag" style="background:linear-gradient(135deg,#8B7340,#C9A96E);">4 Days Per Month (1 Day Per Week)</div>
        <div class="mt-3 space-y-2.5">
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>4 working days per month</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>3 edited videos per day</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Filming + editing included</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Creative content ideas</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Social media optimized content</span></div>
        </div>
        <div class="package-price"><span class="count-up" data-target="8000">0</span> <span>ETB</span></div>
      </div>

      <div class="package-card" style="transition-delay:0.5s;">
        <div class="package-number">03</div>
        <div class="package-name">Extended</div>
        <div class="package-title">MONTHLY PACKAGE</div>
        <div class="package-tag">For More Consistent Growth</div>
        <div class="mt-3 space-y-2.5">
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>8 working days per month</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>2-3 edited videos per day</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Filming + editing included</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>Faster delivery</span></div>
          <div class="package-feature"><div class="feature-check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12" stroke-linecap="round" stroke-linejoin="round"/></svg></div><span>More consistent content flow</span></div>
        </div>
        <div class="package-price"><span class="count-up" data-target="12000">0</span> <span>ETB</span></div>
      </div>
    </div>
  </div>
</section>

<!-- Marquee 2 -->
<div class="marquee-container" style="border-top-color:transparent;">
  <div class="marquee-track" style="animation-direction:reverse;">
    <span class="marquee-item">ATTRACT ATTENTION</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">DRIVE RESULTS</span><span class="marquee-dot"></span>
    <span class="marquee-item">BUILD BRAND</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">GROW AUDIENCE</span><span class="marquee-dot"></span>
    <span class="marquee-item">CREATE IMPACT</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">STAND OUT</span><span class="marquee-dot"></span>
    <span class="marquee-item">ATTRACT ATTENTION</span><span class="marquee-dot"></span>
    <span class="marquee-item">DRIVE RESULTS</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">BUILD BRAND</span><span class="marquee-dot"></span>
    <span class="marquee-item">GROW AUDIENCE</span><span class="marquee-dot">✦</span>
    <span class="marquee-item">CREATE IMPACT</span><span class="marquee-dot"></span>
    <span class="marquee-item">STAND OUT</span><span class="marquee-dot"></span>
  </div>
</div>

<!-- Contact -->
<section class="contact-section" id="contact">
  <div class="glow-effect" style="top:5%;left:5%;"></div>
  <div class="glow-effect" style="bottom:5%;right:5%;"></div>
  <div class="text-center mb-10 md:mb-14">
    <p class="text-xs tracking-[0.3em] uppercase text-yellow-700/60 mb-2.5 reveal" style="font-family:'Cormorant Garamond',serif;">Get In Touch</p>
    <h2 class="text-3xl md:text-5xl font-bold mb-3 reveal" style="font-family:'Playfair Display',serif;transition-delay:0.1s;">
      LET'S WORK <span class="gold-shimmer">TOGETHER</span>
    </h2>
    <div class="section-divider mt-3 reveal" style="transition-delay:0.2s;">
      <div class="divider-line"></div><div class="divider-diamond"></div><div class="divider-line"></div>
    </div>
  </div>
  <div class="contact-card reveal-scale">
    <div class="py-3">
      <div class="cta-brush mb-5">Let's Work Together</div>
      <p class="text-gray-500 mb-6" style="font-family:'Cormorant Garamond',serif;font-size:clamp(0.85rem,2.5vw,1.1rem);line-height:1.6;">Ready to elevate your brand's content? Reach out and let's create something amazing.</p>
      <a href="tel:+251927183618" class="phone-link">
        <div class="phone-icon-wrap">
          <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
        </div>
        <div class="text-left">
          <p class="text-[0.6rem] text-gray-400 uppercase tracking-wider">Call Us</p>
          <p class="text-base md:text-lg font-semibold" style="color:var(--text-dark);">+251 927 183 618</p>
        </div>
      </a>
      <p class="mt-6 text-[0.6rem] text-gray-400 tracking-wider uppercase">Serious inquiries only ♡</p>
    </div>
  </div>
</section>

<footer>
  <p class="text-sm text-gray-400" style="font-family:'Cormorant Garamond',serif;font-size:0.9rem;">© 2026 HAN Content Creator. All rights reserved.</p>
</footer>

<button class="back-to-top" id="backToTop" aria-label="Back to top">
  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="19" x2="12" y2="5"/><polyline points="5 12 12 5 19 12"/></svg>
</button>

<script>
(function() {
  'use strict';

  window.addEventListener('load', () => { setTimeout(() => document.getElementById('preloader').classList.add('hidden'), 2000); });

  window.toggleMenu = function() {
    const mt = document.getElementById('mobileToggle');
    const nl = document.getElementById('navLinks');
    mt.classList.toggle('active');
    nl.classList.toggle('mobile-open');
    document.body.style.overflow = nl.classList.contains('mobile-open') ? 'hidden' : '';
  };

  function closeMenu() {
    document.getElementById('mobileToggle').classList.remove('active');
    document.getElementById('navLinks').classList.remove('mobile-open');
    document.body.style.overflow = '';
  }

  // Custom cursor desktop only
  if (window.matchMedia('(hover: hover) and (pointer: fine)').matches) {
    const cursor = document.getElementById('cursor');
    const cursorDot = document.getElementById('cursorDot');
    let mx = 0, my = 0, cx = 0, cy = 0, dx = 0, dy = 0;
    document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
    function animCur() {
      cx += (mx - cx) * 0.12; cy += (my - cy) * 0.12;
      dx += (mx - dx) * 0.25; dy += (my - dy) * 0.25;
      cursor.style.left = cx - 10 + 'px'; cursor.style.top = cy - 10 + 'px';
      cursorDot.style.left = dx - 2.5 + 'px'; cursorDot.style.top = dy - 2.5 + 'px';
      requestAnimationFrame(animCur);
    }
    animCur();
    document.querySelectorAll('a, button, .service-simple-card, .package-card, .magnetic-btn, .phone-link').forEach(el => {
      el.addEventListener('mouseenter', () => cursor.classList.add('hover'));
      el.addEventListener('mouseleave', () => cursor.classList.remove('hover'));
    });
  }

  // Particles - reduced on mobile
  const pc = document.getElementById('particles');
  const isMobile = window.innerWidth < 768;
  function mkP() {
    const p = document.createElement('div'); p.className = 'particle';
    p.style.left = Math.random() * 100 + '%';
    const s = Math.random() * 3 + 1.5;
    p.style.width = s + 'px'; p.style.height = s + 'px';
    p.style.animationDuration = Math.random() * 12 + 10 + 's';
    p.style.animationDelay = Math.random() * 6 + 's';
    pc.appendChild(p);
    setTimeout(() => p.remove(), 24000);
  }
  setInterval(mkP, isMobile ? 1500 : 800);
  for (let i = 0; i < (isMobile ? 8 : 20); i++) setTimeout(mkP, i * (isMobile ? 400 : 200));

  // Scroll reveal
  const obs = new IntersectionObserver(entries => {
    entries.forEach(en => { if (en.isIntersecting) en.target.classList.add('active'); });
  }, { threshold: 0.1, rootMargin: '0px 0px -20px 0px' });

  document.querySelectorAll('.reveal, .reveal-scale').forEach(el => obs.observe(el));
  document.querySelectorAll('.stagger-children').forEach(el => obs.observe(el));

  // Scroll events with rAF
  let ticking = false;
  window.addEventListener('scroll', () => {
    if (!ticking) {
      requestAnimationFrame(() => {
        const scrollY = window.scrollY;
        const docH = document.documentElement.scrollHeight - window.innerHeight;
        const progress = docH > 0 ? (scrollY / docH) * 100 : 0;
        document.getElementById('progressBar').style.width = progress + '%';
        document.getElementById('nav').classList.toggle('scrolled', scrollY > 40);
        document.getElementById('backToTop').classList.toggle('visible', scrollY > 300);
        ticking = false;
      });
      ticking = true;
    }
  }, { passive: true });

  // Count up
  document.querySelectorAll('.count-up').forEach(el => {
    const o = new IntersectionObserver(entries => {
      entries.forEach(en => {
        if (en.isIntersecting) {
          const target = parseInt(el.dataset.target);
          let current = 0;
          const inc = target / 50;
          const st = 1500 / 50;
          function step() { current += inc; if (current >= target) { el.textContent = target.toLocaleString(); return; } el.textContent = Math.floor(current).toLocaleString(); setTimeout(step, st); }
          step(); o.unobserve(el);
        }
      });
    }, { threshold: 0.5 });
    o.observe(el);
  });

  // Back to top
  document.getElementById('backToTop').addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

  // Parallax
  window.addEventListener('scroll', () => {
    const s = window.scrollY;
    document.querySelectorAll('.hero-glow').forEach((g, i) => { g.style.transform = `translateY(${s * (i === 0 ? 0.25 : 0.15)}px)`; });
  }, { passive: true });

  // Smooth scroll
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', function(e) {
      e.preventDefault(); closeMenu();
      const t = document.querySelector(this.getAttribute('href'));
      if (t) window.scrollTo({ top: t.getBoundingClientRect().top + window.scrollY - 60, behavior: 'smooth' });
    });
  });

  // Package card glow
  document.querySelectorAll('.package-card').forEach(c => {
    c.addEventListener('mousemove', e => {
      const r = c.getBoundingClientRect();
      c.style.background = `radial-gradient(circle at ${((e.clientX-r.left)/r.width)*100}% ${((e.clientY-r.top)/r.height)*100}%, rgba(201,169,110,0.04), white 60%)`;
    });
    c.addEventListener('mouseleave', () => { c.style.background = 'white'; });
  });

  // Service card tilt desktop
  if (window.matchMedia('(hover: hover) and (pointer: fine)').matches) {
    document.querySelectorAll('.service-simple-card').forEach(card => {
      card.addEventListener('mousemove', e => {
        const rect = card.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        const rx = (y - rect.height / 2) / 20;
        const ry = (rect.width / 2 - x) / 20;
        card.style.transform = `perspective(800px) rotateX(${rx}deg) rotateY(${ry}deg) translateY(-8px)`;
      });
      card.addEventListener('mouseleave', () => { card.style.transform = 'perspective(800px) rotateX(0) rotateY(0) translateY(0)'; });
    });
  }

  // Ripple
  document.querySelectorAll('.magnetic-btn').forEach(b => {
    b.addEventListener('click', function(e) {
      const r = document.createElement('span');
      r.className = 'ripple';
      const rect = this.getBoundingClientRect();
      const sz = Math.max(rect.width, rect.height);
      r.style.cssText = `position:absolute;border-radius:50%;background:rgba(201,169,110,0.3);transform:scale(0);animation:rippleEffect 0.6s linear;pointer-events:none;width:${sz}px;height:${sz}px;left:${e.clientX-rect.left-sz/2}px;top:${e.clientY-rect.top-sz/2}px;`;
      this.style.position = 'relative'; this.style.overflow = 'hidden';
      this.appendChild(r); setTimeout(() => r.remove(), 600);
    });
  });

  // Close mobile menu on resize
  window.addEventListener('resize', () => {
    if (window.innerWidth >= 768) closeMenu();
  });

})();
</script>
</body>
</html>

