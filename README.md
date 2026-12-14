<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Кулинарный помощник</title>
  
  <style>
    /* ===== ПЕРЕМЕННЫЕ ЦВЕТОВ ===== */
    :root {
      --bg-main: #121814;
      --card-bg: #1c241f;
      --accent: #F9F5F4;
      --accent-hover: #e0dcdb;
      --text-main: #e2e8f0;
      --text-muted: #94a3b8;
      --border-color: #2d3a32;
      --btn-text: #121814;
      --menu-bg: #1a221d;
      --menu-border: #2d3a32;
      --shape-stroke: #F9F5F4;
      --shape-glow: rgba(249, 245, 244, 0.8);
    }

    body.light-theme {
      --bg-main: #f8fafc;
      --card-bg: #ffffff;
      --accent: #10b981;
      --accent-hover: #059669;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border-color: #e2e8f0;
      --btn-text: #ffffff;
      --menu-bg: #ffffff;
      --menu-border: #e2e8f0;
      --shape-stroke: #6b21a8;
      --shape-glow: rgba(107, 33, 168, 0.4);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: var(--bg-main);
      min-height: 100vh;
      color: var(--text-main);
      transition: background 0.3s, color 0.3s;
      overflow-x: hidden;
      position: relative;
      display: flex;
      justify-content: center;
    }

    /* ===== ФОНОВЫЕ ФИГУРЫ ===== */
    .bg-shapes {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      z-index: -1; pointer-events: none; overflow: hidden;
    }
    .bg-shapes svg {
      position: absolute; width: 150px; height: 150px; fill: none; 
      stroke: var(--shape-stroke); stroke-width: 2;
      filter: drop-shadow(0 0 8px var(--shape-glow));
      animation: float 15s infinite ease-in-out alternate;
      opacity: 0.6;
    }
    body.light-theme .bg-shapes svg {
      opacity: 0.4;
      filter: drop-shadow(0 0 4px var(--shape-glow));
    }
    .bg-shapes svg:nth-child(1) { top: 10%; left: 5%; animation-delay: 0s; }
    .bg-shapes svg:nth-child(2) { top: 60%; left: 80%; animation-delay: -5s; width: 200px; height: 200px; }
    .bg-shapes svg:nth-child(3) { top: 80%; left: 10%; animation-delay: -10s; }
    .bg-shapes svg:nth-child(4) { top: 20%; left: 75%; animation-delay: -2s; width: 120px; height: 120px; }
    @keyframes float {
      0% { transform: translateY(0) rotate(0deg); }
      100% { transform: translateY(-30px) rotate(15deg); }
    }

    /* ===== КНОПКА ГАМБУРГЕР ===== */
    .menu-toggle {
      position: fixed; top: 20px; right: 20px; z-index: 1001;
      width: 50px; height: 50px; border-radius: 12px;
      background: var(--card-bg); border: 1px solid var(--border-color);
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      cursor: pointer; gap: 5px; transition: 0.3s;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }
    .menu-toggle:hover { transform: scale(1.05); border-color: var(--accent); }
    .menu-toggle span {
      display: block; width: 25px; height: 3px; background: var(--text-main);
      border-radius: 3px; transition: 0.3s;
    }

    /* ===== ВЫЕЗЖАЮЩЕЕ МЕНЮ ===== */
    .overlay {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.6); z-index: 1000;
      opacity: 0; pointer-events: none; transition: opacity 0.3s ease;
    }
    .overlay.active { opacity: 1; pointer-events: auto; }

    .side-menu {
      position: fixed; top: 0; right: -300px; width: 280px; height: 100vh;
      background: var(--menu-bg); border-left: 1px solid var(--menu-border);
      z-index: 1002; transition: right 0.3s ease;
      display: flex; flex-direction: column; padding: 25px;
      box-shadow: -10px 0 30px rgba(0,0,0,0.3);
    }
    .side-menu.open { right: 0; }

    .menu-header {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 30px; padding-bottom: 15px; border-bottom: 1px solid var(--border-color);
    }
    .menu-header h2 { font-size: 20px; color: var(--accent); }
    .menu-close {
      font-size: 28px; cursor: pointer; color: var(--text-muted);
      background: none; border: none; transition: 0.2s;
    }
    .menu-close:hover { color: var(--text-main); }

    .menu-nav-btn {
      display: flex; align-items: center; gap: 15px;
      padding: 15px; border-radius: 10px; background: transparent;
      border: 1px solid transparent; cursor: pointer;
      font-size: 16px; font-weight: 600; color: var(--text-main);
      transition: 0.2s; margin-bottom: 10px; text-align: left; width: 100%;
    }
    .menu-nav-btn:hover { background: var(--border-color); }
    .menu-nav-btn.active {
      background: var(--border-color);
      border-color: var(--accent);
      color: var(--accent);
    }
    .menu-nav-btn .icon { font-size: 20px; }

    /* ===== ОСНОВНОЙ КОНТЕНТ ===== */
    .main-content {
      width: 100%; max-width: 850px; padding: 30px;
      display: flex; flex-direction: column; align-items: center;
      min-height: 100vh;
    }
    .container {
      width: 100%; background: var(--card-bg);
      padding: 30px; border-radius: 16px; border: 1px solid var(--border-color);
      box-shadow: 0 4px 20px rgba(0,0,0,0.1); margin-top: 60px;
      position: relative; z-index: 10;
      transition: background 0.3s, border 0.3s;
    }
    h1 { font-size: 32px; margin-bottom: 10px; text-align: center; color: var(--accent); font-weight: 600; transition: color 0.3s; }
    .subtitle { text-align: center; color: var(--text-muted); font-size: 16px; margin-bottom: 25px; }
    .tab-content { display: none; }
    input {
      width: 100%; padding: 15px; font-size: 16px; background: var(--bg-main);
      color: var(--text-main); border: 1px solid var(--border-color); border-radius: 8px;
      margin-bottom: 15px; outline: none; transition: 0.2s;
    }
    input:focus { border-color: var(--accent); }
    .buttons { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; }
    button.main-btn {
      flex: 1; min-width: 120px; padding: 14px; font-size: 15px; 
      border-radius: 8px; cursor: pointer; font-weight: 600; transition: 0.2s;
      background: var(--bg-main); color: var(--text-main); border: 1px solid var(--border-color);
    }
    button.main-btn:hover { background: var(--border-color); }
    .btn-find { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .btn-find:hover { background: var(--accent-hover); }
    .btn-random { color: var(--accent); border-color: var(--accent); background: transparent; }
    .btn-random:hover { background: rgba(249, 245, 244, 0.1); }
    body.light-theme .btn-random:hover { background: rgba(16, 185, 129, 0.1); }
    .btn-reset { color: var(--text-muted); }
    .btn-reset:hover { background: #ef4444; color: white; border-color: #ef4444; }
    .categories { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 25px; }
    .category {
      padding: 8px 16px; background: transparent; border-radius: 20px; font-size: 14px;
      cursor: pointer; transition: all 0.2s; border: 1px solid var(--border-color);
      color: var(--text-muted); user-select: none;
    }
    .category:hover { border-color: var(--text-main); color: var(--text-main); }
    .category.active { background: var(--accent); color: var(--btn-text); border-color: var(--accent); }
    .recipe {
      background: var(--bg-main); border: 1px solid var(--border-color);
      border-left: 4px solid var(--accent); padding: 20px; margin-bottom: 15px;
      border-radius: 8px; animation: slideIn 0.3s ease;
    }
    body.light-theme .recipe { background: #f8fafc; }
    @keyframes slideIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    .recipe h3 { font-size: 20px; margin-bottom: 10px; color: var(--text-main); padding-right: 40px; }
    .recipe p { font-size: 15px; margin: 8px 0; color: var(--text-main); line-height: 1.6; white-space: pre-line; }
    .missing { color: #ef4444; font-weight: 600; }
    .ok { color: var(--accent); font-weight: 600; }
    body.light-theme .ok { color: #10b981; }
    .empty { text-align: center; color: var(--text-muted); margin-top: 25px; font-size: 16px; }
    .category-tag {
      display: inline-block; background: rgba(148, 163, 184, 0.1); color: var(--text-muted);
      padding: 4px 12px; border-radius: 12px; font-size: 12px; margin-bottom: 10px; font-weight: 600;
    }
    .card-actions { display: flex; gap: 10px; margin-top: 15px; border-top: 1px solid var(--border-color); padding-top: 15px; }
    .action-btn {
      background: transparent; border: 1px solid var(--border-color); border-radius: 6px;
      padding: 8px 14px; cursor: pointer; font-size: 13px; color: var(--text-muted); transition: 0.2s;
    }
    .action-btn:hover { border-color: var(--text-main); color: var(--text-main); }
    .action-btn.fav-active { color: var(--accent); border-color: var(--accent); background: rgba(249, 245, 244, 0.1); }
    body.light-theme .action-btn.fav-active { color: #10b981; border-color: #10b981; background: rgba(16, 185, 129, 0.1); }

    /* Модальные окна */
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 2000; justify-content: center; align-items: center; }
    .modal-content {
      background: var(--card-bg); padding: 25px; border-radius: 12px; width: 90%; max-width: 400px;
      position: relative; animation: slideIn 0.3s ease; border: 1px solid var(--border-color);
      color: var(--text-main); box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .close-btn { position: absolute; top: 15px; right: 15px; font-size: 24px; cursor: pointer; color: var(--text-muted); }
    .close-btn:hover { color: var(--text-main); }
    .comments-list { max-height: 200px; overflow-y: auto; margin-bottom: 15px; }
    .comment-item { background: var(--bg-main); padding: 12px; border-radius: 8px; margin-bottom: 8px; font-size: 14px; border-left: 2px solid var(--accent); }
    .comment-item strong { color: var(--accent); display: block; margin-bottom: 5px; font-size: 12px; }
    body.light-theme .comment-item strong { color: #10b981; }

    /* Оформление */
    .theme-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
    .theme-btn {
      padding: 15px; border-radius: 10px; border: 2px solid var(--border-color); background: var(--bg-main);
      cursor: pointer; font-weight: 600; transition: 0.2s; color: var(--text-main); text-align: center;
    }
    .theme-btn:hover { border-color: var(--text-muted); }
    .theme-btn.active { border-color: var(--accent); color: var(--accent); background: rgba(249, 245, 244, 0.1); }
    body.light-theme .theme-btn.active { background: rgba(16, 185, 129, 0.1); }
    
    /* Поддержка */
    .support-box {
      background: var(--bg-main); border: 1px dashed var(--accent);
      border-radius: 12px; padding: 30px 20px; text-align: center; margin-top: 20px;
    }
    .support-box h2 { color: var(--accent); margin-bottom: 15px; font-size: 24px; }
    .support-box p { color: var(--text-muted); margin-bottom: 20px; font-size: 15px; line-height: 1.5; }
    .heart-icon { font-size: 50px; margin-bottom: 15px; display: block; }
    .support-btn {
      display: inline-block; background: var(--accent); color: var(--btn-text);
      padding: 14px 30px; border-radius: 10px; text-decoration: none; font-weight: bold;
      font-size: 16px; transition: 0.2s; border: none; cursor: pointer;
    }
    .support-btn:hover { background: var(--accent-hover); transform: translateY(-2px); }
    
    /* QR-код */
    .qr-box {
      width: 180px; height: 180px; background: white; margin: 20px auto;
      border-radius: 12px; display: flex; justify-content: center; align-items: center;
      border: 2px solid var(--border-color); padding: 10px;
    }
    .qr-box img { width: 100%; height: 100%; object-fit: contain; }
    
    .footer { text-align: center; margin-top: 30px; padding-top: 20px; border-top: 1px solid var(--border-color); color: var(--text-muted); font-size: 14px; }

    @media (max-width: 600px) {
      .container { padding: 20px; margin-top: 70px; }
      h1 { font-size: 24px; }
      .theme-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- ФОН (Фигуры) -->
  <div class="bg-shapes" id="bgShapes">
    <svg viewBox="0 0 100 100"><path d="M10 40 Q50 80 90 40 Z M50 40 L50 10 M40 15 L60 15"/></svg>
    <svg viewBox="0 0 100 100"><path d="M30 20 L70 20 L60 80 L40 80 Z"/></svg>
    <svg viewBox="0 0 100 100"><circle cx="40" cy="50" r="30"/><path d="M70 50 L95 50"/></svg>
    <svg viewBox="0 0 100 100"><path d="M40 10 L40 40 M50 10 L50 40 M60 10 L60 40 M40 40 Q50 60 60 40 M50 40 L50 90"/></svg>
  </div>

  <!-- КНОПКА ГАМБУРГЕР -->
  <div class="menu-toggle" onclick="toggleMenu()">
    <span></span><span></span><span></span>
  </div>

  <!-- ЗАТЕМНЕНИЕ ФОНА -->
  <div class="overlay" id="overlay" onclick="toggleMenu()"></div>

  <!-- ВЫЕЗЖАЮЩЕЕ МЕНЮ СПРАВА -->
  <div class="side-menu" id="sideMenu">
    <div class="menu-header">
      <h2>🍳 Меню</h2>
      <button class="menu-close" onclick="toggleMenu()">&times;</button>
    </div>
    <button class="menu-nav-btn active" onclick="switchTab('main', this)"><span class="icon">🏠</span> Главная</button>
    <button class="menu-nav-btn" onclick="switchTab('favs', this)"><span class="icon">⭐</span> Избранное</button>
    <button class="menu-nav-btn" onclick="switchTab('profile', this)"><span class="icon">👤</span> Профиль</button>
    <button class="menu-nav-btn" onclick="switchTab('theme', this)"><span class="icon">🎨</span> Оформление</button>
    <button class="menu-nav-btn" onclick="switchTab('support', this)"><span class="icon">❤️</span> Поддержать</button>
  </div>

  <!-- ОСНОВНОЙ КОНТЕНТ -->
  <div class="main-content">
    <div class="container">
      
      <!-- Вкладка Главная -->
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

      <!-- Вкладка Избранное -->
      <div id="tab-favs" class="tab-content">
        <h1>⭐ Избранное</h1>
        <div id="favs-results"></div>
      </div>

      <!-- Вкладка Профиль -->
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

      <!-- Вкладка Оформление -->
      <div id="tab-theme" class="tab-content">
        <h1>🎨 Оформление</h1>
        <h3 style="margin-bottom: 15px; color: var(--text-main);">Тема:</h3>
        <div class="theme-grid">
          <button class="theme-btn active" id="btn-theme-dark" onclick="setTheme('dark')">🌙 Темная</button>
          <button class="theme-btn" id="btn-theme-light" onclick="setTheme('light')">☀️ Светлая</button>
        </div>
      </div>

      <!-- Вкладка Поддержать -->
      <div id="tab-support" class="tab-content">
        <h1>❤️ Поддержать проект</h1>
        <div class="support-box">
          <span class="heart-icon">❤️</span>
          <h2>Спасибо, что пользуешься сайтом!</h2>
          <p>Если проект тебе помог и ты хочешь поддержать его развитие, можешь сделать небольшой донат. Любая сумма — это мотивация делать сайт ещё лучше!</p>
          
          <!-- QR-КОД ВНУТРИ (картинка-заглушка для примера, вставь свою картинку) -->
          <div class="qr-box">
            <!-- ВАЖНО: Чтобы вставить свою картинку QR, замени src на путь к ней, например "qr.png" -->
            <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://boosty.to/cookinghelper/donate" alt="QR-код для доната">
          </div>

          <button class="support-btn" onclick="window.open('https://boosty.to/cookinghelper/donate', '_blank')">💸 Поддержать</button>
          <p style="margin-top: 15px; font-size: 12px; color: var(--text-muted);">Нажимая на кнопку, ты переходишь на страницу сбора донатов.</p>
        </div>
      </div>

      <div class="footer"><p>Смотри и пробуй</p></div>
    </div>
  </div>

  <!-- Модальное окно комментариев -->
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
    // ===== БАЗА РЕЦЕПТОВ (130 штук) =====
    const recipes = [
      { id: 1, name: "Омлет", category: "Завтраки", time: "10 минут", ingredients: ["2 яйца", "50 мл молока", "соль", "сливочное масло"], steps: "1. Взбей 2 яйца с 50 мл молока и щепоткой соли до однородной массы.\n2. Разогрей сковороду на среднем огне, растопи 10 г сливочного масла.\n3. Вылей яичную смесь, накрой крышкой и жарь 3-4 минуты, не перемешивая." },
      { id: 2, name: "Яичница с помидорами", category: "Завтраки", time: "10 минут", ingredients: ["2 яйца", "1 помидор", "соль", "растительное масло"], steps: "1. Нарежь помидор кубиками и обжарь на разогретом растительном масле 3 минуты.\n2. Аккуратно вбей 2 яйца, посоли.\n3. Жарь на среднем огне 2-3 минуты, не накрывая крышкой." },
      { id: 3, name: "Сырники", category: "Завтраки", time: "20 минут", ingredients: ["200 г творога", "1 яйцо", "2 ст.л. муки", "1 ст.л. сахара", "растительное масло"], steps: "1. Смешай 200 г творога, 1 яйцо, 1 ст.л. сахара и 2 ст.л. муки.\n2. Слепи сырники средней толщины.\n3. Обжарь на среднем огне по 2-3 минуты с каждой стороны до золотистой корочки." },
      { id: 4, name: "Овсянка с бананом", category: "Завтраки", time: "10 минут", ingredients: ["50 г овсянки", "200 мл молока", "1 банан", "сливочное масло"], steps: "1. Залей 50 г овсянки 200 мл молока и доведи до кипения.\n2. Вари на медленном огне 5-7 минут, постоянно помешивая.\n3. Добавь 10 г сливочного масла и нарезанный банан." },
      { id: 5, name: "Бутерброд с сыром", category: "Завтраки", time: "3 минуты", ingredients: ["2 ломтика хлеба", "50 г сыра", "сливочное масло"], steps: "1. Намажь 2 ломтика хлеба тонким слоем сливочного масла.\n2. Положи сверху ломтик сыра.\n3. Отправь в микроволновку на 30 секунд (или на 1 минуту), чтобы сыр расплавился." },
      { id: 6, name: "Блины", category: "Завтраки", time: "30 минут", ingredients: ["200 г муки", "500 мл молока", "2 яйца", "1 ст.л. сахара", "щепотка соли", "растительное масло"], steps: "1. Взбей 2 яйца с 1 ст.л. сахара и щепоткой соли.\n2. Постепенно влей 500 мл молока, добавь 200 г муки и размешай венчиком до однородности (без комочков).\n3. Жарь на разогретой сковороде с небольшим количеством масла по 1-2 минуты с каждой стороны." },
      { id: 7, name: "Панкейки", category: "Завтраки", time: "20 минут", ingredients: ["200 г муки", "200 мл молока", "2 яйца", "1 ст.л. сахара", "1 ч.л. разрыхлителя"], steps: "1. Смешай 200 г муки, 1 ч.л. разрыхлителя, 1 ст.л. сахара и щепотку соли.\n2. Вбей 2 яйца, влей 200 мл молока и перемешай до густоты сметаны.\n3. Жарь на среднем огне по 2 минуты с каждой стороны до появления пузырьков." },
      { id: 8, name: "Гренки", category: "Завтраки", time: "10 минут", ingredients: ["2 ломтика хлеба", "1 яйцо", "50 мл молока", "растительное масло"], steps: "1. Взбей 1 яйцо с 50 мл молока в широкой тарелке.\n2. Обмакни ломтики хлеба в смесь с двух сторон.\n3. Обжарь на разогретом масле по 2 минуты с каждой стороны до золотистой корочки." },
      { id: 9, name: "Тост с авокадо", category: "Завтраки", time: "5 минут", ingredients: ["1 ломтик хлеба", "0.5 авокадо", "соль", "лимон"], steps: "1. Подсуши ломтик хлеба в тостере или на сухой сковороде.\n2. Разомни половину авокадо вилкой, добавь сок лимона и щепотку соли.\n3. Намажь пасту на хлеб." },
      { id: 10, name: "Йогурт с ягодами", category: "Завтраки", time: "3 минуты", ingredients: ["200 г йогурта", "100 г ягод", "1 ст.л. мёда"], steps: "1. Выложи 200 г йогурта в миску.\n2. Добавь 100 г промытых ягод.\n3. Полей 1 ст.л. мёда и аккуратно перемешай." },
      { id: 11, name: "Гречневая каша на молоке", category: "Завтраки", time: "20 минут", ingredients: ["100 г гречки", "200 мл молока", "соль", "сливочное масло"], steps: "1. Промой 100 г гречки и отвари до готовности в воде (около 15 минут).\n2. Добавь 200 мл молока и доведи до кипения.\n3. Сними с огня, добавь 10 г сливочного масла и щепотку соли." },
      { id: 12, name: "Рисовая каша с яблоком", category: "Завтраки", time: "25 минут", ingredients: ["100 г риса", "250 мл молока", "1 яблоко", "сахар"], steps: "1. Промой 100 г риса и вари на молоке на медленном огне 20 минут до мягкости.\n2. Добавь тертое яблоко и 1 ст.л. сахара.\n3. Провари еще 2 минуты и сними с огня." },
      { id: 13, name: "Яичный рулет с сыром", category: "Завтраки", time: "15 минут", ingredients: ["3 яйца", "50 г сыра", "50 мл молока", "зелень"], steps: "1. Взбей 3 яйца с 50 мл молока и щепоткой соли.\n2. Вылей смесь на разогретую сковороду с маслом.\n3. Когда низ схватится, посыпь тертым сыром и зеленью, сверни рулетом и жарь еще 1 минуту." },
      { id: 14, name: "Творожная запеканка", category: "Завтраки", time: "40 минут", ingredients: ["500 г творога", "3 яйца", "3 ст.л. манки", "сахар"], steps: "1. Смешай 500 г творога, 3 яйца, 3 ст.л. манки и 3 ст.л. сахара.\n2. Выложи массу в смазанную маслом форму.\n3. Запекай в духовке при 180°C 30-35 минут до румяной корочки." },
      { id: 15, name: "Шакшука", category: "Завтраки", time: "20 минут", ingredients: ["2 яйца", "2 помидора", "1 лук", "перец", "растительное масло"], steps: "1. Обжарь нарезанный лук и болгарский перец на масле 5 минут.\n2. Добавь нарезанные помидоры, туши на среднем огне 5-7 минут.\n3. Сделай в соусе две лунки, вбей яйца, посоли и накрой крышкой на 5 минут." },
      { id: 16, name: "Кукурузная каша", category: "Завтраки", time: "15 минут", ingredients: ["100 г кукурузной крупы", "300 мл молока", "соль", "сливочное масло"], steps: "1. Доведи 300 мл молока до кипения.\n2. Всыпь 100 г кукурузной крупы тонкой струйкой, помешивая.\n3. Вари на медленном огне 10 минут, добавь соль и масло, подавай с медом." },
      { id: 17, name: "Французский тост", category: "Завтраки", time: "10 минут", ingredients: ["хлеб", "2 яйца", "молоко", "сахар", "масло"], steps: "1. Взбей 2 яйца, 50 мл молока и 1 ст.л. сахара.\n2. Обмакни ломтики хлеба в смесь.\n3. Обжарь на сливочном масле по 2 минуты с каждой стороны до карамельной корочки." },
      { id: 18, name: "Смузи-боул", category: "Завтраки", time: "10 минут", ingredients: ["банан", "ягоды", "йогурт", "гранола"], steps: "1. Взбей в блендере 1 банан, 100 г ягод и 150 г йогурта до однородности.\n2. Перелей массу в глубокую миску.\n3. Сверху красиво выложи гранолу, кусочки банана и ягоды." },
      { id: 19, name: "Овсяноблин", category: "Завтраки", time: "10 минут", ingredients: ["2 ст.л. овсянки", "1 яйцо", "молоко", "соль"], steps: "1. Смешай 2 ст.л. овсянки, 1 яйцо и 2 ст.л. молока, дай постоять 5 минут.\n2. Вылей смесь на разогретую сковороду.\n3. Обжарь по 2 минуты с каждой стороны. Подавай с творогом или сыром." },
      { id: 20, name: "Творог с зеленью", category: "Завтраки", time: "5 минут", ingredients: ["200 г творога", "зелень", "соль", "сметана"], steps: "1. Смешай 200 г творога с 2 ст.л. сметаны.\n2. Мелко наруби укроп и петрушку, добавь в творог.\n3. Посоли по вкусу и перемешай." },
      { id: 21, name: "Банан в кляре", category: "Завтраки", time: "15 минут", ingredients: ["1 банан", "1 яйцо", "2 ст.л. муки", "растительное масло"], steps: "1. Нарежь банан кружочками толщиной 1 см.\n2. Обмакни каждый кружок сначала в яйцо, затем в муку.\n3. Обжарь на среднем огне по 2 минуты с каждой стороны до золотистого цвета." },
      { id: 22, name: "Каша из тыквы", category: "Завтраки", time: "30 минут", ingredients: ["300 г тыквы", "100 г риса", "молоко", "сахар"], steps: "1. Нарежь 300 г тыквы небольшими кубиками.\n2. В кастрюле соедини тыкву, 100 г промытого риса и 500 мл молока.\n3. Вари на медленном огне 25 минут, в конце добавь сахар по вкусу." },
      { id: 23, name: "Яйца пашот", category: "Завтраки", time: "10 минут", ingredients: ["2 яйца", "уксус", "соль", "хлеб"], steps: "1. Вскипяти воду в кастрюле, добавь 1 ст.л. уксуса и убавь огонь до минимума.\n2. Аккуратно вбей яйцо в воду, вари 3 минуты.\n3. Достань шумовкой и подавай на поджаренном тосте." },
      { id: 24, name: "Ролл с лососем", category: "Завтраки", time: "10 минут", ingredients: ["лаваш", "лосось", "сливочный сыр", "огурец"], steps: "1. Смажь лист лаваша сливочным сыром.\n2. Выложи тонкие ломтики слабосоленого лосося и полоски огурца.\n3. Сверни плотным рулетом и разрежь пополам." },
      { id: 25, name: "Сырный суп на завтрак", category: "Завтраки", time: "20 минут", ingredients: ["плавленый сыр", "картошка", "морковь", "лук", "гренки"], steps: "1. Отвари нарезанные картошку, морковь и лук до готовности (15 минут).\n2. Добавь 100 г плавленого сыра, помешивай до полного растворения.\n3. Подавай с домашними гренками." },
      // СУПЫ (15)
      { id: 26, name: "Куриный суп", category: "Супы", time: "40 минут", ingredients: ["300 г курицы", "2 картошки", "1 морковь", "1 лук", "соль"], steps: "1. Залей 300 г курицы 1.5 л воды, доведи до кипения и вари 20 минут, снимая пенку.\n2. Добавь нарезанные картошку, морковь и лук.\n3. Вари на среднем огне еще 20 минут, посоли по вкусу." },
      { id: 27, name: "Борщ", category: "Супы", time: "1 час", ingredients: ["1 свёкла", "200 г капусты", "2 картошки", "1 морковь", "1 лук", "300 г мяса"], steps: "1. Свари 300 г мяса в 2 л воды (40 минут).\n2. Добавь нарезанные картошку и капусту, вари 15 минут.\n3. Свёклу натри и потуши отдельно с томатной пастой 10 минут, затем добавь в суп и вари еще 10 минут." },
      { id: 28, name: "Суп из овощей", category: "Супы", time: "35 минут", ingredients: ["2 картошки", "1 морковь", "1 лук", "100 г капусты", "соль"], steps: "1. Нарежь все овощи.\n2. Залей 1.5 л воды, доведи до кипения и вари 25 минут.\n3. Посоли, поперчи и добавь зелень по вкусу." },
      { id: 29, name: "Щи из свежей капусты", category: "Супы", time: "40 минут", ingredients: ["300 г капусты", "2 картошки", "1 морковь", "1 лук", "мясо"], steps: "1. Свари мясо до готовности.\n2. Добавь нарезанную картошку, вари 10 минут.\n3. Добавь нашинкованную капусту и обжаренные лук с морковью, вари еще 15 минут." },
      { id: 30, name: "Рассольник", category: "Супы", time: "50 минут", ingredients: ["соленые огурцы", "перловка", "картошка", "морковь", "лук"], steps: "1. Замочи перловку на 2 часа, затем отвари до полуготовности.\n2. Добавь картошку и вари 15 минут.\n3. Добавь обжаренные овощи и тертые соленые огурцы, вари еще 10 минут." },
      { id: 31, name: "Солянка", category: "Супы", time: "1 час", ingredients: ["колбаса", "сосиски", "лук", "томатная паста", "оливки", "лимон"], steps: "1. Обжарь лук с 2 ст.л. томатной пасты.\n2. Добавь нарезанную колбасу и сосиски, обжарь 5 минут.\n3. Залей 1.5 л бульона, добавь оливки и вари 15 минут. Подавай с лимоном." },
      { id: 32, name: "Грибной суп", category: "Супы", time: "40 минут", ingredients: ["300 г грибов", "2 картошки", "1 лук", "сливки"], steps: "1. Обжарь грибы с луком до золотистого цвета.\n2. Добавь в кастрюлю к картошке, залей водой и вари 20 минут.\n3. В конце влей 100 мл сливок и прогрейте 2 минуты." },
      { id: 33, name: "Тыквенный крем-суп", category: "Супы", time: "30 минут", ingredients: ["500 г тыквы", "1 лук", "сливки", "соль", "масло"], steps: "1. Обжарь лук и нарезанную тыкву 5 минут.\n2. Залей 1 л воды и вари 20 минут до мягкости.\n3. Пробей блендером, добавь сливки, соль и прогрей." },
      { id: 34, name: "Гороховый суп", category: "Супы", time: "1.5 часа", ingredients: ["200 г гороха", "копчености", "картошка", "лук", "морковь"], steps: "1. Замочи горох на ночь.\n2. Вари горох с копченостями на медленном огне 1 час.\n3. Добавь картошку и зажарку (лук+морковь), вари еще 20 минут." },
      { id: 35, name: "Уха", category: "Супы", time: "40 минут", ingredients: ["рыба", "картошка", "лук", "морковь", "лавровый лист"], steps: "1. Свари рыбу 15 минут, затем вынь её.\n2. Добавь нарезанные овощи в бульон, вари 20 минут.\n3. Верни рыбу в кастрюлю, добавь лавровый лист и зелень." },
      { id: 36, name: "Сырный суп", category: "Супы", time: "30 минут", ingredients: ["плавленый сыр", "картошка", "морковь", "лук", "гренки"], steps: "1. Свари овощи до готовности (20 минут).\n2. Добавь плавленый сыр, постоянно помешивая, чтобы он не прилип ко дну.\n3. Подавай с гренками." },
      { id: 37, name: "Фасолевый суп", category: "Супы", time: "1 час", ingredients: ["фасоль", "мясо", "картошка", "морковь", "лук"], steps: "1. Свари мясо и предварительно замоченную фасоль.\n2. Добавь картошку, вари 15 минут.\n3. Добавь зажарку из лука и моркови, вари 10 минут." },
      { id: 38, name: "Крем-суп из брокколи", category: "Супы", time: "25 минут", ingredients: ["брокколи", "картошка", "сливки", "соль"], steps: "1. Свари брокколи и картошку в подсоленной воде 15 минут.\n2. Пробей блендером до однородности.\n3. Добавь 100 мл сливок и прогрейте, не доводя до кипения." },
      { id: 39, name: "Харчо", category: "Супы", time: "1 час", ingredients: ["говядина", "рис", "лук", "чеснок", "томатная паста"], steps: "1. Свари мясо до готовности.\n2. Добавь рис и картошку, вари 15 минут.\n3. Добавь зажарку с томатом, чеснок и специи, вари 5 минут." },
      { id: 40, name: "Суп с фрикадельками", category: "Супы", time: "30 минут", ingredients: ["фарш", "картошка", "морковь", "лук", "зелень"], steps: "1. Слепи небольшие фрикадельки из фарша.\n2. Брось их в кипящую воду, вари 5 минут.\n3. Добавь нарезанные овощи, вари 20 минут, в конце добавь зелень." },
      // САЛАТЫ (15)
      { id: 41, name: "Салат из помидоров", category: "Салаты", time: "5 минут", ingredients: ["2 помидора", "1 огурец", "соль", "растительное масло"], steps: "1. Нарежь помидоры и огурец крупными ломтиками.\n2. Посоли по вкусу.\n3. Заправь 2 ст.л. растительного масла и перемешай." },
      { id: 42, name: "Салат с курицей", category: "Салаты", time: "20 минут", ingredients: ["200 г курицы", "1 огурец", "1 помидор", "сметана"], steps: "1. Отвари куриное филе 20 минут, остуди и нарежь кубиками.\n2. Нарежь овощи.\n3. Смешай всё и заправь сметаной." },
      { id: 43, name: "Витаминный салат", category: "Салаты", time: "10 минут", ingredients: ["200 г капусты", "1 морковь", "масло", "соль"], steps: "1. Нашинкуй капусту тонкой соломкой.\n2. Натри морковь на крупной терке.\n3. Посоли, помни руками, чтобы капуста дала сок, и заправь маслом." },
      { id: 44, name: "Цезарь с курицей", category: "Салаты", time: "25 минут", ingredients: ["курица", "салат айсберг", "сухарики", "сыр пармезан", "соус цезарь"], steps: "1. Обжарь куриное филе и нарежь полосками.\n2. Порви листья салата руками.\n3. Смешай салат, курицу, сухарики, посыпь тертым пармезаном и полей соусом." },
      { id: 45, name: "Греческий салат", category: "Салаты", time: "15 минут", ingredients: ["огурец", "помидор", "перец", "сыр фета", "оливки", "масло"], steps: "1. Нарежь овощи крупными кубиками.\n2. Добавь кубики сыра фета и оливки.\n3. Заправь оливковым маслом и посыпь oregano (по желанию)." },
      { id: 46, name: "Оливье", category: "Салаты", time: "40 минут", ingredients: ["картошка", "морковь", "яйца", "колбаса", "горошек", "майонез"], steps: "1. Отвари картошку, морковь и яйца, остуди и нарежь мелким кубиком.\n2. Нарежь колбасу и соленые огурцы.\n3. Смешай всё с зеленым горошком и заправь майонезом." },
      { id: 47, name: "Винегрет", category: "Салаты", time: "40 минут", ingredients: ["свекла", "картошка", "морковь", "соленый огурец", "масло"], steps: "1. Отвари овощи до готовности, остуди и нарежь кубиками.\n2. Добавь нарезанный соленый огурец.\n3. Заправь растительным маслом." },
      { id: 48, name: "Крабовый салат", category: "Салаты", time: "15 минут", ingredients: ["крабовые палочки", "кукуруза", "яйца", "рис", "майонез"], steps: "1. Отвари рис и яйца, остуди.\n2. Нарежь крабовые палочки и яйца.\n3. Смешай с кукурузой и рисом, заправь майонезом." },
      { id: 49, name: "Мимоза", category: "Салаты", time: "30 минут", ingredients: ["рыбные консервы", "картошка", "морковь", "яйца", "майонез"], steps: "1. Отвари овощи и яйца, натри на терке.\n2. Выложи слоями: рыба, картошка, морковь, белок, желток.\n3. Каждый слой (кроме желтка) промазывай майонезом." },
      { id: 50, name: "Салат из свеклы с чесноком", category: "Салаты", time: "10 минут", ingredients: ["вареная свекла", "чеснок", "майонез", "сыр"], steps: "1. Натри вареную свеклу и сыр на крупной терке.\n2. Добавь измельченный чеснок (1-2 зубчика).\n3. Заправь майонезом и перемешай." },
      { id: 51, name: "Морковь по-корейски", category: "Салаты", time: "20 минут", ingredients: ["морковь", "чеснок", "уксус", "масло", "специи"], steps: "1. Натри морковь на специальной терке для корейской моркови.\n2. Добавь чеснок, специи и 1 ст.л. уксуса.\n3. Залей раскаленным растительным маслом и перемешай, оставь на 2 часа в холодильнике." },
      { id: 52, name: "Салат с тунцом", category: "Салаты", time: "10 минут", ingredients: ["тунец", "яйца", "лук", "майонез"], steps: "1. Отвари яйца и нарежь кубиками.\n2. Разомни тунец вилкой, добавь нарезанный лук.\n3. Смешай с яйцами и заправь майонезом." },
      { id: 53, name: "Фруктовый салат", category: "Салаты", time: "10 минут", ingredients: ["яблоко", "банан", "апельсин", "йогурт"], steps: "1. Нарежь фрукты кубиками.\n2. Заправь натуральным йогуртом.\n3. Аккуратно перемешай." },
      { id: 54, name: "Салат из огурцов", category: "Салаты", time: "5 минут", ingredients: ["огурцы", "укроп", "соль", "сметана"], steps: "1. Нарежь огурцы тонкими кружочками.\n2. Добавь мелко рубленый укроп.\n3. Посоли и заправь сметаной." },
      { id: 55, name: "Салат с фасолью", category: "Салаты", time: "10 минут", ingredients: ["фасоль", "сухарики", "чеснок", "майонез"], steps: "1. Отвари фасоль или используй консервированную.\n2. Смешай фасоль с сухариками и измельченным чесноком.\n3. Заправь майонезом перед подачей." },
      // ГОРЯЧЕЕ (20)
      { id: 56, name: "Паста с сыром", category: "Горячее", time: "15 минут", ingredients: ["макароны", "сыр", "сливочное масло"], steps: "1. Вари 200 г макарон в подсоленной воде согласно инструкции на упаковке.\n2. Слей воду, оставив немного для соуса.\n3. Добавь 20 г сливочного масла и 100 г тертого сыра, перемешай до расплавления." },
      { id: 57, name: "Паста с томатным соусом", category: "Горячее", time: "20 минут", ingredients: ["макароны", "помидоры", "чеснок", "масло"], steps: "1. Обжарь 2 зубчика чеснока на масле 1 минуту.\n2. Добавь нарезанные помидоры, туши 10 минут.\n3. Смешай соус с вареными макаронами и прогрейте 1 минуту." },
      { id: 58, name: "Рис с овощами", category: "Горячее", time: "30 минут", ingredients: ["рис", "морковь", "лук", "масло"], steps: "1. Обжарь нарезанные лук и морковь на масле 5 минут.\n2. Добавь 150 г промытого риса и обжарь 2 минуты.\n3. Залей 300 мл воды, накрой крышкой и вари на медленном огне 20 минут." },
      { id: 59, name: "Гречка с маслом", category: "Горячее", time: "20 минут", ingredients: ["гречка", "масло", "соль"], steps: "1. Промой 150 г гречки.\n2. Залей 300 мл воды, доведи до кипения.\n3. Вари на медленном огне 15 минут под крышкой, затем добавь масло и соль." },
      { id: 60, name: "Плов", category: "Горячее", time: "50 минут", ingredients: ["рис", "мясо", "морковь", "лук", "масло"], steps: "1. Обжарь мясо с луком и морковью на сильном огне 10 минут.\n2. Добавь 200 г промытого риса, разровняй.\n3. Залей 400 мл воды, накрой крышкой и туши на медленном огне 30 минут." },
      { id: 61, name: "Котлеты", category: "Горячее", time: "30 минут", ingredients: ["фарш", "лук", "яйцо", "хлеб", "масло"], steps: "1. Смешай 300 г фарша с луком, яйцом и размоченным в воде хлебом.\n2. Слепи котлеты.\n3. Обжарь на разогретом масле по 4-5 минут с каждой стороны." },
      { id: 62, name: "Курица в духовке", category: "Горячее", time: "45 минут", ingredients: ["курица", "соль", "перец", "масло"], steps: "1. Натри курицу солью, перцем и специями.\n2. Смажь маслом.\n3. Запекай в духовке при 200°C 40 минут (до золотистой корочки)." },
      { id: 63, name: "Картошка жареная", category: "Горячее", time: "25 минут", ingredients: ["картошка", "масло", "соль"], steps: "1. Нарежь картошку соломкой или ломтиками.\n2. Разогрей масло на сковороде.\n3. Жарь на среднем огне 15-20 минут, периодически помешивая, до золотистой корочки." },
      { id: 64, name: "Картошка в духовке", category: "Горячее", time: "35 минут", ingredients: ["картошка", "масло", "специи"], steps: "1. Нарежь картошку ломтиками.\n2. Смешай с маслом, солью и специями.\n3. Выложи на противень и запекай при 200°C 30 минут." },
      { id: 65, name: "Рыба в духовке", category: "Горячее", time: "30 минут", ingredients: ["рыба", "лимон", "соль", "масло"], steps: "1. Сбрызни рыбу лимонным соком.\n2. Посоли и смажь маслом.\n3. Запекай при 180°C 25 минут до готовности." },
      { id: 66, name: "Макароны по-флотски", category: "Горячее", time: "25 минут", ingredients: ["макароны", "фарш", "лук", "масло"], steps: "1. Обжарь фарш с луком на масле до готовности (15 минут).\n2. Свари макароны.\n3. Смешай макароны с фаршем и прогрейте 2 минуты." },
      { id: 67, name: "Жаркое", category: "Горячее", time: "1.5 часа", ingredients: ["мясо", "картошка", "морковь", "лук"], steps: "1. Обжарь мясо до корочки.\n2. Добавь нарезанные овощи.\n3. Залей водой, чтобы покрывала продукты, и туши в казане на медленном огне 1 час." },
      { id: 68, name: "Тефтели", category: "Горячее", time: "40 минут", ingredients: ["фарш", "рис", "лук", "томатная паста"], steps: "1. Смешай фарш с отварным рисом и луком.\n2. Слепи шарики.\n3. Туши в томатном соусе (паста+вода) 20 минут под крышкой." },
      { id: 69, name: "Голубцы", category: "Горячее", time: "1 час", ingredients: ["капуста", "фарш", "рис", "томатная паста"], steps: "1. Отвари капустные листья до мягкости.\n2. Заверни фарш с рисом в листья.\n3. Обжарь и туши в соусе 40 минут." },
      { id: 70, name: "Драники", category: "Горячее", time: "20 минут", ingredients: ["картошка", "яйцо", "мука", "масло"], steps: "1. Натри картошку на мелкой терке, отожми сок.\n2. Добавь яйцо и 2 ст.л. муки.\n3. Жарь оладьи на разогретом масле по 3 минуты с каждой стороны." },
      { id: 71, name: "Овощное рагу", category: "Горячее", time: "40 минут", ingredients: ["кабачок", "баклажан", "перец", "помидор", "морковь"], steps: "1. Нарежь овощи кубиками.\n2. Обжарь лук и морковь, затем добавь остальные овощи.\n3. Туши на медленном огне 25 минут." },
      { id: 72, name: "Пельмени", category: "Горячее", time: "15 минут", ingredients: ["пельмени", "сметана", "зелень"], steps: "1. Доведи воду до кипения, посоли.\n2. Брось пельмени и вари 5 минут после всплытия.\n3. Подавай со сметаной и зеленью." },
      { id: 73, name: "Вареники с картошкой", category: "Горячее", time: "20 минут", ingredients: ["вареники", "масло", "лук"], steps: "1. Вари вареники в подсоленной воде 3-4 минуты после всплытия.\n2. Обжарь лук до золотистого цвета.\n3. Подавай вареники с луком и маслом." },
      { id: 74, name: "Куриные крылья в медовом соусе", category: "Горячее", time: "50 минут", ingredients: ["крылья", "мед", "соевый соус", "чеснок"], steps: "1. Смешай 2 ст.л. меда, 3 ст.л. соевого соуса и измельченный чеснок.\n2. Обмажь крылья соусом.\n3. Запекай при 200°C 40 минут, периодически поливая соусом." },
      { id: 75, name: "Стейк из свинины", category: "Горячее", time: "20 минут", ingredients: ["свинина", "соль", "перец", "масло"], steps: "1. Отбей кусок свинины.\n2. Посоли и поперчи.\n3. Обжарь на раскаленной сковороде по 5 минут с каждой стороны." },
      // ВЫПЕЧКА (15)
      { id: 76, name: "Шарлотка", category: "Выпечка", time: "50 минут", ingredients: ["яблоки", "мука", "яйца", "сахар"], steps: "1. Взбей 3 яйца с 150 г сахара до пышной пены.\n2. Аккуратно вмешай 200 г муки.\n3. Выложи нарезанные яблоки в форму, залей тестом и запекай 40 минут при 180°C." },
      { id: 77, name: "Банановый хлеб", category: "Выпечка", time: "1 час", ingredients: ["бананы", "мука", "яйца", "сахар", "масло"], steps: "1. Разомни 3 спелых банана вилкой.\n2. Смешай с 2 яйцами, 100 г сахара, 100 г растопленного масла и 200 г муки.\n3. Запекай в форме 50 минут при 180°C." },
      { id: 78, name: "Шоколадный брауни", category: "Выпечка", time: "40 минут", ingredients: ["шоколад", "масло", "сахар", "яйца", "мука"], steps: "1. Растопи 100 г шоколада со 100 г масла.\n2. Смешай с 150 г сахара и 2 яйцами, затем добавь 100 г муки.\n3. Вылей в форму и запекай 25 минут при 180°C." },
      { id: 79, name: "Печенье овсяное", category: "Выпечка", time: "30 минут", ingredients: ["овсянка", "мука", "масло", "сахар", "яйцо"], steps: "1. Смешай 100 г овсянки, 100 г муки, 100 г мягкого масла, 50 г сахара и 1 яйцо.\n2. Сформируй печенья.\n3. Запекай 15 минут при 180°C." },
      { id: 80, name: "Блинный торт", category: "Выпечка", time: "40 минут", ingredients: ["блины", "сметана", "сахар", "банан"], steps: "1. Испеки блины по основному рецепту.\n2. Взбей сметану с сахаром.\n3. Промажь блины кремом, перекладывая кусочками банана." },
      { id: 81, name: "Тирамису", category: "Выпечка", time: "30 минут + холодильник", ingredients: ["печенье савоярди", "кофе", "маскарпоне", "сахар"], steps: "1. Свари кофе и остуди, обмакни в него печенье.\n2. Взбей 250 г маскарпоне с 100 г сахара.\n3. Выложи слоями печенье и крем, убери в холодильник на 4 часа." },
      { id: 82, name: "Панна котта", category: "Выпечка", time: "20 минут + холод", ingredients: ["сливки", "сахар", "желатин", "ваниль"], steps: "1. Прогрей 500 мл сливок с 100 г сахара, не кипяти.\n2. Добавь замоченный желатин (10 г), размешай до растворения.\n3. Разлей по формам и охлади 4 часа." },
      { id: 83, name: "Яблочный пирог", category: "Выпечка", time: "1 час", ingredients: ["мука", "масло", "сахар", "яблоки", "яйца"], steps: "1. Замеси песочное тесто (200 г муки, 100 г масла, 50 г сахара, 1 яйцо).\n2. Выложи нарезанные яблоки на тесто.\n3. Запекай 40 минут при 180°C." },
      { id: 84, name: "Медовик", category: "Выпечка", time: "1.5 часа", ingredients: ["мед", "мука", "яйца", "сахар", "сметана"], steps: "1. Замеси медовое тесто и испеки 6-8 коржей.\n2. Взбей сметану с сахаром.\n3. Промажь коржи и оставь торт пропитаться на 4 часа." },
      { id: 85, name: "Пончики", category: "Выпечка", time: "40 минут", ingredients: ["мука", "дрожжи", "молоко", "сахар", "масло"], steps: "1. Замеси дрожжевое тесто и дай ему подойти (1 час).\n2. Сформируй пончики и обжарь во фритюре.\n3. Посыпь сахарной пудрой." },
      { id: 86, name: "Кекс", category: "Выпечка", time: "45 минут", ingredients: ["мука", "масло", "сахар", "яйца", "изюм"], steps: "1. Взбей 100 г мягкого масла со 100 г сахара, добавь 2 яйца.\n2. Вмешай 200 г муки и 100 г изюма.\n3. Запекай в форме 40 минут при 180°C." },
      { id: 87, name: "Чизкейк", category: "Выпечка", time: "1 час + холод", ingredients: ["печенье", "масло", "творожный сыр", "сахар", "яйца"], steps: "1. Измельчи 200 г печенья, смешай с 100 г растопленного масла, утрамбуй в форму.\n2. Взбей 500 г сыра с 150 г сахара и 3 яйцами, вылей на основу.\n3. Запекай 50 минут при 160°C, охлади в духовке." },
      { id: 88, name: "Профитроли", category: "Выпечка", time: "50 минут", ingredients: ["мука", "масло", "вода", "яйца"], steps: "1. Завари тесто: вскипяти 100 мл воды с 50 г масла, всыпь 100 г муки, провари 2 минуты.\n2. Вмешай 2 яйца, выложи шарики на противень.\n3. Запекай 30 минут при 200°C, наполни кремом." },
      { id: 89, name: "Круассаны", category: "Выпечка", time: "1 час", ingredients: ["слоеное тесто", "шоколад"], steps: "1. Разрежь слоеное тесто на треугольники.\n2. Положи на широкую часть кусочек шоколада и сверни.\n3. Запекай 20 минут при 200°C." },
      { id: 90, name: "Фруктовый лед", category: "Выпечка", time: "10 минут + заморозка", ingredients: ["сок", "фрукты"], steps: "1. Нарежь фрукты кусочками.\n2. Разложи по формочкам.\n3. Залей соком и заморозь на 4-5 часов." },
      // ПЕРЕКУСЫ (10)
      { id: 91, name: "Сэндвич с курицей", category: "Перекусы", time: "5 минут", ingredients: ["хлеб", "курица", "огурец", "майонез"], steps: "1. Нарежь отварную или обжаренную курицу и огурец.\n2. Положи начинку на хлеб.\n3. Смажь майонезом и накрой вторым ломтиком." },
      { id: 92, name: "Тост с авокадо", category: "Перекусы", time: "5 минут", ingredients: ["хлеб", "авокадо", "соль", "лимон"], steps: "1. Подсуши хлеб.\n2. Разомни авокадо с солью и лимонным соком.\n3. Намажь на хлеб." },
      { id: 93, name: "Йогурт с ягодами", category: "Перекусы", time: "3 минуты", ingredients: ["йогурт", "ягоды", "мёд"], steps: "1. Выложи йогурт в миску.\n2. Добавь ягоды.\n3. Полей медом." },
      { id: 94, name: "Банановый смузи", category: "Перекусы", time: "5 минут", ingredients: ["банан", "молоко", "мёд"], steps: "1. Нарежь банан.\n2. Взбей в блендере с 200 мл молока и 1 ст.л. меда.\n3. Подавай охлажденным." },
      { id: 95, name: "Орехи с медом", category: "Перекусы", time: "5 минут", ingredients: ["орехи", "мед"], steps: "1. Обжарь орехи на сухой сковороде.\n2. Смешай с медом.\n3. Дай остыть." },
      { id: 96, name: "Хумус", category: "Перекусы", time: "10 минут", ingredients: ["нут", "тахини", "чеснок", "лимон"], steps: "1. Пробей отварной нут в блендере.\n2. Добавь тахини, чеснок и лимонный сок.\n3. Подавай с лавашом или овощами." },
      { id: 97, name: "Сырные шарики", category: "Перекусы", time: "15 минут", ingredients: ["сыр", "яйцо", "мука", "панировка"], steps: "1. Натри сыр, смешай с яйцом и мукой.\n2. Скатай шарики.\n3. Обжарь во фритюре до золотистого цвета." },
      { id: 98, name: "Кукурузные палочки", category: "Перекусы", time: "20 минут", ingredients: ["кукурузная мука", "вода", "соль", "масло"], steps: "1. Замеси тесто из кукурузной муки и воды.\n2. Сформируй палочки.\n3. Обжарь во фритюре." },
      { id: 99, name: "Попкорн", category: "Перекусы", time: "5 минут", ingredients: ["кукуруза для попкорна", "масло", "соль"], steps: "1. Растопи масло в кастрюле с толстым дном.\n2. Высыпь кукурузу, накрой крышкой.\n3. Жарь на среднем огне, пока не перестанет трещать." },
      { id: 100, name: "Чипсы из лаваша", category: "Перекусы", time: "10 минут", ingredients: ["лаваш", "масло", "специи"], steps: "1. Нарежь лаваш треугольниками.\n2. Смажь маслом и посыпь специями.\n3. Запекай 5 минут при 200°C." },
      // НАПИТКИ (10)
      { id: 101, name: "Какао", category: "Напитки", time: "5 минут", ingredients: ["молоко", "какао", "сахар"], steps: "1. Прогрей 200 мл молока.\n2. Добавь 1 ч.л. какао и 1 ст.л. сахара.\n3. Тщательно размешай." },
      { id: 102, name: "Компот из яблок", category: "Напитки", time: "20 минут", ingredients: ["яблоки", "сахар", "вода"], steps: "1. Нарежь яблоки дольками.\n2. Залей 1 л воды, добавь сахар.\n3. Вари 15 минут на среднем огне." },
      { id: 103, name: "Лимонад", category: "Напитки", time: "10 минут", ingredients: ["лимон", "вода", "сахар", "мята"], steps: "1. Выжми сок 1 лимона.\n2. Смешай с 500 мл воды и 2 ст.л. сахара.\n3. Добавь мяту и лед." },
      { id: 104, name: "Молочный коктейль", category: "Напитки", time: "5 минут", ingredients: ["молоко", "мороженое", "сироп"], steps: "1. Взбей 200 мл молока и 100 г мороженого в блендере.\n2. Добавь сироп по вкусу.\n3. Подавай охлажденным." },
      { id: 105, name: "Чай с облепихой", category: "Напитки", time: "10 минут", ingredients: ["облепиха", "мед", "вода"], steps: "1. Разомни 2 ст.л. облепихи.\n2. Залей горячей водой (не кипятком).\n3. Добавь мед по вкусу." },
      { id: 106, name: "Смузи из шпината", category: "Напитки", time: "5 минут", ingredients: ["шпинат", "банан", "яблоко", "вода"], steps: "1. Взбей в блендере горсть шпината, банан и яблоко.\n2. Добавь немного воды для консистенции.\n3. Процеди по желанию." },
      { id: 107, name: "Глинтвейн безалкогольный", category: "Напитки", time: "15 минут", ingredients: ["виноградный сок", "апельсин", "корица", "гвоздика"], steps: "1. Прогрей 500 мл сока.\n2. Добавь специи и дольки апельсина.\n3. Настаивай 10 минут на медленном огне." },
      { id: 108, name: "Домашний квас", category: "Напитки", time: "2 дня", ingredients: ["хлеб", "вода", "сахар", "дрожжи"], steps: "1. Залей сухари кипятком, остуди.\n2. Добавь сахар и дрожжи.\n3. Настаивай 2 дня в тепле." },
      { id: 109, name: "Кофе по-ирландски", category: "Напитки", time: "10 минут", ingredients: ["кофе", "сливки", "сахар"], steps: "1. Свари крепкий кофе.\n2. Добавь сахар.\n3. Сверху аккуратно налей взбитые сливки." },
      { id: 110, name: "Бабл-ти", category: "Напитки", time: "20 минут", ingredients: ["чай", "молоко", "тапиока", "сироп"], steps: "1. Свари тапиоку.\n2. Завари чай.\n3. Смешай с молоком и сиропом, добавь шарики." },
      // СОУСЫ (10)
      { id: 111, name: "Томатный соус", category: "Соусы", time: "15 минут", ingredients: ["помидоры", "чеснок", "базилик", "масло"], steps: "1. Обжарь чеснок на масле.\n2. Добавь помидоры.\n3. Туши 10 минут, добавь базилик." },
      { id: 112, name: "Сырный соус", category: "Соусы", time: "10 минут", ingredients: ["сыр", "молоко", "мука", "масло"], steps: "1. Обжарь муку на масле.\n2. Влей молоко.\n3. Добавь сыр и помешивай до расплавления." },
      { id: 113, name: "Майонез домашний", category: "Соусы", time: "5 минут", ingredients: ["яйцо", "масло", "горчица", "лимон"], steps: "1. Взбей яйцо с горчицей.\n2. Тонкой струйкой вливай масло, взбивая.\n3. Добавь лимонный сок." },
      { id: 114, name: "Песто", category: "Соусы", time: "10 минут", ingredients: ["базилик", "орехи", "чеснок", "масло", "сыр"], steps: "1. Пробей базилик, орехи и чеснок.\n2. Добавь масло и сыр.\n3. Перемешай." },
      { id: 115, name: "Соус тартар", category: "Соусы", time: "10 минут", ingredients: ["майонез", "огурцы", "каперсы", "зелень"], steps: "1. Мелко нарежь огурцы и зелень.\n2. Смешай с майонезом.\n3. Добавь каперсы." },
      { id: 116, name: "Бешамель", category: "Соусы", time: "15 минут", ingredients: ["молоко", "мука", "масло", "мускатный орех"], steps: "1. Обжарь муку на масле.\n2. Влей молоко, помешивая.\n3. Добавь специи." },
      { id: 117, name: "Сальса", category: "Соусы", time: "10 минут", ingredients: ["помидоры", "лук", "перец чили", "кинза", "лимон"], steps: "1. Мелко нарежь овощи.\n2. Смешай.\n3. Заправь соком лимона." },
      { id: 118, name: "Гуакамоле", category: "Соусы", time: "10 минут", ingredients: ["авокадо", "лук", "помидор", "лимон"], steps: "1. Разомни авокадо.\n2. Добавь нарезанные овощи.\n3. Заправь лимонным соком." },
      { id: 119, name: "Ткемали", category: "Соусы", time: "30 минут", ingredients: ["слива", "чеснок", "кинза", "специи"], steps: "1. Свари сливу.\n2. Протри через сито.\n3. Добавь чеснок и специи, провари 5 минут." },
      { id: 120, name: "Аджика", category: "Соусы", time: "20 минут", ingredients: ["помидоры", "перец", "чеснок", "хрен"], steps: "1. Прокрути овощи через мясорубку.\n2. Добавь специи.\n3. Провари 10 минут." },
      // ДОП (10)
      { id: 121, name: "Куриное филе в сливках", category: "Горячее", time: "30 минут", ingredients: ["курица", "сливки", "лук", "масло"], steps: "1. Обжарь курицу с луком.\n2. Залей сливками.\n3. Туши 15 минут." },
      { id: 122, name: "Картофельное пюре", category: "Горячее", time: "30 минут", ingredients: ["картошка", "молоко", "масло"], steps: "1. Отвари картошку.\n2. Разомни с молоком.\n3. Добавь масло." },
      { id: 123, name: "Макароны с курицей", category: "Горячее", time: "30 минут", ingredients: ["макароны", "курица", "сыр"], steps: "1. Отвари макароны.\n2. Обжарь курицу.\n3. Смешай и посыпь сыром." },
      { id: 124, name: "Тушеная капуста", category: "Горячее", time: "40 минут", ingredients: ["капуста", "морковь", "лук", "томатная паста"], steps: "1. Нашинкуй капусту.\n2. Обжарь лук и морковь.\n3. Добавь капусту и туши 30 минут." },
      { id: 125, name: "Рыбные котлеты", category: "Горячее", time: "30 минут", ingredients: ["рыба", "лук", "яйцо", "хлеб"], steps: "1. Перекрути рыбу с луком.\n2. Добавь яйцо и хлеб.\n3. Обжарь." },
      { id: 126, name: "Куриный шашлык", category: "Горячее", time: "40 минут", ingredients: ["курица", "кефир", "лук", "специи"], steps: "1. Замаринуй курицу в кефире.\n2. Нанижи на шпажки.\n3. Запекай 30 минут." },
      { id: 127, name: "Грибы в сметане", category: "Горячее", time: "25 минут", ingredients: ["грибы", "сметана", "лук"], steps: "1. Обжарь грибы с луком.\n2. Добавь сметану.\n3. Туши 10 минут." },
      { id: 128, name: "Оладьи из кабачков", category: "Горячее", time: "20 минут", ingredients: ["кабачок", "яйцо", "мука", "чеснок"], steps: "1. Натри кабачок, отожми.\n2. Добавь яйцо, муку, чеснок.\n3. Обжарь." },
      { id: 129, name: "Сырники из творога", category: "Завтраки", time: "20 минут", ingredients: ["творог", "яйцо", "мука"], steps: "1. Смешай творог и яйцо.\n2. Добавь муку.\n3. Обжарь." },
      { id: 130, name: "Гречка по-купечески", category: "Горячее", time: "40 минут", ingredients: ["гречка", "мясо", "морковь", "лук"], steps: "1. Обжарь мясо и овощи.\n2. Добавь гречку.\n3. Залей водой и туши 20 минут." }
    ];

    // ===== ЛОГИКА =====
    let activeCategory = "Все";
    let favorites = JSON.parse(localStorage.getItem('favorites')) || [];
    let userName = localStorage.getItem('userName') || "Гость";
    let comments = JSON.parse(localStorage.getItem('comments')) || {};
    let currentRecipeIdForComment = null;
    let currentTheme = localStorage.getItem('theme') || 'dark';

    function toggleMenu() {
      document.getElementById('sideMenu').classList.toggle('open');
      document.getElementById('overlay').classList.toggle('active');
    }

    function applyStyles() {
      if (currentTheme === 'light') document.body.classList.add('light-theme');
      else document.body.classList.remove('light-theme');
      document.getElementById('btn-theme-dark').classList.remove('active');
      document.getElementById('btn-theme-light').classList.remove('active');
      document.getElementById(`btn-theme-${currentTheme}`).classList.add('active');
    }

    function setTheme(theme) {
      currentTheme = theme;
      localStorage.setItem('theme', theme);
      applyStyles();
    }

    function switchTab(tabId, btn) {
      document.querySelectorAll('.menu-nav-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.tab-content').forEach(tab => tab.style.display = 'none');
      document.getElementById(`tab-${tabId}`).style.display = 'block';
      if (tabId === 'favs') renderFavorites();
      toggleMenu();
    }

    document.getElementById('profile-name').value = userName === "Гость" ? "" : userName;
    function saveProfile() {
      const nameInput = document.getElementById('profile-name').value.trim();
      if (nameInput) {
        userName = nameInput;
        localStorage.setItem('userName', userName);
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
    }

    function renderFavorites() {
      const favsDiv = document.getElementById('favs-results');
      if (favorites.length === 0) {
        favsDiv.innerHTML = '<p class="empty">У вас пока нет избранных рецептов.</p>';
        return;
      }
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
      let realMissingText = "";
      if (!isFavTab) {
         const input = document.getElementById("input").value.toLowerCase();
         const userProducts = input.split(",").map(p => p.trim()).filter(p => p !== "");
         const missing = recipe.ingredients.filter(
          ing => !userProducts.some(p => ing.includes(p) || p.includes(ing) || (p === "масло" && ing.includes("масло")))
        );
        const showByProducts = userProducts.length === 0 || missing.length <= 2;
        if (!showByProducts) return ""; 
        realMissingText = missing.length === 0
            ? '<span class="ok">✅ Всё есть!</span>'
            : `<span class="missing">Не хватает: ${missing.join(", ")}</span>`;
      }
      return `
        <div class="recipe">
          <span class="category-tag">${recipe.category} · ⏱ ${recipe.time}</span>
          <h3>${recipe.name}</h3>
          <p><strong>Нужно:</strong> ${recipe.ingredients.join(", ")}</p>
          ${!isFavTab ? `<p>${realMissingText}</p>` : ''}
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
      container.innerHTML = cats.map(cat => 
        `<div class="category ${cat === activeCategory ? 'active' : ''}" onclick="setCategory('${cat}')">${cat}</div>`
      ).join("");
    }

    function setCategory(cat) { activeCategory = cat; renderCategories(); findRecipes(); }

    function findRecipes() {
      const resultsDiv = document.getElementById("results");
      let html = "", found = false;
      recipes.forEach(recipe => {
        if (activeCategory !== "Все" && recipe.category !== activeCategory) return;
        const rHtml = createRecipeHTML(recipe, false);
        if (rHtml) { html += rHtml; found = true; }
      });
      resultsDiv.innerHTML = found ? html : '<p class="empty">Ничего не нашлось.</p>';
    }

    function randomRecipe() {
      const r = recipes[Math.floor(Math.random() * recipes.length)];
      document.getElementById("results").innerHTML = createRecipeHTML(r, false);
    }

    function resetAll() {
      document.getElementById("input").value = "";
      activeCategory = "Все";
      renderCategories();
      findRecipes();
    }

    // ===== ИНИЦИАЛИЗАЦИЯ =====
    applyStyles();
    renderCategories();
    document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
  </script>
</body>
</html>
