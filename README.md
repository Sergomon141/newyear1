<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>С Новым годом, любимая</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      color: #fff;
      background:
        radial-gradient(circle at 20% 10%, rgba(120, 90, 255, .35), transparent 35%),
        radial-gradient(circle at 80% 20%, rgba(255, 90, 160, .25), transparent 35%),
        radial-gradient(circle at 50% 100%, rgba(60, 160, 255, .22), transparent 45%),
        linear-gradient(160deg, #070b24 0%, #11153a 50%, #1a0f2e 100%);
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    #snow { position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 1; }

    .falling-icon {
      position: absolute;
      top: -50px;
      color: rgba(255, 255, 255, .85);
      animation: fall linear infinite;
      user-select: none;
      transform-origin: center;
      pointer-events: auto;
      cursor: pointer;
    }

    .falling-icon svg { width: 100%; height: 100%; display: block; }
    @keyframes fall { to { transform: translateY(115vh) rotate(360deg); } }

    #cover {
      position: fixed;
      inset: 0;
      z-index: 10;
      display: grid;
      place-items: center;
      padding: 24px;
      background: rgba(5, 8, 25, .72);
      backdrop-filter: blur(10px);
      transition: opacity .8s ease, visibility .8s ease;
    }

    #cover.hide { opacity: 0; visibility: hidden; }

    .cover-card {
      width: min(92vw, 420px);
      padding: 34px 28px;
      text-align: center;
      border-radius: 28px;
      background: linear-gradient(145deg, rgba(255,255,255,.14), rgba(255,255,255,.06));
      border: 1px solid rgba(255,255,255,.22);
      box-shadow: 0 30px 80px rgba(0,0,0,.45);
    }

    .cover-card .ornament { font-size: 46px; margin-bottom: 8px; }
    .cover-card h2 { margin: 0 0 8px; font-size: 28px; letter-spacing: .5px; }
    .cover-card p { margin: 0 0 24px; opacity: .85; line-height: 1.5; }

    button { font: inherit; }

    #openBtn {
      padding: 14px 22px;
      border: none;
      border-radius: 999px;
      cursor: pointer;
      color: #2a1030;
      font-weight: 700;
      background: linear-gradient(135deg, #ffd6e7, #fff3c4);
      box-shadow: 0 12px 30px rgba(255, 180, 220, .35);
      transition: transform .2s ease, box-shadow .2s ease;
    }

    #openBtn:hover { transform: translateY(-2px) scale(1.02); }

    main {
      position: relative;
      z-index: 2;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
    }

    #card {
      width: min(92vw, 640px);
      opacity: 0;
      transform: scale(.96) translateY(20px);
      transition: opacity .8s ease, transform .8s ease;
    }

    #card.show { opacity: 1; transform: scale(1) translateY(0); }

    .card {
      position: relative;
      padding: 42px 28px 32px;
      text-align: center;
      border-radius: 32px;
      background: linear-gradient(145deg, rgba(255,255,255,.14), rgba(255,255,255,.06));
      border: 1px solid rgba(255,255,255,.22);
      box-shadow: 0 34px 90px rgba(0,0,0,.5);
      backdrop-filter: blur(12px);
      overflow: hidden;
    }

    .card::before {
      content: "";
      position: absolute;
      width: 220px;
      height: 220px;
      top: -100px;
      right: -80px;
      background: radial-gradient(circle, rgba(255, 210, 235, .35), transparent 70%);
      pointer-events: none;
    }

    .pills { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; margin-bottom: 16px; }

    .pill {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: 600;
      letter-spacing: .2px;
      background: rgba(255,255,255,.1);
      border: 1px solid rgba(255,255,255,.18);
      white-space: nowrap;
    }

    h1 {
      margin: 0 0 14px;
      font-size: clamp(30px, 6vw, 48px);
      line-height: 1.1;
      letter-spacing: .5px;
      cursor: pointer;
      user-select: none;
    }

    .name { color: #ffd6e7; text-shadow: 0 0 24px rgba(255, 180, 220, .55); }

    .lead {
      margin: 0 auto 22px;
      max-width: 520px;
      font-size: 17px;
      line-height: 1.6;
      opacity: .92;
    }

    .message {
      margin: 0 auto 24px;
      max-width: 520px;
      padding: 18px;
      border-radius: 20px;
      background: rgba(255,255,255,.08);
      border: 1px solid rgba(255,255,255,.1);
      line-height: 1.7;
      font-size: 16px;
      text-align: left;
    }

    .message p { margin: 0; }

    .heart {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 64px;
      height: 64px;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      font-size: 32px;
      background: rgba(255,255,255,.12);
      box-shadow: 0 10px 30px rgba(255, 120, 170, .25);
      transition: transform .2s ease, background .2s ease;
      animation: pulse 1.8s ease-in-out infinite;
    }

    .heart:hover { animation: none; transform: scale(1.1); background: rgba(255,255,255,.18); }
    @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.08); } }

    .hint { margin: 10px 0 0; font-size: 14px; letter-spacing: .3px; opacity: .75; transition: opacity .4s ease; }
    .hint.hide { opacity: 0; }

    .secret {
      max-height: 0;
      opacity: 0;
      overflow: hidden;
      margin: 0 auto;
      max-width: 520px;
      transition: max-height .5s ease, opacity .5s ease, margin .5s ease;
      color: #ffe4ef;
      font-weight: 600;
      line-height: 1.6;
      font-size: 17px;
    }

    .secret.show { max-height: 400px; opacity: 1; margin-top: 14px; }

    .sign { margin: 22px 0 0; opacity: .85; font-size: 15px; }

    .buttons-row { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-top: 22px; }

    .action-btn {
      padding: 13px 20px;
      border: 1px solid rgba(255,255,255,.3);
      border-radius: 999px;
      cursor: pointer;
      color: #fff;
      font-weight: 600;
      background: rgba(255,255,255,.1);
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
      transition: transform .2s ease, background .2s ease;
    }

    .action-btn:hover { transform: translateY(-2px); background: rgba(255,255,255,.18); }
    .action-btn:active { transform: scale(.97); }

    .photos-modal {
      position: fixed;
      inset: 0;
      z-index: 30;
      padding: 24px 16px 40px;
      overflow-y: auto;
      background: rgba(5, 8, 25, .82);
      backdrop-filter: blur(12px);
      opacity: 0;
      visibility: hidden;
      transition: opacity .4s ease, visibility .4s ease;
    }

    .photos-modal.show { opacity: 1; visibility: visible; }

    .photos-header {
      position: sticky;
      top: 0;
      z-index: 2;
      display: flex;
      align-items: center;
      justify-content: space-between;
      max-width: 900px;
      margin: 0 auto 20px;
      padding: 10px 0;
      background: rgba(5, 8, 25, .6);
      backdrop-filter: blur(8px);
    }

    .photos-header h2 { margin: 0; font-size: 22px; letter-spacing: .5px; }

    #closePhotos {
      width: 42px;
      height: 42px;
      border: 1px solid rgba(255,255,255,.28);
      border-radius: 50%;
      cursor: pointer;
      color: #fff;
      font-size: 20px;
      background: rgba(255,255,255,.1);
      transition: background .2s ease, transform .2s ease;
    }

    #closePhotos:hover { background: rgba(255,255,255,.2); transform: scale(1.05); }

    .photos-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 16px;
      max-width: 900px;
      margin: 0 auto;
    }

    .photo-item {
      margin: 0;
      border-radius: 18px;
      overflow: hidden;
      background: rgba(255,255,255,.07);
      border: 1px solid rgba(255,255,255,.15);
      box-shadow: 0 14px 40px rgba(0,0,0,.35);
      transition: transform .2s ease;
    }

    .photo-item:hover { transform: translateY(-3px); }

    .photo-item.first-photo {
      border-color: rgba(255, 214, 231, .65);
      box-shadow: 0 18px 50px rgba(255, 120, 170, .25);
    }

    .photo-wrap { position: relative; aspect-ratio: 4 / 5; overflow: hidden; }
    .photo-item.first-photo .photo-wrap { aspect-ratio: 4 / 3; }

    .photo-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; cursor: zoom-in; }

    .badge-story {
      position: absolute;
      top: 10px;
      left: 10px;
      z-index: 1;
      padding: 6px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: .4px;
      text-transform: uppercase;
      color: #2a1030;
      background: linear-gradient(135deg, #ffd6e7, #fff3c4);
      box-shadow: 0 6px 18px rgba(0,0,0,.3);
    }

    .photo-placeholder {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      color: rgba(255,255,255,.75);
      text-align: center;
      padding: 12px;
      background:
        radial-gradient(circle at 30% 20%, rgba(255, 210, 235, .35), transparent 60%),
        radial-gradient(circle at 80% 80%, rgba(120, 90, 255, .35), transparent 60%),
        linear-gradient(160deg, #1a1f45, #2a1030);
    }

    .photo-placeholder span { font-size: 38px; }
    .photo-placeholder small { font-size: 12px; opacity: .8; }

    .photo-item figcaption {
      padding: 10px 12px 12px;
      font-size: 14px;
      line-height: 1.4;
      opacity: .9;
      text-align: center;
    }

    .photo-item.first-photo figcaption { color: #ffe4ef; font-weight: 600; }

    .lightbox {
      position: fixed;
      inset: 0;
      z-index: 40;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      padding: 24px;
      background: rgba(3, 5, 15, .92);
      backdrop-filter: blur(10px);
      opacity: 0;
      visibility: hidden;
      transition: opacity .3s ease, visibility .3s ease;
      cursor: zoom-out;
    }

    .lightbox.show { opacity: 1; visibility: visible; }

    .lightbox img {
      max-width: 92vw;
      max-height: 74vh;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(0,0,0,.6);
    }

    .lightbox p { margin: 0; opacity: .85; font-size: 15px; text-align: center; }

    .floating-heart {
      position: fixed;
      z-index: 20;
      pointer-events: none;
      font-size: 24px;
      animation: floatUp 1.5s ease-out forwards;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-150px) scale(1.6); opacity: 0; }
    }

    .confetti {
      position: fixed;
      z-index: 25;
      border-radius: 2px;
      pointer-events: none;
      animation: confettiFly 1.4s cubic-bezier(.15, .7, .3, 1) forwards;
    }

    @keyframes confettiFly {
      0% { transform: translate(0, 0) rotate(0); opacity: 1; }
      100% { transform: translate(var(--dx), var(--dy)) rotate(var(--rot)); opacity: 0; }
    }

    .toast {
      position: fixed;
      left: 50%;
      bottom: 84px;
      transform: translate(-50%, 20px);
      z-index: 50;
      max-width: 88vw;
      padding: 12px 18px;
      border-radius: 16px;
      font-size: 15px;
      font-weight: 600;
      text-align: center;
      color: #2a1030;
      background: linear-gradient(135deg, #ffd6e7, #fff3c4);
      box-shadow: 0 16px 40px rgba(0,0,0,.35);
      opacity: 0;
      visibility: hidden;
      transition: opacity .35s ease, transform .35s ease, visibility .35s ease;
      pointer-events: none;
    }

    .toast.show { opacity: 1; visibility: visible; transform: translate(-50%, 0); }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

    @media (max-width: 480px) {
      .card { padding: 34px 18px 26px; border-radius: 26px; }
      .message { padding: 15px; font-size: 15px; }
      .secret { font-size: 16px; }
      .photos-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <div id="snow"></div>

  <div id="cover">
    <div class="cover-card">
      <div class="ornament">❄️</div>
      <h2>Для тебя</h2>
      <p>Маленький новогодний сюрприз.<br>Нажми, чтобы открыть.</p>
      <button id="openBtn">Открыть открытку</button>
    </div>
  </div>

  <main>
    <div id="card">
      <div class="card">
        <div class="pills">
          <span class="pill" id="together">❤️ Вместе уже …</span>
        </div>

        <h1 id="title">С Новым годом,<br><span class="name">Любимая!</span></h1>

        <p class="lead">
          Пусть этот год будет нашим — тёплым, смешным и немного волшебным.
        </p>

        <div class="message">
          <p>
            Спасибо, что ты рядом. Пусть сбываются мечты, а наши планы
            становятся воспоминаниями, которые хочется пересматривать.
            Я тебя люблю.
          </p>
        </div>

        <button class="heart" id="heartBtn" aria-label="Нажми на сердечко">❤️</button>
        <p class="hint" id="hint">Нажми на сердечко 💌</p>

        <p class="secret" id="secret"></p>

        <p class="sign">Твой, Сережа</p>

        <div class="buttons-row">
          <button class="action-btn" id="wishBtn">🌟 Загадай желание</button>
          <button class="action-btn" id="photosBtn">📸 Наши совместные фото</button>
        </div>
      </div>
    </div>
  </main>

  <div class="photos-modal" id="photosModal">
    <div class="photos-header">
      <h2>Наши моменты ✨</h2>
      <button id="closePhotos" aria-label="Закрыть">✕</button>
    </div>

    <div class="photos-grid">
      <figure class="photo-item first-photo">
        <div class="photo-wrap">
          <span class="badge-story">С чего всё началось</span>
          <img src="photo1.jpg" alt="Начало нашей истории"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span>
            <small>Сохрани фото как photo1.jpg рядом с HTML-файлом</small>
          </div>
        </div>
        <figcaption>✨ Начало нашей истории</figcaption>
      </figure>

      <figure class="photo-item">
        <div class="photo-wrap">
          <img src="photo2.jpg" alt="Наше фото 2"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span><small>Положи photo2.jpg рядом с файлом</small>
          </div>
        </div>
        <figcaption>Тот самый вечер</figcaption>
      </figure>

      <figure class="photo-item">
        <div class="photo-wrap">
          <img src="photo3.jpg" alt="Наше фото 3"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span><small>Положи photo3.jpg рядом с файлом</small>
          </div>
        </div>
        <figcaption>Наше лето</figcaption>
      </figure>

      <figure class="photo-item">
        <div class="photo-wrap">
          <img src="photo4.jpg" alt="Наше фото 4"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span><small>Положи photo4.jpg рядом с файлом</small>
          </div>
        </div>
        <figcaption>Поездка, которую вспоминаем до сих пор</figcaption>
      </figure>

      <figure class="photo-item">
        <div class="photo-wrap">
          <img src="photo5.jpg" alt="Наше фото 5"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span><small>Положи photo5.jpg рядом с файлом</small>
          </div>
        </div>
        <figcaption>Просто ты и я</figcaption>
      </figure>

      <figure class="photo-item">
        <div class="photo-wrap">
          <img src="photo6.jpg" alt="Наше фото 6"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="photo-placeholder" style="display:none">
            <span>📷</span><small>Положи photo6.jpg рядом с файлом</small>
          </div>
        </div>
        <figcaption>Этот Новый год</figcaption>
      </figure>
    </div>
  </div>

  <div class="lightbox" id="lightbox">
    <img id="lightboxImg" src="" alt="" />
    <p id="lightboxCaption"></p>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const CONFIG = { togetherSince: '2026-09-03' };

    const snow = document.getElementById('snow');

    const mercedesSVG = `
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="46" fill="none" stroke="currentColor" stroke-width="6"/>
        <path d="M50 50 L50 6 M50 50 L10 73 M50 50 L90 73"
              stroke="currentColor" stroke-width="6" fill="none"/>
      </svg>`;

    const bmwSVG = `
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="46" fill="none" stroke="currentColor" stroke-width="6"/>
        <circle cx="50" cy="50" r="30" fill="none" stroke="currentColor" stroke-width="4"/>
        <path d="M50 50 L50 20 A30 30 0 0 0 20 50 Z" fill="#4aa3ff"/>
        <path d="M50 50 L80 50 A30 30 0 0 1 50 20 Z" fill="#ffffff"/>
        <path d="M50 50 L50 80 A30 30 0 0 1 80 50 Z" fill="#4aa3ff"/>
        <path d="M50 50 L20 50 A30 30 0 0 0 50 80 Z" fill="#ffffff"/>
        <line x1="20" y1="50" x2="80" y2="50" stroke="currentColor" stroke-width="3"/>
        <line x1="50" y1="20" x2="50" y2="80" stroke="currentColor" stroke-width="3"/>
      </svg>`;

    for (let i = 0; i < 70; i++) {
      const icon = document.createElement('span');
      icon.className = 'falling-icon';
      icon.innerHTML = Math.random() > 0.5 ? mercedesSVG : bmwSVG;

      const size = 16 + Math.random() * 22;
      icon.style.left = Math.random() * 100 + 'vw';
      icon.style.width = size + 'px';
      icon.style.height = size + 'px';
      icon.style.opacity = (0.25 + Math.random() * 0.6).toFixed(2);
      icon.style.animationDuration = (8 + Math.random() * 10) + 's';
      icon.style.animationDelay = (-Math.random() * 12) + 's';
      icon.style.color = Math.random() > 0.5 ? '#ffffff' : '#bfe3ff';

      icon.addEventListener('click', (e) => {
        spawnFloatingEmoji(e.clientX, e.clientY, 6);
      });

      snow.appendChild(icon);
    }

    function spawnFloatingEmoji(x, y, count = 6) {
      const emojis = ['❤️', '💗', '💖', '✨', '⭐', '🌟'];
      for (let i = 0; i < count; i++) {
        const el = document.createElement('div');
        el.className = 'floating-heart';
        el.textContent = emojis[(Math.random() * emojis.length) | 0];
        el.style.left = (x + (Math.random() - 0.5) * 80) + 'px';
        el.style.top = (y + (Math.random() - 0.5) * 40) + 'px';
        el.style.fontSize = (16 + Math.random() * 14) + 'px';
        el.style.animationDelay = (Math.random() * 0.12) + 's';
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 1800);
      }
    }

    function confettiBurst(x, y, count = 40) {
      const colors = ['#ffd6e7', '#fff3c4', '#bfe3ff', '#c9b6ff', '#ffb3c7', '#a8e6cf', '#ffdfa8'];
      for (let i = 0; i < count; i++) {
        const p = document.createElement('div');
        p.className = 'confetti';
        const angle = Math.random() * Math.PI * 2;
        const dist = 70 + Math.random() * 160;
        p.style.left = x + 'px';
        p.style.top = y + 'px';
        p.style.background = colors[(Math.random() * colors.length) | 0];
        p.style.width = (6 + Math.random() * 6) + 'px';
        p.style.height = (8 + Math.random() * 8) + 'px';
        p.style.setProperty('--dx', (Math.cos(angle) * dist).toFixed(1) + 'px');
        p.style.setProperty('--dy', (Math.sin(angle) * dist - 40).toFixed(1) + 'px');
        p.style.setProperty('--rot', ((Math.random() * 720 - 360) | 0) + 'deg');
        p.style.animationDelay = (Math.random() * 0.08).toFixed(2) + 's';
        document.body.appendChild(p);
        setTimeout(() => p.remove(), 1700);
      }
    }

    const toastEl = document.getElementById('toast');
    let toastTimer;
    function showToast(text) {
      toastEl.textContent = text;
      toastEl.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove('show'), 3600);
    }

    const cover = document.getElementById('cover');
    const card = document.getElementById('card');
    const openBtn = document.getElementById('openBtn');

    openBtn.addEventListener('click', () => {
      cover.classList.add('hide');
      setTimeout(() => card.classList.add('show'), 350);
    });

    const togetherEl = document.getElementById('together');
    const since = new Date(CONFIG.togetherSince + 'T00:00:00').getTime();

    function updateTogether() {
      const nowDate = new Date();
      const now = nowDate.getTime();
      const totalDays = Math.max(0, Math.floor((now - since) / 86400000));
      const start = new Date(CONFIG.togetherSince + 'T00:00:00');

      let months = (nowDate.getFullYear() - start.getFullYear()) * 12
                 + (nowDate.getMonth() - start.getMonth());
      const anchor = new Date(start);
      anchor.setMonth(start.getMonth() + months);
      if (anchor > nowDate) { months--; anchor.setMonth(start.getMonth() + months); }
      const remDays = Math.max(0, Math.floor((nowDate - anchor) / 86400000));

      if (totalDays <= 0) {
        togetherEl.textContent = '❤️ Наша история только начинается';
      } else {
        togetherEl.textContent = `❤️ Вместе: ${months} мес. ${remDays} дн. · ${totalDays} дн.`;
      }
    }

    updateTogether();
    setInterval(updateTogether, 60000);

    const loveMessages = [
      "Я тебя люблю. И это не просто слова — это моё самое честное чувство.",
      "Ты — моё любимое место на земле. Где бы я ни был, я всегда возвращаюсь к тебе.",
      "С тобой даже обычные вечера становятся лучшими воспоминаниями.",
      "Я люблю твой смех, твои глаза и то, как ты делаешь мир добрее.",
      "Ты — моя удача. Самая настоящая, выпавшая мне один раз в жизни.",
      "Я не знаю, как жил без тебя. И не хочу вспоминать.",
      "Каждый раз, когда ты рядом, мне кажется, что всё будет хорошо.",
      "Ты — причина, по которой я хочу, чтобы новый год наступил быстрее.",
      "Я люблю тебя не за что-то, а просто потому, что ты — это ты.",
      "Ты — моё самое тёплое чудо в этом холодном мире.",
      "Мне нравится думать, что где-то там звёзды решили нас соединить.",
      "Я хочу, чтобы у нас было ещё много-много общих лет.",
      "Спасибо, что ты есть. Серьёзно. Спасибо.",
      "Ты делаешь меня лучше, и я хочу быть лучше ради тебя.",
      "Моё сердце знает твоё имя наизусть."
    ];

    let lastIndex = -1;
    const heartBtn = document.getElementById('heartBtn');
    const secret = document.getElementById('secret');
    const hint = document.getElementById('hint');

    heartBtn.addEventListener('click', (e) => {
      let idx;
      do { idx = Math.floor(Math.random() * loveMessages.length); }
      while (idx === lastIndex && loveMessages.length > 1);
      lastIndex = idx;

      secret.textContent = loveMessages[idx];
      secret.classList.add('show');
      hint.classList.add('hide');

      secret.style.animation = 'none';
      secret.offsetHeight;
      secret.style.animation = 'fadeIn .5s ease';

      spawnFloatingEmoji(e.clientX, e.clientY, 8);
    });

    const wishes = [
      "Пусть в новом году сбудется всё, о чём ты мечтаешь ✨",
      "Загадано! Я помогу этому сбыться 💫",
      "Твоё желание уже в пути 🌠",
      "Пусть этот год исполнит самое заветное 🌟",
      "Желание принято. И оно обязательно сбудется 💖"
    ];

    let lastWish = -1;
    const wishBtn = document.getElementById('wishBtn');

    wishBtn.addEventListener('click', () => {
      const r = wishBtn.getBoundingClientRect();
      confettiBurst(r.left + r.width / 2, r.top + r.height / 2, 46);

      let i;
      do { i = Math.floor(Math.random() * wishes.length); }
      while (i === lastWish && wishes.length > 1);
      lastWish = i;

      showToast(wishes[i]);
    });

    const cardInner = document.querySelector('.card');
    cardInner.addEventListener('click', (e) => {
      if (e.target.closest('button, img, a, .photo-item, h1')) return;
      spawnFloatingEmoji(e.clientX, e.clientY, 3);
    });

    const titleEl = document.getElementById('title');
    let titleClicks = [];

    titleEl.addEventListener('click', () => {
      const now = Date.now();
      titleClicks = titleClicks.filter(t => now - t < 2500);
      titleClicks.push(now);

      if (titleClicks.length >= 5) {
        titleClicks = [];
        confettiBurst(window.innerWidth / 2, window.innerHeight / 2, 70);
        showToast('Ты нашла секрет ❤️ Я люблю тебя ещё сильнее!');
      }
    });

    const photosBtn = document.getElementById('photosBtn');
    const photosModal = document.getElementById('photosModal');
    const closePhotos = document.getElementById('closePhotos');

    photosBtn.addEventListener('click', () => {
      photosModal.classList.add('show');
      document.body.style.overflow = 'hidden';
    });

    function closePhotosModal() {
      photosModal.classList.remove('show');
      document.body.style.overflow = '';
    }

    closePhotos.addEventListener('click', closePhotosModal);
    photosModal.addEventListener('click', (e) => {
      if (e.target === photosModal) closePhotosModal();
    });

    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');
    const lightboxCaption = document.getElementById('lightboxCaption');

    document.querySelectorAll('.photo-wrap img').forEach(img => {
      img.addEventListener('click', (e) => {
        e.stopPropagation();
        const fig = img.closest('figure');
        const cap = fig ? fig.querySelector('figcaption') : null;
        lightboxImg.src = img.src;
        lightboxImg.alt = img.alt;
        lightboxCaption.textContent = cap ? cap.textContent : '';
        lightbox.classList.add('show');
      });
    });

    lightbox.addEventListener('click', () => lightbox.classList.remove('show'));

    document.addEventListener('keydown', (e) => {
      if (e.key !== 'Escape') return;
      if (lightbox.classList.contains('show')) lightbox.classList.remove('show');
      else if (photosModal.classList.contains('show')) closePhotosModal();
    });
  </script>
</body>
</html>
