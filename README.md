# Power-BI
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Power BI Analytics Project</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&family=Fraunces:ital,wght@0,300;0,700;1,300&display=swap" rel="stylesheet" />
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #111118;
    --card: #161622;
    --border: rgba(255,255,255,0.07);
    --accent: #f5c842;
    --accent2: #ff6b35;
    --accent3: #4fc3f7;
    --accent4: #a78bfa;
    --text: #f0f0f5;
    --muted: #7a7a9a;
    --glow: rgba(245,200,66,0.15);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    overflow-x: hidden;
    line-height: 1.7;
  }

  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 0; opacity: 0.4;
  }

  .hero {
    position: relative;
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center;
    padding: 6rem 2rem 4rem;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse 60% 50% at 70% 30%, rgba(245,200,66,0.08) 0%, transparent 60%),
      radial-gradient(ellipse 40% 60% at 20% 70%, rgba(79,195,247,0.06) 0%, transparent 60%),
      radial-gradient(ellipse 50% 40% at 90% 80%, rgba(167,139,250,0.05) 0%, transparent 60%);
  }

  .grid-lines {
    position: absolute; inset: 0; z-index: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.025) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.025) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridMove 20s linear infinite;
  }
  @keyframes gridMove {
    0% { background-position: 0 0; }
    100% { background-position: 60px 60px; }
  }

  .hero-inner {
    position: relative; z-index: 1;
    max-width: 900px; margin: 0 auto; width: 100%;
  }

  .badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(245,200,66,0.1);
    border: 1px solid rgba(245,200,66,0.3);
    color: var(--accent);
    font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase;
    padding: 6px 14px; border-radius: 2px;
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }
  .badge::before { content: '◆'; font-size: 0.6rem; }

  .hero h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.8rem, 7vw, 6rem);
    font-weight: 800;
    line-height: 1.0;
    letter-spacing: -0.02em;
    animation: fadeUp 0.6s 0.1s ease both;
  }
  .hero h1 .line1 { display: block; color: var(--text); }
  .hero h1 .line2 {
    display: block;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-desc {
    margin-top: 1.5rem;
    font-size: 0.95rem; color: var(--muted);
    max-width: 560px; line-height: 1.8;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .hero-tags {
    display: flex; flex-wrap: wrap; gap: 8px;
    margin-top: 2rem;
    animation: fadeUp 0.6s 0.3s ease both;
  }
  .tag {
    font-size: 0.68rem; letter-spacing: 0.1em; text-transform: uppercase;
    padding: 5px 12px; border-radius: 2px;
    border: 1px solid var(--border);
    color: var(--muted);
    transition: all 0.2s;
  }
  .tag:hover { border-color: var(--accent); color: var(--accent); }

  .stats-bar {
    position: relative; z-index: 1;
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
    margin-top: 4rem;
    animation: fadeUp 0.6s 0.4s ease both;
  }

  .stat-item {
    background: var(--card);
    padding: 1.5rem 1.2rem;
    position: relative; overflow: hidden;
    transition: background 0.3s;
  }
  .stat-item:hover { background: #1c1c2c; }
  .stat-item::after {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), transparent);
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s;
  }
  .stat-item:hover::after { transform: scaleX(1); }

  .stat-value {
    font-family: 'Syne', sans-serif;
    font-size: 2rem; font-weight: 800;
    color: var(--accent); line-height: 1;
  }
  .stat-label { font-size: 0.68rem; color: var(--muted); margin-top: 4px; letter-spacing: 0.08em; }

  section {
    position: relative; z-index: 1;
    max-width: 900px; margin: 0 auto;
    padding: 5rem 2rem;
  }

  .section-label {
    font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--accent); margin-bottom: 0.5rem;
    display: flex; align-items: center; gap: 8px;
  }
  .section-label::before { content: ''; display: block; width: 24px; height: 1px; background: var(--accent); }

  .section-title {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.6rem, 4vw, 2.4rem);
    font-weight: 700; color: var(--text);
    margin-bottom: 3rem; line-height: 1.2;
  }

  .objectives-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1px; background: var(--border);
    border: 1px solid var(--border);
  }
  .obj-card {
    background: var(--card); padding: 1.8rem;
    position: relative; transition: background 0.3s; overflow: hidden;
  }
  .obj-card:hover { background: #1a1a28; }
  .obj-num {
    font-family: 'Syne', sans-serif;
    font-size: 3rem; font-weight: 800;
    color: rgba(245,200,66,0.08);
    position: absolute; top: 0.5rem; right: 1rem; line-height: 1;
  }
  .obj-icon { font-size: 1.6rem; margin-bottom: 0.8rem; }
  .obj-title {
    font-family: 'Syne', sans-serif;
    font-size: 0.9rem; font-weight: 700; color: var(--text); margin-bottom: 0.4rem;
  }
  .obj-desc { font-size: 0.78rem; color: var(--muted); }

  .skills-container { display: flex; flex-direction: column; gap: 2px; }
  .skill-row {
    display: grid; grid-template-columns: 220px 1fr;
    gap: 2px; background: var(--border);
  }
  .skill-label-cell {
    background: var(--card); padding: 1.4rem 1.6rem;
    display: flex; flex-direction: column; justify-content: center;
    border-left: 3px solid transparent; transition: border-color 0.3s;
  }
  .skill-row:hover .skill-label-cell { border-left-color: var(--accent); }
  .skill-category {
    font-family: 'Syne', sans-serif;
    font-size: 0.78rem; font-weight: 700; color: var(--text); letter-spacing: 0.05em;
  }
  .skill-icon { font-size: 1.2rem; margin-bottom: 0.3rem; }
  .skill-items-cell {
    background: var(--surface); padding: 1.4rem 1.6rem;
    display: flex; flex-wrap: wrap; gap: 8px; align-items: center;
  }
  .skill-chip {
    font-size: 0.7rem; padding: 4px 10px;
    border-radius: 2px; letter-spacing: 0.05em;
  }
  .chip-yellow { background: rgba(245,200,66,0.12); border: 1px solid rgba(245,200,66,0.3); color: var(--accent); }
  .chip-blue   { background: rgba(79,195,247,0.1);  border: 1px solid rgba(79,195,247,0.3);  color: var(--accent3); }
  .chip-purple { background: rgba(167,139,250,0.1); border: 1px solid rgba(167,139,250,0.3); color: var(--accent4); }
  .chip-orange { background: rgba(255,107,53,0.1);  border: 1px solid rgba(255,107,53,0.3);  color: var(--accent2); }
  .chip-green  { background: rgba(72,199,116,0.1);  border: 1px solid rgba(72,199,116,0.3);  color: #48c774; }

  .visuals-grid {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 1px; background: var(--border); border: 1px solid var(--border);
  }
  .visual-card {
    background: var(--card); padding: 1.6rem 1.4rem;
    display: flex; flex-direction: column; align-items: center;
    text-align: center; transition: background 0.3s; cursor: default;
  }
  .visual-card:hover { background: #1a1a28; }
  .visual-icon { font-size: 2rem; margin-bottom: 0.6rem; }
  .visual-name { font-family: 'Syne', sans-serif; font-size: 0.8rem; font-weight: 700; color: var(--text); }

  .dax-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .dax-card {
    background: var(--card); border: 1px solid var(--border);
    padding: 1.6rem; position: relative; overflow: hidden; transition: border-color 0.3s;
  }
  .dax-card:hover { border-color: rgba(245,200,66,0.3); }
  .dax-card::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--accent), transparent);
  }
  .dax-fn { font-family: 'DM Mono', monospace; font-size: 1.1rem; font-weight: 500; color: var(--accent); margin-bottom: 0.5rem; }
  .dax-desc { font-size: 0.78rem; color: var(--muted); }

  .dax-compare {
    margin-top: 1.5rem;
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1px; background: var(--border); border: 1px solid var(--border);
  }
  .dax-compare-col { background: var(--card); padding: 1.4rem; }
  .dax-compare-col h4 { font-family: 'Syne', sans-serif; font-size: 0.82rem; font-weight: 700; margin-bottom: 0.8rem; }
  .dax-compare-col ul { list-style: none; }
  .dax-compare-col li { font-size: 0.75rem; color: var(--muted); padding: 3px 0; display: flex; align-items: center; gap: 6px; }
  .dax-compare-col li::before { content: '→'; color: var(--accent); }

  .insights-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1rem; }
  .insight-card {
    background: var(--card); border: 1px solid var(--border);
    padding: 1.8rem; position: relative; overflow: hidden;
    transition: transform 0.3s, border-color 0.3s;
  }
  .insight-card:hover { transform: translateY(-2px); border-color: rgba(79,195,247,0.3); }
  .insight-card::after {
    content: ''; position: absolute; bottom: 0; right: 0;
    width: 60px; height: 60px;
    background: radial-gradient(circle, rgba(79,195,247,0.08), transparent 70%);
  }
  .insight-num { font-family: 'Syne', sans-serif; font-size: 2.2rem; font-weight: 800; color: var(--accent3); line-height: 1; }
  .insight-unit { font-size: 1rem; color: var(--muted); }
  .insight-title { font-family: 'Syne', sans-serif; font-size: 0.85rem; font-weight: 700; color: var(--text); margin-top: 0.5rem; }
  .insight-desc { font-size: 0.75rem; color: var(--muted); margin-top: 0.3rem; }

  .features-list { display: flex; flex-direction: column; gap: 2px; }
  .feature-item {
    display: flex; align-items: center; gap: 1.5rem;
    background: var(--card); padding: 1.2rem 1.6rem;
    border-left: 3px solid transparent; transition: all 0.3s;
  }
  .feature-item:hover { background: #1a1a28; border-left-color: var(--accent2); }
  .feature-icon { font-size: 1.4rem; min-width: 2rem; text-align: center; }
  .feature-title { font-family: 'Syne', sans-serif; font-size: 0.88rem; font-weight: 700; color: var(--text); }
  .feature-desc { font-size: 0.75rem; color: var(--muted); margin-top: 2px; }

  .ai-box {
    background: linear-gradient(135deg, #0f0f1f 0%, #15102a 100%);
    border: 1px solid rgba(167,139,250,0.3); padding: 2.5rem;
    position: relative; overflow: hidden;
  }
  .ai-box::before {
    content: ''; position: absolute; top: -50%; right: -20%;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(167,139,250,0.08) 0%, transparent 70%);
    border-radius: 50%;
  }
  .ai-badge {
    display: inline-flex; align-items: center; gap: 6px;
    background: rgba(167,139,250,0.15); border: 1px solid rgba(167,139,250,0.4);
    color: var(--accent4); font-size: 0.65rem; letter-spacing: 0.15em; text-transform: uppercase;
    padding: 4px 12px; border-radius: 2px; margin-bottom: 1.2rem;
  }
  .ai-title { font-family: 'Syne', sans-serif; font-size: 1.4rem; font-weight: 800; color: var(--text); margin-bottom: 1rem; }
  .ai-features { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 1.2rem; }
  .ai-feat {
    display: flex; align-items: center; gap: 6px;
    font-size: 0.78rem; color: var(--accent4);
    background: rgba(167,139,250,0.08); border: 1px solid rgba(167,139,250,0.2);
    padding: 6px 14px; border-radius: 2px;
  }

  .outcome-grid {
    display: grid; grid-template-columns: repeat(2, 1fr);
    gap: 1px; background: var(--border); border: 1px solid var(--border);
  }
  .outcome-card { background: var(--card); padding: 2rem 1.8rem; transition: background 0.3s; }
  .outcome-card:hover { background: #1a1a28; }
  .outcome-check { font-size: 1.4rem; margin-bottom: 0.6rem; color: var(--accent); }
  .outcome-title { font-family: 'Syne', sans-serif; font-size: 0.95rem; font-weight: 700; color: var(--text); margin-bottom: 0.4rem; }
  .outcome-desc { font-size: 0.78rem; color: var(--muted); }

  .tools-row { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 0.5rem; }
  .tool-pill {
    display: flex; align-items: center; gap: 10px;
    background: var(--card); border: 1px solid var(--border);
    padding: 0.9rem 1.4rem; transition: border-color 0.3s, transform 0.2s;
  }
  .tool-pill:hover { border-color: var(--accent); transform: translateY(-2px); }
  .tool-icon { font-size: 1.4rem; }
  .tool-name { font-family: 'Syne', sans-serif; font-size: 0.82rem; font-weight: 700; color: var(--text); }
  .tool-sub { font-size: 0.68rem; color: var(--muted); }

  footer {
    position: relative; z-index: 1;
    border-top: 1px solid var(--border);
    padding: 3rem 2rem; text-align: center;
  }
  .footer-logo {
    font-family: 'Syne', sans-serif; font-size: 1.5rem; font-weight: 800;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text; margin-bottom: 1rem;
  }
  .footer-tags { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin-top: 1.5rem; }

  .divider { border: none; border-top: 1px solid var(--border); position: relative; z-index: 1; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

  @media (max-width: 640px) {
    .stats-bar { grid-template-columns: repeat(2, 1fr); }
    .dax-grid, .insights-grid, .outcome-grid { grid-template-columns: 1fr; }
    .skill-row { grid-template-columns: 1fr; }
    .visuals-grid { grid-template-columns: repeat(2, 1fr); }
    .dax-compare { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<div class="hero">
  <div class="hero-bg"></div>
  <div class="grid-lines"></div>
  <div class="hero-inner">
    <div class="badge">End-to-End Analytics Project</div>
    <h1>
      <span class="line1">Power BI</span>
      <span class="line2">Data Analytics</span>
    </h1>
    <p class="hero-desc">
      A comprehensive journey through Microsoft Power BI — from raw data ingestion and cleaning to
      advanced DAX calculations, interactive dashboards, and AI-powered business intelligence.
    </p>
    <div class="hero-tags">
      <span class="tag">Power BI</span>
      <span class="tag">DAX</span>
      <span class="tag">Power Query</span>
      <span class="tag">Data Modeling</span>
      <span class="tag">Business Intelligence</span>
      <span class="tag">Data Visualization</span>
      <span class="tag">Analytics</span>
      <span class="tag">Dashboard</span>
    </div>
    <div class="stats-bar">
      <div class="stat-item"><div class="stat-value">20M+</div><div class="stat-label">Records Analyzed</div></div>
      <div class="stat-item"><div class="stat-value">10+</div><div class="stat-label">Visuals Per Report</div></div>
      <div class="stat-item"><div class="stat-value">5+</div><div class="stat-label">Filters / Slicers</div></div>
      <div class="stat-item"><div class="stat-value">3+</div><div class="stat-label">Data Sources</div></div>
    </div>
  </div>
</div>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">01 — Objectives</div>
  <h2 class="section-title">What This Project Sets Out to Achieve</h2>
  <div class="objectives-grid">
    <div class="obj-card"><div class="obj-num">01</div><div class="obj-icon">🎯</div><div class="obj-title">Convert Raw Data</div><div class="obj-desc">Transform unstructured raw data into actionable business insights through cleaning and modeling.</div></div>
    <div class="obj-card"><div class="obj-num">02</div><div class="obj-icon">📊</div><div class="obj-title">Build Dashboards</div><div class="obj-desc">Create interactive, visually appealing dashboards that communicate data stories effectively.</div></div>
    <div class="obj-card"><div class="obj-num">03</div><div class="obj-icon">🔗</div><div class="obj-title">Data Modeling</div><div class="obj-desc">Apply relationships, primary/foreign keys, and cardinality to build structured data models.</div></div>
    <div class="obj-card"><div class="obj-num">04</div><div class="obj-icon">⚡</div><div class="obj-title">DAX Calculations</div><div class="obj-desc">Use DAX functions for performance metrics, measures, and calculated columns.</div></div>
    <div class="obj-card"><div class="obj-num">05</div><div class="obj-icon">📖</div><div class="obj-title">Data Storytelling</div><div class="obj-desc">Implement narrative-driven dashboard design to present insights with logical visual flow.</div></div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">02 — Tools & Technologies</div>
  <h2 class="section-title">The Stack Behind the Project</h2>
  <div class="tools-row">
    <div class="tool-pill"><div class="tool-icon">📊</div><div><div class="tool-name">Power BI Desktop</div><div class="tool-sub">Core visualization engine</div></div></div>
    <div class="tool-pill"><div class="tool-icon">🔧</div><div><div class="tool-name">Power Query Editor</div><div class="tool-sub">ETL & data transformation</div></div></div>
    <div class="tool-pill"><div class="tool-icon">⚡</div><div><div class="tool-name">DAX</div><div class="tool-sub">Data Analysis Expressions</div></div></div>
    <div class="tool-pill"><div class="tool-icon">📗</div><div><div class="tool-name">Excel / CSV / TXT</div><div class="tool-sub">Multi-source data inputs</div></div></div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">03 — Skills Covered</div>
  <h2 class="section-title">Full Skill Pipeline Applied</h2>
  <div class="skills-container">
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">📥</div><div class="skill-category">Data Import & Preparation</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-yellow">Excel Import</span><span class="skill-chip chip-yellow">CSV Import</span><span class="skill-chip chip-yellow">TXT Import</span>
        <span class="skill-chip chip-blue">Power Query Cleaning</span><span class="skill-chip chip-blue">Remove Duplicates</span>
        <span class="skill-chip chip-blue">Handle Null Values</span><span class="skill-chip chip-blue">Column Transform</span><span class="skill-chip chip-blue">Data Type Conversion</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">🔗</div><div class="skill-category">Data Modeling</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-purple">Table Relationships</span><span class="skill-chip chip-purple">Primary Keys</span>
        <span class="skill-chip chip-purple">Foreign Keys</span><span class="skill-chip chip-purple">One-to-Many</span>
        <span class="skill-chip chip-purple">Many-to-One</span><span class="skill-chip chip-purple">Cardinality</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">📈</div><div class="skill-category">Data Visualization</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-orange">Bar Charts</span><span class="skill-chip chip-orange">Line Charts</span><span class="skill-chip chip-orange">Pie Charts</span>
        <span class="skill-chip chip-orange">Maps</span><span class="skill-chip chip-orange">Scatter Plots</span><span class="skill-chip chip-orange">Tree Maps</span>
        <span class="skill-chip chip-yellow">Custom Colors</span><span class="skill-chip chip-yellow">Themes</span><span class="skill-chip chip-yellow">Labels & Titles</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">🖱️</div><div class="skill-category">Interactive Features</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-blue">Slicers</span><span class="skill-chip chip-blue">Filters</span>
        <span class="skill-chip chip-blue">Drill-Through</span><span class="skill-chip chip-blue">Bookmarks</span><span class="skill-chip chip-blue">Dynamic Interaction</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">⚡</div><div class="skill-category">DAX Calculations</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-yellow">SUM()</span><span class="skill-chip chip-yellow">AVERAGE()</span><span class="skill-chip chip-yellow">COUNT()</span>
        <span class="skill-chip chip-purple">Measures</span><span class="skill-chip chip-purple">Calculated Columns</span><span class="skill-chip chip-green">Performance Optimization</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">🎨</div><div class="skill-category">Dashboard Design</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-orange">Clean Layout</span><span class="skill-chip chip-orange">Consistent Formatting</span><span class="skill-chip chip-orange">Logical Flow</span>
        <span class="skill-chip chip-orange">KPI Indicators</span><span class="skill-chip chip-orange">Multi-Page Reports</span><span class="skill-chip chip-orange">Storytelling</span>
      </div>
    </div>
    <div class="skill-row">
      <div class="skill-label-cell"><div class="skill-icon">🤖</div><div class="skill-category">AI Features</div></div>
      <div class="skill-items-cell">
        <span class="skill-chip chip-purple">Smart Insights</span><span class="skill-chip chip-purple">Automated Analysis</span><span class="skill-chip chip-purple">AI-Driven Suggestions</span>
      </div>
    </div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">04 — Visualizations Used</div>
  <h2 class="section-title">Chart Types Mastered</h2>
  <div class="visuals-grid">
    <div class="visual-card"><div class="visual-icon">📊</div><div class="visual-name">Bar Chart</div></div>
    <div class="visual-card"><div class="visual-icon">📈</div><div class="visual-name">Line Chart</div></div>
    <div class="visual-card"><div class="visual-icon">🥧</div><div class="visual-name">Pie Chart</div></div>
    <div class="visual-card"><div class="visual-icon">🗺️</div><div class="visual-name">Map</div></div>
    <div class="visual-card"><div class="visual-icon">🔵</div><div class="visual-name">Scatter Plot</div></div>
    <div class="visual-card"><div class="visual-icon">🌳</div><div class="visual-name">Tree Map</div></div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">05 — DAX Calculations</div>
  <h2 class="section-title">Data Analysis Expressions Used</h2>
  <div class="dax-grid">
    <div class="dax-card"><div class="dax-fn">SUM()</div><div class="dax-desc">Aggregates total values across a column — used for revenue, quantities, and cumulative metrics.</div></div>
    <div class="dax-card"><div class="dax-fn">AVERAGE()</div><div class="dax-desc">Computes mean values across datasets — applied to performance benchmarking (~1M+ range averages).</div></div>
    <div class="dax-card"><div class="dax-fn">COUNT()</div><div class="dax-desc">Counts non-blank entries — useful for record volume tracking and KPI counting.</div></div>
    <div class="dax-card"><div class="dax-fn">MIN() / MAX()</div><div class="dax-desc">Extracts boundary values from datasets — used for range comparisons and outlier detection.</div></div>
  </div>
  <div class="dax-compare">
    <div class="dax-compare-col">
      <h4 style="color:var(--accent);">📐 Measures</h4>
      <ul>
        <li>Calculated at query time</li>
        <li>Better performance on large datasets</li>
        <li>Does not add to table size</li>
        <li>Preferred for dynamic aggregation</li>
      </ul>
    </div>
    <div class="dax-compare-col">
      <h4 style="color:var(--accent3);">📋 Calculated Columns</h4>
      <ul>
        <li>Computed during data refresh</li>
        <li>Stored in the data model</li>
        <li>Useful for row-level logic</li>
        <li>Increases model size</li>
      </ul>
    </div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">06 — Key Numeric Insights</div>
  <h2 class="section-title">Data at Scale — By the Numbers</h2>
  <div class="insights-grid">
    <div class="insight-card"><div class="insight-num">20M<span class="insight-unit">+</span></div><div class="insight-title">Total Records Analyzed</div><div class="insight-desc">Processed datasets ranging from thousands to 20M+ rows, simulating real enterprise-scale BI workloads.</div></div>
    <div class="insight-card"><div class="insight-num">1M<span class="insight-unit">+</span></div><div class="insight-title">Average Metric Range</div><div class="insight-desc">AVERAGE() calculations performed across datasets in the 1M+ value range for benchmarking metrics.</div></div>
    <div class="insight-card"><div class="insight-num">10<span class="insight-unit">+</span></div><div class="insight-title">Visuals Per Report Page</div><div class="insight-desc">Each dashboard page featured 10+ distinct visual components for comprehensive data storytelling.</div></div>
    <div class="insight-card"><div class="insight-num">5<span class="insight-unit">+</span></div><div class="insight-title">Filters & Slicers</div><div class="insight-desc">Dynamic filtering across 5+ slicer panels enabling multi-dimensional data exploration.</div></div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">07 — Interactive Features</div>
  <h2 class="section-title">Dynamic User Experience Implemented</h2>
  <div class="features-list">
    <div class="feature-item"><div class="feature-icon">🎛️</div><div><div class="feature-title">Slicers</div><div class="feature-desc">Visual filter controls enabling end-users to dynamically segment data by category, date, region, and more.</div></div></div>
    <div class="feature-item"><div class="feature-icon">🔍</div><div><div class="feature-title">Filters</div><div class="feature-desc">Page-level and report-level filters applied to control what data is visible across all visuals simultaneously.</div></div></div>
    <div class="feature-item"><div class="feature-icon">🔽</div><div><div class="feature-title">Drill-Through</div><div class="feature-desc">Navigate from summary views to detailed records by right-clicking specific data points in visuals.</div></div></div>
    <div class="feature-item"><div class="feature-icon">🔖</div><div><div class="feature-title">Bookmarks</div><div class="feature-desc">Saved report states used for guided storytelling navigation and toggle-view interactions.</div></div></div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">08 — AI Features</div>
  <h2 class="section-title">Intelligence Built Into the Reports</h2>
  <div class="ai-box">
    <div class="ai-badge">🤖 AI-Powered</div>
    <div class="ai-title">Power BI AI Capabilities Applied</div>
    <p style="font-size:0.82rem;color:var(--muted);max-width:560px;">Leveraged Power BI's native AI visuals to augment analysis — moving beyond manual interpretation to automated pattern detection and AI-suggested insights.</p>
    <div class="ai-features">
      <div class="ai-feat">✦ Smart Insights</div>
      <div class="ai-feat">✦ Automated Analysis</div>
      <div class="ai-feat">✦ AI-Driven Suggestions</div>
      <div class="ai-feat">✦ Enhanced Report Intelligence</div>
    </div>
  </div>
</section>

<hr class="divider" />

<section class="reveal">
  <div class="section-label">09 — Outcomes</div>
  <h2 class="section-title">What Was Achieved</h2>
  <div class="outcome-grid">
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">End-to-End BI Workflow</div><div class="outcome-desc">Mastered the complete pipeline from raw data ingestion to polished interactive report delivery.</div></div>
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">Interactive Dashboard Creation</div><div class="outcome-desc">Built multi-page, fully interactive dashboards with real-time filtering and drill-through navigation.</div></div>
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">Strong DAX Foundation</div><div class="outcome-desc">Applied core DAX functions with understanding of measures vs. calculated columns for optimal performance.</div></div>
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">Data Storytelling Skills</div><div class="outcome-desc">Developed narrative-first dashboard design — presenting complex data in a logical, accessible flow.</div></div>
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">AI-Powered Insights</div><div class="outcome-desc">Enhanced reports with Power BI's native AI features for automated discovery and smart suggestions.</div></div>
    <div class="outcome-card"><div class="outcome-check">✔</div><div class="outcome-title">Business Intelligence Mindset</div><div class="outcome-desc">Gained experience in deriving and presenting data-driven decisions for real-world BI use cases.</div></div>
  </div>
</section>

<hr class="divider" />

<footer>
  <div class="footer-logo">Power BI Analytics Project</div>
  <p style="font-size:0.75rem;color:var(--muted);">End-to-End Data Analytics · Business Intelligence · Dashboard Storytelling</p>
  <div class="footer-tags">
    <span class="tag">Power BI</span><span class="tag">Data Analysis</span><span class="tag">DAX</span>
    <span class="tag">Data Visualization</span><span class="tag">Dashboard</span><span class="tag">Business Intelligence</span>
    <span class="tag">Power Query</span><span class="tag">Data Modeling</span><span class="tag">Analytics Project</span>
  </div>
</footer>

<script>
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); } });
  }, { threshold: 0.08 });
  reveals.forEach(r => observer.observe(r));

  function animateCount(el, target, suffix) {
    let start = 0;
    const step = target / 40;
    const timer = setInterval(() => {
      start += step;
      if (start >= target) { el.textContent = target + suffix; clearInterval(timer); return; }
      el.textContent = Math.floor(start) + suffix;
    }, 30);
  }

  const statsObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        document.querySelectorAll('.stat-value').forEach(v => {
          const txt = v.textContent;
          if (txt.includes('20M')) animateCount(v, 20, 'M+');
          else if (txt.includes('10')) animateCount(v, 10, '+');
          else if (txt.includes('5')) animateCount(v, 5, '+');
          else if (txt.includes('3')) animateCount(v, 3, '+');
        });
        statsObserver.disconnect();
      }
    });
  }, { threshold: 0.3 });
  statsObserver.observe(document.querySelector('.stats-bar'));
</script>
</body>
</html>
