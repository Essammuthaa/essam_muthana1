<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>إدارة امانات الحديد</title>
<style>
body{ font-family:Tahoma; direction:rtl; margin:0; background:#f0f2f5;}
header{ background:#2c3e50; color:white; padding:15px 0; text-align:center; font-size:1.6em; font-weight:bold;}
.container{ max-width:1200px; margin:20px auto; padding:15px;}
.card{ background:white; padding:15px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.1); margin-bottom:20px;}
input,select,button{ padding:10px; margin:5px 0; border-radius:5px; border:1px solid #ccc;}
button{ cursor:pointer; font-weight:bold;}
button.green{ background:#27ae60; color:white; border:none;}
button.blue{ background:#2980b9; color:white; border:none;}
button.orange{ background:#e67e22; color:white; border:none;}
button.red{ background:#c0392b; color:white; border:none;}
table{ width:100%; border-collapse:collapse; margin-top:10px;}
th,td{ border:1px solid #ccc; padding:8px; text-align:center;}
th{ background:#3498db; color:white;}
#pullModal{ display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.6);}
#pullModal .modalContent{ background:white; margin:5% auto; padding:20px; width:500px; border-radius:10px; position:relative;}
.closeBtn{ position:absolute; top:10px; right:15px; font-size:18px; cursor:pointer;}
#reportDiv{ display:none; background:white; padding:15px; margin-top:20px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.2);}
#backHomeBtn{ display:none; margin-top:10px; background:#2980b9; color:white; padding:10px 15px; border:none; border-radius:5px; cursor:pointer;}
@media print {
  body{direction:rtl;}
  #mainPage, #personTable, #pullModal, #backHomeBtn{ display:none; }
  #reportDiv{ display:block; width:100%; }
  table{width:100%;border-collapse:collapse;margin-top:10px;}
  th,td{border:1px solid #000;padding:6px;text-align:center;}
  th{background:#3498db;color:#fff;}
  td{background:#f9f9f9;}
}
</style>
</head>
<body>

<header> آل مثنى نظام إدارة امانات الحديد </header>
<div class="container">

<div class="card" id="mainPage">
<h2>إضافة شخص جديد</h2>
<input type="text" id="personName" placeholder="الاسم الثلاثي على الأقل">
<label>اختر وحدة الحجز:</label>
<select id="unitSelect">
<option value="ton">طن</option>
<option value="bar">سيخ</option>
</select>

<div id="tonInputDiv">
<input type="number" id="reservedTon" placeholder="الكمية المحجوزة (طن)">
</div>

<div id="barInputDiv" style="display:none;">
<label>نوع السيخ:</label>
<select id="barType">
<option value="8">سيخ 8</option>
<option value="10">سيخ 10</option>
<option value="12">سيخ 12</option>
<option value="14">سيخ 14</option>
<option value="16">سيخ 16</option>
<option value="18">سيخ 18</option>
</select>
<input type="number" id="reservedBarCount" placeholder="عدد السيخ">
</div>

<button class="green" onclick="addPerson()">إضافة شخص</button>
<button class="orange" onclick="printFullReport()">عرض وطباعة التقرير الشامل</button>
<button id="backHomeBtn" onclick="backToHome()">الرجوع للصفحة الرئيسية</button>
</div>

<div class="card">
<h2>الأشخاص</h2>
<table id="personTable">
<tr>
<th>الرقم</th><th>الاسم</th><th>الكمية المحجوزة (طن)</th><th>تاريخ الحجز</th>
<th>إدارة السحب</th><th>الرصيد المتبقي</th><th>طباعة الحجز</th><th>طباعة السحب</th><th>طباعة/حذف كل عملية سحب</th>
</tr>
</table>
</div>

<div id="reportDiv"></div>

<!-- نافذة السحب -->
<div id="pullModal">
<div class="modalContent">
<span class="closeBtn" onclick="closePullModal()">&times;</span>
<h2>عملية السحب</h2>
<div id="pullInputs"></div>
<button class="green" onclick="confirmPull()">تأكيد السحب</button>
</div>
</div>

<script>
const weights = {"8":5,"10":7.69,"12":11.11,"14":15.15,"16":20,"18":25};
let persons = [];
let personId = 1;
let currentPerson = null;

// Load data
if(localStorage.getItem("persons")){
  persons = JSON.parse(localStorage.getItem("persons"));
  personId = persons.length>0 ? Math.max(...persons.map(p=>p.id))+1 : 1;
  showPersons();
}

document.getElementById("unitSelect").addEventListener("change", function(){
  if(this.value=="ton"){ document.getElementById("tonInputDiv").style.display="block"; document.getElementById("barInputDiv").style.display="none"; }
  else{ document.getElementById("tonInputDiv").style.display="none"; document.getElementById("barInputDiv").style.display="block"; }
});

function addPerson(){
  let name = document.getElementById("personName").value.trim();
  if(name.split(" ").length<3){ alert("الاسم يجب أن يكون ثلاثي على الأقل"); return; }
  let reservedKg = 0;
  if(document.getElementById("unitSelect").value=="ton"){
    let ton = parseFloat(document.getElementById("reservedTon").value);
    if(isNaN(ton) || ton<=0){ alert("ادخل كمية صحيحة"); return; }
    reservedKg = ton*1000;
  } else{
    let type = document.getElementById("barType").value;
    let count = parseFloat(document.getElementById("reservedBarCount").value);
    if(isNaN(count) || count<=0){ alert("ادخل عدد السيخ صحيح"); return; }
    reservedKg = count * weights[type];
  }
  let today = new Date().toLocaleDateString('ar-EG');
  persons.push({id: personId++, name:name, reservedKg:reservedKg, bookingDate: today, pulls:[]});
  localStorage.setItem("persons", JSON.stringify(persons));
  document.getElementById("personName").value="";
  document.getElementById("reservedTon").value="";
  document.getElementById("reservedBarCount").value="";
  showPersons();
}

function showPersons(){
  let table = document.getElementById("personTable");
  table.innerHTML=`<tr>
<th>الرقم</th><th>الاسم</th><th>الكمية المحجوزة (طن)</th><th>تاريخ الحجز</th>
<th>إدارة السحب</th><th>الرصيد المتبقي</th><th>طباعة الحجز</th><th>طباعة السحب</th><th>طباعة/حذف كل عملية سحب</th>
</tr>`;
  persons.forEach(p=>{
    let remainingKg = p.reservedKg - p.pulls.reduce((a,b)=>a+b.weight,0);
    let pullButtons = p.pulls.map((pull,i)=>
      `<button class="blue" onclick="printSinglePull(${p.id},${i})">طباعة سحب ${i+1}</button>
       <button class="red" onclick="deletePull(${p.id},${i})">حذف سحب ${i+1}</button>`
    ).join('<br>');
    table.innerHTML += `<tr>
<td>${p.id}</td>
<td>${p.name}</td>
<td>${(p.reservedKg/1000).toFixed(2)}</td>
<td>${p.bookingDate}</td>
<td><button class="green" onclick="openPullModal(${p.id})">السحب</button></td>
<td>${(remainingKg/1000).toFixed(2)} طن</td>
<td><button class="orange" onclick="printBooking(${p.id})">طباعة الحجز</button></td>
<td><button class="orange" onclick="printPull(${p.id})">طباعة السحب</button></td>
<td>${pullButtons}</td>
</tr>`;
  });
}

// --- إدارة السحب ---
function openPullModal(id){
  currentPerson = persons.find(p=>p.id===id);
  let html = '';
  Object.keys(weights).forEach(type=>{
    html += `<label>سيخ ${type} (الوزن لكل سيخ: ${weights[type]} كغ)</label>
<input type="number" id="pull${type}" placeholder="عدد السيخ"><br>`;
  });
  document.getElementById("pullInputs").innerHTML = html;
  document.getElementById("pullModal").style.display="block";
}

function closePullModal(){ document.getElementById("pullModal").style.display="none"; currentPerson=null; }

function confirmPull(){
  if(!currentPerson) return;
  let today = new Date().toLocaleDateString('ar-EG');
  Object.keys(weights).forEach(type=>{
    let count = parseFloat(document.getElementById(`pull${type}`).value);
    if(!isNaN(count) && count>0){
      currentPerson.pulls.push({type:type,count:count,weight:count*weights[type],date:today});
    }
  });
  localStorage.setItem("persons", JSON.stringify(persons));
  closePullModal();
  showPersons();
  alert("تم تسجيل عملية السحب");
}

// --- حذف أي عملية سحب ---
function deletePull(personId, index){
  if(confirm("هل أنت متأكد من حذف هذه العملية؟")){
    let person = persons.find(p=>p.id===personId);
    person.pulls.splice(index,1);
    localStorage.setItem("persons", JSON.stringify(persons));
    showPersons();
  }
}

// --- الطباعة داخل نفس الصفحة ---
function printBooking(id){
  let person = persons.find(p=>p.id===id);
  let html = `<div style="text-align:center;"><img src="logo.png" alt="شعار الشركة" style="height:80px;margin-bottom:10px;"></div>
<h1>نظام إدارة الحديد</h1><h2>تقرير الحجز لشخص: ${person.name}</h2>
<p>الرقم: ${person.id}</p>
<p>تاريخ الحجز: ${person.bookingDate}</p>
<p>الكمية المحجوزة: ${(person.reservedKg/1000).toFixed(2)} طن</p>`;
  document.getElementById("reportDiv").innerHTML = html;
  document.getElementById("reportDiv").style.display="block";
  document.getElementById("backHomeBtn").style.display="inline-block";
  window.print();
}

function printPull(id){
  let person = persons.find(p=>p.id===id);
  let remainingKg = person.reservedKg - person.pulls.reduce((a,b)=>a+b.weight,0);
  let html = `<div style="text-align:center;"><img src="logo.png" alt="شعار الشركة" style="height:80px;margin-bottom:10px;"></div>
<h1>نظام إدارة الحديد</h1><h2>تقرير السحب لشخص: ${person.name}</h2>
<p>الرقم: ${person.id}</p>
<p>تاريخ الحجز: ${person.bookingDate}</p>
<p>الرصيد المتبقي: ${(remainingKg/1000).toFixed(2)} طن</p>`;
  if(person.pulls.length>0){
    html += `<table><tr><th>نوع السيخ</th><th>عدد السيخ</th><th>الوزن (كغ)</th><th>تاريخ السحب</th></tr>`;
    person.pulls.forEach(p=>{
      html += `<tr><td>${p.type}</td><td>${p.count}</td><td>${p.weight.toFixed(2)}</td><td>${p.date}</td></tr>`;
    });
    html += `</table>`;
  } else html += "<p>لا توجد عمليات سحب</p>";
  document.getElementById("reportDiv").innerHTML = html;
  document.getElementById("reportDiv").style.display="block";
  document.getElementById("backHomeBtn").style.display="inline-block";
  window.print();
}

function printSinglePull(personId,index){
  let person = persons.find(p=>p.id===personId);
  let pull = person.pulls[index];
  let html = `<div style="text-align:center;"><img src="logo.png" alt="شعار الشركة" style="height:80px;margin-bottom:10px;"></div>
<h1>نظام إدارة الحديد</h1><h2>تقرير سحب ${index+1} لشخص: ${person.name}</h2>
<p>الرقم: ${person.id}</p>
<table><tr><th>نوع السيخ</th><th>عدد السيخ</th><th>الوزن (كغ)</th><th>تاريخ السحب</th></tr>
<tr><td>${pull.type}</td><td>${pull.count}</td><td>${pull.weight.toFixed(2)}</td><td>${pull.date}</td></tr>
</table>`;
  document.getElementById("reportDiv").innerHTML = html;
  document.getElementById("reportDiv").style.display="block";
  document.getElementById("backHomeBtn").style.display="inline-block";
  window.print();
}

function printFullReport(){
  let html = `<div style="text-align:center;"><img src="logo.png" alt="شعار الشركة" style="height:80px;margin-bottom:10px;"></div>
<h1>نظام إدارة الحديد</h1><h1>تقرير شامل لكل الأشخاص</h1>`;
  persons.forEach(p=>{
    let remainingKg = p.reservedKg - p.pulls.reduce((a,b)=>a+b.weight,0);
    html += `<h2>${p.name} (الرقم: ${p.id})</h2>
<p>تاريخ الحجز: ${p.bookingDate}</p>
<p>الكمية المحجوزة: ${(p.reservedKg/1000).toFixed(2)} طن</p>
<p>الرصيد المتبقي: ${(remainingKg/1000).toFixed(2)} طن</p>`;
    if(p.pulls.length>0){
      html += `<table><tr><th>نوع السيخ</th><th>عدد السيخ</th><th>الوزن (كغ)</th><th>تاريخ السحب</th></tr>`;
      p.pulls.forEach(pull=>{
        html += `<tr><td>${pull.type}</td><td>${pull.count}</td><td>${pull.weight.toFixed(2)}</td><td>${pull.date}</td></tr>`;
      });
      html += `</table>`;
    } else html += "<p>لا توجد عمليات سحب</p>";
    html += "<hr>";
  });
  document.getElementById("reportDiv").innerHTML = html;
  document.getElementById("reportDiv").style.display="block";
  document.getElementById("backHomeBtn").style.display="inline-block";
  window.print();
}

// --- الرجوع للصفحة الرئيسية ---
function backToHome(){
  document.getElementById("reportDiv").style.display="none";
  document.getElementById("backHomeBtn").style.display="none";
  window.scrollTo(0,0);
}
</script>

</body>
</html>
