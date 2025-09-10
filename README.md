<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Divyanshu Bajaj — Resume</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <!-- No SEO/meta cards as requested -->

  <style>
    /* ============ Design Tokens ============ */
    :root{
      --bg:#0b0d12;
      --panel:#0f1218;
      --muted:#b7c0d1;
      --text:#e6ebf5;
      --subtle:#95a1b5;
      --border: #1a2030;
      --accent:#4f7cff;         /* TODO: change accent color if you like */
      --accent-rgb:79,124,255;

      --shadow: 0 8px 24px rgba(0,0,0,.25), 0 2px 6px rgba(0,0,0,.2);

      --fs-xs:12.5px;
      --fs-sm:14px;
      --fs-base:16px;
      --fs-h2:20px;
      --fs-h1:28px;
      --radius:16px;
      --chip-r:999px;
      --gap:22px;
    }

    /* Respect reduced motion */
    @media (prefers-reduced-motion: reduce){
      *{animation:none !important; transition:none !important;}
    }

    /* ============ Base ============ */
    html,body{height:100%;}
    body{
      margin:0;
      background: radial-gradient(1500px 900px at 20% -10%, #15203a 0%, transparent 60%),
                  radial-gradient(1400px 900px at 120% -10%, #1b1631 0%, transparent 55%),
                  var(--bg);
      color:var(--text);
      font: 400 var(--fs-base) ui-sans-serif, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }
    a{
      color:var(--text);
      text-decoration:none;
      background-image: linear-gradient(currentColor,currentColor);
      background-size: 0 1px;
      background-position: 0 100%;
      background-repeat: no-repeat;
      transition: background-size .18s ease, color .18s ease;
    }
    a:hover, a:focus-visible{ background-size: 100% 1px; color:#fff; outline:none; }

    img{max-width:100%; display:block;}

    /* ============ Wrapper/Layout ============ */
    .skip { position:absolute; left:-9999px; top:auto; width:1px; height:1px; overflow:hidden; }
    .skip:focus{ left:12px; top:12px; width:auto; height:auto; padding:8px 12px; background:#000; color:#fff; border-radius:8px; z-index:9999;}

    .wrapper{ max-width:1040px; width:92vw; margin:28px auto 56px; }

    header.site{
      display:flex; align-items:center; justify-content:space-between;
      padding:18px 22px; border:1px solid var(--border); background:linear-gradient(180deg, #111726 0%, #0d1017 100%);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      position:sticky; top:16px; z-index:10;
      backdrop-filter: blur(3px);
    }
    .brand{
      display:flex; align-items:center; gap:14px;
    }
    .avatar{
      width:44px; height:44px; border-radius:50%; background:#1c2334; border:1px solid var(--border);
      display:grid; place-items:center; color:#9fb2ff; font-weight:700; letter-spacing:.5px;
    }
    h1{ font-size:var(--fs-h1); margin:0; letter-spacing:.2px; }
    .tag{ color:var(--subtle); font-size:var(--fs-sm); margin-top:2px; }

    nav a{font-size:var(--fs-sm); margin-left:18px;}
    nav a:hover{color:#fff;}

    .grid{
      margin-top:24px;
      display:grid; grid-template-columns: 280px 1fr; gap:24px;
    }

    /* ============ Sidebar ============ */
    .sidebar{
      position:relative;
      display:flex; flex-direction:column; gap: var(--gap);
      height:max-content;
    }
    .card{
      background: linear-gradient(180deg, #0f1422 0%, #0b0f1a 100%);
      border:1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:18px 20px;
      transition: transform .18s ease, box-shadow .18s ease, border-color .18s ease;
    }
    .card:hover, .card:focus-within{
      transform: translateY(-2px);
      box-shadow: 0 14px 30px rgba(0,0,0,.28), 0 3px 10px rgba(0,0,0,.22);
      border-color: rgba(79,124,255,.45);
    }
    .card h2{
      margin:0 0 12px; font-size:var(--fs-h2); letter-spacing:.3px;
      display:flex; align-items:center; gap:10px;
    }
    .muted{ color:var(--muted); }

    .list{
      display:grid; gap:8px; padding:0; margin:0; list-style:none;
    }
    .list li{ line-height:1.45; }

    .chip{
      display:inline-flex; align-items:center; gap:8px;
      padding:6px 10px; border-radius: var(--chip-r);
      border:1px solid #1e2740; background: #0d1220;
      color:#cbd6f6; font-size: var(--fs-sm); margin:6px 6px 0 0;
      transition: background-color .15s ease, border-color .15s ease, transform .15s ease;
      user-select:none; cursor:default;
    }
    .chip:hover{ background: rgba(var(--accent-rgb), .08); border-color: rgba(var(--accent-rgb), .35); transform: translateY(-1px); }

    .icon{ width:16px; height:16px; display:inline-block; vertical-align:middle; }

    .kv{
      display:grid; grid-template-columns: 22px 1fr; gap:10px; align-items:center;
      padding:8px 0;
    }
    .kv + .kv{ border-top:1px dashed #1a2238; }

    /* ============ Main ============ */
    .main{ display:flex; flex-direction:column; gap: var(--gap); }

    .role{
      display:flex; justify-content:space-between; gap:14px; align-items:flex-start;
    }
    .role h3{ margin:0 0 6px; font-size:18px; letter-spacing:.2px; }
    .role .meta{ color:var(--subtle); font-size:var(--fs-sm); }
    .bullets{ margin:10px 0 0 0; padding-left:18px; }
    .bullets li{ margin:6px 0; }

    .badge{
      display:inline-flex; align-items:center; gap:8px;
      font-size:var(--fs-xs); border:1px solid #213058; background:#0c1427; color:#bcd0ff;
      border-radius: 999px; padding:4px 8px; margin-left:8px;
    }

    /* ============ Persona Band ============ */
    .persona{
      margin-top:28px;
      padding:22px;
      border:1px solid var(--border);
      border-radius: var(--radius);
      background: linear-gradient(180deg, #10182a 0%, #0d111b 100%);
      box-shadow: var(--shadow);
    }
    .persona-grid{
      display:grid; grid-template-columns: 1.2fr 1fr; gap:24px; align-items:start;
    }
    .traits{ display:flex; flex-wrap:wrap; gap:8px; margin-top:12px; }
    .trait{ border:1px dashed #2a3350; padding:6px 10px; border-radius:999px; color:#c7d6ff; font-size:var(--fs-sm); background:#0c1220; }
    .gallery{
      display:grid; grid-template-columns: repeat(3, 1fr); gap:10px; margin-top:10px;
    }
    .tile{
      position:relative; border-radius:12px; overflow:hidden; border:1px solid #1a2238; cursor:pointer;
      transition: transform .18s ease, box-shadow .18s ease, border-color .18s ease;
      aspect-ratio:1/1; background:#0d1220;
    }
    .tile:hover{ transform: translateY(-2px); border-color: rgba(var(--accent-rgb), .45); box-shadow: 0 10px 24px rgba(0,0,0,.25); }
    .tile img{ width:100%; height:100%; object-fit:cover; }
    .tile .caption{
      position:absolute; left:0; right:0; bottom:0; padding:6px 10px; font-size:var(--fs-sm);
      background: linear-gradient(180deg, transparent, rgba(0,0,0,.7));
    }

    /* Lightbox */
    .lightbox{
      position:fixed; inset:0; background:rgba(6,8,12,.85); display:none; align-items:center; justify-content:center; z-index:999;
    }
    .lightbox.open{ display:flex; }
    .lightbox img{ max-width:92vw; max-height:88vh; border-radius:12px; border:1px solid #2a3350; box-shadow: var(--shadow); }
    .lightbox .close{
      position:absolute; top:18px; right:22px; border:1px solid #2a3350; background:#0e1527; color:#c9d5ff;
      border-radius:999px; padding:8px 12px; cursor:pointer; font-size:var(--fs-sm);
    }

    /* ============ Footer ============ */
    footer{
      margin:32px auto 0; color:var(--subtle); font-size:var(--fs-sm); text-align:center;
    }

    /* ============ Micro-responsiveness ============ */
    @media (max-width: 1024px){
      .grid{ grid-template-columns: 240px 1fr; }
      :root{ --fs-base:15px; --fs-sm:13.5px; --fs-h2:19px; }
    }
    @media (max-width: 720px){
      .grid{ grid-template-columns: 1fr; }
      .persona-grid{ grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <a href="#main" class="skip">Skip to content</a>

  <div class="wrapper">
    <!-- ===== Header ===== -->
    <header class="site" role="banner" aria-label="Header">
      <div class="brand">
        <div class="avatar" aria-hidden="true">DB</div>
        <div>
          <h1>Divyanshu Bajaj</h1>
          <div class="tag">PGDM ’25 · Data & Product · Ex-SWE</div> <!-- TODO: edit tag -->
        </div>
      </div>
      <nav aria-label="Section navigation">
        <a href="#work-ex">Work Ex</a>
        <a href="#internships">Internships</a>
        <a href="#about">About</a>
        <a href="#interests">Interests</a>
      </nav>
    </header>

    <!-- ===== Two-column body ===== -->
    <div class="grid" id="main">
      <!-- ==== Sidebar ==== -->
      <aside class="sidebar" aria-label="Sidebar">
        <!-- Contact -->
        <section class="card" aria-labelledby="contact">
          <h2 id="contact">Contact</h2>
          <div class="kv">
            <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M2 6a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v.35l-10 5.71L2 6.35V6Zm0 2.74V18a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V8.74l-9.27 5.29a2 2 0 0 1-2.06 0L2 8.74Z"/></svg>
            <div><a href="mailto:you@email.com" id="emailLink">you@email.com</a></div> <!-- TODO -->
          </div>
          <div class="kv">
            <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M6.6 10.8a15.3 15.3 0 0 0 6.6 6.6l2.2-2.2a1 1 0 0 1 1-.25c1.1.36 2.3.55 3.6.55a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1C10.6 21 3 13.4 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.3.19 2.5.55 3.6a1 1 0 0 1-.25 1L6.6 10.8Z"/></svg>
            <div><a href="tel:+910000000000" id="phoneLink">+91-00000-00000</a></div> <!-- TODO -->
          </div>
          <div class="kv">
            <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M12 .5A11.5 11.5 0 1 0 23.5 12 11.51 11.51 0 0 0 12 .5ZM10.6 18V9.7H8.3V18Zm-1.2-9.4a1.3 1.3 0 1 1 1.3-1.3 1.3 1.3 0 0 1-1.3 1.3ZM19 18h-2.3v-4.4c0-1.1-.4-1.9-1.4-1.9s-1.1.7-1.3 1.3c-.1.2-.1.6-.1.9V18H11v-8.3h2.2v1.2c.3-.5 1.1-1.4 2.7-1.4 2 0 3.1 1.3 3.1 3.7Z"/></svg>
            <div><a href="https://www.linkedin.com/in/your-handle" target="_blank" rel="noreferrer">linkedin.com/in/your-handle</a></div> <!-- TODO -->
          </div>
          <div class="kv">
            <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M12 .5a11.5 11.5 0 1 0 11.5 11.5A11.51 11.51 0 0 0 12 .5Zm1.9 16.9c-2.8 0-4.5-1.6-4.5-4.1h2c0 1.5.8 2.3 2.5 2.3 1.3 0 2.1-.6 2.1-1.5s-.4-1.3-2.3-1.7c-3-.6-3.9-1.6-3.9-3.2s1.5-3 4-3c2.5 0 4 1.3 4.1 3.5h-2c-.1-1.4-.9-2-2.3-2-1.2 0-1.9.5-1.9 1.3s.5 1.2 2.4 1.6c2.9.6 3.8 1.6 3.8 3.3s-1.6 3.2-4 3.2Z"/></svg>
            <div><a href="https://your-portfolio-or-github" target="_blank" rel="noreferrer">github.com/your-handle</a></div> <!-- TODO -->
          </div>
        </section>

        <!-- Skills -->
        <section class="card" aria-labelledby="skills">
          <h2 id="skills">Skills</h2>
          <!-- TODO: edit skills -->
          <div>
            <span class="chip">Azure</span>
            <span class="chip">Power BI</span>
            <span class="chip">SQL</span>
            <span class="chip">Data Lakes</span>
            <span class="chip">ETL</span>
            <span class="chip">Dashboards</span>
            <span class="chip">OpenAI APIs</span>
            <span class="chip">Azure Key Vault</span>
            <span class="chip">LUIS</span>
            <span class="chip">OLAP</span>
          </div>
        </section>

        <!-- Strengths -->
        <section class="card" aria-labelledby="strengths">
          <h2 id="strengths">Strengths</h2>
          <!-- TODO: replace with your own list -->
          <ul class="list">
            <li>Structured problem-solving</li>
            <li>Data-driven decisioning</li>
            <li>Stakeholder management</li>
            <li>Ownership & bias for action</li>
            <li>Clear, crisp communication</li>
          </ul>
        </section>

        <!-- Education -->
        <section class="card" aria-labelledby="education">
          <h2 id="education">Education</h2>
          <!-- TODO: edit -->
          <ul class="list">
            <li><strong>MDI Gurgaon</strong> — PGDM ’25</li>
            <li><strong>Undergrad</strong> — B.Tech (Details)</li>
          </ul>
        </section>

        <!-- Certifications -->
        <section class="card" aria-labelledby="certs">
          <h2 id="certs">Certifications</h2>
          <!-- TODO: edit -->
          <ul class="list">
            <li>LinkedIn Learning — Product Management</li>
            <li>Business Dev: Strategic Planning</li>
          </ul>
        </section>

        <!-- POR -->
        <section class="card" aria-labelledby="por">
          <h2 id="por">Positions of Responsibility</h2>
          <!-- TODO: edit -->
          <ul class="list">
            <li>Alumni Relations Committee (AlCom)</li>
            <li>Sanskriti</li>
          </ul>
        </section>

        <!-- Achievements -->
        <section class="card" aria-labelledby="achievements">
          <h2 id="achievements">Achievements</h2>
          <!-- TODO: edit -->
          <ul class="list">
            <li>Axis Bank Moves — Campus Finalist</li>
          </ul>
        </section>
      </aside>

      <!-- ==== Main content ==== -->
      <main class="main" aria-label="Main content">
        <!-- Work Experience -->
        <section class="card" id="work-ex" aria-labelledby="workex">
          <h2 id="workex">Work Experience</h2>

          <!-- ROLE 1 -->
          <article class="role">
            <div>
              <h3>SNP Cloud <span class="badge">Software / Data</span></h3>
              <div class="meta">Software Engineer · Gurgaon · 2023–2024 <!-- TODO: dates --></div>
              <ul class="bullets">
                <!-- TODO: replace bullets with your resume lines -->
                <li>Built data pipelines on Azure (Data Lake + Key Vault), automating ingestion and validation; reduced manual ops by <strong>~70%</strong>.</li>
                <li>Shipped analytics dashboards in Power BI for leadership; improved reporting cadence from monthly to weekly.</li>
                <li>Integrated OpenAI/LUIS for internal tooling to speed up ticket triage and knowledge lookup.</li>
              </ul>
            </div>
          </article>

          <hr style="border:0;border-top:1px dashed #1a2238; margin:16px 0;">

          <!-- ROLE 2 (Optional / Example) -->
          <article class="role">
            <div>
              <h3>Company Name <span class="badge">Role</span></h3>
              <div class="meta">Title · City · YYYY–YYYY</div>
              <ul class="bullets">
                <li><!-- TODO: bullet --></li>
                <li><!-- TODO: bullet --></li>
                <li><!-- TODO: bullet --></li>
              </ul>
            </div>
          </article>
        </section>

        <!-- Internships -->
        <section class="card" id="internships" aria-labelledby="interns">
          <h2 id="interns">Internships</h2>

          <article class="role">
            <div>
              <h3>Impacting Lives Foundation <span class="badge">Product/Analytics</span></h3>
              <div class="meta">Intern · Remote/City · YYYY — YYYY <!-- TODO: dates --></div>
              <ul class="bullets">
                <li><!-- TODO: bullet from resume --></li>
                <li><!-- TODO: bullet from resume --></li>
                <li><!-- TODO: bullet from resume --></li>
              </ul>
            </div>
          </article>

            <hr style="border:0;border-top:1px dashed #1a2238; margin:16px 0;">

          <article class="role">
            <div>
              <h3>0to16 <span class="badge">Engineering</span></h3>
              <div class="meta">Intern · City · YYYY — YYYY</div>
              <ul class="bullets">
                <li><!-- TODO: bullet --></li>
                <li><!-- TODO: bullet --></li>
              </ul>
            </div>
          </article>

          <hr style="border:0;border-top:1px dashed #1a2238; margin:16px 0;">

          <article class="role">
            <div>
              <h3>Tour Management System <span class="badge">Project</span></h3>
              <div class="meta">Academic/Personal Project · YYYY</div>
              <ul class="bullets">
                <li><!-- TODO: bullet --></li>
                <li><!-- TODO: bullet --></li>
              </ul>
            </div>
          </article>
        </section>
      </main>
    </div>

    <!-- ===== Persona band: About + Interests ===== -->
    <section class="persona" id="about" aria-labelledby="aboutme">
      <div class="persona-grid">
        <div>
          <h2 id="aboutme">About Me & Personality</h2>
          <!-- TODO: Replace paragraph with your own short bio -->
          <p class="muted">
            I’m a PGDM ’25 candidate who enjoys building data-backed, user-first products. My sweet spot is where analytics meets delivery—
            turning open-ended problems into shipped features. Outside school, you’ll find me iterating side projects, playing football,
            or writing short notes on product strategy.
          </p>
          <div class="traits" aria-label="Personality traits">
            <!-- TODO: trait chips -->
            <span class="trait">Owner’s mindset</span>
            <span class="trait">First-principles</span>
            <span class="trait">Calm under pressure</span>
            <span class="trait">Storytelling</span>
            <span class="trait">Collaboration</span>
          </div>
        </div>

        <div id="interests">
          <h2>Interests (Gallery)</h2>
          <!-- TODO: Replace images with your own; keep square-ish for best look -->
          <div class="gallery">
            <figure class="tile" data-full="images/interest-football.jpg" aria-label="Football">
              <img src="images/interest-football.jpg" alt="Playing football">
              <figcaption class="caption">Football</figcaption>
            </figure>
            <figure class="tile" data-full="images/interest-music.jpg" aria-label="Music">
              <img src="images/interest-music.jpg" alt="Music and playlists">
              <figcaption class="caption">Music</figcaption>
            </figure>
            <figure class="tile" data-full="images/interest-writing.jpg" aria-label="Writing">
              <img src="images/interest-writing.jpg" alt="Writing">
              <figcaption class="caption">Writing</figcaption>
            </figure>
            <figure class="tile" data-full="images/interest-chess.jpg" aria-label="Chess">
              <img src="images/interest-chess.jpg" alt="Chess board">
              <figcaption class="caption">Chess</figcaption>
            </figure>
            <figure class="tile" data-full="images/interest-reading.jpg" aria-label="Reading">
              <img src="images/interest-reading.jpg" alt="Reading">
              <figcaption class="caption">Reading</figcaption>
            </figure>
            <figure class="tile" data-full="images/interest-travel.jpg" aria-label="Travel">
              <img src="images/interest-travel.jpg" alt="Travel">
              <figcaption class="caption">Travel</figcaption>
            </figure>
          </div>
        </div>
      </div>
    </section>

    <footer>
      Built with ♥ by Divyanshu — <a href="#top">Back to top</a>
    </footer>
  </div>

  <!-- ===== Lightbox & UX JS (vanilla) ===== -->
  <div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Image preview">
    <button class="close" aria-label="Close preview" id="lbClose">Esc ×</button>
    <img src="" alt="">
  </div>

  <script>
  // Copy-to-clipboard for email & phone
  (function(){
    function setupCopy(id){
      const el = document.getElementById(id);
      if(!el) return;
      el.addEventListener('click', function(e){
        const text = el.textContent.trim();
        try{
          navigator.clipboard.writeText(text);
          const bubble = document.createElement('span');
          bubble.textContent = 'Copied!';
          bubble.style.position = 'fixed';
          bubble.style.bottom = '18px';
          bubble.style.left = '50%';
          bubble.style.transform = 'translateX(-50%)';
          bubble.style.padding = '8px 12px';
          bubble.style.border = '1px solid #2a3350';
          bubble.style.background = '#0e1527';
          bubble.style.color = '#c9d5ff';
          bubble.style.borderRadius = '999px';
          bubble.style.zIndex = '1000';
          document.body.appendChild(bubble);
          setTimeout(()=> bubble.remove(), 900);
        }catch(err){}
        e.preventDefault(); // keep user on page
      });
    }
    setupCopy('emailLink');
    setupCopy('phoneLink');
  })();

  // Simple lightbox for interests gallery
  (function(){
    const lb = document.getElementById('lightbox');
    const lbImg = lb.querySelector('img');
    const lbClose = document.getElementById('lbClose');

    function open(src, alt){
      lbImg.src = src;
      lbImg.alt = alt || '';
      lb.classList.add('open');
      document.body.style.overflow = 'hidden';
    }
    function close(){
      lb.classList.remove('open');
      lbImg.src = '';
      document.body.style.overflow = '';
    }

    document.addEventListener('click', (e)=>{
      const tile = e.target.closest('.tile');
      if(tile){
        open(tile.dataset.full || tile.querySelector('img').src, tile.getAttribute('aria-label') || '');
      }
    });
    lb.addEventListener('click', (e)=>{ if(e.target === lb) close(); });
    lbClose.addEventListener('click', close);
    document.addEventListener('keydown', (e)=>{ if(e.key === 'Escape') close(); });
  })();
  </script>
</body>
</html>

