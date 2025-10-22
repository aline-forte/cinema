<!Doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Töntide - Layout</title>

<link href="https://fonts.googleapis.com/css2?family=Creepster&family=Cinzel:wght@700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">

<style>

* { box-sizing: border-box; 
    margin: 0; 
    padding: 0; } html,body { height: 100%; 
        }

    body{
      background: radial-gradient(ellipse at top left, #0b0b0d 0%, #0f0f10 35%, #0b0b0d 100%);
      color: #fff;
      font-family: "Playfair Display", serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      display: flex;
      justify-content: center;/* mantém tudo ao centro horizontalmente */
      padding: 30px;/* espaço em volta, sem faixa amarela */
    }

    .wrap {
      width: 980px;
      max-width: calc(100% - 40px);
      background: linear-gradient(180deg, rgba(0,0,0,0.55), rgba(8,8,8,0.7));
      border-radius: 12px;
      padding: 26px 30px;
      box-shadow: 0 18px 60px rgba(0,0,0,0.65);
      backdrop-filter: blur(4px);
    }

    /*CABEÇALHO logo + menu */
    header {
      display:flex;
      align-items:center;
      gap: 22px;
      margin-bottom: 24px;
    }

    /* logo (ícone + texto) */
    .logo {
      display:flex;
      align-items:center;
      gap: 10px;
    }
    
    .logo .icon {
      width:44px; height:44px; border-radius:50%;
      background: linear-gradient(180deg,#fff,#e6e6e6);
      display:flex; align-items:center; justify-content:center;
      color:#111; font-weight:900; font-size:22px;
      box-shadow:0 6px 18px rgba(0,0,0,0.6);
    }
    .logo .text {
      font-size:28px;
      color:#fff;
      font-weight:700;
      letter-spacing:0.6px;
    }

    /* menu superior com separador '|' */
    nav {
      margin-left: auto;               /* empurra para a direita */
      color: #dcdcdc;
      font-size:13px;
      letter-spacing: 1.2px;
      opacity: 0.9;
    }
    /* separador | com espaço */
    nav span.sep { color:#bdbdbd; margin: 0 10px; }

    /* ===================== HERO: 3 PÔSTERES GRANDES ===================== */
    /* Grid que segura os 3 posters maiores */
    .hero {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      margin-bottom: 44px;
    }

    /* Cada poster */
    .poster {
      position: relative;
      border-radius: 12px;
      height: 420px;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0,0,0,0.6);
      border: 1px solid rgba(255,255,255,0.03);
      display:flex;
      align-items:flex-end;            /* label ficará embaixo */
      justify-content:center;
      background-size: cover;
      background-position: center;
    }

    /* camada escura sutil sobre a imagem (para contraste do texto) */
    .poster::after {
      content: "";
      position:absolute; inset:0;
      background: linear-gradient(180deg, rgba(0,0,0,0.0) 20%, rgba(0,0,0,0.62) 100%);
      z-index:1;
    }

    /* ===================== RÓTULO (texto grande vermelho sobre o pôster) ===================== */
    .poster .label {
      position: relative;
      z-index:2;
      font-size:34px;                   /* tamanho da letra do título na imagem */
      margin-bottom:18px;
      text-align:center;
      display:block;
      width:100%;
      text-shadow: 0 6px 12px rgba(0,0,0,0.7);
      letter-spacing:2px;
    }

    /* === Essa parte é do Horror === */
    .poster.horror .label {
      font-family: 'Creepster', cursive; /* fonte "assustadora" */
      color: #ff2b2b;                    /* vermelho forte */
    }

    /* === Essa parte é do Comedy === */
    .poster.comedy .label {
      font-family: 'Cinzel', serif;     /* fonte forte com serif decorativa */
      color: #ff6b2b;                    /* laranja-avermelhado */
      text-transform: uppercase;
      letter-spacing: 3px;
      /* contorno sutil com sombra para ficar parecido com a sua foto */
      text-shadow:
        0 2px 0 rgba(0,0,0,0.7),
        0 6px 10px rgba(0,0,0,0.6);
    }

    /* === Essa parte é do Romance === */
    .poster.romance .label {
      font-family: 'Cinzel', serif;
      color: #ff2b2b;
      letter-spacing: 2px;
    }

    /* ===================== SEÇÃO "CATEGORIE" COM LUPA À DIREITA ===================== */
    .section-head {
      display:flex;
      align-items:center;
      justify-content:space-between; /* titulo à esquerda, lupa à direita */
      margin-bottom: 18px;
      padding: 0 4px;
    }

    /* Título CATEGORIE */
    /* Essa parte é do titulo CATEGORIE */
    .section-head h2 {
      font-size: 26px;
      letter-spacing: 1px;
      color: #fff;
      font-weight: 700;
    }

    /* Ícone de busca (lupa) - SVG estilizado parecido com sua imagem */
    .search {
      width:48px; height:48px;
      border-radius:10px;
      display:flex; align-items:center; justify-content:center;
      background: rgba(255,255,255,0.02);
      border: 1px solid rgba(255,255,255,0.03);
      box-shadow: 0 6px 16px rgba(0,0,0,0.45);
    }
    /* diminui a opacidade do ícone para combinar */
    .search svg { width:22px; height:22px; opacity:0.95; }

    /* ===================== GRADE DE FILMES (cards) ===================== */
    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .card {
      height: 170px;
      border-radius: 12px;
      overflow: hidden;
      background: linear-gradient(180deg, #151515, #0f0f0f);
      display:flex;
      align-items:center;
      justify-content:center;
      border: 1px solid rgba(255,255,255,0.025);
      box-shadow: 0 12px 30px rgba(0,0,0,0.5);
    }

    .card .card-title {
      color:#fff;
      font-weight:700;
      font-size:16px;
    }

    /* ===================== RESPONSIVIDADE SIMPLES ===================== */
    @media (max-width: 980px) {
      .wrap { width: 92%; padding: 18px; }
      .hero { grid-template-columns: 1fr; }
      .grid { grid-template-columns: repeat(2, 1fr); }
    }
    @media (max-width: 600px) {
      .grid { grid-template-columns: 1fr; }
      .poster { height: 360px; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <!-- ============ CABEÇALHO ============ -->
    <header>
      <!-- LOGO: ícone + texto 'töntide' -->
      <div class="logo" aria-hidden="false">
        <div class="icon">t</div>
        <div class="text">töntide</div>
      </div>

      <!-- MENU superior com separador '|' -->
      <nav aria-label="menu-principal">
        Sighps <span class="sep">|</span>
        Viduo <span class="sep">|</span>
        Blung <span class="sep">|</span>
        Hiiy <span class="sep">|</span>
        Tegarts <span class="sep">|</span>
        Apels
      </nav>
    </header>

    <!-- ============ PÔSTERES PRINCIPAIS ============ -->
    <section class="hero" aria-label="destaques">
      <!-- POSTER HORROR -->
      <!-- Essa parte é do Horror -->
      <article class="poster horror" style="background-image: url('https://images.unsplash.com/photo-1516834474-48a5a7f1c8d1?auto=format&fit=crop&w=900&q=80');">
        <span class="label">HORROR</span>
      </article>

      <!-- POSTER COMEDY -->
      <!-- Essa parte é do Comedy -->
      <article class="poster comedy" style="background-image: url('https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=900&q=80');">
        <span class="label">COMEDY</span>
      </article>

      <!-- POSTER ROMANCE -->
      <!-- Essa parte é do Romance -->
      <article class="poster romance" style="background-image: url('https://images.unsplash.com/photo-1524504388940-b1c1722653e1?auto=format&fit=crop&w=900&q=80');">
        <span class="label">ROMANCE</span>
      </article>
    </section>

    <!-- ============ CABEÇALHO DA SEÇÃO CATEGORIE (titulo + lupa) ============ -->
    <div class="section-head">
      <!-- Título: CATEGORIE -->
      <h2>CATEGORIE</h2>

      <!-- Lupa (SVG custom para parecer com sua imagem) -->
      <div class="search" title="Pesquisar">
        <!-- SVG simples: círculo + cabo -->
        <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="11" cy="11" r="6"></circle>
          <line x1="20.5" y1="20.5" x2="16" y2="16"></line>
        </svg>
      </div>
    </div>

    <!-- ============ GRADE DE CARDS (CATEGORIE) ============ -->
    <section class="grid" aria-label="lista-filmes">
      <!-- Card 1 -->
      <article class="card">
        <div class="card-title">Amarinto</div>
      </article>

      <!-- Card 2 -->
      <article class="card">
        <div class="card-title">Filme 2</div>
      </article>

      <!-- Card 3 -->
      <article class="card">
        <div class="card-title">Filme 3</div>
      </article>
    </section>
  </div>
</body>
</html>
