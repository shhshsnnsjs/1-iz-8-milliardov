# 1-iz-8-milliardov

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>1 из 8 миллиардов</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  padding: 20px;
  background: #10151d;
  color: white;
  font-family: Arial, sans-serif;
}
h1 { text-align: center; font-size: 25px; }
.card {
  background: #1d2734;
  border-radius: 16px;
  padding: 16px;
  margin: 14px 0;
}
.stat { margin: 12px 0; }
.bar {
  height: 9px;
  background: #394657;
  border-radius: 10px;
  overflow: hidden;
}
.fill {
  height: 100%;
  background: #54c98a;
}
button {
  width: 100%;
  padding: 15px;
  border: 0;
  border-radius: 12px;
  background: #3988f5;
  color: white;
  font-size: 16px;
  font-weight: bold;
  margin-top: 10px;
}
button:active { opacity: .8; }
.muted { color: #aab6c5; }
</style>
</head>
<body>

<h1>🌍 1 из 8 миллиардов</h1>
<p class="muted" style="text-align:center">
Ты — один случайный человек на Земле.
</p>

<div class="card">
  <h2 id="name">Твой персонаж</h2>
  <p id="origin"></p>
  <p id="family"></p>
  <p id="job"></p>
  <h2 id="age">Возраст: 0</h2>
</div>

<div class="card">
  <h3>❤️ Состояние</h3>
  <div id="stats"></div>
  <p>💰 Деньги: <b id="money"></b></p>
</div>

<div class="card">
  <h3>📖 Что происходит в жизни</h3>
  <p id="event">Твоя история начинается...</p>
  <button onclick="nextYear()">Прожить следующий год</button>
  <button onclick="newLife()" style="background:#596779">
    Начать новую жизнь
  </button>
</div>

<div class="card">
  <h3>📚 Летопись жизни</h3>
  <div id="history">Твоя история ещё не написана.</div>
</div>

<script>
const countries = [
  ["Россия", "Москва"],
  ["Япония", "Токио"],
  ["США", "Нью-Йорк"],
  ["Бразилия", "Сан-Паулу"],
  ["Франция", "Париж"],
  ["Индия", "Мумбаи"],
  ["Германия", "Берлин"],
  ["Египет", "Каир"],
  ["Канада", "Торонто"],
  ["Австралия", "Сидней"]
];

const names = [
  "Александр", "Мария", "Даниил", "Анна",
  "Максим", "София", "Иван", "Алиса",
  "Марк", "Екатерина"
];

const jobs = [
  "Пока не работает",
  "Учитель",
  "Врач",
  "Программист",
  "Продавец",
  "Инженер",
  "Водитель",
  "Повар",
  "Предприниматель"
];

const events = [
  "Ты познакомился с новым человеком.",
  "В твоей жизни произошли перемены.",
  "Ты получил новые знания.",
  "Ты провёл время с семьёй.",
  "Ты нашёл новое увлечение.",
  "Тебя ждало неожиданное событие.",
  "Ты получил возможность заработать.",
  "Ты отправился в небольшое путешествие.",
  "Ты пережил непростой период.",
  "Этот год оказался довольно спокойным."
];

let person;

function random(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

function newLife() {
  const country = random(countries);

  person = {
    name: random(names),
    country: country[0],
    city: country[1],
    age: 0,
    money: Math.floor(Math.random() * 1000),
    health: 60 + Math.floor(Math.random() * 41),
    happiness: 40 + Math.floor(Math.random() * 61),
    intelligence: 30 + Math.floor(Math.random() * 71),
    job: "Пока не работает",
    history: []
  };

  document.getElementById("event").textContent =
    "Ты родился в городе " + person.city + ". Твоя жизнь начинается!";
  render();
}

function nextYear() {
  if (person.age >= 100) {
    document.getElementById("event").textContent =
      "Твоя история завершилась. Начни новую жизнь.";
    return;
  }

  person.age++;

  person.health += Math.floor(Math.random() * 15) - 8;
  person.happiness += Math.floor(Math.random() * 21) - 10;
  person.intelligence += Math.floor(Math.random() * 5);

  person.health = Math.max(0, Math.min(100, person.health));
  person.happiness = Math.max(0, Math.min(100, person.happiness));
  person.intelligence = Math.max(0, Math.min(100, person.intelligence));

  if (person.age >= 18 && person.job === "Пока не работает"
      && Math.random() < 0.35) {
    person.job = random(jobs.slice(1));
  }

  if (person.job !== "Пока не работает") {
    person.money += 1000 + Math.floor(Math.random() * 3000);
  } else {
    person.money += Math.floor(Math.random() * 200);
  }

  const event = random(events);

  person.history.unshift(
    "Возраст " + person.age + ": " + event
  );

  if (person.health <= 0) {
    document.getElementById("event").textContent =
      "Твоя жизнь закончилась в возрасте " + person.age + " лет.";
    render();
    return;
  }

  document.getElementById("event").textContent = event;
  render();
}

function render() {
  document.getElementById("name").textContent = person.name;
  document.getElementById("origin").textContent =
    "🌍 " + person.country + ", " + person.city;
  document.getElementById("family").textContent =
    "👨‍👩‍👧 Семья: случайная история";
  document.getElementById("job").textContent =
    "💼 Работа: " + person.job;
  document.getElementById("age").textContent =
    "Возраст: " + person.age;
  document.getElementById("money").textContent =
    person.money.toLocaleString("ru-RU") + " условных единиц";

  const stats = [
    ["❤️ Здоровье", person.health],
    ["😊 Счастье", person.happiness],
    ["🧠 Интеллект", person.intelligence]
  ];

  document.getElementById("stats").innerHTML =
    stats.map(([name, value]) => `
      <div class="stat">
        ${name}: ${value}/100
        <div class="bar">
          <div class="fill" style="width:${value}%"></div>
        </div>
      </div>
    `).join("");

  document.getElementById("history").innerHTML =
    person.history.length
      ? person.history.map(x => "<p>• " + x + "</p>").join("")
      : "История пока пуста.";
}

newLife();

if (window.Telegram?.WebApp) {
  Telegram.WebApp.ready();
  Telegram.WebApp.expand();
}
</script>
</body>
</html>
