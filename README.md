<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#075e54" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <link rel="manifest" href="manifest.json" />
  <link rel="icon" href="icon.svg" type="image/svg+xml" />
  <title>نبض - Nabd Ultra v6</title>
  <script src="https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script>
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    :root {
      --primary: #075e54;
      --primary-dark: #054c44;
      --secondary: #128c7e;
      --accent: #25d366;
      --bg-chat: #efeae2;
      --bg-sidebar: #ffffff;
      --bg-header: #f0f2f5;
      --msg-out: #d9fdd3;
      --msg-in: #ffffff;
      --border: #e2e8f0;
      --text-main: #111b21;
      --text-muted: #667781;
      --danger: #ef4444;
      --ai-glow: #7c3aed;
    }

    body.dark-mode {
      --primary: #1f2c34;
      --primary-dark: #111b21;
      --secondary: #00a884;
      --accent: #00a884;
      --bg-chat: #0b141a;
      --bg-sidebar: #111b21;
      --bg-header: #202c33;
      --msg-out: #005c4b;
      --msg-in: #202c33;
      --border: #222e35;
      --text-main: #e9edef;
      --text-muted: #8696a0;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background: #111b21; height: 100vh; display: flex; justify-content: center; align-items: center; color: var(--text-main); overflow: hidden; }
    .app-container { width: 100%; max-width: 1360px; height: 100vh; background: var(--bg-sidebar); display: flex; overflow: hidden; position: relative; }
    @media (min-width: 900px) { .app-container { height: 96vh; border-radius: 12px; box-shadow: 0 12px 35px rgba(0,0,0,0.35); } }

    .update-toast {
      position: fixed; top: 14px; left: 50%; transform: translateX(-50%);
      background: linear-gradient(135deg, #059669, #047857); color: #fff;
      padding: 10px 16px; border-radius: 30px; box-shadow: 0 8px 25px rgba(0,0,0,0.35);
      display: none; align-items: center; gap: 12px; z-index: 3000; font-size: 13.5px; font-weight: bold;
    }
    .update-toast.show { display: flex; }
    .update-toast button { background: #fff; color: #065f46; border: none; padding: 5px 12px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 12.5px; }

    .sidebar { width: 400px; border-left: 1px solid var(--border); display: flex; flex-direction: column; background: var(--bg-sidebar); }
    .sidebar-header { background: var(--primary); color: #fff; padding: 11px 14px; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .brand-left { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .my-profile-pic {
      width: 40px; height: 40px; border-radius: 50%; background: var(--accent); color: #052e16;
      display: flex; justify-content: center; align-items: center; font-weight: bold; font-size: 17px;
      cursor: pointer; overflow: hidden; border: 2px solid rgba(255,255,255,0.45); flex-shrink: 0;
    }
    .my-profile-pic img { width: 100%; height: 100%; object-fit: cover; }
    .brand-box { display: flex; flex-direction: column; min-width: 0; }
    .brand { display: flex; align-items: center; gap: 6px; font-size: 18px; font-weight: bold; }
    .net-badge { font-size: 10px; padding: 2px 7px; border-radius: 10px; background: rgba(0,0,0,0.28); color: #fff; }
    .net-badge.online { background: var(--accent); color: #052e16; font-weight: bold; }
    .my-id-badge { font-size: 11px; background: rgba(255,255,255,0.16); padding: 2px 8px; border-radius: 10px; margin-top: 3px; cursor: pointer; display: inline-flex; align-items: center; gap: 5px; direction: ltr; width: fit-content; }
    .header-actions { display: flex; gap: 4px; align-items: center; flex-wrap: nowrap; }
    .icon-btn { background: rgba(255,255,255,0.16); border: none; color: #fff; width: 33px; height: 33px; border-radius: 50%; cursor: pointer; font-size: 15px; display: flex; justify-content: center; align-items: center; transition: 0.15s; }
    .icon-btn:hover { background: rgba(255,255,255,0.28); }

    .perm-banner { background: linear-gradient(90deg, #b45309, #d97706); color: #fff; padding: 7px 12px; display: flex; justify-content: space-between; align-items: center; font-size: 12px; gap: 8px; }
    .perm-banner button { background: #fff; color: #92400e; border: none; padding: 4px 10px; border-radius: 14px; font-weight: bold; font-size: 11.5px; cursor: pointer; white-space: nowrap; }

    .tabs { display: flex; background: var(--primary); color: rgba(255,255,255,0.72); }
    .tab-btn { flex: 1; padding: 10px 4px; border: none; background: transparent; color: inherit; font-size: 13px; font-weight: bold; cursor: pointer; border-bottom: 3px solid transparent; }
    .tab-btn.active { color: #fff; border-bottom-color: var(--accent); }

    .search-bar-wrap { padding: 8px 10px; background: var
