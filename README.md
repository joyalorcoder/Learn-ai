<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NeuralPath — AI Learning Platform</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg: #080C14;
  --bg2: #0E1420;
  --bg3: #141C2E;
  --border: rgba(255,255,255,0.07);
  --border2: rgba(255,255,255,0.12);
  --text: #E8EDF5;
  --text2: #8A9AB5;
  --text3: #4A5568;
  --accent: #4F8EF7;
  --accent2: #7B5CF0;
  --accent3: #F7A74F;
  --green: #3DD68C;
  --red: #F75A5A;
  --glow: rgba(79,142,247,0.15);
  --font-head: 'Syne', sans-serif;
  --font-body: 'DM Sans', sans-serif;
}

html, body { height: 100%; background: var(--bg); color: var(--text); font-family: var(--font-body); overflow: hidden; }

/* ── SCROLLBAR ── */
::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 2px; }

/* ── SCREENS ── */
.screen { position: fixed; inset: 0; overflow-y: auto; display: none; animation: fadeIn .35s ease; }
.screen.active { display: flex; }
@keyframes fadeIn { from { opacity:0; transform: translateY(12px); } to { opacity:1; transform:none; } }

/* ══════════════════════════════════════════════════════
   LANDING SCREEN
══════════════════════════════════════════════════════ */
#screen-landing {
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 40px 20px;
  background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(79,142,247,0.12) 0%, transparent 70%),
              radial-gradient(ellipse 50% 40% at 80% 80%, rgba(123,92,240,0.08) 0%, transparent 60%),
              var(--bg);
}

.landing-logo {
  display: flex; align-items: center; gap: 12px; margin-bottom: 56px;
}
.logo-icon {
  width: 44px; height: 44px; border-radius: 12px;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  display: flex; align-items: center; justify-content: center;
  font-size: 22px; box-shadow: 0 0 32px rgba(79,142,247,0.4);
}
.logo-name { font-family: var(--font-head); font-size: 22px; font-weight: 700; letter-spacing: -0.5px; }
.logo-name span { color: var(--accent); }

.landing-hero { text-align: center; max-width: 640px; }
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 6px 14px; border-radius: 100px;
  border: 1px solid rgba(79,142,247,0.3);
  background: rgba(79,142,247,0.08);
  font-size: 12px; font-weight: 500; color: var(--accent);
  margin-bottom: 28px; letter-spacing: 0.5px; text-transform: uppercase;
}
.hero-badge::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1;} 50%{opacity:.4;} }

.hero-title {
  font-family: var(--font-head); font-size: clamp(40px, 7vw, 72px);
  font-weight: 800; line-height: 1.0; letter-spacing: -2px; margin-bottom: 20px;
}
.hero-title .grad {
  background: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}

.hero-sub { font-size: 17px; color: var(--text2); line-height: 1.7; margin-bottom: 40px; font-weight: 300; }

.btn-primary {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 16px 36px; border-radius: 100px; border: none; cursor: pointer;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  color: #fff; font-family: var(--font-body); font-size: 16px; font-weight: 500;
  box-shadow: 0 0 40px rgba(79,142,247,0.35);
  transition: transform .2s, box-shadow .2s;
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 4px 48px rgba(79,142,247,0.5); }
.btn-primary:active { transform: translateY(0); }

.landing-levels {
  display: flex; gap: 10px; flex-wrap: wrap; justify-content: center;
  margin-top: 56px; max-width: 680px;
}
.level-chip {
  display: flex; align-items: center; gap: 8px;
  padding: 8px 16px; border-radius: 100px;
  border: 1px solid var(--border);
  background: var(--bg2);
  font-size: 13px; color: var(--text2);
  transition: border-color .2s, color .2s;
}
.level-chip:hover { border-color: var(--border2); color: var(--text); }

/* ══════════════════════════════════════════════════════
   LEVEL SELECT SCREEN
══════════════════════════════════════════════════════ */
#screen-select {
  flex-direction: column;
  align-items: center;
  padding: 40px 20px 80px;
  background: var(--bg);
}

.screen-header {
  width: 100%; max-width: 860px;
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 48px;
}
.screen-title { font-family: var(--font-head); font-size: 28px; font-weight: 700; letter-spacing: -0.5px; }
.screen-sub { font-size: 14px; color: var(--text2); margin-top: 4px; }

.level-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 14px; width: 100%; max-width: 860px; }

.level-card {
  border: 1px solid var(--border);
  background: var(--bg2);
  border-radius: 20px;
  padding: 24px;
  cursor: pointer;
  transition: border-color .2s, transform .2s, box-shadow .2s;
  position: relative; overflow: hidden;
}
.level-card::before {
  content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px;
  background: var(--card-color, var(--accent));
  opacity: 0; transition: opacity .2s;
}
.level-card:hover { border-color: var(--border2); transform: translateY(-3px); box-shadow: 0 12px 40px rgba(0,0,0,0.4); }
.level-card:hover::before { opacity: 1; }
.level-card.locked { opacity: 0.45; cursor: not-allowed; }
.level-card.locked:hover { transform: none; box-shadow: none; border-color: var(--border); }

.card-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 16px; }
.card-emoji { font-size: 28px; }
.card-num {
  font-family: var(--font-head); font-size: 11px; font-weight: 700;
  letter-spacing: 2px; text-transform: uppercase;
  color: var(--text3); padding: 4px 10px; border-radius: 100px;
  border: 1px solid var(--border);
}
.card-name { font-family: var(--font-head); font-size: 19px; font-weight: 700; margin-bottom: 6px; }
.card-sub { font-size: 13px; color: var(--text2); line-height: 1.5; margin-bottom: 16px; }
.card-topics { font-size: 12px; color: var(--text3); }
.card-badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 4px 10px; border-radius: 100px;
  font-size: 11px; font-weight: 500; margin-top: 14px;
}
.badge-available { background: rgba(61,214,140,0.12); color: var(--green); border: 1px solid rgba(61,214,140,0.2); }
.badge-locked { background: rgba(255,255,255,0.04); color: var(--text3); border: 1px solid var(--border); }

/* ══════════════════════════════════════════════════════
   VERIFICATION SCREEN
══════════════════════════════════════════════════════ */
#screen-verify {
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  background: var(--bg);
}

.verify-card {
  width: 100%; max-width: 580px;
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 28px;
  overflow: hidden;
}

.verify-progress-bar {
  height: 3px; background: var(--border);
  position: relative; transition: all .4s;
}
.verify-progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--accent2));
  transition: width .5s cubic-bezier(.4,0,.2,1);
}

.verify-header {
  padding: 28px 32px 0;
  display: flex; align-items: center; gap: 14px;
}
.verify-level-badge {
  width: 42px; height: 42px; border-radius: 12px; border: 1px solid var(--border2);
  display: flex; align-items: center; justify-content: center; font-size: 20px;
  background: var(--bg3);
}
.verify-label { font-size: 12px; color: var(--text3); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 2px; }
.verify-level-name { font-family: var(--font-head); font-size: 17px; font-weight: 700; }

.verify-body { padding: 28px 32px 32px; }
.question-counter { font-size: 12px; color: var(--text3); margin-bottom: 16px; letter-spacing: 0.5px; }
.question-text { font-size: 19px; font-weight: 500; line-height: 1.5; margin-bottom: 28px; }

.options-list { display: flex; flex-direction: column; gap: 10px; }
.option-btn {
  padding: 14px 18px; border-radius: 14px;
  border: 1px solid var(--border);
  background: var(--bg3);
  color: var(--text); font-family: var(--font-body); font-size: 15px;
  text-align: left; cursor: pointer;
  display: flex; align-items: center; gap: 14px;
  transition: border-color .15s, background .15s;
}
.option-btn:hover { border-color: var(--border2); background: var(--bg); }
.option-btn.selected { border-color: var(--accent); background: rgba(79,142,247,0.08); }
.option-btn.correct { border-color: var(--green); background: rgba(61,214,140,0.08); color: var(--green); }
.option-btn.wrong { border-color: var(--red); background: rgba(247,90,90,0.08); color: var(--red); }
.option-letter {
  width: 28px; height: 28px; border-radius: 8px; flex-shrink: 0;
  border: 1px solid currentColor; display: flex; align-items: center; justify-content: center;
  font-size: 12px; font-weight: 600; opacity: 0.6;
}

.verify-footer { padding: 0 32px 28px; display: flex; align-items: center; justify-content: space-between; }
.xp-preview { font-size: 13px; color: var(--text3); }
.xp-preview span { color: var(--accent3); font-weight: 600; }

.btn-next {
  padding: 12px 28px; border-radius: 100px; border: none; cursor: pointer;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  color: #fff; font-family: var(--font-body); font-size: 14px; font-weight: 500;
  transition: opacity .2s; opacity: 0;
  pointer-events: none;
}
.btn-next.show { opacity: 1; pointer-events: all; }

/* ══════════════════════════════════════════════════════
   RESULT SCREEN
══════════════════════════════════════════════════════ */
#screen-result {
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  background: radial-gradient(ellipse 70% 50% at 50% 50%, rgba(61,214,140,0.06) 0%, transparent 70%), var(--bg);
}
#screen-result.failed {
  background: radial-gradient(ellipse 70% 50% at 50% 50%, rgba(247,90,90,0.06) 0%, transparent 70%), var(--bg);
}

.result-icon { font-size: 72px; margin-bottom: 24px; animation: popIn .5s cubic-bezier(.34,1.56,.64,1); }
@keyframes popIn { from { transform: scale(0); opacity: 0; } to { transform: scale(1); opacity: 1; } }
.result-title { font-family: var(--font-head); font-size: 36px; font-weight: 800; margin-bottom: 12px; }
.result-sub { font-size: 16px; color: var(--text2); margin-bottom: 32px; max-width: 400px; line-height: 1.6; }
.result-score {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 10px 24px; border-radius: 100px;
  background: var(--bg2); border: 1px solid var(--border2);
  font-size: 15px; font-weight: 500; margin-bottom: 32px;
}
.result-actions { display: flex; gap: 12px; flex-wrap: wrap; justify-content: center; }

.btn-secondary {
  padding: 13px 28px; border-radius: 100px;
  border: 1px solid var(--border2);
  background: transparent; color: var(--text);
  font-family: var(--font-body); font-size: 14px; font-weight: 500;
  cursor: pointer; transition: border-color .2s, background .2s;
}
.btn-secondary:hover { border-color: var(--border2); background: var(--bg2); }

/* ══════════════════════════════════════════════════════
   LEARN SCREEN (DASHBOARD)
══════════════════════════════════════════════════════ */
#screen-learn {
  flex-direction: row;
  background: var(--bg);
}

/* SIDEBAR */
.sidebar {
  width: 260px; flex-shrink: 0;
  background: var(--bg2);
  border-right: 1px solid var(--border);
  display: flex; flex-direction: column;
  height: 100vh; overflow-y: auto;
  position: sticky; top: 0;
}
.sidebar-logo {
  padding: 22px 20px;
  display: flex; align-items: center; gap: 10px;
  border-bottom: 1px solid var(--border);
}
.sidebar-logo .logo-icon { width: 34px; height: 34px; font-size: 17px; border-radius: 10px; }
.sidebar-logo .logo-name { font-size: 17px; }

.sidebar-user {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border);
}
.user-avatar {
  width: 38px; height: 38px; border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  display: flex; align-items: center; justify-content: center;
  font-size: 16px; font-weight: 700; color: #fff;
  font-family: var(--font-head); margin-bottom: 8px;
}
.user-name { font-size: 14px; font-weight: 600; margin-bottom: 2px; }
.user-level { font-size: 12px; color: var(--text3); }
.xp-bar-wrap { margin-top: 10px; }
.xp-bar-label { display: flex; justify-content: space-between; font-size: 11px; color: var(--text3); margin-bottom: 5px; }
.xp-bar { height: 4px; background: var(--border); border-radius: 2px; overflow: hidden; }
.xp-bar-fill { height: 100%; background: linear-gradient(90deg, var(--accent3), #F75A5A); border-radius: 2px; transition: width .6s cubic-bezier(.4,0,.2,1); }

.sidebar-nav { padding: 12px 0; flex: 1; }
.nav-section-label {
  padding: 8px 20px 4px;
  font-size: 10px; font-weight: 600; color: var(--text3);
  letter-spacing: 1.5px; text-transform: uppercase;
}
.nav-item {
  display: flex; align-items: center; gap: 10px;
  padding: 10px 20px; cursor: pointer;
  font-size: 14px; color: var(--text2);
  transition: color .15s, background .15s;
  border-radius: 0;
  position: relative;
}
.nav-item:hover { color: var(--text); background: rgba(255,255,255,0.03); }
.nav-item.active { color: var(--accent); background: rgba(79,142,247,0.08); }
.nav-item.active::before {
  content: ''; position: absolute; left: 0; top: 0; bottom: 0;
  width: 2px; background: var(--accent); border-radius: 0 2px 2px 0;
}
.nav-icon { font-size: 16px; width: 20px; text-align: center; }
.nav-badge {
  margin-left: auto; font-size: 11px; padding: 2px 8px;
  border-radius: 100px; background: rgba(79,142,247,0.15); color: var(--accent);
}

/* MAIN CONTENT */
.main-content {
  flex: 1; overflow-y: auto; padding: 36px 40px;
  min-height: 100vh;
}

.main-top {
  display: flex; align-items: flex-start; justify-content: space-between;
  margin-bottom: 36px; gap: 20px; flex-wrap: wrap;
}
.main-greeting { font-family: var(--font-head); font-size: 26px; font-weight: 700; margin-bottom: 4px; }
.main-date { font-size: 13px; color: var(--text3); }

.stats-row { display: flex; gap: 14px; flex-wrap: wrap; margin-bottom: 36px; }
.stat-card {
  flex: 1; min-width: 140px;
  background: var(--bg2); border: 1px solid var(--border);
  border-radius: 18px; padding: 18px 20px;
}
.stat-value { font-family: var(--font-head); font-size: 28px; font-weight: 700; margin-bottom: 4px; }
.stat-label { font-size: 12px; color: var(--text3); }
.stat-delta { font-size: 11px; color: var(--green); margin-top: 4px; }

.section-title {
  font-family: var(--font-head); font-size: 17px; font-weight: 700;
  margin-bottom: 16px; display: flex; align-items: center; gap: 10px;
}

/* CURRENT LEVEL CARD */
.current-level-card {
  background: var(--bg2); border: 1px solid var(--border);
  border-radius: 22px; padding: 28px; margin-bottom: 28px;
  position: relative; overflow: hidden;
}
.current-level-card::before {
  content: ''; position: absolute; top: -40px; right: -40px;
  width: 180px; height: 180px; border-radius: 50%;
  background: radial-gradient(circle, var(--accent) 0%, transparent 70%);
  opacity: 0.06;
}
.clc-top { display: flex; align-items: center; gap: 16px; margin-bottom: 20px; }
.clc-emoji { font-size: 40px; }
.clc-info .level-tag { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 4px; }
.clc-info .level-name { font-family: var(--font-head); font-size: 22px; font-weight: 700; }
.clc-info .level-sub { font-size: 14px; color: var(--text2); }
.modules-progress { display: flex; gap: 8px; flex-wrap: wrap; }
.module-dot {
  padding: 6px 14px; border-radius: 100px; font-size: 12px; font-weight: 500;
  border: 1px solid var(--border);
}
.module-dot.done { background: rgba(61,214,140,0.1); color: var(--green); border-color: rgba(61,214,140,0.2); }
.module-dot.current { background: rgba(79,142,247,0.1); color: var(--accent); border-color: rgba(79,142,247,0.2); animation: glow-pulse 2s infinite; }
.module-dot.locked { color: var(--text3); }
@keyframes glow-pulse { 0%,100%{box-shadow:none;} 50%{box-shadow:0 0 12px rgba(79,142,247,0.3);} }

/* MODULE CARDS */
.modules-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 14px; margin-bottom: 28px; }
.module-card {
  background: var(--bg2); border: 1px solid var(--border);
  border-radius: 18px; padding: 20px; cursor: pointer;
  transition: border-color .2s, transform .2s;
}
.module-card:hover:not(.mc-locked) { border-color: var(--border2); transform: translateY(-2px); }
.module-card.mc-locked { opacity: 0.4; cursor: not-allowed; }
.mc-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
.mc-num {
  font-size: 11px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
  color: var(--accent); background: rgba(79,142,247,0.1); padding: 3px 10px; border-radius: 100px;
}
.mc-status { font-size: 18px; }
.mc-name { font-family: var(--font-head); font-size: 16px; font-weight: 600; margin-bottom: 6px; }
.mc-desc { font-size: 13px; color: var(--text2); line-height: 1.5; margin-bottom: 14px; }
.mc-meta { display: flex; gap: 14px; }
.mc-meta-item { font-size: 12px; color: var(--text3); display: flex; align-items: center; gap: 5px; }

/* ══════════════════════════════════════════════════════
   LESSON SCREEN
══════════════════════════════════════════════════════ */
#screen-lesson {
  flex-direction: column;
  background: var(--bg);
  overflow-y: auto;
  min-height: 100vh;
}

.lesson-topbar {
  display: flex; align-items: center; gap: 16px;
  padding: 18px 32px;
  border-bottom: 1px solid var(--border);
  background: var(--bg2); position: sticky; top: 0; z-index: 10;
}
.btn-back {
  width: 36px; height: 36px; border-radius: 10px;
  border: 1px solid var(--border); background: transparent; cursor: pointer;
  color: var(--text2); display: flex; align-items: center; justify-content: center;
  font-size: 16px; transition: border-color .15s, color .15s;
}
.btn-back:hover { border-color: var(--border2); color: var(--text); }
.lesson-title { font-family: var(--font-head); font-size: 17px; font-weight: 600; flex: 1; }
.lesson-xp { display: flex; align-items: center; gap: 6px; font-size: 13px; color: var(--accent3); font-weight: 500; }

.lesson-body {
  max-width: 720px; margin: 0 auto; padding: 40px 32px;
  width: 100%;
}
.lesson-module-tag {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 5px 14px; border-radius: 100px;
  border: 1px solid var(--border); font-size: 12px; color: var(--text3);
  margin-bottom: 28px;
}
.lesson-main-title {
  font-family: var(--font-head); font-size: 34px; font-weight: 800;
  line-height: 1.2; letter-spacing: -0.5px; margin-bottom: 10px;
}
.lesson-main-sub { font-size: 15px; color: var(--text2); margin-bottom: 36px; line-height: 1.6; }

.lesson-section { margin-bottom: 28px; }
.lesson-section-title {
  font-size: 13px; text-transform: uppercase; letter-spacing: 1px;
  color: var(--text3); font-weight: 600; margin-bottom: 12px;
}
.lesson-section p { font-size: 16px; line-height: 1.8; color: var(--text2); margin-bottom: 12px; }
.lesson-section p strong { color: var(--text); font-weight: 500; }

.lesson-highlight {
  background: var(--bg2); border: 1px solid var(--border);
  border-left: 3px solid var(--accent); border-radius: 12px;
  padding: 18px 20px; margin: 20px 0;
  font-size: 15px; color: var(--text2); line-height: 1.7;
}
.lesson-highlight strong { color: var(--accent); }

.lesson-list { list-style: none; display: flex; flex-direction: column; gap: 10px; margin: 16px 0; }
.lesson-list li {
  display: flex; align-items: flex-start; gap: 12px;
  font-size: 15px; color: var(--text2); line-height: 1.6;
}
.lesson-list li::before {
  content: '→'; color: var(--accent); font-weight: 700; flex-shrink: 0; margin-top: 1px;
}

.lesson-card-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 16px 0; }
.lesson-card-mini {
  background: var(--bg2); border: 1px solid var(--border);
  border-radius: 14px; padding: 16px;
}
.lcm-emoji { font-size: 24px; margin-bottom: 8px; }
.lcm-title { font-size: 14px; font-weight: 600; margin-bottom: 4px; }
.lcm-desc { font-size: 12px; color: var(--text3); line-height: 1.5; }

.lesson-complete-btn {
  width: 100%; padding: 18px; border-radius: 16px; border: none; cursor: pointer;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  color: #fff; font-family: var(--font-head); font-size: 17px; font-weight: 700;
  margin-top: 40px; transition: transform .2s, box-shadow .2s;
  box-shadow: 0 0 32px rgba(79,142,247,0.3);
}
.lesson-complete-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 40px rgba(79,142,247,0.45); }

/* ══════════════════════════════════════════════════════
   QUIZ SCREEN
══════════════════════════════════════════════════════ */
#screen-quiz {
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  background: var(--bg);
}

/* ══════════════════════════════════════════════════════
   CERTIFICATE SCREEN
══════════════════════════════════════════════════════ */
#screen-cert {
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  background: radial-gradient(ellipse 80% 60% at 50% 30%, rgba(247,167,79,0.08), transparent 70%), var(--bg);
}

.cert-card {
  width: 100%; max-width: 560px;
  background: var(--bg2);
  border: 1px solid rgba(247,167,79,0.3);
  border-radius: 28px; padding: 48px 40px;
  text-align: center; position: relative; overflow: hidden;
}
.cert-card::before {
  content: '';
  position: absolute; inset: 0;
  background: radial-gradient(ellipse at top, rgba(247,167,79,0.05), transparent 60%);
}
.cert-crown { font-size: 64px; margin-bottom: 16px; animation: popIn .6s cubic-bezier(.34,1.56,.64,1); }
.cert-tag {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 5px 14px; border-radius: 100px;
  border: 1px solid rgba(247,167,79,0.3);
  background: rgba(247,167,79,0.08);
  font-size: 11px; font-weight: 600; color: var(--accent3);
  letter-spacing: 1px; text-transform: uppercase; margin-bottom: 20px;
}
.cert-title { font-family: var(--font-head); font-size: 14px; font-weight: 600; color: var(--text3); text-transform: uppercase; letter-spacing: 2px; margin-bottom: 10px; }
.cert-name { font-family: var(--font-head); font-size: 32px; font-weight: 800; margin-bottom: 8px; }
.cert-sub { font-size: 15px; color: var(--text2); margin-bottom: 28px; line-height: 1.6; }
.cert-divider { height: 1px; background: var(--border); margin: 24px 0; }
.cert-meta { display: flex; justify-content: center; gap: 32px; }
.cert-meta-item { font-size: 12px; }
.cert-meta-label { color: var(--text3); margin-bottom: 4px; }
.cert-meta-value { font-weight: 600; color: var(--text); }
.cert-id { font-size: 10px; color: var(--text3); margin-top: 24px; font-family: monospace; letter-spacing: 1px; }

/* ── TOAST ── */
.toast {
  position: fixed; bottom: 32px; left: 50%; transform: translateX(-50%) translateY(20px);
  background: var(--bg2); border: 1px solid var(--border2); border-radius: 100px;
  padding: 12px 24px; font-size: 14px; font-weight: 500;
  display: flex; align-items: center; gap: 10px;
  z-index: 1000; opacity: 0; transition: opacity .3s, transform .3s;
  pointer-events: none; white-space: nowrap;
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
.toast .xp-gained { color: var(--accent3); font-weight: 700; }

/* ── RESPONSIVE ── */
@media (max-width: 768px) {
  .sidebar { display: none; }
  .main-content { padding: 24px 20px; }
  .lesson-body { padding: 28px 20px; }
  .lesson-card-grid { grid-template-columns: 1fr; }
  .cert-card { padding: 36px 24px; }
}
</style>
</head>
<body>

<!-- ══════════════ LANDING ══════════════ -->
<div id="screen-landing" class="screen active">
  <div class="landing-logo">
    <div class="logo-icon">🧠</div>
    <div class="logo-name">Neural<span>Path</span></div>
  </div>
  <div class="landing-hero">
    <div class="hero-badge">AI Learning Platform · 8 Levels</div>
    <h1 class="hero-title">Master AI —<br><span class="grad">level by level.</span></h1>
    <p class="hero-sub">From understanding what AI is to building complex AI ecosystems. No coding required. Verify your level, learn at your pace, earn real certificates.</p>
    <button class="btn-primary" onclick="goTo('select')">
      Start Your Journey
      <span>→</span>
    </button>
  </div>
  <div class="landing-levels">
    <div class="level-chip">🌱 Beginner</div>
    <div class="level-chip">📘 Learner</div>
    <div class="level-chip">🔍 Explorer</div>
    <div class="level-chip">🧪 Practitioner</div>
    <div class="level-chip">🔧 Builder</div>
    <div class="level-chip">🎯 Specialist</div>
    <div class="level-chip">🏆 Expert</div>
    <div class="level-chip">👑 Master</div>
  </div>
</div>

<!-- ══════════════ LEVEL SELECT ══════════════ -->
<div id="screen-select" class="screen" style="flex-direction:column;align-items:center;padding:40px 20px 80px;">
  <div class="screen-header">
    <div>
      <div class="screen-title" style="font-family:var(--font-head);">Choose Your Level</div>
      <div class="screen-sub">Select where you think you are. We'll verify and confirm.</div>
    </div>
    <button class="btn-secondary" onclick="goTo('landing')" style="font-size:13px;padding:9px 20px;">← Back</button>
  </div>
  <div class="level-grid" id="level-grid"></div>
</div>

<!-- ══════════════ VERIFY ══════════════ -->
<div id="screen-verify" class="screen">
  <div class="verify-card">
    <div class="verify-progress-bar"><div class="verify-progress-fill" id="vp-fill" style="width:0%"></div></div>
    <div class="verify-header">
      <div class="verify-level-badge" id="v-emoji"></div>
      <div>
        <div class="verify-label" id="v-testing-label">Verifying Level</div>
        <div class="verify-level-name" id="v-level-name"></div>
      </div>
    </div>
    <div class="verify-body">
      <div class="question-counter" id="v-counter"></div>
      <div class="question-text" id="v-question"></div>
      <div class="options-list" id="v-options"></div>
    </div>
    <div class="verify-footer">
      <div class="xp-preview">Correct answer: <span>+10 XP</span></div>
      <button class="btn-next" id="v-next-btn" onclick="verifyNext()">Next →</button>
    </div>
  </div>
</div>

<!-- ══════════════ RESULT ══════════════ -->
<div id="screen-result" class="screen" style="flex-direction:column;align-items:center;justify-content:center;padding:40px 20px;text-align:center;">
  <div class="result-icon" id="r-icon"></div>
  <div class="result-title" id="r-title"></div>
  <div class="result-sub" id="r-sub"></div>
  <div class="result-score" id="r-score"></div>
  <div class="result-actions" id="r-actions"></div>
</div>

<!-- ══════════════ LEARN (DASHBOARD) ══════════════ -->
<div id="screen-learn" class="screen">
  <div class="sidebar">
    <div class="sidebar-logo">
      <div class="logo-icon" style="width:34px;height:34px;font-size:17px;border-radius:10px;">🧠</div>
      <div class="logo-name" style="font-size:17px;">Neural<span style="color:var(--accent)">Path</span></div>
    </div>
    <div class="sidebar-user">
      <div class="user-avatar" id="sb-avatar">A</div>
      <div class="user-name" id="sb-name">Learner</div>
      <div class="user-level" id="sb-level">Loading…</div>
      <div class="xp-bar-wrap">
        <div class="xp-bar-label">
          <span id="sb-xp-val">0 XP</span>
          <span id="sb-xp-max">100 XP</span>
        </div>
        <div class="xp-bar"><div class="xp-bar-fill" id="sb-xp-fill" style="width:0%"></div></div>
      </div>
    </div>
    <nav class="sidebar-nav">
      <div class="nav-section-label">Learn</div>
      <div class="nav-item active" onclick="showDashboard()"><span class="nav-icon">🏠</span> Dashboard</div>
      <div class="nav-item" onclick="showModules()"><span class="nav-icon">📚</span> Modules</div>
      <div class="nav-section-label" style="margin-top:8px;">Progress</div>
      <div class="nav-item" onclick="showCertificates()"><span class="nav-icon">🎓</span> Certificates</div>
      <div class="nav-section-label" style="margin-top:8px;">Platform</div>
      <div class="nav-item" onclick="goTo('select')"><span class="nav-icon">🔄</span> Change Level</div>
      <div class="nav-item" onclick="goTo('landing')"><span class="nav-icon">🏠</span> Home</div>
    </nav>
  </div>
  <div class="main-content" id="main-content"></div>
</div>

<!-- ══════════════ LESSON ══════════════ -->
<div id="screen-lesson" class="screen">
  <div class="lesson-topbar">
    <button class="btn-back" onclick="backToLearn()">←</button>
    <div class="lesson-title" id="lesson-title-bar">Lesson</div>
    <div class="lesson-xp">⚡ <span id="lesson-xp-val">+10 XP</span></div>
  </div>
  <div class="lesson-body" id="lesson-body"></div>
</div>

<!-- ══════════════ QUIZ ══════════════ -->
<div id="screen-quiz" class="screen">
  <div class="verify-card" style="max-width:580px;margin:0 auto;">
    <div class="verify-progress-bar"><div class="verify-progress-fill" id="qp-fill" style="width:0%"></div></div>
    <div class="verify-header">
      <div class="verify-level-badge" id="q-emoji">📝</div>
      <div>
        <div class="verify-label">Module Quiz</div>
        <div class="verify-level-name" id="q-module-name"></div>
      </div>
    </div>
    <div class="verify-body">
      <div class="question-counter" id="q-counter"></div>
      <div class="question-text" id="q-question"></div>
      <div class="options-list" id="q-options"></div>
    </div>
    <div class="verify-footer">
      <div class="xp-preview">Quiz pass: <span>+20 XP</span></div>
      <button class="btn-next" id="q-next-btn" onclick="quizNext()">Next →</button>
    </div>
  </div>
</div>

<!-- ══════════════ CERTIFICATE ══════════════ -->
<div id="screen-cert" class="screen">
  <div class="cert-card">
    <div class="cert-crown">🏆</div>
    <div class="cert-tag">✦ Certificate of Achievement</div>
    <div class="cert-title">This certifies that</div>
    <div class="cert-name" id="cert-name">Learner</div>
    <div class="cert-sub" id="cert-sub">has successfully completed the AI Foundations level and demonstrated understanding of core AI concepts, terminology, and responsible use.</div>
    <div class="cert-divider"></div>
    <div class="cert-meta">
      <div class="cert-meta-item"><div class="cert-meta-label">Level</div><div class="cert-meta-value" id="cert-level">Beginner</div></div>
      <div class="cert-meta-item"><div class="cert-meta-label">Certificate</div><div class="cert-meta-value" id="cert-type">AI Foundations</div></div>
      <div class="cert-meta-item"><div class="cert-meta-label">Date</div><div class="cert-meta-value" id="cert-date"></div></div>
    </div>
    <div class="cert-id" id="cert-id">ID: NP-000000-L0</div>
  </div>
  <div style="margin-top:24px;display:flex;gap:12px;flex-wrap:wrap;justify-content:center;">
    <button class="btn-primary" onclick="goTo('learn')" style="font-size:14px;padding:12px 28px;">Continue Learning →</button>
    <button class="btn-secondary" onclick="goTo('select')" style="font-size:14px;padding:12px 28px;">Choose Level</button>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════════════════════════════
// DATA
// ═══════════════════════════════════════════════════════════════════

const LEVELS = [
  {
    id: 0, emoji: "🌱", name: "Beginner", sub: "Understanding What AI Is",
    topics: "8 topics · AI fundamentals · No prerequisites",
    cert: "AI Foundations Certificate", certType: "AI Foundations",
    certDesc: "has successfully completed the AI Foundations level and demonstrated understanding of core AI concepts, terminology, and responsible use.",
    xpRequired: 100, color: "#3DD68C",
    modules: [
      { id: "m0_0", name: "What Is AI?", desc: "Define artificial intelligence, explore its history and understand how machines learn from data.", lessons: 3, done: false, current: true },
      { id: "m0_1", name: "Types of AI", desc: "Narrow AI, General AI, Super AI — understand the spectrum and where we are today.", lessons: 3, done: false },
      { id: "m0_2", name: "AI in Daily Life", desc: "Discover the AI already surrounding you — from search engines to recommendation systems.", lessons: 3, done: false },
      { id: "m0_3", name: "Basic AI Terminology", desc: "Master the core vocabulary: model, dataset, training, tokens, parameters and more.", lessons: 3, done: false },
      { id: "m0_4", name: "AI Myths vs Reality", desc: "Separate fact from fiction. Debunk the biggest myths about what AI can and cannot do.", lessons: 3, done: false },
      { id: "m0_5", name: "Intro to Machine Learning", desc: "Understand how ML works — the difference between supervised and unsupervised learning.", lessons: 3, done: false },
      { id: "m0_6", name: "Introduction to Data", desc: "Why data is the foundation of all AI and how data quality shapes AI behaviour.", lessons: 3, done: false },
      { id: "m0_7", name: "Responsible AI Basics", desc: "Fairness, accountability, transparency and safety. Use AI ethically from day one.", lessons: 3, done: false },
    ]
  },
  {
    id: 1, emoji: "📘", name: "Learner", sub: "Using AI Tools",
    topics: "9 topics · Hands-on AI tools · Basic understanding needed",
    cert: "AI User Certificate", certType: "AI User",
    certDesc: "has successfully completed the Learner level and demonstrated the ability to use AI tools effectively for real daily tasks.",
    xpRequired: 200, color: "#4F8EF7",
    modules: [
      { id: "m1_0", name: "How AI Tools Work", desc: "Understand the mechanics behind AI tools — what happens when you type a prompt.", lessons: 3, done: false, current: true },
      { id: "m1_1", name: "Prompt Basics", desc: "Learn what a prompt is and why the words you choose completely change the output.", lessons: 3, done: false },
      { id: "m1_2", name: "AI for Writing", desc: "Use AI to draft, edit, summarise and improve any kind of written content.", lessons: 3, done: false },
      { id: "m1_3", name: "AI for Research", desc: "Use AI as your research partner — find, synthesise and validate information faster.", lessons: 3, done: false },
      { id: "m1_4", name: "AI Image Generation", desc: "Create images with text prompts. Learn the basics of visual AI generation.", lessons: 3, done: false },
      { id: "m1_5", name: "AI Productivity Tools", desc: "Survey the best AI tools for notes, scheduling, emails and daily productivity.", lessons: 3, done: false },
    ]
  },
  {
    id: 2, emoji: "🔍", name: "Explorer", sub: "Understanding How AI Thinks",
    topics: "9 topics · Prompt engineering · Critical thinking",
    cert: "AI Literacy Certificate", certType: "AI Literacy",
    certDesc: "has successfully completed the Explorer level and demonstrated critical thinking skills in evaluating and directing AI systems.",
    xpRequired: 350, color: "#F7A74F",
    modules: [
      { id: "m2_0", name: "Prompt Engineering 101", desc: "Structure your prompts to get the exact outputs you need, every time.", lessons: 3, done: false, current: true },
      { id: "m2_1", name: "Types of Prompts", desc: "Zero-shot, few-shot, role-based — master the main prompt patterns.", lessons: 3, done: false },
      { id: "m2_2", name: "AI Reasoning Basics", desc: "Chain-of-thought, step-by-step reasoning — understand how AI solves problems.", lessons: 3, done: false },
      { id: "m2_3", name: "Bias & Hallucinations", desc: "Where AI goes wrong, why it happens, and how to catch it.", lessons: 3, done: false },
      { id: "m2_4", name: "Ethical AI Use", desc: "Make responsible decisions when using AI in your work and life.", lessons: 3, done: false },
    ]
  },
  {
    id: 3, emoji: "🧪", name: "Practitioner", sub: "Building AI Workflows",
    topics: "8 topics · AI automation · Workflow design",
    cert: "AI Practitioner Certificate", certType: "AI Practitioner",
    certDesc: "has successfully completed the Practitioner level and demonstrated the ability to design and execute AI-powered workflows.",
    xpRequired: 500, color: "#F75A5A",
    modules: [
      { id: "m3_0", name: "Advanced Prompting", desc: "Chain-of-thought, meta-prompting, system prompts — level up your prompting.", lessons: 3, done: false, current: true },
      { id: "m3_1", name: "AI Workflows", desc: "Design end-to-end AI-powered processes that automate real work.", lessons: 3, done: false },
      { id: "m3_2", name: "AI Automation Basics", desc: "Connect AI to your tools and automate repetitive tasks intelligently.", lessons: 3, done: false },
    ]
  },
  {
    id: 4, emoji: "🔧", name: "Builder", sub: "Creating AI Solutions",
    topics: "7 topics · AI agents · Solution design",
    cert: "AI Builder Certificate", certType: "AI Builder",
    certDesc: "has successfully completed the Builder level and demonstrated the ability to design and build functional AI-powered solutions.",
    xpRequired: 700, color: "#7B5CF0",
    modules: [
      { id: "m4_0", name: "AI Agents", desc: "What agents are, how they think, how to direct them.", lessons: 3, done: false, current: true },
      { id: "m4_1", name: "Tool Integration", desc: "Connect AI to external tools, APIs and data sources.", lessons: 3, done: false },
    ]
  },
  {
    id: 5, emoji: "🎯", name: "Specialist", sub: "Professional AI Usage",
    topics: "7 topics · System design · Risk management",
    cert: "AI Specialist Certificate", certType: "AI Specialist",
    certDesc: "has successfully completed the Specialist level and demonstrated professional-grade AI design, governance and performance skills.",
    xpRequired: 1000, color: "#3DD6D6",
    modules: [
      { id: "m5_0", name: "Advanced Prompt Systems", desc: "Build prompt libraries, templates and systematic engineering approaches.", lessons: 3, done: false, current: true },
    ]
  },
  {
    id: 6, emoji: "🏆", name: "Expert", sub: "Building Complex AI Ecosystems",
    topics: "6 topics · Multi-agent systems · AI architecture",
    cert: "AI Expert Certification", certType: "AI Expert",
    certDesc: "has achieved Expert level and demonstrated the ability to architect and deploy large-scale AI ecosystems.",
    xpRequired: 1500, color: "#F7A74F",
    modules: [
      { id: "m6_0", name: "Multi-Agent Systems", desc: "Design systems where multiple AI agents collaborate to solve complex tasks.", lessons: 3, done: false, current: true },
    ]
  },
  {
    id: 7, emoji: "👑", name: "Master", sub: "Leading AI Innovation",
    topics: "7 topics · AI strategy · Leadership",
    cert: "AI Master Certification", certType: "AI Master",
    certDesc: "has achieved Master level — the highest designation on NeuralPath — and demonstrated strategic AI leadership, governance and innovation skills.",
    xpRequired: 2000, color: "#F7E74F",
    modules: [
      { id: "m7_0", name: "AI Leadership", desc: "Lead teams and organisations through AI transformation.", lessons: 3, done: false, current: true },
    ]
  },
];

const VERIFY_QUESTIONS = {
  0: [
    { q: "What is Artificial Intelligence?", opts: ["A type of robot that looks human", "Technology that enables machines to learn and perform tasks that typically require human intelligence", "A programming language used to build websites", "A database management system"], a: 1 },
    { q: "Which of these is an example of AI you likely use every day?", opts: ["A calculator app", "Netflix recommendation system", "A PDF reader", "A USB drive"], a: 1 },
    { q: "What is 'Narrow AI'?", opts: ["AI that runs on small computers", "AI designed to perform only one specific task", "AI that has human-level intelligence across all domains", "AI that is still in development"], a: 1 },
    { q: "What does 'training' mean in the context of AI?", opts: ["Teaching a human to use AI", "The process where an AI model learns patterns from data", "Writing the code for an AI application", "Testing a finished AI product"], a: 1 },
    { q: "Which statement about AI is TRUE?", opts: ["AI is always 100% accurate", "AI can think and feel like humans", "AI learns from data and can make mistakes", "AI understands meaning the same way humans do"], a: 2 },
  ],
  1: [
    { q: "What is a 'prompt' in the context of AI tools?", opts: ["A programming command", "The instruction or question you give to an AI to get a response", "An error message from AI", "A type of AI model"], a: 1 },
    { q: "Which is the BEST way to get a useful response from an AI writing tool?", opts: ["Type one word", "Be as vague as possible", "Provide clear context and specific instructions", "Ask in a different language"], a: 2 },
    { q: "What is AI image generation?", opts: ["Scanning physical photos into digital format", "Creating images from text descriptions using AI models", "Editing photos with standard filters", "Converting videos to images"], a: 1 },
    { q: "When using AI for research, you should always:", opts: ["Trust every AI output without checking", "Only use AI for creative tasks", "Verify important information from original sources", "Avoid AI for any research purpose"], a: 2 },
  ],
  2: [
    { q: "What is 'prompt engineering'?", opts: ["Building AI from scratch", "The skill of crafting inputs to get optimal outputs from AI", "Fixing bugs in AI code", "Managing AI server infrastructure"], a: 1 },
    { q: "What is an AI 'hallucination'?", opts: ["When AI generates visual art", "When an AI confidently produces incorrect or made-up information", "When AI processes images", "When AI runs slowly"], a: 1 },
    { q: "What is 'few-shot prompting'?", opts: ["Giving the AI very short prompts", "Providing a few examples in the prompt to guide the AI's response", "Testing an AI with few questions", "Using AI for simple tasks only"], a: 1 },
  ],
  3: [
    { q: "What is 'chain-of-thought' prompting?", opts: ["Linking multiple AI tools together", "Asking AI to reason step-by-step to reach an answer", "A type of AI training technique", "Connecting prompts to databases"], a: 1 },
    { q: "What is an AI workflow?", opts: ["The internal process of an AI model", "A sequence of AI-assisted tasks designed to complete a larger goal", "A type of AI chatbot", "The coding process for AI apps"], a: 1 },
  ],
  4: [
    { q: "What is an 'AI agent'?", opts: ["A human who manages AI systems", "An AI system that can take actions, use tools and pursue goals autonomously", "A type of AI chatbot interface", "An AI model running on a server"], a: 1 },
    { q: "In a multi-step AI workflow, what is 'tool integration'?", opts: ["Choosing which AI model to use", "Connecting AI to external services, APIs or data to extend its capabilities", "Writing code to train AI", "Monitoring AI performance"], a: 1 },
  ],
  5: [
    { q: "What does 'AI governance' refer to?", opts: ["The government regulating all AI use", "The policies, rules and oversight systems that guide responsible AI use", "The technical architecture of AI systems", "The pricing model for AI tools"], a: 1 },
    { q: "What is a 'prompt library'?", opts: ["A collection of AI model files", "A curated set of reusable, high-quality prompts for consistent AI outputs", "A database of AI training data", "A code repository for AI projects"], a: 1 },
  ],
  6: [
    { q: "What is a 'multi-agent system' in AI?", opts: ["Multiple humans using one AI", "A framework where several AI agents collaborate, each handling specialized tasks", "Many AI models stored in one server", "A type of AI testing environment"], a: 1 },
    { q: "What is meant by 'AI deployment'?", opts: ["Training a new AI model", "Making an AI system live and available for real users or systems to use", "Designing an AI interface", "Testing AI accuracy"], a: 1 },
  ],
  7: [
    { q: "What is 'AI strategy' in an organizational context?", opts: ["Technical choices about AI models", "A long-term plan for how AI will be adopted, governed and used to achieve business goals", "A list of AI tools to purchase", "The budget allocation for AI software"], a: 1 },
    { q: "What does 'AI ethics leadership' involve?", opts: ["Following all government AI laws", "Championing fairness, accountability and transparency in AI decisions at an organizational level", "Using only open-source AI", "Restricting AI usage in a company"], a: 1 },
  ],
};

const LESSON_CONTENT = {
  "m0_0_0": {
    title: "Defining Artificial Intelligence",
    sub: "Understand what AI truly means — beyond the hype.",
    xp: 10,
    body: `
      <div class="lesson-section">
        <div class="lesson-section-title">What You'll Learn</div>
        <p>By the end of this lesson, you will be able to clearly define Artificial Intelligence, explain how it differs from traditional software, and understand the core idea behind how machines learn.</p>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">The Core Definition</div>
        <p><strong>Artificial Intelligence</strong> is the field of computer science focused on building systems that can perform tasks that would normally require human intelligence.</p>
        <div class="lesson-highlight">
          <strong>Key idea:</strong> Regular software follows rules a programmer writes. AI learns rules from data — it figures them out on its own.
        </div>
        <p>Think about spam filters. An old-school filter had a list of words to block. An AI spam filter <strong>learned</strong> from millions of emails what spam looks like — and keeps getting better.</p>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">What Makes Something "AI"?</div>
        <ul class="lesson-list">
          <li>It learns from experience (data)</li>
          <li>It adapts to new situations</li>
          <li>It can generalise — apply learning to new cases it hasn't seen</li>
          <li>It can make decisions or predictions</li>
        </ul>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">AI vs Traditional Software</div>
        <div class="lesson-card-grid">
          <div class="lesson-card-mini"><div class="lcm-emoji">⚙️</div><div class="lcm-title">Traditional Software</div><div class="lcm-desc">Follows explicit rules written by developers. Input → Rule → Output. Predictable, rigid.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🧠</div><div class="lcm-title">AI Software</div><div class="lcm-desc">Learns patterns from data. Input → Learned Pattern → Output. Adaptable, improves over time.</div></div>
        </div>
      </div>
    `
  },
  "m0_0_1": {
    title: "A Short History of AI",
    sub: "From Alan Turing's question to ChatGPT — the journey in 10 minutes.",
    xp: 10,
    body: `
      <div class="lesson-section">
        <div class="lesson-section-title">Where It All Started</div>
        <p>In 1950, mathematician <strong>Alan Turing</strong> asked a simple but profound question: <em>"Can machines think?"</em> That question launched the entire field of Artificial Intelligence.</p>
        <div class="lesson-highlight">
          <strong>The Turing Test:</strong> Turing proposed that if a machine could hold a conversation indistinguishable from a human, we could say it was "intelligent." This idea still shapes AI research today.
        </div>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">Key Milestones</div>
        <div class="lesson-card-grid">
          <div class="lesson-card-mini"><div class="lcm-emoji">🕹️</div><div class="lcm-title">1956 — The Birth</div><div class="lcm-desc">John McCarthy coins the term "Artificial Intelligence" at the Dartmouth Conference.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">♟️</div><div class="lcm-title">1997 — Deep Blue</div><div class="lcm-desc">IBM's Deep Blue beats world chess champion Garry Kasparov — a landmark AI moment.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🎙️</div><div class="lcm-title">2011 — Siri & Watson</div><div class="lcm-desc">Apple's Siri launches. IBM's Watson wins Jeopardy. AI enters everyday life.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🚀</div><div class="lcm-title">2022 — ChatGPT</div><div class="lcm-desc">OpenAI's ChatGPT reaches 100 million users in 2 months — the fastest growing app in history.</div></div>
        </div>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">Why It Matters Now</div>
        <p>AI has gone from science fiction to the most transformative technology of our generation. Understanding its history helps you understand <strong>why it works the way it does</strong> — and where it's going.</p>
      </div>
    `
  },
  "m0_0_2": {
    title: "How AI Learns",
    sub: "The magic of training — how data turns into intelligence.",
    xp: 10,
    body: `
      <div class="lesson-section">
        <div class="lesson-section-title">The Learning Loop</div>
        <p>Humans learn by experience — you touch a hot stove, you learn not to. AI learns the same way, but from <strong>data</strong> instead of physical experience.</p>
        <div class="lesson-highlight">
          <strong>The core loop:</strong> Data goes in → The model finds patterns → It makes predictions → Errors are corrected → It improves → Repeat.
        </div>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">A Simple Example</div>
        <p>Imagine training an AI to recognise cats:</p>
        <ul class="lesson-list">
          <li>Show it 1 million photos labelled "cat" or "not cat"</li>
          <li>The model learns visual patterns: pointy ears, fur texture, eye shape</li>
          <li>Now it can identify cats in photos it has never seen before</li>
          <li>Show it more diverse photos → it keeps improving</li>
        </ul>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">Key Terms</div>
        <div class="lesson-card-grid">
          <div class="lesson-card-mini"><div class="lcm-emoji">📊</div><div class="lcm-title">Dataset</div><div class="lcm-desc">The collection of examples the AI learns from. More data = generally better learning.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🔁</div><div class="lcm-title">Training</div><div class="lcm-desc">The process of feeding data to the model and adjusting it until it performs well.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🧮</div><div class="lcm-title">Model</div><div class="lcm-desc">The finished "brain" — the mathematical structure that holds everything it has learned.</div></div>
          <div class="lesson-card-mini"><div class="lcm-emoji">🎯</div><div class="lcm-title">Inference</div><div class="lcm-desc">Using the trained model to make predictions on new, unseen data. This is what you use daily.</div></div>
        </div>
      </div>
    `
  }
};

const MODULE_QUIZZES = {
  "m0_0": [
    { q: "What is the fundamental difference between AI and traditional software?", opts: ["AI is faster", "AI learns patterns from data instead of following fixed rules", "AI uses more memory", "AI is written in a different language"], a: 1 },
    { q: "Who asked 'Can machines think?' in 1950?", opts: ["Alan Turing", "John McCarthy", "Elon Musk", "Alan Gates"], a: 0 },
    { q: "What does 'training' an AI model mean?", opts: ["Teaching humans to use AI", "The process where a model learns from data to improve its predictions", "Writing the code for an AI app", "Testing a model's speed"], a: 1 },
    { q: "In the AI learning loop, what happens after an AI makes a prediction error?", opts: ["The model is deleted", "The error is used to correct and improve the model", "Training stops", "A human rewrites the code"], a: 1 },
    { q: "Which of these is an example of AI used in everyday life?", opts: ["A calculator", "A PDF viewer", "A music streaming recommendation system", "A word processor"], a: 2 },
  ],
  "m0_1": [
    { q: "What type of AI is designed to do only one specific task?", opts: ["Super AI", "General AI", "Narrow AI", "Creative AI"], a: 2 },
    { q: "Which best describes 'Artificial General Intelligence' (AGI)?", opts: ["AI that can perform any intellectual task a human can", "AI that is very fast at calculations", "AI used in medicine", "AI that generates images"], a: 0 },
    { q: "Where are we today in the AI spectrum?", opts: ["Super AI era", "General AI era", "Early Narrow AI era", "Post-AI era"], a: 2 },
  ],
};

// ═══════════════════════════════════════════════════════════════════
// STATE
// ═══════════════════════════════════════════════════════════════════
let state = {
  userName: "Learner",
  selectedLevel: 0,
  confirmedLevel: 0,
  xp: 0,
  xpToNext: 100,
  streak: 0,
  completedModules: new Set(),
  completedLessons: new Set(),
  earnedCerts: [],
  // verify state
  vQueue: [],       // [{levelId, questions}]
  vQueueIndex: 0,
  vCurrentQ: 0,
  vAnswered: null,
  vCorrect: 0,
  vTotal: 0,
  // quiz state
  quizModuleId: null,
  quizQuestions: [],
  quizCurrentQ: 0,
  quizAnswered: null,
  quizCorrect: 0,
  // lesson
  currentLessonId: null,
  currentModuleId: null,
};

// ═══════════════════════════════════════════════════════════════════
// NAVIGATION
// ═══════════════════════════════════════════════════════════════════
function goTo(screenId) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById('screen-' + screenId).classList.add('active');
}

function backToLearn() {
  goTo('learn');
  showDashboard();
}

// ═══════════════════════════════════════════════════════════════════
// LANDING → SELECT
// ═══════════════════════════════════════════════════════════════════
function buildLevelGrid() {
  const grid = document.getElementById('level-grid');
  grid.innerHTML = '';
  LEVELS.forEach((lv, i) => {
    const card = document.createElement('div');
    card.className = 'level-card' + (i > 1 ? ' locked' : '');
    card.style.setProperty('--card-color', lv.color);
    card.innerHTML = `
      <div class="card-top">
        <div class="card-emoji">${lv.emoji}</div>
        <div class="card-num">Level ${i + 1}</div>
      </div>
      <div class="card-name">${lv.name}</div>
      <div class="card-sub">${lv.sub}</div>
      <div class="card-topics">${lv.topics}</div>
      <div class="card-badge ${i <= 1 ? 'badge-available' : 'badge-locked'}">
        ${i <= 1 ? '✓ Available' : '🔒 Complete Level ' + i + ' first'}
      </div>
    `;
    if (i <= 1) card.onclick = () => startVerification(i);
    grid.appendChild(card);
  });
}

// ═══════════════════════════════════════════════════════════════════
// VERIFICATION SYSTEM
// ═══════════════════════════════════════════════════════════════════
function startVerification(targetLevel) {
  state.selectedLevel = targetLevel;
  // build queue: test from level 0 up to targetLevel
  state.vQueue = [];
  for (let i = 0; i <= targetLevel; i++) {
    if (VERIFY_QUESTIONS[i]) {
      state.vQueue.push({ levelId: i, questions: VERIFY_QUESTIONS[i] });
    }
  }
  state.vQueueIndex = 0;
  state.vCorrect = 0;
  state.vTotal = 0;
  startNextVerifyLevel();
  goTo('verify');
}

function startNextVerifyLevel() {
  const chunk = state.vQueue[state.vQueueIndex];
  state.vCurrentQ = 0;
  state.vAnswered = null;
  renderVerifyQuestion(chunk);
}

function renderVerifyQuestion(chunk) {
  const lv = LEVELS[chunk.levelId];
  const q = chunk.questions[state.vCurrentQ];
  const total = chunk.questions.length;

  document.getElementById('v-emoji').textContent = lv.emoji;
  document.getElementById('v-level-name').textContent = lv.name + ' Level';
  document.getElementById('v-counter').textContent = `Question ${state.vCurrentQ + 1} of ${total}`;
  document.getElementById('v-question').textContent = q.q;
  document.getElementById('vp-fill').style.width = ((state.vCurrentQ / total) * 100) + '%';

  const opts = document.getElementById('v-options');
  opts.innerHTML = '';
  q.opts.forEach((o, i) => {
    const btn = document.createElement('button');
    btn.className = 'option-btn';
    btn.innerHTML = `<span class="option-letter">${['A','B','C','D'][i]}</span> ${o}`;
    btn.onclick = () => selectVerifyAnswer(i, q.a, chunk);
    opts.appendChild(btn);
  });

  state.vAnswered = null;
  document.getElementById('v-next-btn').classList.remove('show');
}

function selectVerifyAnswer(selected, correct, chunk) {
  if (state.vAnswered !== null) return;
  state.vAnswered = selected;
  state.vTotal++;

  const btns = document.querySelectorAll('#v-options .option-btn');
  btns.forEach((btn, i) => {
    if (i === correct) btn.classList.add('correct');
    else if (i === selected && selected !== correct) btn.classList.add('wrong');
    btn.onclick = null;
  });

  if (selected === correct) {
    state.vCorrect++;
    addXP(10);
    showToast('✓ Correct! +10 XP');
  } else {
    showToast('✗ Not quite. The correct answer is highlighted.');
  }

  document.getElementById('v-next-btn').classList.add('show');
}

function verifyNext() {
  const chunk = state.vQueue[state.vQueueIndex];
  state.vCurrentQ++;

  if (state.vCurrentQ < chunk.questions.length) {
    renderVerifyQuestion(chunk);
    return;
  }

  // Finished this level's questions
  const passed = state.vCorrect >= Math.ceil(chunk.questions.length * 0.6);

  if (!passed) {
    // Failed — recommend this level
    showVerifyFail(chunk.levelId);
    return;
  }

  state.vQueueIndex++;
  if (state.vQueueIndex < state.vQueue.length) {
    // Move to next level verification
    state.vCorrect = 0;
    startNextVerifyLevel();
  } else {
    // All passed — confirmed at selected level
    showVerifyPass(state.selectedLevel);
  }
}

function showVerifyPass(levelId) {
  const lv = LEVELS[levelId];
  state.confirmedLevel = levelId;

  document.getElementById('screen-result').classList.remove('failed');
  document.getElementById('r-icon').textContent = '🎯';
  document.getElementById('r-title').textContent = 'Level Confirmed!';
  document.getElementById('r-sub').textContent = `Your skills match ${lv.emoji} ${lv.name} level. You're ready to start learning!`;
  document.getElementById('r-score').innerHTML = `Score: ${state.vCorrect}/${state.vTotal} questions correct`;
  document.getElementById('r-actions').innerHTML = `
    <button class="btn-primary" onclick="enterLearning(${levelId})">Start ${lv.name} Level →</button>
    <button class="btn-secondary" onclick="goTo('select')">Choose Different Level</button>
  `;
  goTo('result');
}

function showVerifyFail(failedAt) {
  const recommended = failedAt;
  const lv = LEVELS[recommended];

  document.getElementById('screen-result').classList.add('failed');
  document.getElementById('r-icon').textContent = '🔍';
  document.getElementById('r-title').textContent = 'We Found Your Level';
  document.getElementById('r-sub').textContent = `Based on your answers, ${lv.emoji} ${lv.name} is your ideal starting point. You'll build strong foundations here.`;
  document.getElementById('r-score').innerHTML = `${state.vCorrect}/${state.vTotal} correct · Recommended: ${lv.emoji} ${lv.name}`;
  document.getElementById('r-actions').innerHTML = `
    <button class="btn-primary" onclick="enterLearning(${recommended})">Start ${lv.name} ✓</button>
    <button class="btn-secondary" onclick="enterLearning(${state.selectedLevel})">Continue at ${LEVELS[state.selectedLevel].name} anyway</button>
    <button class="btn-secondary" onclick="goTo('select')">Choose Level</button>
  `;
  goTo('result');
}

// ═══════════════════════════════════════════════════════════════════
// LEARNING DASHBOARD
// ═══════════════════════════════════════════════════════════════════
function enterLearning(levelId) {
  state.confirmedLevel = levelId;
  updateSidebar();
  showDashboard();
  goTo('learn');
}

function updateSidebar() {
  const lv = LEVELS[state.confirmedLevel];
  document.getElementById('sb-name').textContent = state.userName;
  document.getElementById('sb-level').textContent = lv.emoji + ' ' + lv.name;
  document.getElementById('sb-avatar').textContent = state.userName[0].toUpperCase();
  const pct = Math.min(100, (state.xp / lv.xpRequired) * 100);
  document.getElementById('sb-xp-val').textContent = state.xp + ' XP';
  document.getElementById('sb-xp-max').textContent = lv.xpRequired + ' XP';
  document.getElementById('sb-xp-fill').style.width = pct + '%';
}

function showDashboard() {
  setActiveNav(0);
  const lv = LEVELS[state.confirmedLevel];
  const mc = document.getElementById('main-content');
  const pct = Math.min(100, (state.xp / lv.xpRequired) * 100);
  const completedCount = [...state.completedModules].filter(id => id.startsWith('m' + state.confirmedLevel)).length;

  mc.innerHTML = `
    <div class="main-top">
      <div>
        <div class="main-greeting">Welcome back 👋</div>
        <div class="main-date">${new Date().toLocaleDateString('en-US', {weekday:'long', month:'long', day:'numeric'})}</div>
      </div>
    </div>

    <div class="stats-row">
      <div class="stat-card">
        <div class="stat-value" style="color:var(--accent3)">${state.xp}</div>
        <div class="stat-label">Total XP</div>
        <div class="stat-delta">↑ Keep going!</div>
      </div>
      <div class="stat-card">
        <div class="stat-value" style="color:var(--accent)">${completedCount}</div>
        <div class="stat-label">Modules Done</div>
      </div>
      <div class="stat-card">
        <div class="stat-value" style="color:var(--green)">${state.earnedCerts.length}</div>
        <div class="stat-label">Certificates</div>
      </div>
      <div class="stat-card">
        <div class="stat-value" style="color:var(--accent2)">${Math.round(pct)}%</div>
        <div class="stat-label">Level Progress</div>
      </div>
    </div>

    <div class="current-level-card">
      <div class="clc-top">
        <div class="clc-emoji">${lv.emoji}</div>
        <div class="clc-info">
          <div class="level-tag">Current Level</div>
          <div class="level-name">${lv.name}</div>
          <div class="level-sub">${lv.sub}</div>
        </div>
      </div>
      <div style="margin-bottom:14px;">
        <div style="display:flex;justify-content:space-between;font-size:12px;color:var(--text3);margin-bottom:6px;">
          <span>Level Progress</span><span>${state.xp} / ${lv.xpRequired} XP</span>
        </div>
        <div style="height:6px;background:var(--border);border-radius:3px;overflow:hidden;">
          <div style="height:100%;width:${pct}%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:3px;transition:width .6s;"></div>
        </div>
      </div>
      <div class="modules-progress">
        ${lv.modules.slice(0, 6).map((m, i) => `
          <div class="module-dot ${state.completedModules.has(m.id) ? 'done' : i === 0 ? 'current' : 'locked'}">
            ${state.completedModules.has(m.id) ? '✓ ' : ''}${m.name}
          </div>
        `).join('')}
        ${lv.modules.length > 6 ? `<div class="module-dot locked">+${lv.modules.length - 6} more</div>` : ''}
      </div>
    </div>

    <div class="section-title">📚 Your Modules</div>
    <div class="modules-grid">
      ${lv.modules.map((m, i) => buildModuleCard(m, i)).join('')}
    </div>
  `;
}

function buildModuleCard(m, index) {
  const done = state.completedModules.has(m.id);
  const unlocked = index === 0 || state.completedModules.has(LEVELS[state.confirmedLevel].modules[index - 1]?.id);
  const status = done ? '✅' : unlocked ? '▶' : '🔒';
  return `
    <div class="module-card ${unlocked ? '' : 'mc-locked'}" onclick="${unlocked ? `openModule('${m.id}')` : ''}">
      <div class="mc-top">
        <div class="mc-num">Module ${m.id.split('_')[1].replace(/^0/, '') || '1'}</div>
        <div class="mc-status">${status}</div>
      </div>
      <div class="mc-name">${m.name}</div>
      <div class="mc-desc">${m.desc}</div>
      <div class="mc-meta">
        <div class="mc-meta-item">📖 ${m.lessons} lessons</div>
        <div class="mc-meta-item">⚡ +${m.lessons * 10 + 20} XP</div>
        ${done ? '<div class="mc-meta-item" style="color:var(--green)">✓ Complete</div>' : ''}
      </div>
    </div>
  `;
}

function showModules() {
  setActiveNav(1);
  const lv = LEVELS[state.confirmedLevel];
  const mc = document.getElementById('main-content');
  mc.innerHTML = `
    <div class="main-top">
      <div>
        <div class="main-greeting">${lv.emoji} ${lv.name} — All Modules</div>
        <div class="main-date">${lv.modules.length} modules · ${lv.modules.reduce((a,m) => a + m.lessons, 0)} lessons total</div>
      </div>
    </div>
    <div class="modules-grid">
      ${lv.modules.map((m, i) => buildModuleCard(m, i)).join('')}
    </div>
  `;
}

function showCertificates() {
  setActiveNav(2);
  const mc = document.getElementById('main-content');
  if (state.earnedCerts.length === 0) {
    mc.innerHTML = `
      <div class="main-top"><div><div class="main-greeting">🎓 Certificates</div></div></div>
      <div style="text-align:center;padding:80px 20px;color:var(--text3);">
        <div style="font-size:48px;margin-bottom:16px;">🔒</div>
        <div style="font-family:var(--font-head);font-size:20px;color:var(--text2);margin-bottom:8px;">No certificates yet</div>
        <div style="font-size:14px;">Complete all modules in a level to earn your certificate.</div>
        <button class="btn-primary" style="margin-top:24px;font-size:14px;padding:12px 28px;" onclick="showDashboard()">Go to Dashboard</button>
      </div>
    `;
  } else {
    mc.innerHTML = `
      <div class="main-top"><div><div class="main-greeting">🎓 Your Certificates</div></div></div>
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:14px;">
        ${state.earnedCerts.map(c => `
          <div style="background:var(--bg2);border:1px solid rgba(247,167,79,0.2);border-radius:18px;padding:24px;text-align:center;cursor:pointer;" onclick="viewCert(${c.levelId})">
            <div style="font-size:40px;margin-bottom:12px;">🏆</div>
            <div style="font-family:var(--font-head);font-size:16px;font-weight:700;margin-bottom:4px;">${c.certType}</div>
            <div style="font-size:12px;color:var(--text3);">${c.date}</div>
            <div style="margin-top:14px;font-size:11px;padding:4px 12px;background:rgba(247,167,79,0.1);color:var(--accent3);border-radius:100px;display:inline-block;">${LEVELS[c.levelId].emoji} ${LEVELS[c.levelId].name}</div>
          </div>
        `).join('')}
      </div>
    `;
  }
}

function setActiveNav(idx) {
  document.querySelectorAll('.nav-item').forEach((n, i) => n.classList.toggle('active', i === idx));
}

// ═══════════════════════════════════════════════════════════════════
// MODULE & LESSON FLOW
// ═══════════════════════════════════════════════════════════════════
function openModule(moduleId) {
  const lv = LEVELS[state.confirmedLevel];
  const mod = lv.modules.find(m => m.id === moduleId);
  if (!mod) return;
  state.currentModuleId = moduleId;

  // Show lesson list inside dashboard
  const mc = document.getElementById('main-content');
  const [lvIdx, modIdx] = moduleId.replace('m','').split('_').map(Number);
  const lessonTitles = [
    ["Defining Artificial Intelligence", "A Short History of AI", "How AI Learns"],
    ["Narrow AI (ANI)", "General AI (AGI)", "Super AI (ASI)"],
    ["AI You Already Use", "AI in Industry", "The Invisible AI"],
    ["Core Terms: Model, Dataset, Training", "Input, Output, Prompt, Response", "Parameters, Weights, and Tokens"],
    ["Common AI Myths", "What AI Can and Cannot Do", "AI Hype vs. Real Capability"],
    ["What Is Machine Learning?", "Supervised vs. Unsupervised Learning", "How a Model Gets Trained"],
    ["Why Data Is the Foundation of AI", "Types of Data", "Data Quality and Bias"],
    ["What Is Responsible AI?", "AI and Privacy", "Ethical Use of AI Tools"],
  ];
  const defaultTitles = ["Lesson 1", "Lesson 2", "Lesson 3"];
  const titles = lessonTitles[modIdx] || defaultTitles;

  mc.innerHTML = `
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:32px;">
      <button class="btn-back" onclick="showDashboard()">←</button>
      <div>
        <div style="font-family:var(--font-head);font-size:22px;font-weight:700;">${mod.name}</div>
        <div style="font-size:13px;color:var(--text3);">${mod.lessons} lessons · Quiz · ${mod.lessons * 10 + 20} XP</div>
      </div>
    </div>
    <div style="display:flex;flex-direction:column;gap:10px;max-width:600px;">
      ${titles.slice(0, mod.lessons).map((title, i) => {
        const lessonId = moduleId + '_' + i;
        const done = state.completedLessons.has(lessonId);
        return `
          <div style="background:var(--bg2);border:1px solid ${done ? 'rgba(61,214,140,0.2)' : 'var(--border)'};border-radius:16px;padding:18px 20px;cursor:pointer;display:flex;align-items:center;gap:16px;transition:border-color .2s;" onclick="openLesson('${lessonId}','${moduleId}')" onmouseover="this.style.borderColor='var(--border2)'" onmouseout="this.style.borderColor='${done ? 'rgba(61,214,140,0.2)' : 'var(--border)'}'">
            <div style="width:36px;height:36px;border-radius:10px;background:${done ? 'rgba(61,214,140,0.1)' : 'var(--bg3)'};border:1px solid ${done ? 'rgba(61,214,140,0.3)' : 'var(--border)'};display:flex;align-items:center;justify-content:center;font-size:15px;flex-shrink:0;">${done ? '✅' : (i+1)}</div>
            <div style="flex:1;">
              <div style="font-size:15px;font-weight:500;margin-bottom:3px;">${title}</div>
              <div style="font-size:12px;color:var(--text3);">Lesson ${i+1} · +10 XP</div>
            </div>
            <div style="font-size:12px;color:var(--text3);">→</div>
          </div>
        `;
      }).join('')}

      <div style="background:var(--bg2);border:1px solid ${MODULE_QUIZZES[moduleId] ? 'var(--border)' : 'var(--border)'};border-radius:16px;padding:18px 20px;cursor:pointer;display:flex;align-items:center;gap:16px;margin-top:6px;${[...state.completedLessons].filter(l => l.startsWith(moduleId)).length < mod.lessons ? 'opacity:0.4;cursor:not-allowed;' : ''}" onclick="${[...state.completedLessons].filter(l => l.startsWith(moduleId)).length >= mod.lessons ? `openQuiz('${moduleId}')` : ''}">
        <div style="width:36px;height:36px;border-radius:10px;background:rgba(79,142,247,0.1);border:1px solid rgba(79,142,247,0.2);display:flex;align-items:center;justify-content:center;font-size:15px;flex-shrink:0;">📝</div>
        <div style="flex:1;">
          <div style="font-size:15px;font-weight:500;margin-bottom:3px;">Module Quiz</div>
          <div style="font-size:12px;color:var(--text3);">Test your knowledge · +20 XP on pass</div>
        </div>
        <div style="font-size:12px;color:var(--text3);">${[...state.completedLessons].filter(l => l.startsWith(moduleId)).length < mod.lessons ? '🔒' : '→'}</div>
      </div>
    </div>
  `;
}

function openLesson(lessonId, moduleId) {
  state.currentLessonId = lessonId;
  state.currentModuleId = moduleId;

  const content = LESSON_CONTENT[lessonId];
  const lv = LEVELS[state.confirmedLevel];
  const mod = lv.modules.find(m => m.id === moduleId);

  const [lvIdx, modIdx, lessonIdx] = lessonId.replace('m','').split('_').map(Number);

  let body, title, sub;
  if (content) {
    title = content.title;
    sub = content.sub;
    body = content.body;
  } else {
    title = `Lesson ${parseInt(lessonIdx) + 1}`;
    sub = `${mod.name} — Lesson ${parseInt(lessonIdx) + 1}`;
    body = `
      <div class="lesson-section">
        <div class="lesson-section-title">Overview</div>
        <p>This lesson covers key concepts in <strong>${mod.name}</strong>. Work through the material and complete the module quiz when you're ready.</p>
        <div class="lesson-highlight">
          <strong>Core concept:</strong> ${mod.desc}
        </div>
      </div>
      <div class="lesson-section">
        <div class="lesson-section-title">Key Points</div>
        <ul class="lesson-list">
          <li>Study the core concepts of ${mod.name}</li>
          <li>Understand how this applies to real AI usage</li>
          <li>Prepare for the module quiz to earn your XP</li>
        </ul>
      </div>
    `;
  }

  document.getElementById('lesson-title-bar').textContent = title;
  document.getElementById('lesson-xp-val').textContent = '+10 XP';

  const alreadyDone = state.completedLessons.has(lessonId);

  document.getElementById('lesson-body').innerHTML = `
    <div class="lesson-module-tag">
      ${lv.emoji} ${lv.name} · ${mod.name}
    </div>
    <div class="lesson-main-title">${title}</div>
    <div class="lesson-main-sub">${sub}</div>
    ${body}
    <button class="lesson-complete-btn" onclick="completeLesson('${lessonId}','${moduleId}')">
      ${alreadyDone ? '✓ Review Complete — Back to Module' : '✓ Complete Lesson — Earn 10 XP'}
    </button>
  `;

  goTo('lesson');
}

function completeLesson(lessonId, moduleId) {
  const wasNew = !state.completedLessons.has(lessonId);
  state.completedLessons.add(lessonId);

  if (wasNew) {
    addXP(10);
    showToast('🎉 Lesson complete! +10 XP');
  }

  // Check if all lessons done → unlock quiz
  const lv = LEVELS[state.confirmedLevel];
  const mod = lv.modules.find(m => m.id === moduleId);
  const doneLessons = [...state.completedLessons].filter(l => l.startsWith(moduleId)).length;

  backToLearn();
  setTimeout(() => openModule(moduleId), 100);

  if (doneLessons >= mod.lessons) {
    setTimeout(() => showToast('📝 All lessons done! Quiz is now unlocked.'), 1200);
  }
}

// ═══════════════════════════════════════════════════════════════════
// QUIZ SYSTEM
// ═══════════════════════════════════════════════════════════════════
function openQuiz(moduleId) {
  const lv = LEVELS[state.confirmedLevel];
  const mod = lv.modules.find(m => m.id === moduleId);
  const questions = MODULE_QUIZZES[moduleId] || generateGenericQuiz(mod);

  state.quizModuleId = moduleId;
  state.quizQuestions = questions;
  state.quizCurrentQ = 0;
  state.quizAnswered = null;
  state.quizCorrect = 0;

  document.getElementById('q-emoji').textContent = lv.emoji;
  document.getElementById('q-module-name').textContent = mod.name;

  renderQuizQuestion();
  goTo('quiz');
}

function generateGenericQuiz(mod) {
  return [
    { q: `What is the main focus of the "${mod.name}" module?`, opts: [mod.desc.split('.')[0], "Building AI systems from scratch", "Learning programming languages", "Managing databases"], a: 0 },
    { q: `Which statement best describes what you learned in "${mod.name}"?`, opts: ["Nothing relevant to AI", mod.desc, "How to code AI in Python", "Cloud computing basics"], a: 1 },
    { q: `After completing "${mod.name}", you should be able to:`, opts: ["Build a complete AI product", "Understand and apply the core concepts covered", "Train your own AI model from scratch", "Deploy AI to production servers"], a: 1 },
  ];
}

function renderQuizQuestion() {
  const q = state.quizQuestions[state.quizCurrentQ];
  const total = state.quizQuestions.length;

  document.getElementById('q-counter').textContent = `Question ${state.quizCurrentQ + 1} of ${total}`;
  document.getElementById('q-question').textContent = q.q;
  document.getElementById('qp-fill').style.width = ((state.quizCurrentQ / total) * 100) + '%';

  const opts = document.getElementById('q-options');
  opts.innerHTML = '';
  q.opts.forEach((o, i) => {
    const btn = document.createElement('button');
    btn.className = 'option-btn';
    btn.innerHTML = `<span class="option-letter">${['A','B','C','D'][i]}</span> ${o}`;
    btn.onclick = () => selectQuizAnswer(i, q.a);
    opts.appendChild(btn);
  });

  state.quizAnswered = null;
  document.getElementById('q-next-btn').classList.remove('show');
}

function selectQuizAnswer(selected, correct) {
  if (state.quizAnswered !== null) return;
  state.quizAnswered = selected;

  const btns = document.querySelectorAll('#q-options .option-btn');
  btns.forEach((btn, i) => {
    if (i === correct) btn.classList.add('correct');
    else if (i === selected && selected !== correct) btn.classList.add('wrong');
    btn.onclick = null;
  });

  if (selected === correct) {
    state.quizCorrect++;
    showToast('✓ Correct!');
  } else {
    showToast('✗ Not quite.');
  }

  document.getElementById('q-next-btn').classList.add('show');
}

function quizNext() {
  state.quizCurrentQ++;
  if (state.quizCurrentQ < state.quizQuestions.length) {
    renderQuizQuestion();
    return;
  }

  // Quiz finished
  const passed = state.quizCorrect >= Math.ceil(state.quizQuestions.length * 0.6);
  finishQuiz(passed);
}

function finishQuiz(passed) {
  const lv = LEVELS[state.confirmedLevel];
  const mod = lv.modules.find(m => m.id === state.quizModuleId);

  if (passed) {
    addXP(20);
    state.completedModules.add(state.quizModuleId);
    showToast('🏆 Module complete! +20 XP');

    // Check if all modules done
    const allDone = lv.modules.every(m => state.completedModules.has(m.id));
    if (allDone) {
      setTimeout(() => awardCertificate(state.confirmedLevel), 800);
      return;
    }
  }

  document.getElementById('screen-result').classList.remove('failed');
  if (!passed) document.getElementById('screen-result').classList.add('failed');
  document.getElementById('r-icon').textContent = passed ? '✅' : '📖';
  document.getElementById('r-title').textContent = passed ? 'Module Complete!' : 'Keep Studying!';
  document.getElementById('r-sub').textContent = passed
    ? `You passed the "${mod.name}" quiz. Great work! The next module is now unlocked.`
    : `You got ${state.quizCorrect}/${state.quizQuestions.length}. Review the lessons and try again.`;
  document.getElementById('r-score').innerHTML = `${state.quizCorrect}/${state.quizQuestions.length} correct · ${passed ? '+20 XP earned' : 'Try again for XP'}`;
  document.getElementById('r-actions').innerHTML = `
    <button class="btn-primary" onclick="backToLearn();showDashboard();">${passed ? 'Continue Learning →' : 'Review Lessons'}</button>
    ${!passed ? `<button class="btn-secondary" onclick="openQuiz('${state.quizModuleId}')">Retry Quiz</button>` : ''}
  `;
  goTo('result');
}

// ═══════════════════════════════════════════════════════════════════
// CERTIFICATE
// ═══════════════════════════════════════════════════════════════════
function awardCertificate(levelId) {
  const lv = LEVELS[levelId];
  const now = new Date();
  const dateStr = now.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
  const certId = 'NP-' + Math.random().toString(36).substr(2, 6).toUpperCase() + '-L' + levelId;

  state.earnedCerts.push({ levelId, certType: lv.certType, date: dateStr, id: certId });

  document.getElementById('cert-name').textContent = state.userName;
  document.getElementById('cert-sub').textContent = lv.certDesc;
  document.getElementById('cert-level').textContent = lv.emoji + ' ' + lv.name;
  document.getElementById('cert-type').textContent = lv.certType;
  document.getElementById('cert-date').textContent = dateStr;
  document.getElementById('cert-id').textContent = 'ID: ' + certId;

  goTo('cert');
}

function viewCert(levelId) {
  const cert = state.earnedCerts.find(c => c.levelId === levelId);
  if (!cert) return;
  const lv = LEVELS[levelId];
  document.getElementById('cert-name').textContent = state.userName;
  document.getElementById('cert-sub').textContent = lv.certDesc;
  document.getElementById('cert-level').textContent = lv.emoji + ' ' + lv.name;
  document.getElementById('cert-type').textContent = cert.certType;
  document.getElementById('cert-date').textContent = cert.date;
  document.getElementById('cert-id').textContent = 'ID: ' + cert.id;
  goTo('cert');
}

// ═══════════════════════════════════════════════════════════════════
// XP & TOAST
// ═══════════════════════════════════════════════════════════════════
function addXP(amount) {
  state.xp += amount;
  updateSidebar();
}

let toastTimer;
function showToast(msg) {
  const t = document.getElementById('toast');
  t.innerHTML = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2500);
}

// ═══════════════════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════════════════
buildLevelGrid();
document.getElementById('cert-date').textContent = new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
</script>
</body>
</html>
