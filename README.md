<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZAIRA MODAS | Moda Feminina</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,500&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  /* ============================================================
     TOKENS DE DESIGN — cores, fontes e espaçamentos da marca
     ============================================================ */
  :root{
    --vinho: #3b1420;
    --vinho-escuro: #220a12;
    --vinho-suave: #5c2233;
    --dourado: #c9a15a;
    --dourado-claro: #e6cf9a;
    --creme: #faf6f0;
    --creme-escuro: #f1e6d6;
    --tinta: #241a17;
    --branco: #ffffff;
    --sombra: 0 20px 50px rgba(34,10,18,.12);
    --radius: 2px;
    --serif: 'Cormorant Garamond', serif;
    --sans: 'Jost', sans-serif;
  }

  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family: var(--sans);
    color: var(--tinta);
    background: var(--creme);
    -webkit-font-smoothing: antialiased;
    overflow-x:hidden;
  }
  img{max-width:100%; display:block;}
  a{color:inherit; text-decoration:none;}
  button{font-family:inherit; cursor:pointer; border:none; background:none;}
  ul{list-style:none;}
  h1,h2,h3{font-family:var(--serif); font-weight:600; line-height:1.05;}
  .eyebrow{
    font-family:var(--sans); font-size:.72rem; letter-spacing:.28em;
    text-transform:uppercase; color:var(--dourado); font-weight:500;
  }
  .container{max-width:1180px; margin:0 auto; padding:0 24px;}
  .btn{
    display:inline-flex; align-items:center; justify-content:center; gap:8px;
    padding:14px 34px; font-size:.78rem; letter-spacing:.16em; text-transform:uppercase;
    font-weight:500; border:1px solid transparent; transition:.3s ease; white-space:nowrap;
  }
  .btn-primario{background:var(--vinho); color:var(--creme);}
  .btn-primario:hover{background:var(--vinho-escuro);}
  .btn-outline{background:transparent; border:1px solid var(--vinho); color:var(--vinho);}
  .btn-outline:hover{background:var(--vinho); color:var(--creme);}
  .btn-dourado{background:var(--dourado); color:var(--vinho-escuro);}
  .btn-dourado:hover{background:var(--dourado-claro);}
  .btn:disabled{opacity:.4; cursor:not-allowed;}

  /* watermark do monograma "Z", elemento de assinatura da marca */
  .marca-agua{
    position:absolute; inset:0; pointer-events:none; opacity:.06;
    background-image: radial-gradient(circle, transparent 60%, transparent 60%),
      repeating-linear-gradient(135deg, transparent 0 90px, var(--dourado) 90px 91px);
  }

  /* ============================================================
     CABEÇALHO
     ============================================================ */
  header{
    position:sticky; top:0; z-index:200; background:rgba(250,246,240,.94);
    backdrop-filter:blur(8px); border-bottom:1px solid rgba(59,20,32,.08);
  }
  .nav-wrap{display:flex; align-items:center; justify-content:space-between; padding:14px 24px; max-width:1180px; margin:0 auto;}
  .logo{display:flex; align-items:center; gap:12px;}
  .logo .anel{
    width:46px; height:46px; border-radius:50%; border:1.5px solid var(--dourado);
    display:flex; align-items:center; justify-content:center; position:relative; flex-shrink:0;
    background:var(--vinho);
  }
  .logo .anel::before{
    content:''; position:absolute; inset:4px; border:1px solid rgba(201,161,90,.5); border-radius:50%;
  }
  .logo .anel span{font-family:var(--serif); font-style:italic; color:var(--dourado-claro); font-size:1.35rem;}
  .logo .texto-marca{line-height:1.1;}
  .logo .texto-marca .nome{font-family:var(--serif); font-size:1.15rem; letter-spacing:.14em; color:var(--vinho); font-weight:600;}
  .logo .texto-marca .sub{font-size:.6rem; letter-spacing:.32em; color:var(--vinho-suave); text-transform:uppercase;}

  nav ul{display:flex; gap:34px;}
  nav a{font-size:.78rem; letter-spacing:.1em; text-transform:uppercase; font-weight:500; position:relative; padding-bottom:4px;}
  nav a::after{content:''; position:absolute; left:0; bottom:0; height:1px; width:0; background:var(--dourado); transition:.3s;}
  nav a:hover::after{width:100%;}

  .acoes-header{display:flex; align-items:center; gap:20px;}
  .icone-btn{position:relative; display:flex; align-items:center;}
  .badge-carrinho{
    position:absolute; top:-8px; right:-9px; background:var(--vinho); color:var(--creme);
    font-size:.62rem; width:17px; height:17px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-weight:600;
  }
  .menu-mobile-btn{display:none;}

  /* ============================================================
     SEÇÃO 1 — HERO
     ============================================================ */
  .hero{
    position:relative; min-height:86vh; display:flex; align-items:center;
    background: linear-gradient(155deg, var(--vinho-escuro) 0%, var(--vinho) 55%, var(--vinho-suave) 100%);
    overflow:hidden;
  }
  .hero-imagem-bg{
    position:absolute; inset:0; background-size:cover; background-position:center;
  }
  /* Para colocar a foto principal: troque o valor de background-image abaixo pela sua imagem
     (ex.: url('imagens/hero.jpg')). Enquanto estiver vazio, aparece o degradê + textura. */
  .hero-imagem-bg{ background-image: url(''); }
  .hero-overlay{ position:absolute; inset:0; background:linear-gradient(90deg, rgba(34,10,18,.86) 0%, rgba(34,10,18,.55) 55%, rgba(34,10,18,.15) 100%);}
  .hero .marca-agua{opacity:.08;}
  .hero-conteudo{position:relative; z-index:2; max-width:640px; padding:0 24px;}

  /* animação do nome da marca, letra por letra */
  .nome-animado{
    font-family:var(--serif); font-style:italic; font-weight:600;
    font-size:clamp(2.2rem, 6.5vw, 3.6rem); color:var(--dourado-claro);
    letter-spacing:.03em; margin-bottom:6px; white-space:normal;
  }
  .nome-animado .letra{
    display:inline-block; opacity:0; transform:translateY(22px);
    animation:surgirLetra .65s cubic-bezier(.2,.8,.2,1) forwards;
    transition:transform .25s cubic-bezier(.2,.8,.2,1), color .25s ease, text-shadow .25s ease;
    cursor:default;
  }
  .nome-animado .letra:hover, .nome-animado .letra.tocando{
    transform:translateY(-8px) scale(1.22) rotate(-3deg);
    color:var(--dourado);
    text-shadow:0 6px 18px rgba(201,161,90,.55);
  }
  .nome-animado .espaco{ display:inline-block; width:.3em; }
  @keyframes surgirLetra{ to{ opacity:1; transform:none; } }
  @media (prefers-reduced-motion: reduce){
    .nome-animado .letra{ animation:none; opacity:1; transform:none; }
    .nome-animado .letra:hover{ transform:none; }
  }

  /* nome do logo no cabeçalho: mesma brincadeira letra a letra, em miniatura */
  .logo .texto-marca .nome{ display:inline-flex; }
  .logo .texto-marca .nome .letra-logo{
    display:inline-block; transition:transform .2s ease, color .2s ease;
  }
  .logo .texto-marca .nome .letra-logo:hover, .logo .texto-marca .nome .letra-logo.tocando{
    transform:translateY(-3px) scale(1.18);
    color:var(--dourado);
  }
  .logo .texto-marca .nome .espaco-logo{ display:inline-block; width:.28em; }

  .hero-conteudo .eyebrow{color:var(--dourado-claro);}
  .hero-conteudo h1{
    font-size:clamp(2.6rem, 6vw, 4.6rem); color:var(--creme); margin:14px 0 20px; font-style:italic;
  }
  .hero-conteudo p{color:rgba(250,246,240,.82); font-size:1.02rem; max-width:440px; margin-bottom:34px; line-height:1.7;}
  .hero-botoes{display:flex; gap:16px; flex-wrap:wrap;}
  .hero-selo{
    position:absolute; right:60px; bottom:60px; z-index:2; width:118px; height:118px;
    border:1px solid rgba(230,207,154,.5); border-radius:50%; display:flex; align-items:center; justify-content:center;
    text-align:center; animation:girar 22s linear infinite;
  }
  .hero-selo span{font-family:var(--serif); font-size:.68rem; letter-spacing:.24em; color:var(--dourado-claro); line-height:1.6;}
  @keyframes girar{ from{transform:rotate(0)} to{transform:rotate(360deg)} }
  @media (max-width:860px){ .hero-selo{display:none;} }

  /* ============================================================
     SEÇÃO 2 — FAIXA DE VANTAGENS / PROMOÇÃO
     ============================================================ */
  .vantagens{ background:var(--vinho-escuro); padding:30px 0; }
  .vantagens .container{
    display:grid; grid-template-columns:repeat(4,1fr); gap:20px; text-align:center;
  }
  .vantagem-item{display:flex; flex-direction:column; align-items:center; gap:10px; color:var(--creme);}
  .vantagem-item svg{width:26px; height:26px; stroke:var(--dourado);}
  .vantagem-item strong{font-size:.82rem; letter-spacing:.03em; font-weight:500;}
  .vantagem-item span{font-size:.72rem; color:rgba(250,246,240,.6);}
  @media (max-width:760px){ .vantagens .container{grid-template-columns:repeat(2,1fr); row-gap:26px;} }

  /* seções gerais */
  .secao{padding:96px 0;}
  .titulo-secao{text-align:center; max-width:560px; margin:0 auto 56px;}
  .titulo-secao h2{font-size:clamp(2rem,4vw,2.7rem); color:var(--vinho); margin-top:10px;}
  .titulo-secao p{color:#7a6a63; margin-top:14px; font-size:.95rem; line-height:1.6;}

  /* ============================================================
     SEÇÃO 3 — CATEGORIAS
     ============================================================ */
  .categorias-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:22px;}
  .categoria-card{
    position:relative; aspect-ratio:3/4; overflow:hidden; cursor:pointer; background:var(--creme-escuro);
    border:1px solid rgba(59,20,32,.1);
  }
  .categoria-card .cat-imagem{
    position:absolute; inset:0; background-size:cover; background-position:center; transition:transform .6s ease;
  }
  .categoria-card:hover .cat-imagem{ transform:scale(1.06); }
  .categoria-card .placeholder-conteudo{position:absolute; inset:0; display:flex; align-items:center; justify-content:center;}
  .categoria-card .cat-overlay{
    position:absolute; inset:0; background:linear-gradient(to top, rgba(34,10,18,.75) 0%, rgba(34,10,18,0) 55%);
    display:flex; align-items:flex-end; justify-content:center; padding-bottom:22px;
  }
  .categoria-card .cat-nome{
    color:var(--creme); font-family:var(--serif); font-size:1.3rem; font-style:italic; letter-spacing:.02em;
  }
  @media (max-width:900px){ .categorias-grid{grid-template-columns:repeat(2,1fr);} }

  /* ============================================================
     SEÇÃO 4 — PRODUTOS
     ============================================================ */
  .filtros{display:flex; justify-content:center; gap:10px; flex-wrap:wrap; margin-bottom:44px;}
  .filtro-btn{
    padding:9px 22px; font-size:.72rem; letter-spacing:.14em; text-transform:uppercase;
    border:1px solid rgba(59,20,32,.25); color:var(--vinho); transition:.25s;
  }
  .filtro-btn.ativo, .filtro-btn:hover{ background:var(--vinho); color:var(--creme); border-color:var(--vinho); }

  .produtos-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:26px;}
  .produto-card{
    background:var(--branco); border:1px solid rgba(59,20,32,.08); display:flex; flex-direction:column;
    opacity:0; transform:translateY(24px); transition:opacity .6s ease, transform .6s ease, box-shadow .3s;
  }
  .produto-card.visivel{ opacity:1; transform:none; }
  .produto-card:hover{ box-shadow:var(--sombra); }

  .produto-imagem-wrap{ position:relative; aspect-ratio:3/4; background:var(--creme-escuro); overflow:hidden; }
  .produto-imagem-wrap img{ width:100%; height:100%; object-fit:cover; }
  .produto-placeholder{
    position:absolute; inset:0; display:flex; flex-direction:column; align-items:center; justify-content:center;
    gap:10px; border:1px dashed rgba(59,20,32,.28); color:var(--vinho-suave); text-align:center; padding:14px;
  }
  .produto-placeholder svg{ width:34px; height:34px; stroke:var(--dourado); }
  .produto-placeholder span{ font-size:.66rem; letter-spacing:.1em; text-transform:uppercase; }
  .tag-desconto{
    position:absolute; top:12px; left:12px; background:var(--dourado); color:var(--vinho-escuro);
    font-size:.65rem; letter-spacing:.08em; padding:5px 10px; font-weight:600;
  }

  .produto-info{ padding:18px 18px 20px; display:flex; flex-direction:column; gap:10px; flex:1; }
  .produto-categoria{ font-size:.66rem; letter-spacing:.14em; text-transform:uppercase; color:var(--dourado); }
  .produto-nome{ font-family:var(--serif); font-size:1.2rem; color:var(--vinho); line-height:1.25; }
  .produto-precos{ display:flex; align-items:baseline; gap:10px; margin-top:auto; }
  .preco-atual{ font-size:1.05rem; font-weight:600; color:var(--tinta); }
  .preco-antigo{ font-size:.85rem; color:#a99; text-decoration:line-through; }
  .produto-cta{
    margin-top:6px; padding:11px; font-size:.7rem; letter-spacing:.14em; text-transform:uppercase;
    border:1px solid var(--vinho); color:var(--vinho); transition:.25s; text-align:center;
  }
  .produto-cta:hover{ background:var(--vinho); color:var(--creme); }

  @media (max-width:980px){ .produtos-grid{grid-template-columns:repeat(2,1fr);} }
  @media (max-width:560px){ .produtos-grid{grid-template-columns:1fr;} }

  /* ============================================================
     MODAL DE PRODUTO (tamanho / cor / valor / comprar)
     ============================================================ */
  .modal-fundo{
    position:fixed; inset:0; background:rgba(34,10,18,.55); z-index:400; display:none;
    align-items:center; justify-content:center; padding:20px; backdrop-filter:blur(3px);
  }
  .modal-fundo.aberto{ display:flex; animation:fade .25s ease; }
  @keyframes fade{ from{opacity:0} to{opacity:1} }
  .modal-caixa{
    background:var(--creme); max-width:840px; width:100%; max-height:92vh; overflow:auto;
    display:grid; grid-template-columns:1fr 1fr; position:relative; box-shadow:0 30px 80px rgba(0,0,0,.3);
  }
  @media (max-width:720px){ .modal-caixa{ grid-template-columns:1fr; } }
  .modal-fechar{
    position:absolute; top:16px; right:16px; z-index:5; width:34px; height:34px; border-radius:50%;
    background:var(--branco); display:flex; align-items:center; justify-content:center; box-shadow:0 4px 12px rgba(0,0,0,.15);
  }
  .modal-imagem{ background:var(--creme-escuro); position:relative; min-height:320px; }
  .modal-imagem img{ width:100%; height:100%; object-fit:cover; position:absolute; inset:0; }
  .modal-detalhes{ padding:38px 34px; display:flex; flex-direction:column; }
  .modal-detalhes .produto-categoria{ margin-bottom:8px; }
  .modal-detalhes h3{ font-family:var(--serif); font-size:1.8rem; color:var(--vinho); margin-bottom:12px; }
  .modal-precos{ display:flex; align-items:baseline; gap:12px; margin-bottom:22px; }
  .modal-precos .preco-atual{ font-size:1.5rem; }
  .modal-descricao{ font-size:.86rem; line-height:1.7; color:#6b5b53; margin-bottom:22px; }

  .grupo-opcao{ margin-bottom:22px; }
  .grupo-opcao label{ display:block; font-size:.7rem; letter-spacing:.14em; text-transform:uppercase; color:var(--vinho-suave); margin-bottom:10px; }
  .opcoes-lista{ display:flex; gap:10px; flex-wrap:wrap; }
  .opcao-btn{
    padding:9px 16px; border:1px solid rgba(59,20,32,.3); font-size:.8rem; color:var(--tinta); transition:.2s;
  }
  .opcao-btn.selecionado{ background:var(--vinho); border-color:var(--vinho); color:var(--creme); }
  .opcao-btn:hover{ border-color:var(--vinho); }

  .qtd-wrap{ display:flex; align-items:center; border:1px solid rgba(59,20,32,.3); width:fit-content; }
  .qtd-wrap button{ width:38px; height:38px; font-size:1rem; color:var(--vinho); }
  .qtd-wrap span{ width:38px; text-align:center; font-size:.9rem; }

  .modal-acoes{ display:flex; gap:12px; margin-top:auto; padding-top:20px; flex-wrap:wrap; }
  .modal-acoes .btn{ flex:1; min-width:160px; }
  .aviso-selecao{ font-size:.75rem; color:#a13b3b; margin-top:8px; display:none; }
  .aviso-selecao.mostrar{ display:block; }

  /* ============================================================
     CARRINHO LATERAL
     ============================================================ */
  .carrinho-fundo{
    position:fixed; inset:0; background:rgba(34,10,18,.5); z-index:500; display:none;
  }
  .carrinho-fundo.aberto{ display:block; }
  .carrinho-painel{
    position:fixed; top:0; right:-420px; width:min(420px,100%); height:100%; background:var(--creme);
    z-index:501; transition:right .35s ease; display:flex; flex-direction:column; box-shadow:-10px 0 40px rgba(0,0,0,.2);
  }
  .carrinho-painel.aberto{ right:0; }
  .carrinho-cabecalho{ padding:24px; border-bottom:1px solid rgba(59,20,32,.1); display:flex; justify-content:space-between; align-items:center; }
  .carrinho-cabecalho h3{ font-family:var(--serif); color:var(--vinho); font-size:1.4rem; }
  .carrinho-itens{ flex:1; overflow:auto; padding:20px 24px; }
  .carrinho-item{ display:flex; gap:14px; padding:16px 0; border-bottom:1px solid rgba(59,20,32,.08); }
  .carrinho-item-img{ width:70px; height:88px; background:var(--creme-escuro); flex-shrink:0; overflow:hidden; position:relative; }
  .carrinho-item-img img{ width:100%; height:100%; object-fit:cover; }
  .carrinho-item-info{ flex:1; }
  .carrinho-item-info h4{ font-size:.92rem; font-family:var(--serif); color:var(--vinho); margin-bottom:4px; }
  .carrinho-item-info p{ font-size:.75rem; color:#8a7a72; margin-bottom:4px; }
  .carrinho-item-remover{ font-size:.7rem; letter-spacing:.06em; text-transform:uppercase; color:#a13b3b; text-decoration:underline; }
  .carrinho-vazio{ text-align:center; padding:60px 20px; color:#8a7a72; font-size:.9rem; }
  .carrinho-rodape{ padding:22px 24px; border-top:1px solid rgba(59,20,32,.1); }
  .carrinho-total{ display:flex; justify-content:space-between; font-family:var(--serif); font-size:1.2rem; color:var(--vinho); margin-bottom:16px; }

  .carrinho-frete{ margin-bottom:16px; }
  .carrinho-frete label{ display:block; font-size:.68rem; letter-spacing:.1em; text-transform:uppercase; color:var(--vinho-suave); margin-bottom:6px; }
  .frete-linha{ display:flex; gap:8px; }
  .frete-linha input{
    flex:1; border:1px solid rgba(59,20,32,.18); border-radius:2px; padding:10px 12px;
    font-family:var(--sans); font-size:.85rem; outline:none; background:var(--creme);
  }
  .frete-linha input:focus{ border-color:var(--dourado); }
  .frete-linha button{
    padding:10px 16px; background:var(--vinho); color:var(--creme); border:none;
    font-size:.72rem; letter-spacing:.08em; text-transform:uppercase; cursor:pointer; transition:.25s;
  }
  .frete-linha button:hover{ background:var(--vinho-escuro); }
  .frete-resultado{ font-size:.78rem; color:#7a6a63; margin-top:8px; min-height:16px; }
  .frete-resultado .frete-gratis{ color:#2e7d4f; font-weight:600; }
  .frete-resultado .frete-valor{ color:var(--vinho); font-weight:600; }
  .frete-resultado .frete-erro{ color:#b3392f; }
  .frete-resultado .frete-carregando{ color:var(--vinho-suave); }

  /* ============================================================
     RODAPÉ
     ============================================================ */
  footer{ background:var(--vinho-escuro); color:rgba(250,246,240,.75); padding:64px 0 24px; }
  .rodape-grid{ display:grid; grid-template-columns:1.4fr 1fr 1fr; gap:40px; margin-bottom:40px; }
  .rodape-grid h4{ color:var(--dourado-claro); font-size:.78rem; letter-spacing:.14em; text-transform:uppercase; margin-bottom:18px; font-weight:500; }
  .rodape-grid p, .rodape-grid a{ font-size:.86rem; line-height:2; color:rgba(250,246,240,.7); }
  .rodape-logo{ display:flex; align-items:center; gap:12px; margin-bottom:16px; }
  .rodape-social{ display:flex; gap:14px; margin-top:16px; }
  .rodape-social a{ width:36px; height:36px; border:1px solid rgba(230,207,154,.4); border-radius:50%; display:flex; align-items:center; justify-content:center; }
  .rodape-social svg{ width:16px; height:16px; stroke:var(--dourado-claro); }
  .linha-fina{ border-top:1px solid rgba(230,20
