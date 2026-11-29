# 1-iz-8-milliardov

const $ = id => document.getElementById(id);
const pick = arr => arr[Math.floor(Math.random() * arr.length)];
const rand = (a, b) => Math.floor(Math.random() * (b - a + 1)) + a;
const clamp = (n, min = 0, max = 100) =>
  Math.max(min, Math.min(max, n));

const countries = [
  ["Россия", "Москва"], ["Италия", "Рим"],
  ["Япония", "Токио"], ["Франция", "Париж"],
  ["США", "Нью-Йорк"], ["Великобритания", "Лондон"],
  ["Германия", "Берлин"], ["Испания", "Барселона"],
  ["Бразилия", "Рио-де-Жанейро"], ["Канада", "Торонто"],
  ["Турция", "Стамбул"], ["Южная Корея", "Сеул"],
  ["Египет", "Каир"], ["Австралия", "Сидней"],
  ["Индия", "Мумбаи"]
];

const firstNames = [
  "Александр", "Максим", "Даниил", "Артём", "Марк",
  "Иван", "Анна", "Мария", "София", "Алиса",
  "Екатерина", "Виктория"
];

const surnames = [
  "Иванов", "Смирнов", "Кузнецов", "Попов",
  "Соколов", "Петрова", "Волкова", "Морозова",
  "Лебедева", "Орлова"
];

const shop = [
  ["📱", "Смартфон", 50000],
  ["💻", "Ноутбук", 90000],
  ["👟", "Кроссовки", 12000],
  ["👕", "Модная одежда", 15000],
  ["⌚", "Умные часы", 20000],
  ["🎮", "Игровая приставка", 45000],
  ["🚲", "Велосипед", 35000],
  ["🏍", "Мотоцикл", 400000],
  ["🚗", "Автомобиль", 1800000],
  ["🏠", "Квартира", 8000000],
  ["🏡", "Большой дом", 25000000],
  ["💎", "Украшение", 150000]
];

const travels = [
  ["🇫🇷", "Париж", 120000],
  ["🇮🇹", "Рим", 100000],
  ["🇯🇵", "Токио", 180000],
  ["🇬🇧", "Лондон", 140000],
  ["🇺🇸", "Нью-Йорк", 200000],
  ["🇹🇷", "Стамбул", 60000],
  ["🇪🇸", "Барселона", 110000],
  ["🇦🇪", "Дубай", 130000],
  ["🇹🇭", "Бангкок", 150000],
  ["🇨🇭", "Цюрих", 170000]
];

const jobs = [
  ["Продавец", 40000],
  ["Учитель", 55000],
  ["Повар", 50000],
  ["Водитель", 60000],
  ["Врач", 120000],
  ["Программист", 160000],
  ["Инженер", 110000],
  ["Дизайнер", 90000],
  ["Предприниматель", 200000],
  ["Актёр", 130000],
  ["Юрист", 140000],
  ["Учёный", 115000]
];

const actions = [
  {
    icon: "📚", name: "Учиться",
    run() {
      game.intelligence += 5;
      game.happiness -= 2;
      return "Ты провёл время за обучением.";
    }
  },
  {
    icon: "🏋️", name: "Заняться спортом",
    run() {
      game.health += 7;
      game.happiness += 3;
      return "Ты потренировался и стал здоровее.";
    }
  },
  {
    icon: "🎬", name: "Сходить в кино",
    cost: 1500,
    run() {
      game.happiness += 8;
      return "Ты отлично провёл время в кино.";
    }
  },
  {
    icon: "😴", name: "Отдохнуть",
    run() {
      game.health += 8;
      game.happiness += 4;
      return "Ты хорошо отдохнул.";
    }
  },
  {
    icon: "🎨", name: "Найти хобби",
    run() {
      game.happiness += 7;
      game.intelligence += 2;
      return "Ты нашёл интересное увлечение.";
    }
  },
  {
    icon: "💼", name: "Подработать",
    run() {
      const earned = rand(3000, 12000);
      game.money += earned;
      return "Ты заработал " + earned.toLocaleString("ru-RU") + " ₽.";
    }
  },
  {
    icon: "👨‍👩‍👧", name: "Провести время с семьёй",
    run() {
      game.happiness += 7;
      return "Ты провёл хороший день с близкими.";
    }
  },
  {
    icon: "🌳", name: "Погулять в парке",
    run() {
      game.health += 3;
      game.happiness += 4;
      return "Ты прогулялся на свежем воздухе.";
    }
  }
];

let game;

function freshGame() {
  const origin = pick(countries);

  return {
    name: pick(firstNames) + " " + pick(surnames),
    country: origin[0],
    city: origin[1],
    age: 0,
    money: rand(500, 5000),
    health: 90,
    happiness: 80,
    intelligence: rand(30, 70),
    job: "Не работает",
    salary: 0,
    relationship: "Один / одна",
    partner: null,
    friends: [],
    children: 0,
    inventory: [],
    history: [],
    alive: true,
    yearEvent: "Ты только начинаешь свою жизнь."
  };
}

function addLog(message) {
  game.history.unshift("Возраст " + game.age + ": " + message);
  game.history = game.history.slice(0, 60);
}

function save() {
  try {
    localStorage.setItem("lifeGameSave", JSON.stringify(game));
  } catch (error) {
    console.error("Не удалось сохранить игру:", error);
  }
}

function load() {
  try {
    const saved = localStorage.getItem("lifeGameSave");
    if (saved) {
      const parsed = JSON.parse(saved);

      if (
        parsed &&
        typeof parsed.name === "string" &&
        Number.isFinite(parsed.age) &&
        Array.isArray(parsed.history) &&
        Array.isArray(parsed.inventory)
      ) {
        game = {
          ...freshGame(),
          ...parsed
        };
        render();
        return;
      }
    }
  } catch (error) {
    console.error("Ошибка загрузки сохранения:", error);
  }

  game = freshGame();
  addLog("Ты родился в городе " + game.city + ", " + game.country + ".");
  render();
  save();
}

function newGame() {
  game = freshGame();
  addLog("Ты родился в городе " + game.city + ", " + game.country + ".");
  render();
  save();
  show("actions");
}

function show(id) {
  const sections = [
    "actions", "shop", "travel",
    "people", "career", "inventory"
  ];

  sections.forEach(section => {
    const element = $(section);
    if (element) element.classList.add("hidden");
  });

  if ($(id)) $(id).classList.remove("hidden");
}

function canPlay() {
  if (!game || !game.alive) {
    alert("Эта жизнь уже завершилась. Начни новую жизнь.");
    return false;
  }
  return true;
}

function checkAge(min, max = 110) {
  if (game.age < min || game.age > max) {
    alert("Это действие сейчас недоступно по возрасту.");
    return false;
  }
  return true;
}

function checkMoney(amount) {
  if (game.money < amount) {
    alert("Не хватает денег! Нужно ещё " +
      (amount - game.money).toLocaleString("ru-RU") + " ₽.");
    return false;
  }
  return true;
}

function doAction(index) {
  if (!canPlay()) return;

  const action = actions[index];
  if (!action) return;

  if (!checkAge(5)) return;

  const cost = action.cost || 0;
  if (!checkMoney(cost)) return;

  game.money -= cost;

  const result = action.run();

  game.health = clamp(game.health);
  game.happiness = clamp(game.happiness);
  game.intelligence = clamp(game.intelligence);

  addLog(result);
  render();
  save();
}

function buy(index) {
  if (!canPlay() || !checkAge(6)) return;

  const item = shop[index];
  if (!item) return;
  if (!checkMoney(item[2])) return;

  game.money -= item[2];
  game.inventory.push(item[0] + " " + item[1]);
  game.happiness = clamp(game.happiness + 3);

  addLog("Ты купил: " + item[1] + ".");
  render();
  save();
}

function travel(index) {
  if (!canPlay() || !checkAge(6)) return;

  const destination = travels[index];
  if (!destination) return;
  if (!checkMoney(destination[2])) return;

  game.money -= destination[2];
  game.city = destination[1];
  game.happiness = clamp(game.happiness + 12);

  addLog("Ты отправился в путешествие: " + destination[1] + ".");
  render();
  save();
}

function meet() {
  if (!canPlay() || !checkAge(16)) return;

  const person = pick(firstNames) + " " + pick(surnames);

  if (game.friends.includes(person) || person === game.name) {
    alert("Попробуй познакомиться ещё раз!");
    return;
  }

  game.friends.push(person);
  game.happiness = clamp(game.happiness + 5);

  addLog("Ты познакомился с человеком по имени " + person + ".");

  if (!game.partner && Math.random() < 0.35) {
    game.partner = person;
    game.relationship = "В отношениях";
    addLog("Между вами возникла симпатия!");
  }

  render();
  save();
}

function marry() {
  if (!canPlay()) return;
  if (!checkAge(18)) return;

  if (!game.partner) {
    alert("Сначала познакомься с кем-нибудь!");
    return;
  }

  if (game.relationship === "В браке") {
    alert("Ты уже состоишь в браке.");
    return;
  }

  game.relationship = "В браке";
  game.happiness = clamp(game.happiness + 15);

  addLog("Ты сыграл свадьбу с " + game.partner + "!");
  render();
  save();
}

function haveChild() {
  if (!canPlay()) return;
  if (!checkAge(18, 55)) return;

  if (game.relationship !== "В браке" || !game.partner) {
    alert("Для этого события нужен супруг или супруга.");
    return;
  }

  game.children++;
  game.happiness = clamp(game.happiness + 12);

  addLog("В твоей семье появился ребёнок! Детей: " + game.children + ".");
  render();
  save();
}

function breakUp() {
  if (!canPlay()) return;

  if (!game.partner) {
    alert("У тебя сейчас нет отношений.");
    return;
  }

  if (!confirm("Ты действительно хочешь расстаться?")) return;

  addLog("Ты расстался с " + game.partner + ".");
  game.partner = null;
  game.relationship = "Один / одна";

  render();
  save();
}

function chooseJob(index) {
  if (!canPlay() || !checkAge(16)) return;

  const job = jobs[index];
  if (!job) return;

  game.job = job[0];
  game.salary = job[1];

  addLog("Ты устроился на работу: " + job[0] + ".");
  render();
  save();
}

function nextYear() {
  if (!canPlay()) return;

  if (game.age >= 100) {
    finishLife();
    return;
  }

  game.age++;

  game.health = clamp(game.health + rand(-7, 4));
  game.happiness = clamp(game.happiness + rand(-5, 5));
  game.intelligence = clamp(game.intelligence + rand(0, 2));

  if (game.job !== "Не работает") {
    game.money += game.salary * 12;
  }

  if (game.age < 7) {
    game.yearEvent = "Ты растёшь, играешь и познаёшь мир.";
  } else if (game.age < 16) {
    game.yearEvent = pick([
      "Ты пошёл в школу.",
      "Ты нашёл новых друзей.",
      "Ты начал лучше учиться.",
      "Ты открыл для себя новое увлечение."
    ]);
  } else if (game.age < 25) {
    game.yearEvent = pick([
      "Ты думаешь о будущем.",
      "Ты пробуешь себя в новых делах.",
      "Ты встретил интересных людей.",
      "Ты становишься самостоятельнее."
    ]);
  } else {
    game.yearEvent = pick([
      "Год принёс новые возможности.",
      "Ты многое понял о жизни.",
      "В твоей жизни произошли перемены.",
      "Ты провёл время с близкими."
    ]);
  }

  if (game.age === 18) {
    addLog("Ты стал совершеннолетним.");
  }

  if (game.age === 65) {
    addLog("Ты достиг пенсионного возраста.");
  }

  if (game.health <= 0 || game.age >= 100) {
    finishLife();
    return;
  }

  addLog(game.yearEvent);
  render();
  save();
}

function finishLife() {
  game.alive = false;
  game.yearEvent = "Твоя жизнь завершилась. Тебе было " +
    game.age + " лет.";

  addLog("Конец жизни. Прожито " + game.age + " лет.");
  render();
  save();
  alert(game.yearEvent);
}

function restart() {
  if (!confirm("Начать новую жизнь? Старое сохранение будет заменено.")) {
    return;
  }

  newGame();
}

function escapeHTML(value) {
  return String(value).replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#039;"
  })[char]);
}

function render() {
  if (!game) return;

  $("name").textContent = game.name;
  $("place").textContent = "📍 " + game.city + ", " + game.country;
  $("job").textContent = "💼 " + game.job;
  $("age").textContent = game.age + " лет";
  $("money").textContent = game.money.toLocaleString("ru-RU") + " ₽";

  $("avatar").textContent =
    game.age < 3 ? "👶" :
    game.age < 13 ? "🧒" :
    game.age < 20 ? "🧑" :
    game.age < 60 ? "🧑‍💼" : "👴";

  $("yearEvent").textContent = game.yearEvent;

  const stats = [
    ["❤️ Здоровье", game.health],
    ["😊 Счастье", game.happiness],
    ["🧠 Интеллект", game.intelligence]
  ];

  $("stats").innerHTML = stats.map(stat => `
    <div class="stat">
      ${stat[0]} <b>${stat[1]}/100</b>
      <div class="track">
        <div class="fill" style="width:${stat[1]}%"></div>
      </div>
    </div>
  `).join("") + `
    <div class="stat">👨‍👩‍👧 Семья <b>${game.children} детей</b></div>
  `;

  $("actionList").innerHTML = actions.map((action, i) => `
    <div class="action">
      <div>
        <b>${action.icon} ${action.name}</b>
        <div class="muted">
          ${action.cost ? "Стоимость: " + action.cost.toLocaleString("ru-RU") + " ₽" : "Выбери это занятие"}
        </div>
      </div>
      <button onclick="doAction(${i})" ${!game.alive ? "disabled" : ""}>Выбрать</button>
    </div>
  `).join("");

  $("shopList").innerHTML = shop.map((item, i) => `
    <div class="action">
      <div>
        <b>${item[0]} ${item[1]}</b>
        <div class="price">${item[2].toLocaleString("ru-RU")} ₽</div>
      </div>
      <button onclick="buy(${i})" ${!game.alive ? "disabled" : ""}>Купить</button>
    </div>
  `).join("");

  $("travelList").innerHTML = travels.map((item, i) => `
    <div class="action">
      <div>
        <b>${item[0]} ${item[1]}</b>
        <div class="price">${item[2].toLocaleString("ru-RU")} ₽</div>
      </div>
      <button onclick="travel(${i})" ${!game.alive ? "disabled" : ""}>Поехать</button>
    </div>
  `).join("");

  $("relationship").textContent =
    "❤️ " + game.relationship +
    (game.partner ? " — " + game.partner : "") +
    " · Детей: " + game.children;

  $("peopleList").innerHTML = `
    <p class="muted">Знакомства: ${game.friends.length}</p>
    <button class="primary" style="width:100%" onclick="meet()" ${!game.alive ? "disabled" : ""}>🤝 Познакомиться</button>
    <button class="green" style="width:100%;margin-top:8px" onclick="marry()" ${!game.alive ? "disabled" : ""}>💍 Пожениться</button>
    <button style="width:100%;margin-top:8px" onclick="haveChild()" ${!game.alive ? "disabled" : ""}>👶 Завести ребёнка</button>
    <button class="danger" style="width:100%;margin-top:8px" onclick="breakUp()" ${!game.alive ? "disabled" : ""}>💔 Расстаться</button>
    <h3 style="margin-top:15px">Твои знакомые</h3>
    ${game.friends.length
      ? game.friends.map(name => "<p>👤 " + escapeHTML(name) + "</p>").join("")
      : "<p class='muted'>Пока нет знакомых.</p>"}
  `;

  $("careerInfo").textContent =
    game.job === "Не работает"
      ? "У тебя пока нет работы. Выбери профессию ниже."
      : "Твоя профессия: " + game.job +
        ". Зарплата: " + game.salary.toLocaleString("ru-RU") + " ₽ в месяц.";

  $("careerList").innerHTML = jobs.map((job, i) => `
    <div class="action">
      <div>
        <b>💼 ${job[0]}</b>
        <div class="price">${job[1].toLocaleString("ru-RU")} ₽ / месяц</div>
      </div>
      <button onclick="chooseJob(${i})" ${!game.alive ? "disabled" : ""}>Устроиться</button>
    </div>
  `).join("");

  $("inventoryList").innerHTML = game.inventory.length
    ? game.inventory.map(item => "<p>• " + escapeHTML(item) + "</p>").join("")
    : "<p class='muted'>Пока у тебя нет покупок.</p>";

  $("log").innerHTML = game.history.length
    ? game.history.map(item => "<p>" + escapeHTML(item) + "</p>").join("")
    : "<p>История пока пуста.</p>";

  const yearButton = document.querySelector(
    'button[onclick="nextYear()"]'
  );

  if (yearButton) {
    yearButton.disabled = !game.alive;
    yearButton.textContent = game.alive
      ? "Прожить следующий год →"
      : "Жизнь завершена";
  }
}

load();

if (window.Telegram && window.Telegram.WebApp) {
  Telegram.WebApp.ready();
  Telegram.WebApp.expand();
}

