<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>لوحة تحكم وتحديثات تطبيق نبض - Nabd Admin</title>
  <style>
    :root {
      --primary: #075e54;
      --secondary: #128c7e;
      --accent: #25d366;
      --bg: #0b141a;
      --card: #111b21;
      --input-bg: #202c33;
      --border: #2a3942;
      --text: #e9edef;
      --muted: #8696a0;
      --danger: #ef4444;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 18px;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    .container {
      width: 100%;
      max-width: 760px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .header {
      background: linear-gradient(135deg, var(--primary), #0b3b35);
      padding: 20px;
      border-radius: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 8px 24px rgba(0,0,0,0.3);
    }

    .header h1 { font-size: 21px; display: flex; align-items: center; gap: 8px; }
    .header p { font-size: 13px; color: #d1fae5; margin-top: 4px; }

    .badge {
      background: var(--accent);
      color: #052e16;
      padding: 4px 12px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: bold;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .card-title {
      font-size: 16px;
      font-weight: bold;
      color: var(--accent);
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    @media (max-width: 600px) { .grid-2 { grid-template-columns: 1fr; } }

    .field { display: flex; flex-direction: column; gap: 6px; }
    .field label { font-size: 13px; color: var(--muted); }
    .field input, .field textarea {
      background: var(--input-bg);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 14px;
      outline: none;
    }
    .field input:focus, .field textarea:focus { border-color: var(--accent); }

    .btn {
      background: var(--secondary);
      color: #fff;
      border: none;
      padding: 12px 18px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
      transition: 0.2s;
      display: inline-flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
    }
    .btn:hover { opacity: 0.92; }
    .btn-accent { background: var(--accent); color: #052e16; }
    .btn-outline { background: transparent; border: 1px solid var(--secondary); color: var(--accent); }

    .log-box {
      background: #080f14;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      font-size: 13px;
      line-height: 1.7;
      min-height: 80px;
      max-height: 200px;
      overflow-y: auto;
      color: #a7f3d0;
    }

    .hint { font-size: 12px; color: var(--muted); line-height: 1.5; }
  </style>
</head>
<body>

<div class="container">
  <div class="header">
    <div>
      <h1>⚡ لوحة تحكم وتحديثات نبض</h1>
      <p>ارفع التحديثات من هنا لتصل تلقائياً لجميع هواتف المستخدمين عبر Netlify</p>
    </div>
    <span class="badge">للمالك فقط</span>
  </div>

  <div class="card">
    <div class="card-title">1. إعدادات الربط (تُحفظ مرة واحدة في جهازك)</div>
    <div class="grid-2">
      <div class="field">
        <label>اسم المستخدم في GitHub (Username):</label>
        <input type="text" id="ghUser" placeholder="مثال: omar-nabd" style="direction:ltr;" />
      </div>
      <div class="field">
        <label>اسم المستودع (Repository Name):</label>
        <input type="text" id="ghRepo" placeholder="مثال: nabd-app" style="direction:ltr;" />
      </div>
    </div>
    <div class="field">
      <label>مفتاح الوصول الشخصي (GitHub Personal Access Token):</label>
      <input type="password" id="ghToken" placeholder="ghp_xxxxxxxxxxxxxxxxxxxx" style="direction:ltr;" />
      <span class="hint">يُحفظ المفتاح محلياً في متصفحك فقط ولا يُرسل لأي جهة أخرى غير GitHub الرسمي.</span>
    </div>
    <button class="btn btn-outline" onclick="saveSettings()">💾 حفظ الإعدادات</button>
  </div>

  <div class="card">
    <div class="card-title">2. نشر تحديث جديد للمستخدمين</div>
    <div class="grid-2">
      <div class="field">
        <label>رقم الإصدار الجديد (مثال: v6 أو v7):</label>
        <input type="text" id="newVersion" value="v6" style="direction:ltr;" />
      </div>
      <div class="field">
        <label>ملاحظة التحديث (تظهر في سجل التحديثات):</label>
        <input type="text" id="commitMsg" value="تحديث جديد لتطبيق نبض" />
      </div>
    </div>

    <div class="field">
      <label>اختر ملف index.html الجديد من جهازك:</label>
      <input type="file" id="htmlFileInput" accept=".html" />
    </div>

    <button class="btn btn-accent" onclick="publishUpdateNow()">🚀 نشر التحديث وإرساله للمستخدمين الآن</button>
  </div>

  <div class="card">
    <div class="card-title">3. حالة النشر المباشر</div>
    <div class="log-box" id="logBox">جاهز لنشر التحديثات...</div>
  </div>
</div>

<script>
  document.getElementById('ghUser').value = localStorage.getItem('nabd_gh_user') || '';
  document.getElementById('ghRepo').value = localStorage.getItem('nabd_gh_repo') || '';
  document.getElementById('ghToken').value = localStorage.getItem('nabd_gh_token') || '';

  function log(msg) {
    const box = document.getElementById('logBox');
    const time = new Date().toLocaleTimeString('ar-SA', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
    box.innerHTML += `<div>[${time}] ${msg}</div>`;
    box.scrollTop = box.scrollHeight;
  }

  function saveSettings() {
    localStorage.setItem('nabd_gh_user', document.getElementById('ghUser').value.trim());
    localStorage.setItem('nabd_gh_repo', document.getElementById('ghRepo').value.trim());
    localStorage.setItem('nabd_gh_token', document.getElementById('ghToken').value.trim());
    log('✅ تم حفظ إعدادات الربط في جهازك بنجاح.');
  }

  function utf8ToBase64(str) {
    return btoa(unescape(encodeURIComponent(str)));
  }

  async function uploadFileToGitHub(user, repo, token, path, contentStr, message) {
    const apiUrl = `https://api.github.com/repos/${user}/${repo}/contents/${path}`;
    let sha = null;

    const checkRes = await fetch(apiUrl, {
      headers: { 'Authorization': `token ${token}`, 'Accept': 'application/vnd.github.v3+json' }
    });
    if (checkRes.ok) {
      const data = await checkRes.json();
      sha = data.sha;
    }

    const body = { message: message, content: utf8ToBase64(contentStr) };
    if (sha) body.sha = sha;

    const putRes = await fetch(apiUrl, {
      method: 'PUT',
      headers: {
        'Authorization': `token ${token}`,
        'Accept': 'application/vnd.github.v3+json',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(body)
    });

    if (!putRes.ok) {
      const err = await putRes.json();
      throw new Error(err.message || 'فشل الرفع إلى GitHub');
    }
    return true;
  }

  async function publishUpdateNow() {
    saveSettings();
    const user = document.getElementById('ghUser').value.trim();
    const repo = document.getElementById('ghRepo').value.trim();
    const token = document.getElementById('ghToken').value.trim();
    const version = document.getElementById('newVersion').value.trim() || 'v6';
    const commitMsg = document.getElementById('commitMsg').value.trim() || `Update ${version}`;
    const fileInput = document.getElementById('htmlFileInput');

    if (!user || !repo || !token) {
      log('❌ يرجى إدخال بيانات GitHub (اسم المستخدم، المستودع، والمفتاح) أولاً.');
      return;
    }
    if (!fileInput.files.length) {
      log('❌ يرجى اختيار ملف index.html الجديد أولاً.');
      return;
    }

    const file = fileInput.files[0];
    const reader = new FileReader();

    reader.onload = async (e) => {
      const htmlContent = e.target.result;
      const newSwContent = `const CACHE_NAME = 'nabd-ultra-${version}';
const ASSETS = ['./index.html', './manifest.json', './icon.svg'];
self.addEventListener('install', (e) => {
  self.skipWaiting();
  e.waitUntil(caches.open(CACHE_NAME).then((c) => c.addAll(ASSETS)));
});
self.addEventListener('activate', (e) => {
  e.waitUntil(
    caches.keys().then((keys) => Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))).then(() => self.clients.claim())
  );
});
self.addEventListener('fetch', (e) => {
  e.respondWith(fetch(e.request).catch(() => caches.match(e.request)));
});`;

      try {
        log('⏳ جاري رفع ملف index.html الجديد...');
        await uploadFileToGitHub(user, repo, token, 'index.html', htmlContent, `${commitMsg} (${version})`);
        log('✅ تم تحديث index.html بنجاح.');

        log(`⏳ جاري تحديث ملف الخدمة الخلفية sw.js إلى الإصدار ${version} لإجبار هواتف المستخدمين على التحديث...`);
        await uploadFileToGitHub(user, repo, token, 'sw.js', newSwContent, `Bump SW to ${version}`);
        log(`🎉 تم النشر بنجاح! سيقوم Netlify بتحديث رابط تطبيقك خلال 30 ثانية، وسيصل التحديث (${version}) تلقائياً لجميع المستخدمين.`);
      } catch (err) {
        log('❌ حدث خطأ: ' + err.message);
      }
    };

    reader.readAsText(file, 'UTF-8');
  }
</script>
</body>
</html>
