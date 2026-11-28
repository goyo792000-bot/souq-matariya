<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>سوق المطرية</title>
  <meta name="theme-color" content="#7c3aed" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="سوق المطرية" />
  <link rel="manifest" href="manifest.json" />
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: #faf9ff; color: #1e1b4b; padding-bottom: 85px; }
    header { background: linear-gradient(135deg, #6d28d9, #9333ea); color: #fff; padding: 16px; position: sticky; top: 0; z-index: 20; }
    .top-bar { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .brand h1 { margin: 0; font-size: 20px; }
    .brand p { margin: 2px 0 0; font-size: 12px; opacity: .9; }
    .actions { display: flex; gap: 8px; align-items: center; }
    button { border: none; border-radius: 10px; padding: 8px 12px; cursor: pointer; font-weight: 600; font-size: 13px; }
    .btn-light { background: rgba(255,255,255,.18); color: #fff; }
    .btn-install { background: #fff; color: #6d28d9; font-weight: 700; }
    .btn-primary { background: #7c3aed; color: #fff; }
    .btn-green { background: #16a34a; color: #fff; }
    .search-box { margin-top: 12px; }
    .search-box input { width: 100%; padding: 10px 14px; border-radius: 12px; border: none; font-size: 14px; outline: none; }
    .container { max-width: 900px; margin: 16px auto; padding: 0 14px; }
    h2 { font-size: 17px; margin: 18px 0 10px; }
    .cats { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 6px; }
    .cat-btn { background: #fff; color: #4c1d95; border: 1px solid #ddd6fe; white-space: nowrap; }
    .cat-btn.active { background: #7c3aed; color: #fff; border-color: #7c3aed; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 12px; }
    .card { background: #fff; border: 1px solid #ede9fe; border-radius: 14px; padding: 14px; box-shadow: 0 2px 8px rgba(109,40,217,.05); }
    .card h3 { margin: 0 0 4px; font-size: 16px; }
    .muted { color: #6b7280; font-size: 13px; margin: 0 0 10px; }
    .item-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-top: 1px dashed #e5e7eb; font-size: 14px; }
    .cart-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #1e1b4b; color: #fff; padding: 12px 16px; display: none; justify-content: space-between; align-items: center; z-index: 30; }
    .modal-bg { position: fixed; inset: 0; background: rgba(0,0,0,.5); display: none; justify-content: center; align-items: center; padding: 14px; z-index: 50; }
    .modal { background: #fff; color: #1e1b4b; width: 100%; max-width: 520px; max-height: 85vh; overflow-y: auto; border-radius: 16px; padding: 18px; }
    .modal input, .modal select { width: 100%; padding: 9px 12px; margin: 6px 0 12px; border: 1px solid #d1d5db; border-radius: 10px; font-size: 14px; }
    .wa-float { position: fixed; bottom: 72px; left: 16px; background: #22c55e; color: #fff; text-decoration: none; padding: 10px 14px; border-radius: 999px; font-weight: 700; font-size: 13px; box-shadow: 0 4px 12px rgba(0,0,0,.2); z-index: 25; }
    .order-box { border: 1px solid #e5e7eb; border-radius: 10px; padding: 10px; margin-bottom: 10px; font-size: 13px; }
  </style>
</head>
<body>
  <header>
    <div class="top-bar">
      <div class="brand">
        <h1>سوق المطرية</h1>
        <p>توصيل سريع داخل المطرية • عمولة 15%</p>
      </div>
      <div class="actions">
        <button id="installBtn" class="btn-install" onclick="installPWA()">📲 تثبيت التطبيق</button>
        <button class="btn-light" onclick="openAdmin()">⚙️</button>
      </div>
    </div>
    <div class="search-box">
      <input id="searchInput" type="text" placeholder="ابحث عن محل أو منتج في المطرية..." oninput="renderStores()" />
    </div>
  </header>

  <div class="container">
    <h2>الأقسام</h2>
    <div id="catsBox" class="cats"></div>

    <h2>محلات سوق المطرية</h2>
    <div id="storesBox" class="grid"></div>
  </div>

  <a id="waLink" class="wa-float" href="https://wa.me/201009236740" target="_blank">💬 خدمة العملاء</a>

  <div id="cartBar" class="cart-bar">
    <div><strong id="cartSummary">0 منتجات</strong> • <span id="cartTotal">0 ج.م</span></div>
    <button class="btn-green" onclick="openCheckout()">إتمام الطلب</button>
  </div>

  <!-- نافذة إتمام الطلب -->
  <div id="checkoutModal" class="modal-bg">
    <div class="modal">
      <h3>إتمام الطلب</h3>
      <div id="cartItemsList"></div>
      <p id="feeInfo" class="muted"></p>
      <label>الاسم</label>
      <input id="custName" type="text" placeholder="اكتب اسمك" />
      <label>رقم الموبايل</label>
      <input id="custPhone" type="tel" placeholder="01xxxxxxxxx" />
      <label>العنوان في المطرية</label>
      <input id="custAddress" type="text" placeholder="الشارع / العلامة المميزة" />
      <div style="display:flex; gap:8px; justify-content:flex-end;">
        <button onclick="closeModal('checkoutModal')">إلغاء</button>
        <button class="btn-primary" onclick="submitOrder()">تأكيد الطلب</button>
      </div>
    </div>
  </div>

  <!-- نافذة لوحة التحكم -->
  <div id="adminModal" class="modal-bg">
    <div class="modal">
      <h3>لوحة تحكم سوق المطرية</h3>
      <div id="adminStats" class="muted"></div>
      <h4>إضافة محل جديد</h4>
      <input id="newStoreName" type="text" placeholder="اسم المحل" />
      <select id="newStoreCat">
        <option value="food">أكل ومشروبات</option>
        <option value="market">سوبر ماركت</option>
        <option value="pharmacy">صيدلية</option>
        <option value="clothes">ملابس</option>
      </select>
      <input id="newProdName" type="text" placeholder="اسم أول منتج (مثال: كشري وسط)" />
      <input id="newProdPrice" type="number" placeholder="سعر المنتج بالجنيه" />
      <button class="btn-primary" onclick="addStore()">إضافة المحل</button>

      <h4>الطلبات الواردة</h4>
      <div id="ordersList"></div>
      <div style="text-align:left; margin-top:12px;">
        <button onclick="closeModal('adminModal')">إغلاق</button>
      </div>
    </div>
  </div>

  <script>
    const DELIVERY_FEE = 20;
    const CATEGORIES = [
      { id: "all", name: "الكل" },
      { id: "food", name: "أكل ومشروبات" },
      { id: "market", name: "سوبر ماركت" },
      { id: "pharmacy", name: "صيدلية" },
      { id: "clothes", name: "ملابس" }
    ];

    const DEFAULT_STORES = [
      {
        id: 1, name: "مطعم أبو طارق المطرية", cat: "food", desc: "أكل بيتي وكشري وطواجن",
        items: [
          { id: 101, name: "وجبة كشري كبير", price: 45 },
          { id: 102, name: "طاجن لحمة بالبصل", price: 95 }
        ]
      },
      {
        id: 2, name: "ماركت النور", cat: "market", desc: "مستلزمات البيت والمشروبات",
        items: [
          { id: 201, name: "لبن كامل الدسم 1 لتر", price: 38 },
          { id: 202, name: "زيت خليط 1 لتر", price: 75 }
        ]
      },
      {
        id: 3, name: "صيدلية الشفاء", cat: "pharmacy", desc: "أدوية ومستلزمات طبية",
        items: [
          { id: 301, name: "فيتامين سي فوار", price: 35 },
          { id: 302, name: "شاش معقم ومطهر", price: 25 }
        ]
      }
    ];

    let selectedCat = "all";
    let stores = JSON.parse(localStorage.getItem("souq_stores") || "null") || DEFAULT_STORES;
    let orders = JSON.parse(localStorage.getItem("souq_orders") || "[]");
    let cart = [];
    let deferredPrompt = null;

    function saveData() {
      localStorage.setItem("souq_stores", JSON.stringify(stores));
      localStorage.setItem("souq_orders", JSON.stringify(orders));
    }

    function renderCats() {
      const box = document.getElementById("catsBox");
      box.innerHTML = CATEGORIES.map(c =>
        `<button class="cat-btn ${selectedCat === c.id ? "active" : ""}" onclick="selectCat('${c.id}')">${c.name}</button>`
      ).join("");
    }

    function selectCat(id) {
      selectedCat = id;
      renderCats();
      renderStores();
    }

    function renderStores() {
      const q = (document.getElementById("searchInput").value || "").trim().toLowerCase();
      const box = document.getElementById("storesBox");
      const filtered = stores.filter(s => {
        const matchCat = selectedCat === "all" || s.cat === selectedCat;
        const matchText = !q || s.name.toLowerCase().includes(q) || s.items.some(i => i.name.toLowerCase().includes(q));
        return matchCat && matchText;
      });

      if (!filtered.length) {
        box.innerHTML = `<p class="muted">لا توجد محلات مطابقة حالياً.</p>`;
        return;
      }

      box.innerHTML = filtered.map(s => `
        <div class="card">
          <h3>${s.name}</h3>
          <p class="muted">${s.desc || ""}</p>
          ${s.items.map(i => `
            <div class="item-row">
              <span>${i.name} — <strong>${i.price} ج.م</strong></span>
              <button class="btn-primary" onclick="addToCart('${s.name}', '${i.name}', ${i.price})">+ أضف</button>
            </div>
          `).join("")}
        </div>
      `).join("");
    }

    function addToCart(storeName, itemName, price) {
      const found = cart.find(x => x.store === storeName && x.name === itemName);
      if (found) found.qty += 1;
      else cart.push({ store: storeName, name: itemName, price, qty: 1 });
      renderCartBar();
    }

    function renderCartBar() {
      const bar = document.getElementById("cartBar");
      const count = cart.reduce((sum, x) => sum + x.qty, 0);
      const subtotal = cart.reduce((sum, x) => sum + x.price * x.qty, 0);
      if (!count) {
        bar.style.display = "none";
        return;
      }
      bar.style.display = "flex";
      document.getElementById("cartSummary").textContent = `${count} منتج`;
      document.getElementById("cartTotal").textContent = `${subtotal + DELIVERY_FEE} ج.م (شامل التوصيل)`;
    }

    function openCheckout() {
      const subtotal = cart.reduce((sum, x) => sum + x.price * x.qty, 0);
      document.getElementById("cartItemsList").innerHTML = cart.map(x =>
        `<div class="item-row"><span>${x.name} (${x.store}) × ${x.qty}</span><strong>${x.price * x.qty} ج.م</strong></div>`
      ).join("");
      document.getElementById("feeInfo").textContent = `المنتجات: ${subtotal} ج.م + توصيل المطرية: ${DELIVERY_FEE} ج.م = الإجمالي ${subtotal + DELIVERY_FEE} ج.م`;
      document.getElementById("checkoutModal").style.display = "flex";
    }

    function submitOrder() {
      const name = document.getElementById("custName").value.trim();
      const phone = document.getElementById("custPhone").value.trim();
      const address = document.getElementById("custAddress").value.trim();
      if (!name || !phone || !address) {
        alert("من فضلك اكتب الاسم والموبايل والعنوان.");
        return;
      }
      const subtotal = cart.reduce((sum, x) => sum + x.price * x.qty, 0);
      const commission = Math.round(subtotal * 0.15);
      orders.unshift({
        id: Date.now(),
        name, phone, address,
        items: [...cart],
        subtotal,
        delivery: DELIVERY_FEE,
        total: subtotal + DELIVERY_FEE,
        commission,
        status: "جديد"
      });
      saveData();
      cart = [];
      renderCartBar();
      closeModal("checkoutModal");
      alert("تم تسجيل طلبك بنجاح! هنتواصل معاك قريب.");
    }

    function openAdmin() {
      const pass = prompt("أدخل كلمة مرور الإدارة:");
      if (pass !== "1234" && pass !== "matariya") {
        if (pass !== null) alert("كلمة المرور غير صحيحة.");
        return;
      }
      renderAdmin();
      document.getElementById("adminModal").style.display = "flex";
    }

    function renderAdmin() {
      const totalCommission = orders.reduce((s, o) => s + (o.commission || 0), 0);
      document.getElementById("adminStats").textContent = `عدد الطلبات: ${orders.length} | إجمالي عمولتك (15%): ${totalCommission} ج.م`;
      document.getElementById("ordersList").innerHTML = orders.length ? orders.map(o => `
        <div class="order-box">
          <div><strong>#${o.id.toString().slice(-4)}</strong> — ${o.name} (${o.phone})</div>
          <div>العنوان: ${o.address}</div>
          <div>الإجمالي: <strong>${o.total} ج.م</strong> | عمولتك: ${o.commission} ج.م | الحالة: <strong>${o.status}</strong></div>
          <div style="margin-top:6px;">
            <button class="btn-green" onclick="markDelivered(${o.id})">تم التسليم</button>
          </div>
        </div>
      `).join("") : `<p class="muted">لا توجد طلبات حتى الآن.</p>`;
    }

    function markDelivered(id) {
      orders = orders.map(o => o.id === id ? { ...o, status: "تم التسليم" } : o);
      saveData();
      renderAdmin();
    }

    function addStore() {
      const name = document.getElementById("newStoreName").value.trim();
      const cat = document.getElementById("newStoreCat").value;
      const prodName = document.getElementById("newProdName").value.trim();
      const prodPrice = Number(document.getElementById("newProdPrice").value);
      if (!name || !prodName || !prodPrice) {
        alert("أكمل بيانات المحل والمنتج والسعر.");
        return;
      }
      stores.push({
        id: Date.now(),
        name,
        cat,
        desc: "محل جديد في سوق المطرية",
        items: [{ id: Date.now() + 1, name: prodName, price: prodPrice }]
      });
      saveData();
      renderStores();
      document.getElementById("newStoreName").value = "";
      document.getElementById("newProdName").value = "";
      document.getElementById("newProdPrice").value = "";
      alert("تم إضافة المحل بنجاح.");
    }

    function closeModal(id) {
      document.getElementById(id).style.display = "none";
    }

    window.addEventListener("beforeinstallprompt", (e) => {
      e.preventDefault();
      deferredPrompt = e;
    });

    function installPWA() {
      if (deferredPrompt) {
        deferredPrompt.prompt();
        deferredPrompt.userChoice.finally(() => {
          deferredPrompt = null;
        });
      } else {
        alert("لتثبيت التطبيق: اضغط على الثلاث نقاط (⋮) في أعلى متصفح كروم ثم اختر «تثبيت التطبيق» أو «الإضافة إلى الشاشة الرئيسية».");
      }
    }

    if ("serviceWorker" in navigator) {
      window.addEventListener("load", () => {
        navigator.serviceWorker.register("./sw.js").catch(() => {});
      });
    }

    renderCats();
    renderStores();
  </script>
</body>
</html>
