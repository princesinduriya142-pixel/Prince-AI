<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>PrinceAI</title>
<style>
  :root {
    --gold: #ffc531;
    --gold-bright: #ffe07d;
    --gold-deep: #d99512;
    --bg: #0b0f1a;
    --bg-radial: #162038;
    --bg-edge: #060911;
    --surface: rgba(25, 34, 58, 0.68);
    --surface-solid: #121829;
    --surface-elev: #19223a;
    --border: rgba(255, 255, 255, 0.11);
    --text: #f5f7fc;
    --text-sec: #9aa6c1;
    --text-muted: #6b7794;
    --error: #ff5c72;
    --success: #34d399;
    --blue: #4f8cff;
    --user-grad: linear-gradient(135deg, rgba(255,197,49,0.26), rgba(217,149,18,0.16));
    --user-border: rgba(255,197,49,0.46);
    --shadow: 0 8px 28px rgba(0,0,0,0.35);
    --code-bg: #090d16;
  }

  html[data-theme="light"] {
    --bg: #f6f4ee;
    --bg-radial: #fff7e2;
    --bg-edge: #ebe4d4;
    --surface: rgba(255, 255, 255, 0.86);
    --surface-solid: #ffffff;
    --surface-elev: #ede8dc;
    --border: #dfd6c2;
    --text: #121829;
    --text-sec: #535d75;
    --text-muted: #818aa1;
    --user-grad: linear-gradient(135deg, rgba(255,197,49,0.36), rgba(255,216,107,0.26));
    --user-border: rgba(217,149,18,0.55);
    --shadow: 0 8px 22px rgba(18,24,41,0.08);
    --code-bg: #182034;
  }

  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
  }

  .app-shell {
    position: relative;
    width: 100%;
    height: 100vh;
    height: 100dvh;
    min-height: 580px;
    background: radial-gradient(circle at 50% 10%, var(--bg-radial), var(--bg) 55%, var(--bg-edge) 100%);
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  #particles { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; }

  .gold-title {
    font-weight: 900; letter-spacing: -0.5px;
    background: linear-gradient(110deg, #d99512 0%, #ffc531 28%, #fff4c7 48%, #ffc531 68%, #d99512 100%);
    background-size: 240% auto;
    -webkit-background-clip: text; background-clip: text; color: transparent;
    animation: shimmer 3.4s linear infinite;
  }
  @keyframes shimmer { 0% { background-position: 0% center; } 100% { background-position: 240% center; } }

  .orb-wrap { position: relative; display: flex; align-items: center; justify-content: center; animation: floatY 3.6s ease-in-out infinite; }
  .orb-wrap.sm { width: 112px; height: 112px; }
  .orb-wrap.lg { width: 138px; height: 138px; }
  @keyframes floatY { 0%, 100% { transform: translateY(-5px); } 50% { transform: translateY(7px); } }
  .orb-halo { position: absolute; inset: -6%; border-radius: 50%; background: radial-gradient(circle, rgba(255,197,49,0.34), rgba(217,149,18,0.12) 55%, transparent 72%); animation: breathe 2.8s ease-in-out infinite; }
  @keyframes breathe { 0%, 100% { transform: scale(0.94); opacity: 0.85; } 50% { transform: scale(1.1); opacity: 1; } }
  .orb-ring { position: absolute; border-radius: 50%; border: 1.5px solid rgba(255,224,125,0.55); }
  .orb-ring.r1 { width: 92%; height: 40%; animation: spin1 8s linear infinite; }
  .orb-ring.r1::after { content: ""; position: absolute; right: -4px; top: 50%; width: 7px; height: 7px; margin-top: -3.5px; border-radius: 50%; background: var(--gold-bright); box-shadow: 0 0 10px 2px var(--gold); }
  .orb-ring.r2 { width: 82%; height: 48%; border-color: rgba(79,140,255,0.45); animation: spin2 10s linear infinite; }
  @keyframes spin1 { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
  @keyframes spin2 { from { transform: rotate(60deg); } to { transform: rotate(-300deg); } }
  .orb-core {
    position: relative; width: 54%; height: 54%; border-radius: 50%;
    background: radial-gradient(circle at 32% 30%, #fff4c4 0%, #ffe07d 28%, #ffc531 66%, #d99512 100%);
    box-shadow: 0 0 28px rgba(255,197,49,0.55), inset 0 -6px 14px rgba(130,80,0,0.35);
    display: flex; align-items: center; justify-content: center; color: #0b0f1a;
  }

  #splash {
    position: absolute; inset: 0; z-index: 40;
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 16px;
    background: radial-gradient(circle at 50% 35%, var(--bg-radial), var(--bg) 60%, var(--bg-edge));
    transition: opacity 0.45s ease, transform 0.45s ease;
  }
  #splash.hide { opacity: 0; transform: scale(1.03); pointer-events: none; }
  #splash .splash-title { font-size: 38px; margin-top: 6px; }
  #splash .splash-sub { font-size: 13.5px; color: var(--text-sec); letter-spacing: 0.3px; }
  .splash-btn {
    margin-top: 16px; padding: 11px 26px; border-radius: 999px; border: none;
    background: linear-gradient(135deg, var(--gold-bright), var(--gold));
    color: #0b0f1a; font-weight: 800; font-size: 14px; cursor: pointer;
    box-shadow: 0 6px 20px rgba(255,197,49,0.35);
  }

  .topbar {
    position: relative; z-index: 10; height: 58px; padding: 0 10px;
    display: flex; align-items: center; justify-content: space-between;
    border-bottom: 1px solid var(--border);
    backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
    background: rgba(11, 15, 26, 0.38);
  }
  html[data-theme="light"] .topbar { background: rgba(255,255,255,0.55); }
  .topbar-center { display: flex; flex-direction: column; align-items: center; line-height: 1.1; }
  .topbar-center .gold-title { font-size: 20px; }
  .model-pill { font-size: 10.5px; font-weight: 700; color: var(--text-sec); letter-spacing: 0.4px; margin-top: 2px; display: inline-flex; align-items: center; gap: 5px; }
  .mode-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--gold); box-shadow: 0 0 6px var(--gold); }
  .mode-dot.live { background: var(--success); box-shadow: 0 0 6px var(--success); }

  .icon-btn { width: 38px; height: 38px; border-radius: 12px; border: none; background: transparent; color: var(--text); display: inline-flex; align-items: center; justify-content: center; cursor: pointer; }
  .icon-btn:hover { background: rgba(255,197,49,0.12); }
  .top-actions { display: flex; align-items: center; gap: 2px; }

  .chat-area { position: relative; z-index: 5; flex: 1; overflow-y: auto; padding: 14px 12px 16px; scroll-behavior: smooth; }
  .empty-state { min-height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 10px 10px 20px; }
  .empty-state h2 { margin: 18px 0 8px; font-size: 22px; font-weight: 800; letter-spacing: -0.3px; }
  .empty-state p { margin: 0 0 20px; font-size: 13.5px; color: var(--text-sec); max-width: 320px; line-height: 1.5; }
  .chips { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; max-width: 420px; }
  .chip { padding: 9px 13px; border-radius: 14px; border: 1px solid rgba(255,197,49,0.28); background: var(--surface); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); color: var(--text); font-size: 12.5px; font-weight: 600; cursor: pointer; }
  .chip:hover { border-color: var(--gold); }

  .msg-row { display: flex; flex-direction: column; margin-bottom: 12px; animation: msgIn 0.3s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
  @keyframes msgIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  .msg-row.user { align-items: flex-end; }
  .msg-row.ai { align-items: flex-start; }
  .msg-inner { display: flex; align-items: flex-start; gap: 8px; max-width: 90%; }
  .ai-avatar { width: 30px; height: 30px; flex-shrink: 0; border-radius: 50%; background: linear-gradient(135deg, var(--gold-bright), var(--gold), var(--gold-deep)); color: #0b0f1a; display: flex; align-items: center; justify-content: center; box-shadow: 0 0 12px rgba(255,197,49,0.35); margin-top: 2px; }
  .bubble { padding: 11px 14px; font-size: 14.5px; line-height: 1.5; word-wrap: break-word; box-shadow: var(--shadow); }
  .bubble.user { background: var(--user-grad); border: 1px solid var(--user-border); border-radius: 18px 5px 18px 18px; }
  .bubble.ai { background: var(--surface); border: 1px solid rgba(255,197,49,0.18); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px); border-radius: 5px 18px 18px 18px; min-width: 58px; }
  .bubble.error { border-color: rgba(255,92,114,0.55); background: rgba(255,92,114,0.14); }
  .bubble p { margin: 0 0 8px; }
  .bubble p:last-child { margin-bottom: 0; }
  .bubble ul { margin: 6px 0 8px; padding-left: 18px; }
  .bubble li { margin-bottom: 4px; }
  .bubble h3 { margin: 6px 0 6px; font-size: 15px; color: var(--gold); }
  .bubble strong { color: var(--gold-bright); }
  html[data-theme="light"] .bubble strong { color: var(--gold-deep); }
  .inline-code { background: rgba(255,197,49,0.14); color: var(--gold-bright); padding: 1px 5px; border-radius: 5px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12.5px; }
  html[data-theme="light"] .inline-code { color: #9c6600; }
  .code-card { margin: 8px 0; background: var(--code-bg); border: 1px solid rgba(255,197,49,0.25); border-radius: 12px; overflow: hidden; }
  .code-head { display: flex; justify-content: space-between; align-items: center; padding: 6px 10px; background: rgba(255,255,255,0.05); font-size: 10.5px; font-weight: 700; letter-spacing: 0.9px; color: var(--gold); }
  .copy-code-btn { border: none; background: transparent; color: #9aa6c1; font-size: 11px; font-weight: 600; cursor: pointer; }
  .code-card pre { margin: 0; padding: 10px 12px; overflow-x: auto; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12px; line-height: 1.5; color: #e6edf7; }

  .typing-dots { display: inline-flex; gap: 5px; padding: 5px 2px; }
  .typing-dots span { width: 7px; height: 7px; border-radius: 50%; background: var(--gold); animation: dotWave 1.1s infinite ease-in-out; }
  .typing-dots span:nth-child(2) { animation-delay: 0.16s; }
  .typing-dots span:nth-child(3) { animation-delay: 0.32s; }
  @keyframes dotWave { 0%, 100% { transform: translateY(0) scale(0.75); opacity: 0.4; } 50% { transform: translateY(-4px) scale(1.08); opacity: 1; } }
  .cursor-block { display: inline-block; width: 8px; height: 14px; margin-left: 3px; vertical-align: middle; border-radius: 2px; background: var(--gold); box-shadow: 0 0 8px rgba(255,197,49,0.65); animation: blink 0.7s infinite alternate; }
  @keyframes blink { from { opacity: 0.25; } to { opacity: 1; } }

  .msg-actions { margin: 5px 0 0 38px; display: flex; flex-wrap: wrap; gap: 4px; }
  .act-btn { border: none; background: transparent; color: var(--text-sec); font-size: 11.5px; font-weight: 600; padding: 4px 7px; border-radius: 8px; cursor: pointer; }
  .act-btn:hover, .act-btn.active { background: rgba(255,197,49,0.12); color: var(--gold); }

  .input-wrap { position: relative; z-index: 10; padding: 6px 10px 10px; }
  .input-bar { display: flex; align-items: flex-end; gap: 6px; padding: 6px 7px 6px 14px; border-radius: 26px; background: var(--surface); border: 1px solid var(--border); backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px); box-shadow: 0 6px 24px rgba(0,0,0,0.28); }
  .input-bar.has-text { border-color: rgba(255,197,49,0.45); }
  .input-bar.listening { border-color: rgba(255,92,114,0.75); box-shadow: 0 0 18px rgba(255,92,114,0.28); }
  #promptInput { flex: 1; border: none; outline: none; background: transparent; color: var(--text); font-size: 14.5px; line-height: 1.4; max-height: 110px; resize: none; padding: 8px 2px; font-family: inherit; }
  #promptInput::placeholder { color: var(--text-muted); }
  .mic-btn, .send-btn { width: 38px; height: 38px; flex-shrink: 0; border-radius: 50%; border: none; display: inline-flex; align-items: center; justify-content: center; cursor: pointer; }
  .mic-btn { background: transparent; color: var(--text-sec); }
  .mic-btn.listening { color: var(--error); background: rgba(255,92,114,0.2); animation: micPulse 0.9s infinite alternate; }
  @keyframes micPulse { from { transform: scale(1); } to { transform: scale(1.13); } }
  .send-btn { background: rgba(120,130,155,0.25); color: var(--text-muted); }
  .send-btn.ready { background: linear-gradient(135deg, var(--gold-bright), var(--gold)); color: #0b0f1a; animation: sendPulse 1.4s infinite ease-in-out; }
  .send-btn.stop { background: linear-gradient(135deg, var(--gold-bright), var(--gold)); color: #0b0f1a; }
  @keyframes sendPulse { 0%, 100% { box-shadow: 0 0 10px rgba(255,197,49,0.3); transform: scale(1); } 50% { box-shadow: 0 0 20px rgba(255,197,49,0.65); transform: scale(1.05); } }

  .backdrop { position: absolute; inset: 0; z-index: 25; background: rgba(0,0,0,0.52); opacity: 0; pointer-events: none; transition: opacity 0.25s; }
  .backdrop.open { opacity: 1; pointer-events: auto; }
  .drawer { position: absolute; top: 0; bottom: 0; left: 0; width: 276px; max-width: 84%; z-index: 30; background: var(--surface-solid); border-right: 1px solid var(--border); display: flex; flex-direction: column; transform: translateX(-100%); transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1); }
  .drawer.open { transform: translateX(0); }
  .drawer-head { padding: 16px; display: flex; align-items: center; gap: 10px; border-bottom: 1px solid var(--border); }
  .drawer-logo { width: 34px; height: 34px; border-radius: 50%; background: linear-gradient(135deg, var(--gold-bright), var(--gold), var(--gold-deep)); color: #0b0f1a; display: flex; align-items: center; justify-content: center; }
  .new-chat-btn { margin: 12px 14px; padding: 11px; border-radius: 14px; border: none; background: linear-gradient(135deg, var(--gold-bright), var(--gold)); color: #0b0f1a; font-weight: 800; font-size: 13.5px; cursor: pointer; }
  .section-lbl { padding: 4px 16px 6px; font-size: 10.5px; font-weight: 800; letter-spacing: 1.1px; color: var(--text-muted); }
  .session-list { flex: 1; overflow-y: auto; padding: 0 10px; }
  .session-item { display: flex; align-items: center; gap: 8px; padding: 10px; margin-bottom: 4px; border-radius: 12px; cursor: pointer; border: 1px solid transparent; }
  .session-item.active { background: rgba(255,197,49,0.13); border-color: rgba(255,197,49,0.38); }
  .session-title { flex: 1; font-size: 13.5px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .session-del { border: none; background: transparent; color: var(--text-muted); cursor: pointer; padding: 4px; }
  .drawer-foot { padding: 12px; border-top: 1px solid var(--border); }
  .drawer-settings-btn { width: 100%; padding: 11px 12px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface-elev); color: var(--text); font-weight: 700; font-size: 13.5px; display: flex; align-items: center; justify-content: space-between; cursor: pointer; }

  .modal { position: absolute; inset: 0; z-index: 35; display: flex; align-items: center; justify-content: center; padding: 16px; background: rgba(0,0,0,0.58); backdrop-filter: blur(6px); opacity: 0; pointer-events: none; transition: opacity 0.22s; }
  .modal.open { opacity: 1; pointer-events: auto; }
  .modal-card { width: 100%; max-width: 400px; max-height: 90%; overflow-y: auto; background: var(--surface-solid); border: 1px solid rgba(255,197,49,0.28); border-radius: 22px; padding: 18px; box-shadow: 0 18px 48px rgba(0,0,0,0.5); }
  .modal-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
  .modal-head h3 { margin: 0; font-size: 18px; font-weight: 800; }
  .setting-group { margin-bottom: 14px; }
  .setting-label { font-size: 10.5px; font-weight: 800; letter-spacing: 1px; color: var(--gold); margin-bottom: 8px; }
  .model-opt { padding: 11px 12px; border-radius: 14px; border: 1px solid var(--border); background: var(--surface-elev); margin-bottom: 8px; cursor: pointer; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  .model-opt.selected { border-color: var(--gold); background: rgba(255,197,49,0.14); }
  .model-opt strong { display: block; font-size: 13.5px; }
  .model-opt small { color: var(--text-sec); font-size: 11.5px; }
  .badge { font-size: 9.5px; font-weight: 800; padding: 2px 7px; border-radius: 999px; background: rgba(255,197,49,0.22); color: var(--gold); }
  .toggle-row { display: flex; align-items: center; justify-content: space-between; padding: 10px 12px; border-radius: 14px; border: 1px solid var(--border); background: var(--surface-elev); margin-bottom: 8px; font-size: 13.5px; font-weight: 600; }
  .switch { position: relative; width: 42px; height: 24px; border-radius: 999px; border: none; background: rgba(120,130,155,0.4); cursor: pointer; }
  .switch.on { background: var(--gold); }
  .switch::after { content: ""; position: absolute; top: 3px; left: 3px; width: 18px; height: 18px; border-radius: 50%; background: #fff; transition: transform 0.2s; }
  .switch.on::after { transform: translateX(18px); background: #0b0f1a; }
  .api-input { width: 100%; padding: 10px 12px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface-elev); color: var(--text); font-size: 13px; font-family: ui-monospace, monospace; outline: none; }
  .api-input:focus { border-color: var(--gold); }
  .btn-row { display: flex; gap: 8px; margin-top: 8px; }
  .btn-gold, .btn-danger, .btn-ghost { flex: 1; padding: 10px 12px; border-radius: 12px; border: none; font-weight: 700; font-size: 12.5px; cursor: pointer; }
  .btn-gold { background: var(--gold); color: #0b0f1a; }
  .btn-danger { background: rgba(255,92,114,0.18); color: var(--error); border: 1px solid rgba(255,92,114,0.4); }
  .btn-ghost { background: var(--surface-elev); color: var(--text); border: 1px solid var(--border); }

  .toast { position: absolute; bottom: 76px; left: 50%; transform: translateX(-50%) translateY(16px); z-index: 50; background: var(--surface-elev); color: var(--text); border: 1px solid rgba(255,197,49,0.38); padding: 9px 16px; border-radius: 999px; font-size: 12.5px; font-weight: 600; opacity: 0; pointer-events: none; transition: opacity 0.22s, transform 0.22s; white-space: nowrap; }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
</style>
</head>
<body>
<div class="app-shell">
  <canvas id="particles"></canvas>

  <div id="splash">
    <div class="orb-wrap lg">
      <div class="orb-halo"></div><div class="orb-ring r1"></div><div class="orb-ring r2"></div>
      <div class="orb-core"><svg width="30" height="30" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.1 6.4L20.5 10l-6.4 2.1L12 18.5l-2.1-6.4L3.5 10l6.4-1.6L12 2zm7 12l1 2.8L22.8 18 20 19l-1 2.8L18 19l-2.8-1 2.8-1.2L19 14z"/></svg></div>
    </div>
    <div class="gold-title splash-title">PrinceAI</div>
    <div class="splash-sub">Your Personal Gemini AI Assistant</div>
    <button class="splash-btn" id="enterBtn">Start Chatting</button>
  </div>

  <header class="topbar">
    <button class="icon-btn" id="menuBtn" aria-label="Chats">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><line x1="4" y1="7" x2="20" y2="7"/><line x1="4" y1="12" x2="16" y2="12"/><line x1="4" y1="17" x2="20" y2="17"/></svg>
    </button>
    <div class="topbar-center">
      <span class="gold-title">PrinceAI</span>
      <span class="model-pill"><span class="mode-dot" id="modeDot"></span><span id="modelLabel">Gemini 1.5 Flash · Demo</span></span>
    </div>
    <div class="top-actions">
      <button class="icon-btn" id="quickNewBtn" aria-label="New chat"><svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg></button>
      <button class="icon-btn" id="settingsBtn" aria-label="Settings"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.6.85 1 1.51 1H21a2 2 0 1 1 0 4h-.09c-.66 0-1.25.4-1.51 1z"/></svg></button>
    </div>
  </header>

  <main class="chat-area" id="chatArea"></main>

  <footer class="input-wrap">
    <div class="input-bar" id="inputBar">
      <textarea id="promptInput" rows="1" placeholder="Ask PrinceAI anything..."></textarea>
      <button class="mic-btn" id="micBtn" aria-label="Voice input"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg></button>
      <button class="send-btn" id="sendBtn" aria-label="Send"><svg id="sendIcon" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="19" x2="12" y2="5"/><polyline points="5 12 12 5 19 12"/></svg></button>
    </div>
  </footer>

  <div class="backdrop" id="drawerBackdrop"></div>
  <aside class="drawer" id="drawer">
    <div class="drawer-head">
      <div class="drawer-logo"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.1 6.4L20.5 10l-6.4 2.1L12 18.5l-2.1-6.4L3.5 10l6.4-1.6L12 2z"/></svg></div>
      <span class="gold-title" style="font-size:21px;">PrinceAI</span>
    </div>
    <button class="new-chat-btn" id="drawerNewBtn">+ New Chat</button>
    <div class="section-lbl">CONVERSATIONS</div>
    <div class="session-list" id="sessionList"></div>
    <div class="drawer-foot"><button class="drawer-settings-btn" id="drawerSettingsBtn"><span>Settings & Model</span><span>›</span></button></div>
  </aside>

  <div class="modal" id="settingsModal">
    <div class="modal-card">
      <div class="modal-head"><h3>Settings</h3><button class="icon-btn" id="closeSettingsBtn">✕</button></div>
      <div class="setting-group">
        <div class="setting-label">GEMINI MODEL</div>
        <div class="model-opt" data-model="gemini-1.5-flash"><div><strong>Gemini 1.5 Flash</strong><small>Fast responses for everyday chat</small></div><span class="badge">FAST</span></div>
        <div class="model-opt" data-model="gemini-1.5-pro"><div><strong>Gemini 1.5 Pro</strong><small>Deeper reasoning for coding & tasks</small></div><span class="badge">PRO</span></div>
      </div>
      <div class="setting-group">
        <div class="setting-label">APPEARANCE & VOICE</div>
        <div class="toggle-row"><span>Dark Navy Theme (#0B0F1A)</span><button class="switch on" id="themeSwitch" aria-label="Toggle theme"></button></div>
        <div class="toggle-row"><span>Auto-read AI Replies</span><button class="switch" id="ttsSwitch" aria-label="Toggle TTS"></button></div>
      </div>
      <div class="setting-group">
        <div class="setting-label">GEMINI API KEY (OPTIONAL)</div>
        <input class="api-input" id="apiKeyInput" type="password" placeholder="Paste AIza... for live replies (else Demo mode)" />
        <div class="btn-row"><button class="btn-gold" id="saveKeyBtn">Save Key</button><button class="btn-danger" id="clearKeyBtn">Remove</button></div>
      </div>
      <div class="setting-group" style="margin-bottom:0;"><div class="setting-label">DATA</div><button class="btn-danger" id="clearHistoryBtn" style="width:100%;">Clear All Chat History</button></div>
    </div>
  </div>

  <div class="modal" id="confirmModal">
    <div class="modal-card" style="max-width:320px; text-align:center;">
      <h3 id="confirmTitle" style="margin:0 0 8px; font-size:17px;">Confirm</h3>
      <p id="confirmText" style="margin:0 0 16px; font-size:13px; color:var(--text-sec);"></p>
      <div class="btn-row"><button class="btn-ghost" id="confirmCancel">Cancel</button><button class="btn-danger" id="confirmOk">Delete</button></div>
    </div>
  </div>

  <div class="toast" id="toast"></div>
</div>

<script>
(() => {
  const STORAGE_KEY = "prince_ai_web_v1";
  let state = { sessions: [], activeId: null, model: "gemini-1.5-flash", dark: true, autoSpeak: false, apiKey: "" };
  let isStreaming = false, streamTimer = null, abortCtrl = null, isListening = false, speakingMsgId = null, recognition = null, confirmCallback = null;

  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null");
    if (saved && Array.isArray(saved.sessions)) state = { ...state, ...saved };
  } catch {}
  if (!state.sessions.length) createSessionObj();

  const $ = id => document.getElementById(id);
  const chatArea = $("chatArea"), promptInput = $("promptInput"), inputBar = $("inputBar"), sendBtn = $("sendBtn"), sendIcon = $("sendIcon"), micBtn = $("micBtn"), toastEl = $("toast");

  function saveState() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {} }
  function showToast(msg) { toastEl.textContent = msg; toastEl.classList.add("show"); clearTimeout(showToast._t); showToast._t = setTimeout(() => toastEl.classList.remove("show"), 2000); }
  function openConfirm(title, text, onOk) { $("confirmTitle").textContent = title; $("confirmText").textContent = text; confirmCallback = onOk; $("confirmModal").classList.add("open"); }
  $("confirmCancel").onclick = () => $("confirmModal").classList.remove("open");
  $("confirmOk").onclick = () => { $("confirmModal").classList.remove("open"); if (confirmCallback) confirmCallback(); };

  function uid(p) { return p + "_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6); }
  function createSessionObj() { const s = { id: uid("s"), title: "New Chat", messages: [], updatedAt: Date.now() }; state.sessions.unshift(s); state.activeId = s.id; return s; }
  function getActive() { return state.sessions.find(s => s.id === state.activeId) || state.sessions[0]; }

  function applyThemeAndHeader() {
    document.documentElement.setAttribute("data-theme", state.dark ? "dark" : "light");
    $("themeSwitch").classList.toggle("on", state.dark);
    $("ttsSwitch").classList.toggle("on", state.autoSpeak);
    const label = state.model === "gemini-1.5-pro" ? "Gemini 1.5 Pro" : "Gemini 1.5 Flash";
    const hasKey = state.apiKey && state.apiKey.trim().length > 10;
    $("modelLabel").textContent = label + (hasKey ? " · Live" : " · Demo");
    $("modeDot").classList.toggle("live", hasKey);
    document.querySelectorAll(".model-opt").forEach(el => el.classList.toggle("selected", el.dataset.model === state.model));
    $("apiKeyInput").value = state.apiKey || "";
  }

  const canvas = $("particles"), ctx = canvas.getContext("2d");
  const pts = Array.from({ length: 34 }, (_, i) => ({ x: Math.random(), y: Math.random(), r: 0.9 + Math.random() * 2, spd: 0.00018 + Math.random() * 0.00042, ph: Math.random() * Math.PI * 2, gold: i % 3 !== 0 }));
  function resizeCanvas() { const dpr = Math.min(window.devicePixelRatio || 1, 2); canvas.width = canvas.offsetWidth * dpr; canvas.height = canvas.offsetHeight * dpr; ctx.setTransform(dpr, 0, 0, dpr, 0, 0); }
  resizeCanvas(); window.addEventListener("resize", resizeCanvas);
  let t = 0;
  (function drawParticles() {
    const w = canvas.offsetWidth, h = canvas.offsetHeight; ctx.clearRect(0, 0, w, h); t += 0.014;
    for (const p of pts) {
      p.y -= p.spd; if (p.y < -0.02) p.y = 1.02;
      const x = p.x * w + Math.sin(t + p.ph) * 12, y = p.y * h;
      const alpha = (state.dark ? (p.gold ? 0.45 : 0.28) : 0.2) * (0.35 + 0.65 * (0.5 + 0.5 * Math.sin(t * 2 + p.ph)));
      ctx.beginPath(); ctx.arc(x, y, p.r, 0, Math.PI * 2);
      ctx.fillStyle = p.gold ? `rgba(255,197,49,${alpha})` : `rgba(79,140,255,${alpha})`; ctx.fill();
    }
    requestAnimationFrame(drawParticles);
  })();

  function escHtml(s) { return s.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;"); }
  function renderMarkdown(raw) {
    const blocks = [];
    let text = raw.replace(/```(\w*)\n([\s\S]*?)```/g, (_, lang, code) => {
      const i = blocks.length; blocks.push({ lang: (lang || "code").toUpperCase(), code: code.replace(/\n$/, "") }); return `\u0000BLOCK${i}\u0000`;
    });
    text = escHtml(text)
      .replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>")
      .replace(/`([^`]+)`/g, '<span class="inline-code">$1</span>')
      .replace(/^### (.+)$/gm, "<h3>$1</h3>")
      .replace(/(?:^- .+(?:\n|$))+/gm, m => "<ul>" + m.trim().split("\n").map(l => `<li>${l.replace(/^- /, "")}</li>`).join("") + "</ul>");
    text = text.split(/\n{2,}/).map(p => (p.startsWith("<h3") || p.startsWith("<ul") || p.startsWith("\u0000BLOCK")) ? p : `<p>${p.replace(/\n/g, "<br/>")}</p>`).join("");
    return text.replace(/\u0000BLOCK(\d+)\u0000/g, (_, i) => {
      const b = blocks[Number(i)];
      return `<div class="code-card"><div class="code-head"><span>${b.lang}</span><button class="copy-code-btn" data-code="${encodeURIComponent(b.code)}">Copy</button></div><pre><code>${escHtml(b.code)}</code></pre></div>`;
    });
  }

  function renderSessions() {
    const list = $("sessionList"); list.innerHTML = "";
    [...state.sessions].sort((a, b) => b.updatedAt - a.updatedAt).forEach(s => {
      const row = document.createElement("div");
      row.className = "session-item" + (s.id === state.activeId ? " active" : "");
      row.innerHTML = `<span style="color:var(--gold);font-size:14px;">✦</span><span class="session-title">${escHtml(s.title)}</span><button class="session-del" title="Delete">✕</button>`;
      row.onclick = e => { if (e.target.closest(".session-del")) return; stopStreaming(); state.activeId = s.id; saveState(); closeDrawer(); render(); };
      row.querySelector(".session-del").onclick = () => openConfirm("Delete conversation?", `"${s.title}" will be removed.`, () => {
        stopStreaming(); state.sessions = state.sessions.filter(x => x.id !== s.id);
        if (!state.sessions.length) createSessionObj(); else if (state.activeId === s.id) state.activeId = state.sessions[0].id;
        saveState(); render();
      });
      list.appendChild(row);
    });
  }

  function renderMessages() {
    const session = getActive();
    if (!session.messages.length) {
      chatArea.innerHTML = `
        <div class="empty-state">
          <div class="orb-wrap sm"><div class="orb-halo"></div><div class="orb-ring r1"></div><div class="orb-ring r2"></div>
            <div class="orb-core"><svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.1 6.4L20.5 10l-6.4 2.1L12 18.5l-2.1-6.4L3.5 10l6.4-1.6L12 2z"/></svg></div>
          </div>
          <h2>How can I help you today?</h2>
          <p>Chat in Hindi or English, write code, translate, or add a Gemini API key in Settings.</p>
          <div class="chips">
            <button class="chip" data-prompt="Write a Flutter animated gold button widget">Write code</button>
            <button class="chip" data-prompt="Give me 5 creative AI app ideas for students">Brainstorm ideas</button>
            <button class="chip" data-prompt="Translate 'Good morning, how can I help?' into Hindi and Spanish">Translate text</button>
            <button class="chip" data-prompt="How does Gemini API streaming work? Summarize in 4 points">Summarize</button>
          </div>
        </div>`;
      chatArea.querySelectorAll(".chip").forEach(c => c.onclick = () => sendMessage(c.dataset.prompt));
      return;
    }
    chatArea.innerHTML = "";
    session.messages.forEach(m => {
      const row = document.createElement("div"); row.className = "msg-row " + (m.isUser ? "user" : "ai"); row.dataset.id = m.id;
      if (m.isUser) row.innerHTML = `<div class="msg-inner"><div class="bubble user">${escHtml(m.text).replace(/\n/g, "<br/>")}</div></div>`;
      else {
        const inner = m.streaming && !m.text ? `<div class="typing-dots"><span></span><span></span><span></span></div>` : renderMarkdown(m.text) + (m.streaming ? `<span class="cursor-block"></span>` : "");
        row.innerHTML = `
          <div class="msg-inner">
            <div class="ai-avatar"><svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.1 6.4L20.5 10l-6.4 2.1L12 18.5l-2.1-6.4L3.5 10l6.4-1.6L12 2z"/></svg></div>
            <div class="bubble ai${m.isError ? " error" : ""}">${inner}</div>
          </div>
          ${(!m.streaming && m.text) ? `<div class="msg-actions">
            <button class="act-btn" data-act="copy">Copy</button>
            <button class="act-btn" data-act="share">Share</button>
            <button class="act-btn" data-act="regen">Regenerate</button>
            <button class="act-btn${speakingMsgId === m.id ? " active" : ""}" data-act="speak">${speakingMsgId === m.id ? "Stop" : "Speak"}</button>
          </div>` : ""}`;
        row.querySelectorAll(".act-btn").forEach(btn => btn.onclick = () => handleAction(btn.dataset.act, m));
        row.querySelectorAll(".copy-code-btn").forEach(btn => btn.onclick = () => copyText(decodeURIComponent(btn.dataset.code), "Code copied!"));
      }
      chatArea.appendChild(row);
    });
    chatArea.scrollTop = chatArea.scrollHeight;
  }

  function updateInputUI() {
    const hasText = promptInput.value.trim().length > 0;
    inputBar.classList.toggle("has-text", hasText); inputBar.classList.toggle("listening", isListening);
    micBtn.classList.toggle("listening", isListening); sendBtn.classList.toggle("ready", hasText && !isStreaming); sendBtn.classList.toggle("stop", isStreaming);
    sendIcon.innerHTML = isStreaming ? `<rect x="6" y="6" width="12" height="12" rx="2" fill="currentColor" stroke="none"/>` : `<line x1="12" y1="19" x2="12" y2="5"/><polyline points="5 12 12 5 19 12"/>`;
  }
  function render() { applyThemeAndHeader(); renderSessions(); renderMessages(); updateInputUI(); }
  function copyText(txt, toastMsg = "Reply copied!") { if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(txt).catch(() => {}); showToast(toastMsg); }

  function handleAction(act, m) {
    if (act === "copy") copyText(m.text);
    else if (act === "share") { if (navigator.share) navigator.share({ title: "PrinceAI", text: m.text }).catch(() => {}); else showToast("Copied for sharing!"); }
    else if (act === "regen") {
      if (isStreaming) return;
      const s = getActive(), idx = s.messages.findIndex(x => x.id === m.id); if (idx <= 0) return;
      let u = idx - 1; while (u >= 0 && !s.messages[u].isUser) u--; if (u < 0) return;
      m.text = ""; m.streaming = true; m.isError = false; streamResponse(s, m, s.messages[u].text);
    } else if (act === "speak") toggleSpeak(m);
  }

  function toggleSpeak(m) {
    if (!("speechSynthesis" in window)) return showToast("TTS unavailable in this browser");
    if (speakingMsgId === m.id) { window.speechSynthesis.cancel(); speakingMsgId = null; return renderMessages(); }
    window.speechSynthesis.cancel();
    const cleaned = m.text.replace(/```[\s\S]*?```/g, " Code block omitted. ").replace(/[#*_`>~]+/g, "").replace(/\s+/g, " ").trim();
    const u = new SpeechSynthesisUtterance(cleaned);
    speakingMsgId = m.id; u.onend = u.onerror = () => { speakingMsgId = null; renderMessages(); };
    window.speechSynthesis.speak(u); renderMessages();
  }

  function buildMockReply(prompt) {
    const p = prompt.toLowerCase(), tag = state.model === "gemini-1.5-pro" ? "Gemini 1.5 Pro" : "Gemini 1.5 Flash";
    if (/hindi|नमस्ते|कैसे|बना|apk|प्रिंस/.test(p) && !/translate/.test(p)) {
      return `नमस्ते! मैं **PrinceAI** (${tag} डेमो मोड) हूँ।\n\n- **Settings** में अपनी असली Google AI Studio API key डालकर लाइव Gemini जवाब पाएँ।\n- थीम, मॉडल और नए चैट सेशन्स ऊपर से बदल सकते हैं।`;
    }
    if (/code|flutter|widget|button|dart/.test(p)) {
      return `Animated **Gold Button** in Flutter:\n\n\`\`\`dart\nElevatedButton(\n  style: ElevatedButton.styleFrom(\n    backgroundColor: const Color(0xFFFFC531),\n    foregroundColor: const Color(0xFF0B0F1A),\n    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),\n  ),\n  onPressed: () {},\n  child: const Text('PrinceAI', style: TextStyle(fontWeight: FontWeight.w800)),\n)\n\`\`\`\n\n*(Demo Mode · ${tag})*`;
    }
    if (/idea|brainstorm|startup/.test(p)) return `### 5 AI App Ideas for Students\n- **SnapNotes AI:** Photo notes to flashcards.\n- **ExamCoach Voice:** Oral viva practice.\n- **CodeBuddy Hindi:** Step-by-step DSA in Hinglish.\n- **ResumeForge:** Tailored internship resumes.\n- **BudgetMate:** Voice expense tracker.\n\n*(Demo Mode · ${tag})*`;
    if (/translate|spanish|french/.test(p)) return `- **Hindi:** सुप्रभात, मैं आपकी क्या मदद कर सकता हूँ?\n- **Spanish:** Buenos días, ¿cómo puedo ayudarte?\n- **French:** Bonjour, comment puis-je vous aider ?\n\n*(Demo Mode · ${tag})*`;
    return `You asked: **"${prompt}"**\n\nRunning in **${tag} Demo Mode**. Open **Settings** and paste a free API key from \`aistudio.google.com/app/apikey\` for live Gemini answers.`;
  }

  function stopStreaming() {
    if (streamTimer) { clearInterval(streamTimer); streamTimer = null; }
    if (abortCtrl) { abortCtrl.abort(); abortCtrl = null; }
    if (!isStreaming) return;
    isStreaming = false;
    getActive().messages.forEach(m => { if (m.streaming) { m.streaming = false; if (!m.text) m.text = "Response stopped."; } });
    saveState(); render();
  }

  async function streamResponse(session, aiMsg, prompt) {
    isStreaming = true; render();
    const hasLiveKey = state.apiKey && state.apiKey.trim().length > 10;
    if (hasLiveKey) {
      try {
        abortCtrl = new AbortController();
        const url = `https://generativelanguage.googleapis.com/v1beta/models/${state.model}:generateContent?key=${encodeURIComponent(state.apiKey.trim())}`;
        const res = await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, signal: abortCtrl.signal, body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] }) });
        const data = await res.json();
        if (!res.ok) throw new Error(data?.error?.message || "Gemini API error");
        return animateStreamText(session, aiMsg, data?.candidates?.[0]?.content?.parts?.[0]?.text || "No reply returned.");
      } catch (err) {
        if (err.name === "AbortError") return;
        aiMsg.streaming = false; aiMsg.isError = true; aiMsg.text = `Live API error: ${err.message}. Check your key in Settings.`;
        isStreaming = false; saveState(); return render();
      }
    }
    const full = buildMockReply(prompt);
    setTimeout(() => { if (isStreaming) animateStreamText(session, aiMsg, full); }, 480);
  }

  function animateStreamText(session, aiMsg, full) {
    const tokens = full.match(/\S+\s*|\n+/g) || [full]; let i = 0;
    streamTimer = setInterval(() => {
      if (i >= tokens.length) {
        clearInterval(streamTimer); streamTimer = null; aiMsg.streaming = false; isStreaming = false;
        saveState(); render(); if (state.autoSpeak) toggleSpeak(aiMsg); return;
      }
      aiMsg.text += tokens[i++]; session.updatedAt = Date.now();
      const row = chatArea.querySelector(`.msg-row[data-id="${aiMsg.id}"] .bubble.ai`);
      if (row) { row.innerHTML = renderMarkdown(aiMsg.text) + `<span class="cursor-block"></span>`; chatArea.scrollTop = chatArea.scrollHeight; }
    }, 34);
  }

  function sendMessage(overrideText) {
    const text = (overrideText ?? promptInput.value).trim(); if (!text || isStreaming) return;
    promptInput.value = ""; promptInput.style.height = "auto";
    const s = getActive(); if (!s.messages.length) s.title = text.length > 30 ? text.slice(0, 30).trim() + "..." : text;
    const now = Date.now(); s.messages.push({ id: uid("m"), isUser: true, text, ts: now });
    const aiMsg = { id: uid("m"), isUser: false, text: "", streaming: true, isError: false, ts: now };
    s.messages.push(aiMsg); s.updatedAt = now; saveState(); streamResponse(s, aiMsg, text);
  }

  $("enterBtn").onclick = () => $("splash").classList.add("hide");
  setTimeout(() => $("splash").classList.add("hide"), 1900);
  promptInput.addEventListener("input", () => { promptInput.style.height = "auto"; promptInput.style.height = Math.min(promptInput.scrollHeight, 110) + "px"; updateInputUI(); });
  promptInput.addEventListener("keydown", e => { if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); if (!isStreaming) sendMessage(); } });
  sendBtn.onclick = () => isStreaming ? stopStreaming() : sendMessage();

  micBtn.onclick = () => {
    if (isListening) { if (recognition) recognition.stop(); isListening = false; return updateInputUI(); }
    const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SR) {
      isListening = true; updateInputUI(); showToast("Simulated voice input...");
      return setTimeout(() => { isListening = false; promptInput.value = "Write a Flutter animated gold button widget"; updateInputUI(); }, 1000);
    }
    try {
      recognition = new SR(); recognition.lang = "en-US"; recognition.interimResults = true;
      recognition.onresult = e => { promptInput.value = Array.from(e.results).map(r => r[0].transcript).join(""); updateInputUI(); };
      recognition.onerror = recognition.onend = () => { isListening = false; updateInputUI(); };
      isListening = true; updateInputUI(); recognition.start();
    } catch { isListening = false; updateInputUI(); showToast("Mic unavailable"); }
  };

  function openDrawer() { $("drawer").classList.add("open"); $("drawerBackdrop").classList.add("open"); }
  function closeDrawer() { $("drawer").classList.remove("open"); $("drawerBackdrop").classList.remove("open"); }
  $("menuBtn").onclick = openDrawer; $("drawerBackdrop").onclick = closeDrawer;

  function doNewChat() { stopStreaming(); if (!getActive().messages.length) return closeDrawer(); createSessionObj(); saveState(); closeDrawer(); render(); }
  $("quickNewBtn").onclick = doNewChat; $("drawerNewBtn").onclick = doNewChat;

  function openSettings() { closeDrawer(); applyThemeAndHeader(); $("settingsModal").classList.add("open"); }
  function closeSettings() { $("settingsModal").classList.remove("open"); }
  $("settingsBtn").onclick = openSettings; $("drawerSettingsBtn").onclick = openSettings; $("closeSettingsBtn").onclick = closeSettings;

  document.querySelectorAll(".model-opt").forEach(el => el.onclick = () => { state.model = el.dataset.model; saveState(); applyThemeAndHeader(); showToast("Model: " + (state.model === "gemini-1.5-pro" ? "1.5 Pro" : "1.5 Flash")); });
  $("themeSwitch").onclick = () => { state.dark = !state.dark; saveState(); applyThemeAndHeader(); };
  $("ttsSwitch").onclick = () => { state.autoSpeak = !state.autoSpeak; saveState(); applyThemeAndHeader(); };
  $("saveKeyBtn").onclick = () => { state.apiKey = $("apiKeyInput").value.trim(); saveState(); applyThemeAndHeader(); showToast(state.apiKey ? "Live Gemini key saved!" : "Demo Mode active"); };
  $("clearKeyBtn").onclick = () => { state.apiKey = ""; saveState(); applyThemeAndHeader(); showToast("Key removed · Demo Mode"); };
  $("clearHistoryBtn").onclick = () => openConfirm("Clear all history?", "All saved conversations will be deleted.", () => { stopStreaming(); state.sessions = []; createSessionObj(); saveState(); closeSettings(); render(); showToast("History cleared"); });

  render();
})();
</script>
</body>
</html>
