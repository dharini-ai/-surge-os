<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>SURGE OS · The Operating System for SURGE</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    /* Cisco design palette */
    --blue: #00bceb;       /* Cisco Blue - primary accent */
    --blue-deep: #0073b8;  /* Cisco Hover / CTA */
    --navy: #0d274d;       /* Cisco Indigo - dark navy / headers / footers */
    --navy-deep: #091e3c;
    --navy-darker: #04132a;

    /* Status colors (used only for status indicators) */
    --status-green: #3d7a1f;
    --status-amber: #b06800;
    --status-red:   #c41a13;

    /* Legacy aliases — all mapped onto the Cisco palette so existing references stay valid */
    --teal: #00bceb;          /* primary accent → Cisco Blue */
    --teal-deep: #0073b8;     /* hover/secondary → Cisco Hover */
    --cyan: #00bceb;
    --cyan-deep: #0073b8;
    --cyan-bright: #4dd0eb;
    --gold: #0d274d;          /* was gold, now Cisco Indigo for differentiation in layered stack */
    --orange: #0073b8;        /* was orange, now Cisco Hover */
    --coral: #0d274d;         /* was coral, now Cisco Indigo (non-status accents) */
    --purple: #0073b8;        /* was purple, now Cisco Hover */

    /* Neutrals */
    --white: #ffffff;
    --off-white: #f7f7f7;
    --soft: #f7f7f7;
    --text: #0f172a;
    --text-soft: #334155;
    --text-muted: #5e6a7a;
    --text-faint: #8b95a3;
    --border: #e6e6e6;
    --border-strong: #cccccc;

    --shadow-sm: 0 2px 6px rgba(13,39,77,0.06);
    --shadow-md: 0 6px 18px rgba(13,39,77,0.08);
    --shadow-lg: 0 18px 40px rgba(13,39,77,0.10);
  }
  html, body {
    background: var(--white);
    color: var(--text);
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
    -webkit-font-smoothing: antialiased;
    line-height: 1.55;
  }
  h1, h2, h3, h4, h5 { font-weight: 800; letter-spacing: -0.025em; line-height: 1.1; color: var(--text); }

  /* ========= TOPBAR ========= */
  .topbar {
    position: sticky; top: 0; z-index: 50;
    background: rgba(255,255,255,0.96);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--border);
  }
  .topbar-inner {
    max-width: 1440px; margin: 0 auto; padding: 14px 36px;
    display: flex; align-items: center; justify-content: space-between; gap: 24px;
  }
  .brand { display: flex; align-items: center; gap: 12px; font-weight: 700; }
  .brand-mark {
    width: 40px; height: 40px; border-radius: 8px;
    background: linear-gradient(135deg, var(--teal), var(--cyan));
    color: var(--white);
    display: grid; place-items: center;
    font-weight: 900; font-size: 18px;
    position: relative;
  }
  .brand-text { font-size: 18px; color: var(--text); font-weight: 700; }
  .brand-text small { font-weight: 400; font-size: 11px; color: var(--text-muted); display: block; margin-top: 1px; letter-spacing: 0; }

  .tabs { display: flex; gap: 2px; flex-wrap: wrap; }
  .tab {
    padding: 10px 18px; border-radius: 0; cursor: pointer;
    color: var(--text-muted); font-size: 14px; font-weight: 500;
    transition: color .2s ease, border-color .2s ease;
    border: none; background: transparent; font-family: inherit;
    border-bottom: 2px solid transparent;
  }
  .tab:hover { color: var(--text); }
  .tab.active { color: var(--text); border-bottom-color: var(--teal); font-weight: 600; }

  .topbar-meta { display: flex; gap: 14px; align-items: center; }
  .topbar-btn {
    display: inline-flex; align-items: center; gap: 7px;
    padding: 7px 14px; border-radius: 6px;
    background: white; border: 1px solid var(--border);
    color: var(--text-muted); font: 600 12px 'Inter', sans-serif;
    cursor: pointer; transition: all .2s ease;
  }
  .topbar-btn:hover { color: var(--text); border-color: var(--text-faint); background: var(--soft); }
  .topbar-btn.active { background: var(--teal); color: white; border-color: var(--teal); }
  .pulse-dot { width: 8px; height: 8px; border-radius: 50%; background: #3d7a1f; box-shadow: 0 0 10px rgba(61,122,31,0.5); animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.45} }

  /* ========= PANELS ========= */
  .panel { display: none; animation: fadeIn .35s ease; }
  .panel.active { display: block; }
  @keyframes fadeIn { from{opacity:0; transform: translateY(6px)} to{opacity:1; transform:none} }

  .section { max-width: 1280px; margin: 0 auto; padding: 72px 36px; }
  .section.alt { background: var(--off-white); max-width: none; padding: 72px 36px; }
  .section.alt > .inner { max-width: 1280px; margin: 0 auto; }
  .section.dark { background: var(--navy); color: white; max-width: none; padding: 72px 36px; }
  .section.dark > .inner { max-width: 1280px; margin: 0 auto; }
  .section.dark h1, .section.dark h2, .section.dark h3, .section.dark h4 { color: white; }

  .eyebrow {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 12px; font-weight: 700; letter-spacing: 0.14em;
    text-transform: uppercase; color: var(--teal-deep);
    margin-bottom: 16px;
  }
  .eyebrow::before { content: ''; width: 24px; height: 2px; background: var(--teal); }
  .section.dark .eyebrow { color: var(--cyan); }
  .section.dark .eyebrow::before { background: var(--cyan); }
  .section-title { font-size: clamp(34px, 4.2vw, 52px); margin-bottom: 18px; font-weight: 800; letter-spacing: -0.035em; }
  .section-desc { font-size: 18px; color: var(--text-muted); max-width: 800px; line-height: 1.55; }
  .section.dark .section-desc { color: rgba(255,255,255,0.78); }

  .grad-text {
    background: linear-gradient(135deg, var(--teal) 0%, var(--cyan) 60%, var(--cyan-deep) 100%);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    display: inline-block;
  }

  /* ========= HERO ========= */
  .hero {
    background: linear-gradient(180deg, #ffffff 0%, var(--soft) 100%);
    border-bottom: 1px solid var(--border);
    position: relative; overflow: hidden;
  }
  .hero::before {
    content: ''; position: absolute; top: 0; right: -10%;
    width: 60%; height: 100%;
    background:
      radial-gradient(circle at 70% 30%, rgba(0,188,235,0.12), transparent 55%),
      radial-gradient(circle at 80% 70%, rgba(0,188,235,0.10), transparent 55%);
    pointer-events: none;
  }
  .hero-inner {
    position: relative; max-width: 1280px; margin: 0 auto;
    padding: 96px 36px 80px;
  }
  .hero-grid { display: grid; grid-template-columns: 1.3fr 1fr; gap: 60px; align-items: center; }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 6px 14px; border-radius: 999px;
    background: rgba(0,188,235,0.10); border: 1px solid rgba(0,188,235,0.30);
    font-size: 12px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase;
    color: var(--teal-deep); margin-bottom: 28px;
  }
  .hero-eyebrow .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--teal); }
  .hero-title {
    font-size: clamp(46px, 6vw, 84px);
    font-weight: 800; letter-spacing: -0.04em; line-height: 1.0;
    margin-bottom: 24px;
  }
  .hero-title .accent { color: var(--teal-deep); }
  .hero-sub {
    font-size: clamp(17px, 1.4vw, 21px);
    color: var(--text-muted); max-width: 620px; margin-bottom: 32px;
  }
  .hero-cta { display: flex; gap: 12px; flex-wrap: wrap; }
  .btn {
    padding: 14px 26px; border-radius: 6px; font-weight: 600;
    font: 600 15px 'Inter', sans-serif; cursor: pointer;
    border: 1px solid transparent; transition: all .2s ease;
    text-decoration: none; display: inline-flex; align-items: center; gap: 8px;
  }
  .btn::after { content: '→'; transition: transform .2s ease; }
  .btn:hover::after { transform: translateX(4px); }
  .btn-primary { background: var(--teal); color: white; }
  .btn-primary:hover { background: var(--teal-deep); }
  .btn-secondary { background: white; color: var(--text); border-color: var(--border-strong); }
  .btn-secondary:hover { border-color: var(--text); }

  .hero-card {
    background: var(--navy); color: white;
    border-radius: 10px; padding: 32px;
    position: relative; overflow: hidden;
    box-shadow: var(--shadow-lg);
  }
  .hero-card::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px;
    background: linear-gradient(90deg, var(--teal), var(--cyan));
  }
  .hero-card .hc-tag { font-size: 11px; font-weight: 800; letter-spacing: 0.18em; color: var(--cyan); text-transform: uppercase; margin-bottom: 16px; }
  .hero-card h3 { color: white; font-size: 22px; margin-bottom: 18px; }
  .hero-card .hc-stats { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 16px; padding-top: 18px; border-top: 1px solid rgba(255,255,255,0.10); }
  .hero-card .hc-stat .num { font-size: 28px; font-weight: 800; color: var(--cyan); letter-spacing: -0.02em; }
  .hero-card .hc-stat .lbl { font-size: 11px; color: rgba(255,255,255,0.60); font-weight: 500; margin-top: 2px; letter-spacing: 0.05em; }

  /* ========= QUICK REF TABLE ========= */
  .quick-ref {
    border: 1px solid var(--border); border-radius: 12px; overflow: hidden;
    background: white; box-shadow: var(--shadow-sm);
  }
  .qr-head, .qr-row { display: grid; grid-template-columns: 1.2fr 1fr; }
  .qr-head { background: var(--navy); }
  .qr-head .qr-col {
    padding: 16px 28px; font-size: 11px; font-weight: 800;
    letter-spacing: 0.20em; color: var(--cyan); text-transform: uppercase;
  }
  .qr-row { border-top: 1px solid var(--border); }
  .qr-row:nth-child(odd) { background: var(--soft); }
  .qr-row .qr-col { padding: 16px 28px; font-size: 15px; color: var(--text); }
  .qr-row .qr-col.tool b { font-weight: 700; }
  .qr-row .qr-col.value { color: var(--text-muted); font-style: italic; border-left: 1px solid var(--border); }

  /* ========= ARCHITECTURE STACK ========= */
  .os-architecture {
    background: linear-gradient(180deg, var(--navy) 0%, var(--navy-deep) 100%);
    border-radius: 14px;
    padding: 40px 44px;
    color: white;
    position: relative; overflow: hidden;
    box-shadow: var(--shadow-md);
  }
  .os-arch-head { display: flex; align-items: center; gap: 22px; margin-bottom: 32px; padding-bottom: 22px; border-bottom: 1px solid rgba(255,255,255,0.08); flex-wrap: wrap; }
  .os-arch-mark {
    width: 60px; height: 60px; border-radius: 12px;
    background: linear-gradient(135deg, var(--cyan), var(--teal));
    color: var(--navy);
    display: grid; place-items: center;
    font-weight: 900; font-size: 24px;
    box-shadow: 0 12px 30px rgba(0,188,235,0.25);
  }
  .os-arch-title { font-size: 24px; font-weight: 800; color: white; }
  .os-arch-sub { font-size: 13px; color: rgba(255,255,255,0.65); margin-top: 4px; }
  .os-arch-pill {
    margin-left: auto;
    padding: 7px 14px; border-radius: 999px;
    background: rgba(0,188,235,0.10); border: 1px solid rgba(0,188,235,0.40);
    color: var(--cyan); font-size: 11px; font-weight: 800; letter-spacing: 0.18em;
    text-transform: uppercase;
  }

  .os-stack { display: flex; flex-direction: column; gap: 14px; }
  .os-layer {
    display: grid; grid-template-columns: 200px 1fr;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 12px; overflow: hidden;
    transition: all .25s ease;
  }
  .os-layer:hover { border-color: rgba(0,188,235,0.40); background: rgba(255,255,255,0.05); }
  .os-layer-label {
    padding: 22px 24px;
    background: rgba(0,0,0,0.20);
    border-right: 1px solid rgba(255,255,255,0.06);
    display: flex; flex-direction: column; justify-content: center;
  }
  .os-layer-label .ll-tag {
    font-size: 10px; font-weight: 800; letter-spacing: 0.20em;
    color: var(--cyan); text-transform: uppercase; margin-bottom: 6px;
  }
  .os-layer.ops .ll-tag { color: #ffffff; }
  .os-layer.found .ll-tag { color: var(--blue-deep); }
  .os-layer-label .ll-name { font-size: 17px; font-weight: 800; color: white; }
  .os-layer-label .ll-desc { font-size: 11px; color: rgba(255,255,255,0.55); margin-top: 4px; line-height: 1.4; }
  .os-layer-tools { display: grid; grid-template-columns: 1fr 1fr; gap: 1px; background: rgba(255,255,255,0.06); }
  .os-tool {
    padding: 22px 26px;
    background: linear-gradient(135deg, rgba(13,39,77,0.50), rgba(5,24,56,0.30));
    display: grid; grid-template-columns: 52px 1fr; gap: 18px; align-items: center;
    transition: all .2s ease;
  }
  .os-tool:hover { background: linear-gradient(135deg, rgba(0,188,235,0.10), rgba(13,39,77,0.30)); }
  .os-tool .ot-icon {
    width: 52px; height: 52px; border-radius: 11px;
    background: rgba(0,188,235,0.10); border: 1px solid rgba(0,188,235,0.30);
    display: grid; place-items: center; color: var(--cyan);
  }
  .os-layer.ops .os-tool .ot-icon { background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.30); color: #ffffff; }
  .os-layer.found .os-tool .ot-icon { background: rgba(0,115,184,0.18); border-color: rgba(0,115,184,0.45); color: var(--blue-deep); }
  .os-tool .ot-icon svg { width: 26px; height: 26px; }
  .os-tool .ot-name { font-size: 17px; font-weight: 800; color: white; line-height: 1.2; }
  .os-tool .ot-value { font-size: 12px; color: var(--cyan); font-weight: 600; margin-top: 3px; letter-spacing: 0.04em; }
  .os-layer.ops .os-tool .ot-value { color: rgba(255,255,255,0.85); }
  .os-layer.found .os-tool .ot-value { color: var(--blue-deep); }

  .os-arch-flow {
    margin-top: 28px; padding-top: 22px; border-top: 1px solid rgba(255,255,255,0.08);
    display: flex; align-items: center; gap: 14px; flex-wrap: wrap;
    font-size: 13px; color: rgba(255,255,255,0.65);
  }
  .os-arch-flow .of-arrow { color: var(--cyan); font-weight: 700; font-size: 18px; }
  .os-arch-flow strong { color: white; font-weight: 700; }
  .os-arch-flow .of-pill {
    padding: 4px 12px; border-radius: 4px;
    background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.10);
    font-weight: 700; letter-spacing: 0.06em; font-size: 11px;
    color: rgba(255,255,255,0.85); text-transform: uppercase;
  }

  /* ========= TOOL DEEP-DIVE CARDS ========= */
  .tools-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 22px; margin-top: 36px; }
  .tool-card {
    padding: 32px; border-radius: 14px;
    background: white; border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
    transition: all .25s ease;
    position: relative; overflow: hidden;
    display: flex; flex-direction: column;
  }
  .tool-card:hover { box-shadow: var(--shadow-md); transform: translateY(-2px); border-color: var(--teal); }
  .tool-card::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px;
    background: var(--teal);
  }
  .tool-card .tc-head {
    display: flex; align-items: flex-start; gap: 18px;
    padding-bottom: 18px; border-bottom: 1px solid var(--border); margin-bottom: 18px;
  }
  .tool-card .tc-icon-big {
    width: 56px; height: 56px; border-radius: 12px;
    background: rgba(0,188,235,0.10); border: 1px solid rgba(0,188,235,0.30);
    color: var(--teal); display: grid; place-items: center; flex-shrink: 0;
  }
  .tool-card .tc-icon-big svg { width: 30px; height: 30px; }
  .tool-card .tc-num {
    font-size: 11px; font-weight: 800; letter-spacing: 0.18em;
    color: var(--text-faint); text-transform: uppercase; margin-bottom: 4px;
  }
  .tool-card .tc-name { font-size: 26px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }

  /* Launching-soon badge · used on tools not yet live */
  .tool-card .tc-head { position: relative; }
  .tc-soon {
    position: absolute; top: 0; right: 0;
    display: inline-flex; align-items: center; gap: 6px;
    padding: 5px 10px 5px 8px; border-radius: 4px;
    background: rgba(176,104,0,0.10); border: 1px solid rgba(176,104,0,0.40);
    color: var(--status-amber);
    font-size: 10px; font-weight: 800; letter-spacing: 0.16em;
    text-transform: uppercase; line-height: 1;
    font-family: inherit;
  }
  .tc-soon::before {
    content: ''; width: 6px; height: 6px; border-radius: 50%;
    background: var(--status-amber);
    box-shadow: 0 0 8px rgba(176,104,0,0.5);
  }
  .tool-card.is-soon { position: relative; }
  .tool-card.is-soon::before { background: var(--status-amber); opacity: 0.85; }
  /* Inline (in lists / rows) badge */
  .soon-pill {
    display: inline-flex; align-items: center; gap: 5px;
    padding: 2px 7px; border-radius: 3px;
    background: rgba(176,104,0,0.10); border: 1px solid rgba(176,104,0,0.35);
    color: var(--status-amber);
    font-size: 9px; font-weight: 800; letter-spacing: 0.14em;
    text-transform: uppercase; line-height: 1.2;
    margin-left: 8px; vertical-align: middle;
  }
  .tool-card .tc-value { font-size: 13px; color: var(--teal-deep); font-style: italic; font-weight: 600; margin-top: 2px; }
  .tool-card .tc-body { font-size: 14px; color: var(--text-muted); margin-bottom: 18px; line-height: 1.55; }
  .tool-card ul.tc-features { list-style: none; margin-bottom: 22px; }
  .tool-card ul.tc-features li {
    padding: 7px 0 7px 22px; position: relative;
    font-size: 13px; color: var(--text-soft); line-height: 1.5;
  }
  .tool-card ul.tc-features li::before {
    content: ''; position: absolute; left: 0; top: 12px;
    width: 14px; height: 2px; background: var(--teal);
  }
  .tool-card .tc-meta {
    display: grid; grid-template-columns: 1fr 1fr; gap: 12px;
    padding: 14px; background: var(--soft); border-radius: 8px;
    margin-bottom: 18px;
  }
  .tool-card .tc-meta-item { font-size: 11px; color: var(--text-muted); font-weight: 600; }
  .tool-card .tc-meta-item strong { display: block; color: var(--text); font-weight: 800; font-size: 13px; margin-bottom: 2px; }
  .tool-card .tc-kpi {
    padding: 14px 18px; background: linear-gradient(135deg, rgba(0,188,235,0.08), rgba(0,188,235,0.05));
    border-left: 3px solid var(--teal); border-radius: 0 8px 8px 0;
    font-size: 13px; color: var(--text); margin-bottom: 20px;
  }
  .tool-card .tc-kpi strong { color: var(--teal-deep); font-weight: 700; }
  .tool-card .tc-link {
    margin-top: auto;
    display: inline-flex; align-items: center; gap: 8px; justify-content: center;
    padding: 12px 20px; border-radius: 6px;
    background: var(--teal); color: white;
    text-decoration: none; font-weight: 700; font-size: 14px; letter-spacing: 0.02em;
    transition: all .2s ease;
  }
  .tool-card .tc-link:hover { background: var(--teal-deep); transform: translateY(-1px); }
  .tool-card .tc-link::after { content: '→'; transition: transform .15s ease; }
  .tool-card .tc-link:hover::after { transform: translateX(4px); }

  /* ========= ROLE CARDS (Tab 3) ========= */
  .role-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 22px; margin-top: 36px; }
  .role-card {
    padding: 32px; border-radius: 14px;
    background: white; border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
    display: flex; flex-direction: column;
  }
  .role-card .rc-head {
    display: flex; align-items: center; gap: 16px;
    padding-bottom: 18px; border-bottom: 1px solid var(--border); margin-bottom: 22px;
  }
  .role-card .rc-icon {
    width: 50px; height: 50px; border-radius: 10px;
    background: var(--navy); color: var(--cyan);
    display: grid; place-items: center;
    font-weight: 900; font-size: 22px;
  }
  .role-card .rc-tribe { font-size: 11px; font-weight: 800; letter-spacing: 0.16em; color: var(--text-muted); text-transform: uppercase; }
  .role-card .rc-name { font-size: 22px; font-weight: 800; color: var(--text); }
  .role-card .rc-daily {
    margin-bottom: 18px;
  }
  .role-card .rc-daily-h {
    font-size: 10px; font-weight: 800; letter-spacing: 0.18em;
    color: var(--teal-deep); text-transform: uppercase; margin-bottom: 12px;
  }
  .role-card .rc-tools { display: flex; flex-wrap: wrap; gap: 6px; }
  .role-card .rc-tool {
    padding: 5px 10px; border-radius: 4px;
    background: var(--soft); border: 1px solid var(--border);
    font-size: 11px; font-weight: 600; color: var(--text);
  }
  .role-card .rc-tool.daily { background: rgba(0,188,235,0.10); border-color: rgba(0,188,235,0.35); color: var(--blue-deep); }
  .role-card .rc-tool.weekly { background: rgba(0,115,184,0.10); border-color: rgba(0,115,184,0.35); color: var(--blue-deep); }
  .role-card .rc-tool.per-deal { background: rgba(13,39,77,0.08); border-color: rgba(13,39,77,0.30); color: var(--navy); }
  .role-card .rc-empower {
    background: var(--soft); padding: 16px; border-radius: 8px;
    border-left: 3px solid var(--teal);
    font-size: 13px; color: var(--text); line-height: 1.55; font-style: italic;
  }
  .role-card .rc-empower strong { color: var(--teal-deep); font-style: normal; }

  /* ROLE LINK CARDS (Execution tab) */
  .role-link-card {
    display: flex; flex-direction: column;
    padding: 24px 22px 20px;
    background: var(--white);
    border: 1px solid var(--border);
    border-left: 3px solid var(--blue);
    border-radius: 0 10px 10px 0;
    text-decoration: none; color: inherit;
    transition: box-shadow .22s ease, transform .22s ease, border-color .22s ease;
    cursor: pointer;
    position: relative;
    overflow: hidden;
  }
  .role-link-card:hover {
    box-shadow: var(--shadow-md);
    transform: translateY(-2px);
    border-left-color: var(--blue-deep);
  }
  .role-link-card .rlc-num {
    font-size: 10px; font-weight: 800; letter-spacing: 0.18em;
    color: var(--blue-deep); text-transform: uppercase; margin-bottom: 10px;
  }
  .role-link-card .rlc-name {
    font-size: 19px; font-weight: 800; color: var(--text); line-height: 1.2;
    margin-bottom: 4px;
  }
  .role-link-card .rlc-role {
    font-size: 13px; font-weight: 600; color: var(--navy);
    margin-bottom: 14px;
  }
  .role-link-card .rlc-mission {
    font-size: 13px; color: var(--text-soft); line-height: 1.55;
    flex: 1; margin-bottom: 16px;
  }
  .role-link-card .rlc-cta {
    font-size: 11px; font-weight: 700; letter-spacing: 0.08em;
    color: var(--blue-deep); text-transform: uppercase;
    border-top: 1px solid var(--border); padding-top: 12px;
    transition: color .22s ease;
  }
  .role-link-card:hover .rlc-cta { color: var(--navy); }

  /* Empowerment principles */
  .principles {
    margin-top: 56px;
    background: var(--navy); color: white;
    border-radius: 14px; padding: 40px;
  }
  .principles h3 { font-size: 24px; color: white; margin-bottom: 22px; }
  .principles-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
  .principle {
    padding: 22px; background: rgba(255,255,255,0.04);
    border-radius: 8px; border: 1px solid rgba(255,255,255,0.08);
    border-left: 3px solid var(--cyan);
  }
  .principle .p-num { font-size: 11px; font-weight: 800; letter-spacing: 0.18em; color: var(--cyan); margin-bottom: 10px; }
  .principle h4 { font-size: 17px; color: white; margin-bottom: 8px; }
  .principle p { font-size: 13px; color: rgba(255,255,255,0.70); line-height: 1.5; }

  /* ========= ROLLOUT (Tab 4) ========= */
  .phase-timeline {
    background: white; border: 1px solid var(--border); border-radius: 14px;
    padding: 32px; box-shadow: var(--shadow-sm); margin-top: 36px;
    overflow-x: auto;
  }
  .phase-row { display: grid; grid-template-columns: 160px repeat(4, 1fr); gap: 6px; min-width: 1100px; }
  .phase-row.head .ph-cell {
    padding: 14px; text-align: center;
    font-size: 12px; font-weight: 800; letter-spacing: 0.16em;
    color: var(--text); text-transform: uppercase;
  }
  .phase-row.head .ph-cell.q1 { background: rgba(0,188,235,0.10); color: var(--blue-deep); }
  .phase-row.head .ph-cell.q2 { background: rgba(0,115,184,0.10); color: var(--blue-deep); }
  .phase-row.head .ph-cell.q3 { background: rgba(13,39,77,0.08);  color: var(--navy); }
  .phase-row.head .ph-cell.q4 { background: rgba(13,39,77,0.14);  color: var(--navy); }
  .phase-row.tool {
    border-top: 1px solid var(--border);
    align-items: stretch;
  }
  .phase-row.tool .ph-name {
    padding: 16px 14px;
    font-size: 13px; font-weight: 700;
    background: var(--soft); border-left: 3px solid var(--teal);
    display: flex; align-items: center;
  }
  .phase-row.tool .ph-cell {
    padding: 14px;
    font-size: 12px; color: var(--text-soft); line-height: 1.45;
    background: white; border-left: 1px solid var(--border);
  }
  .phase-row.tool .ph-cell.milestone {
    background: linear-gradient(180deg, rgba(0,188,235,0.04), transparent 80%);
    border-left: 2px solid var(--teal);
  }
  .phase-row.tool .ph-cell.milestone strong { color: var(--teal-deep); display: block; font-weight: 700; font-size: 13px; margin-bottom: 3px; }

  /* Adoption gates */
  .gates-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px;
    margin-top: 36px;
  }
  .gate-card {
    padding: 26px; border-radius: 10px;
    background: white; border: 1px solid var(--border);
    border-left: 4px solid var(--teal);
    box-shadow: var(--shadow-sm);
  }
  .gate-card .g-tool {
    font-size: 11px; font-weight: 800; letter-spacing: 0.16em;
    color: var(--teal-deep); text-transform: uppercase; margin-bottom: 8px;
  }
  .gate-card h4 { font-size: 18px; margin-bottom: 10px; line-height: 1.3; }
  .gate-card .g-metric {
    font-size: 28px; font-weight: 900; color: var(--text); letter-spacing: -0.02em; line-height: 1.0;
    margin: 12px 0 6px;
  }
  .gate-card .g-metric .accent { color: var(--teal); }
  .gate-card .g-detail { font-size: 13px; color: var(--text-muted); line-height: 1.5; }

  /* Champions */
  .champions-band {
    margin-top: 56px;
    background: linear-gradient(135deg, rgba(0,188,235,0.06), rgba(0,188,235,0.06));
    border: 1px solid rgba(0,188,235,0.20);
    border-radius: 14px; padding: 32px;
  }
  .champions-band h3 { color: var(--teal-deep); margin-bottom: 14px; font-size: 22px; }
  .champions-band p { color: var(--text-soft); font-size: 14px; line-height: 1.6; max-width: 880px; }
  .champions-list { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 22px; }
  .champ {
    padding: 16px 18px; background: white; border-radius: 8px; border: 1px solid var(--border);
    display: grid; grid-template-columns: 36px 1fr; gap: 12px; align-items: center;
  }
  .champ .ch-num { width: 36px; height: 36px; border-radius: 50%; background: var(--teal); color: white; display: grid; place-items: center; font-weight: 800; font-size: 14px; }
  .champ-detail { font-size: 12px; color: var(--text-muted); line-height: 1.4; }
  .champ-detail strong { display: block; font-size: 14px; color: var(--text); font-weight: 700; }

  /* Daily flow visual */
  .daily-flow {
    background: linear-gradient(180deg, var(--navy) 0%, var(--navy-deep) 100%);
    color: white; border-radius: 12px; padding: 32px;
    margin-top: 32px;
  }
  .daily-flow h4 { color: white; font-size: 18px; margin-bottom: 6px; }
  .daily-flow p { color: rgba(255,255,255,0.65); font-size: 13px; margin-bottom: 22px; }
  .flow-steps { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; }
  .flow-step {
    padding: 18px; background: rgba(255,255,255,0.05); border-radius: 8px;
    border: 1px solid rgba(255,255,255,0.10); position: relative;
  }
  .flow-step .fs-time { font-size: 10px; font-weight: 800; letter-spacing: 0.16em; color: var(--cyan); text-transform: uppercase; margin-bottom: 8px; }
  .flow-step .fs-tool { font-size: 14px; font-weight: 800; color: white; margin-bottom: 4px; }
  .flow-step .fs-action { font-size: 11px; color: rgba(255,255,255,0.68); line-height: 1.4; }

  /* Edit mode */
  body.edit-mode .panel .is-editable {
    outline: 1px dashed transparent;
    transition: outline-color .2s ease, background .2s ease;
    border-radius: 3px; cursor: text;
  }
  body.edit-mode .panel .is-editable:hover { outline-color: rgba(0,188,235,0.55); background: rgba(0,188,235,0.04); }
  body.edit-mode .panel .is-editable:focus { outline: 1px solid var(--teal); background: rgba(0,188,235,0.08); box-shadow: 0 0 0 3px rgba(0,188,235,0.18); }
  body.edit-mode .panel .is-editable.edited { outline-color: rgba(176,104,0,0.65); }
  .edit-banner {
    position: fixed; top: 0; left: 0; right: 0;
    padding: 8px 24px;
    background: var(--teal); color: white;
    font-size: 12px; font-weight: 700; letter-spacing: 0.10em;
    text-align: center; z-index: 200;
    display: none; transform: translateY(-100%);
    transition: transform .25s ease;
  }
  .edit-banner.show { display: block; transform: none; }
  .edit-banner .eb-btn {
    background: var(--navy); color: white; border: none;
    padding: 4px 12px; border-radius: 4px; margin-left: 14px;
    font: 700 11px 'Inter', sans-serif; cursor: pointer;
  }
  .save-toast {
    position: fixed; bottom: 24px; right: 24px;
    padding: 10px 18px; border-radius: 8px;
    background: var(--navy); color: white;
    font-size: 13px; font-weight: 600;
    display: flex; align-items: center; gap: 10px;
    z-index: 220;
    box-shadow: var(--shadow-lg);
    border: 1px solid rgba(0,188,235,0.40);
    opacity: 0; transform: translateY(10px);
    transition: opacity .25s ease, transform .25s ease;
    pointer-events: none;
  }
  .save-toast.show { opacity: 1; transform: none; }
  .save-toast .st-icon { width: 20px; height: 20px; border-radius: 50%; background: var(--teal); display: grid; place-items: center; font-weight: 800; font-size: 12px; }

  /* ============ PRESENT MODE · fullscreen ============ */
  body.presenting { background: var(--white); }
  body.presenting .topbar { background: var(--white); border-bottom: 1px solid var(--border); }
  body.presenting #editToggle,
  body.presenting .topbar-meta .pulse-dot,
  body.presenting .topbar-meta > span:last-child,
  body.presenting .footer { display: none; }
  body.presenting .topbar-inner { padding: 10px 36px; }
  body.presenting .section,
  body.presenting .section.alt > .inner,
  body.presenting .section.dark > .inner { padding-top: 48px; padding-bottom: 48px; }
  body.presenting .tab { font-size: 15px; padding: 12px 22px; }
  body.presenting .hero-title { font-size: clamp(40px, 4.5vw, 64px); }
  body.presenting .section-title { font-size: clamp(32px, 3.8vw, 52px); }
  body.presenting #presentToggle {
    background: var(--blue); color: white; border-color: var(--blue);
  }

  /* Footer */
  .footer {
    padding: 48px 36px; text-align: center;
    border-top: 1px solid var(--border); background: var(--soft);
    color: var(--text-muted); font-size: 13px;
  }
  .footer .fbig { font-weight: 800; font-size: 20px; color: var(--text); margin-bottom: 8px; }

  @media (max-width: 1000px) {
    .hero-grid { grid-template-columns: 1fr; }
    .tools-grid, .role-grid, .gates-grid, .principles-grid, .champions-list { grid-template-columns: 1fr; }
    #execution .section > div[style*="grid-template-columns: repeat(3"] { grid-template-columns: 1fr 1fr !important; }
    .os-layer { grid-template-columns: 1fr; }
    .os-layer-tools { grid-template-columns: 1fr; }
    .flow-steps { grid-template-columns: 1fr; }
  }
  @media (max-width: 680px) {
    #execution .section > div[style*="grid-template-columns: repeat(3"] { grid-template-columns: 1fr !important; }
  }
</style>

<style>
  #overview, #roles, #execution, #rollout { display: none !important; }
  #tools { display: block !important; }
</style>
</head>
<body>

<!-- ================= TOPBAR ================= -->
<header class="topbar">
  <div class="topbar-inner">
    <div class="brand">
      <div class="brand-mark">OS</div>
      <div class="brand-text">SURGE OS<small>The operating system for SURGE</small></div>
    </div>
    <nav class="tabs" id="tabs">
      <button class="tab active" data-tab="tools">The 7 Tools</button>
    </nav>
    <div class="topbar-meta">
      <button class="topbar-btn" id="presentToggle" title="Present · fullscreen (F)">⛶ Present</button>
      <button class="topbar-btn" id="editToggle" title="Edit mode">✎ Edit</button>
      <span class="pulse-dot"></span><span style="font-size: 12px; color: var(--text-muted); font-weight: 600;">v 1.0 · LIVE</span>
    </div>
  </div>
</header>

<!-- ================= EDIT BANNER ================= -->
<div class="edit-banner" id="editBanner">
  <span>EDIT MODE · click any text to edit · changes auto-save to this browser</span>
  <button class="eb-btn" id="editDone">Done editing</button>
  <button class="eb-btn" id="editReset" style="background: var(--status-red); margin-left: 8px;">Reset all edits</button>
</div>
<div class="save-toast" id="saveToast">
  <span class="st-icon">✓</span>
  <span>Saved to this browser</span>
</div>

<!-- ================= TAB 1 · WHAT IS SURGE OS ================= -->
<section class="panel" id="overview">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-inner">
      <div class="hero-grid">
        <div>
          <div class="hero-eyebrow"><span class="dot"></span>SURGE · OPERATING SYSTEM · v 1.0</div>
          <h1 class="hero-title">The operating system <span class="accent">that runs SURGE.</span></h1>
          <p class="hero-sub">Seven tools. Three product layers. One accountability layer. SURGE OS is how every team member sells, executes, partners, trains, proposes, and serves — wired into a single nervous system, with a named operator behind every KPI.</p>
          <div class="hero-cta">
            <button class="btn btn-primary" onclick="goTab('tools')">See the 7 tools</button>
            <button class="btn btn-secondary" onclick="goTab('roles')">For your role</button>
          </div>
        </div>

        <div class="hero-card">
          <div class="hc-tag">THE STACK · AT A GLANCE</div>
          <h3>What runs on SURGE OS</h3>
          <div style="display: flex; flex-direction: column; gap: 10px;">
            <div style="padding: 12px 14px; background: rgba(0,188,235,0.10); border-left: 3px solid var(--cyan); border-radius: 6px;">
              <div style="font-size: 11px; font-weight: 800; color: var(--cyan); letter-spacing: 0.16em;">LAYER 3 · CUSTOMER</div>
              <div style="font-size: 13px; color: white; margin-top: 4px;">Client Hub · Proposal Builder</div>
            </div>
            <div style="padding: 12px 14px; background: rgba(255,255,255,0.06); border-left: 3px solid #ffffff; border-radius: 6px;">
              <div style="font-size: 11px; font-weight: 800; color: #ffffff; letter-spacing: 0.16em;">LAYER 2 · REVENUE</div>
              <div style="font-size: 13px; color: white; margin-top: 4px;">Wollem AI · Task Manager</div>
            </div>
            <div style="padding: 12px 14px; background: rgba(0,115,184,0.18); border-left: 3px solid var(--blue-deep); border-radius: 6px;">
              <div style="font-size: 11px; font-weight: 800; color: var(--blue-deep); letter-spacing: 0.16em;">LAYER 1 · FOUNDATION</div>
              <div style="font-size: 13px; color: white; margin-top: 4px;">Partner Engagement · Surge Enabler</div>
            </div>
          </div>
          <div class="hc-stats">
            <div class="hc-stat"><div class="num">6</div><div class="lbl">Tools</div></div>
            <div class="hc-stat"><div class="num">3</div><div class="lbl">Layers</div></div>
            <div class="hc-stat"><div class="num">100<small style="font-size: 0.6em;">%</small></div><div class="lbl">Target Adoption</div></div>
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- WHY WE BUILT IT -->
  <div class="section">
    <div class="eyebrow">WHY SURGE OS EXISTS</div>
    <h2 class="section-title">Strategy lives or dies <span class="grad-text">in the operating system.</span></h2>
    <p class="section-desc">Most LOBs publish a strategy deck in March and discover by September that three functions have drifted. The strategy was rarely wrong — the operating system that ran it was. SURGE OS is the operating system we install the same week SURGE launches, so drift has nowhere to land.</p>

    <div style="margin-top: 40px; display: grid; grid-template-columns: 1fr 1fr; gap: 24px;">
      <div style="padding: 28px; background: white; border: 1px solid var(--border); border-radius: 10px;">
        <div style="font-size: 11px; font-weight: 800; color: var(--status-red); letter-spacing: 0.18em; margin-bottom: 12px;">WITHOUT AN OS</div>
        <ul style="list-style: none;">
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Sales runs on memory and spreadsheets
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Partners are vendors, not co-sellers
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Proposals are PDFs, written from scratch every time
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Customer health invisible until escalation
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Training is ad-hoc; certs miss deadlines
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text-soft); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--status-red);"></span>
            Drift visible only at quarter-end
          </li>
        </ul>
      </div>

      <div style="padding: 28px; background: linear-gradient(135deg, rgba(0,188,235,0.04), white); border: 1px solid var(--teal); border-radius: 10px;">
        <div style="font-size: 11px; font-weight: 800; color: var(--teal-deep); letter-spacing: 0.18em; margin-bottom: 12px;">WITH SURGE OS</div>
        <ul style="list-style: none;">
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Wollem AI</strong> runs every customer meeting
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Partner Engagement</strong> turns vendors into co-sellers
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Proposal Builder</strong> assembles interactive proposals from templates
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Client Hub</strong> shows customer health in real time
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Surge Enabler</strong> tracks every certification on cadence
          </li>
          <li style="padding: 8px 0 8px 18px; position: relative; font-size: 14px; color: var(--text); line-height: 1.55;">
            <span style="position: absolute; left: 0; top: 14px; width: 10px; height: 2px; background: var(--teal);"></span>
            <strong>Task Manager</strong> publishes Friday by Friday — drift visible by Tuesday
          </li>
        </ul>
      </div>
    </div>
  </div>

  <!-- THE ARCHITECTURE -->
  <div class="section alt">
    <div class="inner">
      <div class="eyebrow">THE ARCHITECTURE</div>
      <h2 class="section-title">Seven tools. Three layers. <span class="grad-text">One stack.</span></h2>
      <p class="section-desc">Each tool earns its place by delivering one clear outcome. The layers reflect how outcomes build on each other — capability at the foundation, revenue execution in the middle, customer engagement at the top.</p>

      <div class="os-architecture" style="margin-top: 36px;">
        <div class="os-arch-head">
          <div class="os-arch-mark">S</div>
          <div>
            <div class="os-arch-title">SURGE Operating System</div>
            <div class="os-arch-sub">Three product layers · Seven tools · One accountability layer</div>
          </div>
          <div class="os-arch-pill">v 1.0 · LIVE</div>
        </div>

        <div class="os-stack">
          <!-- Layer 3 -->
          <div class="os-layer">
            <div class="os-layer-label">
              <div class="ll-tag">Layer 3 · Customer</div>
              <div class="ll-name">Serve &amp; Engage</div>
              <div class="ll-desc">Where the deal becomes a relationship</div>
            </div>
            <div class="os-layer-tools">
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg></div>
                <div><div class="ot-name">Client Hub</div><div class="ot-value">Customer engagement</div></div>
              </div>
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg></div>
                <div><div class="ot-name">Proposal Builder</div><div class="ot-value">Interactive proposal</div></div>
              </div>
            </div>
          </div>
          <!-- Layer 2 -->
          <div class="os-layer ops">
            <div class="os-layer-label">
              <div class="ll-tag">Layer 2 · Revenue</div>
              <div class="ll-name">Sell &amp; Execute</div>
              <div class="ll-desc">The daily heartbeat of the LOB</div>
            </div>
            <div class="os-layer-tools">
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg></div>
                <div><div class="ot-name">Wollem AI</div><div class="ot-value">Your revenue agent</div></div>
              </div>
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 11 12 14 22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg></div>
                <div><div class="ot-name">Task Manager</div><div class="ot-value">Daily priorities</div></div>
              </div>
            </div>
          </div>
          <!-- Layer 1 -->
          <div class="os-layer found">
            <div class="os-layer-label">
              <div class="ll-tag">Layer 1 · Foundation</div>
              <div class="ll-name">Learn &amp; Align</div>
              <div class="ll-desc">Capability and partner alignment</div>
            </div>
            <div class="os-layer-tools">
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg></div>
                <div><div class="ot-name">Partner Engagement</div><div class="ot-value">Alliance workspace</div></div>
              </div>
              <div class="os-tool">
                <div class="ot-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c0 2 4 3 6 3s6-1 6-3v-5"/></svg></div>
                <div><div class="ot-name">Surge Enabler</div><div class="ot-value">Training platform</div></div>
              </div>
            </div>
          </div>
        </div>

        <div class="os-arch-flow">
          <span class="of-pill">Daily Flow</span>
          <span><strong>Surge Enabler</strong> builds skill</span>
          <span class="of-arrow">→</span>
          <span><strong>Partner Engagement</strong> sources opportunity</span>
          <span class="of-arrow">→</span>
          <span><strong>Wollem AI</strong> + <strong>Task Manager</strong> work the deal</span>
          <span class="of-arrow">→</span>
          <span><strong>Proposal Builder</strong> closes it</span>
          <span class="of-arrow">→</span>
          <span><strong>Client Hub</strong> retains and grows</span>
        </div>
      </div>
    </div>
  </div>

  <!-- WE RUN ON OUR OWN STACK -->
  <div class="section dark">
    <div class="inner">
      <div class="eyebrow">OPERATIONAL CREDIBILITY</div>
      <h2 class="section-title">We run on <span style="color: var(--teal);">our own stack.</span></h2>
      <p class="section-desc">That is the credibility statement when a Scale-book prospect asks &ldquo;how do you actually deliver?&rdquo;</p>
      <div style="margin-top: 36px; display: flex; flex-direction: column; gap: 18px; max-width: 1000px;">
        <div style="display:flex; align-items:center; gap:18px;">
          <div style="width:12px; height:12px; border-radius:50%; background: var(--teal);"></div>
          <p style="font-size: 17px; color: white; margin: 0;">We sell Managed Services — so we run on Managed Services.</p>
        </div>
        <div style="display:flex; align-items:center; gap:18px;">
          <div style="width:12px; height:12px; border-radius:50%; background: var(--teal);"></div>
          <p style="font-size: 17px; color: white; margin: 0;">We sell Cisco Webex — so we communicate on Webex.</p>
        </div>
        <div style="display:flex; align-items:center; gap:18px;">
          <div style="width:12px; height:12px; border-radius:50%; background: var(--teal);"></div>
          <p style="font-size: 17px; color: white; margin: 0;">We sell sales intelligence — so every rep uses Wollem.</p>
        </div>
      </div>
    </div>
  </div>

</section>

<!-- ================= TAB 2 · THE 7 TOOLS ================= -->
<section class="panel active" id="tools">

  <div class="section">
    <div class="eyebrow">THE 7 SURGE OS TOOLS</div>
    <h2 class="section-title">Each tool. <span class="grad-text">One clear value.</span></h2>
    <p class="section-desc">Every tool maps to a single outcome. Click any tool below to open its product page — full feature reference, training, and support.</p>

    <!-- Quick Reference Table -->
    <div class="quick-ref" style="margin-top: 36px;">
      <div class="qr-head">
        <div class="qr-col">Tool</div>
        <div class="qr-col" style="border-left: 1px solid rgba(255,255,255,0.10);">Value</div>
      </div>
      <div class="qr-row"><div class="qr-col tool"><b>Wollem AI</b><span class="soon-pill">Launching Soon</span></div><div class="qr-col value">Your revenue agent</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Task Manager</b></div><div class="qr-col value">Daily priorities</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Partner Engagement Platform</b></div><div class="qr-col value">Alliance workspace</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Surge Enabler</b></div><div class="qr-col value">Training platform</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Proposal Builder</b><span class="soon-pill">Launching Soon</span></div><div class="qr-col value">Interactive proposal</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Client Hub</b><span class="soon-pill">Launching Soon</span></div><div class="qr-col value">Customer engagement</div></div>
      <div class="qr-row"><div class="qr-col tool"><b>Role Cards</b></div><div class="qr-col value">The human OS &middot; one playbook per operator</div></div>
    </div>

    <!-- 6 Tool Deep Dive Cards -->
    <div class="tools-grid">

      <!-- Wollem AI -->
      <div class="tool-card is-soon">
        <div class="tc-head">
          <span class="tc-soon">Launching Soon</span>
          <div class="tc-icon-big"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg></div>
          <div>
            <div class="tc-num">TOOL 01 · LAYER 2 · REVENUE</div>
            <div class="tc-name">Wollem AI</div>
            <div class="tc-value">Your revenue agent</div>
          </div>
        </div>
        <p class="tc-body">The intelligence layer that runs every customer conversation. Pre-meeting briefs, live transcription, auto-summaries, pipeline visibility, and rep coaching signals — all in one agent every rep uses every day.</p>
        <ul class="tc-features">
          <li>Pre-meeting briefs · AI-pulled account context</li>
          <li>Live meeting intelligence · real-time transcription</li>
          <li>Auto-summaries, action items, CRM updates without manual data entry</li>
          <li>Pipeline visibility · forecast accuracy · rep activity scoring</li>
          <li>Coaching signals delivered weekly to managers</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>All Sales + Leadership</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Daily · per meeting</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> ≥80 activity score per rep · ≥90% forecast accuracy</div>

        <!-- Pre / Post adoption pattern -->
        <div style="margin-top: 16px; padding: 16px 18px; background: var(--soft); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: 0 8px 8px 0;">
          <div style="font-size: 10px; font-weight: 800; letter-spacing: 0.18em; color: var(--blue-deep); text-transform: uppercase; margin-bottom: 8px;">Adoption pattern · Pre-assessment &rarr; Post-report</div>
          <div style="font-size: 13px; color: var(--text-soft); line-height: 1.55; margin-bottom: 12px;">
            Every Wollem rollout starts with a <strong style="color:var(--navy);">20-question pre-usage discovery survey</strong> — workflows, pipeline cadence, current toolstack, gaps. The system generates a <strong style="color:var(--navy);">Fit Report</strong> with a Wollem fit score, dimension breakdown, and the exact modules to switch on first. Alignment is established <em>before</em> a single seat is provisioned; adoption is driven <em>after</em> by the report's recommended-module plan.
          </div>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px;">
            <div style="padding: 10px 12px; background: rgba(0,188,235,0.08); border-left: 2px solid var(--blue); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--blue-deep); letter-spacing: 0.14em; margin-bottom: 4px;">PRE · ALIGNMENT</div>
              <div style="font-size: 12px; color: var(--text);">20-question survey · org context · workflow benchmark · 5 min</div>
            </div>
            <div style="padding: 10px 12px; background: rgba(13,39,77,0.06); border-left: 2px solid var(--navy); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--navy); letter-spacing: 0.14em; margin-bottom: 4px;">POST · ADOPTION</div>
              <div style="font-size: 12px; color: var(--text);">Fit score · dimension grid · recommended modules · response review</div>
            </div>
          </div>
          <a href="tools/wollem-pre-assessment.html" target="_blank" class="tc-link" style="display:inline-flex; background: var(--navy); margin-top: 2px;">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" style="margin-right:6px"><path d="M9 12h6M9 16h6M7 4h10a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z"/></svg>
            Open the Wollem Pre-Assessment &amp; Fit Report
          </a>
        </div>

        <span style="display:inline-flex; align-items:center; gap:8px; padding:9px 16px; border-radius:6px; background:rgba(0,115,184,0.10); color:#0073b8; font:600 13px Inter,sans-serif; border:1px solid rgba(0,115,184,0.25); margin-top:12px; cursor:not-allowed; letter-spacing:0.02em;">🚀 Launching Soon</span>
      </div>

      <!-- Task Manager -->
      <div class="tool-card">
        <div class="tc-head">
          <div class="tc-icon-big" style="background: rgba(13,39,77,0.08); border-color: rgba(13,39,77,0.30); color: var(--navy);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 11 12 14 22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg></div>
          <div>
            <div class="tc-num">TOOL 02 · LAYER 2 · REVENUE</div>
            <div class="tc-name">Task Manager</div>
            <div class="tc-value">Daily priorities</div>
          </div>
        </div>
        <p class="tc-body">Today&rsquo;s must-do list surfaced per rep, per leader, per tribe. Deals, deliveries, campaigns, alliance check-ins — everything lives in one execution surface with weekly cadence built in.</p>
        <ul class="tc-features">
          <li>Sales — deal stages, deal-reg deadlines, proposals, POC milestones</li>
          <li>Delivery — MS onboarding checklists, SLA tracking, renewal dates</li>
          <li>Marketing — campaign execution, MDF utilisation tracking, event planning</li>
          <li>Alliances — partner QBR prep, certifications, MDF requests</li>
          <li>Daily standups, weekly reviews, monthly QBRs</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>All teams</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Daily</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> 100% daily check-in · 52/52 weekly review</div>
        <a href="tools/task-manager.html" target="_blank" class="tc-link">Open Task Manager</a>
      </div>

      <!-- Partner Engagement Platform -->
      <div class="tool-card">
        <div class="tc-head">
          <div class="tc-icon-big" style="background: rgba(0,115,184,0.10); border-color: rgba(0,115,184,0.30); color: var(--blue-deep);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg></div>
          <div>
            <div class="tc-num">TOOL 03 · LAYER 1 · FOUNDATION</div>
            <div class="tc-name">Partner Engagement Platform</div>
            <div class="tc-value">Alliance workspace</div>
          </div>
        </div>
        <p class="tc-body">One workspace per alliance — Cisco, Fortinet, Palo Alto, CrowdStrike, Dell, HPE, AWS, GCP. Deal-reg compliance, MDF planning, joint account plans, certification tracking — everything that turns a vendor into a co-seller.</p>
        <ul class="tc-features">
          <li>Single workspace for every active alliance</li>
          <li>Deal-reg compliance tracker per partner — weekly audit</li>
          <li>MDF planning, requests, utilisation tracking</li>
          <li>Joint account plans &amp; partner AE collaboration</li>
          <li>Tier-upgrade certification roadmap (Cisco Premier+ path)</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>LEGATE + Sales</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Weekly + QBRs</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> ≥95% deal-reg compliance · ≥80% MDF utilisation</div>
        <span style="display:inline-flex; align-items:center; gap:8px; padding:9px 16px; border-radius:6px; background:rgba(0,115,184,0.10); color:#0073b8; font:600 13px Inter,sans-serif; border:1px solid rgba(0,115,184,0.25); cursor:not-allowed; letter-spacing:0.02em;">🚀 Launching Soon</span>
      </div>

      <!-- Surge Enabler -->
      <div class="tool-card">
        <div class="tc-head">
          <div class="tc-icon-big" style="background: rgba(0,115,184,0.10); border-color: rgba(0,115,184,0.30); color: var(--navy);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c0 2 4 3 6 3s6-1 6-3v-5"/></svg></div>
          <div>
            <div class="tc-num">TOOL 04 · LAYER 1 · FOUNDATION</div>
            <div class="tc-name">Surge Enabler</div>
            <div class="tc-value">Training platform</div>
          </div>
        </div>
        <p class="tc-body">The LMS that turns the team into the field force SURGE needs. Cisco specialisations, Fortinet NSE, Palo Alto PCNSE, AWS, Gartner webinars — all role-mapped, all tracked, all tied to tier-upgrades.</p>
        <ul class="tc-features">
          <li>Cisco specializations (CCNP, Security, Collab)</li>
          <li>Fortinet NSE · Palo Alto PCNSE · AWS certifications</li>
          <li>Gartner webinar integration — role-mapped learning paths</li>
          <li>SURGE product training — selling MS, positioning bundles</li>
          <li>Cert tracker — expiry, tier impact, completions</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>Tech + Sales</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Weekly</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> 24+ active specializations · 0 expired certs</div>
        <span style="display:inline-flex; align-items:center; gap:8px; padding:9px 16px; border-radius:6px; background:rgba(0,115,184,0.10); color:#0073b8; font:600 13px Inter,sans-serif; border:1px solid rgba(0,115,184,0.25); cursor:not-allowed; letter-spacing:0.02em;">🚀 Launching Soon</span>
      </div>

      <!-- Proposal Builder -->
      <div class="tool-card is-soon">
        <div class="tc-head">
          <span class="tc-soon">Launching Soon</span>
          <div class="tc-icon-big" style="background: rgba(13,39,77,0.10); border-color: rgba(13,39,77,0.30); color: var(--blue-deep);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg></div>
          <div>
            <div class="tc-num">TOOL 05 · LAYER 3 · CUSTOMER</div>
            <div class="tc-name">Proposal Builder</div>
            <div class="tc-value">Interactive proposal</div>
          </div>
        </div>
        <p class="tc-body">Replaces static PDFs with interactive proposals customers can browse, click, comment on, and approve in-doc. Reusable templates by partner, vertical, and motion. BOQ accuracy built-in. ROI calculators native.</p>
        <ul class="tc-features">
          <li>Interactive proposals — replace static PDFs entirely</li>
          <li>Reusable templates by partner · vertical · motion</li>
          <li>BOQ accuracy built-in · pricing rules enforced</li>
          <li>Reference architectures &amp; case-study library</li>
          <li>Customer can browse, click, comment in-doc</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>Sales + ARSENAL</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Per deal</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> 100% proposals via Builder &middot; &ge;98% BOQ accuracy</div>

        <!-- Sales intake brief callout -->
        <div style="margin-top: 16px; padding: 16px 18px; background: var(--soft); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: 0 8px 8px 0;">
          <div style="font-size: 10px; font-weight: 800; letter-spacing: 0.18em; color: var(--blue-deep); text-transform: uppercase; margin-bottom: 8px;">Front door &middot; Sales &rarr; Proposal Team</div>
          <div style="font-size: 13px; color: var(--text-soft); line-height: 1.55; margin-bottom: 12px;">
            Every proposal starts with the <strong style="color:var(--navy);">Sales Intake Brief</strong> &mdash; one template, ten sections, filled by the sales rep so the proposal team produces a fully tailored client-facing proposal without back-and-forth. Domain-neutral: works for services, products, hardware, software, or hybrid engagements.
          </div>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 6px 14px; margin-bottom: 12px; font-size: 12px; color: var(--text);">
            <div><strong style="color:var(--blue-deep);">01</strong> &middot; Prospect &amp; Client Info</div>
            <div><strong style="color:var(--blue-deep);">02</strong> &middot; Project / Engagement Overview</div>
            <div><strong style="color:var(--blue-deep);">03</strong> &middot; Current Situation &amp; Pain Points</div>
            <div><strong style="color:var(--blue-deep);">04</strong> &middot; Scope &amp; Deliverables</div>
            <div><strong style="color:var(--blue-deep);">05</strong> &middot; Commercials &amp; Pricing</div>
            <div><strong style="color:var(--blue-deep);">06</strong> &middot; Bill of Materials</div>
            <div><strong style="color:var(--blue-deep);">07</strong> &middot; Timeline &amp; Implementation</div>
            <div><strong style="color:var(--blue-deep);">08</strong> &middot; Required Attachments</div>
            <div><strong style="color:var(--blue-deep);">09</strong> &middot; Customization Preferences</div>
            <div><strong style="color:var(--blue-deep);">10</strong> &middot; Notes, Risks &amp; Sign-off</div>
          </div>
          <a href="tools/Sales_Intake_Brief.pdf" target="_blank" class="tc-link" style="display:inline-flex; background: var(--navy); margin-top: 2px;">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" style="margin-right:6px"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="12" y1="18" x2="12" y2="12"/><polyline points="9 15 12 18 15 15"/></svg>
            Download the Sales Intake Brief (PDF)
          </a>
        </div>

        <span style="display:inline-flex; align-items:center; gap:8px; padding:9px 16px; border-radius:6px; background:rgba(0,115,184,0.10); color:#0073b8; font:600 13px Inter,sans-serif; border:1px solid rgba(0,115,184,0.25); margin-top:12px; cursor:not-allowed; letter-spacing:0.02em;">🚀 Launching Soon</span>
      </div>

      <!-- Client Hub -->
      <div class="tool-card is-soon">
        <div class="tc-head">
          <span class="tc-soon">Launching Soon</span>
          <div class="tc-icon-big"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg></div>
          <div>
            <div class="tc-num">TOOL 06 · LAYER 3 · CUSTOMER</div>
            <div class="tc-name">Client Hub</div>
            <div class="tc-value">The customer-facing operating surface</div>
          </div>
        </div>
        <p class="tc-body">Every managed-services customer gets their own Cosol-branded operating surface — a single page where the partnership lives. Live service status, renewal countdown, measured value, shared sessions, action items, AI-Ops signals, and SOC 2 evidence — all in one place, always current. The customer doesn&rsquo;t chase us; the Hub already told them.</p>

        <p class="tc-body" style="margin-top:10px;"><strong style="color:var(--navy);">Six modules, one page:</strong> Overview &middot; Service Health &middot; Contracts &middot; Value Delivered &middot; Sessions &middot; Resources.</p>

        <ul class="tc-features">
          <li><strong>Overview</strong> &mdash; welcome banner, rollout progress %, quick-stats strip (service status, next renewal, open items, value-this-month), phase timeline, recent highlights feed</li>
          <li><strong>Service Health</strong> &mdash; real-time endpoint monitoring (e.g.&nbsp;1,232/1,240 sites live), AI-Ops auto-resolution log, backup verification, predictive maintenance alerts (&ldquo;pump bearing failing in 6&plusmn;2 days&rdquo;)</li>
          <li><strong>Contracts</strong> &mdash; active service, annual value, renewal countdown, auto-renew status, change history</li>
          <li><strong>Value Delivered</strong> &mdash; monthly &amp; YTD value, hours saved, incidents prevented, ROI math the customer can quote upward</li>
          <li><strong>Sessions</strong> &mdash; shared meeting log, upcoming strategic reviews, recordings, action-item tracker per attendee</li>
          <li><strong>Resources</strong> &mdash; service charter, SOC 2 evidence packages, security whitepapers, runbooks, training materials</li>
          <li><em>Plus:</em> &ldquo;Things needing your attention&rdquo; queue, one-click <em>Message team</em> to your Cosol pod, audit-ready compliance posture, customer-side data-residency controls</li>
        </ul>

        <div class="tc-meta">
          <div class="tc-meta-item"><strong>MS clients + CSMs</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Real-time</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> 100% MS clients onboarded &middot; NRR &gt; 110% &middot; &ge;90% monthly Hub-login rate from customer-side users</div>

        <!-- Live demo callout -->
        <div style="margin-top: 16px; padding: 16px 18px; background: var(--soft); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: 0 8px 8px 0;">
          <div style="font-size: 10px; font-weight: 800; letter-spacing: 0.18em; color: var(--blue-deep); text-transform: uppercase; margin-bottom: 8px;">Live customer demo &middot; Helix Robotics</div>
          <div style="font-size: 13px; color: var(--text-soft); line-height: 1.55; margin-bottom: 12px;">
            Walk a prospect or new MS customer through a real Hub instance &mdash; fictional customer <strong style="color:var(--navy);">Helix Robotics</strong>, 1,240-endpoint fleet, $840K annual contract, currently mid-rollout (Training phase, Go-Live May&nbsp;13). All six modules wired up, AI-Ops insights surfacing, action items live, SOC&nbsp;2 evidence pack downloadable. This is what every MS customer&rsquo;s Hub looks like on day one.
          </div>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px;">
            <div style="padding: 10px 12px; background: rgba(0,188,235,0.08); border-left: 2px solid var(--blue); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--blue-deep); letter-spacing: 0.14em; margin-bottom: 4px;">CUSTOMER SEES</div>
              <div style="font-size: 12px; color: var(--text);">Status &middot; renewal &middot; value &middot; actions &middot; sessions &middot; resources</div>
            </div>
            <div style="padding: 10px 12px; background: rgba(13,39,77,0.06); border-left: 2px solid var(--navy); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--navy); letter-spacing: 0.14em; margin-bottom: 4px;">COSOL OWNS</div>
              <div style="font-size: 12px; color: var(--text);">AI-Ops &middot; auto-resolution &middot; compliance &middot; QBR prep &middot; renewal forecast</div>
            </div>
          </div>
          <a href="tools/client-hub.html" target="_blank" class="tc-link" style="display:inline-flex; background: var(--navy); margin-top: 2px;">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" style="margin-right:6px"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
            Open Helix Robotics &middot; Live Hub Demo
          </a>
        </div>

        <span style="display:inline-flex; align-items:center; gap:8px; padding:9px 16px; border-radius:6px; background:rgba(0,115,184,0.10); color:#0073b8; font:600 13px Inter,sans-serif; border:1px solid rgba(0,115,184,0.25); margin-top:12px; cursor:not-allowed; letter-spacing:0.02em;">🚀 Launching Soon</span>
      </div>

      <!-- Role Cards · Operator Playbooks (TOOL 07) -->
      <div class="tool-card">
        <div class="tc-head">
          <div class="tc-icon-big" style="background: rgba(13,39,77,0.10); border-color: rgba(13,39,77,0.30); color: var(--navy);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/><path d="M17 11l2 2 4-4"/></svg></div>
          <div>
            <div class="tc-num">TOOL 07 &middot; ACCOUNTABILITY &middot; OPERATORS</div>
            <div class="tc-name">Role Cards</div>
            <div class="tc-value">The human OS &middot; one playbook per operator</div>
          </div>
        </div>
        <p class="tc-body">The contract layer that sits across all six product tools. Every named operator gets a role card &mdash; mission in one line, KPIs they own, AI agents in their stack, the SURGE tools they leverage, and the day-one priorities. If the six tools are what we run, the Role Cards are <strong style="color:var(--navy);">how we are accountable for running them</strong>.</p>
        <ul class="tc-features">
          <li>12 operators &middot; one playbook each &middot; named accountability across every tribe</li>
          <li>Four tabs per playbook &mdash; Playbook &middot; AI Leverage Model &middot; AI Powered Execution &middot; SURGE Tools Leverage</li>
          <li>Mission &middot; OKRs &middot; week-one priorities &middot; cross-functional dependencies</li>
          <li>Maps each operator to the specific SURGE OS tools they own daily &middot; weekly &middot; per-deal</li>
          <li>Editable, versioned, and the single source of truth in every performance conversation</li>
        </ul>
        <div class="tc-meta">
          <div class="tc-meta-item"><strong>Every operator</strong>Primary users</div>
          <div class="tc-meta-item"><strong>Quarterly refresh</strong>Cadence</div>
        </div>
        <div class="tc-kpi"><strong>Adoption KPI:</strong> 100% operators with a current playbook &middot; reviewed and re-signed every quarter &middot; 0 gaps between named owner and KPI</div>

        <!-- Why this is a tool -->
        <div style="margin-top: 16px; padding: 16px 18px; background: var(--soft); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: 0 8px 8px 0;">
          <div style="font-size: 10px; font-weight: 800; letter-spacing: 0.18em; color: var(--blue-deep); text-transform: uppercase; margin-bottom: 8px;">Why this is a tool, not a doc</div>
          <div style="font-size: 13px; color: var(--text-soft); line-height: 1.55; margin-bottom: 12px;">
            Tools without operators drift. Operators without tools improvise. The Role Cards close the loop &mdash; every KPI on every dashboard has a name next to it, every named operator has a playbook that explains <em>how</em> they hit it, and every playbook is one click from the SURGE OS site. <strong style="color:var(--navy);">If you own a role on this site, your playbook is the contract.</strong>
          </div>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px;">
            <div style="padding: 10px 12px; background: rgba(0,188,235,0.08); border-left: 2px solid var(--blue); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--blue-deep); letter-spacing: 0.14em; margin-bottom: 4px;">EVERY PLAYBOOK CARRIES</div>
              <div style="font-size: 12px; color: var(--text);">Mission &middot; OKRs &middot; AI stack &middot; tool leverage &middot; day-one priorities</div>
            </div>
            <div style="padding: 10px 12px; background: rgba(13,39,77,0.06); border-left: 2px solid var(--navy); border-radius: 0 6px 6px 0;">
              <div style="font-size: 10px; font-weight: 800; color: var(--navy); letter-spacing: 0.14em; margin-bottom: 4px;">WIRED INTO THE OS</div>
              <div style="font-size: 12px; color: var(--text);">Every KPI on every dashboard maps to a named operator</div>
            </div>
          </div>
          <a href="#" onclick="goTab('execution');return false;" class="tc-link" style="display:inline-flex; background: var(--navy); margin-top: 2px;">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" style="margin-right:6px"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/></svg>
            Open the 12 Role Cards
          </a>
        </div>
      </div>

    </div>

    <!-- ================= TALENT & HIRING STACK ================= -->
    <div style="margin-top: 72px; padding-top: 56px; border-top: 1px solid var(--border);">
      <div class="eyebrow">TALENT &amp; HIRING STACK · ADJACENT TO THE 7</div>
      <h2 class="section-title">The engine that <span class="grad-text">feeds SURGE.</span></h2>
      <p class="section-desc">SURGE only works if we can scale the people behind it. Two systems sit adjacent to the 7 OS tools — the public-facing Career Page that brings talent in, and the internal Hiring Tool that turns applicants into hired SURGE operators. Together they shorten time-to-hire, raise quality of hire, and keep the SURGE bench full.</p>

      <div class="tools-grid">

        <!-- COSOL Career Page -->
        <div class="tool-card">
          <div class="tc-head">
            <div class="tc-icon-big"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg></div>
            <div>
              <div class="tc-num">TALENT 01 · INBOUND</div>
              <div class="tc-name">COSOL Career Page</div>
              <div class="tc-value">careers.cosol.in &middot; the front door</div>
            </div>
          </div>
          <p class="tc-body">The public surface that introduces COSOL to the market and converts intent into applications. Every SURGE hire — from BDR to Regional Business Director — starts here. The page lists live openings across Bengaluru, Hyderabad, and Mumbai, separated by category (Sales, Marketing) and seniority (Entry &middot; Mid &middot; Senior).</p>
          <ul class="tc-features">
            <li><strong>7 live positions</strong> across three cities &middot; Bengaluru &middot; Hyderabad &middot; Mumbai</li>
            <li>Sales roles &mdash; Regional Business Director, Client Relationship Manager, Client Consulting Architect, Solution Experience Specialist, Customer Success Strategist</li>
            <li>Marketing roles &mdash; Head of Marketing, Performance Marketing Manager (AI)</li>
            <li>Dedicated Internships section &mdash; the entry pipeline for early talent</li>
            <li>Built-in &ldquo;Track Status&rdquo; so every applicant sees movement, not silence</li>
            <li>Filters by location, category, and date posted &mdash; SEO-tuned, mobile-first</li>
          </ul>
          <div class="tc-meta">
            <div class="tc-meta-item"><strong>Marketing + Talent</strong>Primary owners</div>
            <div class="tc-meta-item"><strong>Always-on</strong>Cadence</div>
          </div>
          <div class="tc-kpi"><strong>Adoption KPI:</strong> 100% of SURGE openings live on the page within 48h &middot; &ge;3 qualified applicants per role per week</div>
          <a href="https://careers.cosol.in/openings" target="_blank" rel="noopener" class="tc-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" style="margin-right:6px"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
            Open careers.cosol.in/openings
          </a>
        </div>

        <!-- COSOL Hiring Tool -->
        <div class="tool-card">
          <div class="tc-head">
            <div class="tc-icon-big" style="background: rgba(13,39,77,0.08); border-color: rgba(13,39,77,0.30); color: var(--navy);"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/><path d="M20 8v6M23 11h-6"/></svg></div>
            <div>
              <div class="tc-num">TALENT 02 · INTERNAL</div>
              <div class="tc-name">COSOL Hiring Tool</div>
              <div class="tc-value">Applicant &rarr; offer &rarr; onboard</div>
            </div>
          </div>
          <p class="tc-body">The internal system that runs every requisition from open to hired. Job creation, applicant tracking, screening workflows, panel scheduling, offer management, and handoff to onboarding &mdash; one source of truth for every SURGE hire. Tight loop with the Career Page on the inbound side and Surge Enabler on the readiness side.</p>
          <ul class="tc-features" style="opacity:0.85;">
            <li>Requisition intake &amp; approval flow &mdash; <em>detail coming</em></li>
            <li>Applicant tracking, screening, panel scheduling &mdash; <em>detail coming</em></li>
            <li>Offer letter generation, accept/decline tracking &mdash; <em>detail coming</em></li>
            <li>Onboarding handoff into Surge Enabler training plan &mdash; <em>detail coming</em></li>
            <li>Hiring dashboards by tribe, role, location, seniority &mdash; <em>detail coming</em></li>
          </ul>
          <div class="tc-meta">
            <div class="tc-meta-item"><strong>Talent + Hiring Mgrs</strong>Primary users</div>
            <div class="tc-meta-item"><strong>Per requisition</strong>Cadence</div>
          </div>
          <div class="tc-kpi"><strong>Adoption KPI:</strong> Time-to-hire &le; 30 days &middot; offer-accept rate &ge; 85% &middot; 100% of SURGE reqs run through the tool</div>
          <div style="padding: 10px 12px; background: rgba(176,104,0,0.08); border-left: 2px solid var(--status-amber); border-radius: 0 6px 6px 0; font-size: 12px; color: var(--text-soft); margin-top: 6px;">
            <strong style="color:var(--status-amber); letter-spacing:0.06em; text-transform:uppercase; font-size:10px;">Detail to follow</strong> &middot; Full tool spec, workflows, and access link will be added once shared.
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- DAILY FLOW VISUAL -->
  <div class="section alt">
    <div class="inner">
      <div class="eyebrow">A DAY ON THE STACK</div>
      <h2 class="section-title">From morning standup <span class="grad-text">to renewal alert.</span></h2>
      <p class="section-desc">A typical SURGE day touches all seven tools &mdash; six product surfaces, plus the operator&rsquo;s playbook open in the seventh tab. Here&rsquo;s the flow.</p>

      <div class="daily-flow">
        <h4>A SURGE rep&rsquo;s typical day</h4>
        <p>From 9 AM to 6 PM — every tool plays a role.</p>
        <div class="flow-steps">
          <div class="flow-step">
            <div class="fs-time">9:00 AM</div>
            <div class="fs-tool">Task Manager</div>
            <div class="fs-action">Open today&rsquo;s priorities · check overnight comments</div>
          </div>
          <div class="flow-step">
            <div class="fs-time">9:30 AM</div>
            <div class="fs-tool">Wollem AI</div>
            <div class="fs-action">Pre-brief for 10 AM customer call · context loaded</div>
          </div>
          <div class="flow-step">
            <div class="fs-time">11:00 AM</div>
            <div class="fs-tool">Proposal Builder</div>
            <div class="fs-action">Update yesterday&rsquo;s proposal · customer added comments overnight</div>
          </div>
          <div class="flow-step">
            <div class="fs-time">2:00 PM</div>
            <div class="fs-tool">Partner Engagement</div>
            <div class="fs-action">Register today&rsquo;s 3 new opportunities · MDF check</div>
          </div>
          <div class="flow-step">
            <div class="fs-time">5:30 PM</div>
            <div class="fs-tool">Client Hub</div>
            <div class="fs-action">Respond to escalation · prep tomorrow&rsquo;s QBR data</div>
          </div>
        </div>
      </div>
    </div>
  </div>

</section>

<!-- ================= TAB 3 · FOR YOUR ROLE ================= -->
<section class="panel" id="roles">

  <div class="section">
    <div class="eyebrow">EMPOWERMENT BY ROLE</div>
    <h2 class="section-title">SURGE OS makes <span class="grad-text">every role stronger.</span></h2>
    <p class="section-desc">Each role gets a specific empowerment promise from the OS — which tools they use daily, weekly, per-deal, and what those tools do for their work specifically.</p>

    <div class="role-grid">

      <!-- Sales Rep -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">S</div>
          <div>
            <div class="rc-tribe">VANGUARD · SALES</div>
            <div class="rc-name">Sales Rep</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">Wollem AI · daily</span>
            <span class="rc-tool daily">Task Manager · daily</span>
            <span class="rc-tool per-deal">Proposal Builder · per deal</span>
            <span class="rc-tool weekly">Partner Engagement · weekly</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> never walk into a customer meeting cold; never write a proposal from scratch; never wonder whether MDF is available. The OS does the heavy lifting so you focus on the conversation.</div>
      </div>

      <!-- Regional Head -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">R</div>
          <div>
            <div class="rc-tribe">VANGUARD · LEADERSHIP</div>
            <div class="rc-name">Regional Head</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">Wollem AI · daily</span>
            <span class="rc-tool daily">Task Manager · daily</span>
            <span class="rc-tool weekly">Partner Engagement · weekly</span>
            <span class="rc-tool weekly">Client Hub · weekly</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> see every rep&rsquo;s mix in real time; coach with data, not opinion; spot a struggling deal on Tuesday, not Friday. The OS gives you the visibility to manage instead of guess.</div>
      </div>

      <!-- Tech Consultant -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">T</div>
          <div>
            <div class="rc-tribe">CONSILIUM · TECH</div>
            <div class="rc-name">Tech Consultant</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">Surge Enabler · daily</span>
            <span class="rc-tool weekly">Wollem AI · weekly</span>
            <span class="rc-tool per-deal">Proposal Builder · per POC</span>
            <span class="rc-tool weekly">Client Hub · weekly</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> never miss a certification deadline; deliver every POC with templated reference architectures; show customers your live system health, not your slide deck. The OS makes your technical credibility visible.</div>
      </div>

      <!-- Marketing -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">K</div>
          <div>
            <div class="rc-tribe">CLARION · MARKETING</div>
            <div class="rc-name">Marketing</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">Task Manager · daily</span>
            <span class="rc-tool daily">Partner Engagement · daily</span>
            <span class="rc-tool weekly">Wollem AI · weekly</span>
            <span class="rc-tool weekly">Client Hub · weekly</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> see MDF utilisation in real time; align every campaign to a partner co-brand; close the loop between leads generated and revenue closed. The OS connects marketing intent to sales outcome.</div>
      </div>

      <!-- Alliance Manager -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">A</div>
          <div>
            <div class="rc-tribe">LEGATE · ALLIANCES</div>
            <div class="rc-name">Alliance Manager</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">Partner Engagement · daily</span>
            <span class="rc-tool daily">Wollem AI · daily</span>
            <span class="rc-tool weekly">Task Manager · weekly</span>
            <span class="rc-tool weekly">Surge Enabler · weekly</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> own the partner relationship with proof, not promises; track every deal-reg, every MDF rupee, every cert progress in one workspace; walk into a Cisco QBR with the same data your partner-AE has.</div>
      </div>

      <!-- Operations -->
      <div class="role-card">
        <div class="rc-head">
          <div class="rc-icon">O</div>
          <div>
            <div class="rc-tribe">PRAXIS · OPERATIONS</div>
            <div class="rc-name">Operations</div>
          </div>
        </div>
        <div class="rc-daily">
          <div class="rc-daily-h">YOUR DAILY OS</div>
          <div class="rc-tools">
            <span class="rc-tool daily">All seven tools · daily</span>
            <span class="rc-tool daily">Cross-tool analytics · daily</span>
          </div>
        </div>
        <div class="rc-empower"><strong>You are empowered to:</strong> publish the SURGE Command Centre dashboard from data the OS already produces — not from manual spreadsheet patchwork. Drift surfaces by Tuesday because the OS is honest.</div>
      </div>

    </div>

    <!-- Empowerment Principles -->
    <div class="principles">
      <h3>Three empowerment principles SURGE OS guarantees</h3>
      <div class="principles-grid">
        <div class="principle">
          <div class="p-num">PRINCIPLE 01</div>
          <h4>No mechanical work.</h4>
          <p>If a task is rote — pre-meeting prep, BOQ math, dashboard assembly, deal-reg paperwork — the OS does it. You spend your hours on the human work.</p>
        </div>
        <div class="principle">
          <div class="p-num">PRINCIPLE 02</div>
          <h4>One source of truth.</h4>
          <p>Every number, every customer, every deal lives in one system. No more reconciling spreadsheets. Wollem says X, Task Manager shows X, the dashboard prints X.</p>
        </div>
        <div class="principle">
          <div class="p-num">PRINCIPLE 03</div>
          <h4>Visible weekly. Auditable always.</h4>
          <p>Your work shows up in the Friday Command Centre. Your manager sees it. Your peers see it. Your leadership sees it. Transparency is the empowerment — and the discipline.</p>
        </div>
      </div>
    </div>
  </div>

</section>

<!-- ================= TAB 4 · EXECUTION · ROLE CARDS ================= -->
<section class="panel" id="execution">

  <div class="section">
    <div class="eyebrow">EXECUTION &middot; THE OPERATORS</div>
    <h2 class="section-title">SURGE OS only runs because <span class="grad-text">these twelve do.</span></h2>
    <p class="section-desc">Every tool, every gate, every adoption KPI on this site lives or dies on the people who own it. Below: the twelve operators who run SURGE day to day &mdash; each with their mission in one line and a direct link to their full role playbook. Click any card to open the playbook.</p>

    <div style="display:grid; grid-template-columns: repeat(3, 1fr); gap: 18px; margin-top: 36px;">

      <a href="02_Vinosh_CSO.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">01 &middot; LEADERSHIP</div>
        <div class="rlc-name">Vinosh Jacob</div>
        <div class="rlc-role">Chief Strategy &amp; Growth Officer</div>
        <p class="rlc-mission">Set the strategic direction for COSOL and Purposive. Use AI agents to compress decision cycles, model market scenarios, and operate with the strategic bandwidth of a 10-person leadership team &mdash; as one.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="01_Dharani_AI_Strategy_Ops.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">02 &middot; STRATEGY &amp; OPS</div>
        <div class="rlc-name">Dharani</div>
        <div class="rlc-role">AI Strategy &amp; Operations</div>
        <p class="rlc-mission">Own the AI-powered operating cadence across COSOL and Purposive &mdash; agentic workflows for OKR tracking, competitive intelligence, resource governance, and cross-functional alignment.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="03_Anupama_PMO.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">03 &middot; DELIVERY</div>
        <div class="rlc-name">Anupama</div>
        <div class="rlc-role">Project Management Head</div>
        <p class="rlc-mission">Own delivery execution across COSOL and Purposive. Deploy AI-powered sprint management, resource optimisation agents, and agentic quality gates &mdash; the 4-engineer Central Hub delivers at scale.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="04_Kiran_Alliances.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">04 &middot; ALLIANCES</div>
        <div class="rlc-name">Kiran</div>
        <div class="rlc-role">Head &mdash; GCC Growth &amp; Alliances</div>
        <p class="rlc-mission">Build the partnership engine that generates 40% of COSOL&rsquo;s Year 3 revenue through channel. AI agents drive partner ecosystem intelligence and co-sell pipeline tracking.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="05_Daniel_Sanctis_MS_PM.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">05 &middot; PRODUCT &middot; MS</div>
        <div class="rlc-name">Daniel Sanctis</div>
        <div class="rlc-role">Managed Services Product Manager</div>
        <p class="rlc-mission">Own the managed services product portfolio. AI agents drive market sensing, feature prioritisation, and product-led growth &mdash; every product ships with a clear wedge and measurable adoption.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="06_Nikhil_AI_Strategy.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">06 &middot; AI STRATEGY</div>
        <div class="rlc-name">Nikhil</div>
        <div class="rlc-role">AI Strategy Consultant</div>
        <p class="rlc-mission">Be the AI brain of COSOL&rsquo;s sales motion. AI agents drive prospect intelligence, deal strategy, competitive positioning, and thought leadership &mdash; every client conversation becomes strategic.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="07_Snehil_Security_Demos.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">07 &middot; DEMOS</div>
        <div class="rlc-name">Snehil</div>
        <div class="rlc-role">Security Demo Specialist</div>
        <p class="rlc-mission">Build the demo engine that makes COSOL&rsquo;s managed services tangible. AI agents personalise demo environments and automate demo prep &mdash; the 20-minute experience that makes legacy MSPs look obsolete.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="08_Bharat_Harshan_Engineering.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">08 &middot; ENGINEERING</div>
        <div class="rlc-name">Bharat Harshan</div>
        <div class="rlc-role">Full Stack Product Engineering</div>
        <p class="rlc-mission">Lead engineering execution for COSOL&rsquo;s core platform and Purposive products. AI coding agents, automated testing, and agentic CI/CD &mdash; 3x the velocity of a team this size.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="09_Arun_MP_Data_Engineering.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">09 &middot; DATA ENG</div>
        <div class="rlc-name">Arun M P</div>
        <div class="rlc-role">Data Engineering</div>
        <p class="rlc-mission">Build the data infrastructure that powers COSOL&rsquo;s AI products. AI agents drive pipeline automation, data quality monitoring, and cloud infrastructure management across multi-cloud environments.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="10_Ayur_Dekate_Data_Science.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">10 &middot; DATA SCIENCE</div>
        <div class="rlc-name">Ayur Dekate</div>
        <div class="rlc-role">Data Science</div>
        <p class="rlc-mission">Build the AI/ML models that power COSOL&rsquo;s products. AI agents drive experiment tracking, model evaluation, and automated feature engineering &mdash; every product has genuine AI intelligence inside.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="11_Anosh_Sibi_Design.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">11 &middot; DESIGN</div>
        <div class="rlc-name">Anosh Sibi</div>
        <div class="rlc-role">Product Design Strategy</div>
        <p class="rlc-mission">Own the design language and user experience across all COSOL and Purposive products. AI design agents drive rapid prototyping, user research synthesis, and design system automation.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

      <a href="12_Arun_RD_Sales.html?v=9" target="_blank" class="role-link-card">
        <div class="rlc-num">12 &middot; SALES &middot; SOUTH</div>
        <div class="rlc-name">Arun</div>
        <div class="rlc-role">Regional Head &mdash; South (TN + KL)</div>
        <p class="rlc-mission">Lead COSOL&rsquo;s South India sales execution. AI agents drive territory intelligence, deal prioritisation, and automated pipeline management &mdash; the revenue engine that proves COSOL&rsquo;s market fit.</p>
        <div class="rlc-cta">Open playbook &rarr;</div>
      </a>

    </div>

    <div style="margin-top: 48px; padding: 24px 28px; background: var(--soft); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: 0 10px 10px 0;">
      <div style="font-size: 10px; font-weight: 800; letter-spacing: 0.18em; color: var(--blue-deep); text-transform: uppercase; margin-bottom: 8px;">How to read these cards</div>
      <p style="font-size: 13.5px; color: var(--text-soft); line-height: 1.6; margin: 0;">Each card is a one-line mission statement. The playbook behind each card carries the full picture &mdash; OKRs, AI agents in use, week-one priorities, cross-functional dependencies, and the gates the role is accountable for. <strong style="color:var(--navy);">If you own a role on this page, your playbook is the contract.</strong></p>
    </div>
  </div>

</section>

<!-- ================= TAB 5 · ROLLOUT & ADOPTION ================= -->
<section class="panel" id="rollout">

  <div class="section">
    <div class="eyebrow">12-MONTH ROLLOUT PLAN</div>
    <h2 class="section-title">From install to muscle memory <span class="grad-text">in four quarters.</span></h2>
    <p class="section-desc">Each tool follows a four-phase arc — install in Q1, activate in Q2, scale in Q3, optimise in Q4. Adoption gates per tool ensure we don&rsquo;t move forward without proving the previous phase.</p>

    <div class="phase-timeline">
      <div class="phase-row head">
        <div class="ph-cell" style="background: transparent;"></div>
        <div class="ph-cell q1">Q1 · INSTALL</div>
        <div class="ph-cell q2">Q2 · ACTIVATE</div>
        <div class="ph-cell q3">Q3 · SCALE</div>
        <div class="ph-cell q4">Q4 · OPTIMISE</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Wollem AI</div>
        <div class="ph-cell milestone"><strong>Week 1 · GA</strong>All 11 sales reps onboarded. Pre-brief habit established.</div>
        <div class="ph-cell">100% adoption · daily activity score live</div>
        <div class="ph-cell">Coaching signals → manager 1:1s</div>
        <div class="ph-cell">Forecast accuracy ≥90% · Wollem v2</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Task Manager</div>
        <div class="ph-cell milestone"><strong>Week 1 · GA</strong>All tribes onboarded. Daily standup routine.</div>
        <div class="ph-cell">Friday review cadence proven · 12/12</div>
        <div class="ph-cell">Cross-tribe handoffs automated</div>
        <div class="ph-cell">52/52 cadence held · zero misses</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Partner Engagement</div>
        <div class="ph-cell">Cisco workspace live · deal-reg gate active</div>
        <div class="ph-cell milestone"><strong>Week 12 · 4 Partners</strong>Cisco · Forti · PAN · Dell live</div>
        <div class="ph-cell">All 8 partners live · MDF council quarterly</div>
        <div class="ph-cell">Tier upgrade: Cisco Premier+ achieved</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Surge Enabler</div>
        <div class="ph-cell">LMS deployed · Cisco specialisations live</div>
        <div class="ph-cell milestone"><strong>Week 16 · Tracker</strong>All certs tracked · expiry alerts active</div>
        <div class="ph-cell">12+ specialisations achieved · Gartner sessions weekly</div>
        <div class="ph-cell">24+ active specs · zero expired</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Proposal Builder</div>
        <div class="ph-cell">Templates: Cisco · Security · MS bundles</div>
        <div class="ph-cell">100% Scale-deal proposals through Builder</div>
        <div class="ph-cell milestone"><strong>Week 32 · Interactive</strong>Customer-facing interactive launched</div>
        <div class="ph-cell">≥98% BOQ accuracy · ROI calc native</div>
      </div>

      <div class="phase-row tool">
        <div class="ph-name">Client Hub</div>
        <div class="ph-cell">MVP shipped · 3 pilot MS clients onboarded</div>
        <div class="ph-cell">10+ MS clients live · QBR data automated</div>
        <div class="ph-cell milestone"><strong>Week 36 · GA</strong>All MS clients on Hub · CSAT live</div>
        <div class="ph-cell">NRR &gt;110% · churn early-warning system live</div>
      </div>
    </div>

    <!-- Adoption Gates -->
    <div style="margin-top: 56px;">
      <div class="eyebrow">ADOPTION GATES · NON-NEGOTIABLE</div>
      <h2 class="section-title" style="font-size: clamp(28px, 3.6vw, 42px);">Six gates. <span class="grad-text">Six measurable promises.</span></h2>
      <p class="section-desc">Each tool has one hard gate that must be cleared before we declare adoption successful. Below the gate, the tool is not yet operational. At or above, the tool is muscle memory.</p>

      <div class="gates-grid">
        <div class="gate-card">
          <div class="g-tool">WOLLEM AI · GATE</div>
          <h4>Activity score per rep</h4>
          <div class="g-metric"><span class="accent">≥80</span></div>
          <p class="g-detail">Alignment first — every team completes the <a href="tools/wollem-pre-assessment.html" target="_blank" style="color:var(--blue-deep); font-weight:600; text-decoration:underline;">Wollem Pre-Usage Discovery survey</a> and reviews their Fit Report before seats activate. Adoption is then driven against the report's recommended-module plan: Wollem opened pre-meeting, transcript reviewed within 24h, action items logged.</p>
        </div>
        <div class="gate-card">
          <div class="g-tool">TASK MANAGER · GATE</div>
          <h4>Friday review cadence</h4>
          <div class="g-metric"><span class="accent">52 / 52</span></div>
          <p class="g-detail">Weekly Command Centre dashboard published Friday — every week, no exception.</p>
        </div>
        <div class="gate-card">
          <div class="g-tool">PARTNER ENGAGEMENT · GATE</div>
          <h4>Deal-reg compliance</h4>
          <div class="g-metric"><span class="accent">≥95%</span></div>
          <p class="g-detail">No quote leaves COSOL without a partner deal-reg ID attached. Weekly audit.</p>
        </div>
        <div class="gate-card">
          <div class="g-tool">SURGE ENABLER · GATE</div>
          <h4>Active specializations</h4>
          <div class="g-metric"><span class="accent">24+</span></div>
          <p class="g-detail">Across Cisco · Fortinet · Palo Alto · AWS. Zero expired certs. Tier-upgrade ready.</p>
        </div>
        <div class="gate-card">
          <div class="g-tool">PROPOSAL BUILDER · GATE</div>
          <h4>BOQ accuracy</h4>
          <div class="g-metric"><span class="accent">≥98%</span></div>
          <p class="g-detail">Every proposal ships through Builder. Pricing rules enforced. Zero hand-built BOQs.</p>
        </div>
        <div class="gate-card">
          <div class="g-tool">CLIENT HUB · GATE</div>
          <h4>Net Revenue Retention</h4>
          <div class="g-metric"><span class="accent">&gt;110%</span></div>
          <p class="g-detail">Every MS client gets a live <a href="tools/client-hub.html" target="_blank" style="color:var(--blue-deep); font-weight:600; text-decoration:underline;">Hub instance</a> from day one &mdash; service status, renewal countdown, value-delivered, AI-Ops signals, SOC&nbsp;2 evidence. After first renewal cycle. CSAT collected after every QBR. &ge;90% customer-side monthly Hub-login rate.</p>
        </div>
      </div>
    </div>

    <!-- Champions Program -->
    <div class="champions-band">
      <h3>The Champions Programme · One per tool</h3>
      <p>Adoption doesn&rsquo;t happen by edict — it happens because someone owns it. Each tool has a named Champion responsible for the team&rsquo;s adoption, the weekly training nudges, and the first-line support. Champions report to PRAXIS (operations) weekly.</p>

      <div class="champions-list">
        <div class="champ">
          <div class="ch-num">1</div>
          <div class="champ-detail"><strong>Wollem AI · Champion</strong>VANGUARD lead · runs daily Wollem clinic, Mondays</div>
        </div>
        <div class="champ">
          <div class="ch-num">2</div>
          <div class="champ-detail"><strong>Task Manager · Champion</strong>PRAXIS lead · enforces Friday cadence</div>
        </div>
        <div class="champ">
          <div class="ch-num">3</div>
          <div class="champ-detail"><strong>Partner Engagement · Champion</strong>LEGATE lead · weekly deal-reg audit</div>
        </div>
        <div class="champ">
          <div class="ch-num">4</div>
          <div class="champ-detail"><strong>Surge Enabler · Champion</strong>CONSILIUM lead · cert tracker review</div>
        </div>
        <div class="champ">
          <div class="ch-num">5</div>
          <div class="champ-detail"><strong>Proposal Builder · Champion</strong>ARSENAL lead · template library curator</div>
        </div>
        <div class="champ">
          <div class="ch-num">6</div>
          <div class="champ-detail"><strong>Client Hub · Champion</strong>FOUNDRY lead · CSAT and NRR tracker</div>
        </div>
      </div>
    </div>

    <!-- Training calendar -->
    <div style="margin-top: 56px;">
      <div class="eyebrow">TRAINING CALENDAR · WEEK 1–4 INTENSIVE</div>
      <h2 class="section-title" style="font-size: clamp(28px, 3.6vw, 42px);">Week-by-week, hands-on training.</h2>
      <p class="section-desc">The first month is a structured onboarding sprint. After that, weekly Champion-led sessions sustain momentum.</p>

      <div style="margin-top: 32px; display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px;">
        <div style="background: white; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; box-shadow: var(--shadow-sm);">
          <div style="padding: 14px 18px; background: var(--teal); color: white; font-weight: 800; font-size: 13px; letter-spacing: 0.18em; text-align: center;">WEEK 1</div>
          <div style="padding: 22px;">
            <h4 style="font-size: 18px; margin-bottom: 12px;">Install &amp; Login</h4>
            <p style="font-size: 13px; color: var(--text-muted); line-height: 1.5;">All 34 team members log in to every tool. Profile setup. First daily standup in Task Manager.</p>
          </div>
        </div>
        <div style="background: white; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; box-shadow: var(--shadow-sm);">
          <div style="padding: 14px 18px; background: var(--teal); color: white; font-weight: 800; font-size: 13px; letter-spacing: 0.18em; text-align: center;">WEEK 2</div>
          <div style="padding: 22px;">
            <h4 style="font-size: 18px; margin-bottom: 12px;">Wollem &amp; Tasks</h4>
            <p style="font-size: 13px; color: var(--text-muted); line-height: 1.5;">Sales reps run first customer call with Wollem live. Pre-brief habit installed. Daily Wollem clinic Mondays.</p>
          </div>
        </div>
        <div style="background: white; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; box-shadow: var(--shadow-sm);">
          <div style="padding: 14px 18px; background: var(--teal); color: white; font-weight: 800; font-size: 13px; letter-spacing: 0.18em; text-align: center;">WEEK 3</div>
          <div style="padding: 22px;">
            <h4 style="font-size: 18px; margin-bottom: 12px;">Partners &amp; Proposals</h4>
            <p style="font-size: 13px; color: var(--text-muted); line-height: 1.5;">First deal registered through Partner Engagement. First interactive proposal shipped through Builder.</p>
          </div>
        </div>
        <div style="background: white; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; box-shadow: var(--shadow-sm);">
          <div style="padding: 14px 18px; background: var(--teal); color: white; font-weight: 800; font-size: 13px; letter-spacing: 0.18em; text-align: center;">WEEK 4</div>
          <div style="padding: 22px;">
            <h4 style="font-size: 18px; margin-bottom: 12px;">Friday Cadence Live</h4>
            <p style="font-size: 13px; color: var(--text-muted); line-height: 1.5;">First SURGE Command Centre dashboard published. First customer onboarded to Client Hub. Cadence is muscle memory.</p>
          </div>
        </div>
      </div>
    </div>

  </div>

  <div class="footer">
    <div class="fbig">SURGE OS · v 1.0 · LIVE</div>
    Operating system for SURGE · Seven tools · Three layers · One stack · Vinosh Jacob, Chief Strategy & Growth · SURGE Head
  </div>

</section>

<script>
  // ============ TAB NAV ============
  const tabs = document.querySelectorAll('.tab');
  const panels = document.querySelectorAll('.panel');
  function goTab(name) {
    tabs.forEach(t => t.classList.toggle('active', t.dataset.tab === name));
    panels.forEach(p => p.classList.toggle('active', p.id === name));
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
  tabs.forEach(t => t.addEventListener('click', () => goTab(t.dataset.tab)));

  document.addEventListener('keydown', (e) => {
    if (e.target.isContentEditable) return;
    if (document.body.classList.contains('edit-mode')) return;
    const order = ['overview','tools','roles','execution','rollout'];
    const cur = document.querySelector('.tab.active').dataset.tab;
    const idx = order.indexOf(cur);
    if (e.key === 'ArrowRight' && idx < order.length - 1) goTab(order[idx + 1]);
    if (e.key === 'ArrowLeft' && idx > 0) goTab(order[idx - 1]);
  });

  // ============ PRESENT (FULLSCREEN) MODE ============
  const presentBtn = document.getElementById('presentToggle');
  function isFs() { return !!(document.fullscreenElement || document.webkitFullscreenElement); }
  function enterFs() {
    const el = document.documentElement;
    (el.requestFullscreen || el.webkitRequestFullscreen || el.msRequestFullscreen).call(el);
  }
  function exitFs() {
    (document.exitFullscreen || document.webkitExitFullscreen || document.msExitFullscreen).call(document);
  }
  function togglePresent() {
    if (isFs()) { exitFs(); } else { enterFs(); }
  }
  if (presentBtn) presentBtn.addEventListener('click', togglePresent);

  // Sync the body class + button state when fullscreen actually changes
  // (covers user pressing Esc to exit)
  function syncPresentState() {
    const on = isFs();
    document.body.classList.toggle('presenting', on);
    if (presentBtn) {
      presentBtn.classList.toggle('active', on);
      presentBtn.textContent = on ? '✕ Exit' : '⛶ Present';
      presentBtn.title = on ? 'Exit presenting (Esc or F)' : 'Present · fullscreen (F)';
    }
  }
  document.addEventListener('fullscreenchange', syncPresentState);
  document.addEventListener('webkitfullscreenchange', syncPresentState);

  // Keyboard shortcut: F to enter/exit presenting (ignored while editing)
  document.addEventListener('keydown', (e) => {
    if (e.target.isContentEditable) return;
    if (document.body.classList.contains('edit-mode')) return;
    if (e.key === 'f' || e.key === 'F') {
      e.preventDefault();
      togglePresent();
    }
  });

  // ============ EDIT MODE ============
  const EDIT_KEY = 'surge_os_edits_v1';
  const editToggleBtn = document.getElementById('editToggle');
  const editBanner = document.getElementById('editBanner');
  const editDone = document.getElementById('editDone');
  const editReset = document.getElementById('editReset');
  const saveToast = document.getElementById('saveToast');

  const SELECTORS = [
    '.panel h1', '.panel h2', '.panel h3', '.panel h4', '.panel h5',
    '.panel p', '.panel li',
    '.panel .tc-name', '.panel .tc-value', '.panel .tc-body', '.panel .tc-kpi',
    '.panel .rc-name', '.panel .rc-empower',
    '.panel .principle h4', '.panel .principle p',
    '.panel .gate-card h4', '.panel .gate-card .g-detail',
    '.panel .ll-name', '.panel .ll-desc',
    '.panel .ot-name', '.panel .ot-value',
    '.panel .hero-title', '.panel .hero-sub', '.panel .section-title', '.panel .section-desc',
    '.panel .hero-card h3'
  ];
  const EXCLUDE = ['.topbar', '.tabs', '.tab', '.edit-banner', 'a[href]', 'button:not(.tab)', '.tc-link', '.btn', '.qr-col'].join(', ');

  let EDITABLES = [];
  function hashText(s) {
    let h = 5381;
    for (let i = 0; i < s.length; i++) { h = ((h << 5) + h) + s.charCodeAt(i); h |= 0; }
    return 'h' + (h >>> 0).toString(36);
  }
  function findEditables() {
    const seen = new Set();
    const out = [];
    SELECTORS.forEach(sel => {
      document.querySelectorAll(sel).forEach(el => {
        if (seen.has(el)) return;
        if (el.closest(EXCLUDE)) return;
        seen.add(el);
        out.push(el);
      });
    });
    return out;
  }
  function initEditables() {
    EDITABLES = findEditables();
    const ids = {};
    EDITABLES.forEach(el => {
      const text = (el.textContent || '').trim().slice(0, 200).replace(/\s+/g, ' ');
      const base = hashText(text) || 'h0';
      ids[base] = (ids[base] || 0) + 1;
      el.dataset.editId = ids[base] > 1 ? base + '_' + ids[base] : base;
      el.classList.add('is-editable');
    });
    restoreEdits();
  }
  function storage() { try { return JSON.parse(localStorage.getItem(EDIT_KEY) || '{}'); } catch { return {}; } }
  function saveStorage(o) { try { localStorage.setItem(EDIT_KEY, JSON.stringify(o)); } catch (e) {} }
  function restoreEdits() {
    const data = storage();
    let n = 0;
    EDITABLES.forEach(el => {
      const id = el.dataset.editId;
      if (data[id] !== undefined && data[id] !== null) {
        el.innerHTML = data[id];
        el.classList.add('edited');
        n++;
      }
    });
    if (n > 0) showToast('Restored ' + n + ' edit' + (n === 1 ? '' : 's'));
  }
  let saveTimer = null;
  function saveEdit(el) {
    const id = el.dataset.editId;
    if (!id) return;
    const data = storage();
    data[id] = el.innerHTML;
    saveStorage(data);
    el.classList.add('edited');
    clearTimeout(saveTimer);
    saveTimer = setTimeout(() => showToast('Saved'), 250);
  }
  let toastTimer = null;
  function showToast(msg) {
    saveToast.querySelector('span:nth-child(2)').textContent = msg || 'Saved';
    saveToast.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => saveToast.classList.remove('show'), 1600);
  }
  function setEditMode(on) {
    document.body.classList.toggle('edit-mode', on);
    editToggleBtn.classList.toggle('active', on);
    editBanner.classList.toggle('show', on);
    EDITABLES.forEach(el => {
      if (on) { el.setAttribute('contenteditable', 'true'); el.setAttribute('spellcheck', 'true'); }
      else { el.removeAttribute('contenteditable'); }
    });
    showToast(on ? 'Edit mode ON' : 'Edit mode OFF');
  }
  editToggleBtn.addEventListener('click', () => setEditMode(!document.body.classList.contains('edit-mode')));
  editDone.addEventListener('click', () => setEditMode(false));
  editReset.addEventListener('click', () => {
    if (!confirm('Reset all edits? Originals restored on reload.')) return;
    localStorage.removeItem(EDIT_KEY);
    location.reload();
  });

  document.addEventListener('input', (e) => {
    if (!document.body.classList.contains('edit-mode')) return;
    const el = e.target.closest('[data-edit-id]');
    if (el) saveEdit(el);
  }, true);
  document.addEventListener('keydown', (e) => {
    if (!document.body.classList.contains('edit-mode')) return;
    if (!e.target.isContentEditable) return;
    if (e.key === 'Enter' && !e.shiftKey) {
      const tag = e.target.tagName;
      if (tag === 'H1' || tag === 'H2' || tag === 'H3' || tag === 'H4') { e.preventDefault(); e.target.blur(); }
    }
    if (e.key === 'Escape') { e.preventDefault(); e.target.blur(); }
  });

  try {
    initEditables();
    console.log('[SURGE OS] Edit mode initialized with ' + EDITABLES.length + ' editable elements.');
  } catch (err) {
    console.error('[SURGE OS] Edit init failed:', err);
  }
</script>
</body>
</html>
