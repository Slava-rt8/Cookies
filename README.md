[index.html](https://github.com/user-attachments/files/36281100/index.html)[index.html](https://github.com/user-attachments/files/36281088/index.html)
# Recipe-site-2-
   для нахождение рецептов в легком виде
[U<!DOCTYPE html>
<html lang="ru">
<head>
  <!-- ======================================================= -->
  <!-- ШАГ 1: НАЗВАНИЕ ВКЛАДКИ БРАУЗЕРА                        -->
  <!-- То, что написано в теге title, видно на вкладке сверху. -->
  <!-- ======================================================= -->
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Сайт с рецептами — Проект 9 класса</title>
  
  <style>
    /* ======================================================= -->
    /* ШАГ 2: ОФОРМЛЕНИЕ (CSS)                                 -->
    /* Тут настраивается внешний вид.                          -->
    /* Цвета фона и кнопок можно менять ниже.                  -->
    /* ======================================================= */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      /* ФОН САЙТА: можешь поменять цвета градиента в скобках */
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      padding: 20px;
      color: #333;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    
    .container {
      max-width: 700px;
      margin: 0 auto;
      background: white;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 20px 60px rgba(0,0,0,0.3);
      width: 100%;
    }
    
    h1 { font-size: 26px; margin-bottom: 8px; text-align: center; color: #333; }
    .subtitle { text-align: center; color: #888; font-size: 14px; margin-bottom: 20px; }
    
    input {
      width: 100%; padding: 14px; font-size: 16px;
      border: 2px solid #e0e0e0; border-radius: 12px;
      margin-bottom: 12px; transition: border 0.3s;
    }
    input:focus { outline: none; border-color: #667eea; }
    
    .buttons { display: flex; gap: 10px; margin-bottom: 15px; }
    
    button {
      flex: 1; padding: 14px; font-size: 15px; border: none;
      border-radius: 12px; cursor: pointer; font-weight: bold;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    button:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
    button:active { transform: translateY(0); }
    
    /* ЦВЕТА КНОПОК */
    .btn-find { background: #4CAF50; color: white; }
    .btn-random { background: #2196F3; color: white; }
    .btn-reset { background: #f44336; color: white; }
    
    .categories { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
    
    .category {
      padding: 8px 16px; background: #f0f0f0; border-radius: 20px;
      font-size: 13px; cursor: pointer; transition: all 0.2s;
      border: 2px solid transparent;
    }
    .category:hover { background: #e0e0e0; }
    .category.active { background: #667eea; color: white; border-color: #667eea; }
    
    .recipe {
      background: #f9f9f9; border-left: 5px solid #4CAF50;
      padding: 15px 18px; margin-bottom: 12px; border-radius: 10px;
      animation: slideIn 0.3s ease;
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .recipe h3 { font-size: 18px; margin-bottom: 8px; color: #333; }
    
    .recipe p {
      font-size: 14px; margin: 5px 0; color: #555; line-height: 1.5;
      white-space: pre-line; /* Эта строка делает так, чтобы шаги шли с новой строки (1., 2., 3.) */
    }
    
    .missing { color: #d9534f; font-weight: bold; }
    .ok { color: #4CAF50; font-weight: bold; }
    .empty { text-align: center; color: #999; margin-top: 25px; font-size: 15px; }
    
    .category-tag {
      display: inline-block; background: #e3f2fd; color: #1976d2;
      padding: 3px 10px; border-radius: 12px; font-size: 11px; margin-bottom: 8px;
    }
    
    /* СТИЛИ ДЛЯ ПОДПИСИ (ФУТЕРА) */
    .footer {
      text-align: center; margin-top: 30px; padding-top: 20px;
      border-top: 1px solid #eee; color: #888; font-size: 13px;
    }
    .footer strong { color: #333; }
    
    @media (max-width: 500px) {
      .container { padding: 20px; }
      h1 { font-size: 22px; }
      .buttons { flex-direction: column; }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- ======================================================= -->
    <!-- ШАГ 3: ЗАГОЛОВОК НА САМОМ САЙТЕ                         -->
    <!-- ======================================================= -->
    <h1>🍳 Что приготовить?</h1>
    <p class="subtitle">Введи продукты через запятую — покажу, что можно сделать</p>

    <input type="text" id="input" placeholder="например: яйца, мука, молоко">
    
    <div class="buttons">
      <button class="btn-find" onclick="findRecipes()">🔍 Найти</button>
      <button class="btn-random" onclick="randomRecipe()">🎲 Случайный</button>
      <button class="btn-reset" onclick="resetAll()">✕ Сброс</button>
    </div>

    <div class="categories" id="categories"></div>
    <div id="results"></div>

    <!-- ======================================================= -->
    <!-- ШАГ 4: ПОДПИСЬ ВНИЗУ САЙТА                              -->
    <!-- Впиши своё имя и класс в строку ниже (вместо квадратных -->
    <!-- скобок).                                                -->
    <!-- ======================================================= -->
    <div class="footer">
      <p>Проект по информатике · 2026</p>
      <p>Выполнил: <strong>[Вячеслав 9 класс]</strong></p>
    </div>
  </div>

  <script>
    /* ======================================================= -->
    /* ШАГ 5: БАЗА РЕЦЕПТОВ                                     -->
    /* Здесь хранятся все рецепты.                              -->
    /* name: название рецепта.                                  */
    /* category: категория (Завтраки, Супы и т.д.).             */
    /* time: сколько времени готовить.                          */
    /* ingredients: список продуктов (с граммовками).           */
    /* steps: подробные шаги (через \n — перенос строки).       */
    /*                                                          */
    /* ЧТОБЫ ДОБАВИТЬ СВОЙ РЕЦЕПТ:                              */
    /* Скопируй любой блок в { ... } и вставь перед ];          */
    /* ======================================================= */
    const recipes = [
      { 
        name: "Омлет", 
        category: "Завтраки", 
        time: "10 минут",
        ingredients: ["2 яйца", "50 мл молока", "соль", "масло"], 
        steps: "1. Взбей 2 яйца с 50 мл молока и щепоткой соли.\n2. Разогрей сковороду на среднем огне, добавь масло.\n3. Вылей смесь, накрой крышкой и жарь 3-4 минуты." 
      },
      { 
        name: "Яичница с помидорами", 
        category: "Завтраки", 
        time: "10 минут",
        ingredients: ["2 яйца", "1 помидор", "соль", "масло"], 
        steps: "1. Нарежь помидор кубиками и обжарь на масле 3 минуты.\n2. Вбей 2 яйца, посоли.\n3. Жарь, помешивая, ещё 2-3 минуты." 
      },
      { 
        name: "Сырники", 
        category: "Завтраки", 
        time: "20 минут",
        ingredients: ["200 г творога", "1 яйцо", "2 ст.л. муки", "1 ст.л. сахара"], 
        steps: "1. Смешай творог, яйцо, сахар и муку.\n2. Слепи сырники.\n3. Обжарь на среднем огне по 2-3 минуты с каждой стороны до золотистой корочки." 
      },
      { 
        name: "Овсянка с бананом", 
        category: "Завтраки", 
        time: "10 минут",
        ingredients: ["50 г овсянки", "200 мл молока", "1 банан"], 
        steps: "1. Залей овсянку молоком.\n2. Вари на медленном огне 5-7 минут, помешивая.\n3. Добавь нарезанный банан." 
      },
      { 
        name: "Бутерброд с сыром", 
        category: "Завтраки", 
        time: "3 минуты",
        ingredients: ["2 ломтика хлеба", "50 г сыра", "масло"], 
        steps: "1. Намажь хлеб маслом.\n2. Положи сверху ломтик сыра.\n3. Поставь в микроволновку на 30 секунд (или на 1 минуту), чтобы сыр расплавился." 
      },
      { 
        name: "Блины", 
        category: "Завтраки", 
        time: "30 минут",
        ingredients: ["200 г муки", "500 мл молока", "2 яйца", "1 ст.л. сахара", "щепотка соли"], 
        steps: "1. Взбей яйца с сахаром и солью.\n2. Добавь молоко и муку, размешай до однородности.\n3. Жарь на разогретой сковороде по 1-2 минуты с каждой стороны." 
      },
      { 
        name: "Паста с сыром", 
        category: "Паста", 
        time: "15 минут",
        ingredients: ["200 г макарон", "100 г сыра", "20 г масла"], 
        steps: "1. Вари макароны в кипящей воде 7-10 минут (до готовности).\n2. Слей воду.\n3. Добавь масло и тёртый сыр, перемешай." 
      },
      { 
        name: "Паста с томатным соусом", 
        category: "Паста", 
        time: "20 минут",
        ingredients: ["200 г макарон", "2 помидора", "2 зубчика чеснока", "масло"], 
        steps: "1. Обжарь чеснок на масле 1 минуту.\n2. Добавь нарезанные помидоры, туши 10 минут.\n3. Смешай с варёными макаронами." 
      },
      { 
        name: "Рис с овощами", 
        category: "Горячее", 
        time: "30 минут",
        ingredients: ["150 г риса", "1 морковь", "1 лук", "масло"], 
        steps: "1. Обжарь лук и морковь 5 минут.\n2. Добавь рис.\n3. Залей 300 мл воды, накрой крышкой и вари на медленном огне 15-20 минут." 
      },
      { 
        name: "Гречка с маслом", 
        category: "Горячее", 
        time: "20 минут",
        ingredients: ["150 г гречки", "20 г масла", "соль"], 
        steps: "1. Промой гречку.\n2. Залей 300 мл воды, доведи до кипения.\n3. Вари на медленном огне 15 минут, добавь масло и соль." 
      },
      { 
        name: "Плов", 
        category: "Горячее", 
        time: "50 минут",
        ingredients: ["200 г риса", "200 г мяса", "1 морковь", "1 лук", "масло"], 
        steps: "1. Обжарь мясо с луком и морковью 10 минут.\n2. Добавь рис.\n3. Залей 400 мл воды, туши на медленном огне 30 минут." 
      },
      { 
        name: "Куриный суп", 
        category: "Супы", 
        time: "40 минут",
        ingredients: ["300 г курицы", "2 картошки", "1 морковь", "1 лук", "соль"], 
        steps: "1. Свари курицу 20 минут, снимая пенку.\n2. Добавь нарезанные овощи.\n3. Вари ещё 20 минут, посоли." 
      },
      { 
        name: "Суп из овощей", 
        category: "Супы", 
        time: "35 минут",
        ingredients: ["2 картошки", "1 морковь", "1 лук", "100 г капусты", "соль"], 
        steps: "1. Нарежь овощи.\n2. Залей 1 л воды, доведи до кипения.\n3. Вари 25 минут на среднем огне, посоли." 
      },
      { 
        name: "Борщ", 
        category: "Супы", 
        time: "1 час",
        ingredients: ["1 свёкла", "200 г капусты", "2 картошки", "1 морковь", "1 лук", "300 г мяса"], 
        steps: "1. Свари мясо 40 минут.\n2. Добавь нарезанные овощи.\n3. Свёклу потуши отдельно с уксусом 10 минут, соедини с супом и вари ещё 10 минут." 
      },
      { 
        name: "Салат из помидоров", 
        category: "Салаты", 
        time: "5 минут",
        ingredients: ["2 помидора", "1 огурец", "соль", "масло"], 
        steps: "1. Нарежь овощи.\n2. Посоли.\n3. Заправь маслом и перемешай." 
      },
      { 
        name: "Салат с курицей", 
        category: "Салаты", 
        time: "20 минут",
        ingredients: ["200 г курицы", "1 огурец", "1 помидор", "2 ст.л. сметаны", "соль"], 
        steps: "1. Отвари курицу 20 минут, остуди и нарежь.\n2. Смешай с нарезанными овощами.\n3. Заправь сметаной." 
      },
      { 
        name: "Витаминный салат", 
        category: "Салаты", 
        time: "10 минут",
        ingredients: ["200 г капусты", "1 морковь", "масло", "соль"], 
        steps: "1. Нашинкуй капусту и натри морковь.\n2. Посоли и помни руками.\n3. Заправь маслом." 
      },
      { 
        name: "Котлеты", 
        category: "Горячее", 
        time: "30 минут",
        ingredients: ["300 г фарша", "1 лук", "1 яйцо", "ломтик хлеба", "соль"], 
        steps: "1. Смешай фарш с луком, яйцом и размоченным хлебом.\n2. Слепи котлеты.\n3. Обжарь на среднем огне по 4-5 минут с каждой стороны." 
      },
      { 
        name: "Курица в духовке", 
        category: "Горячее", 
        time: "45 минут",
        ingredients: ["500 г курицы", "соль", "перец", "масло"], 
        steps: "1. Натри курицу солью и перцем.\n2. Смажь маслом.\n3. Запекай в духовке при 200°C 40 минут." 
      },
      { 
        name: "Картошка жареная", 
        category: "Горячее", 
        time: "25 минут",
        ingredients: ["4 картошки", "масло", "соль"], 
        steps: "1. Нарежь картошку соломкой.\n2. Разогрей масло на сковороде.\n3. Жарь на среднем огне 15-20 минут до золотистой корочки." 
      },
      { 
        name: "Картошка в духовке", 
        category: "Горячее", 
        time: "35 минут",
        ingredients: ["4 картошки", "масло", "соль", "перец"], 
        steps: "1. Нарежь картошку.\n2. Смешай с маслом и специями.\n3. Запекай при 200°C 30 минут." 
      },
      { 
        name: "Рыба в духовке", 
        category: "Горячее", 
        time: "30 минут",
        ingredients: ["300 г рыбы", "0.5 лимона", "соль", "масло"], 
        steps: "1. Сбрызни рыбу лимоном.\n2. Посоли.\n3. Запекай при 180°C 25 минут." 
      },
      { 
        name: "Шарлотка", 
        category: "Выпечка", 
        time: "50 минут",
        ingredients: ["3 яблока", "200 г муки", "3 яйца", "150 г сахара"], 
        steps: "1. Взбей яйца с сахаром.\n2. Добавь муку.\n3. Выложи нарезанные яблоки в форму, залей тестом.\n4. Запекай 40 минут при 180°C." 
      },
      { 
        name: "Панкейки", 
        category: "Выпечка", 
        time: "20 минут",
        ingredients: ["200 г муки", "200 мл молока", "2 яйца", "1 ст.л. сахара", "масло"], 
        steps: "1. Смешай тесто.\n2. Жарь на сковороде с двух сторон по 2 минуты." 
      },
      { 
        name: "Банановый смузи", 
        category: "Перекусы", 
        time: "5 минут",
        ingredients: ["1 банан", "200 мл молока", "1 ст.л. мёда"], 
        steps: "1. Нарежь банан.\n2. Взбей в блендере с молоком и мёдом до однородности." 
      },
      { 
        name: "Фруктовый салат", 
        category: "Перекусы", 
        time: "10 минут",
        ingredients: ["1 яблоко", "1 банан", "1 апельсин", "100 г йогурта"], 
        steps: "1. Нарежь фрукты.\n2. Заправь йогуртом." 
      },
      { 
        name: "Сэндвич с курицей", 
        category: "Перекусы", 
        time: "5 минут",
        ingredients: ["2 ломтика хлеба", "100 г курицы", "0.5 огурца", "майонез"], 
        steps: "1. Нарежь курицу и огурец.\n2. Положи между ломтиками хлеба.\n3. Смажь майонезом." 
      },
      { 
        name: "Гренки", 
        category: "Перекусы", 
        time: "10 минут",
        ingredients: ["2 ломтика хлеба", "1 яйцо", "50 мл молока", "масло"], 
        steps: "1. Взбей яйцо с молоком.\n2. Обмакни хлеб в смесь.\n3. Обжарь на масле по 2 минуты с каждой стороны." 
      },
      { 
        name: "Тост с авокадо", 
        category: "Перекусы", 
        time: "5 минут",
        ingredients: ["1 ломтик хлеба", "0.5 авокадо", "соль", "лимон"], 
        steps: "1. Размять авокадо вилкой.\n2. Добавь сок лимона и соль.\n3. Намажь на поджаренный хлеб." 
      },
      { 
        name: "Йогурт с ягодами", 
        category: "Перекусы", 
        time: "3 минуты",
        ingredients: ["200 г йогурта", "100 г ягод", "1 ст.л. мёда"], 
        steps: "1. Смешай йогурт с ягодами.\n2. Добавь мёд по вкусу." 
      }
    ];

    let activeCategory = "Все";

    /* ======================================================= -->
    /* ШАГ 6: ЛОГИКА РАБОТЫ САЙТА (JavaScript)                  -->
    /* Эти функции срабатывают, когда ты жмёшь на кнопки.       -->
    /* ======================================================= */

    // Создает кнопки категорий
    function renderCategories() {
      const cats = ["Все", ...new Set(recipes.map(r => r.category))];
      const container = document.getElementById("categories");
      container.innerHTML = cats.map(cat => 
        `<div class="category ${cat === activeCategory ? 'active' : ''}" onclick="setCategory('${cat}')">${cat}</div>`
      ).join("");
    }

    // Переключает категорию
    function setCategory(cat) {
      activeCategory = cat;
      renderCategories();
      findRecipes();
    }

    // Ищет рецепты по продуктам (кнопка "Найти")
    function findRecipes() {
      const input = document.getElementById("input").value.toLowerCase();
      const userProducts = input.split(",").map(p => p.trim()).filter(p => p !== "");
      const resultsDiv = document.getElementById("results");

      if (userProducts.length === 0 && activeCategory === "Все") {
        resultsDiv.innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
        return;
      }

      let html = "";
      let found = false;

      recipes.forEach(recipe => {
        // Фильтр по категории
        if (activeCategory !== "Все" && recipe.category !== activeCategory) return;

        // Проверка, каких продуктов не хватает
        const missing = recipe.ingredients.filter(
          ing => !userProducts.some(p => ing.includes(p) || p.includes(ing))
        );

        // Показываем рецепт, если не хватает 0-2 продуктов
        const showByProducts = userProducts.length === 0 || missing.length <= 2;
        
        if (showByProducts) {
          found = true;
          const missingText = missing.length === 0
            ? '<span class="ok">✅ Всё есть!</span>'
            : `<span class="missing">Не хватает: ${missing.join(", ")}</span>`;

          html += `
            <div class="recipe">
              <span class="category-tag">${recipe.category} · ⏱ ${recipe.time || '~15 мин'}</span>
              <h3>${recipe.name}</h3>
              <p><strong>Нужно:</strong> ${recipe.ingredients.join(", ")}</p>
              <p>${missingText}</p>
              <p style="margin-top: 10px;"><strong>Как готовить:</strong>\n${recipe.steps}</p>
            </div>
          `;
        }
      });

      if (!found) {
        html = '<p class="empty">Ничего не нашлось. Попробуй добавить продукты или сменить категорию.</p>';
      }

      resultsDiv.innerHTML = html;
    }

    // Показывает случайный рецепт (кнопка "Случайный")
    function randomRecipe() {
      const r = recipes[Math.floor(Math.random() * recipes.length)];
      document.getElementById("results").innerHTML = `
        <div class="recipe">
          <span class="category-tag">${r.category} · ⏱ ${r.time || '~15 мин'}</span>
          <h3>🎲 ${r.name}</h3>
          <p><strong>Нужно:</strong> ${r.ingredients.join(", ")}</p>
          <p style="margin-top: 10px;"><strong>Как готовить:</strong>\n${r.steps}</p>
        </div>
      `;
    }

    // Сбрасывает всё (кнопка "Сброс")
    function resetAll() {
      document.getElementById("input").value = "";
      activeCategory = "Все";
      renderCategories();
      document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
    }

    // Запуск при загрузке
    renderCategories();
    document.getElementById("results").innerHTML = '<p class="empty">Введи продукты или выбери категорию</p>';
  </script>
</body>
</html>ploading index.html…]()
