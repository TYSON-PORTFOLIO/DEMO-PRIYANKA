<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Priyanka Girls and Boys Hostel — Boring Road, Patna</title>
  <meta name="description" content="Priyanka Girls and Boys Hostel at Pani Tanki, N. College, Boring Road, Anandpuri, Patna. Rated 4.6★ on Google. Clean, quiet and safe student accommodation." />

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet" />

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

  <style>
    /* ============================================================
       DESIGN SYSTEM
       ============================================================ */
    :root {
      /* Color */
      --navy-900: #0A1A33;
      --navy-800: #0F2547;
      --navy-700: #16305C;
      --navy-600: #1E3A6B;
      --gold-500: #C9A227;
      --gold-400: #DDB944;
      --gold-300: #E8CE72;
      --gold-soft: rgba(201, 162, 39, 0.12);

      --bg: #F8FAFD;
      --bg-cream: #FAF7F0;
      --card: #FFFFFF;
      --ink: #0F1B2D;
      --muted: #5A6678;
      --muted-2: #8593A6;
      --line: #E4EAF2;
      --line-2: #EEF2F8;

      /* Typography */
      --font-head: 'Playfair Display', Georgia, 'Times New Roman', serif;
      --font-body: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;

      /* Layout */
      --container: 1180px;
      --radius-lg: 18px;
      --radius: 12px;
      --radius-sm: 8px;

      /* Shadows */
      --shadow-xs: 0 1px 2px rgba(10,26,51,0.04);
      --shadow-sm: 0 2px 10px rgba(10,26,51,0.06);
      --shadow-md: 0 10px 30px rgba(10,26,51,0.09);
      --shadow-lg: 0 24px 60px rgba(10,26,51,0.14);
      --shadow-gold: 0 10px 30px rgba(201,162,39,0.30);

      /* Motion */
      --ease: cubic-bezier(0.4, 0, 0.2, 1);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }

    body {
      font-family: var(--font-body);
      color: var(--ink);
      background: var(--bg);
      line-height: 1.65;
      font-size: 16px;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overflow-x: hidden;
    }

    img { max-width: 100%; display: block; }
    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }
    button { font-family: inherit; cursor: pointer; }

    .container {
      width: 100%;
      max-width: var(--container);
      margin: 0 auto;
      padding: 0 24px;
    }

    .section { padding: 104px 0; }
    .section--cream { background: var(--bg-cream); }
    .section--dark { background: var(--navy-900); color: #fff; }

    /* --- Section label (01 — About) --- */
    .kicker {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--gold-500);
      margin-bottom: 18px;
    }
    .kicker__num {
      font-family: var(--font-head);
      font-size: 0.85rem;
      letter-spacing: 0.06em;
      color: var(--navy-900);
      background: var(--gold-soft);
      padding: 4px 10px;
      border-radius: 6px;
    }
    .section--dark .kicker__num { color: var(--gold-300); background: rgba(255,255,255,0.06); }

    h1, h2, h3, h4 { font-family: var(--font-head); line-height: 1.15; letter-spacing: -0.01em; }

    h2 {
      font-size: clamp(1.9rem, 3.6vw, 2.75rem);
      font-weight: 700;
      color: var(--navy-900);
      margin-bottom: 18px;
    }
    .section--dark h2 { color: #fff; }

    .lead {
      color: var(--muted);
      font-size: 1.02rem;
      max-width: 620px;
      line-height: 1.7;
    }
    .section--dark .lead { color: rgba(255,255,255,0.72); }

    .section-head {
      max-width: 680px;
      margin-bottom: 56px;
    }
    .section-head--center { margin-left: auto; margin-right: auto; text-align: center; }
    .section-head--center .lead { margin: 0 auto; }

    /* --- Buttons --- */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 14px 26px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.92rem;
      letter-spacing: 0.01em;
      transition: all 0.3s var(--ease);
      border: 1.5px solid transparent;
      white-space: nowrap;
      cursor: pointer;
    }
    .btn i { font-size: 0.88em; }

    .btn--gold {
      background: var(--gold-500);
      color: var(--navy-900);
      box-shadow: var(--shadow-gold);
    }
    .btn--gold:hover {
      background: var(--gold-400);
      transform: translateY(-2px);
      box-shadow: 0 14px 34px rgba(201,162,39,0.42);
    }

    .btn--navy {
      background: var(--navy-900);
      color: #fff;
    }
    .btn--navy:hover {
      background: var(--navy-700);
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .btn--ghost {
      background: transparent;
      color: #fff;
      border-color: rgba(255,255,255,0.35);
    }
    .btn--ghost:hover {
      border-color: #fff;
      background: rgba(255,255,255,0.10);
      transform: translateY(-2px);
    }

    .btn--outline {
      background: transparent;
      color: var(--navy-900);
      border-color: var(--line);
    }
    .btn--outline:hover {
      border-color: var(--navy-900);
      background: var(--navy-900);
      color: #fff;
    }

    .btn--sm { padding: 10px 20px; font-size: 0.85rem; }
    .btn--block { width: 100%; }

    /* ============================================================
       UTILITY BAR + HEADER
       ============================================================ */
    .topbar {
      background: var(--navy-900);
      color: rgba(255,255,255,0.72);
      font-size: 0.78rem;
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 1001;
      height: 40px;
      display: flex;
      align-items: center;
      transition: transform 0.4s var(--ease);
    }
    .topbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      width: 100%;
    }
    .topbar-group { display: flex; align-items: center; gap: 22px; }
    .topbar-item { display: inline-flex; align-items: center; gap: 8px; white-space: nowrap; }
    .topbar-item i { color: var(--gold-400); font-size: 0.82em; }
    .topbar-item a { transition: color 0.2s; }
    .topbar-item a:hover { color: var(--gold-300); }
    .topbar-rating { display: inline-flex; align-items: center; gap: 6px; color: var(--gold-300); font-weight: 600; }
    .topbar-rating .stars { letter-spacing: 1px; }

    .site-header {
      position: fixed;
      top: 40px; left: 0; right: 0;
      z-index: 1000;
      padding: 20px 0;
      transition: background 0.35s var(--ease), padding 0.35s var(--ease),
                  box-shadow 0.35s var(--ease), top 0.4s var(--ease);
    }
    .site-header.scrolled {
      background: rgba(10, 26, 51, 0.94);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      padding: 12px 0;
      box-shadow: 0 8px 30px rgba(0,0,0,0.20);
      top: 0;
    }
    .site-header.scrolled + .topbar { transform: translateY(-100%); }
    body.scrolled .topbar { transform: translateY(-100%); }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      color: #fff;
      line-height: 1.15;
      flex-shrink: 0;
    }
    .brand-mark {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--gold-400), var(--gold-500));
      color: var(--navy-900);
      display: grid;
      place-items: center;
      font-family: var(--font-head);
      font-weight: 800;
      font-size: 1.25rem;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.25), 0 4px 14px rgba(0,0,0,0.2);
      flex-shrink: 0;
    }
    .brand-text { display: flex; flex-direction: column; }
    .brand-name {
      font-weight: 700;
      font-size: 0.98rem;
      letter-spacing: 0.01em;
    }
    .brand-tag {
      font-size: 0.66rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--gold-400);
      margin-top: 2px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 32px;
    }
    .nav-links a {
      color: rgba(255,255,255,0.82);
      font-size: 0.9rem;
      font-weight: 500;
      transition: color 0.25s;
      position: relative;
      padding: 4px 0;
    }
    .nav-links a::after {
      content: '';
      position: absolute;
      left: 0; bottom: -4px;
      width: 0; height: 2px;
      background: var(--gold-400);
      transition: width 0.3s var(--ease);
    }
    .nav-links a:hover,
    .nav-links a.active { color: #fff; }
    .nav-links a:hover::after,
    .nav-links a.active::after { width: 100%; }

    .nav-actions { display: flex; align-items: center; gap: 10px; }

    .menu-toggle {
      display: none;
      background: none;
      border: none;
      color: #fff;
      font-size: 1.4rem;
      padding: 8px;
      border-radius: 8px;
      transition: background 0.2s;
    }
    .menu-toggle:hover { background: rgba(255,255,255,0.1); }

    /* ============================================================
       HERO
       ============================================================ */
    .hero {
      position: relative;
      padding: 176px 0 110px;
      background:
        linear-gradient(120deg, rgba(10,26,51,0.96) 0%, rgba(15,37,71,0.88) 50%, rgba(10,26,51,0.70) 100%),
        url('https://images.unsplash.com/photo-1555854877-bab0e564b8d5?auto=format&fit=crop&w=2000&q=80') center/cover no-repeat;
      color: #fff;
      overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background-image:
        radial-gradient(circle at 85% 15%, rgba(201,162,39,0.15) 0%, transparent 45%),
        radial-gradient(circle at 10% 90%, rgba(201,162,39,0.08) 0%, transparent 40%);
      pointer-events: none;
    }
    .hero::after {
      content: '';
      position: absolute;
      inset: 0;
      background-image: radial-gradient(rgba(255,255,255,0.05) 1px, transparent 1px);
      background-size: 28px 28px;
      pointer-events: none;
      mask-image: linear-gradient(to bottom, black 30%, transparent 90%);
      -webkit-mask-image: linear-gradient(to bottom, black 30%, transparent 90%);
    }

    .hero-grid {
      position: relative;
      z-index: 2;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 64px;
      align-items: center;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.16);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      padding: 8px 16px 8px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 500;
      margin-bottom: 28px;
    }
    .hero-badge .dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 0 3px rgba(34,197,94,0.25);
    }

    .hero h1 {
      font-size: clamp(2.4rem, 4.8vw, 3.9rem);
      font-weight: 700;
      line-height: 1.08;
      margin-bottom: 22px;
      letter-spacing: -0.02em;
    }
    .hero h1 em {
      font-style: normal;
      color: var(--gold-300);
      position: relative;
      white-space: nowrap;
    }
    .hero h1 em::after {
      content: '';
      position: absolute;
      left: 0; right: 0; bottom: 6px;
      height: 10px;
      background: rgba(201,162,39,0.20);
      border-radius: 4px;
      z-index: -1;
    }

    .hero-desc {
      font-size: 1.06rem;
      color: rgba(255,255,255,0.80);
      max-width: 560px;
      margin-bottom: 36px;
      line-height: 1.7;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 40px;
    }

    .hero-trust {
      display: flex;
      flex-wrap: wrap;
      gap: 28px;
      padding-top: 28px;
      border-top: 1px solid rgba(255,255,255,0.12);
    }
    .trust-item { display: flex; align-items: center; gap: 12px; }
    .trust-icon {
      width: 38px; height: 38px;
      border-radius: 10px;
      background: rgba(201,162,39,0.15);
      color: var(--gold-300);
      display: grid; place-items: center;
      font-size: 0.95rem;
      flex-shrink: 0;
    }
    .trust-label {
      font-size: 0.72rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.55);
      font-weight: 500;
    }
    .trust-value {
      font-size: 0.92rem;
      font-weight: 600;
      color: #fff;
      margin-top: 1px;
    }

    /* Hero info card */
    .hero-card {
      background: rgba(255,255,255,0.97);
      border-radius: var(--radius-lg);
      padding: 30px;
      box-shadow: 0 30px 80px rgba(0,0,0,0.35);
      color: var(--ink);
      position: relative;
      backdrop-filter: blur(20px);
    }
    .hero-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 4px;
      background: linear-gradient(90deg, var(--gold-500), var(--gold-300));
      border-radius: var(--radius-lg) var(--radius-lg) 0 0;
    }

    .hero-card-head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 22px;
      padding-bottom: 22px;
      border-bottom: 1px solid var(--line);
    }
    .hero-card-title {
      font-family: var(--font-head);
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--navy-900);
      line-height: 1.3;
    }
    .hero-card-sub {
      font-size: 0.78rem;
      color: var(--muted-2);
      margin-top: 3px;
    }
    .hero-rating-badge {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      flex-shrink: 0;
    }
    .hero-rating-score {
      font-family: var(--font-head);
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--navy-900);
      line-height: 1;
    }
    .hero-rating-stars {
      color: var(--gold-500);
      font-size: 0.7rem;
      letter-spacing: 1px;
      margin-top: 4px;
    }

    .hero-card-row {
      display: flex;
      gap: 12px;
      padding: 12px 0;
      border-bottom: 1px solid var(--line-2);
      font-size: 0.88rem;
    }
    .hero-card-row:last-of-type { border-bottom: none; }
    .hero-card-row i {
      color: var(--gold-500);
      width: 18px;
      text-align: center;
      margin-top: 3px;
      font-size: 0.9rem;
      flex-shrink: 0;
    }
    .hero-card-row .label {
      font-size: 0.70rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted-2);
      font-weight: 600;
      margin-bottom: 2px;
    }
    .hero-card-row .value {
      color: var(--ink);
      font-weight: 500;
      line-height: 1.5;
    }
    .hero-card-row .value a { color: var(--navy-700); transition: color 0.2s; }
    .hero-card-row .value a:hover { color: var(--gold-500); }

    .hero-card .btn { margin-top: 18px; }

    /* ============================================================
       STATS STRIP
       ============================================================ */
    .stats {
      background: var(--card);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-lg);
      margin-top: -56px;
      position: relative;
      z-index: 5;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      overflow: hidden;
      border: 1px solid var(--line);
    }
    .stat {
      padding: 30px 26px;
      text-align: center;
      border-right: 1px solid var(--line);
      position: relative;
      transition: background 0.3s;
    }
    .stat:last-child { border-right: none; }
    .stat:hover { background: var(--bg); }

    .stat-num {
      font-family: var(--font-head);
      font-size: 2.2rem;
      font-weight: 800;
      color: var(--navy-900);
      line-height: 1;
      margin-bottom: 6px;
      letter-spacing: -0.02em;
    }
    .stat-num .star { color: var(--gold-500); font-size: 0.75em; vertical-align: top; }
    .stat-label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.10em;
      color: var(--muted);
      font-weight: 600;
    }

    /* ============================================================
       ABOUT
       ============================================================ */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 72px;
      align-items: center;
    }

    .about-visual {
      position: relative;
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-lg);
      aspect-ratio: 4/4.2;
    }
    .about-visual img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.8s var(--ease);
    }
    .about-visual:hover img { transform: scale(1.04); }

    .about-visual::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, transparent 55%, rgba(10,26,51,0.85) 100%);
      z-index: 1;
    }
    .about-visual-caption {
      position: absolute;
      left: 24px; right: 24px; bottom: 22px;
      z-index: 2;
      color: #fff;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 0.82rem;
      font-weight: 500;
    }
    .about-visual-caption i {
      width: 34px; height: 34px;
      border-radius: 9px;
      background: rgba(201,162,39,0.9);
      color: var(--navy-900);
      display: grid; place-items: center;
      font-size: 0.85rem;
      flex-shrink: 0;
    }

    .about-points {
      display: grid;
      gap: 22px;
      margin-top: 32px;
    }
    .about-point {
      display: flex;
      gap: 16px;
      align-items: flex-start;
      padding: 18px;
      border-radius: var(--radius);
      background: var(--card);
      border: 1px solid var(--line);
      transition: all 0.3s var(--ease);
    }
    .about-point:hover {
      border-color: var(--gold-400);
      box-shadow: var(--shadow-sm);
      transform: translateX(4px);
    }
    .about-point-icon {
      width: 42px; height: 42px;
      border-radius: 10px;
      background: var(--gold-soft);
      color: var(--gold-500);
      display: grid; place-items: center;
      font-size: 1rem;
      flex-shrink: 0;
    }
    .about-point strong {
      display: block;
      color: var(--navy-900);
      font-size: 0.96rem;
      font-weight: 600;
      margin-bottom: 3px;
    }
    .about-point span {
      color: var(--muted);
      font-size: 0.88rem;
      line-height: 1.6;
    }

    /* ============================================================
       FACILITIES
       ============================================================ */
    .facility-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }
    .facility-card {
      background: var(--card);
      border-radius: var(--radius-lg);
      padding: 32px 28px;
      border: 1px solid var(--line);
      position: relative;
      overflow: hidden;
      transition: all 0.4s var(--ease);
    }
    .facility-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--gold-500), var(--gold-300));
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.5s var(--ease);
    }
    .facility-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-lg);
      border-color: transparent;
    }
    .facility-card:hover::before { transform: scaleX(1); }

    .facility-num {
      position: absolute;
      top: 22px; right: 26px;
      font-family: var(--font-head);
      font-size: 2.6rem;
      font-weight: 800;
      color: var(--line-2);
      line-height: 1;
      letter-spacing: -0.02em;
      transition: color 0.3s;
    }
    .facility-card:hover .facility-num { color: var(--gold-soft); }

    .facility-icon {
      width: 52px; height: 52px;
      border-radius: 14px;
      background: var(--navy-900);
      color: var(--gold-300);
      display: grid; place-items: center;
      font-size: 1.2rem;
      margin-bottom: 22px;
      transition: all 0.35s var(--ease);
    }
    .facility-card:hover .facility-icon {
      background: var(--gold-500);
      color: var(--navy-900);
      transform: rotate(-6deg) scale(1.05);
    }

    .facility-card h3 {
      font-size: 1.18rem;
      color: var(--navy-900);
      margin-bottom: 10px;
    }
    .facility-card p {
      font-size: 0.9rem;
      color: var(--muted);
      line-height: 1.65;
    }

    .facility-note {
      margin-top: 40px;
      padding: 16px 22px;
      background: var(--bg-cream);
      border-left: 3px solid var(--gold-500);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      color: var(--muted);
      display: flex;
      align-items: flex-start;
      gap: 12px;
    }
    .facility-note i { color: var(--gold-500); margin-top: 3px; flex-shrink: 0; }

    /* ============================================================
       LOCATION
       ============================================================ */
    .location-grid {
      display: grid;
      grid-template-columns: 0.85fr 1.15fr;
      gap: 40px;
      align-items: start;
    }

    .address-card {
      background: var(--card);
      border-radius: var(--radius-lg);
      padding: 36px;
      box-shadow: var(--shadow-md);
      border: 1px solid var(--line);
    }

    .address-card h3 {
      font-size: 1.3rem;
      color: var(--navy-900);
      margin-bottom: 24px;
      padding-bottom: 18px;
      border-bottom: 1px solid var(--line);
    }

    .info-block {
      display: flex;
      gap: 14px;
      margin-bottom: 22px;
    }
    .info-block:last-of-type { margin-bottom: 0; }
    .info-block-icon {
      width: 38px; height: 38px;
      border-radius: 10px;
      background: var(--gold-soft);
      color: var(--gold-500);
      display: grid; place-items: center;
      font-size: 0.95rem;
      flex-shrink: 0;
    }
    .info-block-label {
      font-size: 0.70rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--muted-2);
      font-weight: 700;
      margin-bottom: 4px;
    }
    .info-block-value {
      font-size: 0.94rem;
      color: var(--ink);
      font-weight: 500;
      line-height: 1.55;
    }
    .info-block-value strong {
      display: block;
      color: var(--navy-900);
      font-size: 1rem;
      margin-bottom: 2px;
    }

    .hours-table {
      display: grid;
      gap: 10px;
      margin-top: 10px;
      padding-top: 14px;
      border-top: 1px dashed var(--line);
    }
    .hours-row {
      display: flex;
      justify-content: space-between;
      font-size: 0.88rem;
      color: var(--muted);
    }
    .hours-row span:last-child {
      color: var(--navy-900);
      font-weight: 600;
    }

    .map-wrap {
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-lg);
      border: 1px solid var(--line);
      background: var(--card);
      position: relative;
    }
    .map-wrap iframe {
      width: 100%;
      height: 480px;
      border: 0;
      display: block;
      filter: saturate(0.95);
    }
    .map-badge {
      position: absolute;
      top: 16px; left: 16px;
      background: #fff;
      border-radius: 10px;
      padding: 8px 14px;
      box-shadow: var(--shadow-md);
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--navy-900);
    }
    .map-badge i { color: var(--gold-500); }

    /* ============================================================
       REVIEWS
       ============================================================ */
    .reviews-header {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 40px;
      align-items: end;
      margin-bottom: 52px;
    }

    .rating-summary {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: var(--radius);
      padding: 22px 28px;
      display: flex;
      align-items: center;
      gap: 22px;
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
    }
    .rating-score {
      font-family: var(--font-head);
      font-size: 3rem;
      font-weight: 800;
      color: var(--gold-300);
      line-height: 1;
      letter-spacing: -0.02em;
    }
    .rating-stars {
      color: var(--gold-300);
      font-size: 1rem;
      letter-spacing: 3px;
      margin-bottom: 4px;
    }
    .rating-meta {
      font-size: 0.82rem;
      color: rgba(255,255,255,0.65);
    }
    .rating-meta strong { color: #fff; }

    .review-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }
    .review-card {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.10);
      border-radius: var(--radius-lg);
      padding: 30px 26px;
      position: relative;
      transition: all 0.35s var(--ease);
    }
    .review-card:hover {
      transform: translateY(-5px);
      background: rgba(255,255,255,0.09);
      border-color: rgba(201,162,39,0.35);
    }
    .review-quote-mark {
      position: absolute;
      top: 18px; right: 22px;
      font-family: var(--font-head);
      font-size: 3.5rem;
      color: rgba(201,162,39,0.18);
      line-height: 1;
      font-weight: 800;
      pointer-events: none;
    }
    .review-stars {
      color: var(--gold-300);
      font-size: 0.82rem;
      letter-spacing: 2px;
      margin-bottom: 16px;
    }
    .review-card p {
      font-size: 0.94rem;
      color: rgba(255,255,255,0.86);
      line-height: 1.75;
      margin-bottom: 22px;
      position: relative;
      z-index: 1;
    }
    .review-author {
      display: flex;
      align-items: center;
      gap: 12px;
      padding-top: 18px;
      border-top: 1px solid rgba(255,255,255,0.10);
    }
    .review-avatar {
      width: 36px; height: 36px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold-400), var(--gold-500));
      color: var(--navy-900);
      display: grid; place-items: center;
      font-weight: 700;
      font-size: 0.85rem;
      flex-shrink: 0;
    }
    .review-author-name {
      font-size: 0.82rem;
      font-weight: 600;
      color: #fff;
    }
    .review-author-meta {
      font-size: 0.72rem;
      color: rgba(255,255,255,0.55);
    }

    /* ============================================================
       FAQ
       ============================================================ */
    .faq-grid {
      display: grid;
      grid-template-columns: 1fr 1.4fr;
      gap: 64px;
      align-items: start;
    }
    .faq-intro h2 { margin-bottom: 16px; }

    .faq-list { display: grid; gap: 14px; }

    .faq-item {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      overflow: hidden;
      transition: all 0.3s var(--ease);
    }
    .faq-item.open {
      border-color: var(--gold-400);
      box-shadow: var(--shadow-sm);
    }

    .faq-question {
      width: 100%;
      background: none;
      border: none;
      padding: 22px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      text-align: left;
      font-family: var(--font-body);
      font-size: 0.98rem;
      font-weight: 600;
      color: var(--navy-900);
      cursor: pointer;
      transition: color 0.2s;
    }
    .faq-question:hover { color: var(--gold-500); }

    .faq-icon {
      width: 30px; height: 30px;
      border-radius: 8px;
      background: var(--bg);
      display: grid; place-items: center;
      font-size: 0.75rem;
      color: var(--navy-900);
      flex-shrink: 0;
      transition: all 0.3s var(--ease);
    }
    .faq-item.open .faq-icon {
      background: var(--gold-500);
      color: var(--navy-900);
      transform: rotate(180deg);
    }

    .faq-answer {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s var(--ease);
    }
    .faq-answer-inner {
      padding: 0 24px 22px;
      font-size: 0.92rem;
      color: var(--muted);
      line-height: 1.75;
    }
    .faq-answer-inner a {
      color: var(--navy-700);
      font-weight: 500;
      border-bottom: 1px dashed var(--gold-400);
    }
    .faq-answer-inner a:hover { color: var(--gold-500); }

    /* ============================================================
       CTA
       ============================================================ */
    .cta {
      background:
        linear-gradient(120deg, rgba(10,26,51,0.95) 0%, rgba(22,48,92,0.92) 100%),
        url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
      border-radius: var(--radius-lg);
      padding: 64px 56px;
      display: grid;
      grid-template-columns: 1.3fr 1fr;
      gap: 40px;
      align-items: center;
      color: #fff;
      box-shadow: var(--shadow-lg);
      position: relative;
      overflow: hidden;
    }
    .cta::before {
      content: '';
      position: absolute;
      top: -50px; right: -50px;
      width: 220px; height: 220px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(201,162,39,0.25) 0%, transparent 70%);
      pointer-events: none;
    }
    .cta h2 {
      color: #fff;
      font-size: clamp(1.7rem, 3vw, 2.3rem);
      margin-bottom: 12px;
      position: relative;
    }
    .cta p {
      color: rgba(255,255,255,0.78);
      font-size: 0.98rem;
      line-height: 1.65;
      max-width: 480px;
      position: relative;
    }
    .cta-actions {
      display: flex;
      flex-direction: column;
      gap: 12px;
      position: relative;
    }
    .cta-actions .btn { width: 100%; justify-content: center; }

    /* ============================================================
       FOOTER
       ============================================================ */
    .site-footer {
      background: var(--navy-900);
      color: rgba(255,255,255,0.65);
      padding: 72px 0 28px;
      font-size: 0.9rem;
      margin-top: 104px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr;
      gap: 56px;
      padding-bottom: 48px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
    }

    .footer-brand {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      color: #fff;
    }
    .footer-brand .brand-mark { width: 40px; height: 40px; font-size: 1.05rem; }
    .footer-brand-name {
      font-family: var(--font-head);
      font-size: 1.05rem;
      font-weight: 700;
    }
    .footer-brand-tag {
      font-size: 0.66rem;
      color: var(--gold-400);
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-top: 2px;
    }

    .footer-about {
      max-width: 340px;
      font-size: 0.88rem;
      line-height: 1.7;
      margin-bottom: 22px;
    }

    .footer-social {
      display: flex;
      gap: 10px;
    }
    .footer-social a {
      width: 38px; height: 38px;
      border-radius: 10px;
      background: rgba(255,255,255,0.06);
      display: grid; place-items: center;
      color: rgba(255,255,255,0.7);
      transition: all 0.25s var(--ease);
      font-size: 0.95rem;
    }
    .footer-social a:hover {
      background: var(--gold-500);
      color: var(--navy-900);
      transform: translateY(-2px);
    }

    .footer-grid h4 {
      color: #fff;
      font-family: var(--font-body);
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-weight: 700;
      margin-bottom: 22px;
    }
    .footer-links li { margin-bottom: 12px; }
    .footer-links a {
      font-size: 0.88rem;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .footer-links a:hover {
      color: var(--gold-300);
      transform: translateX(3px);
    }
    .footer-links a i { font-size: 0.7em; opacity: 0.6; }

    .footer-contact li {
      display: flex;
      gap: 12px;
      margin-bottom: 14px;
      font-size: 0.88rem;
      line-height: 1.55;
    }
    .footer-contact li i {
      color: var(--gold-400);
      margin-top: 4px;
      font-size: 0.9em;
      flex-shrink: 0;
      width: 14px;
    }

    .footer-bottom {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
      padding-top: 28px;
      font-size: 0.78rem;
      color: rgba(255,255,255,0.42);
    }

    .footer-disclaimer {
      font-size: 0.74rem;
      color: rgba(255,255,255,0.35);
      margin-top: 18px;
      max-width: 720px;
      line-height: 1.65;
    }

    /* ============================================================
       BACK TO TOP
       ============================================================ */
    .back-top {
      position: fixed;
      right: 22px; bottom: 22px;
      width: 46px; height: 46px;
      border-radius: 50%;
      background: var(--gold-500);
      color: var(--navy-900);
      display: grid; place-items: center;
      font-size: 1rem;
      box-shadow: 0 10px 28px rgba(0,0,0,0.28);
      opacity: 0;
      visibility: hidden;
      transform: translateY(12px);
      transition: all 0.3s var(--ease);
      z-index: 900;
      border: none;
    }
    .back-top.show { opacity: 1; visibility: visible; transform: translateY(0); }
    .back-top:hover { background: var(--gold-400); transform: translateY(-3px); }

    /* ============================================================
       SCROLL REVEAL
       ============================================================ */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.7s var(--ease), transform 0.7s var(--ease);
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal[data-delay="1"] { transition-delay: 0.08s; }
    .reveal[data-delay="2"] { transition-delay: 0.16s; }
    .reveal[data-delay="3"] { transition-delay: 0.24s; }
    .reveal[data-delay="4"] { transition-delay: 0.32s; }
    .reveal[data-delay="5"] { transition-delay: 0.40s; }

    /* ============================================================
       RESPONSIVE
       ============================================================ */
    @media (max-width: 1100px) {
      .hero-grid { grid-template-columns: 1fr; gap: 48px; }
      .hero-card { max-width: 480px; }
      .about-grid { gap: 48px; }
      .location-grid { grid-template-columns: 1fr; }
      .faq-grid { grid-template-columns: 1fr; gap: 40px; }
      .cta { grid-template-columns: 1fr; padding: 48px 40px; }
      .cta-actions { flex-direction: row; flex-wrap: wrap; }
      .cta-actions .btn { width: auto; flex: 1 1 200px; }
    }

    @media (max-width: 960px) {
      .topbar-group:nth-child(2) { display: none; }
      .stats { grid-template-columns: repeat(2, 1fr); }
      .stat:nth-child(2) { border-right: none; }
      .stat:nth-child(1), .stat:nth-child(2) { border-bottom: 1px solid var(--line); }
      .facility-grid { grid-template-columns: repeat(2, 1fr); }
      .review-grid { grid-template-columns: repeat(2, 1fr); }
      .review-grid .review-card:last-child { grid-column: 1 / -1; }
      .reviews-header { grid-template-columns: 1fr; gap: 24px; align-items: start; }
    }

    @media (max-width: 860px) {
      .section { padding: 80px 0; }

      .nav-links {
        position: fixed;
        top: 0; right: -100%;
        width: min(84vw, 340px);
        height: 100vh;
        background: var(--navy-900);
        flex-direction: column;
        align-items: stretch;
        padding: 96px 28px 40px;
        gap: 4px;
        transition: right 0.4s var(--ease);
        box-shadow: -14px 0 40px rgba(0,0,0,0.35);
        z-index: 999;
      }
      .nav-links.open { right: 0; }
      .nav-links a {
        display: block;
        padding: 16px 8px;
        font-size: 1rem;
        border-bottom: 1px solid rgba(255,255,255,0.07);
      }
      .nav-links a::after { display: none; }

      .menu-toggle { display: block; z-index: 1100; }
      .nav-actions .btn { display: none; }

      .hero { padding: 150px 0 90px; }
      .hero-trust { gap: 20px; }
    }

    @media (max-width: 680px) {
      .container { padding: 0 20px; }
      .section { padding: 68px 0; }
      .topbar { font-size: 0.72rem; height: 36px; }
      .site-header { top: 36px; padding: 14px 0; }
      .topbar-inner { gap: 12px; }
      .topbar-item { font-size: 0.72rem; }

      .hero { padding: 140px 0 80px; }
      .hero h1 { font-size: 2.1rem; }
      .hero-actions { flex-direction: column; align-items: stretch; }
      .hero-actions .btn { width: 100%; }
      .hero-trust { flex-direction: column; gap: 16px; align-items: flex-start; }

      .stats { margin-top: -44px; grid-template-columns: 1fr 1fr; }
      .stat { padding: 24px 16px; }
      .stat-num { font-size: 1.8rem; }

      .about-visual { aspect-ratio: 4/3.5; }
      .about-points { gap: 14px; }
      .about-point { padding: 16px; }

      .facility-grid { grid-template-columns: 1fr; }
      .review-grid { grid-template-columns: 1fr; }
      .review-grid .review-card:last-child { grid-column: auto; }

      .address-card { padding: 26px; }
      .map-wrap iframe { height: 340px; }

      .cta { padding: 36px 24px; }
      .cta-actions { flex-direction: column; }
      .cta-actions .btn { flex: 1 1 auto; width: 100%; }

      .footer-grid { grid-template-columns: 1fr; gap: 40px; }
    }

    @media (max-width: 420px) {
      .stats { grid-template-columns: 1fr; }
      .stat { border-right: none; border-bottom: 1px solid var(--line); }
      .stat:last-child { border-bottom: none; }
    }

    /* Reduced motion */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
      }
      html { scroll-behavior: auto; }
    }
  </style>
</head>
<body>

  <!-- ============ TOP UTILITY BAR ============ -->
  <div class="topbar" id="topbar">
    <div class="container topbar-inner">
      <div class="topbar-group">
        <span class="topbar-item">
          <i class="fas fa-location-dot"></i>
          Pani Tanki, N. College, Boring Road, Patna
        </span>
      </div>
      <div class="topbar-group">
        <span class="topbar-item">
          <i class="fas fa-clock"></i>
          Mon–Sat: 8 AM – 9 PM
        </span>
        <span class="topbar-rating">
          <i class="fas fa-star"></i>
          <span class="stars">4.6</span>
          <span style="opacity:.7;">(19)</span>
        </span>
      </div>
    </div>
  </div>

  <!-- ============ HEADER ============ -->
  <header class="site-header" id="header">
    <div class="container nav-wrap">
      <a href="#home" class="brand" aria-label="Priyanka Girls and Boys Hostel">
        <span class="brand-mark">P</span>
        <span class="brand-text">
          <span class="brand-name">Priyanka Girls &amp; Boys Hostel</span>
          <span class="brand-tag">Boring Road · Patna</span>
        </span>
      </a>

      <nav class="nav-links" id="navLinks" aria-label="Primary navigation">
        <a href="#about">About</a>
        <a href="#facilities">Facilities</a>
        <a href="#location">Location</a>
        <a href="#reviews">Reviews</a>
        <a href="#faq">FAQ</a>
        <a href="#contact">Contact</a>
      </nav>

      <div class="nav-actions">
        <a class="btn btn--gold btn--sm"
           href="https://www.google.com/maps?cid=5334383727692659664"
           target="_blank" rel="noopener">
          <i class="fas fa-map-marker-alt"></i> View on Maps
        </a>
        <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu" aria-expanded="false">
          <i class="fas fa-bars"></i>
        </button>
      </div>
    </div>
  </header>

  <!-- ============ HERO ============ -->
  <section class="hero" id="home">
    <div class="container">
      <div class="hero-grid">

        <!-- Left: content -->
        <div>
          <div class="hero-badge">
            <span class="dot"></span>
            <span>Rated 4.6★ by 19 Google reviewers</span>
          </div>

          <h1>
            A clean, quiet and safe<br />
            student stay in <em>Patna</em>
          </h1>

          <p class="hero-desc">
            Priyanka Girls and Boys Hostel offers comfortable accommodation for students
            at Pani Tanki, near N. College, Boring Road. Known for its peaceful environment,
            good food and friendly management.
          </p>

          <div class="hero-actions">
            <a class="btn btn--gold" href="#contact">
              <i class="fas fa-directions"></i> Get Directions
            </a>
            <a class="btn btn--ghost" href="#facilities">
              <i class="fas fa-building"></i> Explore Facilities
            </a>
          </div>

          <div class="hero-trust">
            <div class="trust-item">
              <div class="trust-icon"><i class="fas fa-users"></i></div>
              <div>
                <div class="trust-label">Accommodates</div>
                <div class="trust-value">Boys &amp; Girls</div>
              </div>
            </div>
            <div class="trust-item">
              <div class="trust-icon"><i class="fas fa-shield-halved"></i></div>
              <div>
                <div class="trust-label">Environment</div>
                <div class="trust-value">Safe &amp; Quiet</div>
              </div>
            </div>
            <div class="trust-item">
              <div class="trust-icon"><i class="fas fa-location-dot"></i></div>
              <div>
                <div class="trust-label">Nearby</div>
                <div class="trust-value">N. College</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: info card -->
        <aside class="hero-card" aria-label="Quick hostel information">
          <div class="hero-card-head">
            <div>
              <div class="hero-card-title">Priyanka Girls &amp; Boys Hostel</div>
              <div class="hero-card-sub">Student accommodation</div>
            </div>
            <div class="hero-rating-badge">
              <div class="hero-rating-score">4.6</div>
              <div class="hero-rating-stars">★★★★★</div>
            </div>
          </div>

          <div class="hero-card-row">
            <i class="fas fa-location-dot"></i>
            <div>
              <div class="label">Address</div>
              <div class="value">
                Pani Tanki, N. College, Boring Road,<br />
                Anandpuri, Patna, Bihar 800013
              </div>
            </div>
          </div>

          <div class="hero-card-row">
            <i class="fas fa-clock"></i>
            <div>
              <div class="label">Opening hours</div>
              <div class="value">
                Mon–Sat: 8:00 AM – 9:00 PM<br />
                Sunday: 9:00 AM – 3:00 PM
              </div>
            </div>
          </div>

          <div class="hero-card-row">
            <i class="fas fa-map-marked-alt"></i>
            <div>
              <div class="label">Google listing</div>
              <div class="value">
                <a href="https://www.google.com/maps?cid=5334383727692659664"
                   target="_blank" rel="noopener">
                  View listing &amp; reviews on Google Maps <i class="fas fa-arrow-up-right-from-square" style="font-size:.75em;"></i>
                </a>
              </div>
            </div>
          </div>

          <a class="btn btn--navy btn--block"
             href="https://www.google.com/maps/dir/?api=1&destination=Priyanka+Girls+and+Boys+Hostel,+Pani+Tanki,+N.+College,+Boring+Road,+Anandpuri,+Patna,+Bihar+800013"
             target="_blank" rel="noopener">
            <i class="fas fa-diamond-turn-right"></i> Open Directions
          </a>
        </aside>

      </div>
    </div>
  </section>

  <!-- ============ STATS STRIP ============ -->
  <div class="container">
    <div class="stats reveal">
      <div class="stat">
        <div class="stat-num">4.6<span class="star">★</span></div>
        <div class="stat-label">Google Rating</div>
      </div>
      <div class="stat">
        <div class="stat-num">19</div>
        <div class="stat-label">Google Reviews</div>
      </div>
      <div class="stat">
        <div class="stat-num">B&amp;G</div>
        <div class="stat-label">Boys &amp; Girls Hostel</div>
      </div>
      <div class="stat">
        <div class="stat-num">800013</div>
        <div class="stat-label">Patna, Bihar</div>
      </div>
    </div>
  </div>

  <!-- ============ ABOUT ============ -->
  <section class="section" id="about">
    <div class="container">
      <div class="about-grid">

        <div class="about-visual reveal">
          <img src="https://images.unsplash.com/photo-1555854877-bab0e564b8d5?auto=format&fit=crop&w=1200&q=80"
               alt="Representative image of a hostel room interior" loading="lazy" />
          <div class="about-visual-caption">
            <i class="fas fa-images"></i>
            <span>See actual photos on Google Maps</span>
          </div>
        </div>

        <div class="reveal" data-delay="1">
          <span class="kicker">
            <span class="kicker__num">01</span>
            About the Hostel
          </span>
          <h2>A well-rated student stay<br />in the heart of Patna</h2>
          <p class="lead">
            Priyanka Girls and Boys Hostel is a conveniently located accommodation at Pani Tanki,
            near N. College on Boring Road. With a 4.6-star rating from 19 Google reviews, it is
            known among students for its clean and quiet environment, comfortable rooms, good
            food and safe surroundings.
          </p>

          <div class="about-points">
            <div class="about-point">
              <div class="about-point-icon"><i class="fas fa-location-dot"></i></div>
              <div>
                <strong>Prime student location</strong>
                <span>Walking distance from N. College and well-connected to Boring Road.</span>
              </div>
            </div>
            <div class="about-point">
              <div class="about-point-icon"><i class="fas fa-star"></i></div>
              <div>
                <strong>Resident-approved environment</strong>
                <span>Reviews consistently highlight cleanliness, safety and a peaceful atmosphere.</span>
              </div>
            </div>
            <div class="about-point">
              <div class="about-point-icon"><i class="fas fa-users"></i></div>
              <div>
                <strong>Separate boys &amp; girls hostel</strong>
                <span>A comfortable stay option for both male and female students.</span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ============ FACILITIES ============ -->
  <section class="section section--cream" id="facilities">
    <div class="container">
      <div class="section-head section-head--center reveal">
        <span class="kicker" style="justify-content:center;">
          <span class="kicker__num">02</span>
          Resident-Approved Highlights
        </span>
        <h2>What students appreciate</h2>
        <p class="lead">
          Based on publicly available Google reviews, these are the aspects residents
          mention most often about their stay.
        </p>
      </div>

      <div class="facility-grid">
        <article class="facility-card reveal">
          <span class="facility-num">01</span>
          <div class="facility-icon"><i class="fas fa-broom"></i></div>
          <h3>Clean &amp; Quiet</h3>
          <p>A tidy, peaceful environment that supports focused study and restful sleep.</p>
        </article>

        <article class="facility-card reveal" data-delay="1">
          <span class="facility-num">02</span>
          <div class="facility-icon"><i class="fas fa-bed"></i></div>
          <h3>Comfortable Rooms</h3>
          <p>Rooms described by residents as comfortable and well-suited for student living.</p>
        </article>

        <article class="facility-card reveal" data-delay="2">
          <span class="facility-num">03</span>
          <div class="facility-icon"><i class="fas fa-utensils"></i></div>
          <h3>Good Food</h3>
          <p>Meals are consistently mentioned as a positive part of daily hostel life.</p>
        </article>

        <article class="facility-card reveal" data-delay="3">
          <span class="facility-num">04</span>
          <div class="facility-icon"><i class="fas fa-shield-halved"></i></div>
          <h3>Safe &amp; Secure</h3>
          <p>Residents highlight the safe, quiet and secure atmosphere of the hostel.</p>
        </article>

        <article class="facility-card reveal" data-delay="4">
          <span class="facility-num">05</span>
          <div class="facility-icon"><i class="fas fa-face-smile"></i></div>
          <h3>Friendly Staff</h3>
          <p>Management and staff are described as helpful, warm and welcoming.</p>
        </article>

        <article class="facility-card reveal" data-delay="5">
          <span class="facility-num">06</span>
          <div class="facility-icon"><i class="fas fa-house-chimney"></i></div>
          <h3>Basic Facilities</h3>
          <p>Essential amenities are available for everyday student needs.</p>
        </article>
      </div>

      <div class="facility-note reveal">
        <i class="fas fa-circle-info"></i>
        <span>
          Facility details are based on resident reviews published on Google.
          Please verify current amenities and availability directly with the hostel management.
        </span>
      </div>
    </div>
  </section>

  <!-- ============ LOCATION ============ -->
  <section class="section" id="location">
    <div class="container">
      <div class="section-head reveal">
        <span class="kicker">
          <span class="kicker__num">03</span>
          Find Us
        </span>
        <h2>Conveniently located near N. College</h2>
        <p class="lead">
          Pani Tanki, N. College, Boring Road, Anandpuri, Patna, Bihar 800013.
        </p>
      </div>

      <div class="location-grid">
        <div class="address-card reveal">
          <h3>Hostel Details</h3>

          <div class="info-block">
            <div class="info-block-icon"><i class="fas fa-location-dot"></i></div>
            <div>
              <div class="info-block-label">Address</div>
              <div class="info-block-value">
                <strong>Priyanka Girls and Boys Hostel</strong>
                Pani Tanki, N. College, Boring Road,<br />
                Anandpuri, Patna, Bihar 800013
              </div>
            </div>
          </div>

          <div class="info-block">
            <div class="info-block-icon"><i class="fas fa-clock"></i></div>
            <div>
              <div class="info-block-label">Opening Hours</div>
              <div class="info-block-value">
                <div class="hours-table">
                  <div class="hours-row"><span>Monday – Saturday</span><span>8:00 AM – 9:00 PM</span></div>
                  <div class="hours-row"><span>Sunday</span><span>9:00 AM – 3:00 PM</span></div>
                </div>
              </div>
            </div>
          </div>

          <div class="info-block">
            <div class="info-block-icon"><i class="fas fa-star"></i></div>
            <div>
              <div class="info-block-label">Google Rating</div>
              <div class="info-block-value">
                <strong>4.6 / 5</strong>
                Based on 19 reviews
              </div>
            </div>
          </div>

          <a class="btn btn--navy btn--block" style="margin-top:24px;"
             href="https://www.google.com/maps/dir/?api=1&destination=Priyanka+Girls+and+Boys+Hostel,+Pani+Tanki,+N.+College,+Boring+Road,+Anandpuri,+Patna,+Bihar+800013"
             target="_blank" rel="noopener">
            <i class="fas fa-directions"></i> Get Directions
          </a>
        </div>

        <div class="map-wrap reveal" data-delay="1">
          <div class="map-badge">
            <i class="fas fa-map-pin"></i>
            Boring Road, Patna
          </div>
          <iframe
            title="Map showing Priyanka Girls and Boys Hostel"
            src="https://www.google.com/maps?q=Priyanka+Girls+and+Boys+Hostel,+Pani+Tanki,+N.+College,+Boring+Road,+Anandpuri,+Patna,+Bihar+800013&output=embed"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            allowfullscreen>
          </iframe>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ REVIEWS ============ -->
  <section class="section section--dark" id="reviews">
    <div class="container">
      <div class="reviews-header">
        <div class="reveal">
          <span class="kicker">
            <span class="kicker__num">04</span>
            What Residents Say
          </span>
          <h2>Rated 4.6 out of 5<br />by students</h2>
          <p class="lead">A snapshot of feedback from the hostel's Google Maps listing.</p>
        </div>

        <div class="rating-summary reveal" data-delay="1">
          <div class="rating-score">4.6</div>
          <div>
            <div class="rating-stars">★★★★★</div>
            <div class="rating-meta">Based on <strong>19 Google reviews</strong></div>
          </div>
        </div>
      </div>

      <div class="review-grid">
        <article class="review-card reveal">
          <span class="review-quote-mark">"</span>
          <div class="review-stars">★★★★★</div>
          <p>
            Clean and quiet environment, very nice. Rooms are comfortable, food quality is
            good, and basic facilities are available.
          </p>
          <div class="review-author">
            <div class="review-avatar">G</div>
            <div>
              <div class="review-author-name">Google Reviewer</div>
              <div class="review-author-meta">Verified Google review</div>
            </div>
          </div>
        </article>

        <article class="review-card reveal" data-delay="1">
          <span class="review-quote-mark">"</span>
          <div class="review-stars">★★★★★</div>
          <p>
            Safe and quiet environment, friendly staff. Highly recommended for students
            looking for a peaceful stay in the area.
          </p>
          <div class="review-author">
            <div class="review-avatar">G</div>
            <div>
              <div class="review-author-name">Google Reviewer</div>
              <div class="review-author-meta">Verified Google review</div>
            </div>
          </div>
        </article>

        <article class="review-card reveal" data-delay="2">
          <span class="review-quote-mark">"</span>
          <div class="review-stars">★★★★★</div>
          <p>
            A great place to stay with warm service and comfortable surroundings.
            Every detail is well thought out.
          </p>
          <div class="review-author">
            <div class="review-avatar">G</div>
            <div>
              <div class="review-author-name">Google Reviewer</div>
              <div class="review-author-meta">Verified Google review</div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ FAQ ============ -->
  <section class="section" id="faq">
    <div class="container">
      <div class="faq-grid">

        <div class="faq-intro reveal">
          <span class="kicker">
            <span class="kicker__num">05</span>
            Frequently Asked
          </span>
          <h2>Questions from<br />prospective residents</h2>
          <p class="lead">
            Quick answers based on the hostel's verified Google Maps information.
            For anything else, please contact the management directly.
          </p>
        </div>

        <div class="faq-list reveal" data-delay="1">

          <div class="faq-item open">
            <button class="faq-question" aria-expanded="true">
              <span>Where is Priyanka Girls and Boys Hostel located?</span>
              <span class="faq-icon"><i class="fas fa-chevron-down"></i></span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                The hostel is located at Pani Tanki, N. College, Boring Road, Anandpuri,
                Patna, Bihar 800013. It is within walking distance of N. College and
                well-connected to the surrounding Boring Road area.
              </div>
            </div>
          </div>

          <div class="faq-item">
            <button class="faq-question" aria-expanded="false">
              <span>What are the opening hours?</span>
              <span class="faq-icon"><i class="fas fa-chevron-down"></i></span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                The hostel is listed as open Monday to Saturday from 8:00 AM to 9:00 PM,
                and Sunday from 9:00 AM to 3:00 PM. Please confirm visiting hours with
                the management before arriving.
              </div>
            </div>
          </div>

          <div class="faq-item">
            <button class="faq-question" aria-expanded="false">
              <span>Is the hostel for both boys and girls?</span>
              <span class="faq-icon"><i class="fas fa-chevron-down"></i></span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                Yes. Priyanka Girls and Boys Hostel accommodates both male and female
                students. Please contact the management for details on available
                arrangements for each.
              </div>
            </div>
          </div>

          <div class="faq-item">
            <button class="faq-question" aria-expanded="false">
              <span>How is the hostel rated by residents?</span>
              <span class="faq-icon"><i class="fas fa-chevron-down"></i></span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                The hostel holds a 4.6 out of 5 rating on Google, based on 19 reviews.
                Residents commonly mention the clean, quiet environment, comfortable rooms,
                good food, and safe surroundings. You can read all reviews on
                <a href="https://www.google.com/maps?cid=5334383727692659664"
                   target="_blank" rel="noopener">Google Maps</a>.
              </div>
            </div>
          </div>

          <div class="faq-item">
            <button class="faq-question" aria-expanded="false">
              <span>How can I contact or visit the hostel?</span>
              <span class="faq-icon"><i class="fas fa-chevron-down"></i></span>
            </button>
            <div class="faq-answer">
              <div class="faq-answer-inner">
                You can use the “Get Directions” button on this page to navigate via
                Google Maps, or open the hostel's
                <a href="https://www.google.com/maps?cid=5334383727692659664"
                   target="_blank" rel="noopener">Google listing</a>
                to view current contact details and photos.
              </div>
            </div>
          </div>

        </div>

      </div>
    </div>
  </section>

  <!-- ============ CTA ============ -->
  <section class="section" id="contact" style="padding-top:0;">
    <div class="container">
      <div class="cta reveal">
        <div>
          <span class="kicker" style="color:var(--gold-300);">
            <span class="kicker__num" style="color:var(--gold-300); background:rgba(255,255,255,0.06);">06</span>
            Get in Touch
          </span>
          <h2>Ready to move in?</h2>
          <p>
            Visit the hostel in person or use Google Maps to view the listing,
            read reviews and contact the management for availability.
          </p>
        </div>

        <div class="cta-actions">
          <a class="btn btn--gold"
             href="https://www.google.com/maps?cid=5334383727692659664"
             target="_blank" rel="noopener">
            <i class="fas fa-map-marked-alt"></i> View Listing on Google Maps
          </a>
          <a class="btn btn--ghost"
             href="https://www.google.com/maps/dir/?api=1&destination=Priyanka+Girls+and+Boys+Hostel,+Pani+Tanki,+N.+College,+Boring+Road,+Anandpuri,+Patna,+Bihar+800013"
             target="_blank" rel="noopener">
            <i class="fas fa-diamond-turn-right"></i> Open in Google Maps
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ FOOTER ============ -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">

        <div>
          <div class="footer-brand">
            <span class="brand-mark">P</span>
            <div>
              <div class="footer-brand-name">Priyanka Girls &amp; Boys Hostel</div>
              <div class="footer-brand-tag">Boring Road · Patna</div>
            </div>
          </div>
          <p class="footer-about">
            A clean, quiet and safe student hostel at Pani Tanki, near N. College,
            Boring Road, Patna — rated 4.6★ on Google.
          </p>
          <div class="footer-social">
            <a href="https://www.google.com/maps?cid=5334383727692659664"
               target="_blank" rel="noopener" aria-label="Google Maps">
              <i class="fas fa-map-location-dot"></i>
            </a>
            <a href="https://www.google.com/maps/dir/?api=1&destination=Priyanka+Girls+and+Boys+Hostel,+Pani+Tanki,+N.+College,+Boring+Road,+Anandpuri,+Patna,+Bihar+800013"
               target="_blank" rel="noopener" aria-label="Directions">
              <i class="fas fa-diamond-turn-right"></i>
            </a>
          </div>
        </div>

        <div>
          <h4>Explore</h4>
          <ul class="footer-links">
            <li><a href="#about"><i class="fas fa-chevron-right"></i> About</a></li>
            <li><a href="#facilities"><i class="fas fa-chevron-right"></i> Facilities</a></li>
            <li><a href="#location"><i class="fas fa-chevron-right"></i> Location</a></li>
            <li><a href="#reviews"><i class="fas fa-chevron-right"></i> Reviews</a></li>
            <li><a href="#faq"><i class="fas fa-chevron-right"></i> FAQ</a></li>
          </ul>
        </div>

        <div>
          <h4>Contact &amp; Location</h4>
          <ul class="footer-contact">
            <li>
              <i class="fas fa-location-dot"></i>
              <span>Pani Tanki, N. College, Boring Road, Anandpuri, Patna, Bihar 800013</span>
            </li>
            <li>
              <i class="fas fa-clock"></i>
              <span>Mon–Sat: 8 AM – 9 PM<br />Sun: 9 AM – 3 PM</span>
            </li>
            <li>
              <i class="fas fa-star"></i>
              <span>4.6★ · 19 Google reviews</span>
            </li>
          </ul>
        </div>

      </div>

      <div class="footer-bottom">
        <span>© <span id="year"></span> Priyanka Girls and Boys Hostel. All rights reserved.</span>
        <span>Patna, Bihar · India</span>
      </div>

      <p class="footer-disclaimer">
        Information on this website is based on publicly available Google Maps data and
        resident reviews. Facilities, availability and pricing may change. Please verify
        all details directly with the hostel management. Images used are representative.
      </p>
    </div>
  </footer>

  <!-- ============ BACK TO TOP ============ -->
  <button class="back-top" id="backTop" aria-label="Back to top">
    <i class="fas fa-arrow-up"></i>
  </button>

  <!-- ============ SCRIPTS ============ -->
  <script>
    (function () {
      'use strict';

      /* -------- Sticky header + topbar hide -------- */
      const header = document.getElementById('header');
      const onScroll = () => {
        const y = window.scrollY;
        header.classList.toggle('scrolled', y > 40);
        document.body.classList.toggle('scrolled', y > 40);
      };
      window.addEventListener('scroll', onScroll, { passive: true });
      onScroll();

      /* -------- Mobile menu -------- */
      const menuToggle = document.getElementById('menuToggle');
      const navLinks = document.getElementById('navLinks');
      const icon = menuToggle.querySelector('i');

      const closeMenu = () => {
        navLinks.classList.remove('open');
        menuToggle.setAttribute('aria-expanded', 'false');
        icon.classList.remove('fa-xmark');
        icon.classList.add('fa-bars');
      };

      menuToggle.addEventListener('click', () => {
        const open = navLinks.classList.toggle('open');
        menuToggle.setAttribute('aria-expanded', String(open));
        icon.classList.toggle('fa-xmark', open);
        icon.classList.toggle('fa-bars', !open);
      });

      navLinks.querySelectorAll('a').forEach((a) => a.addEventListener('click', closeMenu));

      document.addEventListener('click', (e) => {
        if (navLinks.classList.contains('open') &&
            !navLinks.contains(e.target) &&
            !menuToggle.contains(e.target)) {
          closeMenu();
        }
      });

      /* -------- Smooth scroll for anchors -------- */
      document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
        anchor.addEventListener('click', function (e) {
          const id = this.getAttribute('href');
          if (id === '#' || id.length < 2) return;
          const target = document.querySelector(id);
          if (!target) return;
          e.preventDefault();
          const offset = 88;
          const top = target.getBoundingClientRect().top + window.scrollY - offset;
          window.scrollTo({ top, behavior: 'smooth' });
        });
      });

      /* -------- Scroll reveal -------- */
      const revealEls = document.querySelectorAll('.reveal');
      if ('IntersectionObserver' in window) {
        const io = new IntersectionObserver((entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add('visible');
              io.unobserve(entry.target);
            }
          });
        }, { threshold: 0.12, rootMargin: '0px 0px -50px 0px' });
        revealEls.forEach((el) => io.observe(el));
      } else {
        revealEls.forEach((el) => el.classList.add('visible'));
      }

      /* -------- Active nav link on scroll -------- */
      const sections = ['about', 'facilities', 'location', 'reviews', 'faq', 'contact']
        .map((id) => document.getElementById(id))
        .filter(Boolean);

      if ('IntersectionObserver' in window && sections.length) {
        const navObs = new IntersectionObserver((entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              const id = entry.target.id;
              navLinks.querySelectorAll('a').forEach((a) => {
                a.classList.toggle('active', a.getAttribute('href') === '#' + id);
              });
            }
          });
        }, { rootMargin: '-45% 0px -50% 0px', threshold: 0 });
        sections.forEach((s) => navObs.observe(s));
      }

      /* -------- FAQ accordion -------- */
      document.querySelectorAll('.faq-item').forEach((item) => {
        const btn = item.querySelector('.faq-question');
        const answer = item.querySelector('.faq-answer');

        // Set initial height for the default-open item
        const setOpen = () => { answer.style.maxHeight = answer.scrollHeight + 'px'; };
        const setClosed = () => { answer.style.maxHeight = null; };

        if (item.classList.contains('open')) setOpen();

        btn.addEventListener('click', () => {
          const isOpen = item.classList.contains('open');

          // Close all others
          document.querySelectorAll('.faq-item.open').forEach((other) => {
            if (other !== item) {
              other.classList.remove('open');
              other.querySelector('.faq-question').setAttribute('aria-expanded', 'false');
              other.querySelector('.faq-answer').style.maxHeight = null;
            }
          });

          if (isOpen) {
            item.classList.remove('open');
            btn.setAttribute('aria-expanded', 'false');
            setClosed();
          } else {
            item.classList.add('open');
            btn.setAttribute('aria-expanded', 'true');
            setOpen();
          }
        });
      });

      /* -------- Back to top -------- */
      const backTop = document.getElementById('backTop');
      const onScrollBack = () => backTop.classList.toggle('show', window.scrollY > 600);
      window.addEventListener('scroll', onScrollBack, { passive: true });
      backTop.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      /* -------- Current year -------- */
      const y = document.getElementById('year');
      if (y) y.textContent = new Date().getFullYear();

    })();
  </script>
</body>
</html>
