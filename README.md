# ahoj
<!doctype html>
<html lang="cs">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>🎉 Překvapení — klikni pro start</title>
  <style>
    body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial; display:flex; align-items:center; justify-content:center; height:100vh; margin:0;
      background: linear-gradient(135deg,#ffe7ba,#ffd6f5); }
    .card { background:#fff; padding:28px; border-radius:12px; box-shadow:0 10px 30px rgba(0,0,0,0.12); text-align:center; width:min(540px,92%); }
    h1{margin:0 0 12px;font-size:22px}
    #startBtn, #cancel { padding:10px 16px; border-radius:8px; border:1px solid #ccc; cursor:pointer; background:#f6f6f6; }
    #secs{ font-weight:700; color:#d63384; }
    #video-container{ margin-top:18px; }
    small{ display:block; margin-top:14px; color:#666 }
  </style>
</head>
<body>
  <div class="card">
    <h1>🎉 Připrav se na překvapení!</h1>

    <!-- 1) Nejdřív nutné kliknutí (user gesture) -->
    <div id="step1">
      <p>Klikni <strong>Spustit srandu</strong> — pak se spustí odpočet a hudba.</p>
      <button id="startBtn">Spustit srandu</button>
    </div>

    <!-- 2) Po kliknutí: odpočet -->
    <div id="step2" style="display:none;">
      <p>Za <span id="secs">5</span> sekund začne překvapení...</p>
      <button id="cancel">Zrušit</button>
      <small>Pokud autoplay z nějakého důvodu nefunguje, otevře se písnička v nové záložce.</small>
    </div>

    <!-- 3) Sem se vloží iframe / audio -->
    <div id="video-container"></div>
  </div>

  <script>
    const startBtn = document.getElementById('startBtn');
    const step1 = document.getElementById('step1');
    const step2 = document.getElementById('step2');
    const secs = document.getElementById('secs');
    const cancel = document.getElementById('cancel');
    const container = document.getElementById('video-container');

    // YouTube embed pro Rick Astley
    const ytEmbed = "https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&rel=0";
    // fallback: přímý YouTube watch URL (otevře novou kartu)
    const ytWatch = "https://www.youtube.com/watch?v=dQw4w9WgXcQ";

    let timer = null;
    let t = 5;

    // Počet sekund odpočtu — spouštíme PO uživatelském kliknutí
    startBtn.addEventListener('click', () => {
      // Tento klik je "user gesture" => umožní autoplay se zvukem v mnoha prohlížečích
      step1.style.display = 'none';
      step2.style.display = 'block';
      t = 5;
      secs.textContent = t;

      timer = setInterval(() => {
        t--;
        secs.textContent = t;
        if (t <= 0) {
          clearInterval(timer);
          playRickroll();
        }
      }, 1000);
    });

    cancel.addEventListener('click', () => {
      if (timer) clearInterval(timer);
      step2.innerHTML = '<p>OK — žádné překvapení 😉</p>';
    });

    function playRickroll() {
      // 1) Zkus vložit iframe s autoplay (nejčastější spolehlivá metoda)
      const iframe = document.createElement('iframe');
      iframe.width = "560";
      iframe.height = "315";
      iframe.src = ytEmbed;
      iframe.frameBorder = "0";
      iframe.allow = "autoplay; encrypted-media";
      iframe.allowFullscreen = true;
      container.appendChild(iframe);

      // 2) Dále zkus vytvořit audio element jako zálohu (někdy embed funguje, někdy je potřeba audio)
      const audio = document.createElement('audio');
      audio.src = ""; // necháme prázdné (nepoužité) — YouTube mp3 nelze přímo použít bez hostingu
      audio.autoplay = true;

      // 3) Kontrola: pokud iframe nepronese zvuk (po 1.5s), otevřeme video v nové kartě jako fallback
      setTimeout(() => {
        // Kontrola pomocí postMessage není možná pro cross-origin; použijeme heuristiku:
        // pokud uživatel má blokovaný autoplay, iframe může být načten bez zvuku — otevřeme watch URL jako fallback
        // otevření nové záložky musí být provázáno s uživatelským gestem; protože uživatel klikl na start, stále je to považováno za gesto v některých prohlížečích.
        // Nicméně některé browsery mohou blokovat window.open po asynchronním timeoutu; pokud se to stane, uživatel stále vidí iframe.
        try {
          const win = window.open(ytWatch, '_blank', 'noopener');
          // je to pokus o fallback; pokud win === null, prohlížeč otevření zablokoval
          if (!win) {
            console.log('Otevření nové karty zablokováno — necháme iframe.');
          }
        } catch (e) {
          console.log('Fallback otevření nové karty selhalo:', e);
        }
      }, 1200);
    }
  </script>
</body>
</html>
