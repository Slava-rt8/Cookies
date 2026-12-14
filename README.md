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
    <div class="menu-header"><h2>&#x1F373; Меню</h2><button class="menu-close" onclick="toggleMenu()">&times;</button></div>
    <button class="menu-nav-btn active" onclick="switchTab('main', this)"><span class="icon">&#x1F3E0;</span> Главная</button>
    <button class="menu-nav-btn" onclick="switchTab('favs', this)"><span class="icon">&#x2B50;</span> Избранное</button>
    <button class="menu-nav-btn" onclick="switchTab('profile', this)"><span class="icon">&#x1F464;</span> Профиль</button>
    <button class="menu-nav-btn" onclick="switchTab('theme', this)"><span class="icon">&#x1F3A8;</span> Оформление</button>
    <button class="menu-nav-btn" onclick="switchTab('support', this)"><span class="icon">&#x2764;&#xFE0F;</span> Поддержать</button>
  </div>
  <div class="main-content">
    <div class="container">
      <div id="tab-main" class="tab-content" style="display: block;">
        <h1>&#x1F373; Кулинарный помощник</h1>
        <p class="subtitle">Введи продукты через запятую — покажу, что можно приготовить</p>
        <input type="text" id="input" placeholder="например: яйца, мука, молоко, масло">
        <div class="buttons">
          <button class="main-btn btn-find" onclick="findRecipes()">&#x1F50D; Найти</button>
          <button class="main-btn btn-random" onclick="randomRecipe()">&#x1F3B2; Случайный</button>
          <button class="main-btn btn-reset" onclick="resetAll()">&#x2715; Сброс</button>
        </div>
        <div class="categories" id="categories"></div>
        <div id="results"></div>
      </div>
      <div id="tab-favs" class="tab-content"><h1>&#x2B50; Избранное</h1><div id="favs-results"></div></div>
      <div id="tab-profile" class="tab-content">
        <h1>&#x1F464; Профиль</h1>
        <div style="text-align: center; margin-bottom: 20px;">
          <div style="font-size: 60px; margin-bottom: 10px;">&#x1F464;</div>
          <p style="color: var(--text-muted); margin-bottom: 15px;">Имя в комментариях:</p>
          <input type="text" id="profile-name" placeholder="Введите ваше имя" style="max-width: 300px; margin: 0 auto 15px;">
          <button class="main-btn btn-find" onclick="saveProfile()" style="max-width: 300px; margin: 0 auto;">Сохранить</button>
          <p id="profile-status" style="color: var(--accent); margin-top: 10px; font-weight: bold;"></p>
        </div>
      </div>
      <div id="tab-theme" class="tab-content">
        <h1>&#x1F3A8; Оформление</h1>
        <h3 style="margin-bottom: 15px; color: var(--text-main);">Тема:</h3>
        <div class="theme-grid">
          <button class="theme-btn active" id="btn-theme-dark" onclick="setTheme('dark')">&#x1F319; Темная</button>
          <button class="theme-btn" id="btn-theme-light" onclick="setTheme('light')">&#x2600;&#xFE0F; Светлая</button>
        </div>
      </div>
      <div id="tab-support" class="tab-content">
        <h1>&#x2764;&#xFE0F; Поддержать проект</h1>
        <div class="support-box">
          <span class="heart-icon">&#x2764;&#xFE0F;</span>
          <h2>Спасибо, что пользуешься сайтом!</h2>
          <p>Если проект тебе помог и ты хочешь поддержать его развитие, можешь сделать небольшой донат. Любая сумма — это мотивация делать сайт ещё лучше!</p>
          <div class="qr-box"><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://boosty.to/cookinghelper/donate" alt="QR-код для доната"></div>
          <button class="support-btn" onclick="window.open('https://boosty.to/cookinghelper/donate', '_blank')">&#x1F4B8; Поддержать</button>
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
const recipes=[
  {id:1,name:"Омлет",category:"Завтраки",time:"10 минут",ingredients:["2 яйца","50 мл молока","соль","сливочное масло"],steps:"1. Взбей яйца с молоком и солью.\n2. Разогрей сковороду с маслом.\n3. Вылей смесь, накрой крышкой, жарь 3-4 минуты."},
  {id:2,name:"Яичница с помидорами",category:"Завтраки",time:"10 минут",ingredients:["2 яйца","1 помидор","соль","растительное масло"],steps:"1. Обжарь нарезанный помидор 3 минуты.\n2. Вбей яйца, посоли.\n3. Жарь 2-3 минуты без крышки."},
  {id:3,name:"Сырники",category:"Завтраки",time:"20 минут",ingredients:["200 г творога","1 яйцо","2 ст.л. муки","1 ст.л. сахара","растительное масло"],steps:"1. Смешай творог, яйцо, сахар и муку.\n2. Слепи сырники.\n3. Обжарь по 2-3 минуты с каждой стороны."},
  {id:4,name:"Овсянка с бананом",category:"Завтраки",time:"10 минут",ingredients:["50 г овсянки","200 мл молока","1 банан","сливочное масло"],steps:"1. Залей овсянку молоком, доведи до кипения.\n2. Вари 5-7 минут, помешивая.\n3. Добавь масло и нарезанный банан."},
  {id:5,name:"Бутерброд с сыром",category:"Завтраки",time:"3 минуты",ingredients:["2 ломтика хлеба","50 г сыра","сливочное масло"],steps:"1. Намажь хлеб маслом.\n2. Положи сыр.\n3. Прогрей в микроволновке 30 секунд."},
  {id:6,name:"Блины",category:"Завтраки",time:"30 минут",ingredients:["200 г муки","500 мл молока","2 яйца","1 ст.л. сахара","щепотка соли","растительное масло"],steps:"1. Взбей яйца с сахаром и солью.\n2. Влей молоко, добавь муку, размешай.\n3. Жарь по 1-2 минуты с каждой стороны."},
  {id:7,name:"Панкейки",category:"Завтраки",time:"20 минут",ingredients:["200 г муки","200 мл молока","2 яйца","1 ст.л. сахара","1 ч.л. разрыхлителя"],steps:"1. Смешай муку, разрыхлитель, сахар, соль.\n2. Добавь яйца и молоко, перемешай.\n3. Жарь по 2 минуты с каждой стороны."},
  {id:8,name:"Гренки",category:"Завтраки",time:"10 минут",ingredients:["2 ломтика хлеба","1 яйцо","50 мл молока","растительное масло"],steps:"1. Взбей яйцо с молоком.\n2. Обмакни хлеб.\n3. Обжарь по 2 минуты с каждой стороны."},
  {id:9,name:"Тост с авокадо",category:"Завтраки",time:"5 минут",ingredients:["1 ломтик хлеба","0.5 авокадо","соль","лимон"],steps:"1. Подсуши хлеб.\n2. Разомни авокадо с солью и лимонным соком.\n3. Намажь на хлеб."},
  {id:10,name:"Йогурт с ягодами",category:"Завтраки",time:"3 минуты",ingredients:["200 г йогурта","100 г ягод","1 ст.л. мёда"],steps:"1. Выложи йогурт в миску.\n2. Добавь ягоды.\n3. Полей мёдом и перемешай."},
  {id:11,name:"Гречневая каша на молоке",category:"Завтраки",time:"20 минут",ingredients:["100 г гречки","200 мл молока","соль","сливочное масло"],steps:"1. Отвари гречку в воде 15 минут.\n2. Добавь молоко, доведи до кипения.\n3. Сними, добавь масло и соль."},
  {id:12,name:"Рисовая каша с яблоком",category:"Завтраки",time:"25 минут",ingredients:["100 г риса","250 мл молока","1 яблоко","сахар"],steps:"1. Вари рис на молоке 20 минут.\n2. Добавь тёртое яблоко и сахар.\n3. Провари 2 минуты."},
  {id:13,name:"Яичный рулет с сыром",category:"Завтраки",time:"15 минут",ingredients:["3 яйца","50 г сыра","50 мл молока","зелень"],steps:"1. Взбей яйца с молоком и солью.\n2. Вылей на сковороду.\n3. Посыпь сыром и зеленью, сверни рулетом."},
  {id:14,name:"Творожная запеканка",category:"Завтраки",time:"40 минут",ingredients:["500 г творога","3 яйца","3 ст.л. манки","сахар"],steps:"1. Смешай творог, яйца, манку, сахар.\n2. Выложи в форму.\n3. Запекай при 180°C 30-35 минут."},
  {id:15,name:"Шакшука",category:"Завтраки",time:"20 минут",ingredients:["2 яйца","2 помидора","1 лук","перец","растительное масло"],steps:"1. Обжарь лук и перец 5 минут.\n2. Добавь помидоры, туши 5-7 минут.\n3. Вбей яйца, накрой на 5 минут."},
  {id:16,name:"Кукурузная каша",category:"Завтраки",time:"15 минут",ingredients:["100 г кукурузной крупы","300 мл молока","соль","сливочное масло"],steps:"1. Доведи молоко до кипения.\n2. Всыпь крупу струйкой, помешивая.\n3. Вари 10 минут, добавь соль и масло."},
  {id:17,name:"Французский тост",category:"Завтраки",time:"10 минут",ingredients:["хлеб","2 яйца","молоко","сахар","масло"],steps:"1. Взбей яйца, молоко и сахар.\n2. Обмакни хлеб.\n3. Обжарь на сливочном масле по 2 минуты."},
  {id:18,name:"Смузи-боул",category:"Завтраки",time:"10 минут",ingredients:["банан","ягоды","йогурт","гранола"],steps:"1. Взбей банан, ягоды и йогурт.\n2. Перелей в миску.\n3. Сверху выложи гранолу и фрукты."},
  {id:19,name:"Овсяноблин",category:"Завтраки",time:"10 минут",ingredients:["2 ст.л. овсянки","1 яйцо","молоко","соль"],steps:"1. Смешай овсянку, яйцо и молоко, дай постоять 5 минут.\n2. Вылей на сковороду.\n3. Обжарь по 2 минуты с каждой стороны."},
  {id:20,name:"Творог с зеленью",category:"Завтраки",time:"5 минут",ingredients:["200 г творога","зелень","соль","сметана"],steps:"1. Смешай творог со сметаной.\n2. Добавь рубленую зелень.\n3. Посоли и перемешай."},
  {id:21,name:"Банан в кляре",category:"Завтраки",time:"15 минут",ingredients:["1 банан","1 яйцо","2 ст.л. муки","растительное масло"],steps:"1. Нарежь банан кружочками.\n2. Обмакни в яйцо, затем в муку.\n3. Обжарь по 2 минуты с каждой стороны."},
  {id:22,name:"Каша из тыквы",category:"Завтраки",time:"30 минут",ingredients:["300 г тыквы","100 г риса","молоко","сахар"],steps:"1. Нарежь тыкву кубиками.\n2. Соедини тыкву, рис и 500 мл молока.\n3. Вари 25 минут, добавь сахар."},
  {id:23,name:"Яйца пашот",category:"Завтраки",time:"10 минут",ingredients:["2 яйца","уксус","соль","хлеб"],steps:"1. Вскипяти воду, добавь уксус, убавь огонь.\n2. Вбей яйцо, вари 3 минуты.\n3. Достань шумовкой, подавай на тосте."},
  {id:24,name:"Ролл с лососем",category:"Завтраки",time:"10 минут",ingredients:["лаваш","лосось","сливочный сыр","огурец"],steps:"1. Смажь лаваш сыром.\n2. Выложи лосось и огурец.\n3. Сверни рулетом и разрежь пополам."},
  {id:25,name:"Сырный суп на завтрак",category:"Завтраки",time:"20 минут",ingredients:["плавленый сыр","картошка","морковь","лук","гренки"],steps:"1. Отвари овощи 15 минут.\n2. Добавь плавленый сыр, помешивай.\n3. Подавай с гренками."},
  {id:26,name:"Куриный суп",category:"Обед",time:"40 минут",ingredients:["300 г курицы","2 картошки","1 морковь","1 лук","соль"],steps:"1. Залей курицу 1.5 л воды, вари 20 минут.\n2. Добавь нарезанные овощи.\n3. Вари ещё 20 минут, посоли."},
  {id:27,name:"Борщ",category:"Обед",time:"1 час",ingredients:["1 свёкла","200 г капусты","2 картошки","1 морковь","1 лук","300 г мяса"],steps:"1. Свари мясо в 2 л воды 40 минут.\n2. Добавь картошку и капусту, вари 15 минут.\n3. Добавь тушёную свёклу, вари ещё 10 минут."},
  {id:28,name:"Суп из овощей",category:"Обед",time:"35 минут",ingredients:["2 картошки","1 морковь","1 лук","100 г капусты","соль"],steps:"1. Нарежь овощи.\n2. Залей 1.5 л воды, вари 25 минут.\n3. Посоли, поперчи, добавь зелень."},
  {id:29,name:"Щи из свежей капусты",category:"Обед",time:"40 минут",ingredients:["300 г капусты","2 картошки","1 морковь","1 лук","мясо"],steps:"1. Свари мясо.\n2. Добавь картошку, вари 10 минут.\n3. Добавь капусту и зажарку, вари 15 минут."},
  {id:30,name:"Рассольник",category:"Обед",time:"50 минут",ingredients:["соленые огурцы","перловка","картошка","морковь","лук"],steps:"1. Замочи перловку на 2 часа, отвари до полуготовности.\n2. Добавь картошку, вари 15 минут.\n3. Добавь зажарку и тёртые огурцы, вари 10 минут."},
  {id:31,name:"Солянка",category:"Обед",time:"1 час",ingredients:["колбаса","сосиски","лук","томатная паста","оливки","лимон"],steps:"1. Обжарь лук с томатной пастой.\n2. Добавь колбасу и сосиски, обжарь 5 минут.\n3. Залей бульоном, добавь оливки, вари 15 минут."},
  {id:32,name:"Грибной суп",category:"Обед",time:"40 минут",ingredients:["300 г грибов","2 картошки","1 лук","сливки"],steps:"1. Обжарь грибы с луком.\n2. Добавь к картошке, залей водой, вари 20 минут.\n3. Влей 100 мл сливок, прогрей 2 минуты."},
  {id:33,name:"Тыквенный крем-суп",category:"Обед",time:"30 минут",ingredients:["500 г тыквы","1 лук","сливки","соль","масло"],steps:"1. Обжарь лук и тыкву 5 минут.\n2. Залей 1 л воды, вари 20 минут.\n3. Пробей блендером, добавь сливки и соль."},
  {id:34,name:"Гороховый суп",category:"Обед",time:"1.5 часа",ingredients:["200 г гороха","копчености","картошка","лук","морковь"],steps:"1. Замочи горох на ночь.\n2. Вари горох с копченостями 1 час.\n3. Добавь картошку и зажарку, вари 20 минут."},
  {id:35,name:"Уха",category:"Обед",time:"40 минут",ingredients:["рыба","картошка","лук","морковь","лавровый лист"],steps:"1. Свари рыбу 15 минут, вынь.\n2. Добавь овощи в бульон, вари 20 минут.\n3. Верни рыбу, добавь лавровый лист и зелень."},
  {id:36,name:"Сырный суп",category:"Обед",time:"30 минут",ingredients:["плавленый сыр","картошка","морковь","лук","гренки"],steps:"1. Свари овощи 20 минут.\n2. Добавь плавленый сыр, помешивай.\n3. Подавай с гренками."},
  {id:37,name:"Фасолевый суп",category:"Обед",time:"1 час",ingredients:["фасоль","мясо","картошка","морковь","лук"],steps:"1. Свари мясо и замоченную фасоль.\n2. Добавь картошку, вари 15 минут.\n3. Добавь зажарку, вари 10 минут."},
  {id:38,name:"Крем-суп из брокколи",category:"Обед",time:"25 минут",ingredients:["брокколи","картошка","сливки","соль"],steps:"1. Свари брокколи и картошку 15 минут.\n2. Пробей блендером.\n3. Добавь 100 мл сливок, прогрей."},
  {id:39,name:"Харчо",category:"Обед",time:"1 час",ingredients:["говядина","рис","лук","чеснок","томатная паста"],steps:"1. Свари мясо.\n2. Добавь рис и картошку, вари 15 минут.\n3. Добавь зажарку с томатом, чеснок и специи, вари 5 минут."},
  {id:40,name:"Суп с фрикадельками",category:"Обед",time:"30 минут",ingredients:["фарш","картошка","морковь","лук","зелень"],steps:"1. Слепи фрикадельки.\n2. Брось в кипящую воду, вари 5 минут.\n3. Добавь овощи, вари 20 минут, в конце зелень."},
  {id:41,name:"Лапша куриная",category:"Обед",time:"35 минут",ingredients:["курица","лапша","морковь","лук","зелень"],steps:"1. Свари курицу 20 минут.\n2. Добавь овощи, вари 10 минут.\n3. Добавь лапшу, вари до готовности, посыпь зеленью."},
  {id:42,name:"Свекольник холодный",category:"Обед",time:"20 минут",ingredients:["свёкла","огурец","яйца","кефир","зелень"],steps:"1. Отвари свёклу и яйца, натри.\n2. Добавь нарезанный огурец.\n3. Залей кефиром, добавь зелень и соль."},
  {id:43,name:"Окрошка",category:"Обед",time:"25 минут",ingredients:["колбаса","огурец","яйца","редис","квас","сметана"],steps:"1. Нарежь все ингредиенты кубиками.\n2. Смешай в миске.\n3. Залей квасом, добавь сметану и соль."},
  {id:44,name:"Суп-лапша грибная",category:"Обед",time:"35 минут",ingredients:["грибы","лапша","лук","морковь","зелень"],steps:"1. Обжарь грибы с луком и морковью.\n2. Залей водой, вари 15 минут.\n3. Добавь лапшу, вари до готовности."},
  {id:45,name:"Чечевичный суп",category:"Обед",time:"40 минут",ingredients:["чечевица","картошка","морковь","лук","томатная паста"],steps:"1. Обжарь лук, морковь и томат.\n2. Добавь чечевицу и картошку, залей водой.\n3. Вари 25 минут до мягкости."},
  {id:46,name:"Куриный бульон с зеленью",category:"Обед",time:"45 минут",ingredients:["курица","морковь","лук","зелень","соль"],steps:"1. Залей курицу 2 л воды, доведи до кипения.\n2. Добавь овощи, вари 30 минут.\n3. Посоли, посыпь зеленью."},
  {id:47,name:"Суп-пюре из кабачка",category:"Обед",time:"30 минут",ingredients:["кабачок","картошка","лук","сливки","соль"],steps:"1. Обжарь лук, добавь кабачок и картошку.\n2. Залей водой, вари 20 минут.\n3. Пробей блендером, добавь сливки."},
  {id:48,name:"Томатный суп с рисом",category:"Обед",time:"35 минут",ingredients:["помидоры","рис","лук","чеснок","базилик"],steps:"1. Обжарь лук и чеснок.\n2. Добавь помидоры и рис.\n3. Залей водой, вари 20 минут, добавь базилик."},
  {id:49,name:"Суп с клёцками",category:"Обед",time:"40 минут",ingredients:["курица","яйцо","мука","морковь","лук"],steps:"1. Свари курицу с овощами 25 минут.\n2. Замеси тесто из яйца и муки.\n3. Чайной ложкой опускай клёцки, вари 5 минут."},
  {id:50,name:"Молочный суп с вермишелью",category:"Обед",time:"15 минут",ingredients:["молоко","вермишель","сахар","сливочное масло"],steps:"1. Доведи молоко до кипения.\n2. Всыпь вермишель, вари 5 минут.\n3. Добавь сахар и масло."},
  {id:51,name:"Паста с сыром",category:"Ужин",time:"15 минут",ingredients:["макароны","сыр","сливочное масло"],steps:"1. Вари макароны по инструкции.\n2. Слей воду, оставь немного.\n3. Добавь масло и тёртый сыр, перемешай."},
  {id:52,name:"Паста с томатным соусом",category:"Ужин",time:"20 минут",ingredients:["макароны","помидоры","чеснок","масло"],steps:"1. Обжарь чеснок 1 минуту.\n2. Добавь помидоры, туши 10 минут.\n3. Смешай с варёными макаронами."},
  {id:53,name:"Рис с овощами",category:"Ужин",time:"30 минут",ingredients:["рис","морковь","лук","масло"],steps:"1. Обжарь лук и морковь 5 минут.\n2. Добавь рис, обжарь 2 минуты.\n3. Залей 300 мл воды, вари под крышкой 20 минут."},
  {id:54,name:"Гречка с маслом",category:"Ужин",time:"20 минут",ingredients:["гречка","масло","соль"],steps:"1. Промой гречку.\n2. Залей 300 мл воды, доведи до кипения.\n3. Вари 15 минут под крышкой, добавь масло и соль."},
  {id:55,name:"Плов",category:"Ужин",time:"50 минут",ingredients:["рис","мясо","морковь","лук","масло"],steps:"1. Обжарь мясо с луком и морковью 10 минут.\n2. Добавь рис, разровняй.\n3. Залей 400 мл воды, туши под крышкой 30 минут."},
  {id:56,name:"Котлеты",category:"Ужин",time:"30 минут",ingredients:["фарш","лук","яйцо","хлеб","масло"],steps:"1. Смешай фарш с луком, яйцом и размоченным хлебом.\n2. Слепи котлеты.\n3. Обжарь по 4-5 минут с каждой стороны."},
  {id:57,name:"Курица в духовке",category:"Ужин",time:"45 минут",ingredients:["курица","соль","перец","масло"],steps:"1. Натри курицу солью, перцем и специями.\n2. Смажь маслом.\n3. Запекай при 200°C 40 минут."},
  {id:58,name:"Картошка жареная",category:"Ужин",time:"25 минут",ingredients:["картошка","масло","соль"],steps:"1. Нарежь картошку соломкой.\n2. Разогрей масло.\n3. Жарь 15-20 минут, помешивая."},
  {id:59,name:"Картошка в духовке",category:"Ужин",time:"35 минут",ingredients:["картошка","масло","специи"],steps:"1. Нарежь картошку ломтиками.\n2. Смешай с маслом, солью и специями.\n3. Запекай при 200°C 30 минут."},
  {id:60,name:"Рыба в духовке",category:"Ужин",time:"30 минут",ingredients:["рыба","лимон","соль","масло"],steps:"1. Сбрызни рыбу лимонным соком.\n2. Посоли и смажь маслом.\n3. Запекай при 180°C 25 минут."},
  {id:61,name:"Макароны по-флотски",category:"Ужин",time:"25 минут",ingredients:["макароны","фарш","лук","масло"],steps:"1. Обжарь фарш с луком 15 минут.\n2. Свари макароны.\n3. Смешай и прогрей 2 минуты."},
  {id:62,name:"Жаркое",category:"Ужин",time:"1.5 часа",ingredients:["мясо","картошка","морковь","лук"],steps:"1. Обжарь мясо до корочки.\n2. Добавь овощи.\n3. Залей водой и туши 1 час на медленном огне."},
  {id:63,name:"Тефтели",category:"Ужин",time:"40 минут",ingredients:["фарш","рис","лук","томатная паста"],steps:"1. Смешай фарш с рисом и луком.\n2. Слепи шарики.\n3. Туши в томатном соусе 20 минут."},
  {id:64,name:"Голубцы",category:"Ужин",time:"1 час",ingredients:["капуста","фарш","рис","томатная паста"],steps:"1. Отвари капустные листья.\n2. Заверни фарш с рисом в листья.\n3. Обжарь и туши в соусе 40 минут."},
  {id:65,name:"Драники",category:"Ужин",time:"20 минут",ingredients:["картошка","яйцо","мука","масло"],steps:"1. Натри картошку, отожми сок.\n2. Добавь яйцо и 2 ст.л. муки.\n3. Жарь оладьи по 3 минуты с каждой стороны."},
  {id:66,name:"Овощное рагу",category:"Ужин",time:"40 минут",ingredients:["кабачок","баклажан","перец","помидор","морковь"],steps:"1. Нарежь овощи кубиками.\n2. Обжарь лук и морковь, добавь остальные.\n3. Туши 25 минут."},
  {id:67,name:"Пельмени",category:"Ужин",time:"15 минут",ingredients:["пельмени","сметана","зелень"],steps:"1. Доведи воду до кипения, посоли.\n2. Вари пельмени 5 минут после всплытия.\n3. Подавай со сметаной и зеленью."},
  {id:68,name:"Вареники с картошкой",category:"Ужин",time:"20 минут",ingredients:["вареники","масло","лук"],steps:"1. Вари вареники 3-4 минуты после всплытия.\n2. Обжарь лук до золотистого цвета.\n3. Подавай с луком и маслом."},
  {id:69,name:"Куриные крылья в медовом соусе",category:"Ужин",time:"50 минут",ingredients:["крылья","мед","соевый соус","чеснок"],steps:"1. Смешай мёд, соевый соус и чеснок.\n2. Обмажь крылья.\n3. Запекай при 200°C 40 минут."},
  {id:70,name:"Стейк из свинины",category:"Ужин",time:"20 минут",ingredients:["свинина","соль","перец","масло"],steps:"1. Отбей кусок свинины.\n2. Посоли и поперчи.\n3. Обжарь на раскалённой сковороде по 5 минут."},
  {id:71,name:"Куриное филе в сливках",category:"Ужин",time:"30 минут",ingredients:["курица","сливки","лук","масло"],steps:"1. Обжарь курицу с луком.\n2. Залей сливками.\n3. Туши 15 минут."},
  {id:72,name:"Картофельное пюре",category:"Ужин",time:"30 минут",ingredients:["картошка","молоко","масло"],steps:"1. Отвари картошку.\n2. Разомни с молоком.\n3. Добавь масло."},
  {id:73,name:"Макароны с курицей",category:"Ужин",time:"30 минут",ingredients:["макароны","курица","сыр"],steps:"1. Отвари макароны.\n2. Обжарь курицу.\n3. Смешай и посыпь сыром."},
  {id:74,name:"Тушеная капуста",category:"Ужин",time:"40 минут",ingredients:["капуста","морковь","лук","томатная паста"],steps:"1. Нашинкуй капусту.\n2. Обжарь лук и морковь.\n3. Добавь капусту и туши 30 минут."},
  {id:75,name:"Рыбные котлеты",category:"Ужин",time:"30 минут",ingredients:["рыба","лук","яйцо","хлеб"],steps:"1. Перекрути рыбу с луком.\n2. Добавь яйцо и хлеб.\n3. Обжарь."},
  {id:76,name:"Куриный шашлык",category:"Ужин",time:"40 минут",ingredients:["курица","кефир","лук","специи"],steps:"1. Замаринуй курицу в кефире.\n2. Нанижи на шпажки.\n3. Запекай 30 минут."},
  {id:77,name:"Грибы в сметане",category:"Ужин",time:"25 минут",ingredients:["грибы","сметана","лук"],steps:"1. Обжарь грибы с луком.\n2. Добавь сметану.\n3. Туши 10 минут."},
  {id:78,name:"Оладьи из кабачков",category:"Ужин",time:"20 минут",ingredients:["кабачок","яйцо","мука","чеснок"],steps:"1. Натри кабачок, отожми.\n2. Добавь яйцо, муку, чеснок.\n3. Обжарь."},
  {id:79,name:"Сырники из творога",category:"Ужин",time:"20 минут",ingredients:["творог","яйцо","мука"],steps:"1. Смешай творог и яйцо.\n2. Добавь муку.\n3. Обжарь."},
  {id:80,name:"Гречка по-купечески",category:"Ужин",time:"40 минут",ingredients:["гречка","мясо","морковь","лук"],steps:"1. Обжарь мясо и овощи.\n2. Добавь гречку.\n3. Залей водой и туши 20 минут."},
  {id:81,name:"Тушёная печень в сметане",category:"Ужин",time:"30 минут",ingredients:["печень","лук","сметана","мука"],steps:"1. Обваляй печень в муке, обжарь.\n2. Добавь лук.\n3. Залей сметаной, туши 15 минут."},
  {id:82,name:"Фаршированный перец",category:"Ужин",time:"50 минут",ingredients:["перец","фарш","рис","морковь","лук","томат"],steps:"1. Смешай фарш с рисом и зажаркой.\n2. Начини перцы.\n3. Туши в томате 30 минут."},
  {id:83,name:"Запеканка из картофеля с мясом",category:"Ужин",time:"1 час",ingredients:["картошка","фарш","лук","сыр","сметана"],steps:"1. Нарежь картошку кружочками.\n2. Выложи слоями: картошка, фарш, картошка.\n3. Смажь сметаной, посыпь сыром, запекай 45 минут при 180°C."},
  {id:84,name:"Котлеты по-киевски",category:"Ужин",time:"45 минут",ingredients:["куриное филе","сливочное масло","панировка","яйцо","масло"],steps:"1. Отбей филе, положи кусочек масла внутрь.\n2. Обмакни в яйцо и панировку.\n3. Обжарь во фритюре до золотистого цвета."},
  {id:85,name:"Минтай под маринадом",category:"Ужин",time:"40 минут",ingredients:["минтай","морковь","лук","томатная паста","мука"],steps:"1. Обваляй рыбу в муке, обжарь.\n2. Обжарь лук и морковь с томатом.\n3. Залей рыбу маринадом, остуди."},
  {id:86,name:"Рагу из баклажанов",category:"Ужин",time:"35 минут",ingredients:["баклажан","помидор","лук","чеснок","масло"],steps:"1. Нарежь баклажаны, посоли, дай постоять 10 минут.\n2. Обжарь лук, добавь баклажаны и помидоры.\n3. Туши 20 минут, добавь чеснок."},
  {id:87,name:"Курица с картошкой в рукаве",category:"Ужин",time:"60 минут",ingredients:["курица","картошка","морковь","специи","масло"],steps:"1. Нарежь овощи.\n2. Смешай с курицей, специями и маслом.\n3. Запекай в рукаве при 190°C 50 минут."},
  {id:88,name:"Тефтели в сметанном соусе",category:"Ужин",time:"45 минут",ingredients:["фарш","рис","лук","сметана","мука"],steps:"1. Смешай фарш с рисом и луком, слепи шарики.\n2. Обжарь до румяности.\n3. Залей сметанным соусом, туши 20 минут."},
  {id:89,name:"Шарлотка",category:"Десерты",time:"50 минут",ingredients:["яблоки","мука","яйца","сахар"],steps:"1. Взбей 3 яйца со 150 г сахара.\n2. Вмешай 200 г муки.\n3. Выложи яблоки, залей тестом, запекай 40 минут при 180°C."},
  {id:90,name:"Банановый хлеб",category:"Десерты",time:"1 час",ingredients:["бананы","мука","яйца","сахар","масло"],steps:"1. Разомни 3 банана.\n2. Смешай с яйцами, сахаром, маслом и мукой.\n3. Запекай 50 минут при 180°C."},
  {id:91,name:"Шоколадный брауни",category:"Десерты",time:"40 минут",ingredients:["шоколад","масло","сахар","яйца","мука"],steps:"1. Растопи шоколад с маслом.\n2. Смешай с сахаром и яйцами, добавь муку.\n3. Запекай 25 минут при 180°C."},
  {id:92,name:"Печенье овсяное",category:"Десерты",time:"30 минут",ingredients:["овсянка","мука","масло","сахар","яйцо"],steps:"1. Смешай овсянку, муку, масло, сахар и яйцо.\n2. Сформируй печенья.\n3. Запекай 15 минут при 180°C."},
  {id:93,name:"Блинный торт",category:"Десерты",time:"40 минут",ingredients:["блины","сметана","сахар","банан"],steps:"1. Испеки блины.\n2. Взбей сметану с сахаром.\n3. Промажь блины, перекладывая бананом."},
  {id:94,name:"Тирамису",category:"Десерты",time:"30 минут + холодильник",ingredients:["печенье савоярди","кофе","маскарпоне","сахар"],steps:"1. Обмакни печенье в остывший кофе.\n2. Взбей маскарпоне с сахаром.\n3. Выложи слоями, убери в холодильник на 4 часа."},
  {id:95,name:"Панна котта",category:"Десерты",time:"20 минут + холод",ingredients:["сливки","сахар","желатин","ваниль"],steps:"1. Прогрей сливки с сахаром, не кипяти.\n2. Добавь замоченный желатин, размешай.\n3. Разлей по формам, охлади 4 часа."},
  {id:96,name:"Яблочный пирог",category:"Десерты",time:"1 час",ingredients:["мука","масло","сахар","яблоки","яйца"],steps:"1. Замеси песочное тесто.\n2. Выложи яблоки на тесто.\n3. Запекай 40 минут при 180°C."},
  {id:97,name:"Медовик",category:"Десерты",time:"1.5 часа",ingredients:["мед","мука","яйца","сахар","сметана"],steps:"1. Испеки 6-8 медовых коржей.\n2. Взбей сметану с сахаром.\n3. Промажь коржи, оставь пропитаться на 4 часа."},
  {id:98,name:"Пончики",category:"Десерты",time:"40 минут",ingredients:["мука","дрожжи","молоко","сахар","масло"],steps:"1. Замеси дрожжевое тесто, дай подойти 1 час.\n2. Сформируй пончики, обжарь во фритюре.\n3. Посыпь сахарной пудрой."},
  {id:99,name:"Кекс",category:"Десерты",time:"45 минут",ingredients:["мука","масло","сахар","яйца","изюм"],steps:"1. Взбей масло с сахаром, добавь яйца.\n2. Вмешай муку и изюм.\n3. Запекай 40 минут при 180°C."},
  {id:100,name:"Чизкейк",category:"Десерты",time:"1 час + холод",ingredients:["печенье","масло","творожный сыр","сахар","яйца"],steps:"1. Измельчи печенье с маслом, утрамбуй в форму.\n2. Взбей сыр с сахаром и яйцами, вылей на основу.\n3. Запекай 50 минут при 160°C, охлади."},
  {id:101,name:"Профитроли",category:"Десерты",time:"50 минут",ingredients:["мука","масло","вода","яйца"],steps:"1. Завари тесто из воды и масла с мукой.\n2. Вмешай яйца, выложи шарики.\n3. Запекай 30 минут при 200°C, наполни кремом."},
  {id:102,name:"Круассаны",category:"Десерты",time:"1 час",ingredients:["слоеное тесто","шоколад"],steps:"1. Разрежь тесто на треугольники.\n2. Положи шоколад на широкую часть, сверни.\n3. Запекай 20 минут при 200°C."},
  {id:103,name:"Фруктовый лед",category:"Десерты",time:"10 минут + заморозка",ingredients:["сок","фрукты"],steps:"1. Нарежь фрукты.\n2. Разложи по формочкам.\n3. Залей соком, заморозь 4-5 часов."},
  {id:104,name:"Творожная запеканка с изюмом",category:"Десерты",time:"45 минут",ingredients:["творог","яйца","манка","сахар","изюм"],steps:"1. Смешай творог, яйца, манку, сахар и изюм.\n2. Выложи в форму.\n3. Запекай при 180°C 35 минут."},
  {id:105,name:"Ватрушки с творогом",category:"Десерты",time:"1 час",ingredients:["мука","молоко","дрожжи","творог","сахар","яйцо"],steps:"1. Замеси дрожжевое тесто, дай подойти.\n2. Сформируй лепёшки, сделай углубление.\n3. Выложи творожную начинку, запекай 25 минут при 180°C."},
  {id:106,name:"Сметанник",category:"Десерты",time:"1 час",ingredients:["мука","сметана","сахар","яйца","разрыхлитель"],steps:"1. Взбей яйца с сахаром.\n2. Добавь сметану и муку с разрыхлителем.\n3. Запекай 40 минут при 180°C."},
  {id:107,name:"Пирог с вареньем",category:"Десерты",time:"45 минут",ingredients:["мука","масло","сахар","яйцо","варенье"],steps:"1. Замеси песочное тесто.\n2. Выложи в форму, сверху варенье.\n3. Запекай 30 минут при 180°C."},
  {id:108,name:"Безе",category:"Десерты",time:"1.5 часа",ingredients:["яичные белки","сахар","лимонный сок"],steps:"1. Взбей белки с сахаром до устойчивых пиков.\n2. Добавь лимонный сок.\n3. Отсади на противень, суши при 100°C 1 час."},
  {id:109,name:"Кокосовое печенье",category:"Десерты",time:"25 минут",ingredients:["кокосовая стружка","сахар","яйца","мука"],steps:"1. Смешай стружку, сахар и яйца.\n2. Добавь немного муки.\n3. Сформируй шарики, запекай 15 минут при 180°C."},
  {id:110,name:"Манник",category:"Десерты",time:"50 минут",ingredients:["манка","кефир","сахар","яйца","разрыхлитель"],steps:"1. Залей манку кефиром на 20 минут.\n2. Добавь сахар, яйца, разрыхлитель.\n3. Запекай 35 минут при 180°C."},
  {id:111,name:"Желе из ягод",category:"Десерты",time:"20 минут + холод",ingredients:["ягоды","сахар","желатин","вода"],steps:"1. Свари ягоды с сахаром и водой.\n2. Процеди, добавь замоченный желатин.\n3. Разлей по формам, охлади 3 часа."},
  {id:112,name:"Творожные шарики",category:"Десерты",time:"30 минут",ingredients:["творог","мука","яйцо","сахар","масло"],steps:"1. Смешай творог, муку, яйцо и сахар.\n2. Скатай шарики.\n3. Обжарь во фритюре до золотистого цвета."},
  {id:113,name:"Пирожки с яблоком",category:"Десерты",time:"1 час",ingredients:["мука","молоко","дрожжи","яблоки","сахар","масло"],steps:"1. Замеси дрожжевое тесто.\n2. Нарежь яблоки с сахаром.\n3. Слепи пирожки, жарь на масле или запекай 25 минут при 180°C."},
  {id:114,name:"Карамельный пудинг",category:"Десерты",time:"40 минут",ingredients:["молоко","яйца","сахар","ваниль"],steps:"1. Прогрей молоко с ванилью.\n2. Взбей яйца с сахаром.\n3. Смешай, запекай на водяной бане 30 минут при 160°C."},
  {id:115,name:"Шоколадная колбаса",category:"Десерты",time:"20 минут + холод",ingredients:["печенье","какао","масло","сахар","молоко"],steps:"1. Измельчи печенье.\n2. Смешай какао, масло, молоко и сахар.\n3. Смешай с печеньем, сформируй колбасу, охлади 3 часа."},
  {id:116,name:"Творожный мусс",category:"Десерты",time:"15 минут + холод",ingredients:["творог","сливки","сахар","ваниль"],steps:"1. Взбей творог с сахаром.\n2. Взбей сливки.\n3. Смешай, охлади 2 часа."},
  {id:117,name:"Пирожное картошка",category:"Десерты",time:"30 минут",ingredients:["печенье","какао","масло","молоко","сахар"],steps:"1. Измельчи печенье.\n2. Смешай какао, масло, молоко и сахар.\n3. Смешай, сформируй картошку, охлади."},
  {id:118,name:"Запечённые яблоки с мёдом",category:"Десерты",time:"30 минут",ingredients:["яблоки","мед","орехи","корица"],steps:"1. Вырежь сердцевину яблок.\n2. Наполни мёдом и орехами.\n3. Запекай при 180°C 25 минут."},
  {id:119,name:"Мороженое из банана",category:"Десерты",time:"5 минут + заморозка",ingredients:["банан","какао","мёд"],steps:"1. Нарежь банан, заморозь 2 часа.\n2. Взбей в блендере с какао и мёдом.\n3. Подавай сразу."},
  {id:120,name:"Панна котта шоколадная",category:"Десерты",time:"20 минут + холод",ingredients:["сливки","шоколад","сахар","желатин"],steps:"1. Прогрей сливки с сахаром.\n2. Добавь шоколад, размешай.\n3. Добавь желатин, разлей, охлади 4 часа."},
  {id:121,name:"Кекс в кружке",category:"Десерты",time:"10 минут",ingredients:["мука","сахар","какао","молоко","масло"],steps:"1. Смешай в кружке муку, сахар и какао.\n2. Добавь молоко и масло.\n3. Готовь в микроволновке 2 минуты."},
  {id:122,name:"Вафли домашние",category:"Десерты",time:"30 минут",ingredients:["мука","яйца","сахар","молоко","масло"],steps:"1. Взбей яйца с сахаром.\n2. Добавь молоко, масло и муку.\n3. Выпекай в вафельнице 3-4 минуты."},
  {id:123,name:"Яблочные оладьи",category:"Десерты",time:"25 минут",ingredients:["яблоко","мука","яйцо","сахар","кефир","масло"],steps:"1. Натри яблоко.\n2. Смешай с яйцом, сахаром, кефиром и мукой.\n3. Жарь оладьи по 2 минуты с каждой стороны."},
  {id:124,name:"Сырный рулет с начинкой",category:"Десерты",time:"40 минут",ingredients:["яйца","сыр","мука","майонез","зелень"],steps:"1. Взбей яйца с мукой.\n2. Вылей на противень, запекай 10 минут при 180°C.\n3. Смажь майонезом с зеленью, сверни рулетом."},
  {id:125,name:"Конфеты из сухофруктов",category:"Десерты",time:"20 минут",ingredients:["курага","чернослив","орехи","кокосовая стружка"],steps:"1. Пробей сухофрукты и орехи в блендере.\n2. Скатай шарики.\n3. Обваляй в кокосовой стружке."},
  {id:126,name:"Какао",category:"Напитки",time:"5 минут",ingredients:["молоко","какао","сахар"],steps:"1. Прогрей 200 мл молока.\n2. Добавь 1 ч.л. какао и 1 ст.л. сахара.\n3. Размешай."},
  {id:127,name:"Компот из яблок",category:"Напитки",time:"20 минут",ingredients:["яблоки","сахар","вода"],steps:"1. Нарежь яблоки дольками.\n2. Залей 1 л воды, добавь сахар.\n3. Вари 15 минут."},
  {id:128,name:"Лимонад",category:"Напитки",time:"10 минут",ingredients:["лимон","вода","сахар","мята"],steps:"1. Выжми сок лимона.\n2. Смешай с 500 мл воды и 2 ст.л. сахара.\n3. Добавь мяту и лёд."},
  {id:129,name:"Молочный коктейль",category:"Напитки",time:"5 минут",ingredients:["молоко","мороженое","сироп"],steps:"1. Взбей 200 мл молока и 100 г мороженого.\n2. Добавь сироп.\n3. Подавай охлаждённым."},
  {id:130,name:"Чай с облепихой",category:"Напитки",time:"10 минут",ingredients:["облепиха","мед","вода"],steps:"1. Разомни 2 ст.л. облепихи.\n2. Залей горячей водой.\n3. Добавь мёд."},
  {id:131,name:"Смузи из шпината",category:"Напитки",time:"5 минут",ingredients:["шпинат","банан","яблоко","вода"],steps:"1. Взбей шпинат, банан и яблоко.\n2. Добавь воды для консистенции.\n3. Процеди по желанию."},
  {id:132,name:"Глинтвейн безалкогольный",category:"Напитки",time:"15 минут",ingredients:["виноградный сок","апельсин","корица","гвоздика"],steps:"1. Прогрей 500 мл сока.\n2. Добавь специи и дольки апельсина.\n3. Настаивай 10 минут."},
  {id:133,name:"Домашний квас",category:"Напитки",time:"2 дня",ingredients:["хлеб","вода","сахар","дрожжи"],steps:"1. Залей сухари кипятком, остуди.\n2. Добавь сахар и дрожжи.\n3. Настаивай 2 дня в тепле."},
  {id:134,name:"Кофе по-ирландски",category:"Напитки",time:"10 минут",ingredients:["кофе","сливки","сахар"],steps:"1. Свари крепкий кофе.\n2. Добавь сахар.\n3. Сверху налей взбитые сливки."},
  {id:135,name:"Бабл-ти",category:"Напитки",time:"20 минут",ingredients:["чай","молоко","тапиока","сироп"],steps:"1. Свари тапиоку.\n2. Завари чай.\n3. Смешай с молоком и сиропом, добавь шарики."},
  {id:136,name:"Морс клюквенный",category:"Напитки",time:"15 минут",ingredients:["клюква","сахар","вода"],steps:"1. Разомни клюкву.\n2. Залей 1 л кипятка.\n3. Добавь сахар, остуди."},
  {id:137,name:"Имбирный чай",category:"Напитки",time:"15 минут",ingredients:["имбирь","лимон","мед","вода"],steps:"1. Нарежь имбирь ломтиками.\n2. Залей кипятком, настаивай 10 минут.\n3. Добавь лимон и мёд."},
  {id:138,name:"Смузи из ягод",category:"Напитки",time:"5 минут",ingredients:["ягоды","банан","йогурт"],steps:"1. Взбей ягоды, банан и йогурт.\n2. Перелей в стакан.\n3. Подавай сразу."},
  {id:139,name:"Айран",category:"Напитки",time:"5 минут",ingredients:["йогурт","вода","соль","мята"],steps:"1. Смешай йогурт с холодной водой.\n2. Добавь щепотку соли.\n3. Взбей, посыпь мятой."},
  {id:140,name:"Кисель из вишни",category:"Напитки",time:"25 минут",ingredients:["вишня","сахар","крахмал","вода"],steps:"1. Свари вишню с сахаром 10 минут.\n2. Разведи крахмал в холодной воде.\n3. Влей в компот, помешивая, до загустения."},
  {id:141,name:"Ряженка с мёдом",category:"Напитки",time:"3 минуты",ingredients:["ряженка","мед"],steps:"1. Налей ряженку в стакан.\n2. Добавь 1 ст.л. мёда.\n3. Размешай."},
  {id:142,name:"Цикорий с молоком",category:"Напитки",time:"5 минут",ingredients:["цикорий","молоко","сахар"],steps:"1. Насыпь цикорий в чашку.\n2. Залей горячим молоком.\n3. Добавь сахар по вкусу."},
  {id:143,name:"Зелёный чай с жасмином",category:"Напитки",time:"5 минут",ingredients:["зелёный чай","жасмин","вода"],steps:"1. Прогрей заварник.\n2. Положи чай и жасмин.\n3. Залей водой 80°C, настаивай 3 минуты."},
  {id:144,name:"Смузи из манго",category:"Напитки",time:"5 минут",ingredients:["манго","йогурт","мёд"],steps:"1. Нарежь манго.\n2. Взбей с йогуртом и мёдом.\n3. Подавай охлаждённым."},
  {id:145,name:"Кефир с корицей",category:"Напитки",time:"2 минуты",ingredients:["кефир","корица"],steps:"1. Налей кефир в стакан.\n2. Добавь щепотку корицы.\n3. Размешай."},
  {id:146,name:"Тыквенный латте",category:"Напитки",time:"15 минут",ingredients:["тыквенное пюре","молоко","кофе","сахар","корица"],steps:"1. Прогрей молоко с тыквенным пюре и сахаром.\n2. Взбей.\n3. Добавь кофе, посыпь корицей."},
  {id:147,name:"Узвар",category:"Напитки",time:"30 минут",ingredients:["сухофрукты","вода","сахар"],steps:"1. Промой сухофрукты.\n2. Залей 1.5 л воды, доведи до кипения.\n3. Вари 20 минут, добавь сахар."},
  {id:148,name:"Мятный лимонад",category:"Напитки",time:"10 минут",ingredients:["мята","лимон","сахар","вода газированная"],steps:"1. Разотри мяту с сахаром.\n2. Добавь сок лимона.\n3. Залей газированной водой, добавь лёд."},
  {id:149,name:"Компот из сухофруктов",category:"Напитки",time:"25 минут",ingredients:["сухофрукты","сахар","вода"],steps:"1. Промой сухофрукты.\n2. Залей 1.5 л воды, вари 20 минут.\n3. Добавь сахар."},
  {id:150,name:"Ягодный морс",category:"Напитки",time:"15 минут",ingredients:["ягоды","сахар","вода"],steps:"1. Разомни ягоды.\n2. Залей кипятком.\n3. Добавь сахар, остуди."},
  {id:151,name:"Шоколадное молоко",category:"Напитки",time:"5 минут",ingredients:["молоко","какао","сахар"],steps:"1. Прогрей молоко.\n2. Добавь какао и сахар.\n3. Размешай или взбей."},
  {id:152,name:"Апельсиновый лимонад",category:"Напитки",time:"10 минут",ingredients:["апельсин","лимон","сахар","вода газированная"],steps:"1. Выжми сок апельсина и лимона.\n2. Смешай с сахаром.\n3. Залей газированной водой, добавь лёд."},
  {id:153,name:"Чай с имбирём и лимоном",category:"Напитки",time:"10 минут",ingredients:["имбирь","лимон","мед","вода"],steps:"1. Нарежь имбирь.\n2. Залей кипятком с лимоном.\n3. Настаивай 7 минут, добавь мёд."},
  {id:154,name:"Кофе латте",category:"Напитки",time:"8 минут",ingredients:["кофе","молоко","сахар"],steps:"1. Свари кофе.\n2. Взбей горячее молоко.\n3. Влей молоко в кофе, добавь сахар."},
  {id:155,name:"Смузи из свёклы",category:"Напитки",time:"10 минут",ingredients:["свёкла вареная","яблоко","имбирь","вода"],steps:"1. Нарежь свёклу и яблоко.\n2. Взбей с имбирём и водой.\n3. Подавай охлаждённым."},
  {id:156,name:"Пунш безалкогольный",category:"Напитки",time:"20 минут",ingredients:["сок апельсиновый","сок яблочный","корица","гвоздика","мёд"],steps:"1. Смешай соки.\n2. Добавь специи и мёд.\n3. Прогрей, не доводя до кипения."},
  {id:157,name:"Матча латте",category:"Напитки",time:"7 минут",ingredients:["матча","молоко","сахар"],steps:"1. Просей 1 ч.л. матчи.\n2. Залей горячей водой, взбей.\n3. Добавь горячее молоко и сахар."},
  {id:158,name:"Компот из вишни",category:"Напитки",time:"20 минут",ingredients:["вишня","сахар","вода"],steps:"1. Промой вишню.\n2. Залей 1 л воды, добавь сахар.\n3. Вари 15 минут."},
  {id:159,name:"Клюквенный чай",category:"Напитки",time:"10 минут",ingredients:["клюква","чай чёрный","сахар","вода"],steps:"1. Разомни клюкву.\n2. Залей горячим чаем.\n3. Добавь сахар."},
  {id:160,name:"Кокосовый смузи",category:"Напитки",time:"5 минут",ingredients:["кокосовое молоко","банан","ананас"],steps:"1. Нарежь банан и ананас.\n2. Взбей с кокосовым молоком.\n3. Подавай сразу."},
  {id:161,name:"Томатный соус",category:"Соусы",time:"15 минут",ingredients:["помидоры","чеснок","базилик","масло"],steps:"1. Обжарь чеснок на масле.\n2. Добавь помидоры.\n3. Туши 10 минут, добавь базилик."},
  {id:162,name:"Сырный соус",category:"Соусы",time:"10 минут",ingredients:["сыр","молоко","мука","масло"],steps:"1. Обжарь муку на масле.\n2. Влей молоко.\n3. Добавь сыр, помешивай до расплавления."},
  {id:163,name:"Майонез домашний",category:"Соусы",time:"5 минут",ingredients:["яйцо","масло","горчица","лимон"],steps:"1. Взбей яйцо с горчицей.\n2. Тонкой струйкой вливай масло, взбивая.\n3. Добавь лимонный сок."},
  {id:164,name:"Песто",category:"Соусы",time:"10 минут",ingredients:["базилик","орехи","чеснок","масло","сыр"],steps:"1. Пробей базилик, орехи и чеснок.\n2. Добавь масло и сыр.\n3. Перемешай."},
  {id:165,name:"Соус тартар",category:"Соусы",time:"10 минут",ingredients:["майонез","огурцы","каперсы","зелень"],steps:"1. Мелко нарежь огурцы и зелень.\n2. Смешай с майонезом.\n3. Добавь каперсы."},
  {id:166,name:"Бешамель",category:"Соусы",time:"15 минут",ingredients:["молоко","мука","масло","мускатный орех"],steps:"1. Обжарь муку на масле.\n2. Влей молоко, помешивая.\n3. Добавь специи."},
  {id:167,name:"Сальса",category:"Соусы",time:"10 минут",ingredients:["помидоры","лук","перец чили","кинза","лимон"],steps:"1. Мелко нарежь овощи.\n2. Смешай.\n3. Заправь соком лимона."},
  {id:168,name:"Гуакамоле",category:"Соусы",time:"10 минут",ingredients:["авокадо","лук","помидор","лимон"],steps:"1. Разомни авокадо.\n2. Добавь нарезанные овощи.\n3. Заправь лимонным соком."},
  {id:169,name:"Ткемали",category:"Соусы",time:"30 минут",ingredients:["слива","чеснок","кинза","специи"],steps:"1. Свари сливу.\n2. Протри через сито.\n3. Добавь чеснок и специи, провари 5 минут."},
  {id:170,name:"Аджика",category:"Соусы",time:"20 минут",ingredients:["помидоры","перец","чеснок","хрен"],steps:"1. Прокрути овощи через мясорубку.\n2. Добавь специи.\n3. Провари 10 минут."},
  {id:171,name:"Сметанный соус с чесноком",category:"Соусы",time:"5 минут",ingredients:["сметана","чеснок","укроп","соль"],steps:"1. Измельчи чеснок и укроп.\n2. Смешай со сметаной.\n3. Посоли."},
  {id:172,name:"Соус из йогурта и огурца",category:"Соусы",time:"7 минут",ingredients:["йогурт","огурец","чеснок","укроп","соль"],steps:"1. Натри огурец, отожми.\n2. Смешай с йогуртом и чесноком.\n3. Добавь укроп и соль."},
  {id:173,name:"Кисло-сладкий соус",category:"Соусы",time:"12 минут",ingredients:["уксус","сахар","кетчуп","соевый соус","крахмал"],steps:"1. Смешай уксус, сахар, кетчуп и соевый соус.\n2. Доведи до кипения.\n3. Влей крахмал, разведённый в воде, до загустения."},
  {id:174,name:"Соус барбекю",category:"Соусы",time:"20 минут",ingredients:["томатная паста","уксус","сахар","дым жидкий","специи"],steps:"1. Смешай все ингредиенты.\n2. Провари 10 минут на слабом огне.\n3. Остуди."},
  {id:175,name:"Горчичный соус",category:"Соусы",time:"5 минут",ingredients:["горчица","мёд","уксус","масло","соль"],steps:"1. Смешай горчицу, мёд и уксус.\n2. Тонкой струйкой влей масло.\n3. Посоли."},
  {id:176,name:"Соус из печёного перца",category:"Соусы",time:"25 минут",ingredients:["перец болгарский","чеснок","масло","соль","паприка"],steps:"1. Запеки перцы при 200°C 20 минут, очисти.\n2. Пробей с чесноком и маслом.\n3. Посоли, добавь паприку."},
  {id:177,name:"Чесночный соус",category:"Соусы",time:"5 минут",ingredients:["чеснок","майонез","сметана","зелень"],steps:"1. Измельчи чеснок.\n2. Смешай с майонезом и сметаной.\n3. Добавь зелень."},
  {id:178,name:"Соус терияки",category:"Соусы",time:"15 минут",ingredients:["соевый соус","сахар","имбирь","чеснок","крахмал"],steps:"1. Смешай соевый соус, сахар, имбирь и чеснок.\n2. Провари 5 минут.\n3. Влей крахмал до загустения."},
  {id:179,name:"Соус из вяленых томатов",category:"Соусы",time:"10 минут",ingredients:["вяленые томаты","оливковое масло","чеснок","базилик"],steps:"1. Пробей томаты с маслом и чесноком.\n2. Добавь базилик.\n3. Перемешай."},
  {id:180,name:"Соус из хрена",category:"Соусы",time:"10 минут",ingredients:["хрен","сметана","лимон","соль"],steps:"1. Натри хрен.\n2. Смешай со сметаной и лимонным соком.\n3. Посоли."},
  {id:201,name:"Суп с галушками",category:"Обед",time:"40 минут",ingredients:["курица","картошка","морковь","лук","яйцо","мука"],steps:"1. Свари курицу с овощами 25 минут.\n2. Замеси тесто из яйца и муки.\n3. Чайной ложкой опускай галушки, вари 7 минут."},
  {id:202,name:"Суп из чечевицы с копчёностями",category:"Обед",time:"45 минут",ingredients:["чечевица","копчёности","лук","морковь","томатная паста"],steps:"1. Обжарь лук, морковь и томат.\n2. Добавь чечевицу и копчёности, залей водой.\n3. Вари 30 минут до мягкости."},
  {id:203,name:"Холодник",category:"Обед",time:"15 минут",ingredients:["свёкла варёная","огурец","яйца","кефир","зелень"],steps:"1. Натри свёклу и огурец.\n2. Добавь нарезанные яйца.\n3. Залей кефиром, посоли, посыпь зеленью."},
  {id:204,name:"Суп с плавленым сыром и грибами",category:"Обед",time:"30 минут",ingredients:["грибы","картошка","плавленый сыр","лук"],steps:"1. Обжарь грибы с луком.\n2. Добавь картошку и воду, вари 15 минут.\n3. Вмешай сыр до растворения."},
  {id:205,name:"Луковый суп",category:"Обед",time:"40 минут",ingredients:["лук","бульон","хлеб","сыр"],steps:"1. Карамелизуй лук 25 минут.\n2. Влей бульон, вари 10 минут.\n3. Разлей по мискам, положи гренку с сыром, запеки."},
  {id:206,name:"Крем-суп из цветной капусты",category:"Обед",time:"30 минут",ingredients:["цветная капуста","картошка","сливки","лук"],steps:"1. Обжарь лук, добавь овощи.\n2. Залей водой, вари 20 минут.\n3. Пробей блендером, влей сливки."},
  {id:207,name:"Суп с чечевицей и шпинатом",category:"Обед",time:"35 минут",ingredients:["чечевица","шпинат","лук","чеснок","томатная паста"],steps:"1. Обжарь лук, чеснок и томат.\n2. Добавь чечевицу и воду, вари 25 минут.\n3. В конце брось шпинат."},
  {id:208,name:"Бульон с домашней лапшой",category:"Обед",time:"50 минут",ingredients:["курица","морковь","лук","мука","яйцо"],steps:"1. Свари бульон 30 минут.\n2. Замеси тесто из муки и яйца, раскатай, нарежь.\n3. Отвари лапшу в бульоне 5 минут."},
  {id:209,name:"Суп из кабачка с рисом",category:"Обед",time:"30 минут",ingredients:["кабачок","рис","лук","морковь","зелень"],steps:"1. Обжарь лук и морковь.\n2. Добавь кабачок и рис, залей водой.\n3. Вари 20 минут, посыпь зеленью."},
  {id:210,name:"Щи из квашеной капусты",category:"Обед",time:"50 минут",ingredients:["квашеная капуста","картошка","морковь","лук","мясо"],steps:"1. Свари мясо.\n2. Добавь картошку, вари 10 минут.\n3. Добавь капусту и зажарку, вари 20 минут."},
  {id:211,name:"Суп с фрикадельками и рисом",category:"Обед",time:"35 минут",ingredients:["фарш","рис","картошка","морковь","лук"],steps:"1. Слепи фрикадельки.\n2. Брось в кипящую воду с рисом, вари 10 минут.\n3. Добавь овощи, вари 15 минут."},
  {id:212,name:"Суп с гречкой и грибами",category:"Обед",time:"40 минут",ingredients:["гречка","грибы","картошка","лук","морковь"],steps:"1. Обжарь грибы с луком.\n2. Добавь гречку и картошку, залей водой.\n3. Вари 20 минут, добавь зелень."},
  {id:213,name:"Рассольник с курицей",category:"Обед",time:"55 минут",ingredients:["курица","соленые огурцы","перловка","картошка","морковь"],steps:"1. Свари курицу 25 минут.\n2. Добавь перловку, вари 15 минут.\n3. Добавь картошку и тёртые огурцы, вари 15 минут."},
  {id:214,name:"Суп с пельменями",category:"Обед",time:"25 минут",ingredients:["пельмени","картошка","морковь","лук","зелень"],steps:"1. Свари картошку с овощами 15 минут.\n2. Брось пельмени, вари 5 минут.\n3. Посыпь зеленью."},
  {id:215,name:"Молочный суп с рисом",category:"Обед",time:"20 минут",ingredients:["молоко","рис","сахар","сливочное масло"],steps:"1. Вари рис в воде 10 минут.\n2. Влей молоко, доведи до кипения.\n3. Добавь сахар и масло."},
  {id:216,name:"Суп с колбасой",category:"Обед",time:"30 минут",ingredients:["колбаса","картошка","лук","морковь","томатная паста"],steps:"1. Обжарь лук, морковь и томат.\n2. Добавь картошку и воду, вари 15 минут.\n3. Добавь нарезанную колбасу, прогрей 5 минут."},
  {id:217,name:"Суп из рыбных консервов",category:"Обед",time:"30 минут",ingredients:["рыбные консервы","картошка","морковь","лук","рис"],steps:"1. Свари картошку с рисом 15 минут.\n2. Добавь зажарку.\n3. Добавь консервы, прогрей 5 минут."},
  {id:218,name:"Суп с сырными клёцками",category:"Обед",time:"35 минут",ingredients:["сыр","яйцо","мука","картошка","морковь"],steps:"1. Свари картошку с морковью 15 минут.\n2. Смешай сыр, яйцо и муку.\n3. Чайной ложкой опускай клёцки, вари 7 минут."},
  {id:219,name:"Суп с овощами и вермишелью",category:"Обед",time:"25 минут",ingredients:["вермишель","картошка","морковь","лук","зелень"],steps:"1. Свари овощи 15 минут.\n2. Добавь вермишель, вари 5 минут.\n3. Посыпь зеленью."},
  {id:220,name:"Свекольник горячий",category:"Обед",time:"45 минут",ingredients:["свёкла","картошка","морковь","лук","сметана"],steps:"1. Свари картошку 15 минут.\n2. Добавь тушёную свёклу с зажаркой.\n3. Вари 15 минут, подавай со сметаной."},
  {id:301,name:"Котлеты из индейки",category:"Ужин",time:"30 минут",ingredients:["фарш индейки","лук","яйцо","хлеб","масло"],steps:"1. Смешай фарш с луком, яйцом и хлебом.\n2. Слепи котлеты.\n3. Обжарь по 4 минуты с каждой стороны."},
  {id:302,name:"Куриные сердечки в сметане",category:"Ужин",time:"40 минут",ingredients:["сердечки","лук","сметана","мука","масло"],steps:"1. Обжарь сердечки с луком 15 минут.\n2. Добавь муку, перемешай.\n3. Влей сметану, туши 15 минут."},
  {id:303,name:"Запеканка из макарон с сыром",category:"Ужин",time:"45 минут",ingredients:["макароны","сыр","яйца","молоко"],steps:"1. Отвари макароны.\n2. Взбей яйца с молоком.\n3. Смешай, посыпь сыром, запекай 25 минут при 180°C."},
  {id:304,name:"Тушёная картошка с мясом",category:"Ужин",time:"1 час",ingredients:["мясо","картошка","морковь","лук","томатная паста"],steps:"1. Обжарь мясо до корочки.\n2. Добавь овощи и томат.\n3. Залей водой, туши 45 минут."},
  {id:305,name:"Куриное филе в кляре",category:"Ужин",time:"25 минут",ingredients:["куриное филе","яйцо","мука","масло"],steps:"1. Нарежь филе полосками.\n2. Обмакни в яйцо, затем в муку.\n3. Обжарь по 3 минуты с каждой стороны."},
  {id:306,name:"Рис с курицей и овощами",category:"Ужин",time:"35 минут",ingredients:["рис","курица","морковь","лук","перец"],steps:"1. Обжарь курицу с овощами 10 минут.\n2. Добавь рис, обжарь 2 минуты.\n3. Залей 400 мл воды, вари под крышкой 20 минут."},
  {id:307,name:"Ленивые голубцы",category:"Ужин",time:"50 минут",ingredients:["фарш","капуста","рис","морковь","лук","томат"],steps:"1. Смешай фарш с рисом и нашинкованной капустой.\n2. Сформируй котлеты.\n3. Залей томатом с зажаркой, туши 30 минут."},
  {id:308,name:"Баклажаны запечённые с сыром",category:"Ужин",time:"35 минут",ingredients:["баклажан","сыр","помидор","чеснок","масло"],steps:"1. Нарежь баклажаны кружочками, посоли.\n2. Выложи слоями: баклажан, помидор, сыр.\n3. Запекай 25 минут при 190°C."},
  {id:309,name:"Пшённая каша с тыквой",category:"Ужин",time:"40 минут",ingredients:["пшено","тыква","молоко","масло","сахар"],steps:"1. Промой пшено.\n2. Смешай с тыквой и молоком.\n3. Вари 30 минут, добавь масло и сахар."},
  {id:310,name:"Стейк из куриной грудки на сковороде",category:"Ужин",time:"15 минут",ingredients:["куриная грудка","соль","перец","масло"],steps:"1. Отбей грудку.\n2. Посоли и поперчи.\n3. Обжарь на раскалённой сковороде по 4 минуты."},
  {id:311,name:"Макароны с тушёнкой",category:"Ужин",time:"20 минут",ingredients:["макароны","тушёнка","лук","масло"],steps:"1. Свари макароны.\n2. Обжарь лук с тушёнкой 5 минут.\n3. Смешай и прогрей."},
  {id:312,name:"Картошка с грибами на сковороде",category:"Ужин",time:"30 минут",ingredients:["картошка","грибы","лук","масло"],steps:"1. Обжарь грибы с луком 10 минут.\n2. Добавь нарезанную картошку.\n3. Жарь 15 минут, помешивая."},
  {id:313,name:"Гречка с тушёнкой",category:"Ужин",time:"25 минут",ingredients:["гречка","тушёнка","лук","масло"],steps:"1. Отвари гречку 15 минут.\n2. Обжарь лук с тушёнкой.\n3. Смешай и прогрей."},
  {id:314,name:"Омлет с колбасой",category:"Ужин",time:"12 минут",ingredients:["яйца","колбаса","молоко","масло"],steps:"1. Взбей яйца с молоком.\n2. Добавь нарезанную колбасу.\n3. Жарь под крышкой 5 минут."},
  {id:315,name:"Рисовая каша молочная",category:"Ужин",time:"25 минут",ingredients:["рис","молоко","сахар","масло"],steps:"1. Вари рис в воде 10 минут.\n2. Влей молоко, добавь сахар.\n3. Вари 10 минут, добавь масло."},
  {id:316,name:"Котлеты с подливой",category:"Ужин",time:"35 минут",ingredients:["фарш","лук","яйцо","хлеб","томатная паста"],steps:"1. Слепи и обжарь котлеты.\n2. В той же сковороде обжарь лук с томатом.\n3. Влей воду, потуши котлеты в соусе 10 минут."},
  {id:317,name:"Макароны с яйцом",category:"Ужин",time:"15 минут",ingredients:["макароны","яйца","масло","соль"],steps:"1. Свари макароны.\n2. Взбей яйца с солью.\n3. Смешай горячие макароны с яйцом и маслом."},
  {id:318,name:"Картофельная запеканка",category:"Ужин",time:"50 минут",ingredients:["картошка","яйцо","молоко","сыр"],steps:"1. Натри картошку.\n2. Смешай с яйцом и молоком.\n3. Посыпь сыром, запекай 40 минут при 180°C."},
  {id:319,name:"Курица с гречкой в горшочке",category:"Ужин",time:"60 минут",ingredients:["курица","гречка","морковь","лук"],steps:"1. Обжарь курицу с овощами.\n2. Переложи в горшочек, добавь гречку и воду.\n3. Запекай 45 минут при 180°C."},
  {id:320,name:"Плов с курицей",category:"Ужин",time:"45 минут",ingredients:["рис","курица","морковь","лук","масло"],steps:"1. Обжарь курицу с луком и морковью.\n2. Добавь рис, разровняй.\n3. Залей 400 мл воды, туши под крышкой 25 минут."},
  {id:321,name:"Тушёная капуста с мясом",category:"Ужин",time:"50 минут",ingredients:["капуста","мясо","морковь","лук","томатная паста"],steps:"1. Обжарь мясо 10 минут.\n2. Добавь капусту и зажарку.\n3. Туши 35 минут."},
  {id:322,name:"Куриные котлеты",category:"Ужин",time:"30 минут",ingredients:["куриный фарш","лук","яйцо","хлеб","масло"],steps:"1. Смешай фарш с луком, яйцом и хлебом.\n2. Слепи котлеты.\n3. Обжарь по 4 минуты с каждой стороны."},
  {id:323,name:"Рыбные палочки",category:"Ужин",time:"25 минут",ingredients:["рыбное филе","яйцо","мука","масло"],steps:"1. Нарежь филе полосками.\n2. Обмакни в яйцо, затем в муку.\n3. Обжарь по 3 минуты с каждой стороны."},
  {id:324,name:"Овощное рагу с картошкой",category:"Ужин",time:"40 минут",ingredients:["картошка","кабачок","морковь","лук","помидор"],steps:"1. Нарежь овощи кубиками.\n2. Обжарь лук и морковь.\n3. Добавь остальное, туши 25 минут."},
  {id:325,name:"Вермишель молочная",category:"Ужин",time:"15 минут",ingredients:["вермишель","молоко","сахар","масло"],steps:"1. Доведи молоко до кипения.\n2. Всыпь вермишель, вари 5 минут.\n3. Добавь сахар и масло."},
  {id:326,name:"Котлеты из овсянки",category:"Ужин",time:"30 минут",ingredients:["овсянка","яйцо","лук","масло"],steps:"1. Залей овсянку кипятком на 10 минут.\n2. Смешай с яйцом и луком.\n3. Обжарь по 3 минуты с каждой стороны."},
  {id:327,name:"Картошка с тушёнкой",category:"Ужин",time:"25 минут",ingredients:["картошка","тушёнка","лук"],steps:"1. Обжарь лук.\n2. Добавь нарезанную картошку и тушёнку.\n3. Туши под крышкой 20 минут."},
  {id:328,name:"Макароны с овощами",category:"Ужин",time:"30 минут",ingredients:["макароны","морковь","лук","перец"],steps:"1. Свари макароны.\n2. Обжарь овощи 10 минут.\n3. Смешай и прогрей."},
  {id:329,name:"Курица с рисом в духовке",category:"Ужин",time:"60 минут",ingredients:["курица","рис","морковь","лук"],steps:"1. Обжарь курицу с овощами.\n2. Выложи в форму, добавь рис и воду.\n3. Запекай 45 минут при 190°C."},
  {id:330,name:"Гречка с грибами",category:"Ужин",time:"30 минут",ingredients:["гречка","грибы","лук","масло"],steps:"1. Отвари гречку.\n2. Обжарь грибы с луком.\n3. Смешай."},
  {id:331,name:"Сырники в духовке",category:"Ужин",time:"30 минут",ingredients:["творог","яйцо","мука","сахар"],steps:"1. Смешай творог, яйцо, муку и сахар.\n2. Выложи на противень.\n3. Запекай 20 минут при 180°C."},
  {id:332,name:"Суп молочный с картошкой",category:"Ужин",time:"25 минут",ingredients:["картошка","молоко","лук","масло"],steps:"1. Отвари картошку с луком 15 минут.\n2. Влей молоко.\n3. Прогрей, добавь масло."},
  {id:333,name:"Запеканка из гречки",category:"Ужин",time:"45 минут",ingredients:["гречка","яйца","сыр","молоко"],steps:"1. Смешай варёную гречку с яйцами и молоком.\n2. Выложи в форму, посыпь сыром.\n3. Запекай 30 минут при 180°C."},
  {id:334,name:"Оладьи из картофеля",category:"Ужин",time:"25 минут",ingredients:["картошка","яйцо","мука","масло"],steps:"1. Натри картошку, отожми.\n2. Добавь яйцо и муку.\n3. Жарь оладьи по 3 минуты с каждой стороны."},
  {id:335,name:"Курица в сметане на сковороде",category:"Ужин",time:"30 минут",ingredients:["курица","сметана","лук","масло"],steps:"1. Обжарь курицу с луком.\n2. Залей сметаной.\n3. Туши 15 минут."},
  {id:336,name:"Макароны по-флотски с томатной пастой",category:"Ужин",time:"25 минут",ingredients:["макароны","фарш","лук","томатная паста"],steps:"1. Обжарь фарш с луком и томатом 15 минут.\n2. Свари макароны.\n3. Смешай и прогрей."},
  {id:337,name:"Рис с овощами и яйцом",category:"Ужин",time:"30 минут",ingredients:["рис","яйца","морковь","лук","горошек"],steps:"1. Обжарь овощи.\n2. Добавь варёный рис, перемешай.\n3. Вбей яйца, размешай до готовности."},
  {id:338,name:"Картофельные зразы с грибами",category:"Ужин",time:"50 минут",ingredients:["картошка","грибы","лук","яйцо","мука"],steps:"1. Сделай пюре из варёной картошки.\n2. Обжарь грибы с луком.\n3. Слепи зразы с начинкой, обжарь по 4 минуты."},
  {id:339,name:"Тушёные овощи с мясом",category:"Ужин",time:"55 минут",ingredients:["мясо","кабачок","баклажан","перец","помидор"],steps:"1. Обжарь мясо до корочки.\n2. Добавь нарезанные овощи.\n3. Туши 40 минут."},
  {id:340,name:"Курица с картошкой на сковороде",category:"Ужин",time:"40 минут",ingredients:["курица","картошка","лук","масло"],steps:"1. Обжарь курицу 10 минут.\n2. Добавь картошку и лук.\n3. Туши под крышкой 25 минут."},
  {id:341,name:"Макароны с сыром и яйцом",category:"Ужин",time:"20 минут",ingredients:["макароны","сыр","яйца","масло"],steps:"1. Свари макароны.\n2. Смешай с тёртым сыром и яйцом.\n3. Прогрей до расплавления сыра."},
  {id:342,name:"Гречка с молоком",category:"Ужин",time:"20 минут",ingredients:["гречка","молоко","сахар","масло"],steps:"1. Отвари гречку.\n2. Залей горячим молоком.\n3. Добавь сахар и масло."},
  {id:343,name:"Котлеты с рисом",category:"Ужин",time:"35 минут",ingredients:["фарш","рис","лук","яйцо","масло"],steps:"1. Смешай фарш с варёным рисом и луком.\n2. Слепи котлеты.\n3. Обжарь по 4 минуты с каждой стороны."},
  {id:344,name:"Овощное рагу с курицей",category:"Ужин",time:"45 минут",ingredients:["курица","кабачок","морковь","лук","помидор"],steps:"1. Обжарь курицу 10 минут.\n2. Добавь овощи.\n3. Туши 30 минут."},
  {id:345,name:"Вермишель с тушёнкой",category:"Ужин",time:"20 минут",ingredients:["вермишель","тушёнка","лук"],steps:"1. Свари вермишель.\n2. Обжарь лук с тушёнкой.\n3. Смешай."},
  {id:346,name:"Котлеты из картофеля с сыром",category:"Ужин",time:"30 минут",ingredients:["картошка","сыр","яйцо","мука","масло"],steps:"1. Сделай пюре.\n2. Смешай с тёртым сыром и яйцом.\n3. Слепи котлеты, обжарь по 3 минуты."},
  {id:347,name:"Рис с рыбой",category:"Ужин",time:"35 минут",ingredients:["рис","рыба","лук","морковь"],steps:"1. Обжарь рыбу с овощами 10 минут.\n2. Добавь рис и воду.\n3. Вари под крышкой 20 минут."},
  {id:348,name:"Макароны с грибами",category:"Ужин",time:"30 минут",ingredients:["макароны","грибы","лук","сметана"],steps:"1. Свари макароны.\n2. Обжарь грибы с луком, добавь сметану.\n3. Смешай."},
  {id:349,name:"Курица с макаронами",category:"Ужин",time:"35 минут",ingredients:["курица","макароны","лук","морковь"],steps:"1. Обжарь курицу с овощами 15 минут.\n2. Свари макароны.\n3. Смешай и прогрей."},
  {id:350,name:"Гречка с фаршем",category:"Ужин",time:"35 минут",ingredients:["гречка","фарш","лук","морковь"],steps:"1. Обжарь фарш с луком и морковью.\n2. Добавь гречку.\n3. Залей водой, туши 20 минут."},
  {id:351,name:"Картошка с яйцом на сковороде",category:"Ужин",time:"20 минут",ingredients:["картошка","яйца","масло","соль"],steps:"1. Нарежь и обжарь картошку 15 минут.\n2. Вбей яйца, размешай.\n3. Прогрей 3 минуты."},
  {id:352,name:"Пшённая каша на молоке",category:"Ужин",time:"30 минут",ingredients:["пшено","молоко","сахар","масло"],steps:"1. Промой пшено.\n2. Вари в молоке 25 минут.\n3. Добавь сахар и масло."},
  {id:353,name:"Тефтели с рисом в сметане",category:"Ужин",time:"45 минут",ingredients:["фарш","рис","лук","сметана"],steps:"1. Смешай фарш с рисом и луком.\n2. Слепи шарики, обжарь.\n3. Залей сметаной, туши 20 минут."},
  {id:354,name:"Запеканка из макарон с фаршем",category:"Ужин",time:"55 минут",ingredients:["макароны","фарш","лук","сыр","яйцо"],steps:"1. Отвари макароны.\n2. Обжарь фарш с луком.\n3. Выложи слоями, залей яйцом, посыпь сыром, запекай 30 минут при 180°C."},
  {id:355,name:"Овощное рагу с рисом",category:"Ужин",time:"40 минут",ingredients:["рис","кабачок","морковь","лук","помидор"],steps:"1. Обжарь овощи.\n2. Добавь рис и воду.\n3. Вари под крышкой 25 минут."},
  {id:356,name:"Курица в молочном соусе",category:"Ужин",time:"35 минут",ingredients:["курица","молоко","лук","мука"],steps:"1. Обжарь курицу с луком.\n2. Влей молоко с мукой.\n3. Туши 15 минут."},
  {id:357,name:"Макароны с курицей и грибами",category:"Ужин",time:"35 минут",ingredients:["макароны","курица","грибы","лук"],steps:"1. Свари макароны.\n2. Обжарь курицу с грибами и луком.\n3. Смешай."},
  {id:358,name:"Гречка с овощами",category:"Ужин",time:"35 минут",ingredients:["гречка","морковь","лук","перец"],steps:"1. Обжарь овощи.\n2. Добавь гречку.\n3. Залей водой, вари 20 минут."},
  {id:359,name:"Картофельное пюре с котлетой",category:"Ужин",time:"40 минут",ingredients:["картошка","молоко","масло","фарш котлетный"],steps:"1. Отвари и разомни картошку с молоком и маслом.\n2. Обжарь котлеты.\n3. Подавай вместе."},
  {id:360,name:"Рисовая запеканка с фаршем",category:"Ужин",time:"55 минут",ingredients:["рис","фарш","лук","яйца","сыр"],steps:"1. Отвари рис.\n2. Обжарь фарш с луком.\n3. Выложи слоями, залей яйцом, запекай 30 минут при 180°C."},
  {id:361,name:"Борщ с фасолью",category:"Обед",time:"1 час",ingredients:["свёкла","капуста","картошка","фасоль","морковь","лук"],steps:"1. Свари фасоль 30 минут.\n2. Добавь картошку и капусту, вари 15 минут.\n3. Добавь тушёную свёклу, вари 10 минут."},
  {id:362,name:"Суп с фрикадельками и вермишелью",category:"Обед",time:"30 минут",ingredients:["фарш","вермишель","картошка","морковь","лук"],steps:"1. Слепи фрикадельки, брось в кипяток.\n2. Добавь картошку, вари 15 минут.\n3. Добавь вермишель, вари 5 минут."},
  {id:363,name:"Щи с грибами",category:"Обед",time:"45 минут",ingredients:["капуста","грибы","картошка","морковь","лук"],steps:"1. Обжарь грибы с луком.\n2. Добавь картошку и воду, вари 15 минут.\n3. Добавь капусту и зажарку, вари 15 минут."},
  {id:364,name:"Суп с чечевицей и картофелем",category:"Обед",time:"40 минут",ingredients:["чечевица","картошка","морковь","лук"],steps:"1. Обжарь лук и морковь.\n2. Добавь чечевицу и картошку, залей водой.\n3. Вари 25 минут."},
  {id:365,name:"Уха из консервов",category:"Обед",time:"30 минут",ingredients:["рыбные консервы","картошка","лук","морковь","рис"],steps:"1. Свари картошку с рисом 15 минут.\n2. Добавь зажарку.\n3. Добавь консервы и зелень."},
  {id:366,name:"Куриный суп с вермишелью",category:"Обед",time:"35 минут",ingredients:["курица","вермишель","морковь","лук","зелень"],steps:"1. Свари курицу 20 минут.\n2. Добавь овощи, вари 10 минут.\n3. Добавь вермишель, вари до готовности."},
  {id:367,name:"Суп-пюре из тыквы с сухариками",category:"Обед",time:"35 минут",ingredients:["тыква","лук","сливки","хлеб"],steps:"1. Обжарь лук и тыкву.\n2. Залей водой, вари 20 минут.\n3. Пробей блендером, влей сливки, подавай с сухариками."},
  {id:368,name:"Рассольник с рисом",category:"Обед",time:"50 минут",ingredients:["соленые огурцы","рис","картошка","морковь","лук"],steps:"1. Свари картошку с рисом 15 минут.\n2. Добавь зажарку.\n3. Добавь тёртые огурцы, вари 10 минут."},
  {id:369,name:"Суп с клецками из манки",category:"Обед",time:"35 минут",ingredients:["курица","манка","яйцо","морковь","лук"],steps:"1. Свари курицу с овощами 25 минут.\n2. Смешай манку с яйцом.\n3. Чайной ложкой опускай клёцки, вари 5 минут."},
  {id:370,name:"Харчо с рисом",category:"Обед",time:"1 час",ingredients:["говядина","рис","лук","чеснок","томатная паста","грецкий орех"],steps:"1. Свари мясо 40 минут.\n2. Добавь рис, вари 15 минут.\n3. Добавь зажарку, орехи, чеснок и специи."},
  {id:371,name:"Суп гороховый с копчёностями",category:"Обед",time:"1.5 часа",ingredients:["горох","копчености","картошка","лук","морковь"],steps:"1. Замочи горох на ночь.\n2. Вари горох с копченостями 1 час.\n3. Добавь картошку и зажарку, вари 20 минут."},
  {id:372,name:"Окрошка на кефире",category:"Обед",time:"25 минут",ingredients:["колбаса","огурец","яйца","редис","кефир","сметана"],steps:"1. Нарежь ингредиенты кубиками.\n2. Смешай.\n3. Залей кефиром, добавь сметану и соль."},
  {id:373,name:"Свекольник с колбасой",category:"Обед",time:"20 минут",ingredients:["свёкла варёная","колбаса","огурец","яйца","кефир"],steps:"1. Натри свёклу и огурец.\n2. Добавь нарезанную колбасу и яйца.\n3. Залей кефиром."},
  {id:374,name:"Суп с рыбными фрикадельками",category:"Обед",time:"35 минут",ingredients:["рыбный фарш","картошка","морковь","лук","рис"],steps:"1. Слепи фрикадельки.\n2. Свари картошку с рисом 15 минут.\n3. Брось фрикадельки, вари 10 минут."},
  {id:375,name:"Молочный суп с овсянкой",category:"Обед",time:"15 минут",ingredients:["овсянка","молоко","сахар","масло"],steps:"1. Доведи молоко до кипения.\n2. Всыпь овсянку, вари 7 минут.\n3. Добавь сахар и масло."},
  {id:401,name:"Клафути с вишней",category:"Десерты",time:"45 минут",ingredients:["вишня","яйца","молоко","мука","сахар"],steps:"1. Выложи вишню в форму.\n2. Взбей яйца, молоко, муку и сахар.\n3. Залей, запекай 35 минут при 180°C."},
  {id:402,name:"Ленивый хачапури на сковороде",category:"Десерты",time:"20 минут",ingredients:["сыр","мука","яйцо","молоко","масло"],steps:"1. Смешай тёртый сыр, яйцо, муку и молоко.\n2. Вылей на сковороду.\n3. Жарь под крышкой по 5 минут с каждой стороны."},
  {id:403,name:"Творожные пончики",category:"Десерты",time:"30 минут",ingredients:["творог","мука","яйцо","сахар","масло"],steps:"1. Смешай творог, муку, яйцо и сахар.\n2. Скатай шарики.\n3. Обжарь во фритюре до золотистого цвета."},
  {id:404,name:"Шоколадный кекс в микроволновке",category:"Десерты",time:"10 минут",ingredients:["мука","какао","сахар","молоко","масло"],steps:"1. Смешай в кружке муку, какао и сахар.\n2. Добавь молоко и масло.\n3. Готовь в микроволновке 2 минуты."},
  {id:405,name:"Яблочные кольца в кляре",category:"Десерты",time:"20 минут",ingredients:["яблоко","яйцо","мука","молоко","масло"],steps:"1. Нарежь яблоко кольцами.\n2. Обмакни в кляр из яйца, муки и молока.\n3. Обжарь по 2 минуты с каждой стороны."},
  {id:406,name:"Домашнее мороженое из сливок",category:"Десерты",time:"10 минут + холод",ingredients:["сливки 33%","сгущёнка","ваниль"],steps:"1. Взбей сливки до пиков.\n2. Вмешай сгущёнку и ваниль.\n3. Заморозь на 4 часа."},
  {id:407,name:"Банановый пудинг",category:"Десерты",time:"15 минут + холод",ingredients:["банан","молоко","крахмал","сахар","ваниль"],steps:"1. Разомни банан.\n2. Прогрей молоко с крахмалом и сахаром до загустения.\n3. Смешай, охлади 2 часа."},
  {id:408,name:"Печенье на кефире",category:"Десерты",time:"30 минут",ingredients:["кефир","мука","сахар","масло","разрыхлитель"],steps:"1. Смешай кефир, масло и сахар.\n2. Добавь муку с разрыхлителем.\n3. Вырежи печенья, запекай 15 минут при 180°C."},
  {id:409,name:"Запеканка из тыквы с творогом",category:"Десерты",time:"50 минут",ingredients:["тыква","творог","яйца","манка","сахар"],steps:"1. Натри тыкву.\n2. Смешай с творогом, яйцами, манкой и сахаром.\n3. Запекай 35 минут при 180°C."},
  {id:410,name:"Кофейный мусс",category:"Десерты",time:"20 минут + холод",ingredients:["сливки","кофе растворимый","сахар","желатин"],steps:"1. Взбей сливки с сахаром.\n2. Раствори кофе в 2 ст.л. воды, добавь набухший желатин.\n3. Смешай, охлади 3 часа."},
  {id:411,name:"Сырники с бананом",category:"Десерты",time:"20 минут",ingredients:["творог","банан","яйцо","мука"],steps:"1. Разомни банан.\n2. Смешай с творогом, яйцом и мукой.\n3. Обжарь по 3 минуты с каждой стороны."},
  {id:412,name:"Оладьи на кефире",category:"Десерты",time:"25 минут",ingredients:["кефир","мука","яйцо","сахар","сода"],steps:"1. Смешай кефир, яйцо, сахар и соду.\n2. Добавь муку.\n3. Жарь оладьи по 2 минуты с каждой стороны."},
  {id:413,name:"Манник с яблоком",category:"Десерты",time:"55 минут",ingredients:["манка","кефир","яблоко","сахар","яйца"],steps:"1. Залей манку кефиром на 20 минут.\n2. Добавь сахар, яйца и тёртое яблоко.\n3. Запекай 40 минут при 180°C."},
  {id:414,name:"Творожная запеканка с манкой",category:"Десерты",time:"45 минут",ingredients:["творог","манка","яйца","сахар","сметана"],steps:"1. Смешай творог, манку, яйца и сахар.\n2. Выложи в форму, смажь сметаной.\n3. Запекай 35 минут при 180°C."},
  {id:415,name:"Пирог с творогом",category:"Десерты",time:"1 час",ingredients:["мука","творог","яйца","сахар","масло"],steps:"1. Замеси песочное тесто.\n2. Выложи творожную начинку.\n3. Запекай 40 минут при 180°C."},
  {id:416,name:"Компот из яблок и ягод",category:"Напитки",time:"25 минут",ingredients:["яблоки","ягоды","сахар","вода"],steps:"1. Нарежь яблоки.\n2. Залей 1.5 л воды, добавь ягоды и сахар.\n3. Вари 15 минут."},
  {id:417,name:"Морс из замороженных ягод",category:"Напитки",time:"15 минут",ingredients:["замороженные ягоды","сахар","вода"],steps:"1. Разомни ягоды.\n2. Залей кипятком.\n3. Добавь сахар, остуди."},
  {id:418,name:"Какао с корицей",category:"Напитки",time:"7 минут",ingredients:["молоко","какао","сахар","корица"],steps:"1. Прогрей молоко.\n2. Добавь какао, сахар и корицу.\n3. Размешай."},
  {id:419,name:"Ягодный компот на зиму",category:"Напитки",time:"30 минут",ingredients:["ягоды","сахар","вода"],steps:"1. Разложи ягоды по банкам.\n2. Залей кипящим сиропом.\n3. Закатай."},
  {id:420,name:"Чай с лимоном и мёдом",category:"Напитки",time:"10 минут",ingredients:["чай","лимон","мед"],steps:"1. Завари чай.\n2. Добавь дольку лимона.\n3. Добавь мёд."},
  {id:421,name:"Кисель из ягод",category:"Напитки",time:"25 минут",ingredients:["ягоды","сахар","крахмал","вода"],steps:"1. Свари ягоды с сахаром 10 минут.\n2. Разведи крахмал в холодной воде.\n3. Влей, помешивая, до загустения."},
  {id:422,name:"Кофе с молоком",category:"Напитки",time:"5 минут",ingredients:["кофе","молоко","сахар"],steps:"1. Свари кофе.\n2. Добавь горячее молоко.\n3. Добавь сахар."},
  {id:423,name:"Компот из замороженных ягод",category:"Напитки",time:"20 минут",ingredients:["замороженные ягоды","сахар","вода"],steps:"1. Залей ягоды 1.5 л воды.\n2. Добавь сахар.\n3. Вари 15 минут."},
  {id:424,name:"Смузи из яблока и сельдерея",category:"Напитки",time:"7 минут",ingredients:["яблоко","сельдерей","имбирь","вода"],steps:"1. Нарежь яблоко и сельдерей.\n2. Взбей с имбирём и водой.\n3. Подавай сразу."},
  {id:425,name:"Узвар с мёдом",category:"Напитки",time:"35 минут",ingredients:["сухофрукты","вода","мед"],steps:"1. Промой сухофрукты.\n2. Залей 1.5 л воды, доведи до кипения.\n3. Вари 20 минут, добавь мёд."},
  {id:426,name:"Айран с огурцом",category:"Напитки",time:"7 минут",ingredients:["йогурт","огурец","вода","соль","мята"],steps:"1. Натри огурец.\n2. Смешай с йогуртом и водой.\n3. Посоли, посыпь мятой."},
  {id:427,name:"Компот из сливы",category:"Напитки",time:"25 минут",ingredients:["слива","сахар","вода"],steps:"1. Промой сливы.\n2. Залей 1.5 л воды, добавь сахар.\n3. Вари 15 минут."},
  {id:428,name:"Чай с шиповником",category:"Напитки",time:"20 минут",ingredients:["шиповник","вода","мед"],steps:"1. Промой шиповник.\n2. Залей кипятком.\n3. Настаивай 15 минут, добавь мёд."},
  {id:429,name:"Молочный кисель",category:"Напитки",time:"15 минут",ingredients:["молоко","сахар","крахмал","ваниль"],steps:"1. Прогрей молоко с сахаром.\n2. Разведи крахмал в холодной воде.\n3. Влей, помешивая, до загустения."},
  {id:430,name:"Квас из ржаного хлеба",category:"Напитки",time:"2 дня",ingredients:["ржаной хлеб","вода","сахар","дрожжи"],steps:"1. Залей сухари кипятком, остуди.\n2. Добавь сахар и дрожжи.\n3. Настаивай 2 дня в тепле."},
  {id:431,name:"Соус сметанный с паприкой",category:"Соусы",time:"7 минут",ingredients:["сметана","паприка","чеснок","соль"],steps:"1. Измельчи чеснок.\n2. Смешай со сметаной и паприкой.\n3. Посоли."},
  {id:432,name:"Соус из томатной пасты",category:"Соусы",time:"10 минут",ingredients:["томатная паста","лук","чеснок","масло","специи"],steps:"1. Обжарь лук и чеснок.\n2. Добавь томатную пасту.\n3. Влей 50 мл воды, провари 5 минут."},
  {id:433,name:"Майонез на молоке",category:"Соусы",time:"5 минут",ingredients:["молоко","масло","горчица","лимон"],steps:"1. Налей молоко и масло в стакан.\n2. Взбей погружным блендером.\n3. Добавь горчицу и лимонный сок."},
  {id:434,name:"Соус из сметаны и горчицы",category:"Соусы",time:"5 минут",ingredients:["сметана","горчица","лимон","соль"],steps:"1. Смешай сметану и горчицу.\n2. Добавь лимонный сок.\n3. Посоли."},
  {id:435,name:"Томатный соус с базиликом",category:"Соусы",time:"20 минут",ingredients:["помидоры","базилик","чеснок","масло","соль"],steps:"1. Обжарь чеснок.\n2. Добавь помидоры, туши 15 минут.\n3. Добавь базилик и соль."},
  {id:436,name:"Соус из авокадо и сметаны",category:"Соусы",time:"7 минут",ingredients:["авокадо","сметана","лимон","чеснок","соль"],steps:"1. Разомни авокадо.\n2. Смешай со сметаной и чесноком.\n3. Добавь лимонный сок и соль."},
  {id:437,name:"Соус из печёного чеснока и йогурта",category:"Соусы",time:"35 минут",ingredients:["чеснок","йогурт","лимон","соль"],steps:"1. Запеки чеснок при 200°C 25 минут.\n2. Выдави зубчики.\n3. Смешай с йогуртом и лимонным соком."},
  {id:438,name:"Кисло-сладкий соус с мёдом",category:"Соусы",time:"12 минут",ingredients:["мёд","уксус","кетчуп","соевый соус","крахмал"],steps:"1. Смешай мёд, уксус, кетчуп и соевый соус.\n2. Доведи до кипения.\n3. Влей крахмал до загустения."},
  {id:439,name:"Соус из сыра и чеснока",category:"Соусы",time:"10 минут",ingredients:["сыр","чеснок","майонез","зелень"],steps:"1. Натри сыр.\n2. Измельчи чеснок и зелень.\n3. Смешай с майонезом."}
];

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
  document.getElementById('btn-theme-' + currentTheme).classList.add('active');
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
  document.getElementById('tab-' + tabId).style.display = 'block';
  if (tabId === 'favs') renderFavorites();
}

function saveProfile() {
  const name = document.getElementById('profile-name').value.trim();
  if (name) {
    userName = name;
    localStorage.setItem('userName', userName);
    document.getElementById('profile-status').innerText = "Имя сохранено!";
    setTimeout(() => document.getElementById('profile-status').innerText = "", 3000);
  }
}

function toggleFavorite(id) {
  const idx = favorites.indexOf(id);
  if (idx !== -1) favorites.splice(idx, 1);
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
    ? recipeComments.map(c => '<div class="comment-item"><strong>' + c.user + '</strong>' + c.text + '</div>').join('')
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
}

function closeModal(id) { document.getElementById(id).style.display = 'none'; }

function createRecipeHTML(recipe, isFavTab) {
  const isFav = favorites.includes(recipe.id);
  let realMissingText = "";
  if (!isFavTab) {
    const input = document.getElementById("input").value.toLowerCase();
    const userProducts = input.split(",").map(p => p.trim()).filter(p => p !== "");
    const missing = recipe.ingredients.filter(
      ing => !userProducts.some(p => ing.toLowerCase().includes(p) || p.includes(ing.toLowerCase()))
    );
    realMissingText = missing.length === 0
      ? '<span class="ok">Все есть!</span>'
      : '<span class="missing">Не хватает: ' + missing.join(", ") + '</span>';
  }
  return '<div class="recipe">' +
    '<span class="category-tag">' + recipe.category + ' · ⏱ ' + recipe.time + '</span>' +
    '<h3>' + recipe.name + '</h3>' +
    '<p><strong>Нужно:</strong> ' + recipe.ingredients.join(", ") + '</p>' +
    (isFavTab ? '' : '<p>' + realMissingText + '</p>') +
    '<p style="margin-top: 10px;"><strong>Как готовить:</strong>\n' + recipe.steps + '</p>' +
    '<div class="card-actions">' +
    '<button class="action-btn ' + (isFav ? 'fav-active' : '') + '" onclick="toggleFavorite(' + recipe.id + ')">' +
    (isFav ? '★ В избранном' : '☆ В избранное') + '</button>' +
    '<button class="action-btn" onclick="openComments(' + recipe.id + ', \'' + recipe.name.replace(/'/g, "\\'") + '\')">' +
    '💬 Комментарии (' + (comments[recipe.id] ? comments[recipe.id].length : 0) + ')</button>' +
    '</div></div>';
}

function renderCategories() {
  const cats = ["Все", ...new Set(recipes.map(r => r.category))];
  const container = document.getElementById("categories");
  container.innerHTML = cats.map(cat =>
    '<div class="category ' + (cat === activeCategory ? 'active' : '') + '" onclick="setCategory(\'' + cat + '\')">' + cat + '</div>'
  ).join("");
}

function setCategory(cat) { activeCategory = cat; renderCategories(); findRecipes(); }

function findRecipes() {
  const resultsDiv = document.getElementById("results");
  const input = document.getElementById("input").value.toLowerCase();
  const userProducts = input.split(",").map(p => p.trim()).filter(p => p !== "");
  const exact = [];
  const partial = [];
  for (const recipe of recipes) {
    if (activeCategory !== "Все" && recipe.category !== activeCategory) continue;
    const missing = recipe.ingredients.filter(
      ing => !userProducts.some(p => ing.toLowerCase().includes(p) || p.includes(ing.toLowerCase()))
    );
    if (userProducts.length === 0) {
      exact.push(recipe);
    } else if (missing.length === 0) {
      exact.push(recipe);
    } else if (missing.length <= 2) {
      partial.push({ recipe, missing });
    }
  }
  partial.sort((a, b) => a.missing.length - b.missing.length);
  let html = "";
  if (userProducts.length === 0) {
    html = exact.map(r => createRecipeHTML(r, false)).join("");
  } else {
    if (exact.length > 0) {
      html += '<p style="color:var(--accent); font-weight:600; margin-bottom:12px;">✅ Можно приготовить прямо сейчас (' + exact.length + ')</p>';
      html += exact.map(r => createRecipeHTML(r, false)).join('');
    }
    if (partial.length > 0) {
      if (exact.length > 0) html += '<p style="color:var(--text-muted); margin: 20px 0 12px; font-weight:600;">💡 Можно сварить, если докупить 1–2 продукта</p>';
      else html += '<p style="color:var(--text-muted); margin: 0 0 12px; font-weight:600;">💡 Похожие — можно сварить, если добавить</p>';
      html += partial.map(({ recipe, missing }) =>
        '<div class="recipe">' +
        '<span class="category-tag">' + recipe.category + ' · ⏱ ' + recipe.time + '</span>' +
        '<h3>' + recipe.name + '</h3>' +
        '<p><strong>Нужно:</strong> ' + recipe.ingredients.join(", ") + '</p>' +
        '<p><span class="missing">Не хватает: ' + missing.join(", ") + '</span></p>' +
        '<p style="margin-top: 10px;"><strong>Как готовить:</strong>\n' + recipe.steps + '</p>' +
        '<div class="card-actions">' +
        '<button class="action-btn ' + (favorites.includes(recipe.id) ? 'fav-active' : '') + '" onclick="toggleFavorite(' + recipe.id + ')">' +
        (favorites.includes(recipe.id) ? '★ В избранном' : '☆ В избранное') + '</button>' +
        '<button class="action-btn" onclick="openComments(' + recipe.id + ', \'' + recipe.name.replace(/'/g, "\\'") + '\')">' +
        '💬 Комментарии (' + (comments[recipe.id] ? comments[recipe.id].length : 0) + ')</button>' +
        '</div></div>'
      ).join('');
    }
    if (exact.length === 0 && partial.length === 0) {
      html = '<p class="empty">Ничего не нашлось. Попробуй ввести меньше продуктов или выбери другую категорию.</p>';
    }
  }
  resultsDiv.innerHTML = html || '<p class="empty">Введи продукты или выбери категорию</p>';
}

function randomRecipe() {
  let pool = recipes;
  if (activeCategory !== "Все") pool = recipes.filter(r => r.category === activeCategory);
  if (pool.length === 0) pool = recipes;
  const r = pool[Math.floor(Math.random() * pool.length)];
  document.getElementById("results").innerHTML = createRecipeHTML(r, false);
}

function resetAll() {
  document.getElementById("input").value = "";
  activeCategory = "Все";
  renderCategories();
  findRecipes();
}

document.addEventListener('DOMContentLoaded', function() {
  document.getElementById('profile-name').value = userName === "Гость" ? "" : userName;
  applyStyles();
  renderCategories();
  document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
});

  </script>
</body>
</html>
