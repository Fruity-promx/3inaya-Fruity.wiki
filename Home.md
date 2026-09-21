Welcome to the 3inaya-Fruity wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>متجرنا | تسوق أونلاين واطلب عبر واتساب</title>
<style>
:root{
  --green:#25D366; --green-dark:#128C7E; --ink:#1f2937; --muted:#6b7280;
  --bg:#f7f7f8; --card:#ffffff; --border:#e5e7eb; --radius:14px;
}
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',Tahoma,Arial,sans-serif}
body{background:var(--bg);color:var(--ink)}
button{font:inherit;cursor:pointer;border:none;background:none}
input,textarea,select{font:inherit}

/* Header */
header{position:sticky;top:0;z-index:50;background:#fff;border-bottom:1px solid var(--border)}
.header-inner{max-width:1100px;margin:auto;display:flex;align-items:center;justify-content:space-between;padding:12px 16px}
.logo{font-size:22px;font-weight:800;color:var(--green-dark)}
.logo span{color:var(--green)}
.cart-btn{position:relative;background:var(--green-dark);color:#fff;padding:10px 18px;border-radius:999px;display:flex;align-items:center;gap:8px;font-weight:600;transition:.2s}
.cart-btn:hover{background:var(--green)}
.cart-count{position:absolute;top:-6px;left:-6px;background:#ef4444;color:#fff;font-size:12px;font-weight:700;min-width:22px;height:22px;border-radius:999px;display:flex;align-items:center;justify-content:center;padding:0 5px}

/* Hero */
.hero{max-width:1100px;margin:24px auto 8px;padding:0 16px;text-align:center}
.hero h1{font-size:28px;margin-bottom:8px}
.hero p{color:var(--muted)}

/* Categories */
.cats{max-width:1100px;margin:16px auto;padding:0 16px;display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
.chip{padding:8px 16px;border-radius:999px;border:1px solid var(--border);background:#fff;color:var(--ink);transition:.15s}
.chip.active,.chip:hover{background:var(--ink);color:#fff;border-color:var(--ink)}

/* Products grid */
.grid{max-width:1100px;margin:16px auto 60px;padding:0 16px;display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
.card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;display:flex;flex-direction:column;transition:.2s}
.card:hover{box-shadow:0 8px 24px rgba(0,0,0,.08);transform:translateY(-2px)}
.p-img{height:150px;display:flex;align-items:center;justify-content:center;font-size:64px;background:linear-gradient(135deg,#f0fdf4,#ecfdf5)}
.p-body{padding:14px;display:flex;flex-direction:column;gap:8px;flex:1}
.p-name{font-size:16px;font-weight:700}
.p-desc{font-size:13px;color:var(--muted);flex:1}
.p-price{font-size:18px;font-weight:800;color:var(--green-dark)}
.add-btn{background:var(--green);color:#fff;padding:10px;border-radius:10px;font-weight:700;transition:.15s}
.add-btn:hover{background:var(--green-dark)}
.stepper{display:flex;align-items:center;justify-content:space-between;background:var(--green);border-radius:10px;overflow:hidden}
.stepper button{color:#fff;padding:10px 16px;font-size:18px;font-weight:800}
.stepper .qty{color:#fff;font-weight:800}

/* Cart drawer */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.45);opacity:0;pointer-events:none;transition:.25s;z-index:90}
.overlay.show{opacity:1;pointer-events:auto}
.drawer{position:fixed;top:0;left:0;height:100%;width:min(420px,100%);background:#fff;z-index:100;transform:translateX(-105%);transition:.3s;display:flex;flex-direction:column}
.drawer.show{transform:translateX(0)}
.drawer-head{display:flex;align-items:center;justify-content:space-between;padding:16px;border-bottom:1px solid var(--border)}
.drawer-head h2{font-size:18px}
.close-x{font-size:22px;color:var(--muted);padding:4px 10px}
.cart-items{flex:1;overflow-y:auto;padding:12px 16px;display:flex;flex-direction:column;gap:12px}
.cart-item{display:flex;gap:12px;align-items:center;border:1px solid var(--border);border-radius:12px;padding:10px}
.ci-img{font-size:30px;width:48px;height:48px;display:flex;align-items:center;justify-content:center;background:#f0fdf4;border-radius:10px}
.ci-info{flex:1}
.ci-name{font-size:14px;font-weight:700}
.ci-price{font-size:13px;color:var(--muted)}
.mini-step{display:flex;align-items:center;gap:10px}
.mini-step button{width:26px;height:26px;border-radius:8px;border:1px solid var(--border);font-weight:800}
.mini-step span{min-width:20px;text-align:center;font-weight:700}
.ci-total{font-weight:800;font-size:14px;white-space:nowrap}
.empty{text-align:center;color:var(--muted);margin-top:60px}
.drawer-foot{border-top:1px solid var(--border);padding:16px;display:flex;flex-direction:column;gap:12px}
.total-row{display:flex;justify-content:space-between;font-size:18px;font-weight:800}
.wa-order{background:var(--green);color:#fff;padding:14px;border-radius:12px;font-weight:800;font-size:16px;display:flex;align-items:center;justify-content:center;gap:8px;transition:.15s}
.wa-order:hover{background:var(--green-dark)}
.wa-order:disabled{background:#d1d5db;cursor:not-allowed}
.clear-btn{color:var(--muted);font-size:13px;text-decoration:underline}

/* Checkout modal */
.modal{position:fixed;inset:0;z-index:120;display:none;align-items:center;justify-content:center;padding:16px}
.modal.show{display:flex}
.modal-box{background:#fff;border-radius:16px;width:min(440px,100%);max-height:90vh;overflow-y:auto;padding:24px}
.modal-box h3{margin-bottom:4px;font-size:20px}
.modal-box .sub{color:var(--muted);font-size:13px;margin-bottom:16px}
.field{margin-bottom:12px}
.field label{display:block;font-size:13px;font-weight:700;margin-bottom:6px}
.field input,.field textarea,.field select{width:100%;padding:11px 12px;border:1px solid var(--border);border-radius:10px;outline:none}
.field input:focus,.field textarea:focus{border-color:var(--green)}
.order-sum{background:#f9fafb;border:1px solid var(--border);border-radius:10px;padding:12px;font-size:13px;margin-bottom:16px;max-height:140px;overflow-y:auto}
.order-sum div{display:flex;justify-content:space-between;padding:3px 0}
.order-sum .grand{font-weight:800;border-top:1px dashed var(--border);margin-top:6px;padding-top:8px}

footer{text-align:center;padding:24px;color:var(--muted);font-size:13px;border-top:1px solid var(--border);background:#fff}
.toast{position:fixed;bottom:24px;right:50%;transform:translateX(50%);background:var(--ink);color:#fff;padding:12px 24px;border-radius:999px;z-index:200;opacity:0;transition:.3s;pointer-events:none;font-weight:600}
.toast.show{opacity:1}
@media(max-width:640px){.hero h1{font-size:22px}.p-img{font-size:52px;height:120px}}
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="logo">متجر<span>نا</span> 🛍️</div>
    <button class="cart-btn" onclick="openCart()">
      🛒 السلة
      <span class="cart-count" id="cartCount">0</span>
    </button>
  </div>
</header>

<section class="hero">
  <h1>تسوّق بسهولة واطلب عبر واتساب 📲</h1>
  <p>اختر منتجاتك، اضغط زر واحد، ويصلك طلبك مباشرة على واتساب للتأكيد والتوصيل.</p>
</section>

<div class="cats" id="cats"></div>
<div class="grid" id="grid"></div>

<!-- Cart drawer -->
<div class="overlay" id="overlay" onclick="closeCart()"></div>
<aside class="drawer" id="drawer">
  <div class="drawer-head">
    <h2>🛒 سلة المشتريات</h2>
    <button class="close-x" onclick="closeCart()">✕</button>
  </div>
  <div class="cart-items" id="cartItems"></div>
  <div class="drawer-foot">
    <div class="total-row"><span>المجموع</span><span id="cartTotal">0 د.م.</span></div>
    <button class="wa-order" id="checkoutBtn" onclick="openCheckout()">✅ إتمام الطلب عبر واتساب</button>
    <button class="clear-btn" onclick="clearCart()">تفريغ السلة</button>
  </div>
</aside>

<!-- Checkout modal -->
<div class="modal" id="modal">
  <div class="modal-box">
    <h3>📋 معلومات التوصيل</h3>
    <p class="sub">سنرسل تفاصيل طلبك إلى واتساب المتجر للتأكيد.</p>
    <div class="order-sum" id="orderSum"></div>
    <div class="field"><label>الاسم الكامل *</label><input id="fName" placeholder="مثال: يوسف العلوي"></div>
    <div class="field"><label>رقم الهاتف *</label><input id="fPhone" placeholder="06XXXXXXXX" inputmode="tel"></div>
    <div class="field"><label>المدينة *</label><input id="fCity" placeholder="مثال: الدار البيضاء"></div>
    <div class="field"><label>العنوان الكامل</label><textarea id="fAddr" rows="2" placeholder="الحي، الشارع، رقم العمارة..."></textarea></div>
    <div class="field"><label>ملاحظات</label><input id="fNotes" placeholder="أي تفاصيل إضافية"></div>
    <button class="wa-order" style="width:100%" onclick="sendWhatsApp()">📲 إرسال الطلب على واتساب</button>
    <button class="clear-btn" style="width:100%;margin-top:10px" onclick="closeModal()">رجوع</button>
  </div>
</div>

<div class="toast" id="toast"></div>

<footer>متجرنا © 2026 — الدفع عند الاستلام 🚚 | الطلب عبر واتساب</footer>

<script>
/* ⚙️ الإعدادات: ضع رقم واتساب المتجر هنا بصيغة دولية بدون + */
const STORE_WHATSAPP = "212600000000";
const CURRENCY = "د.م.";
const FREE_SHIPPING_FROM = 500;
const SHIPPING_FEE = 30;

const PRODUCTS = [
 {id:1, name:"سماعات لاسلكية Pro", desc:"بلوتوث 5.3، عزل ضوضاء، بطارية 30 ساعة", price:249, cat:"إلكترونيات", img:"🎧"},
 {id:2, name:"ساعة ذكية X2", desc:"شاشة AMOLED، قياس نبض القلب، مقاومة للماء", price:399, cat:"إلكترونيات", img:"⌚"},
 {id:3, name:"حقيبة جلدية أنيقة", desc:"جلد طبيعي، مناسبة للعمل والسفر", price:299, cat:"أزياء", img:"👜"},
 {id:4, name:"حذاء رياضي Air Flex", desc:"خفيف ومريح، نعل مرن ماص للصدمات", price:349, cat:"أزياء", img:"👟"},
 {id:5, name:"عطر شرقي فاخر", desc:"عود وعنبر، ثبات يدوم أكثر من 12 ساعة", price:199, cat:"عطور", img:"🧴"},
 {id:6, name:"مصباح مكتب LED", desc:"إضاءة قابلة للتعديل، حماية للعينين", price:129, cat:"المنزل", img:"💡"},
 {id:7, name:"كوب قهوة حراري", desc:"يحافظ على الحرارة 12 ساعة، ستانلس ستيل", price:89, cat:"المنزل", img:"☕"},
 {id:8, name:"عطر فرنسي كلاسيك", desc:"رائحة منعشة للاستعمال اليومي", price:159, cat:"عطور", img:"🌸"},
 {id:9, name:"نظارات شمسية UV400", desc:"حماية كاملة، إطار خفيف متين", price:119, cat:"أزياء", img:"🕶️"},
 {id:10, name:"شاحن سريع 65W", desc:"شحن سريع للهاتف واللابتوب مع كابل", price:139, cat:"إلكترونيات", img:"🔌"},
];

let cart = JSON.parse(localStorage.getItem("cart")||"{}");
let activeCat = "الكل";

function saveCart(){ localStorage.setItem("cart", JSON.stringify(cart)); }
function fmt(n){ return n + " " + CURRENCY; }

function renderCats(){
  const cats = ["الكل", ...new Set(PRODUCTS.map(p=>p.cat))];
  document.getElementById("cats").innerHTML = cats.map(c=>
    `<button class="chip ${c===activeCat?'active':''}" onclick="setCat('${c}')">${c}</button>`).join("");
}
function setCat(c){ activeCat=c; renderCats(); renderGrid(); }

function renderGrid(){
  const list = PRODUCTS.filter(p=>activeCat==="الكل"||p.cat===activeCat);
  document.getElementById("grid").innerHTML = list.map(p=>{
    const q = cart[p.id]||0;
    return `<div class="card">
      <div class="p-img">${p.img}</div>
      <div class="p-body">
        <div class="p-name">${p.name}</div>
        <div class="p-desc">${p.desc}</div>
        <div class="p-price">${fmt(p.price)}</div>
        ${q===0
          ? `<button class="add-btn" onclick="addItem(${p.id})">🛒 أضف إلى السلة</button>`
          : `<div class="stepper">
               <button onclick="changeQty(${p.id},1)">+</button>
               <span class="qty">${q}</span>
               <button onclick="changeQty(${p.id},-1)">−</button>
             </div>`}
      </div>
    </div>`;
  }).join("");
}

function addItem(id){ cart[id]=(cart[id]||0)+1; saveCart(); update(); toast("✅ تمت الإضافة إلى السلة"); }
function changeQty(id,d){
  cart[id]=(cart[id]||0)+d;
  if(cart[id]<=0) delete cart[id];
  saveCart(); update();
}
function removeItem(id){ delete cart[id]; saveCart(); update(); }
function clearCart(){ cart={}; saveCart(); update(); }

function cartList(){ return Object.keys(cart).map(id=>{ const p=PRODUCTS.find(x=>x.id==id); return {...p, qty:cart[id]}; }); }
function subtotal(){ return cartList().reduce((s,i)=>s+i.price*i.qty,0); }

function update(){
  const items = cartList();
  const count = items.reduce((s,i)=>s+i.qty,0);
  const sub = subtotal();
  const shipping = sub===0?0:(sub>=FREE_SHIPPING_FROM?0:SHIPPING_FEE);
  document.getElementById("cartCount").textContent = count;
  document.getElementById("cartTotal").textContent = fmt(sub+shipping) + (shipping? " (مع التوصيل)":"");
  document.getElementById("checkoutBtn").disabled = count===0;

  const box = document.getElementById("cartItems");
  if(count===0){ box.innerHTML = `<div class="empty">🛒<br>سلتك فارغة<br><small>أضف منتجات لبدء الطلب</small></div>`; }
  else{
    box.innerHTML = items.map(i=>`
      <div class="cart-item">
        <div class="ci-img">${i.img}</div>
        <div class="ci-info">
          <div class="ci-name">${i.name}</div>
          <div class="ci-price">${fmt(i.price)}</div>
          <div class="mini-step" style="margin-top:6px">
            <button onclick="changeQty(${i.id},1)">+</button><span>${i.qty}</span><button onclick="changeQty(${i.id},-1)">−</button>
            <button onclick="removeItem(${i.id})" style="color:#ef4444;border-color:#fecaca" title="حذف">🗑</button>
          </div>
        </div>
        <div class="ci-total">${fmt(i.price*i.qty)}</div>
      </div>`).join("");
  }
  renderGrid();
}

function openCart(){ document.getElementById("drawer").classList.add("show"); document.getElementById("overlay").classList.add("show"); }
function closeCart(){ document.getElementById("drawer").classList.remove("show"); document.getElementById("overlay").classList.remove("show"); }

function openCheckout(){
  closeCart();
  const items = cartList(); const sub = subtotal();
  const shipping = sub>=FREE_SHIPPING_FROM?0:SHIPPING_FEE;
  document.getElementById("orderSum").innerHTML =
    items.map(i=>`<div><span>${i.name} × ${i.qty}</span><span>${fmt(i.price*i.qty)}</span></div>`).join("") +
    `<div><span>التوصيل</span><span>${shipping===0?"مجاني 🎉":fmt(shipping)}</span></div>` +
    `<div class="grand"><span>المجموع</span><span>${fmt(sub+shipping)}</span></div>`;
  document.getElementById("modal").classList.add("show");
}
function closeModal(){ document.getElementById("modal").classList.remove("show"); }

function sendWhatsApp(){
  const name = document.getElementById("fName").value.trim();
  const phone = document.getElementById("fPhone").value.trim();
  const city = document.getElementById("fCity").value.trim();
  if(!name || !phone || !city){ toast("⚠️ يرجى ملء الاسم والهاتف والمدينة"); return; }
  const items = cartList(); const sub = subtotal();
  const shipping = sub>=FREE_SHIPPING_FROM?0:SHIPPING_FEE;
  let msg = "🛍️ *طلب جديد من المتجر*\n━━━━━━━━━━━━━━\n";
  items.forEach(i=>{ msg += `▪️ ${i.name}\n   الكمية: ${i.qty} × ${i.price} = ${i.price*i.qty} ${CURRENCY}\n`; });
  msg += "━━━━━━━━━━━━━━\n";
  msg += `📦 التوصيل: ${shipping===0?"مجاني":shipping+" "+CURRENCY}\n`;
  msg += `💰 *المجموع: ${sub+shipping} ${CURRENCY}*\n\n`;
  msg += `👤 الاسم: ${name}\n📞 الهاتف: ${phone}\n🏙️ المدينة: ${city}\n`;
  const addr = document.getElementById("fAddr").value.trim();
  const notes = document.getElementById("fNotes").value.trim();
  if(addr) msg += `📍 العنوان: ${addr}\n`;
  if(notes) msg += `📝 ملاحظات: ${notes}\n`;
  window.open(`https://wa.me/${STORE_WHATSAPP}?text=${encodeURIComponent(msg)}`, "_blank");
  toast("📲 جارٍ فتح واتساب...");
}

let toastTimer;
function toast(t){
  const el = document.getElementById("toast");
  el.textContent = t; el.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>el.classList.remove("show"), 2200);
}

renderCats(); update();
</script>
</body>
</html>
