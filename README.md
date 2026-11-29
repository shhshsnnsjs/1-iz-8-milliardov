# 1-iz-8-milliardov

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta name="theme-color" content="#10172b">
<title>1 из 8 миллиардов</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root {
  --bg:#0d1426; --panel:#17223a; --panel2:#263451;
  --text:#f4f6ff; --muted:#a4b0ca; --purple:#8878ff;
  --green:#4bd2a0; --red:#ff7188;
}
* { box-sizing:border-box; }
body {
  margin:0; background:radial-gradient(ellipse at top,#202d59,#0d1426 65%);
  color:var(--text); font:15px system-ui,sans-serif; min-height:100vh;
}
header {
  position:sticky; top:0; z-index:5; padding:15px;
  background:#0d1426ed; border-bottom:1px solid #ffffff15;
}
h1 { margin:0; font-size:20px; }
header small { color:var(--muted); }
main { max-width:760px; margin:auto; padding:14px 14px 100px; }
.hero {
  padding:18px; border-radius:22px;
  background:linear-gradient(135deg,#6558ce,#294678);
}
.heroTop { display:flex; justify-content:space-between; gap:12px; }
.age { font-size:36px; font-weight:900; }
.muted { color:#d5d9f5; }
.pills { display:flex; gap:7px; flex-wrap:wrap; margin-top:13px; }
.pill { font-size:11px; padding:6px 9px; border-radius:30px; background:#ffffff20; }
.stats { display:grid; grid-template-columns:repeat(2,1fr); gap:9px; margin-top:13px; }
.stat,.card,.item { background:var(--panel); border:1px solid #ffffff10; border-radius:15px; padding:12px; }
.statTop { display:flex; justify-content:space-between; color:var(--muted); font-size:12px; }
.statTop b { color:white; }
.bar { height:6px; background:#ffffff16; border-radius:8px; margin-top:8px; overflow:hidden; }
.bar i { display:block; height:100%; background:linear-gradient(90deg,#8b7cff,#4bd2a0); }
.section { display:flex; justify-content:space-between; align-items:center; margin:19px 0 10px; }
.section h2 { font-size:17px; margin:0; }
.section small { color:var(--muted); }
.page { display:none; }
.page.active { display:block; }
.grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:9px; }
.action {
  background:var(--panel); color:white; border:1px solid #ffffff13;
  border-radius:15px; text-align:left; padding:12px; min-height:92px;
}
.action span { font-size:21px; }
.action b { display:block; margin:5px 0; }
.action small { color:var(--muted); font-size:11px; }
.btn {
  border:0; border-radius:12px; background:var(--purple); color:white;
  padding:11px 13px; font-weight:750; font-size:13px; width:100%; margin-top:8px;
}
.btn.secondary { background:var(--panel2); }
.btn.green { background:#187b60; }
.btn.red { background:#873c52; }
.btn:disabled { opacity:.35; }
.item { margin-bottom:9px; }
.row { display:flex; justify-content:space-between; align-items:center; gap:8px; }
.item p { color:var(--muted); font-size:12px; margin:6px 0; }
.tag { background:#ffffff12; color:#d4d7ff; border-radius:30px; padding:4px 8px; font-size:11px; }
.notice { background:#332e58; border-radius:13px; padding:11px; color:#e3e0ff; font-size:12px; margin:10px 0; }
.log { background:#111c30; border-left:3px solid var(--purple); padding:11px; border-radius:12px; margin-bottom:8px; font-size:13px; }
.log small { display:block; color:var(--muted); margin-top:4px; }
.empty { text-align:center; color:var(--muted); padding:22px; }
.tabs {
  position:fixed; bottom:0; left:0; right:0; z-index:10;
  display:flex; background:#111a2ced; border-top:1px solid #ffffff16;
  padding:7px 3px calc(7px + env(safe-area-inset-bottom));
}
.tab {
  flex:1; background:none; border:0; color:var(--muted);
  font-size:10px; padding:4px 1px; display:flex;
  align-items:center; flex-direction:column; gap:3px;
}
.tab b { font-size:19px; font-weight:500; }
.tab.active { color:#bcb3ff; }
footer { text-align:center; color:#697693; font-size:11px; padding:20px; }
@media(min-width:600px) {
  .grid { grid-template-columns:repeat(3,1fr); }
  .stats { grid-template-columns:repeat(3,1fr); }
}
</style>
</head>
<body>

<header>
  <h1>🌍 1 из 8 миллиардов</h1>
  <small>Симулятор одной человеческой жизни</small>
</header>

<main>
<div class="hero">
  <div class="heroTop">
    <div>
      <div class="muted" id="personName">Новая жизнь</div>
      <div class="age"><span id="age">0</span> лет</div>
      <div class="muted" id="bio">История начинается</div>
    </div>
    <div style="text-align:right">
      <div class="muted">Деньги</div>
      <b style="font-size:24px" id="money">€0</b>
      <div class="muted" id="place">Рим, Италия</div>
    </div>
  </div>
  <div class="pills">
    <span class="pill" id="status">👶 Младенец</span>
    <span class="pill" id="job">Без профессии</span>
    <span class="pill" id="family">Один / одна</span>
  </div>
</div>

<div class="stats" id="stats"></div>

<div id="pages">

<section class="page active" id="page-home">
  <div class="section"><h2>Твои действия</h2><small>Выбери занятие</small></div>
  <div class="notice">Каждый год выбирай занятия, следи за здоровьем и деньгами. Затем нажми «Прожить год».</div>
  <div class="grid" id="actions"></div>
  <button class="btn green" onclick="nextYear()">⏩ Прожить следующий год</button>
  <button class="btn secondary" onclick="randomEvent()">🎲 Случайное событие</button>
</section>

<section class="page" id="page-career">
  <div class="section"><h2>🎓 Учёба и карьера</h2></div>
  <div id="careers"></div>
</section>

<section class="page" id="page-people">
  <div class="section"><h2>❤️ Люди и семья</h2><small id="peopleCount"></small></div>
  <div class="card" id="relationship"></div>
  <button class="btn" onclick="meet()">🤝 Познакомиться с человеком</button>
  <div id="people"></div>
</section>

<section class="page" id="page-travel">
  <div class="section"><h2>✈️ Путешествия</h2></div>
  <div id="destinations"></div>
</section>

<section class="page" id="page-items">
  <div class="section"><h2>🛍️ Магазин</h2><small id="cash"></small></div>
  <div id="shop"></div>
  <div class="section"><h2>🎒 Инвентарь</h2></div>
  <div id="inventory"></div>
</section>

<section class="page" id="page-diary">
  <div class="section"><h2>📖 Летопись жизни</h2><small id="logCount"></small></div>
  <div id="diary"></div>
  <button class="btn secondary" onclick="downloadSave()">Скачать сохранение</button>
  <button class="btn red" onclick="newLife()">Начать новую жизнь</button>
</section>

</div>
<footer>Каждая жизнь — отдельная история.</footer>
</main>

<nav class="tabs">
  <button class="tab active" data-page="home"><b>🏠</b>Главная</button>
  <button class="tab" data-page="career"><b>💼</b>Карьера</button>
  <button class="tab" data-page="people"><b>❤️</b>Люди</button>
  <button class="tab" data-page="travel"><b>🌍</b>Мир</button>
  <button class="tab" data-page="items"><b>🎒</b>Вещи</button>
  <button class="tab" data-page="diary"><b>📖</b>История</button>
</nav>

<script>
'use strict';

const $ = id => document.getElementById(id);
const rand = (a,b) => Math.floor(Math.random()*(b-a+1))+a;
const pick = a => a[rand(0,a.length-1)];
const clamp = (n,a=0,b=100) => Math.max(a,Math.min(b,n));
const money = n => '€'+Math.floor(n).toLocaleString('ru-RU');

const firstNames = ['Алекс','Мария','Даниил','София','Марк','Анна','Лука','Ева','Давид','Алиса','Матео','Эмма'];
const lastNames = ['Романо','Новак','Морено','Сильва','Мартин','Попов','Беннет','Коста'];

const jobs = [
 ['Курьер',15,0,0],['Продавец',18,0,0],['Официант',21,10,0],
 ['Дизайнер',35,30,1],['Программист',52,40,1],
 ['Учитель',34,35,2],['Инженер',48,45,2],
 ['Врач',65,55,3],['Учёный',60,70,3],
 ['Предприниматель',75,55,2]
];

const places = [
 ['Париж','Франция',420],['Барселона','Испания',350],
 ['Берлин','Германия',390],['Токио','Япония',1100],
 ['Лондон','Великобритания',600],['Прага','Чехия',310],
 ['Нью-Йорк','США',950],['Стамбул','Турция',280],
 ['Бали','Индонезия',850],['Лиссабон','Португалия',370]
];

const goods = [
 ['📱','Смартфон',500],['💻','Ноутбук',950],
 ['🚲','Велосипед',260],['🚗','Автомобиль',8500],
 ['🏠','Собственное жильё',45000],['🎸','Гитара',180],
 ['🐕','Питомец',300],['📚','Книги',45]
];

let g;

function fresh() {
 return {
  name:pick(firstNames)+' '+pick(lastNames),
  origin:pick(['Италия','Польша','Испания','Канада','Бразилия','Япония','Германия','Франция']),
  age:0,year:1,money:0,health:85,happy:75,energy:90,
  int:40,looks:50,fitness:35,place:'Рим, Италия',
  job:null,education:0,partner:null,children:0,
  people:[],inventory:[],visited:['Рим'],events:[],
  dead:false,difficulty:pick(['Лёгкая','Обычная','Сложная'])
 };
}

function save() {
 try { localStorage.setItem('one8b-life',JSON.stringify(g)); } catch(e) {}
}

function record(text,detail='') {
 g.events.unshift({age:g.age,text,detail});
 if(g.events.length>300) g.events.pop();
 save();
}

function stat(label,key,emoji) {
 let v=Math.round(g[key]);
 return `<div class="stat">
  <div class="statTop"><span>${emoji} ${label}</span><b>${v}/100</b></div>
  <div class="bar"><i style="width:${clamp(v)}%"></i></div>
 </div>`;
}

function render() {
 $('personName').textContent=g.name+' · '+g.origin;
 $('age').textContent=g.age;
 $('money').textContent=money(g.money);
 $('place').textContent=g.place;

 $('bio').textContent=g.dead?'Жизненный путь завершён':
  g.age<7?'Мир только открывается':
  g.age<18?'Детство и взросление':
  g.age<30?'Время строить будущее':
  g.age<60?'Взрослая жизнь':'Золотые годы';

 $('status').textContent=g.dead?'🕊️ История завершена':
  g.age<3?'👶 Младенец':
  g.age<13?'🧒 Ребёнок':
  g.age<20?'🧑 Подросток':
  g.age<60?'🧑 Взрослый':'👴 Пенсионер';

 $('job').textContent=g.job?g.job.name:'Без профессии';
 $('family').textContent=g.partner?'💞 В отношениях':'Один / одна';

 $('stats').innerHTML =
  stat('Здоровье','health','❤️')+
  stat('Счастье','happy','😊')+
  stat('Энергия','energy','⚡')+
  stat('Интеллект','int','🧠')+
  stat('Внешность','looks','✨')+
  stat('Форма','fitness','💪');

 $('actions').innerHTML=actionsHTML();
 $('careers').innerHTML=careerHTML();
 $('relationship').innerHTML=relationshipHTML();
 $('peopleCount').textContent=g.people.length+' знакомых';
 $('people').innerHTML=peopleHTML();
 $('destinations').innerHTML=travelHTML();
 $('shop').innerHTML=shopHTML();
 $('inventory').innerHTML=inventoryHTML();
 $('cash').textContent=money(g.money);
 $('logCount').textContent=g.events.length+' записей';

 $('diary').innerHTML=g.events.length ?
  g.events.map(e=>`<div class="log"><b>${e.age} лет — ${e.text}</b>${e.detail?`<small>${e.detail}</small>`:''}</div>`).join('') :
  '<div class="empty">Твоя история начнётся с первого события.</div>';
}

const actionList = [
 ['📚','Учиться','+ интеллект, − энергия','study'],
 ['🏃','Спорт','+ здоровье и форма','sport'],
 ['🎮','Отдыхать','+ счастье и энергия','rest'],
 ['💼','Подрабатывать','заработать деньги','work'],
 ['🧘','Здоровье','восстановить здоровье','care'],
 ['🎨','Хобби','+ настроение и интеллект','hobby'],
 ['👥','Общаться','встречать людей','social'],
 ['💤','Выспаться','восстановить силы','sleep']
];

function actionsHTML() {
 return actionList.map(a=>`
  <button class="action" onclick="act('${a[3]}')" ${g.dead?'disabled':''}>
   <span>${a[0]}</span><b>${a[1]}</b><small>${a[2]}</small>
  </button>`).join('');
}

function act(type) {
 if(g.dead) return;
 if(g.age<5 && !['rest','care','sleep','social'].includes(type))
  return toast('Пока ты слишком мал для этого действия');

 let msg='';
 switch(type) {
  case 'study':
   g.int=clamp(g.int+rand(3,8));g.energy-=12;g.happy-=2;
   msg='Ты посвятил время учёбе.';break;
  case 'sport':
   g.health=clamp(g.health+rand(2,5));
   g.fitness=clamp(g.fitness+rand(4,8));g.energy-=17;
   msg='Ты потренировался и укрепил тело.';break;
  case 'rest':
   g.happy=clamp(g.happy+rand(5,12));g.energy=clamp(g.energy+15);
   msg='Ты хорошо отдохнул.';break;
  case 'work':
   if(g.age<16)return toast('Работа доступна с 16 лет');
   let earned=g.job?g.job.wage*40:rand(250,500);
   g.money+=earned;g.energy-=15;g.happy-=2;
   msg='Ты заработал '+money(earned)+'.';break;
  case 'care':
   if(g.money<35)return toast('Нужно €35');
   g.money-=35;g.health=clamp(g.health+rand(8,15));
   msg='Ты позаботился о здоровье.';break;
  case 'hobby':
   g.happy=clamp(g.happy+rand(4,10));g.int=clamp(g.int+1);g.energy-=7;
   msg='Ты посвятил время любимому занятию.';break;
  case 'social':
   g.happy=clamp(g.happy+6);
   if(g.age>=13)meet(true);
   msg='Ты провёл время с людьми.';break;
  case 'sleep':
   g.energy=clamp(g.energy+30);g.health=clamp(g.health+2);
   msg='Ты выспался и восстановил силы.';break;
 }
 g.energy=clamp(g.energy);g.happy=clamp(g.happy);
 record(msg);render();
}

function careerHTML() {
 if(g.age<14) return '<div class="notice">Пока сосредоточься на детстве и учёбе. Профессии станут доступны позже.</div>';

 let s=`<div class="card">
  <b>🎓 Образование: ${g.education}/3</b>
  <p>Интеллект: ${Math.round(g.int)} · Обучение открывает профессии.</p>
  <button class="btn" onclick="studyCourse()" ${g.age<16||g.money<250||g.education>=3?'disabled':''}>Пройти обучение · €250</button>
 </div>`;

 jobs.forEach((j,i)=>{
  let ok=g.age>=16&&g.int>=j[2]&&g.education>=j[3];
  s+=`<div class="item">
   <div class="row"><b>${j[0]}</b><span class="tag">${j[1]} €/час</span></div>
   <p>Нужно: интеллект ${j[2]}, образование ${j[3]} ур.</p>
   <button class="btn secondary" onclick="getJob(${i})" ${ok?'':'disabled'}>${g.job&&g.job.name===j[0]?'Текущая работа':'Устроиться'}</button>
  </div>`;
 });
 return s;
}

function studyCourse() {
 if(g.money<250||g.age<16||g.education>=3)return;
 g.money-=250;g.education++;g.int=clamp(g.int+5);
 record('Ты получил новый уровень образования','Образование: '+g.education+'/3');
 render();
}

function getJob(i) {
 let j=jobs[i];
 if(g.age<16||g.int<j[2]||g.education<j[3])return;
 g.job={name:j[0],wage:j[1]};
 record('Ты устроился на работу: '+j[0],'Зарплата — '+j[1]+' €/час');
 render();
}

function relationshipHTML() {
 if(!g.partner)
  return '<b>Пока ты один / одна</b><p>Знакомься с людьми и развивай отношения. Новые знакомства доступны с 13 лет.</p>';

 return `<b>💞 ${g.partner.name}</b>
  <p>Вы вместе ${g.partner.years} лет. ${g.partner.married?'Вы женаты / замужем.':'Отношения требуют внимания.'} Детей: ${g.children}</p>
  <button class="btn" onclick="date()">🌹 Свидание · €50</button>
  <button class="btn secondary" onclick="marry()">💍 Предложить брак</button>
  <button class="btn green" onclick="child()">👶 Завести ребёнка · €500</button>
  <button class="btn red" onclick="breakup()">Расстаться</button>`;
}

function meet(quiet=false) {
 if(g.age<13) {
  if(!quiet)toast('Знакомства доступны с 13 лет');
  return;
 }
 let p={name:pick(firstNames)+' '+pick(lastNames),affinity:rand(20,65)};
 g.people.push(p);g.happy=clamp(g.happy+3);
 record('Ты познакомился с '+p.name,'Возможно, это начало дружбы.');
 if(!quiet)render();
}

function peopleHTML() {
 if(!g.people.length)return '<div class="empty">Здесь появятся люди, которых ты встретишь.</div>';
 return g.people.map((p,i)=>`
  <div class="item">
   <div class="row"><b>🙂 ${p.name}</b><span class="tag">Симпатия ${p.affinity}%</span></div>
   <button class="btn secondary" onclick="connect(${i})">Провести время</button>
   ${!g.partner&&p.affinity>=55?`<button class="btn" onclick="romance(${i})">❤️ Начать отношения</button>`:''}
  </div>`).join('');
}

function connect(i) {
 let p=g.people[i];
 p.affinity=clamp(p.affinity+rand(8,18));
 g.happy=clamp(g.happy+5);
 record('Ты сблизился с '+p.name,'Симпатия: '+p.affinity+'%.');
 render();
}

function romance(i) {
 let p=g.people[i];
 if(g.partner||p.affinity<55)return;
 g.partner={name:p.name,years:0,married:false};
 record('Вы начали встречаться',p.name+' теперь твой партнёр.');
 render();
}

function date() {
 if(!g.partner)return;
 if(g.money<50)return toast('Не хватает €50');
 g.money-=50;g.partner.years++;
 g.happy=clamp(g.happy+12);
 record('Вы сходили на свидание','Отношения стали крепче.');
 render();
}

function marry() {
 if(!g.partner)return;
 g.partner.married=true;
 record('Вы поженились','Ты и '+g.partner.name+' создали семью.');
 render();
}

function child() {
 if(!g.partner||g.money<500)return toast('Нужны отношения и €500');
 g.money-=500;g.children++;
 g.happy=clamp(g.happy+10);
 record('В семье родился ребёнок','Теперь детей: '+g.children+'.');
 render();
}

function breakup() {
 if(!g.partner)return;
 let n=g.partner.name;g.partner=null;
 g.happy=clamp(g.happy-18);
 record('Вы расстались','Ты и '+n+' больше не пара.');
 render();
}

function travelHTML() {
 return places.map((p,i)=>`
  <div class="item">
   <div class="row"><b>📍 ${p[0]}, ${p[1]}</b><span class="tag">${money(p[2])}</span></div>
   <p>${g.visited.includes(p[0])?'Ты уже бывал здесь.':'Новое место для твоей истории.'}</p>
   <button class="btn" onclick="travel(${i})" ${g.money<p[2]||g.age<12?'disabled':''}>Отправиться</button>
  </div>`).join('');
}

function travel(i) {
 let p=places[i];
 if(g.age<12||g.money<p[2])return;
 g.money-=p[2];g.place=p[0]+', '+p[1];
 if(!g.visited.includes(p[0]))g.visited.push(p[0]);
 g.happy=clamp(g.happy+rand(8,15));g.energy=clamp(g.energy-10);
 record('Путешествие в '+p[0],'Ты посетил(а) '+p[1]+'. Расходы: '+money(p[2]));
 render();
}

function shopHTML() {
 return goods.map((it,i)=>`
  <div class="item">
   <div class="row"><b>${it[0]} ${it[1]}</b><span class="tag">${money(it[2])}</span></div>
   <button class="btn" onclick="buy(${i})" ${g.money<it[2]?'disabled':''}>Купить</button>
  </div>`).join('');
}

function inventoryHTML() {
 if(!g.inventory.length)return '<div class="empty">Инвентарь пуст. Загляни в магазин.</div>';
 return g.inventory.map((it,i)=>`
  <div class="item">
   <div class="row"><b>${it[0]} ${it[1]}</b>
   <button class="btn secondary" style="width:auto" onclick="useItem(${i})">Использовать</button></div>
  </div>`).join('');
}

function buy(i) {
 let it=goods[i];
 if(g.money<it[2])return;
 g.money-=it[2];g.inventory.push(it);
 record('Покупка: '+it[1],'Потрачено '+money(it[2]));
 render();
}

function useItem(i) {
 let it=g.inventory[i];
 if(it[1]==='Книги')g.int=clamp(g.int+5);
 else if(it[1]==='Велосипед')g.fitness=clamp(g.fitness+8);
 else if(it[1]==='Гитара')g.happy=clamp(g.happy+10);
 else if(it[1]==='Питомец')g.happy=clamp(g.happy+12);
 else if(it[1]==='Ноутбук'||it[1]==='Смартфон')g.int=clamp(g.int+2);
 else g.happy=clamp(g.happy+4);
 record('Ты воспользовался предметом: '+it[1]);
 render();
}

const events=[
 ['Ты получил неожиданный подарок',()=>g.money+=rand(50,350)],
 ['Ты простудился',()=>{g.health-=rand(5,14);g.energy-=8;}],
 ['Ты встретил старого друга',()=>g.happy+=rand(8,16)],
 ['Тебе предложили интересную возможность',()=>{g.int+=3;g.money+=rand(80,220)}],
 ['Ты пережил непростой период',()=>g.happy-=rand(5,13)],
 ['Удачный день! Тебя похвалили',()=>g.happy+=10],
 ['Незапланированные расходы',()=>g.money-=Math.min(g.money,rand(40,180))],
 ['Ты открыл новое увлечение',()=>{g.int+=2;g.happy+=6}],
 ['Небольшая травма помешала планам',()=>{g.health-=rand(3,9);g.fitness-=2}]
];

function randomEvent() {
 if(g.dead)return;
 let e=pick(events);e[1]();
 ['health','happy','energy','int','looks','fitness'].forEach(k=>g[k]=clamp(g[k]));
 record(e[0]);render();
}

function nextYear() {
 if(g.dead)return;

 if(g.age===0) {
  g.age=1;
  record('Ты отметил первый день рождения','Твоя жизнь началась в '+g.origin+'.');
 } else {
  g.age++;
  if(g.partner)g.partner.years++;
  g.energy=clamp(g.energy+18);
  g.health=clamp(g.health+(g.age<55?1:-2));
  g.happy=clamp(g.happy+rand(-5,4));

  if(g.job)g.money+=g.job.wage*80;
  if(g.age>=18&&g.age%5===0)g.money-=rand(100,400);
  if(g.age>=65&&!g.job)g.money+=250;

  if(g.age===6)record('Ты пошёл в школу','Началось школьное обучение.');
  if(g.age===13)record('Ты вступил в подростковый возраст','Новые интересы и знакомства ждут впереди.');
  if(g.age===18)record('Ты стал совершеннолетним','Перед тобой больше возможностей.');
  if(g.age===25)record('Начался новый взрослый этап','Пора подумать о карьере и самостоятельности.');
  if(g.age===60)record('Новый этап жизни','Можно уделить больше времени себе и близким.');

  if(Math.random()<0.48)randomEvent();
  else record('Прошёл ещё один год','Ты продолжаешь свой жизненный путь.');
 }

 g.year++;

 let chance =
  g.age<50?0.001:
  g.age<65?0.008:
  g.age<75?0.025:
  g.age<85?0.07:
  g.age<95?0.16:0.3;

 if(g.health<20)chance+=0.12;

 if(Math.random()<chance||g.age>=110) {
  g.dead=true;
  record('Жизненный путь завершился','Возраст: '+g.age+' лет. Твоя история останется в летописи.');
 }

 save();render();
}

function toast(text) {
 let n=document.createElement('div');
 n.textContent=text;
 n.style='position:fixed;top:75px;left:50%;transform:translateX(-50%);background:#354267;color:white;padding:12px 16px;border-radius:12px;z-index:99;max-width:90%';
 document.body.appendChild(n);
 setTimeout(()=>n.remove(),2200);
}

function downloadSave() {
 let blob=new Blob([JSON.stringify(g,null,2)],{type:'application/json'});
 let a=document.createElement('a');
 a.href=URL.createObjectURL(blob);
 a.download='1-iz-8-milliardov-save.json';
 a.click();
 URL.revokeObjectURL(a.href);
}

function newLife() {
 if(!confirm('Начать новую жизнь? Текущий прогресс будет заменён.'))return;
 g=fresh();
 record('Ты появился на свет','Сложность: '+g.difficulty+'.');
 render();showPage('home');
}

function showPage(p) {
 document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));
 $('page-'+p).classList.add('active');
 document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x.dataset.page===p));
}

document.querySelectorAll('.tab').forEach(b=>
 b.addEventListener('click',()=>showPage(b.dataset.page))
);

function boot() {
 if(window.Telegram&&Telegram.WebApp) {
  Telegram.WebApp.ready();
  Telegram.WebApp.expand();
  try {
   Telegram.WebApp.setHeaderColor('#0d1426');
   Telegram.WebApp.setBackgroundColor('#0d1426');
  } catch(e) {}
 }

 try { g=JSON.parse(localStorage.getItem('one8b-life')); }
 catch(e) {}

 if(!g||typeof g.age!=='number')g=fresh();

 if(!g.events.length)
  record('Ты появился на свет','Сложность: '+g.difficulty+'.');

 render();
}

boot();
</script>
</body>
</html>

