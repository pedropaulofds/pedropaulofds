<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pedro Paulo | Desenvolvedor Full Stack</title>
  <style>
    :root {
      --bg: #0b1120;
      --surface: #1e293b;
      --surface-light: #334155;
      --primary: #38bdf8;
      --primary-hover: #0284c7;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --border: #334155;
      --success: #22c55e;
      --danger: #ef4444;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    body { background-color: var(--bg); color: var(--text); line-height: 1.6; scroll-behavior: smooth; }
    a { color: var(--primary); text-decoration: none; }

    /* Navbar */
    header {
      position: sticky; top: 0; z-index: 100;
      background: rgba(11, 17, 32, 0.9); backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border); padding: 1rem 6%;
      display: flex; justify-content: space-between; align-items: center;
    }
    .logo { font-weight: 800; font-size: 1.25rem; color: var(--text); letter-spacing: -0.5px; }
    .logo span { color: var(--primary); }
    nav a { margin-left: 1.75rem; color: var(--text-muted); font-size: 0.95rem; font-weight: 500; transition: 0.2s; }
    nav a:hover { color: var(--primary); }

    /* Container & Sections */
    section { padding: 5rem 6%; max-width: 1120px; margin: 0 auto; }
    h2 { font-size: 2rem; margin-bottom: 2rem; position: relative; display: inline-block; }
    h2::after {
      content: ''; position: absolute; left: 0; bottom: -8px;
      width: 50px; height: 4px; background: var(--primary); border-radius: 2px;
    }

    /* Hero */
    .hero { min-height: 80vh; display: flex; flex-direction: column; justify-content: center; }
    .hero h4 { color: var(--primary); font-size: 1.1rem; font-weight: 600; margin-bottom: 0.5rem; }
    .hero h1 { font-size: clamp(2.4rem, 5vw, 3.8rem); line-height: 1.1; margin-bottom: 1.25rem; }
    .hero p { color: var(--text-muted); max-width: 720px; font-size: 1.1rem; margin-bottom: 2rem; }
    .btn-group { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn {
      padding: 0.8rem 1.6rem; border-radius: 8px; font-weight: 600; cursor: pointer;
      border: none; transition: 0.2s; display: inline-flex; align-items: center; gap: 0.5rem; font-size: 0.95rem;
    }
    .btn-primary { background: var(--primary); color: #0b1120; }
    .btn-primary:hover { background: var(--primary-hover); color: #fff; }
    .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }
    .btn-outline:hover { border-color: var(--primary); color: var(--primary); }

    /* Sobre Mim */
    .about-grid { display: grid; grid-template-columns: 1.6fr 1fr; gap: 3rem; align-items: center; }
    .about-text p { color: var(--text-muted); margin-bottom: 1.1rem; font-size: 1.02rem; }
    .about-text h3 { margin: 1.5rem 0 0.75rem; font-size: 1.15rem; color: var(--text); }
    .stack-list { display: flex; flex-wrap: wrap; gap: 0.6rem; }
    .stack-badge {
      background: var(--surface); color: var(--primary); padding: 0.4rem 0.85rem;
      border-radius: 6px; font-size: 0.85rem; font-weight: 600; border: 1px solid var(--border);
    }
    .profile-wrapper { display: flex; justify-content: center; }
    .profile-img {
      width: 280px; height: 280px; object-fit: cover; border-radius: 16px;
      border: 2px solid var(--primary); box-shadow: 0 10px 30px rgba(56, 189, 248, 0.15);
      background: var(--surface);
    }

    /* Experiência (Abas Interativas) */
    .exp-tabs { display: flex; gap: 0.75rem; flex-wrap: wrap; margin-bottom: 1.5rem; }
    .tab-btn {
      background: var(--surface); color: var(--text-muted); border: 1px solid var(--border);
      padding: 0.65rem 1.25rem; border-radius: 8px; cursor: pointer; font-weight: 600; transition: 0.2s;
    }
    .tab-btn.active, .tab-btn:hover { background: var(--primary); color: #0b1120; border-color: var(--primary); }
    .exp-panel {
      display: none; background: var(--surface); padding: 2rem; border-radius: 12px;
      border: 1px solid var(--border); animation: fadeIn 0.25s ease;
    }
    .exp-panel.active { display: block; }
    .exp-panel h3 { font-size: 1.3rem; margin-bottom: 0.25rem; }
    .exp-meta { color: var(--primary); font-size: 0.95rem; font-weight: 600; margin-bottom: 1rem; }
    .exp-panel ul { list-style: none; color: var(--text-muted); }
    .exp-panel li { margin-bottom: 0.6rem; padding-left: 1.2rem; position: relative; }
    .exp-panel li::before { content: '•'; color: var(--primary); position: absolute; left: 0; font-weight: bold; }

    /* Projetos */
    .projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(310px, 1fr)); gap: 1.75rem; }
    .project-card {
      background: var(--surface); border-radius: 12px; border: 1px solid var(--border);
      overflow: hidden; display: flex; flex-direction: column; justify-content: space-between;
      transition: transform 0.2s, border-color 0.2s;
    }
    .project-card:hover { transform: translateY(-5px); border-color: var(--primary); }
    .project-img { width: 100%; height: 185px; object-fit: cover; border-bottom: 1px solid var(--border); }
    .project-body { padding: 1.5rem; flex-grow: 1; }
    .project-body h3 { font-size: 1.25rem; margin-bottom: 0.6rem; }
    .project-body p { color: var(--text-muted); font-size: 0.95rem; margin-bottom: 1.2rem; }
    .project-techs { display: flex; flex-wrap: wrap; gap: 0.45rem; }
    .project-techs span {
      font-size: 0.78rem; background: var(--bg); color: var(--primary);
      padding: 0.25rem 0.6rem; border-radius: 4px; border: 1px solid var(--border);
    }
    .project-footer {
      padding: 1rem 1.5rem; background: rgba(11, 17, 32, 0.5); border-top: 1px solid var(--border);
      display: flex; justify-content: space-between; align-items: center;
    }

    /* Certificações / Formação */
    .cert-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; }
    .cert-card { background: var(--surface); padding: 1.5rem; border-radius: 12px; border: 1px solid var(--border); }
    .cert-card h3 { font-size: 1.15rem; margin-bottom: 0.4rem; }
    .cert-card p { color: var(--text-muted); font-size: 0.95rem; }

    /* Contato & Footer */
    .contact-card {
      background: var(--surface); padding: 3rem 2rem; border-radius: 16px;
      border: 1px solid var(--border); text-align: center;
    }
    .contact-card p { color: var(--text-muted); max-width: 550px; margin: 0 auto 1.5rem; }
    .contact-links { display: flex; justify-content: center; gap: 1.5rem; flex-wrap: wrap; margin-top: 1.5rem; font-weight: 600; }
    footer { text-align: center; padding: 2rem; color: var(--text-muted); font-size: 0.9rem; border-top: 1px solid var(--border); }

    /* Modal Executor de Projetos */
    .modal-overlay {
      display: none; position: fixed; inset: 0; background: rgba(0, 0, 0, 0.85);
      z-index: 1000; justify-content: center; align-items: center; padding: 1rem;
    }
    .modal-overlay.active { display: flex; }
    .modal-box {
      background: var(--surface); width: 100%; max-width: 640px; border-radius: 14px;
      border: 1px solid var(--primary); padding: 1.75rem; max-height: 90vh; overflow-y: auto;
    }
    .modal-top { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border); padding-bottom: 1rem; margin-bottom: 1.25rem; }
    .close-modal { background: none; border: none; color: var(--text-muted); font-size: 1.6rem; cursor: pointer; }
    .close-modal:hover { color: var(--danger); }

    /* Componentes internos das Demos */
    .app-row { display: flex; justify-content: space-between; align-items: center; background: var(--bg); padding: 0.75rem 1rem; border-radius: 8px; margin-bottom: 0.6rem; border: 1px solid var(--border); }
    .app-input { width: 100%; padding: 0.7rem; border-radius: 8px; border: 1px solid var(--border); background: var(--bg); color: var(--text); }
    .badge-status { font-size: 0.75rem; padding: 0.2rem 0.5rem; border-radius: 4px; font-weight: 700; }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
    @media (max-width: 768px) {
      .about-grid { grid-template-columns: 1fr; text-align: center; }
      .stack-list { justify-content: center; }
      nav { display: none; }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">Pedro<span>Paulo</span></div>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#experiencia">Experiência</a>
      <a href="#projetos">Projetos</a>
      <a href="#certificacoes">Formação</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <section class="hero">
    <h4>Olá, eu sou</h4>
    <h1>Pedro Paulo Franco da Silva</h1>
    <p>
      Desenvolvedor Full Stack e estudante de <strong>Engenharia de Software na Universidade Católica de Brasília (UCB)</strong>. Combino base técnica sólida com experiência prática na criação de aplicações web completas, seguras e acessíveis — do banco de dados à interface com o usuário.
    </p>
    <div class="btn-group">
      <a href="#projetos" class="btn btn-primary">Testar Projetos ao Vivo</a>
      <a href="#contato" class="btn btn-outline">Entre em contato</a>
      <a href="https://github.com" target="_blank" class="btn btn-outline">GitHub</a>
    </div>
  </section>

  <section id="sobre">
    <h2>Sobre Mim</h2>
    <div class="about-grid">
      <div class="about-text">
        <p>
          Olá, sou o Pedro Paulo, desenvolvedor movido por desafios e focado em construir aplicações web velozes, organizadas e seguras. Minha formação em Engenharia de Software na UCB me proporciona uma visão analítica para resolver problemas reais de negócio.
        </p>
        <p>
