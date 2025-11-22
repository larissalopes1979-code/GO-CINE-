<!doctype html>

<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>GO Cine IPTV — Filmes, Séries e TV</title>
  <meta name="description" content="GO Cine IPTV — Assista +12.000 filmes, +4.700 séries e todos os canais de TV. Planos, apps, migração e suporte via WhatsApp." />
  <meta name="theme-color" content="#000000" />
  <!-- Open Graph -->
  <meta property="og:title" content="GO Cine IPTV — Filmes, Séries e TV" />
  <meta property="og:description" content="Assista +12.000 filmes, +4.700 séries e todos os canais de TV com qualidade total." />
  <meta property="og:type" content="website" />  <style>
    :root{
      --bg:#000000;
      --text:#ffffff;
      --accent:#ffd400; /* amarelo */
      --accent-dark:#b38900; /* hover */
      --muted:rgba(255,255,255,0.75);
      --card-bg:rgba(255,255,255,0.03);
      --radius:12px;
      --max-width:1100px;
      --container-padding:18px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:var(--bg);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.4;
    }

    .wrap{max-width:var(--max-width);margin:0 auto;padding:24px;}

    /* Header */
    header{background:transparent;padding:12px 0;position:sticky;top:0;z-index:40}
    .header-inner{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .logo{display:flex;align-items:center;gap:12px}
    .logo placeholder{width:160px;height:40px;background:linear-gradient(90deg,rgba(255,255,255,0.06),rgba(255,255,255,0.02));border-radius:8px}
    nav{display:none}
    .menu{display:flex;gap:18px;align-items:center}
    .menu a{color:var(--text);text-decoration:none;font-weight:600;font-size:14px}

    .whatsapp-btn{background:var(--accent);color:#000;padding:10px 14px;border-radius:10px;font-weight:700;text-decoration:none;display:inline-flex;align-items:center;gap:8px}
    .whatsapp-btn:hover{background:var(--accent-dark)}

    /* Hero */
    .hero{padding:46px 0;display:grid;grid-template-columns:1fr;gap:18px;align-items:center}
    .hero-inner{display:flex;flex-direction:column;gap:18px;align-items:flex-start}
    .kicker{color:var(--accent);font-weight:800}
    .hero h1{font-size:28px;margin:0;color:var(--text);line-height:1.05}
    .hero p.lead{color:var(--accent);font-weight:700;margin:0}
    .hero-actions{display:flex;gap:12px;flex-wrap:wrap}
    .cta{background:var(--accent);color:#000;padding:14px 18px;border-radius:14px;font-weight:800;text-decoration:none}
    .cta:hover{background:var(--accent-dark)}

    /* sections */
    section{padding:34px 0;border-top:1px solid rgba(255,255,255,0.02)}
    h2.section-title{color:var(--accent);margin:0 0 12px 0;font-size:18px}
    p.sub{color:var(--text);margin:0 0 18px 0}

    /* Plans */
    .plans{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
    .plan{background:var(--card-bg);padding:16px;border-radius:12px;border:1px solid rgba(255,212,0,0.08);box-shadow:0 6px 20px rgba(255,212,0,0.03)}
    .plan .price{font-size:20px;font-weight:900;color:var(--accent);}
    .plan .duration{color:var(--muted);font-weight:600}
    .plan .choose{margin-top:12px}
    .plan .choose a{display:inline-block;padding:10px 12px;border-radius:10px;background:var(--accent);color:#000;text-decoration:none;font-weight:800}
    .plan .choose a:hover{background:var(--accent-dark)}

    /* Apps */
    .apps-grid{display:grid;grid-template-columns:1fr;gap:12px}
    .apps-row{display:flex;gap:12px;flex-wrap:wrap}
    .app-card{flex:1 1 220px;background:var(--card-bg);padding:12px;border-radius:10px;border:1px solid rgba(255,212,0,0.06)}
    .app-card h4{margin:0 0 6px 0}
    .app-meta{font-size:13px;color:var(--muted)}
    .app-actions{margin-top:8px}
    .small-btn{display:inline-block;padding:8px 10px;border-radius:8px;background:var(--accent);color:#000;text-decoration:none;font-weight:700;margin-right:8px}
    .small-btn:hover{background:var(--accent-dark)}

    /* Migration / Store / Support */
    .center-cta{display:flex;gap:12px;align-items:center}
    .center-box{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:10px}

    /* Features */
    .features{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    .feature{display:flex;gap:12px;align-items:flex-start;padding:12px;border-radius:10px;background:var(--card-bg)}
    .feature .icon{width:36px;height:36px;border-radius:8px;background:rgba(255,255,255,0.03);display:inline-flex;align-items:center;justify-content:center}

    /* Footer */
    footer{padding:24px 0;margin-top:20px;border-top:1px solid rgba(255,255,255,0.02)}
    .footer-grid{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between}
    .footer-links a{color:var(--muted);text-decoration:none;display:block;margin-bottom:6px}

    /* Responsive */
    @media(min-width:720px){
      nav{display:block}
      .hero{grid-template-columns:1fr 420px}
      .plans{grid-template-columns:repeat(5,1fr)}
      .apps-grid{grid-template-columns:repeat(2,1fr)}
      .features{grid-template-columns:repeat(4,1fr)}
    }

    @media(min-width:1000px){
      .wrap{padding:36px}
      .hero h1{font-size:40px}
    }

    /* Utility */
    .muted{color:var(--muted)}
    .placeholder-logo{width:160px;height:44px;background:linear-gradient(90deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));border-radius:8px;display:inline-block}
  </style></head>
<body>
  <header>
    <div class="wrap header-inner">
      <div class="logo">
        <span class="placeholder-logo" aria-hidden="true">&nbsp;</span>
      </div><nav aria-label="Menu principal">
    <div class="menu">
      <a href="#home">Home</a>
      <a href="#planos">Planos</a>
      <a href="#aplicativos">Aplicativos</a>
      <a href="#migracao">Migração</a>
      <a href="#loja">Loja</a>
      <a href="#suporte">Suporte</a>
      <a href="#revenda">Revenda</a>
    </div>
  </nav>

  <div>
    <a class="whatsapp-btn" href="https://wa.me/message/XVWFKIO26APKP1" target="_blank" rel="noopener">Converse no WhatsApp</a>
  </div>
</div>

  </header>  <main id="home">
    <div class="wrap hero">
      <div class="hero-inner">
        <div class="kicker">GO Cine IPTV</div>
        <h1>GO Cine IPTV – Filmes, Séries e TV de forma prática!</h1>
        <p class="lead">Assista a +12.000 filmes, +4.700 séries e todos os canais de TV com qualidade total!</p>
        <div class="hero-actions">
          <a class="cta" href="https://wa.me/message/XVWFKIO26APKP1" target="_blank" rel="noopener">Quero meu plano</a>
          <a class="muted" href="#planos">Ver planos</a>
        </div>
      </div><div class="center-box" aria-hidden="true" style="min-height:220px;display:flex;align-items:center;justify-content:center;border-radius:12px">
    <!-- espaço para imagem do banner/telefone ou visual -->
    <div style="text-align:center">
      <div style="font-weight:900;color:var(--accent);font-size:18px">Banner Visual</div>
      <div class="muted">Imagem sutil de cinema/TV em gradiente escuro</div>
    </div>
  </div>
</div>

<!-- Planos -->
<section id="planos">
  <div class="wrap">
    <h2 class="section-title">Planos</h2>
    <p class="sub muted">Escolha o melhor plano para você — pagamentos rápidos via WhatsApp.</p>

    <div class="plans" role="list">
      <article class="plan" role="listitem">
        <div class="price">R$ 15</div>
        <div class="duration">15 dias</div>
        <div class="choose"><a href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero este plano</a></div>
      </article>

      <article class="plan" role="listitem">
        <div class="price">R$ 20</div>
        <div class="duration">1 mês</div>
        <div class="choose"><a href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero este plano</a></div>
      </article>

      <article class="plan" role="listitem">
        <div class="price">R$ 50</div>
        <div class="duration">3 meses</div>
        <div class="choose"><a href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero este plano</a></div>
      </article>

      <article class="plan" role="listitem">
        <div class="price">R$ 100</div>
        <div class="duration">6 meses</div>
        <div class="choose"><a href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero este plano</a></div>
      </article>

      <article class="plan" role="listitem">
        <div class="price">R$ 180</div>
        <div class="duration">12 meses</div>
        <div class="choose"><a href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero este plano</a></div>
      </article>
    </div>
  </div>
</section>

<!-- Aplicativos -->
<section id="aplicativos">
  <div class="wrap">
    <h2 class="section-title">Aplicativos</h2>
    <p class="sub">Fácil acesso com Código, Login e Senha</p>

    <div class="apps-grid">
      <div>
        <h3 style="color:var(--text);margin:0 0 8px 0">Smart TVs, Roku e LG</h3>
        <div class="muted">APP HD Player</div>
      </div>

      <div>
        <h3 style="color:var(--text);margin:0 0 12px 0">TV Box e Android</h3>
        <div class="apps-row">
          <div class="app-card">
            <h4>IBO Pro</h4>
            <div class="app-meta">Código ntDown: <strong>83149</strong> • Código Downloader: <strong>276170</strong></div>
            <div class="app-actions"><a class="small-btn" href="#">Download</a></div>
          </div>

          <div class="app-card">
            <h4>XC</h4>
            <div class="app-meta">Código ntDown: <strong>78462</strong> • Código Downloader: <strong>885403</strong></div>
            <div class="app-actions"><a class="small-btn" href="#">Download</a></div>
          </div>

          <div class="app-card">
            <h4>Smarters V4</h4>
            <div class="app-meta">Código ntDown: <strong>95378</strong> • Código Downloader: <strong>266756</strong></div>
            <div class="app-actions"><a class="small-btn" href="#">Download</a></div>
          </div>

          <div class="app-card">
            <h4>SmartersPRO</h4>
            <div class="app-meta">Código ntDown: <strong>98499</strong> • Código Downloader: <strong>205206</strong></div>
            <div class="app-actions"><a class="small-btn" href="#">Download</a></div>
          </div>

          <div class="app-card">
            <h4>NexTV</h4>
            <div class="app-meta">Código ntDown: <strong>36346</strong> • Código Downloader: <strong>380843</strong></div>
            <div class="app-actions"><a class="small-btn" href="#">Download</a></div>
          </div>

        </div>
        <p class="muted" style="margin-top:12px">Compatível com TV Android e TV Box (controle remoto)</p>
      </div>
    </div>
  </div>
</section>

<!-- Migração -->
<section id="migracao">
  <div class="wrap">
    <h2 class="section-title">Migração</h2>
    <p class="sub">Migre gratuitamente para GO Cine! Não consome créditos. Migre seu serviço atual sem custo.</p>
    <div class="center-cta">
      <a class="cta" href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Quero Migrar</a>
    </div>
  </div>
</section>

<!-- Loja -->
<section id="loja">
  <div class="wrap">
    <h2 class="section-title">Loja Oficial</h2>
    <p class="sub muted">Acesse nossa loja para adquirir créditos e acessórios oficiais.</p>
    <div class="center-cta">
      <a class="cta" href="https://wb.cdnlink.com.br/gocine" target="_blank">Acessar Loja</a>
    </div>
  </div>
</section>

<!-- Suporte -->
<section id="suporte">
  <div class="wrap">
    <h2 class="section-title">Suporte / WhatsApp</h2>
    <p class="sub">Converse com GO Cine no WhatsApp</p>
    <div style="display:flex;flex-direction:column;gap:8px;">
      <div class="center-box">
        <div style="display:flex;flex-direction:column;gap:6px;">
          <div><a class="whatsapp-btn" href="https://wa.me/message/XVWFKIO26APKP1" target="_blank">Abrir WhatsApp</a></div>
          <div class="muted">Número: <strong>+55 33 99966-1752</strong></div>
          <div class="muted">Horários: Seg–Sex: 08:00–21:00 • Sáb/Dom: 09:00–20:00</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Revendedores -->
<section id="revenda">
  <div class="wrap">
    <h2 class="section-title">Revendedores</h2>
    <p class="sub">Entre para a rede de revendedores GO Cine e potencialize suas vendas.</p>
    <div class="center-cta"><a class="cta" href="#">Quero ser Revendedor</a></div>
  </div>
</section>

<!-- Diferenciais -->
<section id="diferenciais">
  <div class="wrap">
    <h2 class="section-title">Diferenciais GO Cine</h2>
    <div class="features">
      <div class="feature"><div class="icon">🎞️</div><div><strong>Conteúdo vasto</strong><div class="muted">Atualizado constantemente</div></div></div>
      <div class="feature"><div class="icon">⚡</div><div><strong>Servidor rápido</strong><div class="muted">Conexões estáveis</div></div></div>
      <div class="feature"><div class="icon">🛠️</div><div><strong>Fácil instalação</strong><div class="muted">Guias e suporte</div></div></div>
      <div class="feature"><div class="icon">🔁</div><div><strong>Migração gratuita</strong><div class="muted">Sem consumo de créditos</div></div></div>
    </div>
  </div>
</section>

  </main>  <footer>
    <div class="wrap footer-grid">
      <div>
        <span class="placeholder-logo" aria-hidden="true"></span>
        <div class="muted" style="margin-top:8px">© GO Cine IPTV — Todos os direitos reservados</div>
      </div><div class="footer-links">
    <a href="#planos">Planos</a>
    <a href="#aplicativos">Aplicativos</a>
    <a href="#migracao">Migração</a>
    <a href="#loja">Loja</a>
    <a href="#suporte">Contato</a>
  </div>

  <div style="text-align:right">
    <div class="muted">WhatsApp</div>
    <div style="margin-top:8px"><a class="whatsapp-btn" href="https://wa.me/message/XVWFKIO26APKP1">Abrir WhatsApp</a></div>
  </div>
</div>

  </footer></body>
</html>
