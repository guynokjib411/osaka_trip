# osaka_trip<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#EA4C89">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="🇯🇵 Osaka Trip">
<title>🇯🇵 Osaka Japan Trip 2026</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

  :root {
    --pink: #EA4C89;
    --pink-light: #FFF0F7;
    --pink-mid: #FFD6EA;
    --navy: #1A237E;
    --navy-mid: #2D5F8A;
    --sky: #5BA4CF;
    --sky-light: #E3F2FD;
    --purple: #6C3FC5;
    --purple-light: #EDE7F6;
    --green: #2E7D32;
    --green-light: #E8F5E9;
    --amber: #E65100;
    --amber-light: #FFF3E0;
    --red: #C62828;
    --red-light: #FFEBEE;
    --gold: #F57F17;
    --bg: #F8F6FF;
    --card: #FFFFFF;
    --text: #1A1A2E;
    --text-muted: #6B7280;
    --border: #E5E7EB;
    --shadow: 0 2px 12px rgba(234,76,137,0.10);
    --radius: 16px;
    --radius-sm: 10px;
    --font-th: 'Noto Sans Thai', sans-serif;
    --font-en: 'Space Grotesk', sans-serif;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    font-family: var(--font-th);
    background: var(--bg);
    color: var(--text);
    max-width: 430px;
    margin: 0 auto;
    min-height: 100vh;
    padding-bottom: 80px;
    overflow-x: hidden;
  }

  /* ── HEADER ── */
  .header {
    background: linear-gradient(135deg, #EA4C89 0%, #6C3FC5 60%, #2D5F8A 100%);
    padding: 20px 16px 28px;
    color: white;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 4px 20px rgba(106,63,197,0.25);
  }
  .header-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
  .header-title { font-family: var(--font-en); font-size: 22px; font-weight: 700; letter-spacing: -0.5px; }
  .header-sub { font-size: 12px; opacity: 0.85; margin-top: 2px; }
  .notif-btn {
    width: 38px; height: 38px; border-radius: 50%;
    background: rgba(255,255,255,0.2);
    border: none; color: white; font-size: 18px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; position: relative;
    backdrop-filter: blur(4px);
  }
  .notif-badge {
    position: absolute; top: -2px; right: -2px;
    width: 14px; height: 14px; background: #FFD600;
    border-radius: 50%; font-size: 8px; color: #000;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700;
  }

  /* ── WEATHER BANNER ── */
  .weather-banner {
    margin: 12px 16px 0;
    background: linear-gradient(90deg, #0288D1, #0097A7);
    border-radius: var(--radius-sm);
    padding: 10px 14px;
    color: white;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    cursor: pointer;
  }
  .weather-icon { font-size: 28px; }
  .weather-text { flex: 1; }
  .weather-temp { font-size: 20px; font-weight: 700; font-family: var(--font-en); }
  .weather-warn {
    background: rgba(255,200,0,0.25);
    border-radius: 6px;
    padding: 2px 6px;
    font-size: 11px;
    margin-top: 2px;
    display: inline-block;
  }

  /* ── TRIP COUNTDOWN ── */
  .countdown {
    margin: 12px 16px 0;
    background: var(--card);
    border-radius: var(--radius-sm);
    padding: 12px 14px;
    display: flex;
    align-items: center;
    gap: 12px;
    box-shadow: var(--shadow);
    border: 1px solid var(--pink-mid);
  }
  .countdown-num { font-size: 32px; font-weight: 700; color: var(--pink); font-family: var(--font-en); line-height: 1; }
  .countdown-label { font-size: 11px; color: var(--text-muted); margin-top: 2px; }
  .countdown-flag { font-size: 36px; margin-left: auto; }

  /* ── NAV TABS ── */
  .nav-tabs {
    display: flex;
    background: var(--card);
    position: fixed;
    bottom: 0; left: 50%;
    transform: translateX(-50%);
    width: 100%; max-width: 430px;
    z-index: 200;
    border-top: 1px solid var(--border);
    box-shadow: 0 -4px 20px rgba(0,0,0,0.08);
  }
  .nav-tab {
    flex: 1; padding: 10px 0 6px;
    display: flex; flex-direction: column;
    align-items: center; gap: 3px;
    font-size: 10px; color: var(--text-muted);
    cursor: pointer; border: none;
    background: transparent; transition: color 0.2s;
  }
  .nav-tab.active { color: var(--pink); }
  .nav-tab-icon { font-size: 20px; }

  /* ── PAGES ── */
  .page { display: none; padding: 12px 16px; }
  .page.active { display: block; }

  /* ── SECTION HEADING ── */
  .section-title {
    font-size: 15px; font-weight: 700;
    color: var(--navy); margin: 16px 0 8px;
    display: flex; align-items: center; gap: 6px;
  }
  .section-title::after {
    content: ''; flex: 1; height: 1px;
    background: linear-gradient(90deg, var(--pink-mid), transparent);
  }

  /* ── DAY SELECTOR ── */
  .day-scroll {
    display: flex; gap: 8px;
    overflow-x: auto; padding-bottom: 4px;
    scrollbar-width: none; -webkit-overflow-scrolling: touch;
    margin: 12px -16px; padding: 4px 16px;
  }
  .day-scroll::-webkit-scrollbar { display: none; }
  .day-chip {
    flex-shrink: 0;
    padding: 8px 14px;
    border-radius: 20px;
    border: 2px solid var(--border);
    background: var(--card);
    cursor: pointer;
    text-align: center;
    font-size: 12px;
    transition: all 0.2s;
    min-width: 64px;
  }
  .day-chip.active {
    background: var(--pink);
    border-color: var(--pink);
    color: white;
    font-weight: 600;
    box-shadow: 0 4px 12px rgba(234,76,137,0.3);
  }
  .day-chip-num { font-size: 16px; font-weight: 700; display: block; }
  .day-chip-date { font-size: 10px; opacity: 0.75; }

  /* ── TIMELINE ── */
  .timeline { position: relative; }
  .timeline-item {
    display: flex; gap: 12px;
    margin-bottom: 12px;
    position: relative;
  }
  .timeline-left {
    display: flex; flex-direction: column; align-items: center;
    flex-shrink: 0; width: 48px;
  }
  .tl-time { font-size: 11px; font-weight: 600; color: var(--navy-mid); font-family: var(--font-en); text-align: center; }
  .tl-dot {
    width: 32px; height: 32px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 16px; margin: 4px 0;
    background: var(--pink-light);
    border: 2px solid var(--pink-mid);
    flex-shrink: 0;
  }
  .tl-line {
    width: 2px; flex: 1;
    background: linear-gradient(180deg, var(--pink-mid), transparent);
    min-height: 20px;
  }
  .tl-card {
    flex: 1; background: var(--card);
    border-radius: var(--radius-sm);
    padding: 11px 13px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border);
    cursor: pointer;
    transition: transform 0.15s, box-shadow 0.15s;
  }
  .tl-card:active { transform: scale(0.98); }
  .tl-card.done { opacity: 0.55; }
  .tl-card.current {
    border-color: var(--pink);
    box-shadow: 0 4px 20px rgba(234,76,137,0.2);
    background: var(--pink-light);
  }
  .tl-loc { font-size: 13px; font-weight: 700; color: var(--navy); margin-bottom: 3px; }
  .tl-act { font-size: 12px; color: var(--text-muted); line-height: 1.5; }
  .tl-tags { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 7px; }
  .tag {
    font-size: 10px; padding: 2px 8px; border-radius: 20px; font-weight: 500;
  }
  .tag-cost { background: var(--purple-light); color: var(--purple); }
  .tag-food { background: var(--amber-light); color: var(--amber); }
  .tag-transport { background: var(--green-light); color: var(--green); }
  .tag-photo { background: var(--sky-light); color: var(--navy-mid); }
  .tag-warn { background: var(--red-light); color: var(--red); }
  .map-btn {
    display: inline-flex; align-items: center; gap: 4px;
    font-size: 11px; color: var(--sky); font-weight: 600;
    text-decoration: none; margin-top: 6px;
    background: var(--sky-light); padding: 3px 9px; border-radius: 20px;
  }

  /* ── EXPAND DETAIL ── */
  .tl-detail {
    display: none;
    margin-top: 8px; padding-top: 8px;
    border-top: 1px dashed var(--border);
    font-size: 12px; color: var(--text-muted);
    line-height: 1.7;
  }
  .tl-detail.open { display: block; }

  /* ── CHECKLIST ── */
  .checklist-group { margin-bottom: 16px; }
  .checklist-group-title {
    font-size: 13px; font-weight: 700; color: var(--navy);
    margin-bottom: 8px; display: flex; align-items: center; gap: 6px;
  }
  .check-item {
    display: flex; align-items: center; gap: 10px;
    padding: 10px 12px; background: var(--card);
    border-radius: var(--radius-sm); margin-bottom: 6px;
    cursor: pointer; border: 1.5px solid var(--border);
    transition: all 0.2s;
  }
  .check-item.checked { background: var(--green-light); border-color: #A5D6A7; }
  .check-box {
    width: 22px; height: 22px; border-radius: 6px;
    border: 2px solid var(--border); flex-shrink: 0;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px; transition: all 0.2s;
    background: white;
  }
  .check-item.checked .check-box {
    background: var(--green); border-color: var(--green); color: white;
  }
  .check-label { font-size: 13px; flex: 1; }
  .check-item.checked .check-label { text-decoration: line-through; color: var(--text-muted); }
  .check-sub { font-size: 11px; color: var(--text-muted); }
  .checklist-progress {
    background: var(--card); border-radius: var(--radius-sm);
    padding: 12px 14px; margin-bottom: 12px;
    border: 1px solid var(--pink-mid);
  }
  .progress-bar {
    height: 8px; background: var(--border);
    border-radius: 4px; margin-top: 8px; overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--pink), var(--purple));
    border-radius: 4px; transition: width 0.4s ease;
  }

  /* ── RPG CLASS SYSTEM ── */
  @keyframes expFill {
    from { width: 0%; }
  }
  @keyframes levelUp {
    0%   { transform: scale(1); }
    40%  { transform: scale(1.25); filter: brightness(1.4); }
    70%  { transform: scale(0.95); }
    100% { transform: scale(1); }
  }
  @keyframes sparkle {
    0%,100% { opacity:0; transform:scale(0) rotate(0deg); }
    50%      { opacity:1; transform:scale(1) rotate(180deg); }
  }
  @keyframes floatUp {
    0%   { opacity:1; transform:translateY(0); }
    100% { opacity:0; transform:translateY(-40px); }
  }
  .rpg-section-title {
    font-size:11px; font-weight:700; letter-spacing:2px;
    text-transform:uppercase; color:var(--text-muted);
    margin:16px 0 10px; display:flex; align-items:center; gap:8px;
  }
  .rpg-section-title::before, .rpg-section-title::after {
    content:''; flex:1; height:1px;
    background:linear-gradient(90deg,transparent,var(--border),transparent);
  }
  .rpg-class-card {
    border-radius:16px; padding:14px 16px; margin-bottom:10px;
    position:relative; overflow:hidden; cursor:pointer;
    transition:transform 0.15s, box-shadow 0.2s;
    border:2px solid transparent;
  }
  .rpg-class-card:active { transform:scale(0.97); }
  .rpg-class-card.dominant { border-color:rgba(255,255,255,0.4); }
  .rpg-card-bg {
    position:absolute; inset:0;
    opacity:0.12; font-size:80px;
    display:flex; align-items:center; justify-content:flex-end;
    padding-right:12px; pointer-events:none; line-height:1;
  }
  .rpg-card-top {
    display:flex; align-items:center; gap:10px; margin-bottom:8px;
    position:relative;
  }
  .rpg-class-icon {
    width:42px; height:42px; border-radius:12px;
    display:flex; align-items:center; justify-content:center;
    font-size:22px; flex-shrink:0;
    background:rgba(255,255,255,0.25);
  }
  .rpg-class-name { font-size:16px; font-weight:800; color:white; line-height:1.1; }
  .rpg-class-title { font-size:11px; color:rgba(255,255,255,0.8); margin-top:1px; }
  .rpg-lv {
    margin-left:auto; background:rgba(0,0,0,0.2);
    border-radius:8px; padding:3px 9px;
    font-size:12px; font-weight:800; color:white;
    font-family:var(--font-en); letter-spacing:0.5px;
  }
  .rpg-exp-wrap {
    background:rgba(0,0,0,0.2); border-radius:8px;
    padding:2px; position:relative; overflow:hidden;
  }
  .rpg-exp-bar {
    height:10px; border-radius:6px;
    transition:width 0.6s cubic-bezier(.34,1.56,.64,1);
    background:linear-gradient(90deg,rgba(255,255,255,0.6),white);
    position:relative; min-width:4px;
  }
  .rpg-exp-bar::after {
    content:''; position:absolute; inset:0;
    background:linear-gradient(90deg,transparent 60%,rgba(255,255,255,0.5));
    border-radius:6px;
    animation:shimmer 1.5s infinite;
  }
  @keyframes shimmer {
    0%   { transform:translateX(-100%); }
    100% { transform:translateX(200%); }
  }
  .rpg-exp-label {
    display:flex; justify-content:space-between;
    font-size:10px; color:rgba(255,255,255,0.75);
    margin-top:5px; font-family:var(--font-en);
  }
  .rpg-total-card {
    background:linear-gradient(135deg,#2D1B69,#11998e);
    border-radius:16px; padding:16px; margin-bottom:12px;
    color:white; position:relative; overflow:hidden;
  }
  .rpg-total-card::before {
    content:'⚔️'; position:absolute; right:16px; top:50%;
    transform:translateY(-50%); font-size:60px; opacity:0.12;
  }
  .rpg-total-label { font-size:11px; opacity:0.75; margin-bottom:4px; }
  .rpg-total-amount { font-size:34px; font-weight:800; font-family:var(--font-en); line-height:1; }
  .rpg-total-sub { font-size:12px; opacity:0.8; margin-top:4px; }
  .rpg-total-bar-wrap {
    height:8px; background:rgba(255,255,255,0.15);
    border-radius:4px; margin-top:12px; overflow:hidden;
  }
  .rpg-total-bar {
    height:100%; border-radius:4px;
    background:linear-gradient(90deg,#FFD700,#FF6B6B);
    transition:width 0.6s ease;
  }
  .dominant-badge {
    display:inline-flex; align-items:center; gap:4px;
    background:rgba(255,215,0,0.25); border:1px solid rgba(255,215,0,0.5);
    border-radius:20px; padding:3px 8px;
    font-size:10px; font-weight:700; color:#FFD700;
    margin-top:6px;
  }
    background:var(--card); border-radius:16px;
    padding:14px; margin-bottom:12px;
    border:2px dashed var(--pink-mid);
    box-shadow:var(--shadow);
  }
  .rpg-add-title {
    font-size:13px; font-weight:800; color:var(--navy);
    margin-bottom:10px; display:flex; align-items:center; gap:6px;
  }
  .level-up-toast {
    position:fixed; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(0);
    background:linear-gradient(135deg,#FFD700,#FF6B35);
    color:white; padding:16px 28px; border-radius:20px;
    font-size:20px; font-weight:800; z-index:3000;
    text-align:center; pointer-events:none;
    transition:transform 0.3s cubic-bezier(.34,1.56,.64,1), opacity 0.3s;
    opacity:0; box-shadow:0 8px 32px rgba(255,107,53,0.5);
    white-space:nowrap;
  }
  .level-up-toast.show {
    transform:translate(-50%,-50%) scale(1); opacity:1;
  }
  .float-text {
    position:fixed; font-size:14px; font-weight:800;
    color:#FFD700; pointer-events:none; z-index:2999;
    animation:floatUp 1s ease-out forwards;
    text-shadow:0 2px 8px rgba(0,0,0,0.4);
  }
  .rpg-expense-item {
    display:flex; align-items:center; gap:10px;
    background:var(--card); border-radius:12px;
    padding:10px 12px; margin-bottom:6px;
    border-left:4px solid var(--border);
    box-shadow:var(--shadow);
  }

  /* ── BUDGET ── */
  .budget-summary {
    background: linear-gradient(135deg, var(--purple), var(--navy));
    color: white; border-radius: var(--radius);
    padding: 16px; margin-bottom: 12px;
  }
  .budget-total { font-size: 11px; opacity: 0.8; margin-bottom: 4px; }
  .budget-amount { font-size: 32px; font-weight: 700; font-family: var(--font-en); }
  .budget-sub { font-size: 11px; opacity: 0.75; }
  .budget-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 12px; }
  .budget-card {
    background: var(--card); border-radius: var(--radius-sm);
    padding: 12px; text-align: center;
    box-shadow: var(--shadow); border: 1px solid var(--border);
  }
  .budget-card-emoji { font-size: 22px; margin-bottom: 4px; }
  .budget-card-label { font-size: 11px; color: var(--text-muted); }
  .budget-card-val { font-size: 16px; font-weight: 700; color: var(--navy); font-family: var(--font-en); }
  .budget-card-thb { font-size: 10px; color: var(--text-muted); }

  /* expense logger */
  .expense-form {
    background: var(--card); border-radius: var(--radius);
    padding: 14px; box-shadow: var(--shadow);
    border: 1px solid var(--border); margin-bottom: 12px;
  }
  .expense-form h3 { font-size: 14px; font-weight: 700; color: var(--navy); margin-bottom: 10px; }
  .input-row { display: flex; gap: 8px; margin-bottom: 8px; }
  .input-row input, .input-row select {
    flex: 1; padding: 10px 12px;
    border: 1.5px solid var(--border); border-radius: var(--radius-sm);
    font-family: var(--font-th); font-size: 13px; color: var(--text);
    background: var(--bg); outline: none;
  }
  .input-row input:focus, .input-row select:focus { border-color: var(--pink); }
  .btn-add {
    width: 100%; padding: 11px;
    background: linear-gradient(90deg, var(--pink), var(--purple));
    color: white; border: none; border-radius: var(--radius-sm);
    font-size: 14px; font-weight: 600;
    font-family: var(--font-th); cursor: pointer;
    box-shadow: 0 4px 12px rgba(234,76,137,0.3);
  }
  .expense-list { display: flex; flex-direction: column; gap: 6px; }
  .expense-item {
    display: flex; align-items: center; gap: 10px;
    background: var(--card); border-radius: var(--radius-sm);
    padding: 10px 12px; box-shadow: var(--shadow);
    border: 1px solid var(--border);
  }
  .expense-cat { font-size: 20px; width: 32px; text-align: center; }
  .expense-name { flex: 1; font-size: 13px; font-weight: 500; }
  .expense-meta { font-size: 11px; color: var(--text-muted); }
  .expense-amount { font-weight: 700; font-size: 14px; font-family: var(--font-en); color: var(--navy); }
  .expense-del { color: var(--text-muted); font-size: 16px; cursor: pointer; padding: 4px; }

  /* split calculator */
  .split-box {
    background: linear-gradient(90deg, var(--green-light), #F0FFF4);
    border-radius: var(--radius-sm); padding: 12px 14px;
    border: 1px solid #A5D6A7; margin-top: 12px;
  }
  .split-box h3 { font-size: 13px; font-weight: 700; color: var(--green); margin-bottom: 6px; }
  .split-row { display: flex; justify-content: space-between; align-items: center; padding: 4px 0; font-size: 13px; }
  .split-amount { font-weight: 700; font-family: var(--font-en); color: var(--navy); }

  /* ── NOTIFICATION PANEL ── */
  .notif-panel {
    display: none; position: fixed; top: 0; left: 50%;
    transform: translateX(-50%);
    width: 100%; max-width: 430px;
    height: 100vh; background: rgba(0,0,0,0.5);
    z-index: 1000; backdrop-filter: blur(4px);
  }
  .notif-panel.open { display: flex; align-items: flex-end; }
  .notif-sheet {
    width: 100%; background: var(--card);
    border-radius: 24px 24px 0 0; padding: 20px 16px 32px;
    max-height: 80vh; overflow-y: auto;
  }
  .notif-handle {
    width: 40px; height: 4px; background: var(--border);
    border-radius: 2px; margin: 0 auto 16px;
  }
  .notif-item {
    display: flex; gap: 12px; align-items: flex-start;
    padding: 12px; background: var(--bg);
    border-radius: var(--radius-sm); margin-bottom: 8px;
    border-left: 3px solid var(--pink);
  }
  .notif-icon { font-size: 22px; }
  .notif-title { font-size: 13px; font-weight: 700; }
  .notif-body { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
  .notif-time { font-size: 11px; color: var(--pink); font-weight: 600; margin-top: 4px; }
  .btn-enable-notif {
    width: 100%; padding: 14px;
    background: linear-gradient(90deg, var(--pink), var(--purple));
    color: white; border: none; border-radius: var(--radius-sm);
    font-size: 15px; font-weight: 700;
    font-family: var(--font-th); cursor: pointer;
    margin-top: 8px;
    box-shadow: 0 4px 16px rgba(234,76,137,0.35);
  }
  #notif-status {
    text-align: center; font-size: 12px;
    color: var(--text-muted); margin-top: 8px;
  }

  /* ── WEATHER MODAL ── */
  .weather-modal {
    display: none; position: fixed; top: 0; left: 50%;
    transform: translateX(-50%);
    width: 100%; max-width: 430px;
    height: 100vh; background: rgba(0,0,0,0.5);
    z-index: 1000; backdrop-filter: blur(4px);
    align-items: center; justify-content: center;
  }
  .weather-modal.open { display: flex; }
  .weather-card {
    background: linear-gradient(135deg, #0288D1, #004D99);
    color: white; border-radius: var(--radius);
    padding: 24px 20px; margin: 20px;
    width: 100%;
  }
  .weather-days { display: grid; grid-template-columns: repeat(4,1fr); gap: 8px; margin-top: 16px; }
  .weather-day {
    background: rgba(255,255,255,0.15);
    border-radius: var(--radius-sm); padding: 10px 6px; text-align: center;
  }
  .weather-day-name { font-size: 10px; opacity: 0.8; }
  .weather-day-icon { font-size: 22px; margin: 4px 0; }
  .weather-day-temp { font-size: 13px; font-weight: 700; }
  .weather-tip {
    background: rgba(255,220,0,0.2); border-radius: var(--radius-sm);
    padding: 10px 12px; margin-top: 12px; font-size: 12px;
  }
  .modal-close {
    width: 100%; padding: 12px;
    background: rgba(255,255,255,0.2);
    color: white; border: none; border-radius: var(--radius-sm);
    font-size: 14px; font-weight: 600; font-family: var(--font-th);
    cursor: pointer; margin-top: 12px;
  }

  /* ── EDIT MODAL ── */
  .edit-modal {
    display: none; position: fixed; top: 0; left: 50%;
    transform: translateX(-50%);
    width: 100%; max-width: 430px;
    height: 100vh; background: rgba(0,0,0,0.55);
    z-index: 1500; backdrop-filter: blur(4px);
    align-items: flex-end; justify-content: center;
  }
  .edit-modal.open { display: flex; }
  .edit-sheet {
    width: 100%; background: var(--card);
    border-radius: 24px 24px 0 0;
    padding: 20px 16px 36px;
  }
  .edit-handle {
    width: 40px; height: 4px; background: var(--border);
    border-radius: 2px; margin: 0 auto 16px;
  }
  .edit-sheet h3 { font-size:15px; font-weight:700; color:var(--navy); margin-bottom:14px; }
  .edit-field { margin-bottom:10px; }
  .edit-field label { font-size:11px; font-weight:600; color:var(--text-muted); display:block; margin-bottom:4px; }
  .edit-field input, .edit-field select {
    width:100%; padding:10px 12px;
    border:1.5px solid var(--border); border-radius:var(--radius-sm);
    font-family:var(--font-th); font-size:13px; color:var(--text);
    background:var(--bg); outline:none;
  }
  .edit-field input:focus { border-color:var(--pink); }
  .edit-actions { display:flex; gap:8px; margin-top:14px; }
  .btn-save {
    flex:1; padding:12px; border:none; border-radius:var(--radius-sm);
    background:linear-gradient(90deg,var(--pink),var(--purple));
    color:white; font-size:14px; font-weight:700;
    font-family:var(--font-th); cursor:pointer;
  }
  .btn-del-item {
    padding:12px 16px; border:none; border-radius:var(--radius-sm);
    background:var(--red-light); color:var(--red);
    font-size:14px; font-weight:700;
    font-family:var(--font-th); cursor:pointer;
  }
  .btn-cancel-edit {
    padding:12px 16px; border:1.5px solid var(--border);
    border-radius:var(--radius-sm); background:white;
    color:var(--text-muted); font-size:14px; font-weight:600;
    font-family:var(--font-th); cursor:pointer;
  }
  .item-actions {
    display: flex; gap:6px; flex-shrink:0; align-items:center;
  }
  .btn-edit-icon {
    font-size:15px; cursor:pointer; padding:4px 5px;
    color:var(--navy-mid); opacity:0.6;
    transition:opacity 0.15s;
  }
  .btn-edit-icon:hover { opacity:1; }

  /* ── TOAST ── */
  .toast {
    position: fixed; bottom: 90px; left: 50%;
    transform: translateX(-50%) translateY(20px);
    background: var(--navy); color: white;
    padding: 10px 20px; border-radius: 20px;
    font-size: 13px; font-weight: 500;
    z-index: 2000; opacity: 0;
    transition: all 0.3s; white-space: nowrap;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <div class="header-top">
    <div>
      <div class="header-title">🇯🇵 Osaka Trip 2026</div>
      <div class="header-sub">29 ส.ค. – 5 ก.ย. 2026 · 4 คน · 8 วัน</div>
    </div>
    <button class="notif-btn" onclick="openNotif()">
      🔔
      <span class="notif-badge" id="badge">3</span>
    </button>
  </div>
</div>

<!-- WEATHER BANNER -->
<div class="weather-banner" onclick="openWeather()">
  <div class="weather-icon">⛅</div>
  <div class="weather-text">
    <div class="weather-temp">32°C · Osaka</div>
    <div style="font-size:11px;opacity:0.9;">ความชื้น 82% · ช่วงนั้น</div>
    <span class="weather-warn">⚠️ ฤดูไต้ฝุ่น – เช็คก่อนออกเดิน</span>
  </div>
  <div style="font-size:20px;opacity:0.7;">›</div>
</div>

<!-- COUNTDOWN -->
<div class="countdown" style="margin:12px 16px 0;">
  <div style="flex:1;">
    <div style="font-size:11px;color:var(--text-muted);margin-bottom:4px;">⏳ นับถอยหลังสู่ญี่ปุ่น</div>

    <!-- Normal countdown -->
    <div id="cd-box" style="display:flex;flex-direction:column;gap:4px;">
      <div style="display:flex;gap:8px;align-items:flex-end;">
        <div style="text-align:center;">
          <div class="countdown-num" id="cd-days">--</div>
          <div class="countdown-label">วัน</div>
        </div>
        <div style="font-size:24px;font-weight:700;color:var(--pink);margin-bottom:4px;">:</div>
        <div style="text-align:center;">
          <div class="countdown-num" id="cd-hours" style="font-size:24px;">--</div>
          <div class="countdown-label">ชม.</div>
        </div>
        <div style="font-size:24px;font-weight:700;color:var(--pink);margin-bottom:4px;">:</div>
        <div style="text-align:center;">
          <div class="countdown-num" id="cd-mins" style="font-size:24px;">--</div>
          <div class="countdown-label">นาที</div>
        </div>
        <div style="font-size:24px;font-weight:700;color:var(--pink);margin-bottom:4px;">:</div>
        <div style="text-align:center;">
          <div class="countdown-num" id="cd-secs" style="font-size:24px;color:var(--purple);">--</div>
          <div class="countdown-label">วินาที</div>
        </div>
      </div>
      <div style="font-size:11px;color:var(--text-muted);">29 ส.ค. 2026 · 09:15 JST · วันนี้: <span id="today-date"></span></div>
    </div>

    <!-- Trip started message -->
    <div id="cd-message" style="display:none;flex-direction:column;gap:4px;">
      <div style="font-size:22px;font-weight:700;background:linear-gradient(90deg,var(--pink),var(--purple));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;line-height:1.2;">
        Enjoy your trip! 🎉
      </div>
      <div style="font-size:16px;font-weight:600;color:var(--navy);">เที่ยวให้สนุกนะ! 🇯🇵✨</div>
      <div style="font-size:11px;color:var(--text-muted);">วันนี้: <span id="today-date"></span></div>
    </div>
  </div>
  <div class="countdown-flag">✈️</div>
</div>

<!-- MAIN CONTENT -->
<div id="page-itinerary" class="page active">
  <div class="section-title">📅 แผนการเดินทาง</div>

  <!-- DAY SELECTOR -->
  <div class="day-scroll" id="day-scroll"></div>

  <!-- TIMELINE -->
  <div class="timeline" id="timeline"></div>
</div>

<div id="page-checklist" class="page">
  <div class="section-title">✅ สิ่งที่ต้องเตรียม</div>
  <div class="checklist-progress">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <span style="font-size:13px;font-weight:600;">ความคืบหน้า</span>
      <span id="check-pct" style="font-size:13px;font-weight:700;color:var(--pink);">0%</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="check-bar" style="width:0%"></div></div>
    <div id="check-count" style="font-size:11px;color:var(--text-muted);margin-top:6px;">เช็คแล้ว 0 / 0 รายการ</div>
  </div>

  <!-- ADD ITEM FORM -->
  <div style="background:var(--card);border-radius:var(--radius-sm);padding:12px 14px;margin-bottom:12px;border:1.5px dashed var(--pink-mid);box-shadow:var(--shadow);">
    <div style="font-size:13px;font-weight:700;color:var(--navy);margin-bottom:8px;">➕ เพิ่มรายการ</div>
    <div style="display:flex;gap:8px;margin-bottom:8px;">
      <input id="new-check-label" type="text" placeholder="ชื่อรายการ เช่น หมวก, ยาดม..."
        style="flex:1;padding:9px 12px;border:1.5px solid var(--border);border-radius:var(--radius-sm);font-family:var(--font-th);font-size:13px;color:var(--text);background:var(--bg);outline:none;"
        onkeydown="if(event.key==='Enter')addCheckItem()">
    </div>
    <div style="display:flex;gap:8px;margin-bottom:8px;">
      <input id="new-check-sub" type="text" placeholder="หมายเหตุ (ไม่บังคับ)"
        style="flex:1;padding:9px 12px;border:1.5px solid var(--border);border-radius:var(--radius-sm);font-family:var(--font-th);font-size:13px;color:var(--text);background:var(--bg);outline:none;">
      <select id="new-check-group"
        style="padding:9px 10px;border:1.5px solid var(--border);border-radius:var(--radius-sm);font-family:var(--font-th);font-size:12px;color:var(--text);background:var(--bg);outline:none;">
        <option value="📄 เอกสาร & การเงิน">📄 เอกสาร</option>
        <option value="📱 สื่อสาร & แอป">📱 สื่อสาร</option>
        <option value="🎒 อุปกรณ์ถ่ายรูป">🎒 กล้อง</option>
        <option value="🏥 สุขภาพ & ของใช้">🏥 สุขภาพ</option>
        <option value="👜 กระเป๋า & อุปกรณ์">👜 กระเป๋า</option>
        <option value="⭐ เพิ่มเติม">⭐ เพิ่มเติม</option>
      </select>
    </div>
    <button onclick="addCheckItem()"
      style="width:100%;padding:10px;background:linear-gradient(90deg,var(--pink),var(--purple));color:white;border:none;border-radius:var(--radius-sm);font-size:13px;font-weight:700;font-family:var(--font-th);cursor:pointer;">
      + เพิ่มรายการ
    </button>
  </div>

  <div id="checklist-container"></div>
</div>

<div id="page-budget" class="page">
  <div class="section-title">⚔️ RPG Budget Tracker</div>

  <!-- TOTAL HERO CARD -->
  <div class="rpg-total-card">
    <div class="rpg-total-label">💰 EXP รวมทั้งทริป (ต่อคน)</div>
    <div class="rpg-total-amount">¥<span id="b-spent">0</span></div>
    <div class="rpg-total-sub">จาก ¥60,000 · เหลือ <span id="b-left">¥60,000</span></div>
    <div class="rpg-total-bar-wrap">
      <div class="rpg-total-bar" id="b-bar" style="width:0%"></div>
    </div>
  </div>

  <!-- RPG CLASS CARDS -->
  <div class="rpg-section-title">✨ Class ตามรายจ่าย</div>
  <div id="rpg-class-cards"></div>

  <!-- ADD EXPENSE FORM -->
  <div class="rpg-section-title">⚔️ บันทึกรายจ่าย</div>
  <div class="rpg-add-form">
    <div class="rpg-add-title">➕ เพิ่ม EXP รายจ่าย</div>
    <div class="input-row">
      <input type="text" id="exp-name" placeholder="รายการ เช่น ราเมง, Takoyaki">
    </div>
    <div class="input-row">
      <input type="number" id="exp-amount" placeholder="จำนวน (¥)" style="flex:1.2;">
      <select id="exp-cat">
        <option value="food">🍣 อาหาร</option>
        <option value="transport">🚂 รถไฟ</option>
        <option value="activity">🎢 กิจกรรม</option>
        <option value="shopping">🛍️ ช้อปปิ้ง</option>
        <option value="other">💴 อื่นๆ</option>
      </select>
    </div>
    <div class="input-row">
      <select id="exp-payer" style="flex:1;">
        <option value="all">👥 หารเท่ากัน (4 คน)</option>
        <option value="กาย">🧑 กาย (คนเดียว)</option>
        <option value="พัช">🧑 พัช (คนเดียว)</option>
        <option value="กาน">🧑 กาน (คนเดียว)</option>
        <option value="ปั้นหยา">🧑 ปั้นหยา (คนเดียว)</option>
      </select>
    </div>
    <button class="btn-add" onclick="addExpense()">⚔️ บันทึก EXP!</button>
  </div>

  <!-- EXPENSE LIST -->
  <div class="rpg-section-title" style="margin-top:16px;">📜 Quest Log</div>
  <div id="expense-list">
    <div style="text-align:center;color:var(--text-muted);font-size:13px;padding:20px;">ยังไม่มีรายการ<br>เริ่ม Quest แรกได้เลย! ⚔️</div>
  </div>
</div>

<!-- BOTTOM NAV -->
<nav class="nav-tabs">
  <button class="nav-tab active" onclick="switchPage('itinerary',this)">
    <span class="nav-tab-icon">📅</span>ตารางเที่ยว
  </button>
  <button class="nav-tab" onclick="switchPage('checklist',this)">
    <span class="nav-tab-icon">✅</span>เช็คลิสต์
  </button>
  <button class="nav-tab" onclick="switchPage('budget',this)">
    <span class="nav-tab-icon">💰</span>งบประมาณ
  </button>
</nav>

<!-- NOTIFICATION PANEL -->
<div class="notif-panel" id="notif-panel" onclick="closeNotif(event)">
  <div class="notif-sheet">
    <div class="notif-handle"></div>
    <div style="font-size:16px;font-weight:700;color:var(--navy);margin-bottom:12px;">🔔 การแจ้งเตือน</div>
    <div id="notif-status" style="font-size:12px;color:var(--text-muted);margin-bottom:10px;">กดปุ่มด้านล่างเพื่อเปิดรับการแจ้งเตือน</div>
    <button class="btn-enable-notif" onclick="enableNotifications()">เปิดรับการแจ้งเตือน 🔔</button>
    <div class="section-title" style="margin-top:16px;">กิจกรรมที่กำลังจะมาถึง</div>
    <div id="upcoming-list"></div>
  </div>
</div>

<!-- WEATHER MODAL -->
<div class="weather-modal" id="weather-modal" onclick="closeWeather(event)">
  <div class="weather-card">
    <div style="font-size:18px;font-weight:700;margin-bottom:4px;">🌤️ สภาพอากาศ Osaka</div>
    <div style="font-size:13px;opacity:0.8;">29 ส.ค. – 5 ก.ย. 2026 · คาดการณ์</div>
    <div class="weather-days">
      <div class="weather-day"><div class="weather-day-name">29 ส.ค.</div><div class="weather-day-icon">⛅</div><div class="weather-day-temp">32°C</div></div>
      <div class="weather-day"><div class="weather-day-name">30 ส.ค.</div><div class="weather-day-icon">☀️</div><div class="weather-day-temp">33°C</div></div>
      <div class="weather-day"><div class="weather-day-name">31 ส.ค.</div><div class="weather-day-icon">🌤️</div><div class="weather-day-temp">31°C</div></div>
      <div class="weather-day"><div class="weather-day-name">1 ก.ย.</div><div class="weather-day-icon">☀️</div><div class="weather-day-temp">32°C</div></div>
      <div class="weather-day"><div class="weather-day-name">2 ก.ย.</div><div class="weather-day-icon">🌦️</div><div class="weather-day-temp">29°C</div></div>
      <div class="weather-day"><div class="weather-day-name">3 ก.ย.</div><div class="weather-day-icon">⛅</div><div class="weather-day-temp">30°C</div></div>
      <div class="weather-day"><div class="weather-day-name">4 ก.ย.</div><div class="weather-day-icon">🌥️</div><div class="weather-day-temp">29°C</div></div>
      <div class="weather-day"><div class="weather-day-name">5 ก.ย.</div><div class="weather-day-icon">⛅</div><div class="weather-day-temp">30°C</div></div>
    </div>
    <div class="weather-tip">
      ⚠️ <strong>ฤดูไต้ฝุ่นกันยายน</strong> — ติดตามพยากรณ์ก่อนออกเดินทางทุกวัน<br>
      🌡️ ความชื้น ~82% เหนื่อยง่าย พกพัดมือถือ + ร่มพับ<br>
      ☀️ ครีมกันแดด SPF50+ ทุกวัน โดยเฉพาะวัน Nara / Kobe
    </div>
    <button class="modal-close" onclick="closeWeatherDirect()">ปิด</button>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- EDIT CHECKLIST MODAL -->
<div class="edit-modal" id="edit-modal" onclick="closeEditModal(event)">
  <div class="edit-sheet">
    <div class="edit-handle"></div>
    <h3 id="edit-modal-title">✏️ แก้ไขรายการ</h3>
    <input type="hidden" id="edit-item-id">
    <input type="hidden" id="edit-item-isbuiltin">
    <div class="edit-field">
      <label>ชื่อรายการ</label>
      <input type="text" id="edit-label" placeholder="ชื่อรายการ">
    </div>
    <div class="edit-field">
      <label>หมายเหตุ (ไม่บังคับ)</label>
      <input type="text" id="edit-sub" placeholder="หมายเหตุ">
    </div>
    <div class="edit-field" id="edit-group-field">
      <label>หมวดหมู่</label>
      <select id="edit-group">
        <option value="📄 เอกสาร & การเงิน">📄 เอกสาร & การเงิน</option>
        <option value="📱 สื่อสาร & แอป">📱 สื่อสาร & แอป</option>
        <option value="🎒 อุปกรณ์ถ่ายรูป">🎒 อุปกรณ์ถ่ายรูป</option>
        <option value="🏥 สุขภาพ & ของใช้">🏥 สุขภาพ & ของใช้</option>
        <option value="👜 กระเป๋า & อุปกรณ์">👜 กระเป๋า & อุปกรณ์</option>
        <option value="⭐ เพิ่มเติม">⭐ เพิ่มเติม</option>
      </select>
    </div>
    <div class="edit-actions">
      <button class="btn-cancel-edit" onclick="closeEditModalDirect()">ยกเลิก</button>
      <button class="btn-save" onclick="saveEditItem()">💾 บันทึก</button>
      <button class="btn-del-item" onclick="confirmDeleteItem()" id="edit-del-btn">🗑️</button>
    </div>
  </div>
</div>

<script>
// ══════════════════════════════════════════════
// DATA
// ══════════════════════════════════════════════
const DAYS = [
  { id:0, label:"Day 0", date:"28 ส.ค.", city:"Bangkok ✈️", items:[
    { time:"22:00", emoji:"🚗", loc:"นัดเจอกัน", act:"กาย · พัช · กาน · ปั้นหยา เดินทางไปสนามบินดอนเมือง", tags:[], map:"https://maps.google.com/?q=Don+Mueang+International+Airport", detail:"นัดรวมกันก่อนไปสนามบิน", photo:null, warn:null },
    
    { time:"23:00", emoji:"🛫", loc:"DMK ดอนเมือง", act:"เช็คอิน โหลดกระเป๋า ตรวจพาสปอร์ต", tags:[{t:"⚠️ พาสปอร์ต",c:"warn"}], map:"https://maps.google.com/?q=Don+Mueang+International+Airport", detail:"เช็คพาสปอร์ตหมดอายุหรือยัง! ต้องเหลืออายุ 6 เดือนขึ้นไป", photo:null, warn:"⚠️ เช็คพาสปอร์ต!" },
    { time:"00:00", emoji:"📱", loc:"หน้า Gate", act:"กรอก Visit Japan Web ให้เสร็จ", tags:[{t:"ต้องทำก่อน",c:"warn"}], map:null, detail:"กรอก Visit Japan Web ล่วงหน้าช่วยประหยัดเวลา ตม. เยอะมาก", photo:null, warn:null },
    { time:"01:15", emoji:"✈️", loc:"เครื่องบิน → KIX", act:"ขึ้นเครื่อง! นอนพักบนเครื่องไว้เลย", tags:[{t:"GMT+7",c:"transport"}], map:null, detail:"ญี่ปุ่น +2 ชม. จากไทย", photo:"📸 ถ่ายหน้าต่างเครื่องยามค่ำคืน", warn:null },
  ]},
  { id:1, label:"Day 1", date:"29 ส.ค.", city:"KIX → Namba 🛍️", items:[
    { time:"09:15", emoji:"✈️", loc:"KIX สนามบินคันไซ", act:"ลงจอด รับกระเป๋า ผ่าน ตม. ซื้อ ICOCA", tags:[{t:"¥2,000 ICOCA",c:"cost"},{t:"ด่วน!",c:"warn"}], map:"https://maps.google.com/?q=Kansai+International+Airport", detail:"ซื้อ ICOCA ที่เคาน์เตอร์ Nankai ก่อนออกจากสนามบิน ใช้ได้ทุกที่ตลอดทริป!", photo:"📸 ป้ายต้อนรับ Japan", warn:"⚠️ ซื้อ ICOCA ก่อนออกสนามบิน!" },
    { time:"11:00", emoji:"🧳", loc:"Airbnb (Namba)", act:"ฝากกระเป๋า รอเช็คอิน 15:00", tags:[{t:"Nankai Rapi:t 38 นาที",c:"transport"},{t:"¥1,490",c:"cost"}], map:"https://maps.google.com/?q=Namba+Station+Osaka", detail:"ขึ้น Nankai Rapi:t Express จาก KIX ไป Namba 38 นาที ราคา ¥1,490/คน มี luggage rack", photo:null, warn:null },
    { time:"12:00", emoji:"🍜", loc:"แถวนัมบะ", act:"มื้อแรกในญี่ปุ่น! ราเมง / Gyudon / อุด้ง", tags:[{t:"¥800–1,500",c:"food"}], map:"https://maps.google.com/?q=Namba+Osaka", detail:"ร้านดีในซอย Namba Walk หรือ Nipponbashi", photo:"📸 ถ่ายอาหารมื้อแรก!", warn:null },
    { time:"13:30", emoji:"🛍️", loc:"Shinsaibashi + Namba", act:"Shopping! Shinsaibashi Arcade · Don Quijote · Drugstore", tags:[{t:"ช้อปปิ้ง",c:"cost"}], map:"https://maps.google.com/?q=Shinsaibashi+Shopping+Street+Osaka", detail:"Shinsaibashi-suji 600m ยาว เต็มไปด้วยแฟชั่น เครื่องสำอาง Don Quijote ดรักสโตร์", photo:"📸 หน้า Don Quijote นีออน", warn:null },
    { time:"17:00", emoji:"🏠", loc:"Airbnb", act:"เช็คอินที่พัก อาบน้ำ พักผ่อน", tags:[], map:"https://maps.google.com/?q=Namba+Station+Osaka", detail:"เช็คอินตั้งแต่ 15:00 น.", photo:"📸 ห้อง Airbnb สวยๆ", warn:null },
    { time:"18:30", emoji:"🌃", loc:"Dotonbori", act:"เดิน Dotonbori ครั้งแรก! ป้าย Glico Man ยามค่ำคืน", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Dotonbori+Osaka", detail:"ยืนกลางสะพาน Ebisubashi หันหน้าไปทางทิศตะวันตก ช่วง 18-21น. นีออนสวยที่สุด", photo:"📸 Glico Man + โพสท่าเลียนแบบ!", warn:"ช่วง 19-21น. คนแน่นมาก ระวังกระเป๋า" },
    { time:"19:30", emoji:"🍣", loc:"Dotonbori", act:"มื้อเย็น: Ichiran Ramen / Takoyaki / Kani Doraku", tags:[{t:"¥1,500–3,000",c:"food"}], map:"https://maps.google.com/?q=Dotonbori+Osaka", detail:"Ichiran: กินคนเดียวสไตล์ booth ไม่ต้องพูดญี่ปุ่น | Takoyaki Wanaka ¥650 | ปูย่าง ¥1,200", photo:"📸 อาหาร + นีออนพื้นหลัง", warn:null },
  ]},
  { id:2, label:"Day 2", date:"30 ส.ค.", city:"Uji + Kyoto 🍵👘", items:[
    { time:"08:00", emoji:"🚂", loc:"Namba → Uji", act:"Keihan Line ไป Uji ~70 นาที", tags:[{t:"¥800",c:"transport"}], map:"https://maps.google.com/?q=Uji+Station+Kyoto", detail:"Osaka Metro Midosuji → Yodoyabashi, เปลี่ยน Keihan Main Line → เปลี่ยน Keihan Uji Line ที่ Chushojima", photo:null, warn:null },
    { time:"09:30", emoji:"🍵", loc:"Byodoin Omotesando (Uji)", act:"ร้านมัจฉะ! Nakamura Tokichi · Itoh Kyuemon Soft Serve", tags:[{t:"¥500–1,500",c:"food"}], map:"https://maps.google.com/?q=Byodoin+Omotesando+Uji", detail:"Nakamura Tokichi: มัจฉะเยลลี่ริมแม่น้ำ อาจรอ 20-30 นาที | Itoh Kyuemon: Soft serve ¥390", photo:"📸 ร้านมัจฉะเก่าแก่ + ชา flatlay", warn:null },
    { time:"10:00", emoji:"🏯", loc:"Byodoin Temple", act:"วิหาร Phoenix Hall · เหรียญ ¥10! · สวน + พิพิธภัณฑ์", tags:[{t:"¥700+¥300",c:"cost"}], map:"https://maps.google.com/?q=Byodo-in+Temple+Uji", detail:"เปิด 8:30-17:30 | Phoenix Hall interior: รอบละ 50 คน ซื้อตั๋วแยก Cash only | ยืนฝั่งตะวันออกถ่ายสะท้อนน้ำ", photo:"📸 สะท้อนน้ำ Phoenix Hall ตอนเช้า 📸 เปรียบกับเหรียญ ¥10", warn:null },
    { time:"11:00", emoji:"👘", loc:"ร้านเช่าชุด Uji", act:"เช่าชุดยูกาตะ! ถ่ายรูปแถว Byodoin", tags:[{t:"¥3,000–4,000",c:"cost"}], map:"https://maps.google.com/?q=Aiwafuku+Kimono+Rental+Uji+Byodoin", detail:"Kimono Rental Aiwafuku Uji Byodoin — จองล่วงหน้าดีกว่า!", photo:"📸 ชุดยูกาตะหน้า Byodoin", warn:"จองล่วงหน้าก่อนเดินทาง" },
    { time:"14:00", emoji:"🏯", loc:"Kiyomizudera", act:"เวทีไม้ Butai · น้ำ Otowa 3 สาย · วิว Kyoto", tags:[{t:"¥500",c:"cost"}], map:"https://maps.google.com/?q=Kiyomizu-dera+Temple+Kyoto", detail:"เปิด 6:00-18:30 | ทางขึ้นชัน ใส่รองเท้าสบาย | น้ำ 3 สาย: ยืนยาว/เรียนเก่ง/ความรัก ดื่มแค่สายเดียว!", photo:"📸 เวทีไม้ Butai มองทิศตะวันตก แสงบ่ายสวยสุด", warn:null },
    { time:"15:00", emoji:"🛍️", loc:"Sannenzaka + Ninenzaka", act:"ถนนหินเรียงสวยสุดใน Kyoto! ของฝาก ขนม มัจฉะ", tags:[{t:"ขนม ¥200–500",c:"food"}], map:"https://maps.google.com/?q=Sannenzaka+Kyoto", detail:"ถ่ายรูปกับ Yasaka Pagoda เบื้องหลัง = มุม Classic สุดของ Kyoto", photo:"📸 ถนนหิน + Yasaka Pagoda (มุม Classic!)", warn:null },
    { time:"16:30", emoji:"⛩️", loc:"Gion + Hanamikoji", act:"ย่านงิออน บ้านไม้ Machiya อาจเห็น Maiko", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Hanamikoji+Street+Gion+Kyoto", detail:"ห้ามถ่ายรูปเกอิชาในซอยส่วนตัว! มีป้ายห้ามชัดเจน", photo:"📸 Hanamikoji ตอนเย็นโคมไฟส้ม", warn:"ห้ามถ่ายรูปเกอิชาในซอยส่วนตัว!" },
    { time:"18:00", emoji:"🏞️", loc:"Kamo River", act:"เดินเล่นริมแม่น้ำ ดูโคมไฟ kawayuka", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Kamo+River+Kyoto", detail:"บรรยากาศดีมากช่วงเย็น มีร้านอาหาร kawayuka ริมน้ำ", photo:"📸 พระอาทิตย์ตก + สะพาน + แม่น้ำ", warn:null },
    { time:"19:00", emoji:"🍱", loc:"แถว Gion", act:"มื้อเย็น Kyoto style: ยูโดฟุ / โอบันไซ / ราเมง", tags:[{t:"¥1,500–3,000",c:"food"}], map:"https://maps.google.com/?q=Gion+Shijo+Kyoto", detail:"", photo:null, warn:null },
    { time:"20:30", emoji:"🚂", loc:"Kyoto → Namba", act:"กลับที่พัก Keihan → Midosuji ~45 นาที", tags:[{t:"¥600",c:"transport"}], map:"https://maps.google.com/?q=Gion-Shijo+Station+Kyoto", detail:"", photo:null, warn:null },
  ]},
  { id:3, label:"Day 3", date:"31 ส.ค.", city:"Nara 🦌", items:[
    { time:"09:00", emoji:"🚂", loc:"Namba → Kintetsu-Nara", act:"Kintetsu Line ~39 นาที", tags:[{t:"¥680",c:"transport"}], map:"https://maps.google.com/?q=Kintetsu+Nara+Station", detail:"Kintetsu ไม่ใช้ JR Pass แต่ถูกและสะดวกกว่า ใกล้สวนกวางที่สุด", photo:null, warn:null },
    { time:"10:00", emoji:"🍡", loc:"Nakatanidou", act:"โมจิ Yomogi ตำสดเร็วสุดในโลก Guinness! ¥200/ชิ้น", tags:[{t:"¥200/ชิ้น Cash only",c:"food"}], map:"https://maps.google.com/?q=Nakatanidou+Nara", detail:"เปิด 10:00-19:00 | ตำเฉพาะบางช่วงเวลา ติดตาม @nakatanidou.jp IG | มักตำช่วง 10-13น.", photo:"📸 วิดีโอการตำโมจิ! 📸 โมจิสีเขียว close up", warn:"⚠️ Cash only! เช็คเวลาตำใน IG ก่อน" },
    { time:"10:30", emoji:"🦌", loc:"Nara Deer Park", act:"เดินเที่ยวกับกวาง! Shika Senbei ¥200", tags:[{t:"ฟรี",c:"cost"},{t:"¥200 แครกเกอร์",c:"food"}], map:"https://maps.google.com/?q=Nara+Park", detail:"เปิด 24 ชม. ฟรี | กวางหิวดุนิดนึง ระวังกระเป๋า | ช่วงร้อนกวางพักร่มไม้ แนะนำเช้า/เย็น", photo:"📸 กวางก้มหัวขอขนม! 📸 Selfie กับกวาง + Todaiji หลัง", warn:null },
    { time:"12:00", emoji:"🐟", loc:"Maguro Koya", act:"มื้อกลางวัน ทูน่าหน้าข้าว", tags:[{t:"¥1,000–1,800",c:"food"}], map:"https://maps.google.com/?q=Maguro+Koya+Nara", detail:"แถวสถานี Kintetsu-Nara / Higashimuki Arcade", photo:"📸 ชามทูน่าสวยๆ", warn:null },
    { time:"13:30", emoji:"🏯", loc:"Todaiji Temple", act:"พระพุทธรูปสำริดใหญ่สุดในโลก! เสา 'รูจมูก' ลอดได้", tags:[{t:"¥800",c:"cost"}], map:"https://maps.google.com/?q=Todai-ji+Temple+Nara", detail:"เปิด 7:30-17:30 | Nandaimon Gate: เทพ Nio ยักษ์ | เสารูจมูกพระ ลอดได้เพื่อปัญญา", photo:"📸 Nandaimon มุมต่ำมองขึ้น 📸 พระยักษ์ full body", warn:null },
    { time:"15:00", emoji:"⛰️", loc:"Wakakusayama Hill", act:"เขาหญ้าสีเขียว วิว Todaiji + เมืองนารา panoramic", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Mount+Wakakusa+Nara", detail:"ทางขึ้นชัน ~20 นาที แต่คุ้ม! วิวดีสุดใน Nara", photo:"📸 มองลงมาเห็น Todaiji + เมือง (Panoramic สุด!)", warn:null },
    { time:"16:00", emoji:"🏘️", loc:"Naramachi + Yoshidaen", act:"ย่านบ้านไม้เก่า คาเฟ่มัจฉะ สวนชา", tags:[{t:"¥800–1,500",c:"food"}], map:"https://maps.google.com/?q=Naramachi+Nara", detail:"บรรยากาศเงียบสงบ แตกต่างจาก Kyoto มาก", photo:"📸 ถนนแคบบ้านไม้เก่า + มัจฉะในสวน", warn:null },
    { time:"18:00", emoji:"🚂", loc:"Nara → Namba", act:"กลับที่พัก Kintetsu ~39 นาที", tags:[{t:"¥680",c:"transport"}], map:"https://maps.google.com/?q=Kintetsu+Nara+Station", detail:"", photo:null, warn:null },
  ]},
  { id:4, label:"Day 4", date:"1 ก.ย.", city:"USJ 🎢", items:[
    { time:"07:30", emoji:"🚂", loc:"Namba → Universal City", act:"ออกแต่เช้ามืด ต้องถึงก่อนเปิด 1 ชม.!", tags:[{t:"¥460",c:"transport"},{t:"ด่วน!",c:"warn"}], map:"https://maps.google.com/?q=Universal+City+Station+Osaka", detail:"Osaka Metro → Osaka/Umeda → JR Osaka Loop → Nishikujo → Universal City ~40-50 นาที", photo:null, warn:"⚠️ มาก่อน Gate เปิด 60-90 นาที!" },
    { time:"08:30", emoji:"🎢", loc:"USJ Gate", act:"เข้า USJ! จองคิว Timed Entry ใน App ทันที", tags:[{t:"¥8,200–10,400",c:"cost"},{t:"App จำเป็น!",c:"warn"}], map:"https://maps.google.com/?q=Universal+Studios+Japan", detail:"โหลด USJ Official App จองคิว Nintendo World + DK Country ทันทีที่ Gate เปิด | ปี 2026 USJ ครบ 25 ปี คนเยอะมาก", photo:"📸 หน้า Gate USJ 📸 Globe ทรงกลม", warn:"⚠️ โหลด USJ App จองคิวก่อนเข้า!" },
    { time:"09:00", emoji:"🍄", loc:"Super Nintendo World", act:"🎮 Mario Kart + กิน Toad Café + ถ่ายกับ Mario", tags:[{t:"App Timed Entry",c:"warn"}], map:"https://maps.google.com/?q=Super+Nintendo+World+USJ", detail:"ต้องมี Timed Entry ผ่าน App | ไม่มี Express รอ 60-120 นาที | Power-Up Band แบบโต้ตอบ", photo:"📸 Mario Kart pose! 📸 8-bit pixel art background", warn:"คนแน่นสุดใน USJ!" },
    { time:"10:30", emoji:"🦍", loc:"Donkey Kong Country", act:"🛤️ Mine Cart Madness · Zone ใหม่ล่าสุด!", tags:[{t:"App Timed Entry",c:"warn"}], map:"https://maps.google.com/?q=Universal+Studios+Japan", detail:"⚠️ Single Rider Line ตัดคิวได้เยอะมาก แนะนำ!", photo:"📸 หน้า DK 📸 ป้ายไม้ Donkey Kong Country", warn:"ลอง Single Rider ตัดคิว!" },
    { time:"12:00", emoji:"🧙", loc:"Harry Potter Zone", act:"Forbidden Journey + Three Broomsticks + Butterbeer!", tags:[{t:"Butterbeer ¥850",c:"food"}], map:"https://maps.google.com/?q=Wizarding+World+Harry+Potter+USJ", detail:"Three Broomsticks: Butterbeer Warm ดีกว่า Cold ในอากาศร้อน | แก้ว Souvenir เก็บไว้เติมได้ราคาถูก", photo:"📸 ปราสาท Hogwarts full shot! 📸 Butterbeer + แก้ว Souvenir", warn:null },
    { time:"14:30", emoji:"😈", loc:"Minion Park", act:"Despicable Me + Minion Melon Soft Serve ¥600", tags:[{t:"Soft serve ¥600",c:"food"}], map:"https://maps.google.com/?q=Universal+Studios+Japan", detail:"", photo:"📸 โพสท่ากับ Minion ยักษ์!", warn:null },
    { time:"15:30", emoji:"🦕", loc:"Jurassic Park", act:"The Flying Dinosaur + Jurassic The Ride", tags:[], map:"https://maps.google.com/?q=Universal+Studios+Japan", detail:"Flying Dinosaur สูงและเร็วมาก ระวังคนกลัวความสูง", photo:"📸 หน้าป้าย Jurassic Park", warn:null },
    { time:"17:30", emoji:"🛍️", loc:"USJ Shop", act:"ช้อปของที่ระลึก Popcorn ถัง DK/Mario 🍿", tags:[{t:"¥1,000–5,000",c:"cost"}], map:"https://maps.google.com/?q=Universal+Studios+Japan", detail:"ถังป๊อปคอร์นเติมได้ราคาถูกกว่า", photo:"📸 ของ merch กอง flat lay!", warn:null },
    { time:"20:00", emoji:"🚂", loc:"Universal City → Namba", act:"กลับที่พัก เหนื่อยมากแต่คุ้ม 555", tags:[{t:"¥460",c:"transport"}], map:"https://maps.google.com/?q=Universal+City+Station+Osaka", detail:"", photo:null, warn:null },
  ]},
  { id:5, label:"Day 5", date:"2 ก.ย.", city:"Osaka City 🎌", items:[
    { time:"09:00", emoji:"⛩️", loc:"Namba Yasaka Shrine", act:"ศาลเจ้าหัวสิงห์ยักษ์! Shishiden Hall 11m", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Namba+Yasaka+Shrine+Osaka", detail:"เปิด 6:00-17:00 | ถ่ายตอนเช้าคนน้อยสุด | มุมต่ำให้หัวสิงห์ดูใหญ่", photo:"📸 Shishiden full shot มุมต่ำ", warn:null },
    { time:"10:00", emoji:"🗼", loc:"Shinsekai + Tsutenkaku", act:"Kushikatsu ไม้ทอด กฎ: ห้าม Double-dip!", tags:[{t:"¥100–300/ไม้",c:"food"}], map:"https://maps.google.com/?q=Tsutenkaku+Tower+Shinsekai+Osaka", detail:"ร้านดัง: Kushikatsu Daruma | Tower ¥800 optional", photo:"📸 Tsutenkaku + นีออน Shinsekai", warn:"⚠️ ห้ามจิ้มซอสซ้ำ (No double dip)!" },
    { time:"12:00", emoji:"🐙", loc:"Dotonbori", act:"Takoyaki + Okonomiyaki + เดิน Hozenji Yokocho", tags:[{t:"¥1,500–3,000",c:"food"}], map:"https://maps.google.com/?q=Dotonbori+Osaka", detail:"ซอย Hozenji บรรยากาศดีกว่าหน้าหลัก | Chibo Okonomiyaki | Wanaka Takoyaki ¥650", photo:"📸 Glico Man กลางวัน vs กลางคืน", warn:null },
    { time:"14:00", emoji:"🎌", loc:"Nipponbashi Denden Town", act:"Osaka's Akihabara! Animate · Jungle · Volks · Joshin", tags:[{t:"Tax Free! พาสปอร์ต",c:"cost"}], map:"https://maps.google.com/?q=Nipponbashi+Den+Den+Town+Osaka", detail:"เปิด 11:00-20:00 | พาสปอร์ต = Tax Free 8-10% | มีตลาดมือสองราคาดี", photo:"📸 หน้าร้าน Animate 📸 Figure กอง flat lay", warn:null },
    { time:"17:00", emoji:"🛍️", loc:"Shinsaibashi / Namba", act:"Shopping รอบสุดท้าย Uniqlo GU KitKat ของฝาก", tags:[{t:"ช้อปปิ้ง",c:"cost"}], map:"https://maps.google.com/?q=Shinsaibashi-suji+Shopping+Street+Osaka", detail:"", photo:"📸 Shinsaibashi Arcade ยาว", warn:null },
    { time:"19:00", emoji:"🍖", loc:"แถวนัมบะ", act:"มื้อเย็น Yakiniku / Gyukatsu / Osaka Ohsho", tags:[{t:"¥1,500–3,000",c:"food"}], map:"https://maps.google.com/?q=Namba+Osaka", detail:"", photo:"📸 เนื้อย่างบนเตา", warn:null },
  ]},
  { id:6, label:"Day 6", date:"3 ก.ย.", city:"Kobe 🥩🤖", items:[
    { time:"09:00", emoji:"🚂", loc:"Namba → Shin-Nagata", act:"Hanshin Namba Line Direct ~44 นาที", tags:[{t:"¥420",c:"transport"}], map:"https://maps.google.com/?q=Shin-Nagata+Station+Kobe", detail:"", photo:null, warn:null },
    { time:"10:00", emoji:"🤖", loc:"Tetsujin 28-go (Wakamatsu Park)", act:"หุ่นยนต์ยักษ์ 18m! โพสท่าต่อสู้!", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Tetsujin+28+Wakamatsu+Park+Kobe", detail:"สร้างเพื่อฟื้นฟูย่านหลังแผ่นดินไหว 1995 | ย่าน Nagata ดังเรื่อง Okonomiyaki ด้วย", photo:"📸 โพสท่าต่อสู้กับหุ่น! มุมต่ำมองขึ้น", warn:null },
    { time:"11:30", emoji:"🙏", loc:"Great Buddha of Kobe", act:"พระพุทธรูปยักษ์ 18m 1 ใน 3 พระใหญ่สุดของญี่ปุ่น", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Nofukuji+Temple+Kobe+Great+Buddha", detail:"เปิด ~9:00-17:00 | คนน้อย ถ่ายรูปสบาย!", photo:"📸 พระยักษ์ full body + ท้องฟ้า", warn:null },
    { time:"13:00", emoji:"🥩", loc:"Steakland Kobe", act:"🥩 เนื้อ Kobe Beef ของจริง! Lunch Set 150g ¥3,180", tags:[{t:"¥3,180–3,500",c:"food"}], map:"https://maps.google.com/?q=Steakland+Kobe+Sannomiya", detail:"เปิด 11:00-22:00 | Teppanyaki ย่างหน้าตัวเอง | ไปก่อน 13น. ก่อนเต็ม หรือจองล่วงหน้า", photo:"📸 เนื้อบนเตา Teppanyaki 📸 หั่นชิ้นแรก close up!", warn:"⚠️ ไปก่อน 13น. ก่อนโต๊ะเต็ม!" },
    { time:"14:30", emoji:"🏮", loc:"Nankinmachi Chinatown", act:"ซาลาเปาหมู Butaman ¥400 · Xiaolongbao · ประตู 3 ด้าน", tags:[{t:"¥300–800",c:"food"}], map:"https://maps.google.com/?q=Nankinmachi+Kobe+Chinatown", detail:"Weekday คนน้อยกว่า Weekend | พกเงินสด", photo:"📸 ประตู Chinatown + โคมแดง 📸 ซาลาเปา steam", warn:null },
    { time:"16:00", emoji:"⛩️", loc:"Ikuta Shrine", act:"ศาลเจ้าอายุ 1,800 ปี ขอพรความรัก!", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Ikuta+Shrine+Kobe", detail:"เปิด 7:00-18:30 | ศาลเจ้าขอพรความรักขึ้นชื่อ!", photo:"📸 Torii สีแดง กลางสวน", warn:null },
    { time:"17:00", emoji:"🌊", loc:"Meriken Park / Harbourland", act:"เดินริมทะเลโกเบ Golden Hour สวยมาก!", tags:[{t:"ฟรี",c:"cost"}], map:"https://maps.google.com/?q=Meriken+Park+Kobe", detail:"Port Tower ¥700 optional | Golden Hour ช่วง 17-19น. สวยสุด", photo:"📸 Kobe Port Tower สีแดง 📸 พระอาทิตย์ตกริมทะเล", warn:null },
    { time:"19:00", emoji:"🚂", loc:"Kobe → Namba", act:"กลับที่พัก Hanshin ~44 นาที", tags:[{t:"¥420",c:"transport"}], map:"https://maps.google.com/?q=Sannomiya+Station+Kobe", detail:"", photo:null, warn:null },
  ]},
  { id:7, label:"Day 7", date:"4 ก.ย.", city:"Free Day + เก็บตก 🌸", items:[
    { time:"09:00", emoji:"🏯", loc:"Katsuoji Temple", act:"วัดดารุมะลึกลับ! ดารุมะพันตัวทั่วบริเวณ", tags:[{t:"¥500",c:"cost"},{t:"Bus ไม่บ่อย!",c:"warn"}], map:"https://maps.google.com/?q=Katsuo-ji+Temple+Osaka", detail:"เปิด 8:00-17:00 | Hankyu Bus ไม่บ่อย เช็คตารางก่อน หรือ Taxi จาก Minoh-Kayano | บรรยากาศหมอก+ป่าไม้", photo:"📸 ดารุมะแดงนับพัน! 📸 หมอก + บันได + ดารุมะ", warn:"⚠️ Bus ไม่บ่อย! เช็คตาราง Hankyu Bus ก่อน" },
    { time:"12:00", emoji:"🐟", loc:"Kuromon Ichiba Market", act:"ตลาดสดโอซาก้า! ซีฟู้ด วากิว skewer ผลไม้หรู", tags:[{t:"¥1,000–3,000",c:"food"}], map:"https://maps.google.com/?q=Kuromon+Ichiba+Market+Osaka", detail:"เปิดส่วนใหญ่ 9:00-18:00 | วากิว skewer ¥500-1,200", photo:"📸 อาหารทะเลเรียงสวย 📸 ปูใหญ่ close up", warn:null },
    { time:"13:30", emoji:"🕹️", loc:"Nintendo Osaka / Pokemon Center", act:"Nintendo Osaka ชั้น 6 · Pokemon Center ชั้น 13 Daimaru", tags:[{t:"¥500–5,000",c:"cost"}], map:"https://maps.google.com/?q=Nintendo+Osaka+Daimaru+Umeda", detail:"เปิด 10:00-21:00 | ชั้น 6 Daimaru Umeda = Nintendo | ชั้น 13 = Pokemon Center", photo:"📸 Pikachu ยักษ์ 📸 ของ Merch กอง", warn:null },
    { time:"15:30", emoji:"🌆", loc:"Umeda Sky Building", act:"Floating Garden 173m วิว 360° ทั้งเมือง", tags:[{t:"¥1,500",c:"cost"}], map:"https://maps.google.com/?q=Umeda+Sky+Building+Osaka", detail:"เปิด 9:30-22:30 | ช่วง 17-19น. ดีสุด ได้ทั้งแสงทอง + ไฟกลางคืน", photo:"📸 มองลงจาก Sky Garden 📸 Floating Garden ลอยฟ้า", warn:null },
    { time:"18:00", emoji:"🍣", loc:"โอซาก้า (ร้านดีๆ)", act:"มื้อค่ำสุดท้ายที่ดีที่สุด! Yakiniku / Kaiseki", tags:[{t:"¥2,000–5,000",c:"food"}], map:"https://maps.google.com/?q=Namba+Osaka", detail:"จองร้านดีๆ ล่วงหน้า! วันสุดท้ายเต็มที่!", photo:"📸 โต๊ะอาหารมื้อสุดท้าย!", warn:"จองร้านล่วงหน้า!" },
  ]},
  { id:8, label:"Day 8", date:"5 ก.ย.", city:"กลับบ้าน 🛫", items:[
    { time:"08:00", emoji:"🏠", loc:"Airbnb", act:"ตื่นนอน เก็บกระเป๋า เช็คว่าลืมอะไรไหม", tags:[], map:"https://maps.google.com/?q=Namba+Station+Osaka", detail:"Checkout ~10:00-11:00", photo:"📸 ห้องพักครั้งสุดท้าย", warn:null },
    { time:"09:00", emoji:"🛍️", loc:"แถวนัมบะ", act:"Shopping สุดท้าย! KitKat · Ora2 · ครีมกันแดด", tags:[], map:"https://maps.google.com/?q=Namba+Osaka", detail:"ซื้อในเมืองถูกกว่าที่สนามบิน!", photo:"📸 ถุงของฝากหิ้วกลับ!", warn:null },
    { time:"12:00", emoji:"🍜", loc:"แถวนัมบะ", act:"มื้อกลางวันสุดท้ายในญี่ปุ่น!", tags:[{t:"¥1,000–2,000",c:"food"}], map:"https://maps.google.com/?q=Namba+Osaka", detail:"กินสิ่งที่ยังไม่ได้กิน / อยากกินซ้ำ", photo:"📸 มื้อสุดท้ายในญี่ปุ่น!", warn:null },
    { time:"15:30", emoji:"🚂", loc:"Namba → KIX", act:"Nankai Rapi:t ~38 นาที | ถึงสนามบินก่อน 3 ชม.!", tags:[{t:"¥1,490 Rapi:t",c:"transport"},{t:"ด่วน!",c:"warn"}], map:"https://maps.google.com/?q=Kansai+International+Airport", detail:"Rapi:t มี luggage rack เหมาะกระเป๋าเยอะ | ถึงสนามบินอย่างน้อย 3 ชั่วโมงก่อนบิน!", photo:null, warn:"⚠️ ต้องถึง KIX ก่อนบิน 3 ชั่วโมง!" },
    { time:"17:00", emoji:"🛫", loc:"KIX สนามบินคันไซ", act:"เช็คอิน ผ่าน ตม. คืน ICOCA (ได้ ¥280 คืน)", tags:[{t:"คืน ICOCA ¥280",c:"cost"}], map:"https://maps.google.com/?q=Kansai+International+Airport", detail:"คืน ICOCA ก่อนผ่าน ตม.! ได้ ¥500 คืน หัก ¥220 ค่าธรรมเนียม", photo:"📸 หน้าประตูขาออก KIX 📸 ถ่ายกลุ่ม 4 คนสุดท้าย!", warn:"⚠️ คืน ICOCA ก่อนผ่าน ตม.!" },
    { time:"19:55", emoji:"✈️", loc:"KIX → DMK", act:"บินกลับบ้าน! ลา Japan 👋 เหนื่อยแต่คุ้ม!", tags:[{t:"GMT+9",c:"transport"}], map:"https://maps.google.com/?q=Kansai+International+Airport", detail:"เวลาไทย -2 ชั่วโมงจาก JP", photo:"📸 หน้าต่างเครื่อง bye Japan! 👋", warn:null },
  ]},
];

const CHECKLIST = [
  { group:"📄 เอกสาร & การเงิน", items:[
    {id:"c1",label:"หนังสือเดินทาง (พาสปอร์ต)", sub:"เหลืออายุ 6 เดือนขึ้นไป"},
    {id:"c2",label:"สำเนาพาสปอร์ต", sub:"ถ่ายเก็บไว้ในมือถือ + Google Drive"},
    {id:"c3",label:"ตั๋วเครื่องบิน", sub:"พิมพ์หรือ save เป็น PDF"},
    {id:"c4",label:"Booking Airbnb", sub:"เก็บเบอร์ติดต่อเจ้าของ (คุณเคน)"},
    {id:"c5",label:"ตั๋ว USJ", sub:"จอง online ก่อนไป!"},
    {id:"c6",label:"เงินเยนสด", sub:"อย่างน้อย ¥15,000–20,000/คน"},
    {id:"c7",label:"บัตรเครดิต/เดบิต", sub:"ที่ใช้ต่างประเทศได้ เช็คค่าธรรมเนียม"},
    {id:"c8",label:"Visit Japan Web", sub:"กรอกให้เสร็จก่อนขึ้นเครื่อง"},
  ]},
  { group:"📱 สื่อสาร & แอป", items:[
    {id:"c9",label:"เปิดโรมมิ่ง True GO Travel", sub:"สมัครก่อนไปตั้งแต่อยู่ไทย"},
    {id:"c10",label:"โหลด USJ Official App", sub:"จองคิว Nintendo World + DK ก่อนวันไป"},
    {id:"c11",label:"Google Maps Offline", sub:"ดาวน์โหลด Osaka Kyoto Nara Kobe ไว้ offline"},
    {id:"c12",label:"Google Translate", sub:"โหลดภาษาญี่ปุ่น offline"},
    {id:"c13",label:"IC Card Japan (Info)", sub:"ซื้อ ICOCA ที่ KIX วันแรก ¥2,000"},
  ]},
  { group:"🎒 อุปกรณ์ถ่ายรูป", items:[
    {id:"c14",label:"A7c + เลนส์ 50mm f1.8", sub:"เช็คแบต ทำความสะอาดเลนส์"},
    {id:"c15",label:"DJI Osmo Pocket 3", sub:"ชาร์จแบต เช็ค microSD"},
    {id:"c16",label:"DJI Osmo Nano", sub:"ชาร์จแบต เช็คการ์ดความจำ"},
    {id:"c17",label:"ขาตั้ง 1.5m", sub:"เช็คน็อตแน่น"},
    {id:"c18",label:"Power Bank", sub:"ชาร์จเต็ม พกขึ้นเครื่อง (ห้ามโหลดใต้)"},
    {id:"c19",label:"สายชาร์จ USB-C ทุกตัว", sub:"สายชาร์จ A7c, Pocket 3, Nano, MacBook"},
    {id:"c20",label:"การ์ดความจำสำรอง", sub:"SD card + microSD สำรองอย่างน้อย 1 ใบ/ตัว"},
    {id:"c21",label:"MacBook + ชาร์จเจอร์", sub:"สำหรับ backup รูปทุกคืน"},
  ]},
  { group:"🏥 สุขภาพ & ของใช้", items:[
    {id:"c22",label:"ยาแก้ปวดหัว / ลดไข้", sub:"Paracetamol อากาศร้อนชื้น เหนื่อยง่าย"},
    {id:"c23",label:"ยาแก้ท้องเสีย + เกลือแร่", sub:"กินอาหารใหม่บ่อย"},
    {id:"c24",label:"ครีมกันแดด SPF50+", sub:"พกหลายหลอด ใช้ทุกวัน"},
    {id:"c25",label:"ร่มพับ / เสื้อกันฝน", sub:"ฤดูไต้ฝุ่น ฝนตกบ่อย"},
    {id:"c26",label:"พัดมือถือ / สเปรย์น้ำ", sub:"ร้อนชื้นมาก 32-34°C"},
    {id:"c27",label:"ยาทากันยุง", sub:"สำหรับ Nara Park และ Uji"},
    {id:"c28",label:"ผ้าเย็น / เจลแอลกอฮอล์", sub:""},
  ]},
  { group:"👜 กระเป๋า & อุปกรณ์", items:[
    {id:"c29",label:"กระเป๋าเดินทางมีล็อก", sub:""},
    {id:"c30",label:"กระเป๋าสะพายเล็ก 1 Day Pack", sub:"พกออกเที่ยวทุกวัน กระเป๋าใหญ่ฝากที่พัก"},
    {id:"c31",label:"ถุงพลาสติก Zip Lock", sub:"ใส่ของกันฝน กันชื้น"},
    {id:"c32",label:"ถุงผ้าพับได้", sub:"สำหรับใส่ของช้อปปิ้ง Denden Town ฯลฯ"},
    {id:"c33",label:"รองเท้าเดินสบาย (ลองแล้ว)", sub:"เดินเยอะมาก Kiyomizudera, Nara ฯลฯ"},
    {id:"c34",label:"Adapter ปลั๊กไฟ", sub:"✅ มีแล้ว"},
  ]},
];

// ══════════════════════════════════════════════
// STATE
// ══════════════════════════════════════════════
let currentDay = 0;
let checked = JSON.parse(localStorage.getItem('osaka_checked') || '{}');
let expenses = JSON.parse(localStorage.getItem('osaka_expenses') || '[]');
let doneItems = JSON.parse(localStorage.getItem('osaka_done') || '{}');

// ══════════════════════════════════════════════
// COUNTDOWN
// ══════════════════════════════════════════════
function updateCountdown() {
  const now = new Date();
  const trip = new Date('2026-08-29T09:15:00+09:00');
  const diff = trip - now;
  const opts = { day:'numeric', month:'short', year:'numeric' };
  document.getElementById('today-date').textContent = now.toLocaleDateString('th-TH', opts);
  if(diff <= 0) {
    const cdBox = document.getElementById('cd-box');
    const cdMsg = document.getElementById('cd-message');
    if(cdBox) cdBox.style.display = 'none';
    if(cdMsg) cdMsg.style.display = 'flex';
    return;
  }
  // make sure normal view is visible
  const cdBox2 = document.getElementById('cd-box');
  const cdMsg2 = document.getElementById('cd-message');
  if(cdBox2) cdBox2.style.display = 'flex';
  if(cdMsg2) cdMsg2.style.display = 'none';
  const days  = Math.floor(diff / (1000*60*60*24));
  const hours = Math.floor((diff % (1000*60*60*24)) / (1000*60*60));
  const mins  = Math.floor((diff % (1000*60*60)) / (1000*60));
  const secs  = Math.floor((diff % (1000*60)) / 1000);
  document.getElementById('cd-days').textContent  = days;
  document.getElementById('cd-hours').textContent = String(hours).padStart(2,'0');
  document.getElementById('cd-mins').textContent  = String(mins).padStart(2,'0');
  document.getElementById('cd-secs').textContent  = String(secs).padStart(2,'0');
}
updateCountdown();
setInterval(updateCountdown, 1000);

// ══════════════════════════════════════════════
// NAV
// ══════════════════════════════════════════════
function switchPage(name, btn) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(b => b.classList.remove('active'));
  document.getElementById('page-'+name).classList.add('active');
  btn.classList.add('active');
}

// ══════════════════════════════════════════════
// ITINERARY
// ══════════════════════════════════════════════
function buildDayScroll() {
  const el = document.getElementById('day-scroll');
  DAYS.forEach(d => {
    const chip = document.createElement('div');
    chip.className = 'day-chip' + (d.id===0?' active':'');
    chip.innerHTML = `<span class="day-chip-num">${d.label}</span><span class="day-chip-date">${d.date}</span>`;
    chip.onclick = () => selectDay(d.id);
    el.appendChild(chip);
  });
}

function selectDay(id) {
  currentDay = id;
  document.querySelectorAll('.day-chip').forEach((c,i) => c.classList.toggle('active', i===id));
  buildTimeline();
}

function buildTimeline() {
  const day = DAYS[currentDay];
  const el = document.getElementById('timeline');
  el.innerHTML = `<div style="font-size:12px;color:var(--text-muted);margin-bottom:10px;padding:0 2px;">📍 ${day.city}</div>`;
  day.items.forEach((item, idx) => {
    const isLast = idx === day.items.length - 1;
    const doneKey = `${currentDay}_${idx}`;
    const done = doneItems[doneKey];

    const div = document.createElement('div');
    div.className = 'timeline-item';

    let tagsHTML = item.tags.map(t => `<span class="tag tag-${t.c}">${t.t}</span>`).join('');
    let mapHTML = item.map ? `<a class="map-btn" href="${item.map}" target="_blank">📍 เปิดแผนที่</a>` : '';
    let photoHTML = item.photo ? `<div style="font-size:11px;color:var(--sky);margin-top:4px;">${item.photo}</div>` : '';
    let detailHTML = item.detail ? `<div class="tl-detail" id="detail-${currentDay}-${idx}">${item.detail}${photoHTML}</div>` : '';

    div.innerHTML = `
      <div class="timeline-left">
        <div class="tl-time">${item.time}</div>
        <div class="tl-dot">${item.emoji}</div>
        ${!isLast ? '<div class="tl-line"></div>' : ''}
      </div>
      <div class="tl-card ${done?'done':''}" onclick="toggleDetail(${currentDay},${idx})">
        <div style="display:flex;justify-content:space-between;align-items:flex-start;">
          <div class="tl-loc">${item.loc}</div>
          <div onclick="event.stopPropagation();toggleDone(${currentDay},${idx})" style="font-size:20px;cursor:pointer;margin-left:8px;">${done?'✅':'⬜'}</div>
        </div>
        <div class="tl-act">${item.act}</div>
        ${item.warn ? `<div style="font-size:11px;color:var(--red);margin-top:5px;font-weight:600;">${item.warn}</div>` : ''}
        <div class="tl-tags">${tagsHTML}</div>
        ${mapHTML}
        ${detailHTML}
      </div>`;
    el.appendChild(div);
  });
}

function toggleDetail(day, idx) {
  const el = document.getElementById(`detail-${day}-${idx}`);
  if(el) el.classList.toggle('open');
}

function toggleDone(day, idx) {
  const key = `${day}_${idx}`;
  doneItems[key] = !doneItems[key];
  localStorage.setItem('osaka_done', JSON.stringify(doneItems));
  buildTimeline();
  showToast(doneItems[key] ? '✅ เสร็จแล้ว!' : '↩️ ยกเลิก');
}

// ══════════════════════════════════════════════
// CHECKLIST
// ══════════════════════════════════════════════
// Load custom items from localStorage and merge with CHECKLIST
let customItems   = JSON.parse(localStorage.getItem('osaka_custom_items') || '[]');
let hiddenItems   = JSON.parse(localStorage.getItem('osaka_hidden')       || '{}');
let overrideItems = JSON.parse(localStorage.getItem('osaka_overrides')    || '{}');

function getAllGroups() {
  // Start with base CHECKLIST, apply overrides and filter hidden
  const groups = CHECKLIST.map(g => ({
    group: g.group,
    items: g.items
      .filter(i => !hiddenItems[i.id])
      .map(i => ({
        ...i,
        label: overrideItems[i.id]?.label ?? i.label,
        sub:   overrideItems[i.id]?.sub   ?? i.sub,
      }))
  }));
  // Add custom items to their groups (or create new group)
  customItems.forEach(ci => {
    if(hiddenItems[ci.id]) return;
    const label = overrideItems[ci.id]?.label ?? ci.label;
    const sub   = overrideItems[ci.id]?.sub   ?? ci.sub;
    const existing = groups.find(g => g.group === ci.group);
    if(existing) existing.items.push({ id: ci.id, label, sub, custom: true });
    else groups.push({ group: ci.group, items: [{ id: ci.id, label, sub, custom: true }] });
  });
  return groups;
}

function buildChecklist() {
  const el = document.getElementById('checklist-container');
  el.innerHTML = '';
  const groups = getAllGroups();
  groups.forEach(group => {
    if(!group.items.length) return;
    const gDiv = document.createElement('div');
    gDiv.className = 'checklist-group';
    gDiv.innerHTML = `<div class="checklist-group-title">${group.group}</div>`;
    group.items.forEach(item => {
      const div = document.createElement('div');
      div.className = 'check-item' + (checked[item.id] ? ' checked' : '');
      const isBuiltin = !item.custom;
      div.innerHTML = `
        <div class="check-box" onclick="toggleCheck('${item.id}')">${checked[item.id]?'✓':''}</div>
        <div style="flex:1;cursor:pointer;min-width:0;" onclick="toggleCheck('${item.id}')">
          <div class="check-label">${item.label}</div>
          ${item.sub ? `<div class="check-sub">${item.sub}</div>` : ''}
        </div>
        <div class="item-actions">
          <span class="btn-edit-icon" onclick="openEditModal('${item.id}', ${isBuiltin})" title="แก้ไข / ลบ">✏️</span>
        </div>`;
      gDiv.appendChild(div);
    });
    el.appendChild(gDiv);
  });
  updateCheckProgress();
}

function toggleCheck(id) {
  checked[id] = !checked[id];
  localStorage.setItem('osaka_checked', JSON.stringify(checked));
  buildChecklist();
  showToast(checked[id] ? '✅ เช็คแล้ว!' : '↩️ ยกเลิก');
}

function addCheckItem() {
  const label = document.getElementById('new-check-label').value.trim();
  const sub   = document.getElementById('new-check-sub').value.trim();
  const group = document.getElementById('new-check-group').value;
  if(!label) { showToast('⚠️ กรอกชื่อรายการก่อน'); return; }
  const id = 'custom_' + Date.now();
  customItems.push({ id, label, sub, group });
  localStorage.setItem('osaka_custom_items', JSON.stringify(customItems));
  document.getElementById('new-check-label').value = '';
  document.getElementById('new-check-sub').value = '';
  buildChecklist();
  showToast('✅ เพิ่มรายการแล้ว!');
}

function deleteCheckItem(id) {
  // If builtin, just mark it as hidden
  const builtinExists = CHECKLIST.flatMap(g=>g.items).find(i=>i.id===id);
  if(builtinExists) {
    hiddenItems[id] = true;
    localStorage.setItem('osaka_hidden', JSON.stringify(hiddenItems));
  } else {
    customItems = customItems.filter(ci => ci.id !== id);
    localStorage.setItem('osaka_custom_items', JSON.stringify(customItems));
  }
  delete checked[id];
  localStorage.setItem('osaka_checked', JSON.stringify(checked));
  buildChecklist();
  showToast('🗑️ ลบแล้ว');
}

// ── EDIT MODAL ──────────────────────────────
let editingId = null;
let editingIsBuiltin = false;

function openEditModal(id, isBuiltin) {
  editingId = id;
  editingIsBuiltin = isBuiltin;
  // Find item data
  const allItems = getAllGroups().flatMap(g => g.items.map(i => ({...i, groupName: g.group})));
  const item = allItems.find(i => i.id === id);
  if(!item) return;

  document.getElementById('edit-item-id').value = id;
  document.getElementById('edit-item-isbuiltin').value = isBuiltin ? '1' : '0';
  document.getElementById('edit-label').value = item.label;
  document.getElementById('edit-sub').value = item.sub || '';
  document.getElementById('edit-modal-title').textContent = isBuiltin ? '✏️ แก้ไขรายการ' : '✏️ แก้ไขรายการ';

  // For builtin items, hide group selector (they stay in same group)
  const groupField = document.getElementById('edit-group-field');
  if(isBuiltin) {
    groupField.style.display = 'none';
  } else {
    groupField.style.display = 'block';
    const sel = document.getElementById('edit-group');
    sel.value = item.groupName || '⭐ เพิ่มเติม';
  }
  document.getElementById('edit-modal').classList.add('open');
}

function saveEditItem() {
  const id = document.getElementById('edit-item-id').value;
  const isBuiltin = document.getElementById('edit-item-isbuiltin').value === '1';
  const newLabel = document.getElementById('edit-label').value.trim();
  const newSub   = document.getElementById('edit-sub').value.trim();
  const newGroup = document.getElementById('edit-group').value;
  if(!newLabel) { showToast('⚠️ กรอกชื่อรายการด้วย'); return; }

  if(isBuiltin) {
    // Store override in localStorage
    if(!window.overrideItems) window.overrideItems = JSON.parse(localStorage.getItem('osaka_overrides') || '{}');
    overrideItems[id] = { label: newLabel, sub: newSub };
    localStorage.setItem('osaka_overrides', JSON.stringify(overrideItems));
  } else {
    const ci = customItems.find(c => c.id === id);
    if(ci) { ci.label = newLabel; ci.sub = newSub; ci.group = newGroup; }
    localStorage.setItem('osaka_custom_items', JSON.stringify(customItems));
  }
  closeEditModalDirect();
  buildChecklist();
  showToast('✅ บันทึกแล้ว!');
}

function confirmDeleteItem() {
  const id = document.getElementById('edit-item-id').value;
  closeEditModalDirect();
  setTimeout(() => {
    if(confirm('ลบรายการนี้ออกจากลิสต์?')) deleteCheckItem(id);
  }, 200);
}

function closeEditModal(e) {
  if(e.target === document.getElementById('edit-modal')) closeEditModalDirect();
}
function closeEditModalDirect() {
  document.getElementById('edit-modal').classList.remove('open');
  editingId = null;
}

function updateCheckProgress() {
  const all = getAllGroups().flatMap(g => g.items);
  const done = all.filter(i => checked[i.id]).length;
  const pct = all.length ? Math.round(done/all.length*100) : 0;
  document.getElementById('check-pct').textContent = pct + '%';
  document.getElementById('check-bar').style.width = pct + '%';
  document.getElementById('check-count').textContent = `เช็คแล้ว ${done} / ${all.length} รายการ`;
}

// ══════════════════════════════════════════════
// BUDGET
// ══════════════════════════════════════════════
const BUDGET_GOAL = 60000;
const CAT_EMOJI  = { food:'🍣', transport:'🚂', activity:'🎢', shopping:'🛍️', other:'💴' };
const CAT_LABEL  = { food:'อาหาร', transport:'รถไฟ', activity:'กิจกรรม', shopping:'ช้อปปิ้ง', other:'อื่นๆ' };

// ── RPG CLASS DEFINITIONS ──────────────────────────────────────
const RPG_CLASSES = {
  food: {
    label: 'Chef Master',
    thLabel: 'นักชิมสุดยอด',
    icon: '🍣',
    bigIcon: '🍱',
    gradient: 'linear-gradient(135deg,#FF6B6B,#FF8E53)',
    levels: [
      { lv:1, name:'Hungry Traveler',  th:'นักเดินทางหิวโหย',  min:0,     max:5000  },
      { lv:2, name:'Food Explorer',    th:'นักสำรวจอาหาร',     min:5000,  max:10000 },
      { lv:3, name:'Foodie',           th:'สายกินตัวจริง',     min:10000, max:16000 },
      { lv:4, name:'Gourmet',          th:'นักชิมระดับเทพ',    min:16000, max:22000 },
      { lv:5, name:'LEGEND Chef 👑',   th:'ราชาแห่งการกิน',   min:22000, max:28000 },
    ]
  },
  transport: {
    label: 'Rail Wizard',
    thLabel: 'พ่อมดรถไฟ',
    icon: '🚂',
    bigIcon: '🚄',
    gradient: 'linear-gradient(135deg,#4776E6,#8E54E9)',
    levels: [
      { lv:1, name:'Station Newbie',   th:'มือใหม่สถานี',      min:0,    max:3000  },
      { lv:2, name:'IC Card User',     th:'สาย ICOCA',          min:3000, max:6000  },
      { lv:3, name:'Rail Rider',       th:'นักเดินทางสาย JR',  min:6000, max:9000  },
      { lv:4, name:'Transit Expert',   th:'เชี่ยวชาญรางรถไฟ', min:9000, max:12000 },
      { lv:5, name:'RAIL GOD 🚅',      th:'เทพแห่งรถไฟ',       min:12000,max:15000 },
    ]
  },
  activity: {
    label: 'Adventure Hero',
    thLabel: 'นักผจญภัยตัวยง',
    icon: '🎢',
    bigIcon: '🏯',
    gradient: 'linear-gradient(135deg,#11998e,#38ef7d)',
    levels: [
      { lv:1, name:'Tourist',          th:'นักท่องเที่ยวทั่วไป', min:0,     max:5000  },
      { lv:2, name:'Explorer',         th:'นักสำรวจ',             min:5000,  max:10000 },
      { lv:3, name:'Adventurer',       th:'นักผจญภัย',            min:10000, max:15000 },
      { lv:4, name:'Quest Master',     th:'เจ้านายภารกิจ',        min:15000, max:20000 },
      { lv:5, name:'LEGEND Hero 🏆',   th:'วีรบุรุษตำนาน',        min:20000, max:25000 },
    ]
  },
  shopping: {
    label: 'Shopping Queen',
    thLabel: 'ราชินีช้อปปิ้ง',
    icon: '🛍️',
    bigIcon: '👑',
    gradient: 'linear-gradient(135deg,#f953c6,#b91d73)',
    levels: [
      { lv:1, name:'Window Shopper',   th:'แค่ดูไม่ซื้อ',       min:0,     max:3000  },
      { lv:2, name:'Casual Buyer',     th:'ซื้อของฝากนิดหน่อย', min:3000,  max:8000  },
      { lv:3, name:'Shopaholic',       th:'สายช้อปไม่หยุด',     min:8000,  max:14000 },
      { lv:4, name:'Fashion Lord',     th:'เจ้าแห่งแฟชั่น',     min:14000, max:20000 },
      { lv:5, name:'SHOP LEGEND 👑',   th:'ตำนานช้อปปิ้ง',      min:20000, max:28000 },
    ]
  },
  other: {
    label: 'Wild Card',
    thLabel: 'ไม่ระบุประเภท',
    icon: '💴',
    bigIcon: '🎲',
    gradient: 'linear-gradient(135deg,#868f96,#596164)',
    levels: [
      { lv:1, name:'Misc Spender',     th:'ใช้เงินเบ็ดเตล็ด',  min:0,    max:2000 },
      { lv:2, name:'Random Buyer',     th:'ซื้อแบบสุ่ม',        min:2000, max:5000 },
      { lv:3, name:'Wildcard',         th:'Wild Card',           min:5000, max:9000 },
      { lv:4, name:'Mystery Spender',  th:'นักใช้จ่ายลึกลับ',  min:9000, max:13000},
      { lv:5, name:'CHAOS LEGEND 🎲',  th:'ตำนานแห่งความวุ่นวาย',min:13000,max:18000},
    ]
  },
};

let prevLevels = {};

function getClassLevel(cls, amount) {
  const levels = RPG_CLASSES[cls].levels;
  let current = levels[0];
  for(const lv of levels) {
    if(amount >= lv.min) current = lv;
  }
  const nextLv = levels.find(l => l.lv === current.lv + 1);
  const pct = nextLv
    ? Math.min(100, Math.round((amount - current.min) / (nextLv.min - current.min) * 100))
    : 100;
  return { ...current, pct, nextMin: nextLv?.min ?? current.max, amount };
}

function showLevelUpToast(className, lvName) {
  let el = document.getElementById('level-up-toast');
  if(!el) {
    el = document.createElement('div');
    el.id = 'level-up-toast';
    el.className = 'level-up-toast';
    document.body.appendChild(el);
  }
  el.innerHTML = `⬆️ LEVEL UP!<br><span style="font-size:14px;">${className} → ${lvName}</span>`;
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), 2200);
}

function spawnFloatText(text, catKey) {
  const btn = document.getElementById('exp-add-btn');
  const rect = btn ? btn.getBoundingClientRect() : { left: window.innerWidth/2, top: window.innerHeight/2 };
  const el = document.createElement('div');
  el.className = 'float-text';
  el.textContent = text;
  el.style.left = (rect.left + 20) + 'px';
  el.style.top  = (rect.top - 10) + 'px';
  document.body.appendChild(el);
  setTimeout(() => el.remove(), 1100);
}

function renderClassCards(totals, dominantCat) {
  const el = document.getElementById('rpg-class-cards');
  if(!el) return;
  el.innerHTML = '';
  Object.entries(RPG_CLASSES).forEach(([key, cls]) => {
    const amt = totals[key] || 0;
    const info = getClassLevel(key, amt);
    const isDom = key === dominantCat && amt > 0;
    const card = document.createElement('div');
    card.className = 'rpg-class-card' + (isDom ? ' dominant' : '');
    card.style.background = cls.gradient;
    const expPct = info.pct;
    card.innerHTML = `
      <div class="rpg-card-bg">${cls.bigIcon}</div>
      <div class="rpg-card-top">
        <div class="rpg-class-icon">${cls.icon}</div>
        <div>
          <div class="rpg-class-name">${cls.label}</div>
          <div class="rpg-class-title">${info.name} · ${info.th}</div>
          ${isDom ? '<span class="dominant-badge">⭐ Dominant Class</span>' : ''}
        </div>
        <div class="rpg-lv">LV.${info.lv}</div>
      </div>
      <div class="rpg-exp-wrap">
        <div class="rpg-exp-bar" style="width:${expPct}%"></div>
      </div>
      <div class="rpg-exp-label">
        <span>EXP: ¥${amt.toLocaleString()}</span>
        <span>${expPct}% → LV.${Math.min(info.lv+1,5)} (¥${info.nextMin.toLocaleString()})</span>
      </div>`;
    el.appendChild(card);
  });
}

function addExpense() {
  const name   = document.getElementById('exp-name').value.trim();
  const amount = parseInt(document.getElementById('exp-amount').value);
  const cat    = document.getElementById('exp-cat').value;
  const payer  = document.getElementById('exp-payer').value;
  if(!name || !amount || amount<=0) { showToast('⚠️ กรอกข้อมูลให้ครบ'); return; }
  expenses.unshift({ name, amount, cat, payer, date: new Date().toLocaleDateString('th-TH',{day:'numeric',month:'short'}) });
  localStorage.setItem('osaka_expenses', JSON.stringify(expenses));
  document.getElementById('exp-name').value   = '';
  document.getElementById('exp-amount').value = '';
  spawnFloatText(`+¥${amount.toLocaleString()} EXP`, cat);
  updateBudget();
  showToast(`${CAT_EMOJI[cat]} EXP +${amount.toLocaleString()}!`);
}

function deleteExpense(idx) {
  expenses.splice(idx,1);
  localStorage.setItem('osaka_expenses', JSON.stringify(expenses));
  updateBudget();
  showToast('🗑️ ลบแล้ว');
}

function updateBudget() {
  const totals = { food:0, transport:0, activity:0, shopping:0, other:0 };
  let grand = 0, groupTotal = 0;
  expenses.forEach(e => {
    const perPerson = e.payer==='all' ? Math.round(e.amount/4) : e.amount;
    totals[e.cat] = (totals[e.cat]||0) + perPerson;
    grand += perPerson;
    groupTotal += e.payer==='all' ? e.amount : e.amount;
  });

  // Total bar
  const left = Math.max(0, BUDGET_GOAL - grand);
  const pct  = Math.min(100, Math.round(grand/BUDGET_GOAL*100));
  document.getElementById('b-spent').textContent = grand.toLocaleString();
  document.getElementById('b-left').textContent  = '¥' + left.toLocaleString();
  document.getElementById('b-bar').style.width   = pct + '%';

  // Dominant class
  const dominantCat = Object.entries(totals).sort((a,b)=>b[1]-a[1])[0]?.[0];

  // Level-up check
  Object.entries(RPG_CLASSES).forEach(([key]) => {
    const info = getClassLevel(key, totals[key]||0);
    if(prevLevels[key] !== undefined && info.lv > prevLevels[key]) {
      showLevelUpToast(RPG_CLASSES[key].label, info.name);
    }
    prevLevels[key] = info.lv;
  });

  // Render class cards
  renderClassCards(totals, dominantCat);

  // Split

  // Quest Log
  const listEl = document.getElementById('expense-list');
  if(!expenses.length) {
    listEl.innerHTML = '<div style="text-align:center;color:var(--text-muted);font-size:13px;padding:20px;">ยังไม่มีรายการ<br>เริ่ม Quest แรกได้เลย! ⚔️</div>';
    return;
  }
  listEl.innerHTML = '';
  expenses.slice(0,20).forEach((e,i) => {
    const cls = RPG_CLASSES[e.cat] || RPG_CLASSES.other;
    const perPerson = e.payer==='all' ? Math.round(e.amount/4) : e.amount;
    const div = document.createElement('div');
    div.className = 'rpg-expense-item';
    div.style.borderLeftColor = cls.gradient.match(/#[0-9a-fA-F]{6}/)?.[0] || '#ccc';
    div.innerHTML = `
      <div style="font-size:22px;width:32px;text-align:center;">${cls.icon}</div>
      <div style="flex:1;min-width:0;">
        <div style="font-size:13px;font-weight:700;color:var(--navy);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${e.name}</div>
        <div style="font-size:11px;color:var(--text-muted);">${e.date} · ${e.payer==='all'?'หาร 4':e.payer} · ${cls.thLabel}</div>
      </div>
      <div style="text-align:right;flex-shrink:0;">
        <div style="font-size:14px;font-weight:800;color:var(--navy);font-family:var(--font-en);">¥${perPerson.toLocaleString()}</div>
        <div style="font-size:10px;color:var(--text-muted);">/คน</div>
      </div>
      <div onclick="deleteExpense(${i})" style="color:var(--text-muted);cursor:pointer;padding:4px 6px;font-size:16px;flex-shrink:0;">✕</div>`;
    listEl.appendChild(div);
  });
}

// ══════════════════════════════════════════════
// NOTIFICATIONS
// ══════════════════════════════════════════════
const UPCOMING = [
  { day:"Day 0 | 28 ส.ค.", time:"22:00", title:"🚗 นัดเจอกัน + ออกเดินทาง", body:"กาย พัช กาน ปั้นหยา ออกเดินทางไปสนามบิน DMK!" },
  { day:"Day 0 | 28 ส.ค.", time:"23:00", title:"🛫 เช็คอิน DMK", body:"เช็คอิน โหลดกระเป๋า กรอก Visit Japan Web!" },
  { day:"Day 1 | 29 ส.ค.", time:"09:15", title:"✈️ ถึง KIX โอซาก้า!", body:"ซื้อ ICOCA ทันทีที่เคาน์เตอร์ Nankai ก่อนออกสนามบิน" },
  { day:"Day 2 | 30 ส.ค.", time:"08:00", title:"🍵 ออกไป Uji + Kyoto", body:"ออกแต่เช้า Byodoin + มัจฉะ + ยูกาตะ + Kiyomizudera" },
  { day:"Day 3 | 31 ส.ค.", time:"09:00", title:"🦌 วันนาราเที่ยวกับกวาง", body:"Kintetsu → Nakatanidou โมจิ → Deer Park → Todaiji" },
  { day:"Day 4 | 1 ก.ย.", time:"07:30", title:"🎢 USJ วันนี้! ออกด่วน!", body:"ต้องถึง Gate ก่อนเปิด 60-90 นาที จองคิว Nintendo App!" },
  { day:"Day 5 | 2 ก.ย.", time:"09:00", title:"⛩️ โอซาก้า City Day", body:"Yasaka Shrine → Shinsekai → Dotonbori → Denden Town" },
  { day:"Day 6 | 3 ก.ย.", time:"09:00", title:"🥩 วันโกเบ! Robot + เนื้อ", body:"Tetsujin Robot → Kobe Beef Steakland → Chinatown" },
  { day:"Day 7 | 4 ก.ย.", time:"09:00", title:"🏯 Katsuoji + เก็บตก", body:"วัดดารุมะ → Nintendo Osaka → Umeda Sky Building" },
  { day:"Day 8 | 5 ก.ย.", time:"15:30", title:"🛫 กลับบ้าน! ไปสนามบิน", body:"Nankai Rapi:t → KIX · ต้องถึงก่อนบิน 3 ชั่วโมง!" },
];

function buildUpcoming() {
  const el = document.getElementById('upcoming-list');
  el.innerHTML = '';
  UPCOMING.forEach(n => {
    const div = document.createElement('div');
    div.className = 'notif-item';
    div.innerHTML = `
      <div class="notif-icon">📅</div>
      <div>
        <div class="notif-title">${n.title}</div>
        <div class="notif-body">${n.body}</div>
        <div class="notif-time">${n.day} · ${n.time} น. (แจ้งก่อน 30 นาที)</div>
      </div>`;
    el.appendChild(div);
  });
}

function enableNotifications() {
  if(!('Notification' in window)) {
    document.getElementById('notif-status').textContent = '❌ เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';
    return;
  }
  Notification.requestPermission().then(perm => {
    if(perm==='granted') {
      document.getElementById('notif-status').textContent = '✅ เปิดรับการแจ้งเตือนแล้ว! จะแจ้งก่อนกิจกรรม 30 นาที';
      scheduleNotifications();
      showToast('✅ เปิดการแจ้งเตือนสำเร็จ!');
      document.getElementById('badge').textContent = '✓';
    } else {
      document.getElementById('notif-status').textContent = '❌ กรุณาอนุญาตการแจ้งเตือนในการตั้งค่าเบราว์เซอร์';
    }
  });
}

function scheduleNotifications() {
  const schedule = [
    { date:'2026-08-28T21:30:00', title:'🚗 30 นาทีก่อนนัด!', body:'กาย พัช กาน ปั้นหยา — เตรียมตัวออกเดินทาง!' },
    { date:'2026-08-28T22:30:00', title:'🛫 30 นาทีก่อนเช็คอิน DMK', body:'เช็คอิน 23:00 น. เช็คพาสปอร์ต + Visit Japan Web!' },
    { date:'2026-09-01T07:00:00', title:'🎢 USJ วันนี้! ออกเลย!', body:'ต้องถึง Gate ก่อนเปิด 60-90 นาที จองคิว App ด้วย!' },
    { date:'2026-09-05T15:00:00', title:'🛫 30 นาทีก่อนออกสนามบิน!', body:'คืน ICOCA ก่อนผ่าน ตม. ต้องถึง KIX ก่อน 3 ชั่วโมง!' },
  ];
  const now = Date.now();
  schedule.forEach(s => {
    const ms = new Date(s.date).getTime() - now;
    if(ms > 0 && ms < 30*24*60*60*1000) {
      setTimeout(() => {
        new Notification(s.title, { body: s.body, icon:'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text y=".9em" font-size="90">🇯🇵</text></svg>' });
      }, ms);
    }
  });
}

function openNotif() {
  buildUpcoming();
  document.getElementById('notif-panel').classList.add('open');
}
function closeNotif(e) {
  if(e.target===document.getElementById('notif-panel')) document.getElementById('notif-panel').classList.remove('open');
}

// ══════════════════════════════════════════════
// WEATHER
// ══════════════════════════════════════════════
function openWeather() { document.getElementById('weather-modal').classList.add('open'); }
function closeWeather(e) { if(e.target===document.getElementById('weather-modal')) document.getElementById('weather-modal').classList.remove('open'); }
function closeWeatherDirect() { document.getElementById('weather-modal').classList.remove('open'); }

// ══════════════════════════════════════════════
// TOAST
// ══════════════════════════════════════════════
let toastTimer;
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2000);
}

// ══════════════════════════════════════════════
// INIT
// ══════════════════════════════════════════════
buildDayScroll();
buildTimeline();
buildChecklist();
updateBudget();
</script>
</body>
</html>
