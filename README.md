<!DOCTYPE html>
<html lang="pt-BR" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Lucas Barbosa — Portfólio</title>
<meta name="description" content="Portfólio de Lucas Barbosa — Estudante de Ciência da Computação (CEUNSP Salto) em busca de estágio em TI.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Sora:wght@600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0F172A;
  --surface:#1E293B;
  --surface-alt:#152036;
  --text:#FFFFFF;
  --muted:#CBD5E1;
  --primary:#000099;
  --primary-bright:#60A5FA;
  --on-primary:#FFFFFF;
  --secondary:#172554;
  --accent:#B38000;
  --accent-bright:#F59E0B;
  --accent-hover:#D97706;
  --on-accent:#FFFFFF;
  --line:#334155;
  --line-strong:#475569;
  --nav:rgba(15,23,42,.92);
  --shadow:0 20px 48px rgba(0,0,0,.45);
}
:root[data-theme="light"]{
  --bg:#F1F5F9;
  --surface:#FFFFFF;
  --surface-alt:#E2E8F0;
  --text:#0F172A;
  --muted:#334155;
  --primary:#000099;
  --primary-bright:#000099;
  --on-primary:#FFFFFF;
  --secondary:#DBEAFE;
  --accent:#B38000;
  --accent-bright:#B38000;
  --accent-hover:#926800;
  --on-accent:#FFFFFF;
  --line:#CBD5E1;
  --line-strong:#94A3B8;
  --nav:rgba(241,245,249,.94);
  --shadow:0 16px 40px rgba(15,23,42,.08);
}
*{box-sizing:border-box}
html{scroll-padding-top:84px;scroll-behavior:smooth}
body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font:400 16px/1.65 'Inter',system-ui,-apple-system,sans-serif;
  -webkit-font-smoothing:antialiased;
  transition:background .2s ease,color .2s ease;
}
h1,h2,h3{
  font-family:'Sora','Inter',system-ui,sans-serif;
  margin:0;
  line-height:1.15;
  letter-spacing:-.025em;
}
.wrap{max-width:980px;margin:0 auto;padding:0 24px}

/* Header */
header.top{
  position:sticky;
  top:0;
  z-index:20;
  background:var(--nav);
  backdrop-filter:blur(14px);
  -webkit-backdrop-filter:blur(14px);
  border-bottom:2px solid var(--line);
}
header.top .wrap{
  display:flex;
  justify-content:space-between;
  align-items:center;
  height:68px;
  gap:16px;
}
.logo{
  font-family:'Sora',sans-serif;
  font-weight:800;
  font-size:20px;
  color:var(--text);
  text-decoration:none;
}
.logo span{color:var(--accent-bright)}
nav{display:flex;align-items:center;gap:22px}
nav a{
  color:var(--muted);
  text-decoration:none;
  font-size:14px;
  font-weight:600;
}
nav a:hover{color:var(--text)}
.theme-btn{
  background:var(--surface);
  border:1.5px solid var(--line-strong);
  color:var(--text);
  border-radius:8px;
  padding:7px 12px;
  font:600 13px 'Inter',sans-serif;
  cursor:pointer;
}
.theme-btn:hover{border-color:var(--accent-bright)}
.nav-cta{
  background:var(--accent);
  color:var(--on-accent)!important;
  padding:8px 16px;
  border-radius:8px;
  font-weight:700;
}
.nav-cta:hover{background:var(--accent-hover)}
@media(max-width:700px){
  nav a:not(.nav-cta){display:none}
}

/* Hero */
.hero-band{
  background:radial-gradient(circle at 85% 20%, rgba(0,0,153,.30) 0%, transparent 58%), var(--bg);
  border-bottom:2px solid var(--line);
}
.hero{
  display:grid;
  grid-template-columns:1.3fr .9fr;
  gap:40px;
  align-items:center;
  padding:72px 0;
}
@media(max-width:820px){
  .hero{grid-template-columns:1fr;padding:44px 0}
}
.eyebrow{
  display:inline-block;
  color:var(--accent-bright);
  background:var(--surface);
  border:1.5px solid var(--line-strong);
  font-weight:700;
  font-size:13px;
  padding:5px 13px;
  border-radius:999px;
  margin-bottom:20px;
}
h1{font-size:clamp(34px,4.8vw,52px);font-weight:800;margin-bottom:18px}
h1 em{
  font-style:normal;
  color:var(--primary-bright);
  text-decoration:underline;
  text-decoration-color:var(--accent);
  text-decoration-thickness:4px;
  text-underline-offset:6px;
}
.lead{
  font-size:17px;
  color:var(--muted);
  max-width:540px;
  margin:0 0 28px;
}
.actions{display:flex;gap:12px;flex-wrap:wrap}
.btn{
  display:inline-flex;
  align-items:center;
  padding:13px 24px;
  border-radius:10px;
  font-weight:700;
  font-size:15px;
  text-decoration:none;
  transition:transform .15s ease,background .15s ease;
}
.btn:hover{transform:translateY(-2px)}
.btn.main{background:var(--accent);color:var(--on-accent)}
.btn.main:hover{background:var(--accent-hover)}
.btn.ghost{border:2px solid var(--line-strong);color:var(--text);background:var(--surface)}
.btn.ghost:hover{border-color:var(--accent-bright)}

/* Profile Card com Foto Maior */
.profile{
  background:var(--surface);
  border:2px solid var(--line-strong);
  border-radius:20px;
  padding:20px;
  box-shadow:var(--shadow);
  position:relative;
  overflow:hidden;
}
.profile::before{
  content:"";
  position:absolute;
  top:0;left:0;right:0;height:5px;
  background:linear-gradient(90deg,var(--primary),var(--accent));
}
.profile-top{
  display:flex;
  flex-direction:column;
  gap:16px;
  text-align:center;
}
.avatar-photo{
  width:100%;
  height:320px;
  border-radius:14px;
  object-fit:cover;
  object-position:center 15%;
  border:2px solid var(--accent);
  display:block;
}
@media(max-width:820px){
  .avatar-photo{height:340px;max-width:340px;margin:0 auto}
}
.profile h3{font-size:21px;margin-bottom:4px}
.profile p{margin:0;color:var(--muted);font-size:14px}

/* Sections */
section{padding:72px 0;border-bottom:1.5px solid var(--line)}
section.alt-band{background:var(--surface-alt)}
@media(max-width:600px){section{padding:52px 0}}
.sec-head{margin-bottom:32px}
.label{
  display:inline-block;
  background:var(--secondary);
  border:1px solid var(--line-strong);
  color:var(--accent-bright);
  font-weight:700;
  font-size:12px;
  letter-spacing:.1em;
  text-transform:uppercase;
  padding:4px 11px;
  border-radius:6px;
  margin-bottom:10px;
}
h2{font-size:clamp(28px,3.8vw,38px);font-weight:800}

/* Sobre */
.about-box{
  background:var(--surface);
  border:1.5px solid var(--line);
  border-radius:16px;
  padding:26px;
  color:var(--muted);
  font-size:17px;
}
.about-box strong{color:var(--text)}

/* Áreas Estudadas */
.studies-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:20px;
}
.study-card{
  background:var(--surface);
  border:1.5px solid var(--line-strong);
  border-top:4px solid var(--primary-bright);
  border-radius:16px;
  padding:22px;
  box-shadow:var(--shadow);
  display:flex;
  flex-direction:column;
  gap:10px;
  transition:transform .15s ease,border-color .15s ease;
}
.study-card:hover{
  transform:translateY(-2px);
  border-top-color:var(--accent-bright);
}
.study-card h3{
  font-size:18px;
  color:var(--text);
}
.study-card p{
  margin:0;
  color:var(--muted);
  font-size:15px;
}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:auto;padding-top:6px}
.tag{
  background:var(--secondary);
  color:var(--text);
  border:1px solid var(--line-strong);
  font-weight:600;
  font-size:12.5px;
  padding:4px 10px;
  border-radius:8px;
}

/* Competências */
.skills-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;
}
.skill-card{
  background:var(--surface);
  border:1.5px solid var(--line-strong);
  border-radius:14px;
  padding:20px;
}
.skill-card h3{
  font-size:16px;
  margin-bottom:14px;
  padding-bottom:8px;
  border-bottom:1.5px solid var(--line);
}

/* Contato */
.contact-box{
  background:linear-gradient(135deg,var(--primary) 0%,#090E29 100%);
  color:#FFFFFF;
  border:2px solid var(--primary-bright);
  border-radius:20px;
  padding:48px 28px;
  text-align:center;
  box-shadow:var(--shadow);
}
.contact-box h2{margin-bottom:12px;color:#FFFFFF}
.contact-box p{max-width:500px;margin:0 auto 26px;color:#E2E8F0;font-size:16px}
.contact-actions{display:flex;justify-content:center;gap:12px;flex-wrap:wrap}
.btn.white-outline{
  border:2px solid rgba(255,255,255,.55);
  color:#FFFFFF;
  background:rgba(255,255,255,.10);
}
.btn.white-outline:hover{background:rgba(255,255,255,.22)}

footer{
  padding:28px 0;
  color:var(--muted);
  font-size:14px;
  text-align:center;
}
</style>
</head>
<body>

<header class="top">
  <div class="wrap">
    <a class="logo" href="#top">Lucas<span>.</span></a>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#estudos">Estudos</a>
      <a href="#competencias">Competências</a>
      <button class="theme-btn" id="themeToggle" type="button" aria-label="Alternar tema">Tema Claro</button>
      <a class="nav-cta" href="#contato">Contato</a>
    </nav>
  </div>
</header>

<div class="hero-band" id="top">
  <div class="wrap">
    <div class="hero">
      <div>
        <span class="eyebrow">Ciência da Computação · CEUNSP Salto</span>
        <h1>Estudante de computação em busca de <em>estágio em TI</em>.</h1>
        <p class="lead">Estudante de Ciência da Computação no CEUNSP Salto (conclusão em dez/2029), em desenvolvimento na área de Tecnologia. Tenho conhecimentos acadêmicos em desenvolvimento web, programação, bancos de dados e prototipação de interfaces.</p>
        <div class="actions">
          <a class="btn main" href="https://www.linkedin.com/in/lucas-barbosa-92677a345/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
          <a class="btn ghost" href="https://github.com/lucasbal-br" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>

      <aside class="profile" aria-label="Cartão de perfil">
        <div class="profile-top">
          <img class="avatar-photo" src="imagem/foto.jpg" alt="Foto de Lucas Barbosa">
          <div>
            <h3>Lucas Barbosa</h3>
            <p>Boituva / Salto, SP · Estágio em TI</p>
          </div>
        </div>
      </aside>
    </div>
  </div>
</div>

<section id="sobre" class="alt-band">
  <div class="wrap">
    <div class="sec-head">
      <div class="label">Sobre</div>
      <h2>Quem sou eu</h2>
    </div>
    <div class="about-box">
      Estou em transição para a área de <strong>Tecnologia da Informação</strong>, buscando minha primeira oportunidade de estágio para aprender na prática e evoluir com a equipe. Na faculdade, tenho estudado <strong>Python, Linguagem C, Banco de Dados, Design Profissional e Front-end</strong>, além de praticar inglês diariamente.
    </div>
  </div>
</section>

<section id="estudos">
  <div class="wrap">
    <div class="sec-head">
      <div class="label">O que já estudei</div>
      <h2>Áreas de estudo na graduação</h2>
    </div>

    <div class="studies-grid">
      <article class="study-card">
        <h3>Python</h3>
        <p>Estudo de lógica de programação, estruturas de controle, listas, funções e resolução de problemas no dia a dia.</p>
        <div class="tags">
          <span class="tag">Lógica</span>
          <span class="tag">Scripts</span>
        </div>
      </article>

      <article class="study-card">
        <h3>Linguagem C</h3>
        <p>Base de programação estruturada, variáveis, laços, condicionais, vetores e raciocínio algorítmico na faculdade.</p>
        <div class="tags">
          <span class="tag">Algoritmos</span>
          <span class="tag">Fundamentos</span>
        </div>
      </article>

      <article class="study-card">
        <h3>Banco de Dados</h3>
        <p>Modelagem de dados, tabelas e relacionamentos, consultas SQL com SQLite e noções de bancos NoSQL como MongoDB.</p>
        <div class="tags">
          <span class="tag">SQL / SQLite</span>
          <span class="tag">MongoDB</span>
          <span class="tag">Modelagem</span>
        </div>
      </article>

      <article class="study-card">
        <h3>Design Profissional</h3>
        <p>Criação de layouts, hierarquia visual, identidade e prototipação de telas com foco em clareza e boa experiência.</p>
        <div class="tags">
          <span class="tag">Figma</span>
          <span class="tag">UI / Layout</span>
        </div>
      </article>

      <article class="study-card">
        <h3>Front-end</h3>
        <p>Construção de páginas web responsivas, organização visual e interações básicas para o navegador.</p>
        <div class="tags">
          <span class="tag">HTML5</span>
          <span class="tag">CSS3</span>
          <span class="tag">JavaScript</span>
        </div>
      </article>
    </div>
  </div>
</section>

<section id="competencias" class="alt-band">
  <div class="wrap">
    <div class="sec-head">
      <div class="label">Competências</div>
      <h2>Base em evolução</h2>
    </div>
    <div class="skills-grid">
      <div class="skill-card">
        <h3>Front-end & Design</h3>
        <div class="tags">
          <span class="tag">HTML5</span>
          <span class="tag">CSS3</span>
          <span class="tag">JavaScript</span>
          <span class="tag">Design Profissional</span>
          <span class="tag">Figma</span>
        </div>
      </div>
      <div class="skill-card">
        <h3>Programação & Dados</h3>
        <div class="tags">
          <span class="tag">Python</span>
          <span class="tag">Linguagem C</span>
          <span class="tag">Banco de Dados</span>
          <span class="tag">SQL / SQLite</span>
          <span class="tag">MongoDB</span>
        </div>
      </div>
      <div class="skill-card">
        <h3>Ferramentas & Idiomas</h3>
        <div class="tags">
          <span class="tag">Git & GitHub</span>
          <span class="tag">VS Code</span>
          <span class="tag">Português</span>
          <span class="tag">Inglês (Estudo diário)</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="contato">
  <div class="wrap">
    <div class="contact-box">
      <h2>Vamos conversar?</h2>
      <p>Disponível para oportunidades de estágio em TI na região.</p>
      <div class="contact-actions">
        <a class="btn main" href="https://www.linkedin.com/in/lucas-barbosa-92677a345/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a class="btn white-outline" href="https://github.com/lucasbal-br" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">© 2026 Lucas Barbosa · CEUNSP Salto</div>
</footer>

<script>
const toggleBtn = document.getElementById('themeToggle');
const root = document.documentElement;

toggleBtn.addEventListener('click', () => {
  const isDark = root.getAttribute('data-theme') !== 'light';
  root.setAttribute('data-theme', isDark ? 'light' : 'dark');
  toggleBtn.textContent = isDark ? 'Tema Escuro' : 'Tema Claro';
});
</script>
</body>
</html>
