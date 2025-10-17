# himansh-yad
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Himansh — Mini Portfolio</title>

  <!-- Meta for nice sharing (optional) -->
  <meta name="description" content="Mini one-page portfolio — projects, about, contact. Built with HTML/CSS/JS." />

  <style>
    /* ---------- Root / Theme variables ---------- */
    :root{
      --bg: #0f1724;
      --card: #0b1220;
      --muted: #98a0b3;
      --accent: #7c5cff;
      --accent-2: #00c2ff;
      --text: #e6eef8;
      --glass: rgba(255,255,255,0.04);
      --radius: 14px;
      --maxw: 1100px;
    }
    /* Light theme overrides (applied by .light on body) */
    body.light{
      --bg: #f6f8fc;
      --card: #ffffff;
      --muted: #5b6b82;
      --accent: #6b46ff;
      --accent-2: #0ea5ff;
      --text: #0b1220;
      --glass: rgba(11,18,32,0.04);
    }

    /* ---------- Base reset ---------- */
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(1200px 600px at 10% 10%, rgba(124,92,255,0.08), transparent),
                  radial-gradient(900px 400px at 90% 90%, rgba(0,194,255,0.04), transparent),
                  var(--bg);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding:32px 20px;
      display:flex;
      justify-content:center;
    }

    /* ---------- Page container ---------- */
    .wrap{
      width:100%;
      max-width:var(--maxw);
    }

    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
      margin-bottom:28px;
    }
    .brand{
      display:flex;
      gap:12px;
      align-items:center;
      text-decoration:none;
      color:inherit;
    }
    .logo{
      width:48px;
      height:48px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--accent),var(--accent-2));
      box-shadow:0 6px 18px rgba(0,0,0,0.35);
      display:flex;
      align-items:center;
      justify-content:center;
      font-weight:700;
      font-size:18px;
      color:white;
    }
    nav{display:flex;gap:12px;align-items:center}
    nav a{
      color:var(--muted);
      text-decoration:none;
      padding:8px 10px;
      border-radius:10px;
      font-size:14px;
    }
    nav a:hover{color:var(--text); background:var(--glass)}

    .btn {
      display:inline-flex;
      gap:8px;
      align-items:center;
      padding:10px 14px;
      background:linear-gradient(90deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));
      border-radius:12px;
      border:1px solid rgba(255,255,255,0.04);
      cursor:pointer;
      color:var(--text);
      font-weight:600;
      letter-spacing:0.2px;
    }

    /* ---------- Hero ---------- */
    .hero{
      display:grid;
      grid-template-columns: 1fr 360px;
      gap:28px;
      align-items:center;
      margin-bottom:28px;
    }
    @media (max-width:860px){
      .hero{grid-template-columns:1fr; padding-bottom:12px}
    }

    .card{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:var(--radius);
      padding:22px;
      box-shadow: 0 8px 30px rgba(2,6,23,0.6);
      border: 1px solid rgba(255,255,255,0.03);
    }

    .intro h1{
      margin:0 0 8px 0;
      font-size:28px;
      letter-spacing:-0.6px;
    }
    .intro p{margin:0;color:var(--muted)}

    .avatar{
      width:100%;
      height:100%;
      min-height:240px;
      display:flex;
      align-items:center;
      justify-content:center;
      border-radius:12px;
      overflow:hidden;
      position:relative;
      background:
        radial-gradient(circle at 20% 20%, rgba(124,92,255,0.15), transparent 10%),
        linear-gradient(180deg, rgba(11,18,32,0.6), rgba(11,18,32,0.2));
      color:var(--text);
    }
    .avatar .big{
      font-size:64px;
      font-weight:800;
      opacity:0.98;
      filter:drop-shadow(0 10px 30px rgba(0,0,0,0.5));
    }
    .avatar small{position:absolute; bottom:12px; left:12px; color:var(--muted)}

    /* ---------- Projects ---------- */
    .projects{
      display:grid;
      grid-template-columns: repeat(3,1fr);
      gap:16px;
      margin-bottom:28px;
    }
    @media (max-width:980px){ .projects{grid-template-columns:repeat(2,1fr)} }
    @media (max-width:640px){ .projects{grid-template-columns:1fr} }

    .proj{
      background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
      padding:16px;
      border-radius:12px;
      min-height:120px;
      display:flex;
      flex-direction:column;
      gap:10px;
      border:1px solid rgba(255,255,255,0.03);
    }
    .proj h3{margin:0;font-size:16px}
    .proj p{margin:0;color:var(--muted);font-size:13px;flex:1}
    .chip{display:inline-block;padding:6px 10px;border-radius:999px;font-size:12px;background:rgba(0,0,0,0.12); color:var(--muted)}

    /* ---------- Contact ---------- */
    .contact-grid{
      display:grid;
      grid-template-columns:1fr 360px;
      gap:18px;
    }
    @media (max-width:860px){ .contact-grid{grid-template-columns:1fr} }

    form label{display:block;font-size:13px;margin-bottom:6px;color:var(--muted)}
    form input, form textarea{
      width:100%;
      padding:10px 12px;
      border-radius:10px;
      border:1px solid rgba(255,255,255,0.04);
      background:transparent;
      color:var(--text);
      outline:none;
      resize:vertical;
    }
    form textarea{min-height:120px}
    .muted-small{font-size:13px;color:var(--muted)}

    /* ---------- Footer ---------- */
    footer{
      margin-top:22px;
      display:flex;
      justify-content:space-between;
      gap:12px;
      align-items:center;
      color:var(--muted);
      font-size:13px;
    }

    /* ---------- subtle interactive styles ---------- */
    .hover-raise{transition:transform .18s ease, box-shadow .18s ease}
    .hover-raise:hover{transform:translateY(-6px)}

    /* small success message */
    .toast{
      position:fixed;
      right:20px;
      bottom:20px;
      padding:12px 16px;
      border-radius:12px;
      background:linear-gradient(90deg,var(--accent),var(--accent-2));
      color:white;
      font-weight:600;
      box-shadow:0 10px 30px rgba(0,0,0,0.4);
      transform:translateY(12px);
      opacity:0;
      pointer-events:none;
      transition:all .28s ease;
    }
    .toast.show{opacity:1; transform:translateY(0); pointer-events:auto}

    /* small utility */
    .flex{display:flex;gap:12px;align-items:center}
    .spaced{display:flex;justify-content:space-between;align-items:center}
    .center{display:flex;align-items:center;justify-content:center}
  </style>
</head>
<body>
  <div class="wrap">

    <header>
      <a class="brand" href="#hero" onclick="scrollToId('hero')">
        <div class="logo">HY</div>
        <div>
          <div style="font-weight:700">Himansh Yadav</div>
          <div style="font-size:12px;color:var(--muted)">student • aspiring AI engineer</div>
        </div>
      </a>

      <nav>
        <a href="#projects" onclick="scrollToId('projects')">Projects</a>
        <a href="#about" onclick="scrollToId('about')">About</a>
        <a href="#contact" onclick="scrollToId('contact')">Contact</a>
        <button class="btn" id="themeBtn" title="Toggle theme">🌙</button>
      </nav>
    </header>

    <!-- HERO -->
    <section id="hero" class="hero">
      <div class="card intro">
        <h1>Hello — I'm <span id="myName">Himansh</span> 👋</h1>
        <p>I'm a student from Malad East learning programming and dreaming of building intelligent systems. I like animation, travel, and building small projects that solve problems.</p>

        <div style="height:18px"></div>

        <div class="flex">
          <button class="btn" onclick="scrollToId('projects')">See Projects</button>
          <a class="btn" href="#contact" onclick="scrollToId('contact')">Hire / Collaborate</a>
        </div>

        <div style="height:18px"></div>

        <div class="card" style="display:flex;gap:12px;align-items:center">
          <div style="flex:1">
            <div style="font-size:13px;color:var(--muted)">Location</div>
            <div style="font-weight:700">Malad East, Mumbai</div>
          </div>

          <div style="flex:1">
            <div style="font-size:13px;color:var(--muted)">Goal</div>
            <div style="font-weight:700">Crack JEE • Build AI projects</div>
          </div>
        </div>
      </div>

      <aside class="card avatar">
        <div style="text-align:center">
          <div class="big">HY</div>
          <small>Design • Code • Travel</small>
        </div>
      </aside>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
      <div style="display:flex;justify-content:space-between;align-items:end;margin-bottom:12px">
        <div>
          <h2 style="margin:0">Selected Projects</h2>
          <div class="muted-small">Small experiments & practice builds</div>
        </div>
        <div class="muted-small">Tip: click a project and edit its text</div>
      </div>

      <div class="projects">
        <article class="proj hover-raise" tabindex="0">
          <h3>1) Pyramid Name Printer (C++)</h3>
          <p>A console program that prints your name in a pyramid pattern — good for loops practice.</p>
          <div style="margin-top:8px">
            <span class="chip">C++</span>
            <span class="chip">Loops</span>
            <span class="chip">Practice</span>
          </div>
        </article>

        <article class="proj hover-raise" tabindex="0">
          <h3>2) Bouncing Ball GIF</h3>
          <p>Simple frame-by-frame animation exported as GIF — made in Krita (open-source).</p>
          <div style="margin-top:8px">
            <span class="chip">Animation</span>
            <span class="chip">Krita</span>
          </div>
        </article>

        <article class="proj hover-raise" tabindex="0">
          <h3>3) Mini Portfolio (this page)</h3>
          <p>A single-file HTML/CSS/JS page you can edit and host anywhere. Responsive + theme toggle.</p>
          <div style="margin-top:8px">
            <span class="chip">HTML</span>
            <span class="chip">CSS</span>
            <span class="chip">JS</span>
          </div>
        </article>
      </div>
    </section>

    <!-- ABOUT + CONTACT -->
    <section style="margin-top:22px" class="contact-grid">
      <div id="about" class="card">
        <h3 style="margin-top:0">About me</h3>
        <p class="muted-small">
          I'm a student currently learning programming (C++) and animation. My goal is to crack JEE Advanced and become a remote/freelance software engineer focused on AI.
        </p>

        <div style="height:12px"></div>

        <div style="display:flex;gap:12px;flex-wrap:wrap">
          <div class="chip">Learning: C++</div>
          <div class="chip">Interest: AI</div>
          <div class="chip">Hobby: Travel</div>
          <div class="chip">Tool: Photopea</div>
        </div>

        <div style="height:12px"></div>

        <div style="font-size:13px;color:var(--muted)">
          Quick edits: open this HTML file and change the text inside <code>&lt;h1&gt;</code>, project cards, or contact mail link.
        </div>
      </div>

      <div id="contact" class="card">
        <h3 style="margin-top:0">Contact</h3>
        <p class="muted-small">Send a quick message — this form validates locally and will open your email client if you use the "Send via email" action.</p>

        <form id="contactForm" onsubmit="return handleSubmit(event)">
          <div style="margin-bottom:10px">
            <label for="name">Your name</label>
            <input id="name" name="name" placeholder="Himansh" required />
          </div>

          <div style="margin-bottom:10px">
            <label for="email">Your email</label>
            <input id="email" name="email" placeholder="you@example.com" type="email" required />
          </div>

          <div style="margin-bottom:10px">
            <label for="message">Message</label>
            <textarea id="message" name="message" placeholder="Hi! I liked your projects..." required></textarea>
          </div>

          <div style="display:flex;gap:10px;align-items:center">
            <button class="btn" type="submit">Send (open mail)</button>
            <button type="button" class="btn" onclick="saveDraft()">Save draft</button>
            <div style="flex:1" />
            <span class="muted-small">Or email directly: <a href="mailto:himansh@example.com" style="color:var(--accent);text-decoration:none">himansh@example.com</a></span>
          </div>
        </form>
      </div>
    </section>

    <footer>
      <div>Made with ❤️ • Edit this file and make it yours</div>
      <div class="muted-small">Last updated: <strong id="updatedAt"></strong></div>
    </footer>

  </div>

  <div id="toast" class="toast">Saved to local storage</div>

  <script>
    /* ---------- Utilities ---------- */
    function scrollToId(id){
      const el = document.getElementById(id);
      if(!el) return;
      el.scrollIntoView({behavior:'smooth', block:'start'});
    }

    /* ---------- Theme toggle ---------- */
    const themeBtn = document.getElementById('themeBtn');
    // load saved theme or prefer dark
    const savedTheme = localStorage.getItem('theme') || (window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark');
    if(savedTheme === 'light') document.body.classList.add('light');

    function updateThemeButton(){
      themeBtn.textContent = document.body.classList.contains('light') ? '☀️' : '🌙';
    }
    updateThemeButton();

    themeBtn.addEventListener('click', ()=>{
      document.body.classList.toggle('light');
      localStorage.setItem('theme', document.body.classList.contains('light') ? 'light' : 'dark');
      updateThemeButton();
    });

    /* ---------- Simple contact form handling ---------- */
    const form = document.getElementById('contactForm');
    const toast = document.getElementById('toast');

    function showToast(msg, timeout=2000){
      toast.textContent = msg;
      toast.classList.add('show');
      clearTimeout(toast.hideTimeout);
      toast.hideTimeout = setTimeout(()=>{ toast.classList.remove('show') }, timeout);
    }

    function saveDraft(){
      const data = {
        name: form.name.value,
        email: form.email.value,
        message: form.message.value
      };
      localStorage.setItem('contactDraft', JSON.stringify(data));
      showToast('Draft saved locally');
    }

    // Try load draft if present
    (function loadDraft(){
      const raw = localStorage.getItem('contactDraft');
      if(raw){
        try{
          const d = JSON.parse(raw);
          if(d.name) form.name.value = d.name;
          if(d.email) form.email.value = d.email;
          if(d.message) form.message.value = d.message;
          showToast('Draft loaded');
        }catch(e){}
      }
    })();

    // On submit: validate (browser does this too), then open mailto with encoded body
    function handleSubmit(e){
      e.preventDefault();
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const message = form.message.value.trim();
      if(!name || !email || !message){ showToast('Please fill all fields'); return false; }

      const subject = encodeURIComponent('Portfolio message from ' + name);
      const body = encodeURIComponent("Name: " + name + "\\nEmail: " + email + "\\n\\nMessage:\\n" + message);
      // mailto will open user's email client (if available)
      window.location.href = `mailto:himansh@example.com?subject=${subject}&body=${body}`;
      showToast('Opening email client...');
      return false;
    }

    /* ---------- Small dynamic content ---------- */
    document.getElementById('updatedAt').textContent = new Date().toLocaleString();

    /* ---------- Accessibility: keyboard focus for project cards ---------- */
    document.querySelectorAll('.proj').forEach(card=>{
      card.addEventListener('keydown', (e)=>{
        if(e.key === 'Enter') card.click();
      });
      card.addEventListener('click', ()=>{
        // simple inline edit prompt to make it interactive
        const title = card.querySelector('h3');
        const newTitle = prompt('Edit project title (leave empty to keep):', title.textContent);
        if(newTitle && newTitle.trim() !== '') title.textContent = newTitle.trim();
      });
    });

    /* ---------- Small tip: let user change displayed name quickly ---------- */
    (function nameQuickEdit(){
      const myNameEl = document.getElementById('myName');
      myNameEl.style.textDecoration = 'underline dotted';
      myNameEl.style.cursor = 'pointer';
      myNameEl.title = 'Click to edit name';
      myNameEl.addEventListener('click', ()=>{
        const newName = prompt('Enter display name:', myNameEl.textContent);
        if(newName && newName.trim()) {
          myNameEl.textContent = newName.trim();
          showToast('Name updated');
        }
      });
    })();

  </script>
</body>
</html>
