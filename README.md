<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Кулинарный помощник</title>
  <style>
    :root { --bg-main: #121814; --card-bg: #1c241f; --accent: #F9F5F4; --accent-hover: #e0dcdb; --text-main: #e2e8f0; --text-muted: #94a3b8; --border-color: #2d3a32; --btn-text: #121814; --menu-bg: #1a221d; --menu-border: #2d3a32; --shape-stroke: #F9F5F4; --shape-glow: rgba(249,245,244,.8); }
    body.light-theme { --bg-main: #f8fafc; --card-bg: #ffffff; --accent: #10b981; --accent-hover: #059669; --text-main: #1e293b; --text-muted: #64748b; --border-color: #e2e8f0; --btn-text: #ffffff; --menu-bg: #ffffff; --menu-border: #e2e8f0; --shape-stroke: #6b21a8; --shape-glow: rgba(107,33,168,.4); }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Segoe UI', Arial, sans-serif; background: var(--bg-main); min-height: 100vh; color: var(--text-main); transition: background .3s, color .3s; overflow-x: hidden; position: relative; display: flex; justify-content: center; }
    .bg-shapes { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; pointer-events: none; overflow: hidden; }
    .bg-shapes svg { position: absolute; width: 150px; height: 150px; fill: none; stroke: var(--shape-stroke); stroke-width: 2; filter: drop-shadow(0 0 8px var(--shape-glow)); animation: float 15s infinite ease-in-out alternate; opacity: .6; }
    body.light-theme .bg-shapes svg { opacity: .4; filter: drop-shadow(0 0 4px var(--shape-glow)); }
    .bg-shapes svg:nth-child(1) { top: 10%; left: 5%; animation-delay: 0s; }
    .bg-shapes svg:nth-child(2) { top: 60%; left: 80%; animation-delay: -5s; width: 200px; height: 200px; }
    .bg-shapes svg:nth-child(3) { top: 80%; left: 10%; animation-delay: -10s; }
    .bg-shapes svg:nth-child(4) { top: 20%; left: 75%; animation-delay: -2s; width: 120px; height: 120px; }
    @keyframes float { 0% { transform: translateY(0) rotate(0deg); } 100% { transform: translateY(-30px) rotate(15deg); } }
    .menu-toggle { position: fixed; top: 20px; right: 20px; z-index: 1001; width: 50px; height: 50px; border-radius: 12px; background: var(--card-bg); border: 1px solid var(--border-color); display: flex; flex-direction: column; justify-content: center; align-items: center; cursor: pointer; gap: 5px; transition: .3s; box-shadow: 0 4px 15px rgba(0,0,0,.2); }
    .menu-toggle:hover { transform: scale(1.05); border-color: var(--accent); }
    .menu-toggle span { display: block; width: 25px; height: 3px; background: var(--text-main); border-radius: 3px; transition: .3s; }
    .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,.6); z-index: 1000; opacity: 0; pointer-events: none; transition: opacity .3s ease; }
    .overlay.active { opacity: 1; pointer-events: auto; }
    .side-menu { position: fixed; top: 0; right: -300px; width: 280px; height: 100vh; background: var(--menu-bg); border-left: 1px solid var(--menu-border); z-index: 1002; transition: right .3s ease; display: flex; flex-direction: column; padding: 25px; box-shadow: -10px 0 30px rgba(0,0,0,.3); }
    .side-menu.open { right: 0; }
    .menu-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px; padding-bottom: 15px; border-bottom: 1px solid var(--border-color); }
    .menu-header h2 { font-size: 20px; color: var(--accent); }
    .menu-close { font-size: 28px; cursor: pointer; color: var(--text-muted); background: none; border: none; transition: .2s; }
    .menu-close:hover { color: var(--text-main); }
    .menu-nav-btn { display: flex; align-items: center; gap: 15px; padding: 15px; border-radius: 10px; background: transparent; border: 1px solid transparent; cursor: pointer; font-size: 16px; font-weight: 600; color: var(--text-main); transition: .2s; margin-bottom: 10px; text-align: left; width: 100%; }
    .menu-nav-btn:hover { background: var(--border-color); }
    .menu-nav-btn.active { background: var(--border-color); border-color: var(--accent); color: var(--accent); }
    .menu-nav-btn .icon { font-size: 20px; }
    .main-content { width: 100%; max-width: 850px; padding: 30px; display: flex; flex-direction: column; align-items: center; min-height: 100vh; }
    .container { width: 100%; background: var(--card-bg); padding: 30px; border-radius: 16px; border: 1px solid var(--border-color); box-shadow: 0 4px 20px rgba(0,0,0,.1); margin-top: 60px; position: relative; z-index: 10; transition: background .3s, border .3s; }
    h1 { font-size: 32px; margin-bottom: 10px; text-align: center; color: var(--accent); font-weight: 600; transition: color .3s; }
    .subtitle { text-align: center; color: var(--text-muted); font-size: 16px; margin-bottom: 25px; }
    .tab-content { display: none; }
    input { width: 100%; padding: 15px; font-size: 16px; background: var(--bg-main); color: var(--text-main); border: 1px solid var(--border-color); border-radius: 8px; margin-bottom: 15px; outline: none; transition: .2s; }
    input:focus { border-color: var(--accent); }
    .buttons { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; }
    button.main-btn { flex: 1; min-width: 120px; padding: 14px; font-size: 15px; border-radius: 8px; cursor: pointer; font-weight: 600; transition: .2s; background: var(--bg-main); color: var(--text-main); border: 1px solid var(--border-color); }
    button.main-btn:hover { background: var(--border-color); }
    .btn-find { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .btn-find:hover { background: var(--accent-hover); }
    .btn-random { color: var(--accent); border-color: var(--accent); background: transparent; }
    .btn-random:hover { background: rgba(249,245,244,.1); }
    body.light-theme .btn-random:hover { background: rgba(16,185,129,.1); }
    .btn-reset { color: var(--text-muted); }
    .btn-reset:hover { background: #ef4444; color: white; border-color: #ef4444; }
    .categories { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 25px; }
    .category { padding: 8px 16px; background: transparent; border-radius: 20px; font-size: 14px; cursor: pointer; transition: all .2s; border: 1px solid var(--border-color); color: var(--text-muted); user-select: none; }
    .category:hover { border-color: var(--text-main); color: var(--text-main); }
    .category.active { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .recipe { background: var(--bg-main); border: 1px solid var(--border-color); border-left: 4px solid var(--accent); padding: 20px; margin-bottom: 15px; border-radius: 8px; animation: slideIn .3s ease; }
    body.light-theme .recipe { background: #f8fafc; }
    @keyframes slideIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    .recipe h3 { font-size: 20px; margin-bottom: 10px; color: var(--text-main); padding-right: 40px; }
    .recipe p { font-size: 15px; margin: 8px 0; color: var(--text-main); line-height: 1.6; white-space: pre-line; }
    .missing { color: #ef4444; font-weight: 600; }
    .ok { color: var(--accent); font-weight: 600; }
    body.light-theme .ok { color: #10b981; }
    .empty { text-align: center; color: var(--text-muted); margin-top: 25px; font-size: 16px; }
    .category-tag { display: inline-block; background: rgba(148,163,184,.1); color: var(--text-muted); padding: 4px 12px; border-radius: 12px; font-size: 12px; margin-bottom: 10px; font-weight: 600; }
    .card-actions { display: flex; gap: 10px; margin-top: 15px; border-top: 1px solid var(--border-color); padding-top: 15px; flex-wrap: wrap; }
    .action-btn { background: transparent; border: 1px solid var(--border-color); border-radius: 6px; padding: 8px 14px; cursor: pointer; font-size: 13px; color: var(--text-muted); transition: .2s; }
    .action-btn:hover { border-color: var(--text-main); color: var(--text-main); }
    .action-btn.fav-active { color: var(--accent); border-color: var(--accent); background: rgba(249,245,244,.1); }
    body.light-theme .action-btn.fav-active { color: #10b981; border-color: #10b981; background: rgba(16,185,129,.1); }
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,.7); z-index: 2000; justify-content: center; align-items: center; }
    .modal-content { background: var(--card-bg); padding: 25px; border-radius: 12px; width: 90%; max-width: 400px; position: relative; animation: slideIn .3s ease; border: 1px solid var(--border-color); color: var(--text-main); box-shadow: 0 10px 30px rgba(0,0,0,.5); }
    .close-btn { position: absolute; top: 15px; right: 15px; font-size: 24px; cursor: pointer; color: var(--text-muted); }
    .close-btn:hover { color: var(--text-main); }
    .comments-list { max-height: 200px; overflow-y: auto; margin-bottom: 15px; }
    .comment-item { background: var(--bg-main); padding: 12px; border-radius: 8px; margin-bottom: 8px; font-size: 14px; border-left: 2px solid var(--accent); }
    .comment-item strong { color: var(--accent); display: block; margin-bottom: 5px; font-size: 12px; }
    body.light-theme .comment-item strong { color: #10b981; }
    .theme-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
    .theme-btn { padding: 15px; border-radius: 10px; border: 2px solid var(--border-color); background: var(--bg-main); cursor: pointer; font-weight: 600; transition: .2s; color: var(--text-main); text-align: center; }
    .theme-btn:hover { border-color: var(--text-muted); }
    .theme-btn.active { border-color: var(--accent); color: var(--accent); background: rgba(249,245,244,.1); }
    body.light-theme .theme-btn.active { background: rgba(16,185,129,.1); }
    .support-box { background: var(--bg-main); border: 1px dashed var(--accent); border-radius: 12px; padding: 30px 20px; text-align: center; margin-top: 20px; }
    .support-box h2 { color: var(--accent); margin-bottom: 15px; font-size: 24px; }
    .support-box p { color: var(--text-muted); margin-bottom: 20px; font-size: 15px; line-height: 1.5; }
    .heart-icon { font-size: 50px; margin-bottom: 15px; display: block; }
    .support-btn { display: inline-block; background: var(--accent); color: var(--btn-text); padding: 14px 30px; border-radius: 10px; text-decoration: none; font-weight: bold; font-size: 16px; transition: .2s; border: none; cursor: pointer; }
    .support-btn:hover { background: var(--accent-hover); transform: translateY(-2px); }
    .qr-box { width: 180px; height: 180px; background: white; margin: 20px auto; border-radius: 12px; display: flex; justify-content: center; align-items: center; border: 2px solid var(--border-color); padding: 10px; }
    .qr-box img { width: 100%; height: 100%; object-fit: contain; }
    .footer { text-align: center; margin-top: 30px; padding-top: 20px; border-top: 1px solid var(--border-color); color: var(--text-muted); font-size: 14px; }
    @media (max-width: 600px) { .container { padding: 20px; margin-top: 70px; } h1 { font-size: 24px; } .theme-grid { grid-template-columns: 1fr; } }
  </style>
</head>
<body>
  <div class="bg-shapes" id="bgShapes">
    <svg viewBox="0 0 100 100"><path d="M10 40 Q50 80 90 40 Z M50 40 L50 10 M40 15 L60 15"/></svg>
    <svg viewBox="0 0 100 100"><path d="M30 20 L70 20 L60 80 L40 80 Z"/></svg>
    <svg viewBox="0 0 100 100"><circle cx="40" cy="50" r="30"/><path d="M70 50 L95 50"/></svg>
    <svg viewBox="0 0 100 100"><path d="M40 10 L40 40 M50 10 L50 40 M60 10 L60 40 M40 40 Q50 60 60 40 M50 40 L50 90"/></svg>
  </div>
  <div class="menu-toggle" onclick="toggleMenu()"><span></span><span></span><span></span></div>
  <div class="overlay" id="overlay" onclick="toggleMenu()"></div>
  <div class="side-menu" id="sideMenu">
    <div class="menu-header"><h2>🍳 Меню</h2><button class="menu-close" onclick="toggleMenu()">&times;</button></div>
    <button class="menu-nav-btn active" onclick="switchTab('main', this)"><span class="icon">🏠</span> Главная</button>
    <button class="menu-nav-btn" onclick="switchTab('favs', this)"><span class="icon">⭐</span> Избранное</button>
    <button class="menu-nav-btn" onclick="switchTab('profile', this)"><span class="icon">👤</span> Профиль</button>
    <button class="menu-nav-btn" onclick="switchTab('theme', this)"><span class="icon">🎨</span> Оформление</button>
    <button class="menu-nav-btn" onclick="switchTab('support', this)"><span class="icon">❤️</span> Поддержать</button>
  </div>
  <div class="main-content">
    <div class="container">
      <div id="tab-main" class="tab-content" style="display: block;">
        <h1>🍳 Кулинарный помощник</h1>
        <p class="subtitle">Введи продукты через запятую — покажу, что можно приготовить</p>
        <input type="text" id="input" placeholder="например: яйца, мука, молоко, масло">
        <div class="buttons">
          <button class="main-btn btn-find" onclick="findRecipes()">🔍 Найти</button>
          <button class="main-btn btn-random" onclick="randomRecipe()">🎲 Случайный</button>
          <button class="main-btn btn-reset" onclick="resetAll()">✕ Сброс</button>
        </div>
        <div class="categories" id="categories"></div>
        <div id="results"></div>
      </div>
      <div id="tab-favs" class="tab-content"><h1>⭐ Избранное</h1><div id="favs-results"></div></div>
      <div id="tab-profile" class="tab-content">
        <h1>👤 Профиль</h1>
        <div style="text-align: center; margin-bottom: 20px;">
          <div style="font-size: 60px; margin-bottom: 10px;">👤</div>
          <p style="color: var(--text-muted); margin-bottom: 15px;">Имя в комментариях:</p>
          <input type="text" id="profile-name" placeholder="Введите ваше имя" style="max-width: 300px; margin: 0 auto 15px;">
          <button class="main-btn btn-find" onclick="saveProfile()" style="max-width: 300px; margin: 0 auto;">Сохранить</button>
          <p id="profile-status" style="color: var(--accent); margin-top: 10px; font-weight: bold;"></p>
        </div>
      </div>
      <div id="tab-theme" class="tab-content">
        <h1>🎨 Оформление</h1>
        <h3 style="margin-bottom: 15px; color: var(--text-main);">Тема:</h3>
        <div class="theme-grid">
          <button class="theme-btn active" id="btn-theme-dark" onclick="setTheme('dark')">🌙 Темная</button>
          <button class="theme-btn" id="btn-theme-light" onclick="setTheme('light')">☀️ Светлая</button>
        </div>
      </div>
      <div id="tab-support" class="tab-content">
        <h1>❤️ Поддержать проект</h1>
        <div class="support-box">
          <span class="heart-icon">❤️</span>
          <h2>Спасибо, что пользуешься сайтом!
