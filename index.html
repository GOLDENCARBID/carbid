<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Goldencarbid</title>
<style>
body{font-family:Arial;background:#0f172a;color:#fff;margin:0}
header{background:#020617;padding:15px;text-align:center;font-size:24px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:15px;padding:20px}
.card{background:#020617;padding:10px;border-radius:10px;position:relative}
.card img{width:100%;border-radius:8px;cursor:pointer}
.menu{position:absolute;top:5px;right:8px;cursor:pointer}
button{background:gold;border:none;padding:8px;border-radius:6px;cursor:pointer}
input,select,textarea{width:100%;padding:6px;margin:4px 0}
.hidden{display:none}
.admin{padding:20px;background:#020617}
#pagination{text-align:center}
.page{margin:4px;cursor:pointer}
.slider img{width:100%;border-radius:8px}
</style>
</head>
<body>

<header>Goldencarbid Store</header>

<div id="store"></div>
<div id="pagination"></div>

<div id="productPage" class="hidden"></div>

<div id="login" class="hidden admin">
<h3>دخول الإدارة</h3>
<input id="email" placeholder="الإيميل">
<input id="password" placeholder="كلمة المرور" type="password">
<button onclick="login()">دخول</button>
</div>

<div id="adminPanel" class="hidden admin">
<h3>لوحة التحكم</h3>

<h4>➕ إضافة قسم</h4>
<input id="catName" placeholder="اسم القسم">
<button onclick="addCategory()">إضافة</button>

<h4>➕ إضافة منتج</h4>
<input id="pname" placeholder="اسم المنتج">
<input id="pprice" placeholder="السعر">
<select id="pcat"></select>
<textarea id="pimgs" placeholder="روابط الصور مفصولة بفاصلة ,"></textarea>
<textarea id="pdesc" placeholder="الوصف"></textarea>
<button onclick="addProduct()">إضافة المنتج</button>

<h4>📊 الإحصائيات</h4>
<div id="stats"></div>

<hr>
<div id="adminProducts"></div>
</div>

<script>
const ADMIN_EMAIL="azeddinejamii2019@gmail.com"
const ADMIN_PASS="2481994azeddine"

const PER_PAGE=12
let products=JSON.parse(localStorage.getItem("products")||"[]")
let categories=JSON.parse(localStorage.getItem("categories")||"[]")
let orders=JSON.parse(localStorage.getItem("orders")||"[]")
let page=1

function save(){
localStorage.setItem("products",JSON.stringify(products))
localStorage.setItem("categories",JSON.stringify(categories))
localStorage.setItem("orders",JSON.stringify(orders))
}

function render(){
let start=(page-1)*PER_PAGE
let items=products.slice(start,start+PER_PAGE)
let html='<div class="grid">'
items.forEach((p,i)=>{
html+=`
<div class="card">
<div class="menu" onclick="removeProduct(${start+i})">🗑</div>
<img src="${p.images[0]}" onclick="openProduct(${start+i})">
<h4>${p.name}</h4>
<p>${p.price} DH</p>
</div>`
})
html+='</div>'
store.innerHTML=html
renderPages()
}

function renderPages(){
let pages=Math.ceil(products.length/PER_PAGE)
let h=""
for(let i=1;i<=pages;i++)
h+=`<span class="page" onclick="page=${i};render()">${i}</span>`
pagination.innerHTML=h
}

function openProduct(i){
let p=products[i]
store.classList.add("hidden")
pagination.classList.add("hidden")
productPage.classList.remove("hidden")

let imgs=p.images.map(x=>`<img src="${x}">`).join("")

productPage.innerHTML=`
<div class="admin">
<div class="slider">${imgs}</div>
<h2>${p.name}</h2>
<p>${p.price} DH</p>
<p>${p.desc}</p>

<h3>اطلب الآن</h3>
<input id="cname" placeholder="الاسم">
<input id="cphone" placeholder="الهاتف">
<input id="caddress" placeholder="العنوان">
<button onclick="order(${i})">إرسال الطلب</button>

<br><br><button onclick="back()">رجوع</button>
</div>`
}

function back(){
productPage.classList.add("hidden")
store.classList.remove("hidden")
pagination.classList.remove("hidden")
}

function order(i){
orders.push({product:products[i].name,price:products[i].price})
save()
alert("تم إرسال الطلب ✅")
}

function addCategory(){
categories.push(catName.value)
save()
loadCats()
catName.value=""
}

function loadCats(){
pcat.innerHTML=""
categories.forEach(c=>{
pcat.innerHTML+=`<option>${c}</option>`
})
}

function addProduct(){
products.push({
name:pname.value,
price:pprice.value,
category:pcat.value,
images:pimgs.value.split(","),
desc:pdesc.value
})
save()
render()
showAdmin()
}

function removeProduct(i){
products.splice(i,1)
save()
render()
showAdmin()
}

function login(){
if(email.value===ADMIN_EMAIL && password.value===ADMIN_PASS){
loginDiv.classList.add("hidden")
adminPanel.classList.remove("hidden")
showAdmin()
}
}

function showAdmin(){
let h=""
products.forEach(p=>{
h+=`<div>${p.name} - ${p.price} DH</div>`
})
adminProducts.innerHTML=h
stats.innerHTML="عدد الطلبات: "+orders.length
}

document.addEventListener("keydown",e=>{
if(e.key==="A") loginDiv.classList.remove("hidden")
})

const store=document.getElementById("store")
const pagination=document.getElementById("pagination")
const productPage=document.getElementById("productPage")
const loginDiv=document.getElementById("login")
const adminPanel=document.getElementById("adminPanel")

loadCats()
render()
</script>
</body>
</html>
