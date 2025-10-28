# Sossa33.github.io
Vehicules boutique
· html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Boutique véhicules — GTA RP</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#ff7a18;--muted:#94a3b8;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,Arial}
    body{margin:0;min-height:100vh;background:linear-gradient(180deg,#071028 0%, #0f1724 100%);color:#e6eef8}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 24px;background:linear-gradient(90deg, rgba(255,255,255,0.02), transparent);backdrop-filter: blur(6px)}
    header h1{font-size:18px;margin:0}
    .container{max-width:1100px;margin:28px auto;padding:16px}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:20px}
    .card{background:var(--card);padding:14px;border-radius:12px;box-shadow:0 4px 20px rgba(0,0,0,0.4);display:flex;flex-direction:column}
    .thumb{height:160px;border-radius:10px;overflow:hidden;margin-bottom:10px}
    .thumb img{width:100%;height:100%;object-fit:cover}
    .meta{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
    .price{font-weight:700;color:var(--accent)}
    .btn{padding:8px 12px;border-radius:8px;border:none;background:var(--accent);color:#000;font-weight:700;cursor:pointer}
  </style>
</head>
<body>
  <header>
    <h1>Boutique véhicules — GTA RP</h1>
  </header>


  <main class="container">
    <section class="grid">
      <div class="card">
        <div class="thumb">
          <img src="/image/9029b61f-f4c8-4c04-ad84-913e09c90f56.png" alt="Lamborghini Autentica" />
        </div>
        <div class="meta">
          <strong>Lamborghini Autentica</strong>
          <span class="price">15€</span>
        </div>
        <button class="btn">Acheter</button>
      </div>
    </section>
  </main>
</body>
</html>
