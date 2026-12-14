
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Кулинарный помощник</title>
  
  <style>
    :root {
      --bg-main: #121814; --card-bg: #1c241f; --accent: #F9F5F4; --accent-hover: #e0dcdb;
      --text-main: #e2e8f0; --text-muted: #94a3b8; --border-color: #2d3a32; --btn-text: #121814;
      --menu-bg: #1a221d; --menu-border: #2d3a32; --shape-stroke: #F9F5F4; --shape-glow: rgba(249, 245, 244, 0.8);
    }
    body.light-theme {
      --bg-main: #f8fafc; --card-bg: #ffffff; --accent: #10b981; --accent-hover: #059669;
      --text-main: #1e293b; --text-muted: #64748b; --border-color: #e2e8f0; --btn-text: #ffffff;
      --menu-bg: #ffffff; --menu-border: #e2e8f0; --shape-stroke: #6b21a8; --shape-glow: rgba(107, 33, 168, 0.4);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Segoe UI', Arial, sans-serif; background: var(--bg-main); min-height: 100vh; color: var(--text-main); transition: background 0.3s, color 0.3s; overflow-x: hidden; position: relative; display: flex; justify-content: center; }
    .bg-shapes { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; pointer-events: none; overflow: hidden; }
    .bg-shapes svg { position: absolute; width: 150px; height: 150px; fill: none; stroke: var(--shape-stroke); stroke-width: 2; filter: drop-shadow(0 0 8px var(--shape-glow)); animation: float 15s infinite ease-in-out alternate; opacity: 0.6; }
    body.light-theme .bg-shapes svg { opacity: 0.4; filter: drop-shadow(0 0 4px var(--shape-glow)); }
    .bg-shapes svg:nth-child(1) { top: 10%; left: 5%; animation-delay: 0s; }
    .bg-shapes svg:nth-child(2) { top: 60%; left: 80%; animation-delay: -5s; width: 200px; height: 200px; }
    .bg-shapes svg:nth-child(3) { top: 80%; left: 10%; animation-delay: -10s; }
    .bg-shapes svg:nth-child(4) { top: 20%; left: 75%; animation-delay: -2s; width: 120px; height: 120px; }
    @keyframes float { 0% { transform: translateY(0) rotate(0deg); } 100% { transform: translateY(-30px) rotate(15deg); } }
    .menu-toggle { position: fixed; top: 20px; right: 20px; z-index: 1001; width: 50px; height: 50px; border-radius: 12px; background: var(--card-bg); border: 1px solid var(--border-color); display: flex; flex-direction: column; justify-content: center; align-items: center; cursor: pointer; gap: 5px; transition: 0.3s; box-shadow: 0 4px 15px rgba(0,0,0,0.2); }
    .menu-toggle:hover { transform: scale(1.05); border-color: var(--accent); }
    .menu-toggle span { display: block; width: 25px; height: 3px; background: var(--text-main); border-radius: 3px; transition: 0.3s; }
    .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); z-index: 1000; opacity: 0; pointer-events: none; transition: opacity 0.3s ease; }
    .overlay.active { opacity: 1; pointer-events: auto; }
    .side-menu { position: fixed; top: 0; right: -300px; width: 280px; height: 100vh; background: var(--menu-bg); border-left: 1px solid var(--menu-border); z-index: 1002; transition: right 0.3s ease; display: flex; flex-direction: column; padding: 25px; box-shadow: -10px 0 30px rgba(0,0,0,0.3); }
    .side-menu.open { right: 0; }
    .menu-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px; padding-bottom: 15px; border-bottom: 1px solid var(--border-color); }
    .menu-header h2 { font-size: 20px; color: var(--accent); }
    .menu-close { font-size: 28px; cursor: pointer; color: var(--text-muted); background: none; border: none; transition: 0.2s; }
    .menu-close:hover { color: var(--text-main); }
    .menu-nav-btn { display: flex; align-items: center; gap: 15px; padding: 15px; border-radius: 10px; background: transparent; border: 1px solid transparent; cursor: pointer; font-size: 16px; font-weight: 600; color: var(--text-main); transition: 0.2s; margin-bottom: 10px; text-align: left; width: 100%; }
    .menu-nav-btn:hover { background: var(--border-color); }
    .menu-nav-btn.active { background: var(--border-color); border-color: var(--accent); color: var(--accent); }
    .menu-nav-btn .icon { font-size: 20px; }
    .main-content { width: 100%; max-width: 850px; padding: 30px; display: flex; flex-direction: column; align-items: center; min-height: 100vh; }
    .container { width: 100%; background: var(--card-bg); padding: 30px; border-radius: 16px; border: 1px solid var(--border-color); box-shadow: 0 4px 20px rgba(0,0,0,0.1); margin-top: 60px; position: relative; z-index: 10; transition: background 0.3s, border 0.3s; }
    h1 { font-size: 32px; margin-bottom: 10px; text-align: center; color: var(--accent); font-weight: 600; transition: color 0.3s; }
    .subtitle { text-align: center; color: var(--text-muted); font-size: 16px; margin-bottom: 25px; }
    .tab-content { display: none; }
    input { width: 100%; padding: 15px; font-size: 16px; background: var(--bg-main); color: var(--text-main); border: 1px solid var(--border-color); border-radius: 8px; margin-bottom: 15px; outline: none; transition: 0.2s; }
    input:focus { border-color: var(--accent); }
    .buttons { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; }
    button.main-btn { flex: 1; min-width: 120px; padding: 14px; font-size: 15px; border-radius: 8px; cursor: pointer; font-weight: 600; transition: 0.2s; background: var(--bg-main); color: var(--text-main); border: 1px solid var(--border-color); }
    button.main-btn:hover { background: var(--border-color); }
    .btn-find { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .btn-find:hover { background: var(--accent-hover); }
    .btn-random { color: var(--accent); border-color: var(--accent); background: transparent; }
    .btn-random:hover { background: rgba(249, 245, 244, 0.1); }
    body.light-theme .btn-random:hover { background: rgba(16, 185, 129, 0.1); }
    .btn-reset { color: var(--text-muted); }
    .btn-reset:hover { background: #ef4444; color: white; border-color: #ef4444; }
    .categories { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 25px; }
    .category { padding: 8px 16px; background: transparent; border-radius: 20px; font-size: 14px; cursor: pointer; transition: all 0.2s; border: 1px solid var(--border-color); color: var(--text-muted); user-select: none; }
    .category:hover { border-color: var(--text-main); color: var(--text-main); }
    .category.active { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .recipe { background: var(--bg-main); border: 1px solid var(--border-color); border-left: 4px solid var(--accent); padding: 20px; margin-bottom: 15px; border-radius: 8px; animation: slideIn 0.3s ease; }
    body.light-theme .recipe { background: #f8fafc; }
    @keyframes slideIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    .recipe h3 { font-size: 20px; margin-bottom: 10px; color: var(--text-main); padding-right: 40px; }
    .recipe p { font-size: 15px; margin: 8px 0; color: var(--text-main); line-height: 1.6; white-space: pre-line; }
    .missing { display: none; } /* СКРЫТА КРАСНАЯ НАДПИСЬ */
    .ok { color: var(--accent); font-weight: 600; }
    body.light-theme .ok { color: #10b981; }
    .empty { text-align: center; color: var(--text-muted); margin-top: 25px; font-size: 16px; }
    .category-tag { display: inline-block; background: rgba(148, 163, 184, 0.1); color: var(--text-muted); padding: 4px 12px; border-radius: 12px; font-size: 12px; margin-bottom: 10px; font-weight: 600; }
    .card-actions { display: flex; gap: 10px; margin-top: 15px; border-top: 1px solid var(--border-color); padding-top: 15px; }
    .action-btn { background: transparent; border: 1px solid var(--border-color); border-radius: 6px; padding: 8px 14px; cursor: pointer; font-size: 13px; color: var(--text-muted); transition: 0.2s; display: flex; align-items: center; gap: 5px; }
    .action-btn:hover { border-color: var(--text-main); color: var(--text-main); }
    .action-btn.fav-active { color: var(--accent); border-color: var(--accent); background: rgba(249, 245, 244, 0.1); }
    body.light-theme .action-btn.fav-active { color: #10b981; border-color: #10b981; background: rgba(16, 185, 129, 0.1); }
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 2000; justify-content: center; align-items: center; }
    .modal-content { background: var(--card-bg); padding: 25px; border-radius: 12px; width: 90%; max-width: 400px; position: relative; animation: slideIn 0.3s ease; border: 1px solid var(--border-color); color: var(--text-main); box-shadow: 0 10px 30px rgba(0,0,0,0.5); }
    .close-btn { position: absolute; top: 15px; right: 15px; font-size: 24px; cursor: pointer; color: var(--text-muted); }
    .close-btn:hover { color: var(--text-main); }
    .comments-list { max-height: 200px; overflow-y: auto; margin-bottom: 15px; }
    .comment-item { background: var(--bg-main); padding: 12px; border-radius: 8px; margin-bottom: 8px; font-size: 14px; border-left: 2px solid var(--accent); }
    .comment-item strong { color: var(--accent); display: block; margin-bottom: 5px; font-size: 12px; }
    body.light-theme .comment-item strong { color: #10b981; }
    .theme-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
    .theme-btn { padding: 15px; border-radius: 10px; border: 2px solid var(--border-color); background: var(--bg-main); cursor: pointer; font-weight: 600; transition: 0.2s; color: var(--text-main); text-align: center; }
    .theme-btn:hover { border-color: var(--text-muted); }
    .theme-btn.active { border-color: var(--accent); color: var(--accent); background: rgba(249, 245, 244, 0.1); }
    body.light-theme .theme-btn.active { background: rgba(16, 185, 129, 0.1); }
    .support-box { background: var(--bg-main); border: 1px dashed var(--accent); border-radius: 12px; padding: 30px 20px; text-align: center; margin-top: 20px; }
    .support-box h2 { color: var(--accent); margin-bottom: 15px; font-size: 24px; }
    .support-box p { color: var(--text-muted); margin-bottom: 20px; font-size: 15px; line-height: 1.5; }
    .heart-icon { font-size: 50px; margin-bottom: 15px; display: block; }
    .support-btn { display: inline-block; background: var(--accent); color: var(--btn-text); padding: 14px 30px; border-radius: 10px; text-decoration: none; font-weight: bold; font-size: 16px; transition: 0.2s; border: none; cursor: pointer; }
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
    <button class="menu-nav-btn" onclick="switchTab('recipes', this)"><span class="icon">📖</span> Рецепты</button>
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
        <div id="results"></div>
      </div>
      <div id="tab-recipes" class="tab-content">
        <h1>📖 Все рецепты</h1>
        <p class="subtitle">Выбери категорию и найди блюдо по вкусу</p>
        <div class="categories" id="categories"></div>
        <div id="all-recipes"></div>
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
        <div style="margin-top: 30px; padding: 20px; background: var(--bg-main); border: 1px solid var(--border-color); border-radius: 10px; text-align: center;">
          <h3 style="color: var(--accent); margin-bottom: 10px;">📊 Статистика сайта</h3>
          <p style="font-size: 18px; font-weight: bold;">Всего в базе: <span id="total-recipes" style="color: var(--accent);">180</span> рецептов</p>
        </div>
      </div>
      <div id="tab-support" class="tab-content">
        <h1>❤️ Поддержать проект</h1>
        <div class="support-box">
          <span class="heart-icon">❤️</span>
          <h2>Спасибо, что пользуешься сайтом!</h2>
          <p>Если проект тебе помог и ты хочешь поддержать его развитие, можешь сделать небольшой донат. Любая сумма — это мотивация делать сайт ещё лучше!</p>
          <div class="qr-box"><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://boosty.to/cookinghelper/donate" alt="QR-код"></div>
          <button class="support-btn" onclick="window.open('https://boosty.to/cookinghelper/donate', '_blank')">💸 Поддержать</button>
          <p style="margin-top: 15px; font-size: 12px; color: var(--text-muted);">Нажимая на кнопку, ты переходишь на страницу сбора донатов.</p>
        </div>
      </div>
      <div class="footer"><p>Смотри и пробуй</p></div>
    </div>
  </div>
  <div class="modal" id="commentsModal">
    <div class="modal-content">
      <span class="close-btn" onclick="closeModal('commentsModal')">&times;</span>
      <h3 id="comment-modal-title" style="margin-bottom: 15px; color: var(--accent);">Комментарии</h3>
      <div class="comments-list" id="modal-comments-list"></div>
      <input type="text" id="new-comment-input" placeholder="Напишите отзыв..." style="margin-bottom: 10px;">
      <button class="main-btn btn-find" style="width: 100%;" onclick="addComment()">Отправить</button>
    </div>
  </div>

  <script>
    const recipes = [
      // ЗАВТРАКИ (25)
      { id: 1, name: "Омлет", category: "Завтраки", time: "10 минут", ingredients: ["2 яйца", "50 мл молока", "соль", "сливочное масло"], steps: "1. Взбей 2 яйца с 50 мл молока.\n2. Растопи масло на сковороде.\n3. Вылей смесь и жарь 3-4 минуты под крышкой." },
      { id: 2, name: "Яичница с помидорами", category: "Завтраки", time: "10 минут", ingredients: ["2 яйца", "1 помидор", "соль", "растительное масло"], steps: "1. Обжарь помидор 3 минуты.\n2. Вбей яйца.\n3. Жарь 2-3 минуты." },
      { id: 3, name: "Сырники", category: "Завтраки", time: "20 минут", ingredients: ["200 г творога", "1 яйцо", "2 ст.л. муки", "сахар"], steps: "1. Смешай ингредиенты.\n2. Слепи сырники.\n3. Обжарь по 3 минуты с каждой стороны." },
      { id: 4, name: "Овсянка с бананом", category: "Завтраки", time: "10 минут", ingredients: ["50 г овсянки", "200 мл молока", "1 банан"], steps: "1. Вари овсянку 5 минут.\n2. Добавь нарезанный банан." },
      { id: 5, name: "Бутерброд с сыром", category: "Завтраки", time: "3 минуты", ingredients: ["хлеб", "сыр", "масло"], steps: "1. Намажь масло на хлеб.\n2. Положи сыр.\n3. Разогрей в микроволновке." },
      { id: 6, name: "Блины", category: "Завтраки", time: "30 минут", ingredients: ["200 г муки", "500 мл молока", "2 яйца", "сахар"], steps: "1. Смешай тесто.\n2. Жарь тонкие блины." },
      { id: 7, name: "Панкейки", category: "Завтраки", time: "20 минут", ingredients: ["200 г муки", "200 мл молока", "2 яйца", "разрыхлитель"], steps: "1. Смешай тесто.\n2. Жарь панкейки." },
      { id: 8, name: "Гренки", category: "Завтраки", time: "10 минут", ingredients: ["хлеб", "1 яйцо", "молоко", "масло"], steps: "1. Взбей яйцо с молоком.\n2. Обмакни хлеб.\n3. Обжарь." },
      { id: 9, name: "Тост с авокадо", category: "Завтраки", time: "5 минут", ingredients: ["хлеб", "авокадо", "соль", "лимон"], steps: "1. Подсуши хлеб.\n2. Разомни авокадо.\n3. Намажь на хлеб." },
      { id: 10, name: "Йогурт с ягодами", category: "Завтраки", time: "3 минуты", ingredients: ["йогурт", "ягоды", "мед"], steps: "1. Смешай йогурт с ягодами.\n2. Добавь мед." },
      { id: 11, name: "Гречневая каша на молоке", category: "Завтраки", time: "20 минут", ingredients: ["гречка", "молоко", "соль", "масло"], steps: "1. Свари гречку.\n2. Добавь молоко и масло." },
      { id: 12, name: "Рисовая каша с яблоком", category: "Завтраки", time: "25 минут", ingredients: ["рис", "молоко", "яблоко", "сахар"], steps: "1. Вари рис на молоке.\n2. Добавь тертое яблоко." },
      { id: 13, name: "Яичный рулет с сыром", category: "Завтраки", time: "15 минут", ingredients: ["3 яйца", "сыр", "молоко", "зелень"], steps: "1. Взбей яйца.\n2. Вылей на сковороду, посыпь сыром.\n3. Сверни рулетом." },
      { id: 14, name: "Творожная запеканка", category: "Завтраки", time: "40 минут", ingredients: ["творог", "яйца", "манка", "сахар"], steps: "1. Смешай все.\n2. Выложи в форму.\n3. Запекай 30 минут." },
      { id: 15, name: "Шакшука", category: "Завтраки", time: "20 минут", ingredients: ["яйца", "помидоры", "лук", "перец"], steps: "1. Обжарь лук и перец.\n2. Добавь помидоры.\n3. Вбей яйца и накрой крышкой." },
      { id: 16, name: "Кукурузная каша", category: "Завтраки", time: "15 минут", ingredients: ["кукурузная крупа", "молоко", "соль", "масло"], steps: "1. Вари крупу на молоке.\n2. Добавь масло." },
      { id: 17, name: "Французский тост", category: "Завтраки", time: "10 минут", ingredients: ["хлеб", "яйца", "молоко", "сахар"], steps: "1. Взбей яйца с молоком.\n2. Обмакни хлеб.\n3. Обжарь до корочки." },
      { id: 18, name: "Смузи-боул", category: "Завтраки", time: "10 минут", ingredients: ["банан", "ягоды", "йогурт", "гранола"], steps: "1. Взбей в блендере.\n2. Выложи в миску.\n3. Посыпь гранолой." },
      { id: 19, name: "Овсяноблин", category: "Завтраки", time: "10 минут", ingredients: ["овсянка", "яйцо", "молоко", "соль"], steps: "1. Смешай ингредиенты.\n2. Вылей на сковороду.\n3. Обжарь с двух сторон." },
      { id: 20, name: "Творог с зеленью", category: "Завтраки", time: "5 минут", ingredients: ["творог", "зелень", "соль", "сметана"], steps: "1. Смешай творог со сметаной.\n2. Добавь зелень." },
      { id: 21, name: "Банан в кляре", category: "Завтраки", time: "15 минут", ingredients: ["банан", "яйцо", "мука", "масло"], steps: "1. Нарежь банан.\n2. Обмакни в яйцо и муку.\n3. Обжарь." },
      { id: 22, name: "Каша из тыквы", category: "Завтраки", time: "30 минут", ingredients: ["тыква", "рис", "молоко", "сахар"], steps: "1. Нарежь тыкву.\n2. Вари с рисом в молоке.\n3. Добавь сахар." },
      { id: 23, name: "Яйца пашот", category: "Завтраки", time: "10 минут", ingredients: ["яйца", "уксус", "соль", "хлеб"], steps: "1. Вскипяти воду с уксусом.\n2. Вбей яйца.\n3. Вари 3 минуты." },
      { id: 24, name: "Ролл с лососем", category: "Завтраки", time: "10 минут", ingredients: ["лаваш", "лосось", "сыр", "огурец"], steps: "1. Смажь лаваш сыром.\n2. Выложи лосось.\n3. Сверни рулетом." },
      { id: 25, name: "Сырный суп на завтрак", category: "Завтраки", time: "20 минут", ingredients: ["плавленый сыр", "картошка", "морковь", "лук"], steps: "1. Свари овощи.\n2. Добавь сыр.\n3. Подавай с гренками." },

      // СУПЫ (15)
      { id: 26, name: "Куриный суп", category: "Супы", time: "40 минут", ingredients: ["курица", "картошка", "морковь", "лук"], steps: "1. Свари курицу.\n2. Добавь овощи.\n3. Вари 20 минут." },
      { id: 27, name: "Борщ", category: "Супы", time: "1 час", ingredients: ["свекла", "капуста", "картошка", "мясо"], steps: "1. Свари мясо.\n2. Добавь овощи.\n3. Потуши свеклу отдельно." },
      { id: 28, name: "Суп из овощей", category: "Супы", time: "35 минут", ingredients: ["картошка", "морковь", "лук", "капуста"], steps: "1. Нарежь овощи.\n2. Залей водой.\n3. Вари 25 минут." },
      { id: 29, name: "Щи из свежей капусты", category: "Супы", time: "40 минут", ingredients: ["капуста", "картошка", "морковь", "мясо"], steps: "1. Свари мясо.\n2. Добавь овощи.\n3. Вари 15 минут." },
      { id: 30, name: "Рассольник", category: "Супы", time: "50 минут", ingredients: ["огурцы", "перловка", "картошка", "морковь"], steps: "1. Свари перловку.\n2. Добавь картошку.\n3. Добавь огурцы." },
      { id: 31, name: "Солянка", category: "Супы", time: "1 час", ingredients: ["колбаса", "сосиски", "лук", "оливки"], steps: "1. Обжарь лук с томатом.\n2. Добавь колбасу.\n3. Залей бульоном." },
      { id: 32, name: "Грибной суп", category: "Супы", time: "40 минут", ingredients: ["грибы", "картошка", "лук", "сливки"], steps: "1. Обжарь грибы.\n2. Добавь картошку.\n3. Влей сливки." },
      { id: 33, name: "Тыквенный крем-суп", category: "Супы", time: "30 минут", ingredients: ["тыква", "лук", "сливки", "масло"], steps: "1. Обжарь тыкву.\n2. Вари 20 минут.\n3. Пробей блендером." },
      { id: 34, name: "Гороховый суп", category: "Супы", time: "1.5 часа", ingredients: ["горох", "копчености", "картошка", "лук"], steps: "1. Замочи горох.\n2. Вари с копченостями.\n3. Добавь картошку." },
      { id: 35, name: "Уха", category: "Супы", time: "40 минут", ingredients: ["рыба", "картошка", "лук", "морковь"], steps: "1. Свари рыбу.\n2. Добавь овощи.\n3. Вари 20 минут." },
      { id: 36, name: "Сырный суп", category: "Супы", time: "30 минут", ingredients: ["плавленый сыр", "картошка", "морковь", "лук"], steps: "1. Свари овощи.\n2. Добавь сыр.\n3. Подавай с гренками." },
      { id: 37, name: "Фасолевый суп", category: "Супы", time: "1 час", ingredients: ["фасоль", "мясо", "картошка", "лук"], steps: "1. Свари мясо и фасоль.\n2. Добавь картошку.\n3. Вари 15 минут." },
      { id: 38, name: "Крем-суп из брокколи", category: "Супы", time: "25 минут", ingredients: ["брокколи", "картошка", "сливки", "соль"], steps: "1. Свари брокколи.\n2. Пробей блендером.\n3. Добавь сливки." },
      { id: 39, name: "Харчо", category: "Супы", time: "1 час", ingredients: ["говядина", "рис", "лук", "томатная паста"], steps: "1. Свари мясо.\n2. Добавь рис.\n3. Добавь зажарку." },
      { id: 40, name: "Суп с фрикадельками", category: "Супы", time: "30 минут", ingredients: ["фарш", "картошка", "морковь", "лук"], steps: "1. Слепи фрикадельки.\n2. Брось в кипяток.\n3. Добавь овощи." },

      // САЛАТЫ (15)
      { id: 41, name: "Салат из помидоров", category: "Салаты", time: "5 минут", ingredients: ["помидоры", "огурец", "соль", "масло"], steps: "1. Нарежь овощи.\n2. Посоли.\n3. Заправь маслом." },
      { id: 42, name: "Салат с курицей", category: "Салаты", time: "20 минут", ingredients: ["курица", "огурец", "помидор", "сметана"], steps: "1. Отвари курицу.\n2. Нарежь овощи.\n3. Заправь сметаной." },
      { id: 43, name: "Витаминный салат", category: "Салаты", time: "10 минут", ingredients: ["капуста", "морковь", "масло", "соль"], steps: "1. Нашинкуй капусту.\n2. Натри морковь.\n3. Заправь маслом." },
      { id: 44, name: "Цезарь с курицей", category: "Салаты", time: "25 минут", ingredients: ["курица", "салат", "сухарики", "пармезан"], steps: "1. Обжарь курицу.\n2. Порви салат.\n3. Смешай с соусом." },
      { id: 45, name: "Греческий салат", category: "Салаты", time: "15 минут", ingredients: ["огурец", "помидор", "перец", "фета"], steps: "1. Нарежь овощи.\n2. Добавь фету.\n3. Заправь маслом." },
      { id: 46, name: "Оливье", category: "Салаты", time: "40 минут", ingredients: ["картошка", "морковь", "яйца", "колбаса"], steps: "1. Отвари овощи.\n2. Нарежь кубиками.\n3. Заправь майонезом." },
      { id: 47, name: "Винегрет", category: "Салаты", time: "40 минут", ingredients: ["свекла", "картошка", "морковь", "огурец"], steps: "1. Отвари овощи.\n2. Нарежь кубиками.\n3. Заправь маслом." },
      { id: 48, name: "Крабовый салат", category: "Салаты", time: "15 минут", ingredients: ["крабовые палочки", "кукуруза", "яйца", "рис"], steps: "1. Отвари рис.\n2. Нарежь палочки.\n3. Смешай с майонезом." },
      { id: 49, name: "Мимоза", category: "Салаты", time: "30 минут", ingredients: ["рыбные консервы", "картошка", "морковь", "яйца"], steps: "1. Отвари овощи.\n2. Выложи слоями.\n3. Промажь майонезом." },
      { id: 50, name: "Салат из свеклы с чесноком", category: "Салаты", time: "10 минут", ingredients: ["свекла", "чеснок", "майонез", "сыр"], steps: "1. Натри свеклу.\n2. Добавь чеснок.\n3. Заправь майонезом." },
      { id: 51, name: "Морковь по-корейски", category: "Салаты", time: "20 минут", ingredients: ["морковь", "чеснок", "уксус", "специи"], steps: "1. Натри морковь.\n2. Добавь специи.\n3. Залей маслом." },
      { id: 52, name: "Салат с тунцом", category: "Салаты", time: "10 минут", ingredients: ["тунец", "яйца", "лук", "майонез"], steps: "1. Отвари яйца.\n2. Смешай с тунцом.\n3. Заправь майонезом." },
      { id: 53, name: "Фруктовый салат", category: "Салаты", time: "10 минут", ingredients: ["яблоко", "банан", "апельсин", "йогурт"], steps: "1. Нарежь фрукты.\n2. Заправь йогуртом." },
      { id: 54, name: "Салат из огурцов", category: "Салаты", time: "5 минут", ingredients: ["огурцы", "укроп", "соль", "сметана"], steps: "1. Нарежь огурцы.\n2. Добавь укроп.\n3. Заправь сметаной." },
      { id: 55, name: "Салат с фасолью", category: "Салаты", time: "10 минут", ingredients: ["фасоль", "сухарики", "чеснок", "майонез"], steps: "1. Смешай фасоль с сухариками.\n2. Добавь чеснок.\n3. Заправь майонезом." },

      // ГОРЯЧЕЕ (20)
      { id: 56, name: "Паста с сыром", category: "Горячее", time: "15 минут", ingredients: ["макароны", "сыр", "масло"], steps: "1. Вари макароны.\n2. Добавь масло и сыр." },
      { id: 57, name: "Паста с томатным соусом", category: "Горячее", time: "20 минут", ingredients: ["макароны", "помидоры", "чеснок", "масло"], steps: "1. Обжарь чеснок.\n2. Добавь помидоры.\n3. Смешай с макаронами." },
      { id: 58, name: "Рис с овощами", category: "Горячее", time: "30 минут", ingredients: ["рис", "морковь", "лук", "масло"], steps: "1. Обжарь лук и морковь.\n2. Добавь рис.\n3. Залей водой." },
      { id: 59, name: "Гречка с маслом", category: "Горячее", time: "20 минут", ingredients: ["гречка", "масло", "соль"], steps: "1. Свари гречку.\n2. Добавь масло." },
      { id: 60, name: "Плов", category: "Горячее", time: "50 минут", ingredients: ["рис", "мясо", "морковь", "лук"], steps: "1. Обжарь мясо.\n2. Добавь рис.\n3. Туши 30 минут." },
      { id: 61, name: "Котлеты", category: "Горячее", time: "30 минут", ingredients: ["фарш", "лук", "яйцо", "хлеб"], steps: "1. Смешай фарш.\n2. Слепи котлеты.\n3. Обжарь." },
      { id: 62, name: "Курица в духовке", category: "Горячее", time: "45 минут", ingredients: ["курица", "соль", "перец", "масло"], steps: "1. Натри курицу.\n2. Запекай 40 минут." },
      { id: 63, name: "Картошка жареная", category: "Горячее", time: "25 минут", ingredients: ["картошка", "масло", "соль"], steps: "1. Нарежь картошку.\n2. Обжарь." },
      { id: 64, name: "Картошка в духовке", category: "Горячее", time: "35 минут", ingredients: ["картошка", "масло", "специи"], steps: "1. Нарежь картошку.\n2. Запекай 30 минут." },
      { id: 65, name: "Рыба в духовке", category: "Горячее", time: "30 минут", ingredients: ["рыба", "лимон", "соль", "масло"], steps: "1. Сбрызни лимоном.\n2. Запекай 25 минут." },
      { id: 66, name: "Макароны по-флотски", category: "Горячее", time: "25 минут", ingredients: ["макароны", "фарш", "лук", "масло"], steps: "1. Обжарь фарш.\n2. Свари макароны.\n3. Смешай." },
      { id: 67, name: "Жаркое", category: "Горячее", time: "1.5 часа", ingredients: ["мясо", "картошка", "морковь", "лук"], steps: "1. Обжарь мясо.\n2. Туши с овощами 1 час." },
      { id: 68, name: "Тефтели", category: "Горячее", time: "40 минут", ingredients: ["фарш", "рис", "лук", "томатная паста"], steps: "1. Смешай фарш.\n2. Слепи шарики.\n3. Туши в соусе." },
      { id: 69, name: "Голубцы", category: "Горячее", time: "1 час", ingredients: ["капуста", "фарш", "рис", "томатная паста"], steps: "1. Заверни фарш в листья.\n2. Обжарь.\n3. Туши 40 минут." },
      { id: 70, name: "Драники", category: "Горячее", time: "20 минут", ingredients: ["картошка", "яйцо", "мука", "масло"], steps: "1. Натри картошку.\n2. Жарь оладьи." },
      { id: 71, name: "Овощное рагу", category: "Горячее", time: "40 минут", ingredients: ["кабачок", "баклажан", "перец", "помидор"], steps: "1. Нарежь овощи.\n2. Туши 25 минут." },
      { id: 72, name: "Пельмени", category: "Горячее", time: "15 минут", ingredients: ["пельмени", "сметана", "зелень"], steps: "1. Вари пельмени.\n2. Подавай со сметаной." },
      { id: 73, name: "Вареники с картошкой", category: "Горячее", time: "20 минут", ingredients: ["вареники", "масло", "лук"], steps: "1. Вари вареники.\n2. Обжарь лук.\n3. Подавай." },
      { id: 74, name: "Куриные крылья в медовом соусе", category: "Горячее", time: "50 минут", ingredients: ["крылья", "мед", "соевый соус", "чеснок"], steps: "1. Смешай соус.\n2. Обмажь крылья.\n3. Запекай 40 минут." },
      { id: 75, name: "Стейк из свинины", category: "Горячее", time: "20 минут", ingredients: ["свинина", "соль", "перец", "масло"], steps: "1. Отбей мясо.\n2. Обжарь по 5 минут." },

      // ВЫПЕЧКА (10)
      { id: 76, name: "Шарлотка", category: "Выпечка", time: "50 минут", ingredients: ["яблоки", "мука", "яйца", "сахар"], steps: "1. Взбей яйца.\n2. Добавь муку.\n3. Запекай 40 минут." },
      { id: 77, name: "Банановый хлеб", category: "Выпечка", time: "1 час", ingredients: ["бананы", "мука", "яйца", "сахар"], steps: "1. Разомни бананы.\n2. Смешай.\n3. Запекай 50 минут." },
      { id: 78, name: "Шоколадный брауни", category: "Выпечка", time: "40 минут", ingredients: ["шоколад", "масло", "сахар", "яйца"], steps: "1. Растопи шоколад.\n2. Смешай.\n3. Запекай 25 минут." },
      { id: 79, name: "Печенье овсяное", category: "Выпечка", time: "30 минут", ingredients: ["овсянка", "мука", "масло", "сахар"], steps: "1. Смешай.\n2. Сформируй печенья.\n3. Запекай 15 минут." },
      { id: 80, name: "Блинный торт", category: "Выпечка", time: "40 минут", ingredients: ["блины", "сметана", "сахар", "банан"], steps: "1. Испеки блины.\n2. Промажь кремом." },
      { id: 83, name: "Яблочный пирог", category: "Выпечка", time: "1 час", ingredients: ["мука", "масло", "сахар", "яблоки"], steps: "1. Замеси тесто.\n2. Выложи яблоки.\n3. Запекай 40 минут." },
      { id: 84, name: "Медовик", category: "Выпечка", time: "1.5 часа", ingredients: ["мед", "мука", "яйца", "сахар"], steps: "1. Испеки коржи.\n2. Промажь кремом." },
      { id: 85, name: "Пончики", category: "Выпечка", time: "40 минут", ingredients: ["мука", "дрожжи", "молоко", "сахар"], steps: "1. Замеси тесто.\n2. Обжарь во фритюре." },
      { id: 86, name: "Кекс", category: "Выпечка", time: "45 минут", ingredients: ["мука", "масло", "сахар", "яйца"], steps: "1. Взбей масло с сахаром.\n2. Добавь муку.\n3. Запекай 40 минут." },
      { id: 89, name: "Круассаны", category: "Выпечка", time: "1 час", ingredients: ["слоеное тесто", "шоколад"], steps: "1. Нарежь тесто.\n2. Сверни с шоколадом.\n3. Запекай 20 минут." },

      // ДЕСЕРТЫ (10)
      { id: 201, name: "Тирамису", category: "Десерты", time: "30 минут + холод", ingredients: ["печенье савоярди", "кофе", "маскарпоне", "сахар"], steps: "1. Обмакни печенье в кофе.\n2. Взбей маскарпоне с сахаром.\n3. Выложи слоями и охлади 4 часа." },
      { id: 202, name: "Панна котта", category: "Десерты", time: "20 минут + холод", ingredients: ["сливки", "сахар", "желатин", "ваниль"], steps: "1. Прогрей сливки с сахаром.\n2. Добавь желатин.\n3. Разлей по формам и охлади." },
      { id: 203, name: "Чизкейк", category: "Десерты", time: "1 час + холод", ingredients: ["печенье", "масло", "творожный сыр", "сахар"], steps: "1. Сделай основу из печенья.\n2. Взбей сыр.\n3. Запекай 50 минут." },
      { id: 204, name: "Фруктовый лед", category: "Десерты", time: "10 минут + заморозка", ingredients: ["сок", "фрукты"], steps: "1. Нарежь фрукты.\n2. Залей соком.\n3. Заморозь." },
      { id: 205, name: "Шоколадный мусс", category: "Десерты", time: "20 минут + холод", ingredients: ["шоколад", "сливки", "сахар", "яйца"], steps: "1. Растопи шоколад.\n2. Взбей сливки.\n3. Смешай и охлади." },
      { id: 206, name: "Желе из ягод", category: "Десерты", time: "15 минут + холод", ingredients: ["ягоды", "желатин", "сахар", "вода"], steps: "1. Замочи желатин.\n2. Смешай с ягодами.\n3. Охлади." },
      { id: 207, name: "Мороженое домашнее", category: "Десерты", time: "30 минут + заморозка", ingredients: ["сливки", "молоко", "сахар", "ваниль"], steps: "1. Взбей сливки.\n2. Смешай.\n3. Заморозь." },
      { id: 208, name: "Печеные яблоки", category: "Десерты", time: "30 минут", ingredients: ["яблоки", "мед", "орехи", "корица"], steps: "1. Вырежи сердцевину.\n2. Добавь мед и орехи.\n3. Запекай 20 минут." },
      { id: 209, name: "Шарлотка с грушами", category: "Десерты", time: "50 минут", ingredients: ["груши", "мука", "яйца", "сахар"], steps: "1. Взбей яйца.\n2. Добавь груши.\n3. Запекай 40 минут." },
      { id: 210, name: "Крем-брюле", category: "Десерты", time: "40 минут + холод", ingredients: ["сливки", "желтки", "сахар", "ваниль"], steps: "1. Взбей желтки с сахаром.\n2. Добавь сливки.\n3. Запекай и охлади." },

      // ПЕРЕКУСЫ (10)
      { id: 91, name: "Сэндвич с курицей", category: "Перекусы", time: "5 минут", ingredients: ["хлеб", "курица", "огурец", "майонез"], steps: "1. Нарежь курицу.\n2. Положи на хлеб.\n3. Смажь майонезом." },
      { id: 92, name: "Тост с авокадо", category: "Перекусы", time: "5 минут", ingredients: ["хлеб", "авокадо", "соль", "лимон"], steps: "1. Подсуши хлеб.\n2. Разомни авокадо.\n3. Намажь." },
      { id: 93, name: "Йогурт с ягодами", category: "Перекусы", time: "3 минуты", ingredients: ["йогурт", "ягоды", "мед"], steps: "1. Смешай.\n2. Добавь мед." },
      { id: 94, name: "Банановый смузи", category: "Перекусы", time: "5 минут", ingredients: ["банан", "молоко", "мед"], steps: "1. Взбей в блендере." },
      { id: 95, name: "Орехи с медом", category: "Перекусы", time: "5 минут", ingredients: ["орехи", "мед"], steps: "1. Обжарь орехи.\n2. Смешай с медом." },
      { id: 96, name: "Хумус", category: "Перекусы", time: "10 минут", ingredients: ["нут", "тахини", "чеснок", "лимон"], steps: "1. Пробей нут.\n2. Добавь специи." },
      { id: 97, name: "Сырные шарики", category: "Перекусы", time: "15 минут", ingredients: ["сыр", "яйцо", "мука", "панировка"], steps: "1. Натри сыр.\n2. Обжарь." },
      { id: 98, name: "Кукурузные палочки", category: "Перекусы", time: "20 минут", ingredients: ["кукурузная мука", "вода", "соль", "масло"], steps: "1. Замеси тесто.\n2. Обжарь." },
      { id: 99, name: "Попкорн", category: "Перекусы", time: "5 минут", ingredients: ["кукуруза", "масло", "соль"], steps: "1. Растопи масло.\n2. Высыпь кукурузу.\n3. Жарь." },
      { id: 100, name: "Чипсы из лаваша", category: "Перекусы", time: "10 минут", ingredients: ["лаваш", "масло", "специи"], steps: "1. Нарежь лаваш.\n2. Запекай 5 минут." },

      // НАПИТКИ (10)
      { id: 101, name: "Какао", category: "Напитки", time: "5 минут", ingredients: ["молоко", "какао", "сахар"], steps: "1. Прогрей молоко.\n2. Добавь какао." },
      { id: 102, name: "Компот из яблок", category: "Напитки", time: "20 минут", ingredients: ["яблоки", "сахар", "вода"], steps: "1. Нарежь яблоки.\n2. Вари 15 минут." },
      { id: 103, name: "Лимонад", category: "Напитки", time: "10 минут", ingredients: ["лимон", "вода", "сахар", "мята"], steps: "1. Выжми лимон.\n2. Смешай." },
      { id: 104, name: "Молочный коктейль", category: "Напитки", time: "5 минут", ingredients: ["молоко", "мороженое", "сироп"], steps: "1. Взбей в блендере." },
      { id: 105, name: "Чай с облепихой", category: "Напитки", time: "10 минут", ingredients: ["облепиха", "мед", "вода"], steps: "1. Разомни облепиху.\n2. Залей водой." },
      { id: 106, name: "Смузи из шпината", category: "Напитки", time: "5 минут", ingredients: ["шпинат", "банан", "яблоко", "вода"], steps: "1. Взбей в блендере." },
      { id: 107, name: "Глинтвейн безалкогольный", category: "Напитки", time: "15 минут", ingredients: ["сок", "апельсин", "корица", "гвоздика"], steps: "1. Прогрей сок.\n2. Добавь специи." },
      { id: 108, name: "Домашний квас", category: "Напитки", time: "2 дня", ingredients: ["хлеб", "вода", "сахар", "дрожжи"], steps: "1. Залей сухари.\n2. Настаивай 2 дня." },
      { id: 109, name: "Кофе по-ирландски", category: "Напитки", time: "10 минут", ingredients: ["кофе", "сливки", "сахар"], steps: "1. Свари кофе.\n2. Добавь сливки." },
      { id: 110, name: "Бабл-ти", category: "Напитки", time: "20 минут", ingredients: ["чай", "молоко", "тапиока", "сироп"], steps: "1. Свари тапиоку.\n2. Смешай с чаем." },

      // СОУСЫ (10)
      { id: 111, name: "Томатный соус", category: "Соусы", time: "15 минут", ingredients: ["помидоры", "чеснок", "базилик", "масло"], steps: "1. Обжарь чеснок.\n2. Добавь помидоры." },
      { id: 112, name: "Сырный соус", category: "Соусы", time: "10 минут", ingredients: ["сыр", "молоко", "мука", "масло"], steps: "1. Обжарь муку.\n2. Добавь молоко и сыр." },
      { id: 113, name: "Майонез домашний", category: "Соусы", time: "5 минут", ingredients: ["яйцо", "масло", "горчица", "лимон"], steps: "1. Взбей яйцо.\n2. Добавь масло." },
      { id: 114, name: "Песто", category: "Соусы", time: "10 минут", ingredients: ["базилик", "орехи", "чеснок", "масло"], steps: "1. Пробей в блендере." },
      { id: 115, name: "Соус тартар", category: "Соусы", time: "10 минут", ingredients: ["майонез", "огурцы", "каперсы", "зелень"], steps: "1. Нарежь огурцы.\n2. Смешай с майонезом." },
      { id: 116, name: "Бешамель", category: "Соусы", time: "15 минут", ingredients: ["молоко", "мука", "масло", "орех"], steps: "1. Обжарь муку.\n2. Влей молоко." },
      { id: 117, name: "Сальса", category: "Соусы", time: "10 минут", ingredients: ["помидоры", "лук", "чили", "кинза"], steps: "1. Нарежь овощи.\n2. Смешай." },
      { id: 118, name: "Гуакамоле", category: "Соусы", time: "10 минут", ingredients: ["авокадо", "лук", "помидор", "лимон"], steps: "1. Разомни авокадо.\n2. Добавь овощи." },
      { id: 119, name: "Ткемали", category: "Соусы", time: "30 минут", ingredients: ["слива", "чеснок", "кинза", "специи"], steps: "1. Свари сливу.\n2. Протри.\n3. Добавь специи." },
      { id: 120, name: "Аджика", category: "Соусы", time: "20 минут", ingredients: ["помидоры", "перец", "чеснок", "хрен"], steps: "1. Прокрути овощи.\n2. Провари 10 минут." },

      // ДОП (60)
      { id: 121, name: "Куриное филе в сливках", category: "Горячее", time: "30 минут", ingredients: ["курица", "сливки", "лук", "масло"], steps: "1. Обжарь курицу.\n2. Залей сливками." },
      { id: 122, name: "Картофельное пюре", category: "Горячее", time: "30 минут", ingredients: ["картошка", "молоко", "масло"], steps: "1. Отвари картошку.\n2. Разомни с молоком." },
      { id: 123, name: "Макароны с курицей", category: "Горячее", time: "30 минут", ingredients: ["макароны", "курица", "сыр"], steps: "1. Отвари макароны.\n2. Смешай с курицей." },
      { id: 124, name: "Тушеная капуста", category: "Горячее", time: "40 минут", ingredients: ["капуста", "морковь", "лук", "томат"], steps: "1. Нашинкуй капусту.\n2. Туши 30 минут." },
      { id: 125, name: "Рыбные котлеты", category: "Горячее", time: "30 минут", ingredients: ["рыба", "лук", "яйцо", "хлеб"], steps: "1. Перекрути рыбу.\n2. Обжарь." },
      { id: 126, name: "Куриный шашлык", category: "Горячее", time: "40 минут", ingredients: ["курица", "кефир", "лук", "специи"], steps: "1. Замаринуй.\n2. Запекай 30 минут." },
      { id: 127, name: "Грибы в сметане", category: "Горячее", time: "25 минут", ingredients: ["грибы", "сметана", "лук"], steps: "1. Обжарь грибы.\n2. Добавь сметану." },
      { id: 128, name: "Оладьи из кабачков", category: "Горячее", time: "20 минут", ingredients: ["кабачок", "яйцо", "мука", "чеснок"], steps: "1. Натри кабачок.\n2. Обжарь." },
      { id: 129, name: "Сырники из творога", category: "Завтраки", time: "20 минут", ingredients: ["творог", "яйцо", "мука"], steps: "1. Смешай.\n2. Обжарь." },
      { id: 130, name: "Гречка по-купечески", category: "Горячее", time: "40 минут", ingredients: ["гречка", "мясо", "морковь", "лук"], steps: "1. Обжарь мясо.\n2. Добавь гречку.\n3. Туши." },
      { id: 131, name: "Куриный бульон", category: "Супы", time: "1 час", ingredients: ["курица", "лук", "морковь", "зелень"], steps: "1. Вари курицу.\n2. Процеди." },
      { id: 132, name: "Свекольник", category: "Супы", time: "40 минут", ingredients: ["свекла", "картошка", "яйцо", "кефир"], steps: "1. Свари овощи.\n2. Залей кефиром." },
      { id: 133, name: "Окрошка", category: "Супы", time: "30 минут", ingredients: ["колбаса", "картошка", "огурец", "квас"], steps: "1. Нарежь ингредиенты.\n2. Залей квасом." },
      { id: 134, name: "Суп-пюре из грибов", category: "Супы", time: "30 минут", ingredients: ["грибы", "картошка", "сливки"], steps: "1. Свари грибы.\n2. Пробей блендером." },
      { id: 135, name: "Салат Крабовый", category: "Салаты", time: "15 минут", ingredients: ["крабовые палочки", "кукуруза", "яйцо"], steps: "1. Нарежь.\n2. Смешай." },
      { id: 136, name: "Салат Мимоза", category: "Салаты", time: "30 минут", ingredients: ["рыба", "картошка", "морковь", "яйцо"], steps: "1. Слоями.\n2. Промажь." },
      { id: 137, name: "Салат Цезарь", category: "Салаты", time: "20 минут", ingredients: ["курица", "салат", "сухарики"], steps: "1. Смешай.\n2. Заправь." },
      { id: 138, name: "Салат Греческий", category: "Салаты", time: "15 минут", ingredients: ["огурец", "помидор", "фета", "оливки"], steps: "1. Нарежь.\n2. Смешай." },
      { id: 139, name: "Картофель по-деревенски", category: "Горячее", time: "40 минут", ingredients: ["картошка", "специи", "масло"], steps: "1. Нарежь.\n2. Запекай." },
      { id: 140, name: "Куриные наггетсы", category: "Горячее", time: "30 минут", ingredients: ["курица", "яйцо", "сухари", "масло"], steps: "1. Обмакни.\n2. Обжарь." },
      { id: 141, name: "Пицца Маргарита", category: "Выпечка", time: "40 минут", ingredients: ["тесто", "томатный соус", "сыр", "базилик"], steps: "1. Раскатай.\n2. Запекай." },
      { id: 142, name: "Пицца Пепперони", category: "Выпечка", time: "40 минут", ingredients: ["тесто", "соус", "сыр", "колбаса"], steps: "1. Раскатай.\n2. Запекай." },
      { id: 143, name: "Бургер", category: "Горячее", time: "30 минут", ingredients: ["булочка", "фарш", "сыр", "салат"], steps: "1. Обжарь котлету.\n2. Собери." },
      { id: 144, name: "Шаурма", category: "Горячее", time: "30 минут", ingredients: ["лаваш", "курица", "капуста", "соус"], steps: "1. Обжарь курицу.\n2. Заверни." },
      { id: 145, name: "Хот-дог", category: "Горячее", time: "15 минут", ingredients: ["булочка", "сосиска", "кетчуп", "горчица"], steps: "1. Свари сосиску.\n2. Собери." },
      { id: 146, name: "Роллы Филадельфия", category: "Горячее", time: "40 минут", ingredients: ["рис", "лосось", "сыр", "нори"], steps: "1. Сверни.\n2. Нарежь." },
      { id: 147, name: "Роллы Калифорния", category: "Горячее", time: "40 минут", ingredients: ["рис", "краб", "авокадо", "икра"], steps: "1. Сверни.\n2. Нарежь." },
      { id: 148, name: "Суши с лососем", category: "Горячее", time: "30 минут", ingredients: ["рис", "лосось", "нори"], steps: "1. Сформируй.\n2. Нарежь." },
      { id: 149, name: "Том Ям", category: "Супы", time: "40 минут", ingredients: ["креветки", "кокосовое молоко", "грибы", "лемонграсс"], steps: "1. Свари бульон.\n2. Добавь креветки." },
      { id: 150, name: "Фо Бо", category: "Супы", time: "1 час", ingredients: ["говядина", "рисовая лапша", "зелень", "специи"], steps: "1. Свари бульон.\n2. Добавь лапшу." },
      { id: 151, name: "Куриный суп с лапшой", category: "Супы", time: "40 минут", ingredients: ["курица", "лапша", "морковь", "лук"], steps: "1. Свари курицу.\n2. Добавь лапшу." },
      { id: 152, name: "Сырный крем-суп", category: "Супы", time: "30 минут", ingredients: ["сыр", "сливки", "картошка"], steps: "1. Свари.\n2. Пробей." },
      { id: 153, name: "Салат с креветками", category: "Салаты", time: "20 минут", ingredients: ["креветки", "авокадо", "салат", "лимон"], steps: "1. Обжарь креветки.\n2. Смешай." },
      { id: 154, name: "Салат Нисуаз", category: "Салаты", time: "30 минут", ingredients: ["тунец", "яйцо", "картошка", "фасоль"], steps: "1. Смешай.\n2. Заправь." },
      { id: 155, name: "Салат Табуле", category: "Салаты", time: "20 минут", ingredients: ["булгур", "петрушка", "помидор", "лимон"], steps: "1. Запарь булгур.\n2. Смешай." },
      { id: 156, name: "Стейк Рибай", category: "Горячее", time: "20 минут", ingredients: ["говядина", "соль", "перец", "масло"], steps: "1. Обжарь.\n2. Дай отдохнуть." },
      { id: 157, name: "Стейк Филе-миньон", category: "Горячее", time: "20 минут", ingredients: ["говядина", "соль", "перец", "масло"], steps: "1. Обжарь.\n2. Дай отдохнуть." },
      { id: 158, name: "Куриные сердечки в сметане", category: "Горячее", time: "30 минут", ingredients: ["сердечки", "сметана", "лук"], steps: "1. Обжарь.\n2. Туши." },
      { id: 159, name: "Печень по-строгановски", category: "Горячее", time: "30 минут", ingredients: ["печень", "сметана", "лук", "мука"], steps: "1. Обжарь печень.\n2. Туши в сметане." },
      { id: 160, name: "Котлеты по-киевски", category: "Горячее", time: "40 минут", ingredients: ["курица", "масло", "яйцо", "сухари"], steps: "1. Заверни масло.\n2. Обжарь." },
      { id: 161, name: "Бефстроганов", category: "Горячее", time: "30 минут", ingredients: ["говядина", "сметана", "лук", "мука"], steps: "1. Обжарь мясо.\n2. Туши в соусе." },
      { id: 162, name: "Плов с бараниной", category: "Горячее", time: "1 час", ingredients: ["баранина", "рис", "морковь", "лук"], steps: "1. Обжарь.\n2. Туши." },
      { id: 163, name: "Лагман", category: "Супы", time: "1 час", ingredients: ["мясо", "лапша", "перец", "помидор"], steps: "1. Свари.\n2. Добавь лапшу." },
      { id: 164, name: "Шурпа", category: "Супы", time: "1.5 часа", ingredients: ["баранина", "картошка", "морковь", "лук"], steps: "1. Свари.\n2. Вари 1 час." },
      { id: 165, name: "Манты", category: "Горячее", time: "1 час", ingredients: ["тесто", "фарш", "лук", "тыква"], steps: "1. Слепи.\n2. Готовь на пару." },
      { id: 166, name: "Хинкали", category: "Горячее", time: "1 час", ingredients: ["тесто", "фарш", "лук", "специи"], steps: "1. Слепи.\n2. Свари." },
      { id: 167, name: "Чебуреки", category: "Горячее", time: "40 минут", ingredients: ["тесто", "фарш", "лук", "вода"], steps: "1. Слепи.\n2. Обжарь." },
      { id: 168, name: "Блины с мясом", category: "Горячее", time: "40 минут", ingredients: ["блины", "фарш", "лук"], steps: "1. Обжарь фарш.\n2. Заверни." },
      { id: 169, name: "Блины с творогом", category: "Десерты", time: "30 минут", ingredients: ["блины", "творог", "сахар", "ваниль"], steps: "1. Смешай творог.\n2. Заверни." },
      { id: 170, name: "Оладьи", category: "Завтраки", time: "20 минут", ingredients: ["кефир", "мука", "яйцо", "сахар"], steps: "1. Замеси тесто.\n2. Обжарь." },
      { id: 171, name: "Вафли", category: "Десерты", time: "20 минут", ingredients: ["мука", "молоко", "яйцо", "масло"], steps: "1. Замеси тесто.\n2. Выпекай." },
      { id: 172, name: "Мороженое пломбир", category: "Десерты", time: "30 минут + заморозка", ingredients: ["сливки", "молоко", "желтки", "сахар"], steps: "1. Смешай.\n2. Заморозь." },
      { id: 173, name: "Эклеры", category: "Десерты", time: "1 час", ingredients: ["мука", "масло", "яйцо", "крем"], steps: "1. Завари тесто.\n2. Запекай.\n3. Наполни." },
      { id: 174, name: "Наполеон", category: "Десерты", time: "2 часа", ingredients: ["тесто", "крем", "масло", "мука"], steps: "1. Испеки коржи.\n2. Промажь." },
      { id: 175, name: "Павлова", category: "Десерты", time: "1 час", ingredients: ["белки", "сахар", "сливки", "ягоды"], steps: "1. Взбей белки.\n2. Запекай.\n3. Укрась." },
      { id: 176, name: "Профитроли", category: "Десерты", time: "50 минут", ingredients: ["мука", "масло", "яйцо", "крем"], steps: "1. Завари тесто.\n2. Запекай.\n3. Наполни." },
      { id: 177, name: "Фондан", category: "Десерты", time: "20 минут", ingredients: ["шоколад", "масло", "яйцо", "мука"], steps: "1. Смешай.\n2. Запекай 10 минут." },
      { id: 178, name: "Брауни", category: "Десерты", time: "40 минут", ingredients: ["шоколад", "масло", "сахар", "яйцо"], steps: "1. Растопи.\n2. Запекай." },
      { id: 179, name: "Чизкейк Нью-Йорк", category: "Десерты", time: "1.5 часа", ingredients: ["сыр", "печенье", "сахар", "яйцо"], steps: "1. Сделай основу.\n2. Запекай." },
      { id: 180, name: "Тарт с ягодами", category: "Десерты", time: "1 час", ingredients: ["тесто", "ягоды", "крем", "желатин"], steps: "1. Испеки основу.\n2. Наполни." }
    ];

    let activeCategory = "Все";
    let favorites = JSON.parse(localStorage.getItem('favorites')) || [];
    let userName = localStorage.getItem('userName') || "Гость";
    let comments = JSON.parse(localStorage.getItem('comments')) || {};
    let currentRecipeIdForComment = null;
    let currentTheme = localStorage.getItem('theme') || 'dark';

    document.getElementById('total-recipes').innerText = recipes.length;

    function toggleMenu() { document.getElementById('sideMenu').classList.toggle('open'); document.getElementById('overlay').classList.toggle('active'); }

    function applyStyles() {
      if (currentTheme === 'light') document.body.classList.add('light-theme');
      else document.body.classList.remove('light-theme');
      document.getElementById('btn-theme-dark').classList.remove('active');
      document.getElementById('btn-theme-light').classList.remove('active');
      document.getElementById(`btn-theme-${currentTheme}`).classList.add('active');
    }

    function setTheme(theme) { currentTheme = theme; localStorage.setItem('theme', theme); applyStyles(); }

    function switchTab(tabId, btn) {
      document.querySelectorAll('.menu-nav-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.tab-content').forEach(tab => tab.style.display = 'none');
      document.getElementById(`tab-${tabId}`).style.display = 'block';
      if (tabId === 'favs') renderFavorites();
      if (tabId === 'recipes') renderAllRecipes();
      toggleMenu();
    }

    document.getElementById('profile-name').value = userName === "Гость" ? "" : userName;
    function saveProfile() {
      const nameInput = document.getElementById('profile-name').value.trim();
      if (nameInput) {
        userName = nameInput; localStorage.setItem('userName', userName);
        document.getElementById('profile-status').innerText = "Имя сохранено!";
        setTimeout(() => document.getElementById('profile-status').innerText = "", 3000);
      }
    }

    function toggleFavorite(id) {
      if (favorites.includes(id)) favorites = favorites.filter(fId => fId !== id);
      else favorites.push(id);
      localStorage.setItem('favorites', JSON.stringify(favorites));
      if (document.getElementById('tab-main').style.display === 'block') findRecipes();
      if (document.getElementById('tab-favs').style.display === 'block') renderFavorites();
      if (document.getElementById('tab-recipes').style.display === 'block') renderAllRecipes();
    }

    function renderFavorites() {
      const favsDiv = document.getElementById('favs-results');
      if (favorites.length === 0) { favsDiv.innerHTML = '<p class="empty">У вас пока нет избранных рецептов.</p>'; return; }
      const favRecipes = recipes.filter(r => favorites.includes(r.id));
      favsDiv.innerHTML = favRecipes.map(r => createRecipeHTML(r, true)).join('');
    }

    function openComments(id, name) {
      currentRecipeIdForComment = id;
      document.getElementById('comment-modal-title').innerText = "Комментарии к " + name;
      const recipeComments = comments[id] || [];
      document.getElementById('modal-comments-list').innerHTML = recipeComments.length 
        ? recipeComments.map(c => `<div class="comment-item"><strong>${c.user}</strong>${c.text}</div>`).join('')
        : '<p style="color:var(--text-muted); text-align:center;">Пока нет комментариев.</p>';
      document.getElementById('commentsModal').style.display = 'flex';
      document.getElementById('new-comment-input').value = "";
    }

    function addComment() {
      const text = document.getElementById('new-comment-input').value.trim();
      if (!text) return;
      if (!comments[currentRecipeIdForComment]) comments[currentRecipeIdForComment] = [];
      comments[currentRecipeIdForComment].push({ user: userName, text: text });
      localStorage.setItem('comments', JSON.stringify(comments));
      openComments(currentRecipeIdForComment, "рецепту");
      document.getElementById('new-comment-input').value = "";
    }

    function closeModal(id) { document.getElementById(id).style.display = 'none'; }

    function createRecipeHTML(recipe, isFavTab = false) {
      const isFav = favorites.includes(recipe.id);
      return `
        <div class="recipe">
          <span class="category-tag">${recipe.category} · ⏱ ${recipe.time}</span>
          <h3>${recipe.name}</h3>
          <p><strong>Нужно:</strong> ${recipe.ingredients.join(", ")}</p>
          <p style="margin-top: 10px;"><strong>Как готовить:</strong>\n${recipe.steps}</p>
          <div class="card-actions">
            <button class="action-btn ${isFav ? 'fav-active' : ''}" onclick="toggleFavorite(${recipe.id})">
              ${isFav ? '★ В избранном' : '☆ В избранное'}
            </button>
            <button class="action-btn" onclick="openComments(${recipe.id}, '${recipe.name}')">
              💬 Комментарии (${comments[recipe.id] ? comments[recipe.id].length : 0})
            </button>
          </div>
        </div>
      `;
    }

    function renderCategories() {
      const cats = ["Все", ...new Set(recipes.map(r => r.category))];
      const container = document.getElementById("categories");
      container.innerHTML = cats.map(cat => `<div class="category ${cat === activeCategory ? 'active' : ''}" onclick="setCategory('${cat}')">${cat}</div>`).join("");
    }

    function setCategory(cat) { activeCategory = cat; renderCategories(); renderAllRecipes(); }

    function renderAllRecipes() {
      const allDiv = document.getElementById("all-recipes");
      let html = "", found = false;
      recipes.forEach(recipe => {
        if (activeCategory !== "Все" && recipe.category !== activeCategory) return;
        html += createRecipeHTML(recipe, true);
        found = true;
      });
      allDiv.innerHTML = found ? html : '<p class="empty">В этой категории пока нет рецептов.</p>';
    }

    function findRecipes() {
      const input = document.getElementById("input").value.toLowerCase();
      const userProducts = input.split(",").map(p => p.trim()).filter(p => p !== "");
      const resultsDiv = document.getElementById("results");

      if (userProducts.length === 0) {
        resultsDiv.innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
        return;
      }

      let html = "", found = false;
      recipes.forEach(recipe => {
        const missing = recipe.ingredients.filter(
          ing => !userProducts.some(p => ing.includes(p) || p.includes(ing) || (p === "масло" && ing.includes("масло")))
        );
        if (missing.length <= 2) {
          html += createRecipeHTML(recipe, false);
          found = true;
        }
      });
      resultsDiv.innerHTML = found ? html : '<p class="empty">Ничего не нашлось.</p>';
    }

    function randomRecipe() {
      const r = recipes[Math.floor(Math.random() * recipes.length)];
      document.getElementById("results").innerHTML = createRecipeHTML(r, false);
    }

    function resetAll() {
      document.getElementById("input").value = "";
      document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
    }

    applyStyles();
    renderCategories();
    document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
  </script>
</body>
</html>
