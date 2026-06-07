<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بنك اركون🔱</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/toastify-js/src/toastify.min.css">
    <style>
        :root { --neon-blue: #00f2ff; --glass: rgba(0, 0, 0, 0.85); --accent: #00f2ff; }
        body, html { margin: 0; padding: 0; min-height: 100%; width: 100%; font-family: 'Segoe UI', sans-serif; overflow-x: hidden; transition: 0.5s; background: #262626; color: white; }
        .bg-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: url('https://images.alphacoders.com/132/1322502.jpeg') no-repeat center center fixed; background-size: cover; z-index: -2; filter: brightness(0.4); }
        #loader { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: black; display: flex; justify-content: center; align-items: center; z-index: 9999; color: var(--neon-blue); font-size: 24px; }
        .container-wrapper { width: 95%; max-width: 500px; margin: auto; padding: 20px 10px; box-sizing: border-box; }
        .login-container { display: flex; flex-direction: column; justify-content: center; align-items: center; min-height: 90vh; }
        .neon-box { background: var(--glass); padding: 25px; border-radius: 20px; border: 2px solid var(--accent); box-shadow: 0 0 20px var(--accent), inset 0 0 10px var(--accent); text-align: center; color: white; margin-bottom: 20px; width: 100%; box-sizing: border-box; }
        .input-group { position: relative; width: 100%; max-width: 280px; margin: 15px auto; }
        .neon-input { display: block; width: 100%; padding: 12px; background: rgba(255,255,255,0.1); border: 1px solid var(--accent); border-radius: 8px; color: white; text-align: center; outline: none; box-sizing: border-box; font-size: 16px; }
        .toggle-pass { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); color: var(--accent); cursor: pointer; }
        .neon-btn { padding: 12px 30px; background: transparent; color: var(--accent); border: 2px solid var(--accent); border-radius: 10px; cursor: pointer; font-weight: bold; box-shadow: 0 0 15px var(--accent); transition: 0.3s; margin: 5px; }
        .neon-btn:hover { background: var(--accent); color: black; box-shadow: 0 0 35px var(--accent); }
        .top-controls { position: fixed; top: 15px; left: 15px; z-index: 1000; display: flex; gap: 10px; }
        .theme-btn { padding: 8px 12px; border-radius: 15px; border: none; cursor: pointer; font-weight: bold; font-size: 12px; }
        #main-app { display: none; padding-bottom: 100px; }
        .section { display: none; animation: fadeIn 0.5s; }
        .active { display: block; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .mada-card { width: 100%; max-width: 350px; height: 190px; background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d); border-radius: 15px; margin: 10px auto 25px; padding: 20px; color: white; position: relative; box-shadow: 0 10px 30px rgba(0,0,0,0.7); border: 1px solid rgba(255,255,255,0.2); box-sizing: border-box; }
        .history-list, .top-list { text-align: right; margin-top: 15px; max-height: 250px; overflow-y: auto; font-size: 14px; }
        .history-item, .top-item { padding: 10px; border-bottom: 1px solid rgba(255,255,255,0.1); display: flex; justify-content: space-between; align-items: center; }
        .val-plus { color: #00ff88; }
        .val-minus { color: #ff4d4d; }
        .bottom-nav { position: fixed; bottom: 0; width: 100%; background: #000; display: flex; justify-content: space-around; padding: 10px 0; border-top: 2px solid var(--accent); z-index: 2000; }
        .nav-item { color: white; background: none; border: none; cursor: pointer; text-align: center; font-size: 12px; flex: 1; }
        .shop-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 15px; }
        .shop-item { background: rgba(255,255,255,0.05); border: 1px solid var(--accent); border-radius: 10px; padding: 15px; text-align: center; }
        table { width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 12px; }
        th, td { padding: 8px; border-bottom: 1px solid #333; text-align: center; color: white; }
        .status-badge { padding: 4px 8px; border-radius: 10px; font-size: 10px; font-weight: bold; }
        .pending { background: orange; color: black; }
        .approved { background: #00ff88; color: black; }
        .rejected { background: #ff4d4d; color: white; }
        #banner { background: white !important; border: 3px solid #d4af37 !important; color: #b8860b !important; font-weight: 900 !important; font-size: 1.1em; text-align: center; padding: 15px; border-radius: 15px; margin-bottom: 20px; }
    </style>
</head>
<body>
    <div id="loader">تحميل بنك اركون 🔱...</div>
    <div class="bg-overlay"></div>

    <div class="top-controls">
        <button class="theme-btn" style="background: #00f2ff; color: #000;" onclick="setTheme('boy')">ازرق ☠️</button>
        <button class="theme-btn" style="background: #ff69b4; color: #fff;" onclick="setTheme('girl')">زهري 💕</button>
        <button class="theme-btn" style="background: #333; color: #fff;" onclick="toggleMusic()"><i class="fas fa-music"></i></button>
    </div>

    <div id="musicPlayerWrap" style="display:none;">
        <iframe id="ytPlayer" width="1" height="1" src="https://www.youtube.com/embed/sP7tY2PqRQc?enablejsapi=1" frameborder="0" allow="autoplay"></iframe>
    </div>

    <div id="login-screen" class="container-wrapper login-container">
        <div id="banner" class="neon-box">
            ⚜️ <span id="bannerText">مرحباً بكم في بنك اركون 🔱</span> ⚜️
        </div>
        <div class="neon-box">
            <div style="font-size: 50px;">🔱</div>
            <h2>بنك اركون🔱</h2>
            <input type="text" id="userIn" class="neon-input" style="margin: 15px auto;" placeholder="اسم المستخدم">
            <div class="input-group">
                <input type="password" id="passIn" class="neon-input" placeholder="كلمة المرور">
                <i class="fas fa-eye toggle-pass" onclick="togglePassVis('passIn')"></i>
            </div>
            <button class="neon-btn" onclick="login()">دخول آمن</button>
        </div>
        <div style="text-align: center; font-size: 13px; color: #ccc;">
            <p>لفتح حساب تواصل مع الإدارة</p>
            <a href="https://wa.me/966574360046" target="_blank" class="neon-btn" style="border-color:#00ff88; color:#00ff88;">
                <i class="fab fa-whatsapp"></i> المطور Rio
            </a>
            <p style="margin-top:20px; font-style: italic;">إدارة اركون المالية - حقوق محفوظة لـ Rio 2026©</p>
        </div>
    </div>

    <div id="main-app" class="container-wrapper">
        <div id="tab-home" class="section active">
            <div class="mada-card">
                <div style="display:flex; justify-content:space-between"><span>mada</span><i class="fas fa-wifi"></i></div>
                <div style="margin-top:30px; font-size:18px; letter-spacing:2px">**** **** **** <span id="cardLast">88</span></div>
                <div style="margin-top:20px;">
                    <small id="userNickShow">الاسم</small><br>
                    <span style="font-size:26px" id="userBalance">0</span> <small>بوينت🪙</small>
                </div>
            </div>

            <div class="neon-box">
                <h4 style="margin:0 0 10px 0;"><i class="fas fa-trophy"></i> أغنى 10 في البنك</h4>
                <div id="topUsersList" class="top-list"></div>
            </div>

            <div class="neon-box">
                <h4 style="margin:0 0 10px 0;"><i class="fas fa-history"></i> سجل المعاملات</h4>
                <div id="historyList" class="history-list"></div>
            </div>

            <div class="neon-box">
                <h4 style="margin:0 0 10px 0;"><i class="fas fa-user-cog"></i> إعدادات الحساب</h4>
                <input type="text" id="editNick" class="neon-input" style="margin: 10px auto;" placeholder="تغيير اللقب">
                <input type="password" id="editPass" class="neon-input" style="margin: 10px auto;" placeholder="تغيير كلمة المرور">
                <button class="neon-btn" onclick="updateProfile()">حفظ التعديلات</button>
                <button class="neon-btn" style="border-color:#ff4d4d; color:#ff4d4d;" onclick="logout()">تسجيل خروج</button>
            </div>
        </div>

        <div id="tab-bank" class="section">
            <div class="neon-box">
                <h3>🏦 تحويل سريع</h3>
                <input type="text" id="bankSearch" class="neon-input" style="margin: 10px auto;" placeholder="🔍 ابحث عن العضو..." oninput="filterBankList()">
                <select id="targetUser" class="neon-input" style="background:#111; color:white; margin: 10px auto;"></select>
                <input type="number" id="bankAmount" class="neon-input" style="margin: 10px auto;" placeholder="المبلغ">
                <input type="text" id="bankMsg" class="neon-input" style="margin: 10px auto;" placeholder="رسالة (اختياري)">
                <button class="neon-btn" onclick="sendMoney()">إرسال الآن</button>
            </div>
        </div>

        <div id="tab-shop" class="section">
            <div class="neon-box">
                <h3>🛒 المتجر</h3>
                <div id="shopList" class="shop-grid"></div>
            </div>
            <div class="neon-box">
                <h3>📦 طلباتي</h3>
                <div id="myOrders" style="overflow-x:auto;">
                    <table id="myOrdersTable"></table>
                </div>
            </div>
        </div>

        <div id="tab-admin" class="section">
            <div class="neon-box">
                <h3>⚙️ لوحة التحكم</h3>
                <button class="neon-btn" onclick="toggleDiv('addUserDiv')">إدارة الأعضاء</button>
                <button class="neon-btn" onclick="toggleDiv('manageShopDiv')">إدارة المتجر</button>
                <button class="neon-btn" onclick="toggleDiv('manageOrdersDiv')">الطلبات</button>
                <button class="neon-btn" onclick="toggleDiv('globalSettingsDiv')">إعدادات عامة</button>

                <div id="addUserDiv" style="display:none; margin-top:15px; border-top:1px solid #555; padding-top:10px;">
                    <h4>إضافة عضو جديد</h4>
                    <input type="text" id="nNick" class="neon-input" style="margin:5px auto;" placeholder="اللقب">
                    <input type="text" id="nUser" class="neon-input" style="margin:5px auto;" placeholder="اليوزر">
                    <input type="password" id="nPass" class="neon-input" style="margin:5px auto;" placeholder="الباسورد">
                    <input type="number" id="nBal" class="neon-input" style="margin:5px auto;" placeholder="الرصيد الافتتاحي">
                    <button class="neon-btn" onclick="addNewUser('member')">إضافة عضو</button>
                    <button class="neon-btn" style="border-color:gold;" onclick="addNewUser('admin')">إضافة أدمن</button>
                    <hr>
                    <input type="text" id="adminSearchUser" class="neon-input" placeholder="ابحث لتعديل الرصيد/حذف" oninput="renderAdminUsers()">
                    <div style="overflow-x:auto;"><table id="adminUsersTable"></table></div>
                </div>

                <div id="manageShopDiv" style="display:none; margin-top:15px; border-top:1px solid #555; padding-top:10px;">
                    <h4>إضافة منتج</h4>
                    <input type="text" id="itemName" class="neon-input" style="margin:5px auto;" placeholder="اسم المنتج">
                    <input type="number" id="itemPrice" class="neon-input" style="margin:5px auto;" placeholder="السعر">
                    <button class="neon-btn" onclick="addShopItem()">إضافة</button>
                    <div id="adminShopListItems" class="shop-grid"></div>
                </div>

                <div id="manageOrdersDiv" style="display:none; margin-top:15px; border-top:1px solid #555; padding-top:10px;">
                    <h4>طلبات الشراء المعلقة</h4>
                    <div style="overflow-x:auto;"><table id="adminOrdersTable"></table></div>
                </div>

                <div id="globalSettingsDiv" style="display:none; margin-top:15px; border-top:1px solid #555; padding-top:10px;">
                    <h4>تحديث الإعلان</h4>
                    <input type="text" id="newBannerText" class="neon-input" placeholder="نص الإعلان">
                    <button class="neon-btn" onclick="updateBanner()">حفظ</button>
                    <hr>
                    <button class="neon-btn" style="border-color:red; color:red;" onclick="toggleFreeze(true)">تجميد البنك ❄️</button>
                    <button class="neon-btn" style="border-color:green; color:green;" onclick="toggleFreeze(false)">إلغاء التجميد 🔥</button>
                    <hr>
                    <button class="neon-btn" style="border-color:#ff0000; background:#ff0000; color:white;" onclick="deleteAllMembers()">⚠️ حذف جميع الأعضاء (عدا المطور)</button>
                </div>
            </div>
        </div>
    </div>

    <nav class="bottom-nav" id="navBar" style="display:none">
        <button class="nav-item" onclick="showTab('tab-home')"><i class="fas fa-home"></i><br>الرئيسية</button>
        <button class="nav-item" onclick="showTab('tab-bank')"><i class="fas fa-university"></i><br>البنك</button>
        <button class="nav-item" onclick="showTab('tab-shop')"><i class="fas fa-shopping-cart"></i><br>المتجر</button>
        <button class="nav-item" id="adminTabBtn" onclick="showTab('tab-admin')" style="display:none"><i class="fas fa-user-shield"></i><br>الإدارة</button>
    </nav>

    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/toastify-js"></script>
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/9.17.1/firebase-app.js";
        import { getFirestore, collection, addDoc, updateDoc, doc, onSnapshot, deleteDoc, query, orderBy, limit, getDoc, setDoc, where, serverTimestamp } from "https://www.gstatic.com/firebasejs/9.17.1/firebase-firestore.js";

        const firebaseConfig = {
            apiKey: "AIzaSyAXja7crg6YouJDj_bZ4m--o1HKNIOnnkk",
            authDomain: "bank-7f833.firebaseapp.com",
            projectId: "bank-7f833",
            storageBucket: "bank-7f833.firebasestorage.app",
            messagingSenderId: "367628564974",
            appId: "1:367628564974:web:79d196d8d25c4b887336ff"
        };
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        let users = [];
        let shopItems = [];
        let currentUser = null;
        let isMusicPlaying = false;

        const devAccount = {
            user: "Rio",
            pass: "mnbv12345600",
            nickname: "المطور Rio",
            balance: 999999999,
            role: "admin",
            id: "DEV_OVERRIDE"
        };

        async function checkStatus() {
            const snap = await getDoc(doc(db, "settings", "system"));
            if (snap.exists() && snap.data().isFrozen) {
                document.body.innerHTML = `<div style="height:100vh; display:flex; flex-direction:column; justify-content:center; align-items:center; background:black; color:white; text-align:center;">
                    <h1 style="color:red; font-size:3rem;">⚠️ البنك مغلق</h1>
                    <p>تم إيقاف الخدمات مؤقتاً من قبل الإدارة.</p>
                </div>`;
            }
        }
        checkStatus();

        onSnapshot(doc(db, "settings", "announcement"), (doc) => {
            if (doc.exists()) document.getElementById('bannerText').innerText = doc.data().text;
        });

        onSnapshot(collection(db, "users"), (snapshot) => {
            users = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
            if (!users.find(u => u.user === devAccount.user)) users.push(devAccount);
            
            if (currentUser) {
                const updated = users.find(u => u.user === currentUser.user);
                if (updated) currentUser = updated;
                updateUI();
            }
            renderAdminUsers();
            renderTopUsers();
            updateBankList();
            document.getElementById('loader').style.display = 'none';
        });

        onSnapshot(collection(db, "shop"), (snapshot) => {
            shopItems = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
            renderShop();
            renderAdminShop();
        });

        onSnapshot(query(collection(db, "orders"), orderBy("time", "desc")), (snapshot) => {
            const orders = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
            renderAdminOrders(orders);
            renderMyOrders(orders);
        });

        window.login = () => {
            const u = document.getElementById('userIn').value.trim();
            const p = document.getElementById('passIn').value.trim();
            currentUser = users.find(x => x.user === u && x.pass === p);
            if (currentUser) {
                document.getElementById('login-screen').style.display = 'none';
                document.getElementById('main-app').style.display = 'block';
                document.getElementById('navBar').style.display = 'flex';
                if (currentUser.role === 'admin') document.getElementById('adminTabBtn').style.display = 'block';
                updateUI();
                loadHistory();
                showToast(`مرحباً يا ${currentUser.nickname} 🔱`);
            } else {
                showToast("خطأ في اليوزر أو الباسورد! ❌", "#ff4d4d");
            }
        };

        window.logout = () => location.reload();

        function updateUI() {
            if (!currentUser) return;
            document.getElementById('userNickShow').innerText = currentUser.nickname;
            document.getElementById('userBalance').innerText = currentUser.balance.toLocaleString();
            document.getElementById('cardLast').innerText = currentUser.user.slice(-2);
        }

        window.showTab = (tabId) => {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
        };

        window.togglePassVis = (id) => {
            const el = document.getElementById(id);
            el.type = el.type === 'password' ? 'text' : 'password';
        };

        window.showToast = (msg, color = "#00f2ff") => {
            Toastify({ text: msg, duration: 3000, gravity: "top", position: "center", style: { background: color, color: "black" } }).showToast();
        };

        window.setTheme = (type) => {
            const root = document.documentElement;
            if (type === 'girl') {
                root.style.setProperty('--accent', '#ff69b4');
                document.body.style.background = "#2b101d";
            } else {
                root.style.setProperty('--accent', '#00f2ff');
                document.body.style.background = "#121212";
            }
        };

        window.toggleMusic = () => {
            const player = document.getElementById('ytPlayer');
            isMusicPlaying = !isMusicPlaying;
            player.src = isMusicPlaying ? "https://www.youtube.com/embed/sP7tY2PqRQc?enablejsapi=1&autoplay=1" : "https://www.youtube.com/embed/sP7tY2PqRQc?enablejsapi=1";
            showToast(isMusicPlaying ? "تم تشغيل الموسيقى 🎵" : "تم إيقاف الموسيقى 🔇");
        };

        window.sendMoney = async () => {
            const targetId = document.getElementById('targetUser').value;
            const amount = parseInt(document.getElementById('bankAmount').value);
            const msg = document.getElementById('bankMsg').value || "تحويل بنكي";
       
