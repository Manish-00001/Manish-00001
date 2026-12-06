<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Manish | AI / ML Engineer Portfolio</title>
<meta name="description" content="Portfolio of Manish, an aspiring AI/ML engineer building deep learning and machine learning applications.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#070b17; --bg2:#0c1226; --card:#101831; --line:rgba(255,255,255,.08);
  --text:#e8ecf8; --muted:#97a1bd; --c1:#00d4ff; --c2:#7b2fff; --c3:#090979;
  --grad:linear-gradient(135deg,#00d4ff 0%,#7b2fff 100%);
  --radius:18px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{font-family:'Inter',system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.65;overflow-x:hidden}
a{color:inherit;text-decoration:none}
img{max-width:100%;display:block}
.container{width:min(1120px,92%);margin-inline:auto}
section{padding:96px 0;position:relative}
.eyebrow{font-family:'JetBrains Mono',monospace;color:var(--c1);font-size:.85rem;letter-spacing:.12em;text-transform:uppercase;margin-bottom:10px}
h2{font-size:clamp(1.9rem,4vw,2.6rem);font-weight:800;letter-spacing:-.02em;margin-bottom:12px}
.lead{color:var(--muted);max-width:620px;margin-bottom:44px}
.grad-text{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}

/* background glow */
.glow{position:absolute;border-radius:50%;filter:blur(110px);opacity:.35;pointer-events:none;z-index:0}
.glow.a{width:420px;height:420px;background:var(--c2);top:-80px;right:-120px}
.glow.b{width:360px;height:360px;background:var(--c1);bottom:-100px;left:-120px;opacity:.22}

/* nav */
nav{position:fixed;inset:0 0 auto 0;z-index:50;backdrop-filter:blur(14px);background:rgba(7,11,23,.72);border-bottom:1px solid var(--line)}
.nav-in{display:flex;align-items:center;justify-content:space-between;height:68px}
.logo{font-weight:800;font-size:1.25rem;letter-spacing:-.02em}
.logo span{color:var(--c1)}
.links{display:flex;gap:28px;align-items:center}
.links a{color:var(--muted);font-size:.93rem;font-weight:500;transition:.2s}
.links a:hover{color:#fff}
.btn{display:inline-flex;align-items:center;gap:8px;padding:12px 22px;border-radius:12px;font-weight:600;font-size:.95rem;border:1px solid transparent;transition:.25s;cursor:pointer}
.btn.primary{background:var(--grad);color:#fff;box-shadow:0 10px 30px -10px rgba(123,47,255,.7)}
.btn.primary:hover{transform:translateY(-2px);box-shadow:0 16px 36px -10px rgba(0,212,255,.6)}
.btn.ghost{border-color:var(--line);background:rgba(255,255,255,.03);color:var(--text)}
.btn.ghost:hover{border-color:var(--c1);color:var(--c1);transform:translateY(-2px)}
.menu-btn{display:none;background:none;border:1px solid var(--line);color:#fff;border-radius:10px;padding:8px 12px;font-size:1.1rem;cursor:pointer}

/* hero */
.hero{min-height:100vh;display:flex;align-items:center;padding-top:120px;overflow:hidden}
.hero .container{position:relative;z-index:1;display:grid;grid-template-columns:1.25fr .9fr;gap:48px;align-items:center}
.badge{display:inline-flex;align-items:center;gap:8px;padding:7px 14px;border:1px solid var(--line);border-radius:999px;font-size:.82rem;color:var(--muted);background:rgba(255,255,255,.03);margin-bottom:22px}
.dot{width:8px;height:8px;border-radius:50%;background:#2be38a;box-shadow:0 0 0 4px rgba(43,227,138,.18)}
h1{font-size:clamp(2.6rem,6.4vw,4.6rem);line-height:1.05;font-weight:800;letter-spacing:-.035em;margin-bottom:18px}
.typed{font-family:'JetBrains Mono',monospace;font-size:clamp(1rem,2vw,1.2rem);color:var(--c1);min-height:1.8em;margin-bottom:18px}
.typed::after{content:"▍";animation:blink 1s steps(1) infinite;margin-left:2px}
@keyframes blink{50%{opacity:0}}
.hero p.sub{color:var(--muted);max-width:540px;margin-bottom:30px}
.cta{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:34px}
.socials{display:flex;gap:12px}
.socials a{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;border:1px solid var(--line);background:rgba(255,255,255,.03);transition:.25s}
.socials a:hover{border-color:var(--c1);transform:translateY(-3px)}
.socials svg{width:20px;height:20px;fill:currentColor}

.code-card{background:rgba(16,24,49,.85);border:1px solid var(--line);border-radius:var(--radius);box-shadow:0 30px 70px -30px rgba(123,47,255,.55);overflow:hidden;font-family:'JetBrains Mono',monospace;font-size:.82rem}
.code-top{display:flex;gap:7px;padding:13px 16px;border-bottom:1px solid var(--line);background:rgba(255,255,255,.03)}
.code-top i{width:11px;height:11px;border-radius:50%;display:block}
.code-top i:nth-child(1){background:#ff5f57}.code-top i:nth-child(2){background:#febc2e}.code-top i:nth-child(3){background:#28c840}
.code-card pre{padding:20px;line-height:1.75;color:#c8d0ea;overflow-x:auto}
.k{color:#c792ea}.s{color:#9be28a}.f{color:#5cd6ff}.c{color:#6b7599}

/* stats */
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:-10px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:24px;text-align:center}
.stat b{display:block;font-size:2rem;font-weight:800}
.stat span{color:var(--muted);font-size:.9rem}

/* about */
.about-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:48px;align-items:start}
.about-grid p{color:var(--muted);margin-bottom:16px}
.focus{display:grid;gap:12px}
.focus div{display:flex;align-items:center;gap:14px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px 18px;transition:.25s}
.focus div:hover{border-color:rgba(0,212,255,.5);transform:translateX(4px)}
.focus em{font-style:normal;font-size:1.5rem}
.focus strong{display:block;font-size:.98rem}
.focus small{color:var(--muted)}

/* skills */
.skills{background:var(--bg2)}
.skill-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.skill-box{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:28px;transition:.3s}
.skill-box:hover{transform:translateY(-6px);border-color:rgba(123,47,255,.6)}
.skill-box h3{font-size:1.05rem;margin-bottom:16px;display:flex;align-items:center;gap:10px}
.tags{display:flex;flex-wrap:wrap;gap:8px}
.tag{padding:6px 12px;border-radius:999px;font-size:.8rem;border:1px solid var(--line);background:rgba(255,255,255,.04);color:#cfd6ef}
.icons{margin-top:36px;text-align:center}

/* projects */
.proj-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.proj{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;display:flex;flex-direction:column;transition:.3s}
.proj:hover{transform:translateY(-8px);border-color:rgba(0,212,255,.5);box-shadow:0 30px 60px -30px rgba(0,212,255,.35)}
.proj-head{height:150px;display:grid;place-items:center;font-size:3.4rem;position:relative}
.proj:nth-child(1) .proj-head{background:linear-gradient(135deg,#0b3b5c,#0f7aa8)}
.proj:nth-child(2) .proj-head{background:linear-gradient(135deg,#2a1068,#7b2fff)}
.proj:nth-child(3) .proj-head{background:linear-gradient(135deg,#0a1f6e,#2563eb)}
.proj-head span{position:absolute;top:14px;right:14px;font-size:.72rem;font-family:'JetBrains Mono',monospace;background:rgba(0,0,0,.35);padding:4px 10px;border-radius:999px;color:#fff}
.proj-body{padding:26px;display:flex;flex-direction:column;flex:1}
.proj h3{font-size:1.2rem;margin-bottom:10px}
.proj p{color:var(--muted);font-size:.93rem;margin-bottom:18px}
.proj ul{list-style:none;margin-bottom:20px;color:#c3cbe5;font-size:.88rem}
.proj li{padding-left:20px;position:relative;margin-bottom:6px}
.proj li::before{content:"▹";position:absolute;left:0;color:var(--c1)}
.proj .tags{margin-bottom:22px}
.proj-links{margin-top:auto;display:flex;gap:10px;flex-wrap:wrap}
.proj-links .btn{padding:10px 16px;font-size:.88rem}

/* certificates */
.certs{background:var(--bg2)}
.cert-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:28px}
.cert{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;transition:.3s}
.cert:hover{transform:translateY(-6px);border-color:rgba(123,47,255,.6)}
.cert-img{display:block;width:100%;border:0;padding:0;background:#fff;cursor:zoom-in;position:relative}
.cert-img img{width:100%;aspect-ratio:1.414/1;object-fit:cover}
.cert-img::after{content:"🔍 Click to enlarge";position:absolute;inset:auto 12px 12px auto;background:rgba(7,11,23,.8);color:#fff;font-size:.75rem;padding:6px 12px;border-radius:999px;opacity:0;transition:.25s}
.cert-img:hover::after{opacity:1}
.cert-body{padding:24px}
.cert-body .org{font-family:'JetBrains Mono',monospace;font-size:.75rem;color:var(--c1);text-transform:uppercase;letter-spacing:.1em}
.cert-body h3{font-size:1.15rem;margin:6px 0 12px}
.meta{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:18px}
.meta span{font-size:.8rem;padding:5px 12px;border-radius:999px;background:rgba(0,212,255,.08);border:1px solid rgba(0,212,255,.25);color:#bdefff}
.lightbox{position:fixed;inset:0;background:rgba(4,7,15,.92);z-index:100;display:none;place-items:center;padding:24px;cursor:zoom-out}
.lightbox.open{display:grid}
.lightbox img{max-height:90vh;border-radius:12px;box-shadow:0 30px 80px rgba(0,0,0,.6)}

/* contact */
.contact-card{background:var(--grad);border-radius:28px;padding:64px 32px;text-align:center;position:relative;overflow:hidden}
.contact-card::before{content:"";position:absolute;inset:0;background:radial-gradient(circle at 20% 0%,rgba(255,255,255,.22),transparent 55%)}
.contact-card>*{position:relative}
.contact-card h2{color:#fff}
.contact-card p{color:rgba(255,255,255,.88);max-width:520px;margin:0 auto 28px}
.contact-card .btn{background:#fff;color:#1a1060}
.contact-card .btn:hover{transform:translateY(-3px)}
.contact-card .row{display:flex;gap:14px;justify-content:center;flex-wrap:wrap}
footer{padding:34px 0;border-top:1px solid var(--line);text-align:center;color:var(--muted);font-size:.88rem}

/* reveal */
.reveal{opacity:0;transform:translateY(28px);transition:opacity .7s ease,transform .7s ease}
.reveal.in{opacity:1;transform:none}

@media (max-width:960px){
  .hero .container,.about-grid{grid-template-columns:1fr}
  .skill-grid,.proj-grid{grid-template-columns:1fr 1fr}
  .stats{grid-template-columns:1fr 1fr}
  .code-card{max-width:520px}
}
@media (max-width:700px){
  .menu-btn{display:block}
  .links{position:absolute;top:68px;left:0;right:0;flex-direction:column;gap:0;background:var(--bg2);border-bottom:1px solid var(--line);display:none;padding:8px 0}
  .links.open{display:flex}
  .links a{padding:14px 5%;width:100%}
  .skill-grid,.proj-grid,.cert-grid{grid-template-columns:1fr}
  section{padding:72px 0}
  .contact-card{padding:48px 22px}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .reveal{opacity:1;transform:none;transition:none}
  .typed::after{animation:none}
}
</style>
</head>
<body>

<nav>
  <div class="container nav-in">
    <a href="#home" class="logo">manish<span>.ai</span></a>
    <button class="menu-btn" id="menuBtn" aria-label="Toggle menu">☰</button>
    <div class="links" id="links">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#certificates">Certificates</a>
      <a href="#contact" class="btn primary" style="padding:9px 18px;color:#fff">Hire Me</a>
    </div>
  </div>
</nav>

<header class="hero" id="home">
  <div class="glow a"></div><div class="glow b"></div>
  <div class="container">
    <div>
      <div class="badge"><span class="dot"></span> Open to internships &amp; collaborations</div>
      <h1>Hi, I'm <span class="grad-text">Manish</span><br>AI / ML Engineer</h1>
      <div class="typed" id="typed"></div>
      <p class="sub">B.Tech 3rd-year student turning ideas into intelligent, deployed applications with Machine Learning, Deep Learning and modern AI.</p>
      <div class="cta">
        <a href="#projects" class="btn primary">View Projects →</a>
        <a href="#certificates" class="btn ghost">Certificates</a>
      </div>
      <div class="socials">
        <a href="https://github.com/Manish-00001" target="_blank" rel="noopener" aria-label="GitHub"><svg viewBox="0 0 24 24"><path d="M12 .5C5.65.5.5 5.65.5 12c0 5.08 3.29 9.39 7.86 10.91.58.1.79-.25.79-.56v-2c-3.2.7-3.87-1.37-3.87-1.37-.52-1.33-1.28-1.69-1.28-1.69-1.05-.71.08-.7.08-.7 1.16.08 1.77 1.19 1.77 1.19 1.03 1.77 2.7 1.26 3.36.96.1-.75.4-1.26.73-1.55-2.55-.29-5.24-1.28-5.24-5.69 0-1.26.45-2.28 1.19-3.09-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.17 1.18a11 11 0 0 1 5.77 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.83 1.19 3.09 0 4.42-2.69 5.4-5.26 5.68.41.36.78 1.06.78 2.14v3.17c0 .31.21.67.8.56A11.5 11.5 0 0 0 23.5 12C23.5 5.65 18.35.5 12 .5z"/></svg></a>
        <a href="https://www.linkedin.com/in/manish-18226a2a6/" target="_blank" rel="noopener" aria-label="LinkedIn"><svg viewBox="0 0 24 24"><path d="M20.45 20.45h-3.56v-5.57c0-1.33-.03-3.04-1.85-3.04-1.86 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13zM7.12 20.45H3.56V9h3.56v11.45zM22.22 0H1.77C.79 0 0 .77 0 1.73v20.54C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.73V1.73C24 .77 23.2 0 22.22 0z"/></svg></a>
      </div>
    </div>

    <div class="code-card reveal">
      <div class="code-top"><i></i><i></i><i></i></div>
<pre><span class="k">class</span> <span class="f">Manish</span>:
    role = <span class="s">"AI/ML Engineer"</span>
    stack = [<span class="s">"Python"</span>, <span class="s">"PyTorch"</span>,
             <span class="s">"Scikit-learn"</span>, <span class="s">"XGBoost"</span>]
    focus = [<span class="s">"Deep Learning"</span>,
             <span class="s">"Computer Vision"</span>,
             <span class="s">"Generative AI"</span>]

    <span class="k">def</span> <span class="f">mission</span>(self):
        <span class="k">return</span> <span class="s">"Build real-world
                AI solutions"</span></pre>
    </div>
  </div>
</header>

<section style="padding:0 0 40px">
  <div class="container stats reveal">
    <div class="stat"><b class="grad-text">3</b><span>Live ML Apps</span></div>
    <div class="stat"><b class="grad-text">2</b><span>Certifications</span></div>
    <div class="stat"><b class="grad-text">75%</b><span>NPTEL AI Score</span></div>
    <div class="stat"><b class="grad-text">4</b><span>NPTEL Credits</span></div>
  </div>
</section>

<section id="about">
  <div class="container about-grid">
    <div class="reveal">
      <div class="eyebrow">// about me</div>
      <h2>Turning data into <span class="grad-text">intelligent products</span></h2>
      <p>I'm a B.Tech third-year student and aspiring AI/ML engineer who loves turning ideas into working applications. I enjoy experimenting with models, building end-to-end projects and deploying them so anyone can try them.</p>
      <p>My work spans classical machine learning, deep learning with CNNs and transfer learning, and I'm now exploring generative AI, LLM applications and MLOps to build solutions that solve real-world problems.</p>
      <div class="cta" style="margin-top:24px">
        <a href="https://github.com/Manish-00001" target="_blank" rel="noopener" class="btn ghost">GitHub Profile</a>
        <a href="https://www.linkedin.com/in/manish-18226a2a6/" target="_blank" rel="noopener" class="btn ghost">LinkedIn</a>
      </div>
    </div>
    <div class="focus reveal">
      <div><em>🤖</em><span><strong>Machine Learning</strong><small>Advanced algorithms</small></span></div>
      <div><em>🧠</em><span><strong>Deep Learning</strong><small>Neural networks &amp; CNNs</small></span></div>
      <div><em>✨</em><span><strong>Generative AI</strong><small>LLMs &amp; AI applications</small></span></div>
      <div><em>👁️</em><span><strong>Computer Vision</strong><small>Image classification</small></span></div>
      <div><em>⚙️</em><span><strong>MLOps</strong><small>Model deployment &amp; tracking</small></span></div>
    </div>
  </div>
</section>

<section class="skills" id="skills">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">// tech arsenal</div>
      <h2>Skills &amp; <span class="grad-text">Technologies</span></h2>
      <p class="lead">The languages, libraries and concepts I use to build and ship models.</p>
    </div>
    <div class="skill-grid">
      <div class="skill-box reveal"><h3>🐍 Languages</h3><div class="tags"><span class="tag">Python</span><span class="tag">SQL / MySQL</span></div></div>
      <div class="skill-box reveal"><h3>🧠 AI / ML Frameworks</h3><div class="tags"><span class="tag">PyTorch</span><span class="tag">TensorFlow</span><span class="tag">Scikit-learn</span><span class="tag">XGBoost</span></div></div>
      <div class="skill-box reveal"><h3>📊 Data &amp; Visualization</h3><div class="tags"><span class="tag">Pandas</span><span class="tag">NumPy</span><span class="tag">Matplotlib</span></div></div>
      <div class="skill-box reveal"><h3>🔬 Core Concepts</h3><div class="tags"><span class="tag">Regression</span><span class="tag">Classification</span><span class="tag">Feature Engineering</span><span class="tag">CNN</span><span class="tag">Transfer Learning</span><span class="tag">Model Evaluation</span></div></div>
      <div class="skill-box reveal"><h3>🚀 Deployment &amp; MLOps</h3><div class="tags"><span class="tag">Streamlit</span><span class="tag">Flask</span><span class="tag">MLflow</span></div></div>
      <div class="skill-box reveal"><h3>🛠️ Tools</h3><div class="tags"><span class="tag">Git</span><span class="tag">GitHub</span><span class="tag">VS Code</span></div></div>
    </div>
    <div class="icons reveal"><img style="margin:auto" alt="Tech stack icons" src="https://skillicons.dev/icons?i=python,mysql,pytorch,tensorflow,git,github,vscode,flask&theme=dark" loading="lazy"></div>
  </div>
</section>

<section id="projects">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">// featured work</div>
      <h2>Projects <span class="grad-text">that ship</span></h2>
      <p class="lead">Every project is deployed live, so you can try it yourself.</p>
    </div>
    <div class="proj-grid">

      <article class="proj reveal">
        <div class="proj-head">🏥<span>Machine Learning</span></div>
        <div class="proj-body">
          <h3>Health Insurance Premium Prediction</h3>
          <p>A predictive application that estimates health insurance costs from personal and lifestyle inputs, with experiment tracking.</p>
          <ul><li>Regression models compared and tuned</li><li>Experiments logged and tracked with MLflow</li><li>Deployed as an interactive web app</li></ul>
          <div class="tags"><span class="tag">Scikit-learn</span><span class="tag">MLflow</span><span class="tag">Streamlit</span></div>
          <div class="proj-links"><a class="btn primary" href="https://ml-project-health-premium--prediction.streamlit.app" target="_blank" rel="noopener">Live Demo ↗</a></div>
        </div>
      </article>

      <article class="proj reveal">
        <div class="proj-head">🏡<span>Regression</span></div>
        <div class="proj-body">
          <h3>NCR Home Insight</h3>
          <p>An intelligent house price prediction app for the Delhi NCR real estate market using multiple regression algorithms.</p>
          <ul><li>Multiple regression algorithms compared</li><li>XGBoost for strong tabular performance</li><li>Live, easy-to-use prediction interface</li></ul>
          <div class="tags"><span class="tag">XGBoost</span><span class="tag">Python</span><span class="tag">Streamlit</span></div>
          <div class="proj-links"><a class="btn primary" href="https://ml-house-price-prediction-3pkhyroyifphqu6rsetg6e.streamlit.app" target="_blank" rel="noopener">Live Demo ↗</a></div>
        </div>
      </article>

      <article class="proj reveal">
        <div class="proj-head">🚗<span>Computer Vision</span></div>
        <div class="proj-body">
          <h3>Vehicle Damage Detection</h3>
          <p>A computer vision application that classifies vehicle damage from images using a ResNet50 transfer learning architecture.</p>
          <ul><li>Transfer learning on pretrained ResNet50</li><li>Built and trained with PyTorch</li><li>Upload an image and get an instant prediction</li></ul>
          <div class="tags"><span class="tag">ResNet50</span><span class="tag">PyTorch</span><span class="tag">Streamlit</span></div>
          <div class="proj-links">
            <a class="btn primary" href="https://vehicledamagedetectionapp-dtmdgtqkx9r7ksgja8bora.streamlit.app" target="_blank" rel="noopener">Live Demo ↗</a>
            <a class="btn ghost" href="https://github.com/Manish-00001/Vehicle_Damage_Detection_App" target="_blank" rel="noopener">Source Code</a>
          </div>
        </div>
      </article>

    </div>
    <div style="text-align:center;margin-top:40px" class="reveal">
      <a class="btn ghost" href="https://github.com/Manish-00001?tab=repositories" target="_blank" rel="noopener">See all repositories on GitHub →</a>
    </div>
  </div>
</section>

<section class="certs" id="certificates">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">// credentials</div>
      <h2>Certifications &amp; <span class="grad-text">Achievements</span></h2>
      <p class="lead">Formal learning that backs up the hands-on projects.</p>
    </div>
    <div class="cert-grid">

      <article class="cert reveal">
        <button class="cert-img" data-full="certificates/deep-learning-codebasics.jpg" aria-label="Enlarge Deep Learning certificate">
          <img src="certificates/deep-learning-codebasics.jpg" alt="Codebasics Deep Learning: Beginner to Advanced certificate awarded to Manish" loading="lazy">
        </button>
        <div class="cert-body">
          <div class="org">Codebasics</div>
          <h3>Deep Learning: Beginner to Advanced</h3>
          <div class="meta"><span>Dec 01, 2026</span><span>13h 10m lectures</span><span>20h practice</span><span>ID: CB-85-729470</span></div>
          <p style="color:var(--muted);font-size:.93rem;margin-bottom:18px">Neural networks, CNNs, RNNs and transformers, with real-world PyTorch projects. Passed the exam with over 70%.</p>
          <a class="btn ghost" href="certificates/deep-learning-codebasics.pdf" target="_blank" rel="noopener">View PDF ↗</a>
        </div>
      </article>

      <article class="cert reveal">
        <button class="cert-img" data-full="certificates/nptel-ai-concepts.jpg" aria-label="Enlarge NPTEL certificate">
          <img src="certificates/nptel-ai-concepts.jpg" alt="NPTEL Elite certificate for Artificial Intelligence: Concepts and Techniques awarded to Manish" loading="lazy">
        </button>
        <div class="cert-body">
          <div class="org">NPTEL · IISc Bangalore</div>
          <h3>Artificial Intelligence: Concepts and Techniques</h3>
          <div class="meta"><span>🥈 Elite</span><span>Score 75%</span><span>Assignments 25/25</span><span>Exam 49.5/75</span><span>4 credits</span></div>
          <p style="color:var(--muted);font-size:.93rem;margin-bottom:18px">12-week course (Jul–Oct 2026) funded by the MoE, Govt. of India, completed among 11,212 registered candidates.</p>
          <a class="btn ghost" href="certificates/nptel-ai-concepts.pdf" target="_blank" rel="noopener">View PDF ↗</a>
        </div>
      </article>

    </div>
  </div>
</section>

<section id="contact">
  <div class="container">
    <div class="contact-card reveal">
      <div class="eyebrow" style="color:#fff;opacity:.85">// let's connect</div>
      <h2>Have an AI project in mind?</h2>
      <p>I'm open to internships, collaborations and interesting problems. Let's build something intelligent together.</p>
      <div class="row">
        <a class="btn" href="https://www.linkedin.com/in/manish-18226a2a6/" target="_blank" rel="noopener">Connect on LinkedIn</a>
        <a class="btn" href="https://github.com/Manish-00001" target="_blank" rel="noopener">Follow on GitHub</a>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="container">© <span id="yr">2026</span> Manish · Building today. Innovating tomorrow.</div>
</footer>

<div class="lightbox" id="lightbox"><img alt="Certificate enlarged" id="lightImg"></div>

<script>
// mobile menu
const links=document.getElementById('links');
document.getElementById('menuBtn').onclick=()=>links.classList.toggle('open');
links.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>links.classList.remove('open')));

// typing effect
const phrases=["Machine Learning Developer","Deep Learning Enthusiast","Generative AI Explorer","Building Real-World AI Solutions"];
const el=document.getElementById('typed');
let p=0,i=0,del=false;
function tick(){
  const t=phrases[p];
  el.textContent=t.slice(0,i);
  if(!del&&i<t.length){i++;setTimeout(tick,70)}
  else if(!del){del=true;setTimeout(tick,1400)}
  else if(i>0){i--;setTimeout(tick,35)}
  else{del=false;p=(p+1)%phrases.length;setTimeout(tick,300)}
}
tick();

// reveal on scroll
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.12});
document.querySelectorAll('.reveal').forEach(n=>io.observe(n));

// lightbox
const lb=document.getElementById('lightbox'),li=document.getElementById('lightImg');
document.querySelectorAll('.cert-img').forEach(b=>b.addEventListener('click',()=>{li.src=b.dataset.full;lb.classList.add('open')}));
lb.addEventListener('click',()=>lb.classList.remove('open'));
document.addEventListener('keydown',e=>{if(e.key==='Escape')lb.classList.remove('open')});

document.getElementById('yr').textContent=new Date().getFullYear();
</script>
</body>
</html>
