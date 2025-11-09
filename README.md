# this is my first time and the last i use this commit becaus i so bored text here id like to use chat gpt for contienie this text.
# 🔍 GitHub User Search

Это пример простого веб-приложения, которое позволяет искать пользователей GitHub по их нікнейму.

## 📄 Код HTML

```html
<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>GitHub User Search</title>
  <style>
    body{
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      padding: 24px;
      background: #f6f7fb;
      color: #111;
    }
    .container{max-width:720px;margin:0 auto;}
    h1{font-size:22px;margin-bottom:12px;}
    form{display:flex;gap:8px;margin-bottom:16px;}
    input[type="search"]{
      flex:1;padding:10px 12px;border:1px solid #cfd6e3;border-radius:8px;font-size:16px;
      background:white;
    }
    button{
      padding:10px 14px;border-radius:8px;border:0;background:#0366d6;color:white;font-weight:600;
      cursor:pointer;
    }
    button:disabled{opacity:.6;cursor:default}
    .result{
      background:white;border:1px solid #e2e8f0;padding:16px;border-radius:8px;display:flex;gap:16px;align-items:center;
    }
    .avatar{width:96px;height:96px;border-radius:12px;object-fit:cover;border:1px solid #ddd}
    .info a{color:#0366d6;text-decoration:none;font-weight:600}
    .meta{color:#555;margin-top:6px;font-size:14px}
    .error{color:#b91c1c;}
    .hint{color:#666;font-size:13px;margin-top:8px;}
  </style>
</head>
<body>
  <div class="container">
    <h1>🔍 Пошук користувача GitHub</h1>
    <form id="searchForm">
      <input id="q" type="search" placeholder="Введіть нікнейм (наприклад: torvalds)" required/>
      <button id="btn" type="submit">Search</button>
    </form>

    <div id="message" class="hint">Введіть нікнейм і натисніть Search.</div>
    <div id="out" style="margin-top:12px"></div>
  </div>

  <script>
    const form = document.getElementById('searchForm');
    const q = document.getElementById('q');
    const out = document.getElementById('out');
    const msg = document.getElementById('message');
    const btn = document.getElementById('btn');

    const GITHUB_TOKEN = ''; // встав свой токен если хочешь

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      const username = q.value.trim();
      if (!username) return;
      out.innerHTML = '';
      msg.textContent = 'Завантаження...';
      btn.disabled = true;

      try {
        const url = `https://api.github.com/users/${encodeURIComponent(username)}`;
        const headers = { 'Accept': 'application/vnd.github.v3+json' };
        if (GITHUB_TOKEN) headers['Authorization'] = `token ${GITHUB_TOKEN}`;

        const res = await fetch(url, { headers });
        if (res.status === 404) {
          out.innerHTML = `<div class="error">Користувача "${escapeHtml(username)}" не знайдено.</div>`;
          msg.textContent = '';
          btn.disabled = false;
          return;
        }
        if (!res.ok) {
          out.innerHTML = `<div class="error">Помилка: ${res.status} ${res.statusText}</div>`;
          msg.textContent = '';
          btn.disabled = false;
          return;
        }

        const data = await res.json();
        out.innerHTML = `
          <div class="result">
            <img class="avatar" src="${data.avatar_url}" alt="avatar of ${escapeHtml(data.login)}">
            <div class="info">
              <div><a href="${data.html_url}" target="_blank">${escapeHtml(data.login)}</a>
              ${data.name ? ` — ${escapeHtml(data.name)}` : ''}</div>
              <div class="meta">${data.bio ? escapeHtml(data.bio) : ''}</div>
              <div class="meta">Репозиторії: ${data.public_repos} · Підписники: ${data.followers}</div>
            </div>
          </div>
        `;
        msg.textContent = 'Результат:';
      } catch (err) {
        out.innerHTML = `<div class="error">Сталася помилка: ${escapeHtml(err.message)}</div>`;
        msg.textContent = '';
      } finally {
        btn.disabled = false;
      }
    });

    function escapeHtml(str){
      if (!str && str !== 0) return '';
      return String(str)
        .replace(/&/g,'&amp;')
        .replace(/</g,'&lt;')
        .replace(/>/g,'&gt;')
        .replace(/"/g,'&quot;')
        .replace(/'/g,'&#39;');
    }
  </script>
</body>
</html>
