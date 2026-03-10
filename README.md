# eezy.realty[remixed-7e67aa15.html](https://github.com/user-attachments/files/25859863/remixed-7e67aa15.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Eezy Realty — Truly Passive Rental Investments</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400;1,600&family=DM+Sans:wght@300;400;500;600&family=Bebas+Neue&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #C9A84C;
    --gold-light: #E8C97A;
    --gold-dim: #8B6F35;
    --dark: #0A0A0F;
    --dark-2: #111118;
    --dark-3: #1A1A24;
    --dark-4: #222230;
    --white: #F5F2ED;
    --white-dim: rgba(245,242,237,0.6);
    --white-faint: rgba(245,242,237,0.15);
  }

  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── GRAIN OVERLAY ── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--dark); }
  ::-webkit-scrollbar-thumb { background: var(--gold-dim); border-radius: 2px; }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 1000;
    padding: 1.5rem 4rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    transition: background 0.4s, backdrop-filter 0.4s, padding 0.4s;
  }
  nav.scrolled {
    background: rgba(10,10,15,0.92);
    backdrop-filter: blur(20px);
    padding: 1rem 4rem;
    border-bottom: 1px solid rgba(201,168,76,0.15);
  }
  .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    letter-spacing: 0.15em;
    color: var(--gold);
  }
  .logo span { color: var(--white); }
  nav a.cta-btn {
    background: transparent;
    border: 1px solid var(--gold);
    color: var(--gold);
    padding: 0.55rem 1.6rem;
    border-radius: 2px;
    text-decoration: none;
    font-size: 0.8rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition: all 0.3s;
  }
  nav a.cta-btn:hover { background: var(--gold); color: var(--dark); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: grid;
    place-items: center;
    position: relative;
    padding: 8rem 4rem 6rem;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 70% 60% at 60% 50%, rgba(201,168,76,0.08) 0%, transparent 70%),
      radial-gradient(ellipse 40% 40% at 20% 80%, rgba(201,168,76,0.05) 0%, transparent 60%),
      linear-gradient(160deg, #0A0A0F 0%, #12121C 50%, #0D0D14 100%);
  }
  .hero-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black, transparent);
  }
  .hero-inner {
    position: relative;
    max-width: 900px;
    text-align: center;
    z-index: 1;
  }
  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: rgba(201,168,76,0.1);
    border: 1px solid rgba(201,168,76,0.3);
    padding: 0.4rem 1.2rem;
    border-radius: 100px;
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 2.5rem;
    animation: fadeUp 0.8s ease both;
  }
  .hero-badge::before { content: '◆'; font-size: 0.5rem; }
  h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 7vw, 6.5rem);
    font-weight: 600;
    line-height: 1.05;
    letter-spacing: -0.02em;
    margin-bottom: 1.5rem;
    animation: fadeUp 0.8s 0.15s ease both;
  }
  h1 em {
    font-style: italic;
    color: var(--gold);
  }
  .hero-sub {
    font-size: clamp(1rem, 2vw, 1.2rem);
    color: var(--white-dim);
    max-width: 640px;
    margin: 0 auto 1.2rem;
    animation: fadeUp 0.8s 0.25s ease both;
  }
  .hero-taglines {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.6rem;
    margin: 2rem auto;
    max-width: 700px;
    animation: fadeUp 0.8s 0.35s ease both;
  }
  .hero-taglines span {
    background: var(--white-faint);
    border: 1px solid rgba(201,168,76,0.2);
    padding: 0.35rem 1rem;
    border-radius: 2px;
    font-size: 0.78rem;
    color: var(--white-dim);
    letter-spacing: 0.05em;
  }
  .hero-ctas {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    animation: fadeUp 0.8s 0.45s ease both;
    margin-top: 2.5rem;
  }
  .btn-primary {
    background: var(--gold);
    color: var(--dark);
    padding: 0.9rem 2.4rem;
    border-radius: 2px;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.88rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: all 0.3s;
    border: none;
    cursor: pointer;
  }
  .btn-primary:hover { background: var(--gold-light); transform: translateY(-2px); }
  .btn-ghost {
    background: transparent;
    color: var(--white);
    padding: 0.9rem 2.4rem;
    border-radius: 2px;
    text-decoration: none;
    font-size: 0.88rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    border: 1px solid rgba(245,242,237,0.25);
    transition: all 0.3s;
  }
  .btn-ghost:hover { border-color: var(--gold); color: var(--gold); }

  .hero-stat-row {
    display: flex;
    gap: 3rem;
    justify-content: center;
    margin-top: 4rem;
    padding-top: 3rem;
    border-top: 1px solid rgba(201,168,76,0.15);
    animation: fadeUp 0.8s 0.55s ease both;
    flex-wrap: wrap;
  }
  .stat { text-align: center; }
  .stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.4rem;
    font-weight: 600;
    color: var(--gold);
    display: block;
    line-height: 1;
  }
  .stat-label {
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--white-dim);
    margin-top: 0.3rem;
  }

  /* ── SECTIONS ── */
  section {
    padding: 7rem 4rem;
    max-width: 1200px;
    margin: 0 auto;
  }
  .section-full {
    max-width: 100%;
    padding: 7rem 0;
  }
  .section-inner { max-width: 1200px; margin: 0 auto; padding: 0 4rem; }

  .section-label {
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 0.8rem;
  }
  .section-label::before {
    content: '';
    display: block;
    width: 30px;
    height: 1px;
    background: var(--gold);
  }
  h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.2rem, 5vw, 3.8rem);
    font-weight: 600;
    line-height: 1.1;
    margin-bottom: 1rem;
  }
  h2 em { font-style: italic; color: var(--gold); }
  .section-desc {
    color: var(--white-dim);
    font-size: 1rem;
    max-width: 560px;
    margin-bottom: 4rem;
  }

  /* ── WHY RENTAL ── */
  .why-bg {
    background: var(--dark-2);
    border-top: 1px solid rgba(201,168,76,0.1);
    border-bottom: 1px solid rgba(201,168,76,0.1);
  }
  .why-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1px;
    background: rgba(201,168,76,0.1);
    border: 1px solid rgba(201,168,76,0.1);
  }
  .why-card {
    background: var(--dark-2);
    padding: 2.5rem;
    transition: background 0.3s;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease, background 0.3s;
  }
  .why-card.visible { opacity: 1; transform: translateY(0); }
  .why-card:hover { background: var(--dark-3); }
  .why-icon {
    font-size: 2rem;
    margin-bottom: 1.2rem;
    display: block;
  }
  .why-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    margin-bottom: 1rem;
    color: var(--white);
  }
  .why-list { list-style: none; }
  .why-list li {
    font-size: 0.88rem;
    color: var(--white-dim);
    padding: 0.35rem 0;
    padding-left: 1.2rem;
    position: relative;
    border-bottom: 1px solid rgba(245,242,237,0.05);
  }
  .why-list li:last-child { border-bottom: none; }
  .why-list li::before {
    content: '—';
    position: absolute;
    left: 0;
    color: var(--gold-dim);
    font-size: 0.7rem;
    top: 0.42rem;
  }

  /* ── PAIN POINTS ── */
  .pain-section { position: relative; overflow: hidden; }
  .pain-section::before {
    content: '';
    position: absolute;
    top: -200px; right: -200px;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(201,168,76,0.05) 0%, transparent 70%);
    pointer-events: none;
  }
  .pain-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
  .pain-list-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  .pain-item {
    background: var(--dark-3);
    border: 1px solid rgba(255,100,100,0.12);
    padding: 1.2rem;
    border-radius: 4px;
    font-size: 0.85rem;
    color: var(--white-dim);
    display: flex;
    align-items: flex-start;
    gap: 0.7rem;
    opacity: 0;
    transform: translateX(-20px);
    transition: opacity 0.5s ease, transform 0.5s ease;
  }
  .pain-item.visible { opacity: 1; transform: translateX(0); }
  .pain-item::before {
    content: '✕';
    color: #E05252;
    font-size: 0.75rem;
    flex-shrink: 0;
    margin-top: 0.1rem;
  }
  .pain-visual {
    background: var(--dark-3);
    border: 1px solid rgba(201,168,76,0.15);
    border-radius: 8px;
    padding: 3rem;
    text-align: center;
  }
  .pain-visual .big-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 5rem;
    font-weight: 600;
    line-height: 1;
    color: rgba(201,168,76,0.2);
    display: block;
  }
  .pain-visual p {
    font-size: 0.9rem;
    color: var(--white-dim);
    margin-top: 1rem;
    font-style: italic;
  }

  /* ── HOW WE HELP ── */
  .how-bg { background: var(--dark-2); border-top: 1px solid rgba(201,168,76,0.1); border-bottom: 1px solid rgba(201,168,76,0.1); }
  .how-steps {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
  }
  .how-card {
    background: var(--dark);
    border: 1px solid rgba(201,168,76,0.15);
    border-radius: 6px;
    padding: 2.5rem 2rem;
    position: relative;
    overflow: hidden;
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }
  .how-card.visible { opacity: 1; transform: translateY(0); }
  .how-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--gold), transparent);
  }
  .how-card:hover { border-color: rgba(201,168,76,0.4); transform: translateY(-4px) !important; }
  .how-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3.5rem;
    color: rgba(201,168,76,0.15);
    line-height: 1;
    margin-bottom: 0.5rem;
  }
  .how-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.35rem;
    font-weight: 600;
    margin-bottom: 1.2rem;
    color: var(--gold-light);
  }
  .how-list { list-style: none; }
  .how-list li {
    font-size: 0.85rem;
    color: var(--white-dim);
    padding: 0.3rem 0;
    padding-left: 1.4rem;
    position: relative;
  }
  .how-list li::before {
    content: '✓';
    position: absolute;
    left: 0;
    color: var(--gold);
    font-size: 0.8rem;
  }

  /* ── FOR WHOM ── */
  .whom-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }
  .whom-card {
    background: var(--dark-3);
    border: 1px solid rgba(201,168,76,0.12);
    border-radius: 6px;
    padding: 2rem 1.5rem;
    text-align: center;
    transition: all 0.3s;
    opacity: 0;
    transform: scale(0.95);
    transition: opacity 0.5s ease, transform 0.5s ease, background 0.3s;
  }
  .whom-card.visible { opacity: 1; transform: scale(1); }
  .whom-card:hover { background: var(--dark-4); border-color: rgba(201,168,76,0.35); transform: scale(1.03) !important; }
  .whom-icon { font-size: 2rem; margin-bottom: 0.8rem; display: block; }
  .whom-label {
    font-size: 0.82rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    color: var(--white-dim);
  }

  /* ── RETURNS ── */
  .returns-section {
    background: linear-gradient(135deg, var(--dark-2) 0%, var(--dark-3) 100%);
    border-top: 1px solid rgba(201,168,76,0.12);
    border-bottom: 1px solid rgba(201,168,76,0.12);
  }
  .returns-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
  }
  .returns-points { list-style: none; }
  .returns-points li {
    display: flex;
    gap: 1rem;
    padding: 1.2rem 0;
    border-bottom: 1px solid rgba(201,168,76,0.1);
    align-items: flex-start;
    opacity: 0;
    transform: translateX(30px);
    transition: opacity 0.5s ease, transform 0.5s ease;
  }
  .returns-points li.visible { opacity: 1; transform: translateX(0); }
  .returns-points li .dot {
    width: 8px; height: 8px;
    background: var(--gold);
    border-radius: 50%;
    flex-shrink: 0;
    margin-top: 0.6rem;
  }
  .returns-points li span {
    font-size: 0.9rem;
    color: var(--white-dim);
  }
  .returns-quote {
    background: var(--dark);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 8px;
    padding: 3rem;
    text-align: center;
    position: relative;
  }
  .returns-quote::before {
    content: '"';
    font-family: 'Cormorant Garamond', serif;
    font-size: 8rem;
    color: rgba(201,168,76,0.1);
    position: absolute;
    top: -1rem;
    left: 1.5rem;
    line-height: 1;
  }
  .returns-quote p {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-style: italic;
    color: var(--white);
    line-height: 1.5;
    position: relative;
    z-index: 1;
  }
  .returns-quote p strong { color: var(--gold); font-style: normal; }

  /* ── WHY US ── */
  .why-us-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }
  .why-us-card {
    background: var(--dark-2);
    border: 1px solid rgba(201,168,76,0.12);
    border-radius: 6px;
    padding: 1.8rem;
    transition: all 0.3s;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease, border-color 0.3s;
  }
  .why-us-card.visible { opacity: 1; transform: translateY(0); }
  .why-us-card:hover { border-color: rgba(201,168,76,0.4); }
  .why-us-icon { font-size: 1.6rem; margin-bottom: 0.8rem; display: block; }
  .why-us-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.15rem;
    font-weight: 600;
    margin-bottom: 0.4rem;
    color: var(--white);
  }
  .why-us-desc { font-size: 0.82rem; color: var(--white-dim); }

  /* ── CLOSING CTA ── */
  .closing {
    position: relative;
    text-align: center;
    overflow: hidden;
    padding: 8rem 4rem;
    background: var(--dark-2);
    border-top: 1px solid rgba(201,168,76,0.15);
  }
  .closing::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 60% 60% at 50% 50%, rgba(201,168,76,0.07) 0%, transparent 70%);
  }
  .closing-inner { position: relative; max-width: 800px; margin: 0 auto; }
  .closing h2 {
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: 1.05;
    margin-bottom: 2rem;
  }
  .closing p { font-size: 1.05rem; color: var(--white-dim); margin-bottom: 3rem; }
  .closing-lines {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.1rem, 2.5vw, 1.6rem);
    font-style: italic;
    color: var(--white-dim);
    margin-bottom: 3rem;
    line-height: 2;
  }
  .closing-lines span { color: var(--gold); }

  /* ── FOOTER ── */
  footer {
    background: var(--dark);
    border-top: 1px solid rgba(201,168,76,0.1);
    padding: 3rem 4rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1.5rem;
  }
  footer .logo { font-size: 1.5rem; }
  footer p {
    font-size: 0.78rem;
    color: var(--white-dim);
    letter-spacing: 0.05em;
  }
  footer a {
    color: var(--gold);
    text-decoration: none;
    font-size: 0.78rem;
    transition: opacity 0.2s;
  }
  footer a:hover { opacity: 0.7; }

  /* ── WHATSAPP FLOAT ── */
  .wa-float {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    z-index: 999;
    display: flex;
    align-items: center;
    gap: 0.8rem;
    background: #25D366;
    color: #fff;
    padding: 0.85rem 1.5rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 600;
    box-shadow: 0 8px 30px rgba(37,211,102,0.4);
    transition: all 0.3s;
    animation: waFloat 3s ease-in-out infinite;
  }
  .wa-float:hover {
    background: #1ebe5b;
    transform: scale(1.05);
    box-shadow: 0 12px 40px rgba(37,211,102,0.5);
  }
  .wa-float svg { width: 22px; height: 22px; fill: white; flex-shrink: 0; }

  /* ── DIVIDER ── */
  .divider {
    width: 100%;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(201,168,76,0.3), transparent);
    margin: 0;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes waFloat {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-6px); }
  }
  .fade-in {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .fade-in.visible { opacity: 1; transform: translateY(0); }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    nav { padding: 1.2rem 1.5rem; }
    nav.scrolled { padding: 0.9rem 1.5rem; }
    section { padding: 5rem 1.5rem; }
    .section-inner { padding: 0 1.5rem; }
    .pain-grid { grid-template-columns: 1fr; }
    .returns-grid { grid-template-columns: 1fr; }
    .pain-list-grid { grid-template-columns: 1fr; }
    .hero { padding: 7rem 1.5rem 4rem; }
    h1 { font-size: 2.8rem; }
    .hero-stat-row { gap: 1.5rem; }
    footer { flex-direction: column; text-align: center; padding: 2rem 1.5rem; }
    .closing { padding: 5rem 1.5rem; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="navbar">
  <div class="logo">EEZY<span> REALTY</span></div>
  <a class="cta-btn" href="https://wa.me/16099540366" target="_blank">Connect Now</a>
</nav>

<!-- HERO -->
<div class="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-inner">
    <div class="hero-badge">Residential Rental Investments</div>
    <h1>Rentals Aren't<br>Automatically <em>Passive.</em><br>We Make Them Truly So.</h1>
    <p class="hero-sub">Build long-term wealth through smart rental investments — earn consistent monthly income without the daily management stress.</p>
    <div class="hero-taglines">
      <span>Hands-Off Management</span>
      <span>Cash Flow First</span>
      <span>Data-Backed Selection</span>
      <span>End-to-End Support</span>
      <span>Predictable Returns</span>
    </div>
    <div class="hero-ctas">
      <a class="btn-primary" href="https://wa.me/16099540366" target="_blank">Start Building Wealth →</a>

    </div>
    <div class="hero-stat-row">
      <div class="stat"><span class="stat-num">100%</span><div class="stat-label">Managed for You</div></div>
      <div class="stat"><span class="stat-num">Day 1</span><div class="stat-label">Rental Income</div></div>
      <div class="stat"><span class="stat-num">Zero</span><div class="stat-label">Management Stress</div></div>
      <div class="stat"><span class="stat-num">∞</span><div class="stat-label">Scalable Portfolio</div></div>
    </div>
  </div>
</div>

<!-- WHY RENTAL REAL ESTATE -->
<div class="why-bg section-full">
  <div class="section-inner">
    <div class="section-label">The Case for Rentals</div>
    <h2>Why Rental Real Estate<br>is the <em>Smart</em> Choice</h2>
    <p class="section-desc">Rentals offer something most investments can't — tangible assets that generate income, appreciate in value, and build generational wealth.</p>
    <div class="why-grid">
      <div class="why-card">
        <span class="why-icon">💰</span>
        <div class="why-title">Consistent Monthly Income</div>
        <ul class="why-list">
          <li>Stable rental income creates predictable cash flow</li>
          <li>Tenants pay down your mortgage while you build equity</li>
          <li>Rental demand remains strong in growing cities</li>
          <li>Income continues even as property value appreciates</li>
        </ul>
      </div>
      <div class="why-card">
        <span class="why-icon">📈</span>
        <div class="why-title">Long-Term Wealth Creation</div>
        <ul class="why-list">
          <li>Property appreciates over time</li>
          <li>Compounding growth through reinvested rental income</li>
          <li>Strong hedge against inflation</li>
          <li>Outperforms many traditional assets long-term</li>
        </ul>
      </div>
      <div class="why-card">
        <span class="why-icon">🏦</span>
        <div class="why-title">Leverage Advantage</div>
        <ul class="why-list">
          <li>Use bank financing to control a high-value asset</li>
          <li>Earn returns on full property value, not just your capital</li>
          <li>Amplified ROI compared to most other investments</li>
        </ul>
      </div>
      <div class="why-card">
        <span class="why-icon">🛡</span>
        <div class="why-title">Tax Benefits</div>
        <ul class="why-list">
          <li>Depreciation advantages</li>
          <li>Interest deductions</li>
          <li>Rental expense deductions</li>
          <li>Capital gains planning strategies</li>
        </ul>
      </div>
      <div class="why-card">
        <span class="why-icon">🏠</span>
        <div class="why-title">Generational Wealth</div>
        <ul class="why-list">
          <li>Tangible asset ownership</li>
          <li>Transferable wealth for your family</li>
          <li>Legacy asset that grows over decades</li>
        </ul>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- PAIN POINTS -->
<section class="pain-section">
  <div class="section-label">The Problem</div>
  <h2>Why Most Rentals Are<br><em>Not</em> Truly Passive</h2>
  <div class="pain-grid">
    <div class="pain-list-grid">
      <div class="pain-item">Tenant management stress</div>
      <div class="pain-item">Vacancy issues</div>
      <div class="pain-item">Repair coordination</div>
      <div class="pain-item">Delayed rent collections</div>
      <div class="pain-item">Poor property selection</div>
      <div class="pain-item">Cash flow miscalculations</div>
      <div class="pain-item">Time-consuming paperwork</div>
      <div class="pain-item">Emotional decision-making</div>
    </div>
    <div class="pain-visual">
      <span class="big-text">8 Ways</span>
      <p>"Most landlords spend 10–20 hours per month managing what should be passive income."</p>
      <br>
      <a href="https://wa.me/16099540366" target="_blank" class="btn-primary" style="font-size:0.78rem; padding:0.7rem 1.6rem;">We solve all of this →</a>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- HOW WE HELP -->
<div class="how-bg section-full" id="how-we-help">
  <div class="section-inner">
    <div class="section-label fade-in">Our Process</div>
    <h2 class="fade-in">How We Make Real Estate<br><em>Truly Passive</em></h2>
    <p class="section-desc fade-in">From property selection to tenant management — we handle every step so you don't have to.</p>
    <div class="how-steps">
      <div class="how-card">
        <div class="how-num">01</div>
        <div class="how-title">Strategic Property Selection</div>
        <ul class="how-list">
          <li>Cash-flow focused properties</li>
          <li>High rental demand locations</li>
          <li>Appreciation potential analysis</li>
          <li>Rental yield projections</li>
        </ul>
      </div>
      <div class="how-card">
        <div class="how-num">02</div>
        <div class="how-title">End-to-End Setup</div>
        <ul class="how-list">
          <li>Property sourcing</li>
          <li>Negotiation & closing support</li>
          <li>Legal & documentation guidance</li>
          <li>Renovation & readiness setup</li>
        </ul>
      </div>
      <div class="how-card">
        <div class="how-num">03</div>
        <div class="how-title">Complete Rental Management</div>
        <ul class="how-list">
          <li>Tenant screening & onboarding</li>
          <li>Lease agreements</li>
          <li>Rent collection</li>
          <li>Maintenance coordination</li>
          <li>Vacancy management</li>
          <li>Periodic property inspections</li>
        </ul>
      </div>
      <div class="how-card">
        <div class="how-num">04</div>
        <div class="how-title">Cash Flow Optimization</div>
        <ul class="how-list">
          <li>Rent benchmarking</li>
          <li>Expense management</li>
          <li>ROI tracking</li>
          <li>Yield enhancement strategies</li>
        </ul>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- RETURNS -->
<div class="returns-section section-full">
  <div class="section-inner">
    <div class="section-label fade-in">Expected Outcomes</div>
    <h2 class="fade-in">Returns &amp; Growth <em>Outlook</em></h2>
    <div class="returns-grid">
      <ul class="returns-points">
        <li><div class="dot"></div><span>Monthly rental income from Day 1 (post-leasing)</span></li>
        <li><div class="dot"></div><span>Annual rental yield depending on location &amp; property type</span></li>
        <li><div class="dot"></div><span>Property appreciation over 5–10 year horizon</span></li>
        <li><div class="dot"></div><span>Increasing rent potential as market grows over time</span></li>
        <li><div class="dot"></div><span>Compounded returns when scaling your portfolio</span></li>
        <li><div class="dot"></div><span>Transparent reporting on all income and expenses</span></li>
      </ul>
      <div class="returns-quote fade-in">
        <p>Consistent income +<br>Long-term appreciation =<br><strong>Strong wealth creation over time.</strong></p>
        <br>
        <p style="font-size:0.8rem; font-style:normal; color:var(--white-dim); font-family:'DM Sans',sans-serif;">*Returns vary by location, property type, and market conditions. We do not guarantee specific returns — we focus on building the best possible outcome for each client.</p>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- WHO IS THIS FOR -->
<section>
  <div class="section-label fade-in">Ideal Investors</div>
  <h2 class="fade-in">Who This Is <em>For</em></h2>
  <p class="section-desc fade-in">Whether you're just starting or looking to diversify, Eezy Realty is built for people who want income — not a second job.</p>
  <div class="whom-grid">
    <div class="whom-card"><span class="whom-icon">💼</span><div class="whom-label">Working Professionals</div></div>
    <div class="whom-card"><span class="whom-icon">🌍</span><div class="whom-label">NRI Investors</div></div>
    <div class="whom-card"><span class="whom-icon">🏢</span><div class="whom-label">Business Owners</div></div>
    <div class="whom-card"><span class="whom-icon">🌱</span><div class="whom-label">First-Time Investors</div></div>
    <div class="whom-card"><span class="whom-icon">💸</span><div class="whom-label">Passive Income Seekers</div></div>
    <div class="whom-card"><span class="whom-icon">📊</span><div class="whom-label">Portfolio Diversifiers</div></div>
  </div>
</section>

<div class="divider"></div>

<!-- WHY CHOOSE US -->
<div class="how-bg section-full">
  <div class="section-inner">
    <div class="section-label fade-in">The Eezy Difference</div>
    <h2 class="fade-in">Why Choose <em>Eezy Realty</em></h2>
    <p class="section-desc fade-in">We're not property brokers. We're rental wealth architects focused on one thing — making your investment truly work for you.</p>
    <div class="why-us-grid">
      <div class="why-us-card"><span class="why-us-icon">🤲</span><div class="why-us-title">Truly Hands-Off</div><div class="why-us-desc">You invest, we handle everything else from day one.</div></div>
      <div class="why-us-card"><span class="why-us-icon">📋</span><div class="why-us-title">Transparent Reporting</div><div class="why-us-desc">Clear, regular updates on income, expenses, and performance.</div></div>
      <div class="why-us-card"><span class="why-us-icon">💡</span><div class="why-us-title">Cash Flow First</div><div class="why-us-desc">Every decision is driven by income potential, not speculation.</div></div>
      <div class="why-us-card"><span class="why-us-icon">👥</span><div class="why-us-title">Professional Team</div><div class="why-us-desc">Experienced professionals managing your asset like their own.</div></div>
      <div class="why-us-card"><span class="why-us-icon">📊</span><div class="why-us-title">Data-Backed Selection</div><div class="why-us-desc">We analyze markets, yields, and demand — not guesswork.</div></div>
      <div class="why-us-card"><span class="why-us-icon">🎯</span><div class="why-us-title">Rental Wealth Focus</div><div class="why-us-desc">We're focused on building rental wealth — not quick flips.</div></div>
      <div class="why-us-card"><span class="why-us-icon">🔄</span><div class="why-us-title">End-to-End Support</div><div class="why-us-desc">From search to management — one partner for everything.</div></div>
    </div>
  </div>
</div>

<!-- CLOSING CTA -->
<div class="closing">
  <div class="closing-inner">
    <div class="section-label fade-in" style="justify-content:center;">Take The Next Step</div>
    <h2 class="fade-in">Stop Trading Time<br>for <em>Money.</em></h2>
    <div class="closing-lines fade-in">
      Let your rental investments work for you.<br>
      <span>Build wealth while we manage everything.</span><br>
      Make rental income truly passive.
    </div>
    <div class="fade-in" style="display:flex;gap:1rem;justify-content:center;flex-wrap:wrap;">
      <a class="btn-primary" href="https://wa.me/16099540366" target="_blank">Let's Connect on WhatsApp →</a>
      <a class="btn-ghost" href="https://wa.me/16099540366" target="_blank">Get a Free Consultation</a>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="logo">EEZY<span> REALTY</span></div>
  <p>Residential Rental Investments — Made Easy, Seamless & Fully Managed.</p>
  <a href="https://wa.me/16099540366" target="_blank">WhatsApp Us ↗</a>
</footer>

<!-- WHATSAPP FLOATING BUTTON -->
<a class="wa-float" href="https://wa.me/16099540366" target="_blank">
  <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </svg>
  Let's Connect
</a>

<script>
  // Navbar scroll effect
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 60);
  });

  // Intersection Observer for animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => {
          entry.target.classList.add('visible');
        }, entry.target.dataset.delay || 0);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  // Observe all animatable elements
  document.querySelectorAll('.why-card, .how-card, .pain-item, .whom-card, .why-us-card, .returns-points li, .fade-in').forEach((el, i) => {
    el.dataset.delay = (i % 5) * 80;
    observer.observe(el);
  });
</script>
</body>
</html>
