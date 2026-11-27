# index.html

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GarageFlow</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root {
  --bg:#080e13; --panel:#101a22; --panel2:#16232c;
  --text:#edf5f7; --muted:#82939d;
  --accent:#16d6c0; --border:#243640;
}
* {box-sizing:border-box}
body {
  margin:0;background:var(--bg);color:var(--text);
  font-family:Arial,sans-serif;
}
header {
  padding:22px 18px 16px;
  display:flex;justify-content:space-between;align-items:center;
  border-bottom:1px solid var(--border);
}
.logo {font-size:23px;font-weight:800}
.logo span {color:var(--accent)}
.tag {font-size:11px;color:var(--muted);margin-top:4px}
.status {color:var(--accent);font-size:12px}
main {padding:18px;max-width:900px;margin:auto;padding-bottom:100px}
h1 {font-size:25px;margin:12px 0 5px}
.subtitle {color:var(--muted);font-size:13px;margin-bottom:22px}
.grid {
 display:grid;grid-template-columns:repeat(2,1fr);gap:12px;
}
.card {
 background:var(--panel);border:1px solid var(--border);
 border-radius:15px;padding:16px;margin-bottom:12px;
}
.metric {font-size:25px;font-weight:800;margin-top:10px}
.metric-label {font-size:12px;color:var(--muted)}
.section-title {font-size:17px;font-weight:700;margin:25px 0 13px}
button {
 border:0;border-radius:11px;padding:13px 15px;
 background:var(--accent);color:#061411;font-weight:700;
 cursor:pointer;font-size:14px;
}
button.secondary {
 background:var(--panel2);color:var(--text);
 border:1px solid var(--border);
}
input,select {
 width:100%;padding:13px;margin:7px 0 14px;
 border:1px solid var(--border);border-radius:10px;
 background:var(--panel2);color:var(--text);font-size:15px;
}
label {font-size:12px;color:var(--muted)}
.nav {
 position:fixed;bottom:0;left:0;right:0;
 display:flex;justify-content:space-around;
 background:#101a22f5;border-top:1px solid var(--border);
 padding:10px 3px calc(10px + env(safe-area-inset-bottom));
 z-index:5;
}
.nav button {
 background:none;color:var(--muted);padding:7px 5px;
 font-size:11px;flex:1;
}
.nav button.active {color:var(--accent)}
.page {display:none}
.page.active {display:block}
.item {
 display:flex;justify-content:space-between;gap:10px;
 align-items:center;padding:14px 0;
 border-bottom:1px solid var(--border);font-size:14px;
}
.item small {display:block;color:var(--muted);margin-top:5px}
.pill {color:var(--accent);font-size:11px}
.empty {color:var(--muted);font-size:13px;padding:15px 0}
.full {width:100%}
.result {font-size:25px;color:var(--accent);font-weight:800}
@media(min-width:650px) {
 .grid {grid-template-columns:repeat(4,1fr)}
}
</style>
</head>
<body>

<header>
 <div>
  <div class="logo">Garage<span>Flow</span></div>
  <div class="tag">WORKSHOP MANAGEMENT</div>
 </div>
 <div class="status">● ONLINE</div>
</header>

<main>

<section id="dashboard" class="page active">
 <h1>Панель управления</h1>
 <div class="subtitle">Добро пожаловать в GarageFlow</div>

 <div class="grid">
  <div class="card">
   <div class="metric" id="jobCount">0</div>
   <div class="metric-label">Заказов</div>
  </div>
  <div class="card">
   <div class="metric" id="customerCount">0</div>
   <div class="metric-label">Клиентов</div>
  </div>
  <div class="card">
   <div class="metric" id="vehicleCount">0</div>
   <div class="metric-label">Автомобилей</div>
  </div>
  <div class="card">
   <div class="metric" id="partCount">0</div>
   <div class="metric-label">Позиций склада</div>
  </div>
 </div>

 <div class="section-title">Быстрые действия</div>
 <div class="grid">
  <button onclick="showPage('calculator')">🧮 Калькулятор</button>
  <button class="secondary" onclick="showPage('jobs')">🔧 Заказы</button>
  <button class="secondary" onclick="showPage('customers')">👤 Клиенты</button>
  <button class="secondary" onclick="showPage('inventory')">📦 Склад</button>
 </div>

 <div class="section-title">Последние заказы</div>
 <div class="card" id="recentJobs">
  <div class="empty">Пока заказов нет.</div>
 </div>
</section>

<section id="calculator" class="page">
 <h1>Калькулятор ремонта</h1>
 <div class="subtitle">Расчёт стоимости работ и деталей</div>
 <div class="card">
  <label>Название работы</label>
  <input id="workName" placeholder="Например, замена сцепления">
  <label>Стоимость работы (₴)</label>
  <input id="labor" type="number" placeholder="1500">
  <label>Стоимость запчастей (₴)</label>
  <input id="partsCost" type="number" placeholder="2500">
  <label>Дополнительные расходы (₴)</label>
  <input id="extra" type="number" placeholder="0">
  <div class="section-title">Итого</div>
  <div class="result" id="total">0 ₴</div>
  <br><br>
  <button class="full" onclick="calculate()">Рассчитать</button>
  <button class="secondary full" style="margin-top:9px" onclick="saveCalculation()">Сохранить как заказ</button>
 </div>
</section>

<section id="jobs" class="page">
 <h1>Заказ-наряды</h1>
 <div class="subtitle">Управление ремонтами</div>
 <div class="card">
  <label>Название заказа</label>
  <input id="jobTitle" placeholder="Например, Opel Omega — ремонт двигателя">
  <label>Стоимость (₴)</label>
  <input id="jobPrice" type="number" placeholder="5000">
  <button class="full" onclick="addJob()">+ Создать заказ</button>
 </div>
 <div class="section-title">Все заказы</div>
 <div class="card" id="jobsList"></div>
</section>

<section id="customers" class="page">
 <h1>Клиенты</h1>
 <div class="subtitle">База клиентов автосервиса</div>
 <div class="card">
  <label>Имя клиента</label>
  <input id="customerName" placeholder="Имя">
  <label>Телефон</label>
  <input id="customerPhone" placeholder="+380...">
  <button class="full" onclick="addCustomer()">+ Добавить клиента</button>
 </div>
 <div class="section-title">Клиентская база</div>
 <div class="card" id="customersList"></div>
</section>

<section id="vehicles" class="page">
 <h1>Автомобили</h1>
 <div class="subtitle">Автомобили клиентов</div>
 <div class="card">
  <label>Марка и модель</label>
  <input id="carName" placeholder="Mercedes-Benz CLS 350">
  <label>Государственный номер</label>
  <input id="carPlate" placeholder="AA0000AA">
  <label>Пробег (км)</label>
  <input id="carMileage" type="number" placeholder="150000">
  <button class="full" onclick="addVehicle()">+ Добавить автомобиль</button>
 </div>
 <div class="section-title">Автопарк</div>
 <div class="card" id="vehiclesList"></div>
</section>

<section id="inventory" class="page">
 <h1>Склад запчастей</h1>
 <div class="subtitle">Учёт запасов</div>
 <div class="card">
  <label>Название запчасти</label>
  <input id="partName" placeholder="Масляный фильтр">
  <label>Количество</label>
  <input id="partQty" type="number" placeholder="10">
  <label>Цена за единицу (₴)</label>
  <input id="partPrice" type="number" placeholder="250">
  <button class="full" onclick="addPart()">+ Добавить на склад</button>
 </div>
 <div class="section-title">Наличие</div>
 <div class="card" id="inventoryList"></div>
</section>

</main>

<nav class="nav">
 <button class="active" data-page="dashboard" onclick="showPage('dashboard')">⌂<br>Главная</button>
 <button data-page="calculator" onclick="showPage('calculator')">▦<br>Расчёт</button>
 <button data-page="jobs" onclick="showPage('jobs')">🔧<br>Заказы</button>
 <button data-page="customers" onclick="showPage('customers')">♙<br>Клиенты</button>
 <button data-page="inventory" onclick="showPage('inventory')">▤<br>Склад</button>
</nav>

<script>
const defaults = {
 jobs:[], customers:[], vehicles:[], parts:[]
};
let db;
try {
 db = {...defaults,...JSON.parse(localStorage.getItem('garageflow') || '{}')};
} catch(e) {
 db = {...defaults};
}

function save() {
 localStorage.setItem('garageflow',JSON.stringify(db));
 render();
}

function showPage(id) {
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.nav button').forEach(b=>{
  b.classList.toggle('active',b.dataset.page===id);
 });
}

function calculate() {
 const labor=Number(document.getElementById('labor').value)||0;
 const parts=Number(document.getElementById('partsCost').value)||0;
 const extra=Number(document.getElementById('extra').value)||0;
 document.getElementById('total').textContent=(labor+parts+extra).toLocaleString('ru-RU')+' ₴';
}

function saveCalculation() {
 calculate();
 const name=document.getElementById('workName').value.trim();
 const price=(Number(document.getElementById('labor').value)||0)
 +(Number(document.getElementById('partsCost').value)||0)
 +(Number(document.getElementById('extra').value)||0);
 if(!name || price<=0) return alert('Укажи работу и стоимость');
 db.jobs.unshift({name,price,status:'Новый'});
 save();
 alert('Заказ сохранён!');
 showPage('jobs');
}

function addJob() {
 const name=document.getElementById('jobTitle').value.trim();
 const price=Number(document.getElementById('jobPrice').value);
 if(!name || price<=0) return alert('Заполни название и стоимость');
 db.jobs.unshift({name,price,status:'Новый'});
 document.getElementById('jobTitle').value='';
 document.getElementById('jobPrice').value='';
 save();
}

function addCustomer() {
 const name=document.getElementById('customerName').value.trim();
 const phone=document.getElementById('customerPhone').value.trim();
 if(!name) return alert('Введи имя клиента');
 db.customers.push({name,phone});
 document.getElementById('customerName').value='';
 document.getElementById('customerPhone').value='';
 save();
}

function addVehicle() {
 const name=document.getElementById('carName').value.trim();
 const plate=document.getElementById('carPlate').value.trim();
 const mileage=document.getElementById('carMileage').value;
 if(!name) return alert('Введи автомобиль');
 db.vehicles.push({name,plate,mileage});
 document.getElementById('carName').value='';
 document.getElementById('carPlate').value='';
 document.getElementById('carMileage').value='';
 save();
}

function addPart() {
 const name=document.getElementById('partName').value.trim();
 const qty=Number(document.getElementById('partQty').value);
 const price=Number(document.getElementById('partPrice').value)||0;
 if(!name || qty<=0) return alert('Проверь название и количество');
 db.parts.push({name,qty,price});
 document.getElementById('partName').value='';
 document.getElementById('partQty').value='';
 document.getElementById('partPrice').value='';
 save();
}

function listItems(id,items,format) {
 document.getElementById(id).innerHTML=items.length
 ? items.map(format).join('')
 : '<div class="empty">Пока записей нет.</div>';
}

function render() {
 document.getElementById('jobCount').textContent=db.jobs.length;
 document.getElementById('customerCount').textContent=db.customers.length;
 document.getElementById('vehicleCount').textContent=db.vehicles.length;
 document.getElementById('partCount').textContent=db.parts.length;

 listItems('jobsList',db.jobs,x=>`<div class="item"><div>${escapeHTML(x.name)}<small>${x.status}</small></div><b>${x.price.toLocaleString('ru-RU')} ₴</b></div>`);
 listItems('recentJobs',db.jobs.slice(0,3),x=>`<div class="item"><div>${escapeHTML(x.name)}<small>${x.status}</small></div><b>${x.price.toLocaleString('ru-RU')} ₴</b></div>`);
 listItems('customersList',db.customers,x=>`<div class="item"><div>${escapeHTML(x.name)}<small>${escapeHTML(x.phone)}</small></div></div>`);
 listItems('vehiclesList',db.vehicles,x=>`<div class="item"><div>${escapeHTML(x.name)}<small>${escapeHTML(x.plate)} · ${escapeHTML(x.mileage)} км</small></div></div>`);
 listItems('inventoryList',db.parts,x=>`<div class="item"><div>${escapeHTML(x.name)}<small>${x.qty} шт.</small></div><b>${x.price.toLocaleString('ru-RU')} ₴</b></div>`);
}

function escapeHTML(value) {
 return String(value??'').replace(/[&<>"']/g,c=>({
 '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
 })[c]);
}

if(window.Telegram?.WebApp) {
 Telegram.WebApp.ready();
 Telegram.WebApp.expand();
}
render();
</script>
</body>
</html>
