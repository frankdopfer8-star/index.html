```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="SafeWebmaster unterstützt dich mit Website-Sicherheit, Wartung und KI-Angeboten.">
  <title>SafeWebmaster – Sicherer im Web</title>

  <style>
    :root {
      color-scheme: dark;
      --bg: #0b1220;
      --panel: #121d30;
      --text: #edf3ff;
      --muted: #aab8d0;
      --accent: #5ee0b5;
      --border: #26364f;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      color: var(--text);
      background: var(--bg);
      line-height: 1.6;
    }

    a { color: inherit; text-decoration: none; }

    header {
      max-width: 1100px;
      margin: auto;
      padding: 22px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .logo { font-size: 1.25rem; font-weight: 800; }
    .logo span, h1 span { color: var(--accent); }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      color: var(--muted);
    }

    nav a:hover, footer a:hover { color: var(--accent); }

    .hero {
      max-width: 1100px;
      margin: auto;
      padding: 75px 24px;
      display: grid;
      grid-template-columns: 1.2fr .8fr;
      gap: 42px;
      align-items: center;
    }

    .tag {
      display: inline-block;
      padding: 6px 12px;
      color: var(--accent);
      background: #102b2a;
      border: 1px solid #285c53;
      border-radius: 999px;
      font-size: .9rem;
    }

    h1 {
      margin: 20px 0;
      font-size: clamp(2.7rem, 6vw, 4.8rem);
      line-height: 1.05;
    }

    .intro {
      max-width: 620px;
      color: var(--muted);
      font-size: 1.1rem;
    }

    .button {
      display: inline-block;
      margin-top: 18px;
      padding: 12px 20px;
      border-radius: 10px;
      background: var(--accent);
      color: #081610;
      font-weight: 750;
    }

    .button:hover { filter: brightness(1.08); }

    .visual {
      min-height: 290px;
      display: grid;
      place-items: center;
      border: 1px solid var(--border);
      border-radius: 24px;
      background: radial-gradient(circle at center, #1d3d4b, var(--panel) 70%);
    }

    .shield {
      width: 145px;
      height: 170px;
      display: grid;
      place-items: center;
      color: var(--accent);
      font-size: 4.5rem;
      border: 2px solid var(--accent);
      clip-path: polygon(50% 0, 95% 18%, 88% 70%, 50% 100%, 12% 70%, 5% 18%);
      filter: drop-shadow(0 0 25px #5ee0b566);
    }

    section { padding: 58px 24px; }

    .inner { max-width: 1100px; margin: auto; }

    h2 {
      margin: 0 0 10px;
      font-size: 2rem;
    }

    .section-copy {
      margin: 0 0 28px;
      color: var(--muted);
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .card {
      padding: 24px;
      border: 1px solid var(--border);
      border-radius: 16px;
      background: var(--panel);
    }

    .card h3 { margin: 10px 0 8px; }
    .card p { color: var(--muted); }
    .icon { font-size: 1.8rem; }

    .price {
      color: var(--accent);
      font-size: 1.45rem;
      font-weight: 800;
    }

    .price small {
      color: var(--muted);
      font-size: .85rem;
      font-weight: 400;
    }

    .notice {
      margin-top: 18px;
      color: var(--muted);
      font-size: .9rem;
    }

    .contact {
      text-align: center;
      background: #101a2b;
    }

    footer {
      padding: 24px;
      color: var(--muted);
      text-align: center;
      font-size: .9rem;
    }

    /* Einfacher automatischer Antwort-Bot */
    .chat-toggle {
      position: fixed;
      right: 22px;
      bottom: 22px;
      z-index: 2;
      padding: 14px 18px;
      border: 0;
      border-radius: 999px;
      background: var(--accent);
      color: #081610;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 30px #0007;
    }

    .chat {
      position: fixed;
      right: 22px;
      bottom: 82px;
      z-index: 2;
      width: min(360px, calc(100vw - 32px));
      height: 430px;
      display: none;
      flex-direction: column;
      overflow: hidden;
      border: 1px solid var(--border);
      border-radius: 16px;
      background: var(--panel);
      box-shadow: 0 12px 40px #0009;
    }

    .chat.open { display: flex; }
    .chat-header { padding: 14px 16px; background: #1a2a40; font-weight: 750; }
    .chat-messages { flex: 1; overflow-y: auto; padding: 14px; }

    .message {
      max-width: 90%;
      margin: 8px 0;
      padding: 10px 12px;
      border-radius: 12px;
      background: #223149;
      white-space: pre-wrap;
    }

    .message.user {
      margin-left: auto;
      background: #17483d;
    }

    .chat-form {
      display: flex;
      gap: 8px;
      padding: 12px;
      border-top: 1px solid var(--border);
    }

    .chat-form input {
      min-width: 0;
      flex: 1;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--bg);
      color: var(--text);
    }

    .chat-form button {
      padding: 0 14px;
      border: 0;
      border-radius: 8px;
      background: var(--accent);
      color: #081610;
      font-weight: 800;
      cursor: pointer;
    }

    @media (max-width: 700px) {
      header { align-items: flex-start; flex-direction: column; }
      nav { gap: 14px; }
      .hero { grid-template-columns: 1fr; padding-top: 45px; }
      .visual { min-height: 220px; }
      .cards { grid-template-columns: 1fr; }
    }
  </style>
</head>

<body>
  <header>
    <a class="logo" href="#">Safe<span>Webmaster</span></a>
    <nav aria-label="Hauptnavigation">
      <a href="#leistungen">Leistungen</a>
      <a href="#ki">KI-Angebote</a>
      <a href="#kontakt">Kontakt</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <span class="tag">Sicherheit, Wartung &amp; KI</span>
        <h1>Deine Website.<br><span>Sicherer und smarter.</span></h1>
        <p class="intro">
          Unterstützung für einen sicheren Webauftritt – ergänzt durch praktische
          KI-Lösungen für deinen Arbeitsalltag.
        </p>
        <a class="button" href="#kontakt">Angebot anfragen</a>
      </div>

      <div class="visual" aria-label="Sicherheitsschild">
        <div class="shield" aria-hidden="true">✓</div>
      </div>
    </section>

    <section id="leistungen">
      <div class="inner">
        <h2>Website-Leistungen</h2>
        <p class="section-copy">Beispielangebote für Pflege und Sicherheit deiner Website.</p>

        <div class="cards">
          <article class="card">
            <div class="icon" aria-hidden="true">🔍</div>
            <h3>Sicherheitscheck</h3>
            <p>Grundlegende Prüfung deiner Website mit konkreten Empfehlungen.</p>
            <div class="price">ab 49 €</div>
          </article>

          <article class="card">
            <div class="icon" aria-hidden="true">🔄</div>
            <h3>Wartung</h3>
            <p>Updates und technische Pflege für einen zuverlässigen Betrieb.</p>
            <div class="price">ab 39 € <small>/ Monat</small></div>
          </article>

          <article class="card">
            <div class="icon" aria-hidden="true">💾</div>
            <h3>Backup-Einrichtung</h3>
            <p>Einrichtung einer regelmäßigen Sicherung deiner Website.</p>
            <div class="price">ab 29 €</div>
          </article>
        </div>
      </div>
    </section>

    <section id="ki">
      <div class="inner">
        <h2>KI-Angebote</h2>
        <p class="section-copy">Beispielpreise – Umfang und endgültiger Preis werden individuell abgestimmt.</p>

        <div class="cards">
          <article class="card">
            <div class="icon" aria-hidden="true">✍️</div>
            <h3>KI-Texthelfer</h3>
            <p>Unterstützung bei Entwürfen für Website-Texte, Produktbeschreibungen und Beiträge.</p>
            <div class="price">ab 29 € <small>/ Auftrag</small></div>
          </article>

          <article class="card">
            <div class="icon" aria-hidden="true">💬</div>
            <h3>Website-Chatbot</h3>
            <p>Einrichtung eines einfachen Chatbots mit Antworten auf häufige Fragen.</p>
            <div class="price">ab 99 €</div>
          </article>

          <article class="card">
            <div class="icon" aria-hidden="true">⚙️</div>
            <h3>KI-Automatisierung</h3>
            <p>Beratung und Einrichtung einfacher KI-gestützter Arbeitsabläufe.</p>
            <div class="price">ab 79 € <small>/ Auftrag</small></div>
          </article>
        </div>

        <p class="notice">Alle genannten Preise sind Platzhalter. Bitte vor Veröffentlichung an dein tatsächliches Angebot anpassen.</p>
      </div>
    </section>

    <section class="contact" id="kontakt">
      <div class="inner">
        <h2>Fragen oder Interesse?</h2>
        <p class="section-copy">Schreib uns direkt eine E-Mail.</p>
        <a class="button" href="mailto:safewebmaster@proton.me">safewebmaster@proton.me</a>
      </div>
    </section>
  </main>

  <footer>
    © 2026 SafeWebmaster · Preise sind Beispielpreise ·
    Impressum und Datenschutz vor Veröffentlichung ergänzen
  </footer>

  <div class="chat" id="chat" aria-label="SafeWebmaster-Chatbot">
    <div class="chat-header">SafeWebmaster-Bot</div>
    <div class="chat-messages" id="messages" aria-live="polite">
      <div class="message">Hallo! Ich beantworte Fragen zu unseren Angeboten. Schreib zum Beispiel „Preise“, „KI“ oder „Kontakt“.</div>
    </div>
    <form class="chat-form" id="chatForm">
      <input id="chatInput" type="text" placeholder="Deine Nachricht…" autocomplete="off" aria-label="Nachricht">
      <button type="submit">Senden</button>
    </form>
  </div>

  <button class="chat-toggle" id="chatToggle" type="button" aria-expanded="false">
    Chat öffnen
  </button>

  <script>
    const chat = document.getElementById("chat");
    const toggle = document.getElementById("chatToggle");
    const form = document.getElementById("chatForm");
    const input = document.getElementById("chatInput");
    const messages = document.getElementById("messages");

    toggle.addEventListener("click", () => {
      const isOpen = chat.classList.toggle("open");
      toggle.setAttribute("aria-expanded", String(isOpen));
      toggle.textContent = isOpen ? "Chat schließen" : "Chat öffnen";
      if (isOpen) input.focus();
    });

    function addMessage(text, className = "") {
      const message = document.createElement("div");
      message.className = "message " + className;
      message.textContent = text;
      messages.appendChild(message);
      messages.scrollTop = messages.scrollHeight;
    }

    function getReply(text) {
      const query = text.toLowerCase();

      if (query.includes("preis") || query.includes("kosten")) {
        return "Beispielpreise: Sicherheitscheck ab 49 €, Wartung ab 39 € pro Monat und Chatbot ab 99 €. Für ein individuelles Angebot schreib an safewebmaster@proton.me.";
      }

      if (query.includes("ki") || query.includes("chatbot") || query.includes("bot")) {
        return "Wir bieten KI-Textunterstützung ab 29 € pro Auftrag, Website-Chatbots ab 99 € und KI-Automatisierung ab 79 € pro Auftrag an.";
      }

      if (query.includes("kontakt") || query.includes("email") || query.includes("e-mail")) {
        return "Du erreichst uns unter safewebmaster@proton.me.";
      }

      if (query.includes("sicherheit") || query.includes("wartung") || query.includes("backup")) {
        return "Wir bieten Sicherheitschecks, Website-Wartung und Backup-Einrichtung an. Die Beispielpreise stehen im Abschnitt „Website-Leistungen“.";
      }

      return "Danke für deine Nachricht! Für eine persönliche Antwort schreib bitte an safewebmaster@proton.me.";
    }

    form.addEventListener("submit", (event) => {
      event.preventDefault();

      const text = input.value.trim();
      if (!text) return;

      addMessage(text, "user");
      input.value = "";

      window.setTimeout(() => addMessage(getReply(text)), 300);
    });
  </script>
</body>
</html>
``` index.html
Website SafeWebMaster
