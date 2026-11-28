<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#7c3aed" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="سوق المطرية" />
  <title>سوق المطرية | اطلب أي حاجة في المطرية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #7c3aed;
      --primary-dark: #6d28d9;
      --primary-light: #f3e8ff;
      --bg: #faf9ff;
      --card: #ffffff;
      --text: #1e1b2e;
      --muted: #6b687b;
      --border: #e9e4f5;
      --success: #16a34a;
      --warning: #f59e0b;
      --danger: #dc2626;
      --shadow: 0 4px 16px rgba(124, 58, 237, 0.08);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Cairo', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: #ede9fe;
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-shell {
      width: 100%;
      max-width: 480px;
      background: var(--bg);
      min-height: 100vh;
      position: relative;
      padding-bottom: 100px;
      box-shadow: 0 0 30px rgba(124, 58, 237, 0.14);
      overflow-x: hidden;
    }

    .header {
      background: linear-gradient(135deg, var(--primary) 0%, #9333ea 100%);
      color: #fff;
      padding: 16px 16px 20px;
      border-bottom-left-radius: 24px;
      border-bottom-right-radius: 24px;
      position: sticky;
      top: 0;
      z-index: 50;
      box-shadow: 0 4px 16px rgba(124, 58, 237, 0.28);
    }

    .header-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      gap: 6px;
    }

    .logo-wrap {
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .logo-icon {
      width: 38px;
      height: 38px;
      background: #fff;
      color: var(--primary);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      font-weight: 900;
      box-shadow: 0 2px 8px rgba(0,0,0,0.12);
      flex-shrink: 0;
    }

    .logo-text h1 {
      font-size: 17px;
      font-weight: 900;
      line-height: 1.2;
    }

    .logo-text span {
      font-size: 10.5px;
      opacity: 0.94;
      display: block;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-shrink: 0;
    }

    .icon-btn {
      background: rgba(255,255,255,0.2);
      border: 1px solid rgba(255,255,255,0.25);
      color: #fff;
      padding: 6px 9px;
      border-radius: 11px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 3px;
      transition: 0.2s;
    }

    .icon-btn:active { transform: scale(0.95); }

    .install-btn {
      background: #fff;
      color: var(--primary);
      display: none;
    }

    .search-box {
      position: relative;
    }

    .search-box input {
      width: 100%;
      padding: 11px 40px 11px 14px;
      border-radius: 14px;
      border: none;
      outline: none;
      font-size: 14px;
      background: #fff;
      color: var(--text);
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    .search-box .search-icon {
      position: absolute;
      right: 13px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 16px;
      color: var(--muted);
    }

    .section {
      padding: 16px;
    }

    .section-title {
      font-size: 16px;
      font-weight: 800;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .user-strip {
      background: #ffffff;
      border: 1.5px solid #ddd6fe;
      border-radius: 16px;
      padding: 11px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
      box-shadow: var(--shadow);
    }

    .role-badge {
      display: inline-block;
      background: var(--primary-light);
      color: var(--primary);
      font-size: 11px;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 8px;
      margin-right: 6px;
    }

    .add-store-banner {
      background: #ffffff;
      border: 1.5px dashed #7c3aed;
      border-radius: 16px;
      padding: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      box-shadow: var(--shadow);
    }

    .categories {
      display: flex;
      gap: 10px;
      overflow-x: auto;
      padding-bottom: 6px;
      scrollbar-width: none;
    }
    .categories::-webkit-scrollbar { display: none; }

    .cat-item {
      flex: 0 0 auto;
      background: var(--card);
      border: 2px solid transparent;
      border-radius: 16px;
      padding: 10px 14px;
      min-width: 82px;
      text-align: center;
      cursor: pointer;
      box-shadow: var(--shadow);
      transition: 0.2s;
    }

    .cat-item.active {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .cat-emoji {
      font-size: 24px;
      display: block;
      margin-bottom: 4px;
    }

    .cat-name {
      font-size: 12px;
      font-weight: 700;
      color: var(--text);
    }

    .stores-list {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .store-card {
      background: var(--card);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: transform 0.15s;
      border: 1px solid var(--border);
    }

    .store-card:active { transform: scale(0.985); }

    .store-banner {
      height: 115px;
      background: linear-gradient(135deg, #f3e8ff, #ddd6fe);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 52px;
      position: relative;
    }

    .store-badge {
      position: absolute;
      top: 10px;
      right: 10px;
      background: #ffffff;
      color: var(--primary);
      font-size: 11px;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 20px;
      box-shadow: 0 2px 6px rgba(124, 58, 237, 0.12);
    }

    .store-time {
      position: absolute;
      bottom: 10px;
      left: 10px;
      background: rgba(30, 27, 46, 0.86);
      color: #fff;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 20px;
    }

    .store-info {
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .store-name {
      font-size: 16px;
      font-weight: 800;
      margin-bottom: 2px;
    }

    .store-desc {
      font-size: 12px;
      color: var(--muted);
    }

    .store-rating {
      background: #f5f3ff;
      color: var(--primary);
      font-weight: 800;
      font-size: 13px;
      padding: 5px 9px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      gap: 3px;
    }

    .view { display: none; }
    .view.active { display: block; animation: fadeIn 0.2s ease; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .back-bar {
      background: var(--card);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      gap: 12px;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 40;
    }

    .back-btn {
      background: var(--primary-light);
      color: var(--primary);
      border: none;
      width: 36px;
      height: 36px;
      border-radius: 10px;
      font-size: 18px;
      font-weight: 800;
      cursor: pointer;
    }

    .products-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
      padding: 16px;
    }

    .product-card {
      background: var(--card);
      border-radius: 14px;
      padding: 12px;
      display: flex;
      align-items: center;
      gap: 12px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
    }

    .product-img {
      width: 64px;
      height: 64px;
      border-radius: 12px;
      background: var(--primary-light);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 32px;
      flex-shrink: 0;
    }

    .product-details {
      flex: 1;
    }

    .product-title {
      font-size: 15px;
      font-weight: 800;
      margin-bottom: 4px;
    }

    .product-price {
      font-size: 14px;
      font-weight: 800;
      color: var(--primary);
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--bg);
      padding: 4px;
      border-radius: 12px;
      border: 1px solid var(--border);
    }

    .qty-btn {
      width: 30px;
      height: 30px;
      border-radius: 9px;
      border: none;
      background: var(--primary);
      color: #fff;
      font-size: 18px;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .qty-btn.minus {
      background: #ede9fe;
      color: var(--text);
    }

    .qty-val {
      font-size: 14px;
      font-weight: 800;
      min-width: 18px;
      text-align: center;
    }

    .cart-bar {
      position: fixed;
      bottom: 16px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 32px);
      max-width: 448px;
      background: var(--primary);
      color: #fff;
      padding: 14px 18px;
      border-radius: 16px;
      display: none;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 8px 24px rgba(124, 58, 237, 0.35);
      cursor: pointer;
      z-index: 60;
    }

    .cart-bar.show { display: flex; }

    .cart-count {
      background: rgba(255,255,255,0.22);
      padding: 3px 10px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 13px;
      margin-left: 8px;
    }

    .wa-support {
      position: fixed;
      bottom: 80px;
      left: 16px;
      background: #ffffff;
      color: var(--text);
      border: 2px solid var(--primary);
      padding: 8px 13px;
      border-radius: 24px;
      display: flex;
      align-items: center;
      gap: 7px;
      font-size: 12px;
      font-weight: 800;
      text-decoration: none;
      box-shadow: 0 6px 18px rgba(124, 58, 237, 0.22);
      z-index: 55;
    }

    .wa-support span.wa-dot {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: #25d366;
      color: #fff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 13px;
    }

    .card-box {
      background: var(--card);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
    }

    .summary-row {
      display: flex;
      justify-content: space-between;
      margin-bottom: 8px;
      font-size: 14px;
    }

    .summary-row.total {
      border-top: 1px dashed var(--border);
      padding-top: 10px;
      margin-top: 6px;
      font-size: 17px;
      font-weight: 900;
      color: var(--primary);
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 5px;
    }

    .form-group input, .form-group textarea, .form-group select {
      width: 100%;
      padding: 11px 13px;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      font-size: 14px;
      outline: none;
      background: #fff;
    }

    .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
      border-color: var(--primary);
    }

    .auth-tabs, .role-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 14px;
    }

    .auth-tabs {
      background: var(--bg);
      padding: 4px;
      border-radius: 12px;
    }

    .auth-tab {
      padding: 9px;
      border-radius: 9px;
      border: none;
      background: transparent;
      font-weight: 800;
      font-size: 13px;
      color: var(--muted);
      cursor: pointer;
    }

    .auth-tab.active {
      background: var(--primary);
      color: #fff;
    }

    .role-opt {
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 11px 8px;
      text-align: center;
      cursor: pointer;
      font-weight: 800;
      font-size: 13px;
      background: #fff;
      color: var(--text);
    }

    .role-opt.active {
      border-color: var(--primary);
      background: var(--primary-light);
      color: var(--primary);
    }

    .pay-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .pay-opt {
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      text-align: center;
      cursor: pointer;
      font-weight: 700;
      font-size: 13px;
      background: #fff;
    }

    .pay-opt.active {
      border-color: var(--primary);
      background: var(--primary-light);
      color: var(--primary);
    }

    .primary-btn {
      width: 100%;
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 14px;
      border-radius: 14px;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 4px 14px rgba(124, 58, 237, 0.3);
    }

    .primary-btn:active { transform: scale(0.98); }

    .order-confirm-box {
      background: #f5f3ff;
      border: 1.5px solid #c4b5fd;
      border-radius: 14px;
      padding: 14px;
      margin-top: 14px;
      display: none;
    }

    .order-confirm-box.show { display: block; }

    .stats-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 16px;
    }

    .stat-card {
      background: var(--card);
      padding: 14px;
      border-radius: 14px;
      border: 1px solid var(--border);
      text-align: center;
    }

    .stat-val {
      font-size: 20px;
      font-weight: 900;
      color: var(--primary);
    }

    .stat-lbl {
      font-size: 12px;
      color: var(--muted);
      font-weight: 700;
    }

    .order-item {
      background: var(--card);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
    }

    .order-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }

    .status-badge {
      padding: 4px 10px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: 800;
    }

    .status-new { background: #fef3c7; color: #b45309; }
    .status-done { background: #dcfce7; color: #15803d; }

    .btn-sm {
      padding: 7px 12px;
      border-radius: 10px;
      border: none;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      background: var(--primary);
      color: #fff;
    }

    .btn-outline {
      background: #fff;
      color: var(--primary);
      border: 1.5px solid var(--primary);
    }

    pre.code-box {
      background: #1e1b2e;
      color: #f8fafc;
      padding: 12px;
      border-radius: 12px;
      font-size: 11px;
      overflow-x: auto;
      direction: ltr;
      text-align: left;
      margin-top: 10px;
      display: none;
    }

    .toast {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #1e1b2e;
      color: #fff;
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 700;
      z-index: 100;
      display: none;
      box-shadow: 0 6px 20px rgba(0,0,0,0.2);
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <div id="toast" class="toast"></div>

    <!-- HOME VIEW -->
    <div id="homeView" class="view active">
      <div class="header">
        <div class="header-top">
          <div class="logo-wrap">
            <div class="logo-icon">🛍️</div>
            <div class="logo-text">
              <h1>سوق المطرية</h1>
              <span>الطلبات داخل التطبيق • خدمة عملاء واتساب</span>
            </div>
          </div>
          <div class="header-actions">
            <button id="installAppBtn" class="icon-btn install-btn" onclick="installPWA()">📲 تثبيت</button>
            <button class="icon-btn" id="headerAccountBtn" onclick="openAccountView()">👤 حسابي</button>
            <button class="icon-btn" onclick="openAdminAuth()">⚙️</button>
          </div>
        </div>
        <div class="search-box">
          <span class="search-icon">🔍</span>
          <input type="text" id="searchInput" placeholder="ابحث في سوق المطرية..." oninput="renderStores()" />
        </div>
      </div>

      <div class="section">
        <div class="user-strip" id="userStrip"></div>

        <div class="add-store-banner" id="sellerAddStoreBox" style="display:none;">
          <div>
            <div style="font-size:13px;font-weight:800;color:var(--primary);">إضافة محلك في سوق المطرية</div>
            <div style="font-size:11px;color:var(--muted);">أنت مسجل كـ <strong>بائع</strong> — أضف محلك ومنتجاتك للمراجعة</div>
          </div>
          <button class="btn-sm" onclick="showView('addStoreView')">+ إضافة محلك</button>
        </div>

        <div id="customerStoresSection">
          <div class="section-title">الأقسام</div>
          <div class="categories" id="categoriesList"></div>

          <div class="section-title" style="margin-top:16px;">
            <span>محلات سوق المطرية</span>
            <span style="font-size:12px;color:var(--primary);" id="storesCount"></span>
          </div>
          <div class="stores-list" id="storesList"></div>
        </div>
      </div>
    </div>

    <!-- ACCOUNT / AUTH VIEW -->
    <div id="accountView" class="view">
      <div class="back-bar">
        <button class="back-btn" onclick="showView('homeView')">→</button>
        <h2 style="font-size:17px;font-weight:900;">حسابي في سوق المطرية</h2>
      </div>

      <div class="section">
        <div id="authBox" class="card-box">
          <div class="auth-tabs">
            <button class="auth-tab active" id="tabRegister" onclick="switchAuthTab('register')">✨ إنشاء حساب جديد</button>
            <button class="auth-tab" id="tabLogin" onclick="switchAuthTab('login')">🔑 تسجيل الدخول</button>
          </div>

          <div id="registerForm">
            <div class="form-group">
              <label>نوع الحساب (هل أنت زبون أم بائع؟)</label>
              <div class="role-options">
                <div class="role-opt active" id="roleCustomerBtn" onclick="selectAccountRole('customer')">🛒 حساب زبون</div>
                <div class="role-opt" id="roleSellerBtn" onclick="selectAccountRole('seller')">🏪 حساب بائع</div>
              </div>
            </div>
            <div class="form-group">
              <label id="regNameLabel">الاسم بالكامل</label>
              <input type="text" id="regName" placeholder="اكتب اسمك هنا" />
            </div>
            <div class="form-group">
              <label>رقم الموبايل</label>
              <input type="tel" id="regPhone" placeholder="01xxxxxxxxx" />
            </div>
            <div class="form-group">
              <label>كلمة المرور</label>
              <input type="password" id="regPass" placeholder="اختر كلمة مرور" />
            </div>
            <div class="form-group">
              <label id="regAddressLabel">عنوانك الأساسي في المطرية</label>
              <textarea id="regAddress" rows="2" placeholder="مثال: شارع الترعة، بجوار..."></textarea>
            </div>
            <button class="primary-btn" onclick="registerUser()">✅ إنشاء الحساب</button>
          </div>

          <div id="loginForm" style="display:none;">
            <div class="form-group">
              <label>رقم الموبايل</label>
              <input type="tel" id="loginPhone" placeholder="01xxxxxxxxx" />
            </div>
            <div class="form-group">
              <label>كلمة المرور</label>
              <input type="password" id="loginPass" placeholder="اكتب كلمة المرور" />
            </div>
            <button class="primary-btn" onclick="loginUser()">🔑 دخول</button>
          </div>
        </div>

        <div id="profileBox" style="display:none;">
          <div class="card-box">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
              <div>
                <div style="font-size:17px;font-weight:900;color:var(--primary);">
                  <span id="profName"></span>
                  <span class="role-badge" id="profRoleBadge"></span>
                </div>
                <div style="font-size:12px;color:var(--muted);" id="profPhone"></div>
              </div>
              <button class="btn-sm btn-outline" onclick="logoutUser()">تسجيل خروج</button>
            </div>
            <div class="form-group">
              <label>العنوان المحفوظ في المطرية</label>
              <textarea id="profAddress" rows="2"></textarea>
            </div>
            <button class="btn-sm" onclick="updateProfileAddress()">💾 حفظ تعديل العنوان</button>
            <button class="btn-sm" id="profAddStoreBtn" style="display:none;margin-right:6px;" onclick="showView('addStoreView')">+ إضافة محلك</button>
          </div>

          <div id="customerOrdersSection">
            <div class="section-title">طلباتي السابقة</div>
            <div id="myOrdersList"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- ADD STORE VIEW (SELLER) -->
    <div id="addStoreView" class="view">
      <div class="back-bar">
        <button class="back-btn" onclick="showView('homeView')">→</button>
        <h2 style="font-size:17px;font-weight:900;">إضافة محل جديد في سوق المطرية</h2>
      </div>

      <div class="section">
        <div class="card-box">
          <div class="section-title">بيانات المحل والمنتجات</div>
          <div class="form-group">
            <label>اسم المحل</label>
            <input type="text" id="newStoreName" placeholder="مثال: كشري السعادة، مكتبة الأمل..." />
          </div>
          <div class="form-group">
            <label>القسم</label>
            <select id="newStoreCat">
              <option value="food|أكل|🍲">أكل</option>
              <option value="market|سوبر ماركت|🛒">سوبر ماركت</option>
              <option value="mobiles|موبايلات|📱">موبايلات</option>
              <option value="pharmacy|صيدلية|💊">صيدلية</option>
              <option value="clothes|ملابس|👕">ملابس</option>
            </select>
          </div>
          <div class="form-group">
            <label>رقم تليفون صاحب المحل</label>
            <input type="tel" id="newStorePhone" placeholder="01xxxxxxxxx" />
          </div>
          <div class="form-group">
            <label>العنوان في المطرية ووقت التوصيل</label>
            <input type="text" id="newStoreAddr" placeholder="مثال: شارع البحر - التوصيل خلال 25 دقيقة" />
          </div>
          <div class="form-group">
            <label>المنتجات والأسعار (كل منتج في سطر بصيغة: الاسم - السعر)</label>
            <textarea id="newStoreProducts" rows="4" placeholder="مثال:
طبق كشري وسط - 35
طاجن لحمة - 75"></textarea>
          </div>
          <button class="primary-btn" onclick="submitNewStore()">📩 إرسال طلب إضافة المحل</button>

          <div id="addStoreResult" class="order-confirm-box">
            <div style="font-weight:900;color:var(--primary);margin-bottom:6px;">✅ تم استلام طلب إضافة المحل</div>
            <div style="font-size:12px;color:var(--muted);line-height:1.6;">
              تم تسجيل طلبك للمراجعة والنشر في <strong>سوق المطرية</strong>، ويظهر الآن كمسودة داخل لوحة التحكم للموافقة عليه.
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- STORE VIEW -->
    <div id="storeView" class="view">
      <div class="back-bar">
        <button class="back-btn" onclick="showView('homeView')">→</button>
        <div>
          <h2 id="storeViewName" style="font-size:17px;font-weight:900;"></h2>
          <span id="storeViewMeta" style="font-size:12px;color:var(--muted);"></span>
        </div>
      </div>
      <div class="products-list" id="productsList"></div>
    </div>

    <!-- CHECKOUT VIEW -->
    <div id="checkoutView" class="view">
      <div class="back-bar">
        <button class="back-btn" onclick="showView('homeView')">→</button>
        <h2 style="font-size:17px;font-weight:900;">سلة الطلبات وإتمام الطلب</h2>
      </div>

      <div class="section">
        <div class="card-box">
          <div class="section-title">ملخص طلبك</div>
          <div id="cartItemsList"></div>
          <div class="summary-row" style="margin-top:12px;">
            <span>مجموع المنتجات</span>
            <span id="subTotalText">0 جنيه</span>
          </div>
          <div class="summary-row">
            <span>مصاريف التوصيل (داخل المطرية)</span>
            <span>20 جنيه</span>
          </div>
          <div class="summary-row total">
            <span>الإجمالي الكلي</span>
            <span id="grandTotalText">20 جنيه</span>
          </div>
        </div>

        <div class="card-box">
          <div class="section-title">
            <span>بيانات التوصيل</span>
            <span id="checkoutAccountHint" style="font-size:11px;color:var(--primary);"></span>
          </div>
          <div class="form-group">
            <label>الاسم بالكامل</label>
            <input type="text" id="custName" placeholder="اكتب اسمك هنا" />
          </div>
          <div class="form-group">
            <label>رقم الموبايل</label>
            <input type="tel" id="custPhone" placeholder="01xxxxxxxxx" />
          </div>
          <div class="form-group">
            <label>العنوان في المطرية بالتفصيل</label>
            <textarea id="custAddress" rows="2" placeholder="مثال: شارع الترعة، بجوار مسجد... الدور الثالث"></textarea>
          </div>
          <div class="form-group">
            <label>طريقة الدفع</label>
            <div class="pay-options">
              <div class="pay-opt active" id="payCash" onclick="selectPayment('الدفع عند الاستلام')">💵 الدفع عند الاستلام</div>
              <div class="pay-opt" id="payVodafone" onclick="selectPayment('فودافون كاش')">📱 فودافون كاش</div>
            </div>
          </div>
          <button class="primary-btn" onclick="submitOrder()">✅ تأكيد الطلب داخل التطبيق</button>

          <div id="orderConfirmBox" class="order-confirm-box">
            <div style="font-weight:900;color:var(--primary);margin-bottom:6px;" id="confirmOrderTitle"></div>
            <div style="font-size:13px;line-height:1.6;" id="confirmOrderDetails"></div>
            <button class="btn-sm" style="margin-top:10px;" onclick="showView('homeView')">العودة للرئيسية</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ADMIN VIEW -->
    <div id="adminView" class="view">
      <div class="back-bar">
        <button class="back-btn" onclick="showView('homeView')">→</button>
        <h2 style="font-size:17px;font-weight:900;">لوحة تحكم سوق المطرية</h2>
      </div>

      <div class="section">
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-val" id="adminTotalOrders">0</div>
            <div class="stat-lbl">إجمالي الطلبات</div>
          </div>
          <div class="stat-card">
            <div class="stat-val" id="adminTodayCommission">0 ج</div>
            <div class="stat-lbl">عمولتك اليوم (15%)</div>
          </div>
        </div>

        <div class="card-box">
          <div class="section-title">🏪 طلبات إضافة المحلات الجديدة</div>
          <div id="pendingStoresList"></div>
        </div>

        <div class="card-box">
          <div class="section-title">🔗 ربط Google Sheet التلقائي</div>
          <div class="form-group">
            <input type="url" id="sheetUrlInput" placeholder="الصق رابط Web App URL هنا..." />
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button class="btn-sm" onclick="saveSheetUrl()">حفظ الرابط</button>
            <button class="btn-sm btn-outline" onclick="toggleScriptCode()">عرض كود Apps Script</button>
            <button class="btn-sm btn-outline" onclick="copyScriptCode()">نسخ الكود</button>
          </div>
          <pre id="appsScriptBox" class="code-box">function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(["النوع", "رقم/كود", "التاريخ", "الاسم/المحل", "الموبايل", "العنوان/القسم", "التفاصيل", "الإجمالي/ملاحظات"]);
  }
  sheet.appendRow([
    data.type || "طلب",
    data.id || "",
    data.date || "",
    data.name || "",
    data.phone || "",
    data.address || "",
    data.items || "",
    data.total || ""
  ]);
  return ContentService.createTextOutput("Success").setMimeType(ContentService.MimeType.TEXT);
}</pre>
        </div>

        <div class="section-title">الطلبات الواردة</div>
        <div id="adminOrdersList"></div>
      </div>
    </div>

    <!-- WhatsApp Customer Support Only -->
    <a class="wa-support" href="https://wa.me/201228759045?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%AE%D8%AF%D9%85%D8%A9%20%D8%B9%D9%85%D9%84%D8%A7%D8%A1%20%D8%B3%D9%88%D9%82%20%D8%A7%D9%84%D9%85%D8%B7%D8%B1%D9%8A%D8%A9" target="_blank" title="خدمة العملاء عبر واتساب">
      <span class="wa-dot">💬</span>
      <span>خدمة العملاء</span>
    </a>

    <div id="cartBar" class="cart-bar" onclick="openCheckout()">
      <div>
        <span class="cart-count" id="cartBarCount">0</span>
        <span style="font-weight:800;">عرض السلة</span>
      </div>
      <div style="font-weight:900;font-size:16px;" id="cartBarTotal">0 جنيه</div>
    </div>
  </div>

  <script>
    const DELIVERY_FEE = 20;

    const categories = [
      { id: "all", name: "الكل", emoji: "✨" },
      { id: "food", name: "أكل", emoji: "🍲" },
      { id: "market", name: "سوبر ماركت", emoji: "🛒" },
      { id: "mobiles", name: "موبايلات", emoji: "📱" },
      { id: "pharmacy", name: "صيدلية", emoji: "💊" },
      { id: "clothes", name: "ملابس", emoji: "👕" }
    ];

    const defaultStores = [
      {
        id: 1,
        name: "مطعم أبو أحمد للكشري",
        category: "food",
        categoryName: "أكل",
        rating: "4.9",
        time: "20 - 30 دقيقة",
        emoji: "🍲",
        desc: "أشهر كشري وطواجن في المطرية",
        products: [
          { id: 101, name: "طبق كشري صغير", price: 30, emoji: "🥣" },
          { id: 102, name: "طبق كشري كبير", price: 50, emoji: "🍲" },
          { id: 103, name: "طاجن مكرونة باللحمة", price: 70, emoji: "🥘" },
          { id: 104, name: "أرز بلبن فرن", price: 25, emoji: "🍮" }
        ]
      },
      {
        id: 2,
        name: "سوبر ماركت النور",
        category: "market",
        categoryName: "سوبر ماركت",
        rating: "4.8",
        time: "15 - 25 دقيقة",
        emoji: "🛒",
        desc: "كل مستلزمات البيت والجبن والألبان",
        products: [
          { id: 201, name: "كرتونة بيض أحمر (30 بيضة)", price: 165, emoji: "🥚" },
          { id: 202, name: "زجاجة زيت طعام 1 لتر", price: 65, emoji: "🍾" },
          { id: 203, name: "كيلو جبنة فيتا", price: 80, emoji: "🧀" },
          { id: 204, name: "كيس أرز مصري 1 كيلو", price: 32, emoji: "🌾" }
        ]
      },
      {
        id: 3,
        name: "صيدلية الشفاء",
        category: "pharmacy",
        categoryName: "صيدلية",
        rating: "4.9",
        time: "15 - 20 دقيقة",
        emoji: "💊",
        desc: "أدوية ومستحضرات تجميل وعناية",
        products: [
          { id: 301, name: "بنادول أدفانس (شريط)", price: 35, emoji: "💊" },
          { id: 302, name: "فيتامين سي فوار", price: 55, emoji: "🍊" },
          { id: 303, name: "غسول وجه طبي", price: 140, emoji: "🧴" },
          { id: 304, name: "علبة كمامات طبية", price: 45, emoji: "😷" }
        ]
      },
      {
        id: 4,
        name: "محل الملك للموبايلات",
        category: "mobiles",
        categoryName: "موبايلات",
        rating: "4.7",
        time: "25 - 35 دقيقة",
        emoji: "📱",
        desc: "إكسسوارات أصلية وشواحن وسماعات",
        products: [
          { id: 401, name: "شاحن سريع 33 وات أصلي", price: 280, emoji: "🔌" },
          { id: 402, name: "سماعة بلوتوث إيربودز", price: 350, emoji: "🎧" },
          { id: 403, name: "اسكرينة حماية زجاج", price: 60, emoji: "📲" },
          { id: 404, name: "كابل شحن Type-C", price: 90, emoji: "🔋" }
        ]
      },
      {
        id: 5,
        name: "ستور المطرية للملابس",
        category: "clothes",
        categoryName: "ملابس",
        rating: "4.8",
        time: "30 - 45 دقيقة",
        emoji: "👕",
        desc: "أحدث كوليكشن ملابس شبابي ورجالي",
        products: [
          { id: 501, name: "تيشيرت قطن أوفر سايز", price: 250, emoji: "👕" },
          { id: 502, name: "بنطلون جينز شبابي", price: 420, emoji: "👖" },
          { id: 503, name: "سويت شيرت شتوي", price: 390, emoji: "🧥" }
        ]
      }
    ];

    let selectedRole = "customer";
    let selectedCategory = "all";
    let currentStore = null;
    let cart = {};
    let selectedPayment = "الدفع عند الاستلام";

    function getApprovedStores() {
      const saved = JSON.parse(localStorage.getItem("souq_matariya_approved_stores") || "null");
      if (!saved) {
        localStorage.setItem("souq_matariya_approved_stores", JSON.stringify(defaultStores));
        return defaultStores;
      }
      return saved;
    }

    function getCurrentUser() {
      return JSON.parse(localStorage.getItem("souq_matariya_current_user") || "null");
    }

    function selectAccountRole(role) {
      selectedRole = role;
      document.getElementById("roleCustomerBtn").classList.toggle("active", role === "customer");
      document.getElementById("roleSellerBtn").classList.toggle("active", role === "seller");

      if (role === "seller") {
        document.getElementById("regNameLabel").textContent = "اسمك أو اسم المحل";
        document.getElementById("regAddressLabel").textContent = "عنوان المحل في المطرية";
      } else {
        document.getElementById("regNameLabel").textContent = "الاسم بالكامل";
        document.getElementById("regAddressLabel").textContent = "عنوانك الأساسي في المطرية";
      }
    }

    function applyRoleVisibility() {
      const user = getCurrentUser();
      const sellerBox = document.getElementById("sellerAddStoreBox");
      const customerSection = document.getElementById("customerStoresSection");

      if (user && user.role === "seller") {
        sellerBox.style.display = "flex";
        customerSection.style.display = "none";
      } else {
        sellerBox.style.display = "none";
        customerSection.style.display = "block";
      }
    }

    function renderUserUI() {
      const user = getCurrentUser();
      const strip = document.getElementById("userStrip");
      const headerBtn = document.getElementById("headerAccountBtn");

      if (user) {
        const roleLabel = user.role === "seller" ? "بائع" : "زبون";
        headerBtn.textContent = `👤 ${user.name.split(" ")[0]}`;
        strip.innerHTML = `
          <div>
            <div style="font-size:13px;font-weight:800;color:var(--primary);">
              أهلاً بيك يا ${user.name} <span class="role-badge">${roleLabel}</span>
            </div>
            <div style="font-size:11px;color:var(--muted);">
              ${user.role === "seller" ? "يمكنك إضافة محلك ومنتجاتك من هنا" : "تصفح المحلات واطلب بسهولة داخل التطبيق"}
            </div>
          </div>
          <button class="btn-sm btn-outline" onclick="openAccountView()">حسابي</button>
        `;
      } else {
        headerBtn.textContent = "👤 دخول";
        strip.innerHTML = `
          <div>
            <div style="font-size:13px;font-weight:800;color:var(--text);">سجّل حسابك في سوق المطرية</div>
            <div style="font-size:11px;color:var(--muted);">اختر حساب <strong>زبون</strong> للمحلات أو <strong>بائع</strong> لإضافة محلك</div>
          </div>
          <button class="btn-sm" onclick="openAccountView()">إنشاء حساب</button>
        `;
      }

      applyRoleVisibility();
      updateCartBar();
    }

    function switchAuthTab(mode) {
      const isReg = mode === "register";
      document.getElementById("tabRegister").classList.toggle("active", isReg);
      document.getElementById("tabLogin").classList.toggle("active", !isReg);
      document.getElementById("registerForm").style.display = isReg ? "block" : "none";
      document.getElementById("loginForm").style.display = isReg ? "none" : "block";
    }

    function registerUser() {
      const name = document.getElementById("regName").value.trim();
      const phone = document.getElementById("regPhone").value.trim();
      const pass = document.getElementById("regPass").value.trim();
      const address = document.getElementById("regAddress").value.trim();

      if (!name || !phone || !pass || !address) {
        return showToast("من فضلك املأ جميع بيانات الحساب");
      }

      const users = JSON.parse(localStorage.getItem("souq_matariya_users") || "[]");
      if (users.some(u => u.phone === phone)) {
        return showToast("رقم الموبايل ده مسجل قبل كده، جرب تسجيل الدخول");
      }

      const newUser = {
        id: "USR-" + Math.floor(1000 + Math.random() * 9000),
        role: selectedRole,
        name,
        phone,
        pass,
        address,
        date: new Date().toLocaleDateString("ar-EG")
      };

      users.push(newUser);
      localStorage.setItem("souq_matariya_users", JSON.stringify(users));
      localStorage.setItem("souq_matariya_current_user", JSON.stringify(newUser));

      const sheetUrl = localStorage.getItem("souq_matariya_sheet_url");
      if (sheetUrl) {
        fetch(sheetUrl, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            type: newUser.role === "seller" ? "حساب بائع جديد" : "حساب زبون جديد",
            id: newUser.id,
            date: newUser.date,
            name: newUser.name,
            phone: newUser.phone,
            address: newUser.address,
            items: `نوع الحساب: ${newUser.role === "seller" ? "بائع" : "زبون"}`,
            total: "-"
          })
        }).catch(() => {});
      }

      renderUserUI();
      showView("homeView");
      showToast(newUser.role === "seller" ? "تم إنشاء حساب بائع — يمكنك الآن إضافة محلك" : "تم إنشاء حساب زبون — تصفح المحلات الآن");
    }

    function loginUser() {
      const phone = document.getElementById("loginPhone").value.trim();
      const pass = document.getElementById("loginPass").value.trim();
      const users = JSON.parse(localStorage.getItem("souq_matariya_users") || "[]");
      const found = users.find(u => u.phone === phone && u.pass === pass);

      if (!found) {
        return showToast("رقم الموبايل أو كلمة المرور غير صحيحة");
      }

      if (!found.role) found.role = "customer";
      localStorage.setItem("souq_matariya_current_user", JSON.stringify(found));
      renderUserUI();
      showView("homeView");
      showToast(`أهلاً بيك يا ${found.name}`);
    }

    function logoutUser() {
      localStorage.removeItem("souq_matariya_current_user");
      renderUserUI();
      openAccountView();
      showToast("تم تسجيل الخروج");
    }

    function updateProfileAddress() {
      const user = getCurrentUser();
      if (!user) return;
      const newAddr = document.getElementById("profAddress").value.trim();
      if (!newAddr) return showToast("اكتب العنوان أولاً");

      user.address = newAddr;
      localStorage.setItem("souq_matariya_current_user", JSON.stringify(user));

      const users = JSON.parse(localStorage.getItem("souq_matariya_users") || "[]");
      const idx = users.findIndex(u => u.phone === user.phone);
      if (idx !== -1) {
        users[idx].address = newAddr;
        localStorage.setItem("souq_matariya_users", JSON.stringify(users));
      }
      showToast("تم تحديث العنوان بنجاح");
    }

    function openAccountView() {
      const user = getCurrentUser();
      if (user) {
        const isSeller = user.role === "seller";
        document.getElementById("authBox").style.display = "none";
        document.getElementById("profileBox").style.display = "block";
        document.getElementById("profName").textContent = user.name;
        document.getElementById("profRoleBadge").textContent = isSeller ? "بائع" : "زبون";
        document.getElementById("profAddress").value = user.address || "";
        document.getElementById("profPhone").textContent = `📱 ${user.phone}`;
        document.getElementById("profAddStoreBtn").style.display = isSeller ? "inline-block" : "none";
        document.getElementById("customerOrdersSection").style.display = isSeller ? "none" : "block";

        if (!isSeller) {
          const orders = JSON.parse(localStorage.getItem("souq_matariya_orders") || "[]");
          const myOrders = orders.filter(o => o.phone === user.phone);
          const box = document.getElementById("myOrdersList");
          if (!myOrders.length) {
            box.innerHTML = `<div class="card-box" style="text-align:center;color:var(--muted);font-size:13px;">لسه معملتش أي طلبات بحسابك</div>`;
          } else {
            box.innerHTML = myOrders.map(o => `
              <div class="order-item">
                <div class="order-head">
                  <strong>${o.id} (${o.date})</strong>
                  <span class="status-badge ${o.status === 'جديد' ? 'status-new' : 'status-done'}">${o.status}</span>
                </div>
                <div style="font-size:12px;background:var(--bg);padding:8px;border-radius:8px;white-space:pre-line;margin-bottom:6px;">${o.items}</div>
                <div style="font-size:13px;font-weight:800;color:var(--primary);">الإجمالي: ${o.total} جنيه • ${o.payment}</div>
              </div>
            `).join("");
          }
        }
      } else {
        document.getElementById("authBox").style.display = "block";
        document.getElementById("profileBox").style.display = "none";
      }
      showView("accountView");
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.style.display = "block";
      setTimeout(() => { t.style.display = "none"; }, 2500);
    }

    function showView(viewId) {
      document.querySelectorAll(".view").forEach(v => v.classList.remove("active"));
      document.getElementById(viewId).classList.add("active");
      window.scrollTo(0, 0);
      updateCartBar();
    }

    function renderCategories() {
      const container = document.getElementById("categoriesList");
      container.innerHTML = categories.map(c => `
        <div class="cat-item ${selectedCategory === c.id ? 'active' : ''}" onclick="selectCategory('${c.id}')">
          <span class="cat-emoji">${c.emoji}</span>
          <span class="cat-name">${c.name}</span>
        </div>
      `).join("");
    }

    function selectCategory(id) {
      selectedCategory = id;
      renderCategories();
      renderStores();
    }

    function renderStores() {
      const stores = getApprovedStores();
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const filtered = stores.filter(s => {
        const matchCat = selectedCategory === "all" || s.category === selectedCategory;
        const matchSearch = s.name.toLowerCase().includes(q) || (s.desc || "").toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      document.getElementById("storesCount").textContent = `${filtered.length} محل`;
      const list = document.getElementById("storesList");

      if (!filtered.length) {
        list.innerHTML = `<div style="text-align:center;padding:30px;color:var(--muted);">مفيش محلات مطابقة لبحثك</div>`;
        return;
      }

      list.innerHTML = filtered.map(s => `
        <div class="store-card" onclick="openStore(${s.id})">
          <div class="store-banner">
            <span class="store-badge">${s.categoryName}</span>
            <span>${s.emoji}</span>
            <span class="store-time">⏱️ ${s.time}</span>
          </div>
          <div class="store-info">
            <div>
              <div class="store-name">${s.name}</div>
              <div class="store-desc">${s.desc || "متجر في المطرية"}</div>
            </div>
            <div class="store-rating">⭐ ${s.rating || "4.8"}</div>
          </div>
        </div>
      `).join("");
    }

    function parseProductsLines(rawText, baseId) {
      const lines = rawText.split("\n").map(l => l.trim()).filter(Boolean);
      const parsed = [];
      lines.forEach((line, i) => {
        const parts = line.split("-");
        const pName = (parts[0] || `منتج ${i + 1}`).trim();
        const pPrice = parseFloat((parts[1] || "50").replace(/[^\d.]/g, "")) || 50;
        parsed.push({
          id: baseId + i + 1,
          name: pName,
          price: pPrice,
          emoji: "📦"
        });
      });
      if (!parsed.length) {
        parsed.push({ id: baseId + 1, name: "منتج أساسي", price: 50, emoji: "📦" });
      }
      return parsed;
    }

    function submitNewStore() {
      const name = document.getElementById("newStoreName").value.trim();
      const catRaw = document.getElementById("newStoreCat").value;
      const [category, categoryName, emoji] = catRaw.split("|");
      const phone = document.getElementById("newStorePhone").value.trim();
      const addr = document.getElementById("newStoreAddr").value.trim();
      const rawProducts = document.getElementById("newStoreProducts").value.trim();

      if (!name || !phone || !addr) {
        return showToast("من فضلك اكتب اسم المحل ورقم التليفون والعنوان");
      }

      const storeReq = {
        id: Date.now(),
        name,
        category,
        categoryName,
        emoji: emoji || "🏪",
        phone,
        desc: addr,
        time: "20 - 35 دقيقة",
        rating: "جديد",
        rawProducts,
        date: new Date().toLocaleDateString("ar-EG")
      };

      const pending = JSON.parse(localStorage.getItem("souq_matariya_pending_stores") || "[]");
      pending.unshift(storeReq);
      localStorage.setItem("souq_matariya_pending_stores", JSON.stringify(pending));

      const sheetUrl = localStorage.getItem("souq_matariya_sheet_url");
      if (sheetUrl) {
        fetch(sheetUrl, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            type: "طلب إضافة محل",
            id: "STR-" + storeReq.id,
            date: storeReq.date,
            name: storeReq.name,
            phone: storeReq.phone,
            address: `${storeReq.categoryName} - ${storeReq.desc}`,
            items: rawProducts || "لم يحدد منتجات",
            total: "بانتظار المراجعة"
          })
        }).catch(() => {});
      }

      document.getElementById("addStoreResult").classList.add("show");
      document.getElementById("newStoreName").value = "";
      document.getElementById("newStorePhone").value = "";
      document.getElementById("newStoreAddr").value = "";
      document.getElementById("newStoreProducts").value = "";
      showToast("تم إرسال طلب إضافة المحل بنجاح");
    }

    function approvePendingStore(index) {
      const pending = JSON.parse(localStorage.getItem("souq_matariya_pending_stores") || "[]");
      const target = pending[index];
      if (!target) return;

      const approved = getApprovedStores();
      const newStore = {
        id: target.id,
        name: target.name,
        category: target.category,
        categoryName: target.categoryName,
        rating: "4.8",
        time: target.time || "20 - 35 دقيقة",
        emoji: target.emoji || "🏪",
        desc: target.desc,
        products: parseProductsLines(target.rawProducts || "", target.id)
      };

      approved.unshift(newStore);
      localStorage.setItem("souq_matariya_approved_stores", JSON.stringify(approved));

      pending.splice(index, 1);
      localStorage.setItem("souq_matariya_pending_stores", JSON.stringify(pending));

      renderStores();
      renderPendingStores();
      showToast(`تم نشر محل "${target.name}" في سوق المطرية`);
    }

    function rejectPendingStore(index) {
      const pending = JSON.parse(localStorage.getItem("souq_matariya_pending_stores") || "[]");
      pending.splice(index, 1);
      localStorage.setItem("souq_matariya_pending_stores", JSON.stringify(pending));
      renderPendingStores();
      showToast("تم حذف طلب المحل");
    }

    function renderPendingStores() {
      const pending = JSON.parse(localStorage.getItem("souq_matariya_pending_stores") || "[]");
      const box = document.getElementById("pendingStoresList");
      if (!pending.length) {
        box.innerHTML = `<div style="font-size:12px;color:var(--muted);">لا توجد طلبات محلات معلقة حالياً</div>`;
        return;
      }

      box.innerHTML = pending.map((s, idx) => `
        <div class="order-item" style="margin-bottom:10px;">
          <div class="order-head">
            <strong>${s.emoji} ${s.name}</strong>
            <span class="status-badge status-new">${s.categoryName}</span>
          </div>
                 <div style="font-size:12px;color:var(--muted);margin-bottom:6px;">
            📱 ${s.phone} • 📍 ${s.desc}
          </div>
          <div style="font-size:12px;background:var(--bg);padding:8px;border-radius:8px;white-space:pre-line;margin-bottom:8px;">${s.rawProducts || "منتجات افتراضية"}</div>
          <div style="display:flex;gap:8px;">
            <button class="btn-sm" onclick="approvePendingStore(${idx})">✅ موافقة ونشر</button>
            <button class="btn-sm btn-outline" onclick="rejectPendingStore(${idx})">🗑️ رفض</button>
          </div>
        </div>
      `).join("");
    }

    function openStore(storeId) {
      const stores = getApprovedStores();
      const s = stores.find(st => st.id === storeId);
      if (!s) return;
      currentStore = s;
      document.getElementById("storeViewName").textContent = `${s.emoji} ${s.name}`;
      document.getElementById("storeViewMeta").textContent = `${s.categoryName} • توصيل خلال ${s.time}`;
      renderProducts();
      showView("storeView");
    }

    function renderProducts() {
      if (!currentStore) return;
      const list = document.getElementById("productsList");
      list.innerHTML = currentStore.products.map(p => {
        const qty = cart[p.id]?.qty || 0;
        return `
          <div class="product-card">
            <div class="product-img">${p.emoji}</div>
            <div class="product-details">
              <div class="product-title">${p.name}</div>
              <div class="product-price">${p.price} جنيه</div>
            </div>
            <div class="qty-controls">
              <button class="qty-btn minus" onclick="changeQty(${p.id}, -1)">-</button>
              <span class="qty-val">${qty}</span>
              <button class="qty-btn" onclick="changeQty(${p.id}, 1)">+</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function changeQty(prodId, delta) {
      if (!currentStore) return;
      const prod = currentStore.products.find(p => p.id === prodId);
      if (!prod) return;

      if (!cart[prodId]) {
        if (delta <= 0) return;
        cart[prodId] = { ...prod, qty: 0, storeName: currentStore.name };
      }

      cart[prodId].qty += delta;
      if (cart[prodId].qty <= 0) {
        delete cart[prodId];
      }

      renderProducts();
      updateCartBar();
    }

    function getCartSummary() {
      const items = Object.values(cart);
      const count = items.reduce((sum, i) => sum + i.qty, 0);
      const subtotal = items.reduce((sum, i) => sum + i.price * i.qty, 0);
      const total = count > 0 ? subtotal + DELIVERY_FEE : 0;
      return { items, count, subtotal, total };
    }

    function updateCartBar() {
      const user = getCurrentUser();
      const bar = document.getElementById("cartBar");
      if (user && user.role === "seller") {
        bar.classList.remove("show");
        return;
      }
      const { count, total } = getCartSummary();
      if (count > 0) {
        document.getElementById("cartBarCount").textContent = `${count} منتج`;
        document.getElementById("cartBarTotal").textContent = `${total} جنيه`;
        bar.classList.add("show");
      } else {
        bar.classList.remove("show");
      }
    }

    function openCheckout() {
      const { items, subtotal, total } = getCartSummary();
      if (!items.length) return showToast("السلة فارغة");

      document.getElementById("cartItemsList").innerHTML = items.map(i => `
        <div class="summary-row">
          <span>${i.emoji} ${i.name} × ${i.qty}</span>
          <strong>${i.price * i.qty} جنيه</strong>
        </div>
      `).join("");

      document.getElementById("subTotalText").textContent = `${subtotal} جنيه`;
      document.getElementById("grandTotalText").textContent = `${total} جنيه`;
      document.getElementById("orderConfirmBox").classList.remove("show");

      const user = getCurrentUser();
      if (user && user.role !== "seller") {
        if (!document.getElementById("custName").value) document.getElementById("custName").value = user.name || "";
        if (!document.getElementById("custPhone").value) document.getElementById("custPhone").value = user.phone || "";
        if (!document.getElementById("custAddress").value) document.getElementById("custAddress").value = user.address || "";
        document.getElementById("checkoutAccountHint").textContent = `مسجل: ${user.name}`;
      } else {
        document.getElementById("checkoutAccountHint").textContent = "";
      }

      showView("checkoutView");
    }

    function selectPayment(method) {
      selectedPayment = method;
      document.getElementById("payCash").classList.toggle("active", method === "الدفع عند الاستلام");
      document.getElementById("payVodafone").classList.toggle("active", method === "فودافون كاش");
    }

    function submitOrder() {
      const { items, subtotal, total } = getCartSummary();
      if (!items.length) return showToast("السلة فارغة");

      const name = document.getElementById("custName").value.trim();
      const phone = document.getElementById("custPhone").value.trim();
      const address = document.getElementById("custAddress").value.trim();

      if (!name || !phone || !address) {
        return showToast("من فضلك اكتب الاسم والموبايل والعنوان في المطرية");
      }

      const itemsText = items.map(i => `• ${i.name} (${i.qty}) - ${i.price * i.qty}ج`).join("\n");
      const orderId = "MT-" + Math.floor(1000 + Math.random() * 9000);
      const commission = Math.round(subtotal * 0.15);

      const orderData = {
        type: "طلب جديد",
        id: orderId,
        date: new Date().toLocaleDateString("ar-EG"),
        name,
        phone,
        address,
        items: itemsText,
        subtotal,
        total,
        commission,
        payment: selectedPayment,
        status: "جديد"
      };

      const orders = JSON.parse(localStorage.getItem("souq_matariya_orders") || "[]");
      orders.unshift(orderData);
      localStorage.setItem("souq_matariya_orders", JSON.stringify(orders));

      const sheetUrl = localStorage.getItem("souq_matariya_sheet_url");
      if (sheetUrl) {
        fetch(sheetUrl, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(orderData)
        }).catch(() => {});
      }

      cart = {};
      updateCartBar();

      document.getElementById("confirmOrderTitle").textContent = `🎉 تم تسجيل طلبك بنجاح! رقم الطلب: ${orderId}`;
      document.getElementById("confirmOrderDetails").innerHTML = `
        <strong>الاسم:</strong> ${name}<br>
        <strong>العنوان:</strong> ${address}<br>
        <strong>طريقة الدفع:</strong> ${selectedPayment}<br>
        <strong>الإجمالي المطلوب:</strong> ${total} جنيه<br>
        <span style="color:var(--muted);font-size:12px;">تم إرسال طلبك مباشرة إلى إدارة سوق المطرية وسيتم التواصل معك للتوصيل.</span>
      `;
      document.getElementById("orderConfirmBox").classList.add("show");
      showToast("تم تأكيد طلبك داخل التطبيق");
    }

    function openAdminAuth() {
      const pass = prompt("أدخل كلمة مرور لوحة التحكم:");
      if (pass === "1234" || pass === "matariya") {
        loadAdminDashboard();
        showView("adminView");
      } else if (pass !== null) {
        showToast("كلمة المرور غير صحيحة");
      }
    }

    function loadAdminDashboard() {
      const orders = JSON.parse(localStorage.getItem("souq_matariya_orders") || "[]");
      const totalCommission = orders.reduce((sum, o) => sum + (o.commission || Math.round((o.subtotal || 0) * 0.15)), 0);

      document.getElementById("adminTotalOrders").textContent = orders.length;
      document.getElementById("adminTodayCommission").textContent = `${totalCommission} ج`;
      document.getElementById("sheetUrlInput").value = localStorage.getItem("souq_matariya_sheet_url") || "";

      renderPendingStores();

      const list = document.getElementById("adminOrdersList");
      if (!orders.length) {
        list.innerHTML = `<div style="text-align:center;padding:24px;color:var(--muted);">لا توجد طلبات حتى الآن</div>`;
        return;
      }

      list.innerHTML = orders.map((o, idx) => `
        <div class="order-item">
          <div class="order-head">
            <strong>${o.id} • ${o.name}</strong>
            <span class="status-badge ${o.status === 'جديد' ? 'status-new' : 'status-done'}">${o.status}</span>
          </div>
          <div style="font-size:12px;color:var(--muted);margin-bottom:6px;">
            📱 ${o.phone} • 📍 ${o.address}
          </div>
          <div style="font-size:12px;background:var(--bg);padding:8px;border-radius:8px;white-space:pre-line;margin-bottom:8px;">${o.items}</div>
          <div style="display:flex;justify-content:space-between;align-items:center;">
            <div style="font-size:13px;font-weight:800;color:var(--primary);">
              الإجمالي: ${o.total} ج (عمولتك: ${o.commission || 0} ج)
            </div>
            <button class="btn-sm" onclick="toggleOrderStatus(${idx})">
              ${o.status === 'جديد' ? 'تم التسليم' : 'إعادة فتح'}
            </button>
          </div>
        </div>
      `).join("");
    }

    function toggleOrderStatus(index) {
      const orders = JSON.parse(localStorage.getItem("souq_matariya_orders") || "[]");
      if (!orders[index]) return;
      orders[index].status = orders[index].status === "جديد" ? "تم التسليم" : "جديد";
      localStorage.setItem("souq_matariya_orders", JSON.stringify(orders));
      loadAdminDashboard();
    }

    function saveSheetUrl() {
      const url = document.getElementById("sheetUrlInput").value.trim();
      localStorage.setItem("souq_matariya_sheet_url", url);
      showToast("تم حفظ رابط Google Sheet");
    }

    function toggleScriptCode() {
      const box = document.getElementById("appsScriptBox");
      box.style.display = box.style.display === "block" ? "none" : "block";
    }

    function copyScriptCode() {
      const code = document.getElementById("appsScriptBox").textContent;
      navigator.clipboard?.writeText(code).then(() => {
        showToast("تم نسخ كود Apps Script");
      }).catch(() => {
        showToast("افتح عرض الكود وانسخه يدوياً");
      });
    }

    let deferredPrompt = null;
    window.addEventListener("beforeinstallprompt", (e) => {
      e.preventDefault();
      deferredPrompt = e;
      document.getElementById("installAppBtn").style.display = "flex";
    });

    function installPWA() {
      if (!deferredPrompt) return;
      deferredPrompt.prompt();
      deferredPrompt.userChoice.finally(() => {
        deferredPrompt = null;
        document.getElementById("installAppBtn").style.display = "none";
      });
    }

  if ("serviceWorker" in navigator) {
    window.addEventListener("load", () => {
      navigator.serviceWorker.register("./sw.js").catch(() => {});
    });
  }
    renderUserUI();
    renderCategories();
    renderStores();
  </script>
</body>
</html>
