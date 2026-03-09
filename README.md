<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🦊 Leicester City FM26</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap');
:root{
  --blue:#1c3f8c;--blue-dark:#0e2456;--blue-light:#ebf0fb;--blue-mid:#c5d4f5;
  --gold:#d4960a;--gold-light:#fef7e0;--gold-bright:#f5c030;
  --bg:#f2f4f9;--surface:#ffffff;--surface2:#f8f9fd;
  --text:#18243d;--text2:#5a6d90;--text3:#9aaac8;
  --green:#15803d;--green-bg:#dcfce7;
  --red:#dc2626;--red-bg:#fee2e2;
  --orange:#c2410c;--orange-bg:#ffedd5;
  --purple:#6d28d9;--purple-bg:#ede9fe;
  --border:#dde4f2;--border2:#c8d3ec;
  --shadow:0 1px 3px rgba(28,63,140,.1);
  --shadow-lg:0 8px 24px rgba(28,63,140,.15);
  --r:10px;--r2:6px;
}
*{margin:0;padding:0;box-sizing:border-box}
html,body{height:100%;font-family:'Inter',sans-serif;background:var(--bg);color:var(--text);font-size:13px;overflow:hidden}
.app{display:flex;flex-direction:column;height:100vh}

/* HEADER */
header{flex-shrink:0;background:var(--blue-dark);border-bottom:3px solid var(--gold-bright);padding:10px 20px;display:flex;align-items:center;gap:14px;box-shadow:0 2px 12px rgba(0,0,0,.25)}
.logo{font-family:'Bebas Neue',cursive;font-size:34px;color:var(--gold-bright);letter-spacing:2px;line-height:1}
.hinfo h1{font-family:'Bebas Neue',cursive;font-size:18px;letter-spacing:3px;color:#fff}
.hinfo p{font-size:10.5px;color:rgba(255,255,255,.45);font-family:'JetBrains Mono',monospace}
.hright{margin-left:auto;display:flex;align-items:center;gap:8px}
.date-badge{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15);border-radius:6px;padding:5px 11px;font-family:'JetBrains Mono',monospace;font-size:11px;color:rgba(255,255,255,.6);text-align:right}
.date-badge b{font-size:12px;display:block;color:var(--gold-bright)}

/* NAV */
nav{flex-shrink:0;background:var(--surface);border-bottom:1px solid var(--border);display:flex;overflow-x:auto;padding:0 16px;box-shadow:var(--shadow)}
nav button{background:none;border:none;color:var(--text2);font-family:'Inter',sans-serif;font-size:12.5px;font-weight:500;padding:11px 15px;cursor:pointer;border-bottom:2px solid transparent;white-space:nowrap;transition:all .18s}
nav button:hover{color:var(--blue)}
nav button.active{color:var(--blue);border-bottom-color:var(--blue);font-weight:700}

/* CONTENT */
.content{flex:1;overflow-y:auto;padding:16px 20px;max-width:1440px;width:100%;margin:0 auto}
.tab{display:none}.tab.active{display:block}

/* GRIDS */
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}
.gstat{display:grid;grid-template-columns:repeat(8,1fr);gap:8px;margin-bottom:16px}

/* STAT CARDS */
.sc{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:12px 8px;text-align:center;box-shadow:var(--shadow)}
.sc .v{font-family:'Bebas Neue',cursive;font-size:30px;line-height:1;color:var(--blue)}
.sc .l{font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:.8px;margin-top:2px;font-weight:600}
.sc.gn .v{color:var(--green)}.sc.rd .v{color:var(--red)}.sc.go .v{color:var(--gold)}

/* SECTION TITLE */
.sec{font-weight:700;font-size:11.5px;text-transform:uppercase;letter-spacing:1.5px;color:var(--blue);margin:18px 0 10px;display:flex;align-items:center;gap:8px}
.sec::after{content:'';flex:1;height:1px;background:var(--border)}

/* CALLOUT */
.cal{border-radius:var(--r2);padding:10px 14px;margin-bottom:12px;font-size:12.5px;border-left:3px solid;display:flex;gap:10px}
.cal.go{background:var(--gold-light);border-color:var(--gold);color:#78580a}
.cal.rd{background:var(--red-bg);border-color:var(--red);color:#7f1d1d}
.cal.bl{background:var(--blue-light);border-color:var(--blue);color:var(--blue-dark)}
.cal.gn{background:var(--green-bg);border-color:var(--green);color:#14532d}
.cal b{font-weight:700}

/* TABLES */
.tw{overflow-x:auto;border-radius:var(--r);border:1px solid var(--border);background:var(--surface);box-shadow:var(--shadow);margin-bottom:14px}
table{width:100%;border-collapse:collapse;font-size:12px}
thead th{background:var(--blue);color:#fff;font-size:10px;font-weight:700;letter-spacing:.8px;padding:8px 10px;text-align:left;white-space:nowrap;text-transform:uppercase}
tbody tr{border-bottom:1px solid var(--border)}
tbody tr:last-child{border:none}
tbody tr:hover{background:var(--surface2)}
tbody td{padding:8px 10px;vertical-align:middle;white-space:nowrap}
.dim{color:var(--text2);font-size:11.5px}
.mono{font-family:'JetBrains Mono',monospace;font-size:11px}

/* BADGES */
.b{display:inline-flex;align-items:center;padding:2px 8px;border-radius:20px;font-size:10.5px;font-weight:600}
.bv{background:var(--green-bg);color:var(--green)}
.bn{background:#fef9c3;color:#854d0e}
.bd{background:var(--red-bg);color:var(--red)}
.bdom{background:var(--blue-light);color:var(--blue)}
.bext{background:var(--orange-bg);color:var(--orange)}
.bcup{background:var(--purple-bg);color:var(--purple)}
.bam{background:#f1f5f9;color:#64748b}
.btit{background:var(--green-bg);color:var(--green)}
.brot{background:var(--blue-light);color:var(--blue)}
.besp{background:var(--purple-bg);color:var(--purple)}
.bimp{background:var(--gold-light);color:#92400e}
.bble{background:var(--red-bg);color:var(--red)}
.bpin{background:var(--green-bg);color:var(--green)}
.bpout{background:#f1f5f9;color:#64748b}
.bprop{background:var(--blue-light);color:var(--blue)}
.bvente{background:var(--red-bg);color:var(--red)}

/* ATTRS */
.at{display:inline-block;font-family:'JetBrains Mono',monospace;font-size:11px;font-weight:700;width:24px;text-align:center;border-radius:3px;padding:1px 0}
.atf{background:#fecdd3;color:#9f1239}
.atg{background:#fef08a;color:#713f12}
.ata{color:var(--text3)}

/* STARS */
.stars{color:var(--gold);font-size:12px;letter-spacing:-1px}
.stars .ds{color:#d1d5db}

/* INPUTS */
input[type=text],input[type=number],select,textarea{
  background:var(--surface2);border:1px solid var(--border2);border-radius:var(--r2);
  color:var(--text);font-family:'Inter',sans-serif;font-size:12px;padding:5px 9px;outline:none;transition:border .15s}
input:focus,select:focus,textarea:focus{border-color:var(--blue);background:#fff;box-shadow:0 0 0 3px var(--blue-light)}
input[type=number]{width:36px;text-align:center;font-family:'JetBrains Mono',monospace;font-weight:700;padding:4px 2px}
.wi{width:100%}
textarea{resize:vertical;width:100%;min-height:65px}

/* BUTTONS */
.btn{background:var(--blue);color:#fff;border:none;border-radius:var(--r2);font-size:12px;font-weight:600;padding:6px 13px;cursor:pointer;transition:all .15s;display:inline-flex;align-items:center;gap:5px}
.btn:hover{background:var(--blue-dark);transform:translateY(-1px);box-shadow:var(--shadow-lg)}
.btn.go{background:var(--gold);color:#fff}.btn.go:hover{background:var(--gold);}
.btn.gh{background:transparent;border:1px solid var(--border2);color:var(--text2);box-shadow:none}
.btn.gh:hover{border-color:var(--blue);color:var(--blue);background:var(--blue-light)}
.btn.dn{background:var(--red);color:#fff}.btn.dn:hover{background:#b91c1c}
.btn.sm{padding:3px 9px;font-size:10.5px}
.brow{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-bottom:12px}

/* NEXT MATCH */
.nm{background:linear-gradient(120deg,var(--blue-dark),var(--blue));border-radius:var(--r);padding:14px 18px;display:flex;align-items:center;gap:14px;margin-bottom:14px;box-shadow:var(--shadow-lg)}
.nmvs{font-family:'Bebas Neue',cursive;font-size:26px;color:#fff;flex:1}
.nmvs em{color:var(--gold-bright);font-style:normal}
.nmmeta{font-size:11px;color:rgba(255,255,255,.6);font-family:'JetBrains Mono',monospace;margin-top:3px}

/* BUDGET */
.bcrd{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:16px;box-shadow:var(--shadow)}
.brow2{display:flex;justify-content:space-between;margin-bottom:5px}
.blbl{font-size:12px;color:var(--text2);font-weight:500}
.bval{font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:700;color:var(--blue)}
.btrack{background:var(--surface2);border-radius:99px;height:7px;overflow:hidden;margin:8px 0 12px;border:1px solid var(--border)}
.bfill{height:100%;border-radius:99px;background:linear-gradient(90deg,var(--blue),var(--gold-bright));transition:width .4s}
.btot{padding-top:12px;border-top:1px solid var(--border);margin-top:4px}
.btot .tl{font-size:10.5px;color:var(--text3);font-weight:700;text-transform:uppercase;letter-spacing:.8px}
.btot .tn{font-family:'JetBrains Mono',monospace;font-size:20px;font-weight:700;color:var(--blue);margin-top:2px}

/* MONTHS */
.mpills{display:flex;align-items:center;gap:5px;margin-bottom:12px;flex-wrap:wrap}
.mp{padding:4px 11px;border-radius:20px;font-size:11px;font-weight:600;cursor:pointer;border:1px solid var(--border2);color:var(--text2);background:var(--surface);transition:all .15s}
.mp:hover{border-color:var(--blue);color:var(--blue)}
.mp.active{background:var(--blue);color:#fff;border-color:var(--blue)}

/* FTABS */
.ftabs{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:12px}
.ft{padding:4px 12px;border-radius:20px;font-size:11px;font-weight:600;cursor:pointer;border:1px solid var(--border2);color:var(--text2);background:var(--surface);transition:all .15s}
.ft:hover,.ft.active{background:var(--blue);color:#fff;border-color:var(--blue)}

/* MODAL */
.mbg{display:none;position:fixed;inset:0;background:rgba(10,20,50,.4);z-index:200;align-items:center;justify-content:center;backdrop-filter:blur(4px)}
.mbg.open{display:flex}
.modal{background:#fff;border-radius:14px;padding:22px;width:min(580px,96vw);max-height:90vh;overflow-y:auto;box-shadow:0 24px 64px rgba(0,0,0,.2);border:1px solid var(--border)}
.modal h2{font-size:17px;font-weight:700;color:var(--blue-dark);margin-bottom:16px}
.frow{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px}
.frow.f3{grid-template-columns:1fr 1fr 1fr}
.frow.f1{grid-template-columns:1fr}
.fg{display:flex;flex-direction:column;gap:3px}
.fl{font-size:10.5px;color:var(--text2);font-weight:700;text-transform:uppercase;letter-spacing:.5px}
.mfoot{display:flex;justify-content:flex-end;gap:8px;margin-top:16px;padding-top:14px;border-top:1px solid var(--border)}
.asec{background:var(--surface2);border:1px solid var(--border);border-radius:var(--r2);padding:12px;margin-bottom:10px}
.asec-t{font-size:10.5px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.8px;margin-bottom:10px}
.tsw{display:flex;gap:3px;margin-bottom:14px;background:var(--surface2);border-radius:var(--r2);padding:3px;border:1px solid var(--border)}
.tsb{flex:1;padding:6px;border:none;border-radius:4px;font-size:11.5px;font-weight:600;cursor:pointer;background:none;color:var(--text2);transition:all .15s}
.tsb.active{background:#fff;color:var(--blue);box-shadow:var(--shadow)}

/* IA CHAT */
.ia{position:fixed;bottom:0;right:16px;width:340px;z-index:150;transform:translateY(calc(100% - 42px));transition:transform .3s ease}
.ia.open{transform:translateY(0)}
.ia-hd{background:var(--blue-dark);color:#fff;padding:10px 14px;border-radius:12px 12px 0 0;display:flex;align-items:center;justify-content:space-between;cursor:pointer;border-bottom:2px solid var(--gold-bright)}
.ia-hd-l{display:flex;align-items:center;gap:8px;font-weight:600;font-size:12.5px}
.dot{width:8px;height:8px;background:var(--gold-bright);border-radius:50%;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.ia-body{background:#fff;border:1px solid var(--border);border-top:none;height:360px;display:flex;flex-direction:column;box-shadow:-4px 0 20px rgba(0,0,0,.12)}
.ia-msgs{flex:1;overflow-y:auto;padding:12px;display:flex;flex-direction:column;gap:8px}
.msg{max-width:88%;padding:8px 11px;border-radius:10px;font-size:12px;line-height:1.55}
.msg.u{background:var(--blue);color:#fff;align-self:flex-end;border-radius:10px 10px 2px 10px}
.msg.a{background:var(--surface2);color:var(--text);align-self:flex-start;border-radius:10px 10px 10px 2px;border:1px solid var(--border)}
.msg.a b{color:var(--blue)}
.ia-in{display:flex;gap:6px;padding:10px;border-top:1px solid var(--border);background:#fafbff}
.ia-in input{flex:1;border-radius:20px;padding:7px 13px;font-size:12px}
.ia-in button{border-radius:20px;padding:6px 12px}
.typing{display:flex;gap:4px;padding:8px 11px;background:var(--surface2);border-radius:10px;border:1px solid var(--border);width:fit-content}
.typing span{width:5px;height:5px;background:var(--text3);border-radius:50%;animation:ty 1.2s infinite}
.typing span:nth-child(2){animation-delay:.2s}
.typing span:nth-child(3){animation-delay:.4s}
@keyframes ty{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-4px)}}

/* SCORE ROW */
.sr{display:flex;align-items:center;gap:4px}
.ss{color:var(--text2);font-weight:700;font-size:14px}

@media(max-width:768px){.gstat{grid-template-columns:repeat(4,1fr)}.g2,.g3{grid-template-columns:1fr}.ia{width:100%;right:0}}

/* COMPO / TERRAIN */
.slot{position:absolute;transform:translate(-50%,-50%);display:flex;flex-direction:column;align-items:center;cursor:pointer;transition:all .15s;z-index:5}
.slot-circle{width:46px;height:46px;border-radius:50%;border:2.5px solid rgba(255,255,255,.9);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;color:#fff;box-shadow:0 2px 8px rgba(0,0,0,.4);transition:all .2s;text-align:center;line-height:1.2}
.slot-circle:hover{transform:scale(1.12);box-shadow:0 4px 14px rgba(0,0,0,.5)}
.slot-name{margin-top:3px;font-size:9.5px;font-weight:700;color:#fff;text-shadow:1px 1px 3px rgba(0,0,0,.9);white-space:nowrap;max-width:70px;overflow:hidden;text-overflow:ellipsis;text-align:center}
.slot-pos{font-size:8px;color:rgba(255,255,255,.7);text-shadow:1px 1px 2px rgba(0,0,0,.8)}
.slot-circle.gk{background:radial-gradient(circle,#f59e0b,#d97706)}
.slot-circle.def{background:radial-gradient(circle,#3b82f6,#1d4ed8)}
.slot-circle.mid{background:radial-gradient(circle,#22c55e,#15803d)}
.slot-circle.att{background:radial-gradient(circle,#ef4444,#b91c1c)}
.slot-circle.empty{background:rgba(255,255,255,.12);border-style:dashed;border-color:rgba(255,255,255,.4)}
.slot-select{position:absolute;top:110%;left:50%;transform:translateX(-50%);background:#fff;border:1px solid var(--border);border-radius:8px;box-shadow:var(--shadow-lg);z-index:50;min-width:160px;max-height:200px;overflow-y:auto;display:none}
.slot-select.show{display:block}
.slot-select div{padding:7px 12px;font-size:12px;cursor:pointer;border-bottom:1px solid var(--border);white-space:nowrap}
.slot-select div:hover{background:var(--blue-light);color:var(--blue)}
.slot-select div:last-child{border:none}
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:14px;box-shadow:var(--shadow)}
@media(max-width:480px){.gstat{grid-template-columns:repeat(2,1fr)}}
</style>
</head>
<body>
<div class="app">
<header>
  <div class="logo">LCFC</div>
  <div class="hinfo"><h1>Leicester City</h1><p>Championship · 2025/26 · Mohamed</p></div>
  <div class="hright">
    <div class="date-badge"><span>En jeu</span><b id="cur-date">13 juil. 2025</b></div>
    <button class="btn go sm" onclick="openM('m-date')">📅 Avancer</button>
  </div>
</header>
<nav>
  <button class="active" onclick="goTab('dashboard',this)">📊 Dashboard</button>
  <button onclick="goTab('matchs',this)">📅 Matchs</button>
  <button onclick="goTab('effectif',this)">👥 Effectif</button>
  <button onclick="goTab('medical',this)">🏥 Médical</button>
  <button onclick="goTab('compo',this)">🟦 Compo</button>
  <button onclick="goTab('mercato',this)">🛒 Mercato</button>
  <button onclick="goTab('budget',this)">💰 Budget</button>
</nav>
<div class="content">

<!-- DASHBOARD -->
<div id="tab-dashboard" class="tab active">
  <div class="cal go" style="margin-top:4px"><span>🎯</span><div><b>Objectif :</b> Promotion directe (Top 2) · Minimum : Playoffs (Top 6)</div></div>
  <div class="gstat">
    <div class="sc"><div class="v" id="c-mj">0</div><div class="l">Matchs</div></div>
    <div class="sc"><div class="v" id="c-pts">0</div><div class="l">Points</div></div>
    <div class="sc gn"><div class="v" id="c-v">0</div><div class="l">Victoires</div></div>
    <div class="sc"><div class="v" id="c-n">0</div><div class="l">Nuls</div></div>
    <div class="sc rd"><div class="v" id="c-d">0</div><div class="l">Défaites</div></div>
    <div class="sc go"><div class="v" id="c-bm">0</div><div class="l">Buts +</div></div>
    <div class="sc rd"><div class="v" id="c-be">0</div><div class="l">Buts −</div></div>
    <div class="sc gn"><div class="v" id="c-cs">0</div><div class="l">Clean sh.</div></div>
  </div>
  <p class="sec">⚽ Prochain match</p>
  <div class="nm">
    <div>
      <div class="nmvs">LCFC <em>vs</em> <span id="nm-adv">Sheffield Wednesday</span></div>
      <div class="nmmeta" id="nm-meta">🏠 Domicile · 09/08/25 · Championship</div>
    </div>
    <span class="b bdom" id="nm-badge">DOMICILE</span>
  </div>
  <div class="g2">
    <div>
      <p class="sec">🏥 Infirmerie</p>
      <div class="tw"><table>
        <thead><tr><th>Joueur</th><th>Blessure</th><th>Gravité</th><th>Retour</th></tr></thead>
        <tbody id="dash-med"></tbody>
      </table></div>
    </div>
    <div>
      <p class="sec">⚠️ Contrats juin 2026</p>
      <div class="tw"><table>
        <thead><tr><th>Joueur</th><th>Poste</th><th>Valeur</th><th>Salaire/m</th></tr></thead>
        <tbody>
          <tr><td>B. Soumaré</td><td class="dim">MD</td><td>22M€</td><td class="mono">276K€</td></tr>
          <tr><td>R. Pereira</td><td class="dim">D (D)</td><td>17M€</td><td class="mono">376K€</td></tr>
          <tr><td>J. Carranza</td><td class="dim">BT</td><td>7.8M€</td><td class="mono">226K€</td></tr>
          <tr><td>P. Daka</td><td class="dim">BT</td><td>10.5M€</td><td class="mono">251K€</td></tr>
          <tr><td>L. Hutchinson</td><td class="dim">BT</td><td>1.4M€</td><td class="mono">251K€</td></tr>
          <tr><td>Bade Aluko</td><td class="dim">D (DG)</td><td>12.5M€</td><td class="mono">25K€</td></tr>
        </tbody>
      </table></div>
    </div>
  </div>
</div>

<!-- MATCHS -->
<div id="tab-matchs" class="tab">
  <div class="mpills" id="mpills"></div>
  <div class="brow">
    <button class="btn go" onclick="openM('m-match')">➕ Ajouter match</button>
    <select id="fc" onchange="renderMatchs()" style="padding:5px 10px">
      <option value="tous">Toutes compétitions</option>
      <option value="Championship">Championship</option>
      <option value="Coupe">Coupes</option>
      <option value="Amical">Amical</option>
    </select>
  </div>
  <div class="tw"><table>
    <thead><tr><th>#</th><th>Date</th><th>Adversaire</th><th>Lieu</th><th>Compétition</th><th>Score</th><th>Rés.</th><th>Buteurs LCFC</th><th>Notes</th><th></th></tr></thead>
    <tbody id="mb"></tbody>
  </table></div>
</div>

<!-- EFFECTIF -->
<div id="tab-effectif" class="tab">
  <div class="brow">
    <button class="btn go" onclick="openM('m-joueur')">➕ Ajouter joueur</button>
    <div class="ftabs">
      <button class="ft active" onclick="filtEff('tous',this)">Tous</button>
      <button class="ft" onclick="filtEff('propre',this)">🔵 Propres</button>
      <button class="ft" onclick="filtEff('pret-entrant',this)">🟢 Entrants</button>
      <button class="ft" onclick="filtEff('pret-sortant',this)">⬜ Sortants</button>
    </div>
  </div>
  <div class="tw"><table>
    <thead><tr>
      <th>Joueur</th><th>Poste</th><th>Âge</th><th>Nat.</th><th>Valeur</th><th>CA</th><th>CP</th>
      <th>Type</th><th>Statut</th><th>Transfert</th>
      <th>Acc</th><th>Vit</th><th>Puis</th><th>Anti</th><th>Déc</th><th>Dét</th>
      <th>Pass</th><th>CB</th><th>Dri</th><th>Fin</th><th>Tac</th><th>Mar</th>
      <th>Contrat</th><th>Club prêteur</th><th>Clause achat</th><th>Salaire/m</th><th>Notes</th><th>Actions</th>
    </tr></thead>
    <tbody id="eb"></tbody>
  </table></div>
</div>

<!-- MEDICAL -->
<div id="tab-medical" class="tab">
  <div class="cal rd"><span>🚨</span><div><b>Souttar</b> absent jusqu'en déc. 2025 — rupture tendon Achille. Recrutement DC urgent !</div></div>
  <div class="brow"><button class="btn go" onclick="openM('m-blessure');fillJsel()">➕ Blessure</button></div>
  <div class="tw"><table>
    <thead><tr><th>Joueur</th><th>Poste</th><th>Blessure</th><th>Gravité</th><th>Retour</th><th>Notes</th><th></th></tr></thead>
    <tbody id="medb"></tbody>
  </table></div>
</div>

<!-- MERCATO -->
<div id="tab-mercato" class="tab">
  <div class="cal bl"><span>🎯</span><div><b>Priorités :</b> DC physique · BT finisseur · Ailier droit véloce</div></div>
  <div class="brow">
    <button class="btn go" onclick="openM('m-cible')">➕ Cible</button>
    <button class="btn gh" onclick="openM('m-tf')">📋 Transfert réalisé</button>
  </div>
  <p class="sec">🔎 Cibles de recrutement</p>
  <div class="tw"><table>
    <thead><tr><th>Priorité</th><th>Joueur</th><th>Club</th><th>Poste</th><th>Âge</th><th>Valeur</th><th>Budget</th><th>Statut</th><th>Notes</th><th></th></tr></thead>
    <tbody id="cb"></tbody>
  </table></div>
  <p class="sec">📥 Transferts — Entrées</p>
  <div class="tw"><table>
    <thead><tr><th>Date</th><th>Joueur</th><th>Provenance</th><th>Poste</th><th>Montant</th><th>Type</th></tr></thead>
    <tbody id="tfin"></tbody>
  </table></div>
  <p class="sec">📤 Transferts — Sorties</p>
  <div class="tw"><table>
    <thead><tr><th>Date</th><th>Joueur</th><th>Destination</th><th>Poste</th><th>Montant</th><th>Type</th></tr></thead>
    <tbody id="tfout"></tbody>
  </table></div>
  <p class="sec">🔄 Prêts sortants actifs</p>
  <div class="tw"><table>
    <thead><tr><th>Joueur</th><th>Poste</th><th>Valeur</th><th>Contrat</th></tr></thead>
    <tbody>
      <tr><td>El Khannouss</td><td class="dim">M/MO</td><td>25M€</td><td class="mono">06/2028</td></tr>
      <tr><td>Jeremy Monga</td><td class="dim">MO (G)</td><td>39M€</td><td class="mono">06/2029</td></tr>
      <tr><td>Will Alves</td><td class="dim">MO (G)</td><td>30M€</td><td class="mono">06/2028</td></tr>
      <tr><td>Jake Evans</td><td class="dim">MO (D)</td><td>16.5M€</td><td class="mono">06/2028</td></tr>
      <tr><td>Woyo Coulibaly</td><td class="dim">D (DG)</td><td>18.6M€</td><td class="mono">06/2029</td></tr>
      <tr><td>H. Cartwright</td><td class="dim">MD</td><td>9.4M€</td><td class="mono">06/2026</td></tr>
      <tr><td>Jordan Ayew</td><td class="dim">BT</td><td>8.2M€</td><td class="mono">06/2026</td></tr>
    </tbody>
  </table></div>
</div>

<!-- BUDGET -->
<div id="tab-budget" class="tab">
  <div class="g2">
    <div>
      <p class="sec">💰 Budget transfert</p>
      <div class="bcrd">
        <div class="brow2"><span class="blbl">Budget initial</span><span class="bval" id="b-init">—</span></div>
        <div class="brow2"><span class="blbl">Dépensé</span><span class="bval" style="color:var(--red)" id="b-dep">0€</span></div>
        <div class="brow2"><span class="blbl">Reçu (ventes)</span><span class="bval" style="color:var(--green)" id="b-rec">+0€</span></div>
        <div class="btrack"><div class="bfill" id="b-bar" style="width:100%"></div></div>
        <div class="btot"><div class="tl">Disponible</div><div class="tn" id="b-rest">—</div></div>
        <div style="margin-top:12px;display:flex;gap:6px">
          <input type="text" id="b-inp" placeholder="Budget en € (ex: 20000000)" class="wi">
          <button class="btn sm" onclick="saveBudget()">✓</button>
        </div>
      </div>
    </div>
    <div>
      <p class="sec">💼 Masse salariale</p>
      <div class="bcrd">
        <div class="brow2"><span class="blbl">Plafond mensuel</span><span class="bval" id="s-max">—</span></div>
        <div class="brow2"><span class="blbl">Masse actuelle</span><span class="bval" id="s-cur">~3.3M€/m</span></div>
        <div class="btrack"><div class="bfill" id="s-bar" style="width:0%;background:linear-gradient(90deg,var(--green),var(--gold-bright))"></div></div>
        <div class="btot"><div class="tl">Marge dispo</div><div class="tn" id="s-marge">—</div></div>
        <div style="margin-top:12px;display:flex;gap:6px">
          <input type="text" id="s-inp" placeholder="Plafond €/mois (ex: 5000000)" class="wi">
          <button class="btn sm" onclick="saveSal()">✓</button>
        </div>
      </div>
    </div>
  </div>
  <p class="sec">📊 Récap transferts</p>
  <div class="tw"><table>
    <thead><tr><th>Type</th><th>Nb</th><th>Montant total</th></tr></thead>
    <tbody>
      <tr><td>Entrées</td><td id="ri-n">0</td><td id="ri-m">0€</td></tr>
      <tr><td>Sorties</td><td id="ro-n">0</td><td id="ro-m">0€</td></tr>
      <tr><td><b>Solde</b></td><td>—</td><td id="r-sol"><b>0€</b></td></tr>
    </tbody>
  </table></div>
</div>
<!-- COMPO -->
<div id="tab-compo" class="tab">
  <div class="g2" style="align-items:start;gap:20px">
    <div>
      <p class="sec">⚙️ Tactique</p>
      <div class="card" style="background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:14px;box-shadow:var(--shadow);margin-bottom:14px">
        <div class="brow" style="margin-bottom:10px;flex-wrap:wrap;gap:8px">
          <div style="display:flex;flex-direction:column;gap:3px;flex:1;min-width:120px">
            <div class="fl">Formation</div>
            <select id="co-form" class="wi" onchange="renderPitch()">
              <option value="4-3-3">4-3-3</option>
              <option value="4-4-2">4-4-2</option>
              <option value="4-2-3-1">4-2-3-1</option>
              <option value="3-5-2">3-5-2</option>
              <option value="5-3-2">5-3-2</option>
              <option value="4-5-1">4-5-1</option>
            </select>
          </div>
          <div style="display:flex;flex-direction:column;gap:3px;flex:1;min-width:120px">
            <div class="fl">Style de jeu</div>
            <select id="co-style" class="wi">
              <option>Pressing haut</option><option>Possession</option>
              <option>Contre-attaque</option><option>Direct</option><option>Équilibré</option>
            </select>
          </div>
          <div style="display:flex;flex-direction:column;gap:3px;flex:1;min-width:120px">
            <div class="fl">Tempo</div>
            <select id="co-tempo" class="wi">
              <option>Rapide</option><option>Normal</option><option>Lent</option>
            </select>
          </div>
        </div>
        <div style="display:flex;flex-direction:column;gap:3px;margin-bottom:10px">
          <div class="fl">Notes tactiques</div>
          <textarea id="co-notes" placeholder="Ex: 4-3-3 pressing haut, pression dès la perte de balle, DC sortent balle au sol…" style="min-height:55px"></textarea>
        </div>
        <button class="btn sm go" onclick="saveCompoNotes()">💾 Sauvegarder</button>
      </div>
      <!-- TERRAIN -->
      <div id="pitch-wrap" style="position:relative;background:linear-gradient(180deg,#2d7a2d 0%,#236b23 50%,#2d7a2d 100%);border-radius:10px;overflow:hidden;aspect-ratio:0.68;max-width:380px;margin:0 auto;box-shadow:var(--shadow-lg);border:3px solid #1a5c1a">
        <canvas id="pitch-lines" style="position:absolute;inset:0;width:100%;height:100%"></canvas>
        <div id="pitch-slots" style="position:absolute;inset:0;width:100%;height:100%"></div>
      </div>
      <div style="margin-top:10px;text-align:center">
        <button class="btn sm gh" onclick="resetCompo()">🔄 Réinitialiser compo</button>
        <button class="btn sm" onclick="renderPitch()" style="margin-left:6px">🔃 Rafraîchir</button>
      </div>
    </div>
    <div>
      <p class="sec">📋 XI titulaire</p>
      <div id="xi-list" class="tw"><table>
        <thead><tr><th>#</th><th>Poste</th><th>Joueur</th><th>CA</th><th>Statut</th><th>Note</th></tr></thead>
        <tbody id="xi-body"></tbody>
      </table></div>
      <p class="sec" style="margin-top:14px">🔁 Remplaçants (7)</p>
      <div id="rem-list" class="tw"><table>
        <thead><tr><th>#</th><th>Poste</th><th>Joueur</th><th>CA</th><th>Statut</th><th>Actions</th></tr></thead>
        <tbody id="rem-body"></tbody>
      </table></div>
    </div>
  </div>
</div>

</div><!-- /content -->
</div><!-- /app -->

<!-- IA PANEL -->
<div class="ia" id="ia-panel">
  <div class="ia-hd" onclick="toggleIA()">
    <div class="ia-hd-l"><div class="dot"></div>🤖 Assistant Coach FM</div>
    <span id="ia-chev">▲</span>
  </div>
  <div class="ia-body">
    <div class="ia-msgs" id="ia-msgs">
      <div class="msg a"><b>Salut manager ! 👋</b><br>Je suis ton assistant coach. Pose-moi des questions sur Leicester : effectif, tactique, transferts, matchs… Je vois tes données en temps réel !</div>
    </div>
    <div class="ia-in">
      <input type="text" id="ia-inp" placeholder="Ex: Qui recruter en priorité ?" onkeydown="if(event.key==='Enter')sendIA()">
      <button class="btn sm" onclick="sendIA()">→</button>
    </div>
  </div>
</div>

<!-- MODALS -->

<!-- MODIFIER JOUEUR -->
<div class="mbg" id="m-edit-joueur"><div class="modal">
  <h2>✏️ Modifier le joueur</h2>
  <input type="hidden" id="ej-id">
  <div class="tsw">
    <button class="tsb active" onclick="swEJ('infos',this)">Infos</button>
    <button class="tsb" onclick="swEJ('attrs',this)">Attributs</button>
    <button class="tsb" onclick="swEJ('contrat',this)">Contrat</button>
  </div>
  <div id="ejt-infos">
    <div class="frow"><div class="fg"><div class="fl">Nom</div><input type="text" id="ej-nom" class="wi"></div><div class="fg"><div class="fl">Poste</div><input type="text" id="ej-poste" class="wi"></div></div>
    <div class="frow f3">
      <div class="fg"><div class="fl">Âge</div><input type="number" id="ej-age" style="width:100%"></div>
      <div class="fg"><div class="fl">Nationalité</div><input type="text" id="ej-nat" class="wi"></div>
      <div class="fg"><div class="fl">Valeur</div><input type="text" id="ej-val" class="wi"></div>
    </div>
    <div class="frow f3">
      <div class="fg"><div class="fl">CA</div><select id="ej-ca" class="wi"><option value="1">⭐</option><option value="2">⭐⭐</option><option value="3">⭐⭐⭐</option><option value="4">⭐⭐⭐⭐</option><option value="5">⭐⭐⭐⭐⭐</option></select></div>
      <div class="fg"><div class="fl">CP</div><select id="ej-cp" class="wi"><option value="1">⭐</option><option value="2">⭐⭐</option><option value="3">⭐⭐⭐</option><option value="4">⭐⭐⭐⭐</option><option value="5">⭐⭐⭐⭐⭐</option></select></div>
      <div class="fg"><div class="fl">Statut</div><select id="ej-stat" class="wi"><option>Titulaire</option><option>Rotation</option><option>Important</option><option>Espoir</option><option>Blessé</option></select></div>
    </div>
    <div class="frow f1"><div class="fg"><div class="fl">Notes</div><input type="text" id="ej-notes" class="wi"></div></div>
  </div>
  <div id="ejt-attrs" style="display:none">
    <div class="asec"><div class="asec-t">⚡ Physique</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Accélération</div><input type="number" id="ej-acc" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Vitesse</div><input type="number" id="ej-vit" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Puissance</div><input type="number" id="ej-pui" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
    <div class="asec"><div class="asec-t">🧠 Mental</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Anticipation</div><input type="number" id="ej-anti" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Décisions</div><input type="number" id="ej-dec" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Détermination</div><input type="number" id="ej-det" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
    <div class="asec"><div class="asec-t">🎯 Technique</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Passes</div><input type="number" id="ej-pass" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Centres/CB</div><input type="number" id="ej-cb" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Dribbles</div><input type="number" id="ej-dri" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Finition</div><input type="number" id="ej-fin" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Tacles</div><input type="number" id="ej-tac" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Marquage</div><input type="number" id="ej-mar" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
  </div>
  <div id="ejt-contrat" style="display:none">
    <div class="frow">
      <div class="fg"><div class="fl">Type contrat</div><select id="ej-type" class="wi"><option value="propre">🔵 Propre</option><option value="pret-entrant">🟢 Prêt entrant</option><option value="pret-sortant">⬜ Prêt sortant</option></select></div>
      <div class="fg"><div class="fl">Fin de contrat</div><input type="text" id="ej-ctrt" class="wi"></div>
    </div>
    <div class="frow">
      <div class="fg"><div class="fl">Club prêteur</div><input type="text" id="ej-preteur" class="wi"></div>
      <div class="fg"><div class="fl">Clause achat (€)</div><input type="text" id="ej-clause" class="wi"></div>
    </div>
    <div class="frow">
      <div class="fg"><div class="fl">Salaire/mois (€)</div><input type="text" id="ej-sal" class="wi"></div>
      <div class="fg"><div class="fl">Statut transfert</div><select id="ej-transf" class="wi"><option>Non dispo</option><option>Disponible</option><option>À vendre</option><option>Intransférable</option></select></div>
    </div>
  </div>
  <div class="mfoot">
    <button class="btn gh" onclick="closeM('m-edit-joueur')">Annuler</button>
    <button class="btn go" onclick="saveEditJoueur()">✓ Sauvegarder</button>
  </div>
</div></div>

<!-- INFIRMERIE RAPIDE depuis effectif -->
<div class="mbg" id="m-inf-rapide"><div class="modal">
  <h2>🏥 Mettre en infirmerie</h2>
  <input type="hidden" id="inf-id">
  <div class="frow"><div class="fg"><div class="fl">Joueur</div><input type="text" id="inf-nom" class="wi" readonly style="background:#f0f3fa;color:var(--text2)"></div><div class="fg"><div class="fl">Type de blessure</div><input type="text" id="inf-t" placeholder="ex: Élongation ischio" class="wi"></div></div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Gravité</div><select id="inf-g" class="wi"><option>🔴 Grave</option><option>🟠 Moyen</option><option>🟡 Léger</option></select></div>
    <div class="fg"><div class="fl">Retour estimé</div><input type="text" id="inf-r" placeholder="ex: 3 semaines" class="wi"></div>
    <div class="fg"><div class="fl">Notes</div><input type="text" id="inf-n" class="wi"></div>
  </div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-inf-rapide')">Annuler</button><button class="btn go" onclick="saveInfRapide()">🏥 Envoyer à l'infirmerie</button></div>
</div></div>

<div class="mbg" id="m-date"><div class="modal">
  <h2>📅 Avancer dans le temps</h2>
  <div class="fg"><div class="fl">Nouvelle date en jeu</div><input type="text" id="d-inp" placeholder="ex: 15 août 2025" class="wi"></div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-date')">Annuler</button><button class="btn" onclick="saveDate()">✓ OK</button></div>
</div></div>

<div class="mbg" id="m-match"><div class="modal">
  <h2>📅 Nouveau match</h2>
  <div class="frow"><div class="fg"><div class="fl">Date</div><input type="text" id="mm-date" placeholder="DD/MM/AA" class="wi"></div><div class="fg"><div class="fl">Adversaire</div><input type="text" id="mm-adv" class="wi"></div></div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Lieu</div><select id="mm-lieu" class="wi"><option value="D">🏠 Domicile</option><option value="E">✈️ Extérieur</option></select></div>
    <div class="fg"><div class="fl">Compétition</div><select id="mm-comp" class="wi"><option>Championship</option><option>Coupe EFL</option><option>FA Cup</option><option>Amical</option><option>Autre coupe</option></select></div>
    <div class="fg"><div class="fl">Score (LCFC:Adv)</div><div style="display:flex;gap:5px;align-items:center"><input type="number" id="mm-bm" min="0" max="20" placeholder="—"><span>:</span><input type="number" id="mm-be" min="0" max="20" placeholder="—"></div></div>
  </div>
  <div class="frow f1"><div class="fg"><div class="fl">Buteurs LCFC</div><input type="text" id="mm-but" placeholder="ex: Fatawu 23', Daka 67'" class="wi"></div></div>
  <div class="frow f1"><div class="fg"><div class="fl">Notes / Analyse</div><textarea id="mm-notes" placeholder="Tactique, points clés, incidents…"></textarea></div></div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-match')">Annuler</button><button class="btn go" onclick="addMatch()">✓ Ajouter</button></div>
</div></div>

<div class="mbg" id="m-joueur"><div class="modal">
  <h2>👤 Nouveau joueur</h2>
  <div class="tsw">
    <button class="tsb active" onclick="swJ('infos',this)">Infos générales</button>
    <button class="tsb" onclick="swJ('attrs',this)">Attributs FM</button>
    <button class="tsb" onclick="swJ('contrat',this)">Contrat / Prêt</button>
  </div>
  <div id="jt-infos">
    <div class="frow"><div class="fg"><div class="fl">Nom complet</div><input type="text" id="j-nom" class="wi"></div><div class="fg"><div class="fl">Poste</div><input type="text" id="j-poste" placeholder="ex: BT (C)" class="wi"></div></div>
    <div class="frow f3">
      <div class="fg"><div class="fl">Âge</div><input type="number" id="j-age" min="14" max="45" style="width:100%"></div>
      <div class="fg"><div class="fl">Nationalité 🏳️</div><input type="text" id="j-nat" placeholder="🏴󠁧󠁢󠁥󠁮󠁧󠁿" class="wi"></div>
      <div class="fg"><div class="fl">Valeur marché</div><input type="text" id="j-val" placeholder="ex: 15M€" class="wi"></div>
    </div>
    <div class="frow f3">
      <div class="fg"><div class="fl">CA actuel</div><select id="j-ca" class="wi"><option value="1">⭐</option><option value="2">⭐⭐</option><option value="3" selected>⭐⭐⭐</option><option value="4">⭐⭐⭐⭐</option><option value="5">⭐⭐⭐⭐⭐</option></select></div>
      <div class="fg"><div class="fl">CP potentiel</div><select id="j-cp" class="wi"><option value="1">⭐</option><option value="2">⭐⭐</option><option value="3">⭐⭐⭐</option><option value="4" selected>⭐⭐⭐⭐</option><option value="5">⭐⭐⭐⭐⭐</option></select></div>
      <div class="fg"><div class="fl">Statut</div><select id="j-stat" class="wi"><option>Titulaire</option><option>Rotation</option><option>Important</option><option>Espoir</option><option>Blessé</option></select></div>
    </div>
    <div class="frow f1"><div class="fg"><div class="fl">Notes</div><input type="text" id="j-notes" class="wi"></div></div>
  </div>
  <div id="jt-attrs" style="display:none">
    <div class="asec"><div class="asec-t">⚡ Physique</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Accélération</div><input type="number" id="j-acc" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Vitesse</div><input type="number" id="j-vit" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Puissance</div><input type="number" id="j-pui" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
    <div class="asec"><div class="asec-t">🧠 Mental</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Anticipation</div><input type="number" id="j-anti" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Décisions</div><input type="number" id="j-dec" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Détermination</div><input type="number" id="j-det" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
    <div class="asec"><div class="asec-t">🎯 Technique</div>
      <div class="frow f3">
        <div class="fg"><div class="fl">Passes</div><input type="number" id="j-pass" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">CB / Bals.</div><input type="number" id="j-cb" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Dribbles</div><input type="number" id="j-dri" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Finition</div><input type="number" id="j-fin" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Tacles</div><input type="number" id="j-tac" min="1" max="20" style="width:100%"></div>
        <div class="fg"><div class="fl">Marquage</div><input type="number" id="j-mar" min="1" max="20" style="width:100%"></div>
      </div>
    </div>
  </div>
  <div id="jt-contrat" style="display:none">
    <div class="frow">
      <div class="fg"><div class="fl">Type contrat</div><select id="j-type" class="wi"><option value="propre">🔵 Propre</option><option value="pret-entrant">🟢 Prêt entrant</option><option value="pret-sortant">⬜ Prêt sortant</option></select></div>
      <div class="fg"><div class="fl">Fin de contrat</div><input type="text" id="j-ctrt" placeholder="06/2027" class="wi"></div>
    </div>
    <div class="frow">
      <div class="fg"><div class="fl">Club prêteur</div><input type="text" id="j-preteur" placeholder="ex: Birmingham City" class="wi"></div>
      <div class="fg"><div class="fl">Clause d'achat (€)</div><input type="text" id="j-clause" placeholder="ex: 25000000" class="wi"></div>
    </div>
    <div class="frow">
      <div class="fg"><div class="fl">Salaire mensuel (€)</div><input type="text" id="j-sal" placeholder="ex: 80000" class="wi"></div>
      <div class="fg"><div class="fl">Statut transfert</div><select id="j-transf" class="wi"><option>Non dispo</option><option>Disponible</option><option>À vendre</option><option>Intransférable</option></select></div>
    </div>
    <div class="cal bl" style="margin-top:8px"><span>ℹ️</span><div>Pour un <b>prêt entrant</b> : renseigne le club prêteur et la clause d'achat si elle existe. Le joueur aura le badge 🟢 dans l'effectif.</div></div>
  </div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-joueur')">Annuler</button><button class="btn go" onclick="addJoueur()">✓ Ajouter à l'effectif</button></div>
</div></div>

<div class="mbg" id="m-blessure"><div class="modal">
  <h2>🏥 Nouvelle blessure</h2>
  <div class="frow"><div class="fg"><div class="fl">Joueur</div><select id="bl-j" class="wi"></select></div><div class="fg"><div class="fl">Type de blessure</div><input type="text" id="bl-t" placeholder="ex: Élongation ischio" class="wi"></div></div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Gravité</div><select id="bl-g" class="wi"><option>🔴 Grave</option><option>🟠 Moyen</option><option>🟡 Léger</option></select></div>
    <div class="fg"><div class="fl">Retour estimé</div><input type="text" id="bl-r" placeholder="ex: 3 semaines" class="wi"></div>
    <div class="fg"><div class="fl">Notes</div><input type="text" id="bl-n" class="wi"></div>
  </div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-blessure')">Annuler</button><button class="btn go" onclick="addBlessure()">✓ Ajouter</button></div>
</div></div>

<div class="mbg" id="m-cible"><div class="modal">
  <h2>🔎 Nouvelle cible</h2>
  <div class="frow"><div class="fg"><div class="fl">Nom</div><input type="text" id="ci-n" class="wi"></div><div class="fg"><div class="fl">Club actuel</div><input type="text" id="ci-c" class="wi"></div></div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Poste</div><input type="text" id="ci-p" class="wi"></div>
    <div class="fg"><div class="fl">Âge</div><input type="number" id="ci-a" style="width:100%"></div>
    <div class="fg"><div class="fl">Valeur</div><input type="text" id="ci-v" class="wi"></div>
  </div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Budget prévu</div><input type="text" id="ci-b" class="wi"></div>
    <div class="fg"><div class="fl">Priorité</div><select id="ci-pr" class="wi"><option>🔴 Urgent</option><option>🟠 Important</option><option>🟡 Option</option><option>✅ Signé</option><option>❌ Abandonné</option></select></div>
    <div class="fg"><div class="fl">Statut négo</div><input type="text" id="ci-s" placeholder="Sondé, Négo…" class="wi"></div>
  </div>
  <div class="frow f1"><div class="fg"><div class="fl">Notes</div><input type="text" id="ci-no" class="wi"></div></div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-cible')">Annuler</button><button class="btn go" onclick="addCible()">✓ Ajouter</button></div>
</div></div>

<div class="mbg" id="m-tf"><div class="modal">
  <h2>📋 Transfert réalisé</h2>
  <div class="frow"><div class="fg"><div class="fl">Joueur</div><input type="text" id="tf-j" class="wi"></div><div class="fg"><div class="fl">Club</div><input type="text" id="tf-c" class="wi"></div></div>
  <div class="frow f3">
    <div class="fg"><div class="fl">Poste</div><input type="text" id="tf-p" class="wi"></div>
    <div class="fg"><div class="fl">Montant (€)</div><input type="text" id="tf-m" placeholder="ex: 15000000" class="wi"></div>
    <div class="fg"><div class="fl">Date</div><input type="text" id="tf-d" class="wi"></div>
  </div>
  <div class="frow">
    <div class="fg"><div class="fl">Direction</div><select id="tf-dir" class="wi"><option value="in">📥 Entrée</option><option value="out">📤 Sortie</option></select></div>
    <div class="fg"><div class="fl">Type</div><select id="tf-t" class="wi"><option>Transfert</option><option>Prêt</option><option>Fin de prêt</option><option>Libre</option></select></div>
  </div>
  <div class="mfoot"><button class="btn gh" onclick="closeM('m-tf')">Annuler</button><button class="btn go" onclick="addTf()">✓ Enregistrer</button></div>
</div></div>
<script>
// ══════════════════════════════════════
// DATA
// ══════════════════════════════════════
let D = {
  date:'13 juil. 2025',
  budget:{init:null,salMax:null},
  matchs:[
    {id:1,date:'16/07/25',adv:'Leamington',lieu:'E',comp:'Amical',bm:null,be:null,but:'',notes:''},
    {id:2,date:'19/07/25',adv:'OH Leuven',lieu:'E',comp:'Amical',bm:null,be:null,but:'',notes:''},
    {id:3,date:'26/07/25',adv:'Northampton',lieu:'E',comp:'Amical',bm:null,be:null,but:'',notes:''},
    {id:4,date:'30/07/25',adv:'PAOK',lieu:'D',comp:'Amical',bm:null,be:null,but:'',notes:''},
    {id:5,date:'09/08/25',adv:'Sheffield Wednesday',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:6,date:'13/08/25',adv:'Barnsley',lieu:'D',comp:'Coupe EFL',bm:null,be:null,but:'',notes:''},
    {id:7,date:'16/08/25',adv:'Preston',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:8,date:'23/08/25',adv:'Charlton',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:9,date:'29/08/25',adv:'Birmingham',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:10,date:'13/09/25',adv:'Oxford United',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:11,date:'20/09/25',adv:'Coventry',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:12,date:'26/09/25',adv:'West Brom',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:13,date:'30/09/25',adv:'Wrexham',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:14,date:'04/10/25',adv:'Swansea',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:15,date:'18/10/25',adv:'Portsmouth',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:16,date:'21/10/25',adv:'Hull',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:17,date:'25/10/25',adv:'Millwall',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:18,date:'01/11/25',adv:'Blackburn',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:19,date:'04/11/25',adv:'Middlesbrough',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:20,date:'08/11/25',adv:'Norwich',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:21,date:'22/11/25',adv:'Stoke',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:22,date:'25/11/25',adv:'Southampton',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:23,date:'29/11/25',adv:'Sheffield United',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:24,date:'06/12/25',adv:'Derby',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:25,date:'10/12/25',adv:'Bristol City',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:26,date:'13/12/25',adv:'Ipswich',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:27,date:'20/12/25',adv:'QPR',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:28,date:'26/12/25',adv:'Watford',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:29,date:'29/12/25',adv:'Derby',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:30,date:'01/01/26',adv:'Sheffield United',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:31,date:'05/01/26',adv:'West Brom',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:32,date:'17/01/26',adv:'Coventry',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:33,date:'20/01/26',adv:'Wrexham',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:34,date:'24/01/26',adv:'Oxford United',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:35,date:'31/01/26',adv:'Charlton',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:36,date:'07/02/26',adv:'Birmingham',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:37,date:'14/02/26',adv:'Southampton',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:38,date:'21/02/26',adv:'Stoke',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:39,date:'24/02/26',adv:'Middlesbrough',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:40,date:'28/02/26',adv:'Norwich',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:41,date:'07/03/26',adv:'Ipswich',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:42,date:'10/03/26',adv:'Bristol City',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:43,date:'14/03/26',adv:'QPR',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:44,date:'21/03/26',adv:'Watford',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:45,date:'03/04/26',adv:'Preston',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:46,date:'06/04/26',adv:'Sheffield Wednesday',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:47,date:'11/04/26',adv:'Swansea',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:48,date:'18/04/26',adv:'Portsmouth',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:49,date:'22/04/26',adv:'Hull',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:50,date:'25/04/26',adv:'Millwall',lieu:'D',comp:'Championship',bm:null,be:null,but:'',notes:''},
    {id:51,date:'02/05/26',adv:'Blackburn',lieu:'E',comp:'Championship',bm:null,be:null,but:'',notes:''},
  ],
  effectif:[
    {id:1,nom:'Jakub Stolarczyk',poste:'GB',age:24,nat:'🇵🇱',val:'17.5M€',ca:4,cp:4,type:'propre',statut:'Titulaire',transf:'Non dispo',acc:11,vit:12,pui:12,anti:14,dec:11,det:9,pass:12,cb:11,dri:3,fin:1,tac:1,mar:1,ctrt:'06/2027',preteur:'',clause:'',sal:'100000',notes:''},
    {id:2,nom:'Stevie Bausor',poste:'GB',age:19,nat:'🏴󠁧󠁢󠁳󠁣󠁴󠁿',val:'1.2M€',ca:3,cp:4,type:'propre',statut:'Rotation',transf:'Non dispo',acc:10,vit:9,pui:12,anti:10,dec:14,det:8,pass:8,cb:7,dri:3,fin:2,tac:1,mar:2,ctrt:'06/2027',preteur:'',clause:'',sal:'12500',notes:''},
    {id:3,nom:'Ricardo Pereira',poste:'D (D)',age:31,nat:'🇵🇹',val:'17M€',ca:4,cp:4,type:'propre',statut:'Blessé',transf:'Non dispo',acc:13,vit:13,pui:10,anti:13,dec:14,det:14,pass:14,cb:11,dri:11,fin:11,tac:15,mar:9,ctrt:'06/2026',preteur:'',clause:'',sal:'376000',notes:'Ischio-jambiers'},
    {id:4,nom:'Victor Kristiansen',poste:'D (G)',age:22,nat:'🇩🇰',val:'54M€',ca:3,cp:4,type:'propre',statut:'Blessé',transf:'Non dispo',acc:14,vit:15,pui:10,anti:12,dec:8,det:12,pass:12,cb:10,dri:12,fin:5,tac:10,mar:11,ctrt:'06/2028',preteur:'',clause:'',sal:'201000',notes:'Cuisse'},
    {id:5,nom:'Luke Thomas',poste:'D (G)',age:24,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'21M€',ca:3,cp:4,type:'propre',statut:'Rotation',transf:'Non dispo',acc:11,vit:9,pui:4,anti:14,dec:12,det:9,pass:11,cb:10,dri:11,fin:3,tac:13,mar:5,ctrt:'06/2029',preteur:'',clause:'',sal:'175000',notes:''},
    {id:6,nom:'Wout Faes',poste:'D (C)',age:27,nat:'🇧🇪',val:'23M€',ca:4,cp:4,type:'propre',statut:'Titulaire',transf:'Non dispo',acc:12,vit:12,pui:16,anti:15,dec:11,det:11,pass:12,cb:10,dri:6,fin:5,tac:16,mar:15,ctrt:'06/2027',preteur:'',clause:'',sal:'201000',notes:''},
    {id:7,nom:'Jannik Vestergaard',poste:'D (C)',age:32,nat:'🇩🇰',val:'8.6M€',ca:4,cp:4,type:'propre',statut:'Rotation',transf:'À vendre',acc:7,vit:8,pui:17,anti:13,dec:15,det:13,pass:12,cb:10,dri:7,fin:5,tac:15,mar:18,ctrt:'06/2027',preteur:'',clause:'',sal:'301000',notes:'Trop coûteux'},
    {id:8,nom:'Ben Nelson',poste:'D (C)',age:21,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'43M€',ca:4,cp:5,type:'propre',statut:'Titulaire',transf:'Non dispo',acc:12,vit:9,pui:14,anti:14,dec:12,det:12,pass:12,cb:7,dri:6,fin:2,tac:13,mar:14,ctrt:'06/2029',preteur:'',clause:'',sal:'100000',notes:''},
    {id:9,nom:'Harry Souttar',poste:'D (C)',age:26,nat:'🇦🇺',val:'16M€',ca:3,cp:4,type:'propre',statut:'Blessé',transf:'Non dispo',acc:7,vit:8,pui:15,anti:12,dec:13,det:14,pass:9,cb:7,dri:3,fin:7,tac:16,mar:16,ctrt:'06/2028',preteur:'',clause:'',sal:'175000',notes:'🚨 Tendon Achille — Déc 2025'},
    {id:10,nom:'Caleb Okoli',poste:'D (C)',age:24,nat:'🇮🇹',val:'22M€',ca:3,cp:5,type:'propre',statut:'Rotation',transf:'Non dispo',acc:13,vit:12,pui:16,anti:13,dec:11,det:13,pass:10,cb:6,dri:7,fin:6,tac:14,mar:14,ctrt:'06/2029',preteur:'',clause:'',sal:'201000',notes:''},
    {id:11,nom:'Bade Aluko',poste:'D (DG)',age:18,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'12.5M€',ca:3,cp:4,type:'propre',statut:'Espoir',transf:'Non dispo',acc:11,vit:12,pui:12,anti:14,dec:15,det:13,pass:14,cb:8,dri:10,fin:5,tac:14,mar:14,ctrt:'06/2026',preteur:'',clause:'',sal:'25000',notes:''},
    {id:12,nom:'Mirsad Ali',poste:'D/AL (G)',age:19,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'7.6M€',ca:2,cp:5,type:'propre',statut:'Espoir',transf:'Non dispo',acc:14,vit:15,pui:12,anti:12,dec:12,det:12,pass:11,cb:8,dri:9,fin:5,tac:12,mar:11,ctrt:'06/2029',preteur:'',clause:'',sal:'4500',notes:''},
    {id:13,nom:'Hamza Choudhury',poste:'D(D)/MD',age:27,nat:'🇧🇩',val:'15M€',ca:3,cp:4,type:'propre',statut:'Rotation',transf:'Non dispo',acc:13,vit:14,pui:11,anti:12,dec:12,det:12,pass:12,cb:9,dri:6,fin:7,tac:13,mar:11,ctrt:'06/2027',preteur:'',clause:'',sal:'276000',notes:''},
    {id:14,nom:'Woyo Coulibaly',poste:'D (DG)',age:26,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'18.6M€',ca:3,cp:4,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:14,vit:15,pui:10,anti:12,dec:11,det:12,pass:7,cb:12,dri:7,fin:4,tac:13,mar:11,ctrt:'06/2029',preteur:'',clause:'',sal:'150000',notes:''},
    {id:15,nom:'Boubakary Soumaré',poste:'MD',age:26,nat:'🇫🇷',val:'22M€',ca:4,cp:4,type:'propre',statut:'Titulaire',transf:'Non dispo',acc:11,vit:12,pui:11,anti:14,dec:14,det:13,pass:14,cb:14,dri:9,fin:8,tac:9,mar:12,ctrt:'06/2026',preteur:'',clause:'',sal:'276000',notes:''},
    {id:16,nom:'Harry Winks',poste:'MD',age:29,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'25M€',ca:4,cp:4,type:'propre',statut:'Important',transf:'Non dispo',acc:12,vit:12,pui:12,anti:13,dec:13,det:13,pass:14,cb:10,dri:10,fin:7,tac:8,mar:8,ctrt:'06/2027',preteur:'',clause:'',sal:'301000',notes:''},
    {id:17,nom:'Jordan James',poste:'MD',age:21,nat:'🏴󠁧󠁢󠁷󠁬󠁳󠁿',val:'31M€',ca:3,cp:5,type:'pret-entrant',statut:'Titulaire',transf:'Non dispo',acc:12,vit:10,pui:12,anti:13,dec:14,det:14,pass:12,cb:12,dri:11,fin:8,tac:15,mar:7,ctrt:'06/2028',preteur:'Birmingham City',clause:'35000000',sal:'53500',notes:'Prêt entrant'},
    {id:18,nom:'Oliver Skipp',poste:'MD/M(C)',age:24,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'27M€',ca:3,cp:4,type:'propre',statut:'Rotation',transf:'À vendre',acc:13,vit:12,pui:9,anti:13,dec:13,det:15,pass:12,cb:12,dri:8,fin:7,tac:14,mar:9,ctrt:'06/2029',preteur:'',clause:'',sal:'251000',notes:'Doublon'},
    {id:19,nom:'Louis Page',poste:'M/MO (C)',age:17,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'36M€',ca:3,cp:5,type:'propre',statut:'Espoir',transf:'Non dispo',acc:11,vit:13,pui:9,anti:13,dec:11,det:12,pass:14,cb:11,dri:9,fin:12,tac:13,mar:7,ctrt:'06/2028',preteur:'',clause:'',sal:'50000',notes:''},
    {id:20,nom:'Michael Golding',poste:'M/MO (C)',age:19,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'3.8M€',ca:3,cp:5,type:'propre',statut:'Espoir',transf:'Non dispo',acc:14,vit:15,pui:8,anti:10,dec:9,det:7,pass:12,cb:10,dri:10,fin:9,tac:9,mar:8,ctrt:'06/2028',preteur:'',clause:'',sal:'30000',notes:''},
    {id:21,nom:'Bilal El Khannouss',poste:'M/MO',age:21,nat:'🇲🇦',val:'25M€',ca:4,cp:5,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:14,vit:15,pui:8,anti:13,dec:12,det:14,pass:16,cb:16,dri:15,fin:12,tac:6,mar:5,ctrt:'06/2028',preteur:'',clause:'',sal:'201000',notes:''},
    {id:22,nom:'Abdul Fatawu',poste:'MO (D)',age:21,nat:'🇬🇭',val:'77M€',ca:3,cp:5,type:'propre',statut:'Important',transf:'Intransférable',acc:17,vit:15,pui:13,anti:11,dec:11,det:11,pass:13,cb:13,dri:16,fin:11,tac:9,mar:6,ctrt:'06/2028',preteur:'',clause:'',sal:'201000',notes:'Intransférable'},
    {id:23,nom:'Stephy Mavididi',poste:'MO (G)',age:27,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'29M€',ca:3,cp:4,type:'propre',statut:'Blessé',transf:'Non dispo',acc:15,vit:15,pui:12,anti:12,dec:13,det:5,pass:10,cb:13,dri:11,fin:12,tac:1,mar:1,ctrt:'06/2029',preteur:'',clause:'',sal:'201000',notes:'Adducteur'},
    {id:24,nom:'Will Alves',poste:'MO (G)',age:20,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'30M€',ca:3,cp:4,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:14,vit:12,pui:8,anti:10,dec:10,det:17,pass:14,cb:14,dri:10,fin:10,tac:7,mar:4,ctrt:'06/2028',preteur:'',clause:'',sal:'75000',notes:''},
    {id:25,nom:'Jake Evans',poste:'MO (D)',age:16,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'16.5M€',ca:2,cp:4,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:15,vit:17,pui:12,anti:11,dec:11,det:17,pass:11,cb:11,dri:12,fin:11,tac:10,mar:12,ctrt:'06/2028',preteur:'',clause:'',sal:'1500',notes:''},
    {id:26,nom:'Jeremy Monga',poste:'MO (G)',age:16,nat:'🇦🇷',val:'39M€',ca:2,cp:5,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:17,vit:14,pui:8,anti:6,dec:10,det:9,pass:10,cb:11,dri:16,fin:10,tac:6,mar:5,ctrt:'06/2029',preteur:'',clause:'',sal:'1500',notes:''},
    {id:27,nom:'Henry Cartwright',poste:'MD',age:20,nat:'🏴󠁧󠁢󠁥󠁮󠁧󠁿',val:'9.4M€',ca:2,cp:5,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:10,vit:15,pui:13,anti:12,dec:8,det:12,pass:12,cb:8,dri:8,fin:11,tac:13,mar:8,ctrt:'06/2026',preteur:'',clause:'',sal:'12500',notes:''},
    {id:28,nom:'Julián Carranza',poste:'BT (C)',age:25,nat:'🇦🇷',val:'7.8M€',ca:3,cp:4,type:'propre',statut:'Titulaire',transf:'Non dispo',acc:11,vit:6,pui:14,anti:15,dec:13,det:13,pass:12,cb:12,dri:9,fin:14,tac:3,mar:5,ctrt:'06/2026',preteur:'',clause:'',sal:'226000',notes:''},
    {id:29,nom:'Patson Daka',poste:'BT (C)',age:26,nat:'🇿🇲',val:'10.5M€',ca:3,cp:4,type:'propre',statut:'Rotation',transf:'Non dispo',acc:16,vit:16,pui:11,anti:12,dec:12,det:11,pass:10,cb:11,dri:10,fin:14,tac:8,mar:12,ctrt:'06/2026',preteur:'',clause:'',sal:'251000',notes:''},
    {id:30,nom:'Lorenz Hutchinson',poste:'BT (C)',age:17,nat:'🇿🇲',val:'1.4M€',ca:2,cp:4,type:'propre',statut:'Rotation',transf:'Non dispo',acc:11,vit:13,pui:11,anti:11,dec:10,det:11,pass:11,cb:9,dri:9,fin:7,tac:8,mar:8,ctrt:'06/2026',preteur:'',clause:'',sal:'251000',notes:''},
    {id:31,nom:'Jordan Ayew',poste:'BT (C)',age:33,nat:'🇬🇭',val:'8.2M€',ca:3,cp:3,type:'pret-sortant',statut:'Prêt sortant',transf:'Non dispo',acc:13,vit:13,pui:13,anti:13,dec:12,det:12,pass:12,cb:13,dri:12,fin:11,tac:5,mar:11,ctrt:'06/2026',preteur:'',clause:'',sal:'3600',notes:''},
  ],
  blessures:[
    {j:'Harry Souttar',p:'D (C)',t:"Rupture tendon d'Achille",g:'🔴 Grave',r:'Déc. 2025',n:''},
    {j:'Ricardo Pereira',p:'D (D)',t:'Élongation ischio-jambiers',g:'🟠 Moyen',r:'3-5 semaines',n:''},
    {j:'Stephy Mavididi',p:'MO (G)',t:'Élongation adducteur',g:'🟠 Moyen',r:'9 jours',n:''},
    {j:'Victor Kristiansen',p:'D (G)',t:'Élongation cuisse',g:'🟡 Léger',r:'1 jour',n:''},
  ],
  cibles:[],
  transferts:[],
  nid:100,
};

function sv(){try{localStorage.setItem('lcfc26',JSON.stringify(D));}catch(e){}}
function ld(){try{const s=localStorage.getItem('lcfc26');if(s)D=JSON.parse(s);}catch(e){}}

// ── HELPERS ──
function stars(n,m=5){let s='';for(let i=1;i<=m;i++)s+=i<=n?'★':'<span class="ds">☆</span>';return`<span class="stars">${s}</span>`;}
function at(v){if(!v&&v!==0)return'<span class="at ata">—</span>';if(v>=16)return`<span class="at atf">${v}</span>`;if(v>=13)return`<span class="at atg">${v}</span>`;return`<span class="at ata">${v}</span>`;}
function tBadge(t){if(t==='pret-entrant')return'<span class="b bpin">🟢 Prêt entrant</span>';if(t==='pret-sortant')return'<span class="b bpout">⬜ Prêt sortant</span>';return'<span class="b bprop">🔵 Propre</span>';}
function sBadge(s){const m={Titulaire:'btit',Rotation:'brot',Espoir:'besp',Important:'bimp',Blessé:'bble','Prêt sortant':'bpout'};return`<span class="b ${m[s]||'brot'}">${s}</span>`;}
function rBadge(bm,be){if(bm===null||be===null)return'—';if(bm>be)return'<span class="b bv">V</span>';if(bm===be)return'<span class="b bn">N</span>';return'<span class="b bd">D</span>';}
function lBadge(l){return l==='D'?'<span class="b bdom">Dom.</span>':'<span class="b bext">Ext.</span>';}
function cBadge(c){if(c.includes('Coupe')||c.includes('Cup'))return`<span class="b bcup">${c}</span>`;if(c==='Amical')return`<span class="b bam">${c}</span>`;return`<span class="b bdom">${c}</span>`;}
function fmtM(v){const n=parseInt((v||'0').toString().replace(/\D/g,''));if(isNaN(n)||n===0)return'0€';return n>=1e6?(n/1e6).toFixed(1)+'M€':n>=1e3?(n/1e3).toFixed(0)+'K€':n+'€';}

// ── TABS ──
function goTab(id,btn){
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
  document.getElementById('tab-'+id).classList.add('active');
  btn.classList.add('active');
}
// ── MODALS ──
function openM(id){document.getElementById(id).classList.add('open');}
function closeM(id){document.getElementById(id).classList.remove('open');}
document.querySelectorAll('.mbg').forEach(m=>m.addEventListener('click',e=>{if(e.target===m)m.classList.remove('open');}));
function swJ(tab,btn){
  ['infos','attrs','contrat'].forEach(t=>{document.getElementById('jt-'+t).style.display=t===tab?'':'none';});
  document.querySelectorAll('.tsb').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
}
function fillJsel(){
  document.getElementById('bl-j').innerHTML=D.effectif.filter(j=>j.type!=='pret-sortant').map(j=>`<option>${j.nom}</option>`).join('');
}

// ── DATE ──
function saveDate(){const v=document.getElementById('d-inp').value.trim();if(v){D.date=v;document.getElementById('cur-date').textContent=v;sv();}closeM('m-date');}

// ── STATS ──
function updateStats(){
  let mj=0,v=0,n=0,d=0,bm=0,be=0,cs=0;
  D.matchs.filter(m=>m.comp!=='Amical').forEach(m=>{if(m.bm!==null&&m.be!==null){mj++;bm+=m.bm;be+=m.be;if(m.bm>m.be)v++;else if(m.bm===m.be)n++;else d++;if(m.be===0)cs++;}});
  ['mj','pts','v','n','d','bm','be','cs'].forEach((k,i)=>{document.getElementById('c-'+k).textContent=[mj,v*3+n,v,n,d,bm,be,cs][i];});
}
function updateNM(){
  const nx=D.matchs.find(m=>m.bm===null||m.be===null);if(!nx)return;
  document.getElementById('nm-adv').textContent=nx.adv;
  document.getElementById('nm-meta').textContent=(nx.lieu==='D'?'🏠 Domicile':'✈️ Extérieur')+' · '+nx.date+' · '+nx.comp;
  const b=document.getElementById('nm-badge');b.className='b '+(nx.lieu==='D'?'bdom':'bext');b.textContent=nx.lieu==='D'?'DOMICILE':'EXTÉRIEUR';
}
function renderDashMed(){
  document.getElementById('dash-med').innerHTML=D.blessures.map(b=>`<tr>
    <td><b>${b.j}</b></td><td>${b.t}</td>
    <td>${b.g}</td><td>${b.r}</td>
  </tr>`).join('')||'<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:14px">🎉 Aucune blessure</td></tr>';
}

// ── MATCHS ──
let curMonth='Tous';
function getMonths(){
  const MM=['Jan','Fév','Mar','Avr','Mai','Jun','Jul','Aoû','Sep','Oct','Nov','Déc'];
  const seen=[],res=['Tous'];
  D.matchs.forEach(m=>{const p=m.date.split('/');if(p.length<2)return;const k=MM[parseInt(p[1])-1]+' '+(p[2]?'20'+p[2]:'');if(!seen.includes(k)){seen.push(k);res.push(k);}});
  return res;
}
function renderMonths(){
  const months=getMonths();
  document.getElementById('mpills').innerHTML='<span style="font-size:11px;color:var(--text2);margin-right:2px">Mois :</span>'+
    months.map(m=>`<button class="mp${m===curMonth?' active':''}" onclick="curMonth='${m}';renderMonths();renderMatchs()">${m}</button>`).join('');
}
function renderMatchs(){
  const MM=['Jan','Fév','Mar','Avr','Mai','Jun','Jul','Aoû','Sep','Oct','Nov','Déc'];
  const fc=document.getElementById('fc').value;
  const list=D.matchs.filter(m=>{
    if(fc!=='tous'&&!m.comp.includes(fc.replace('Coupe','')))return false;
    if(curMonth==='Tous')return true;
    const p=m.date.split('/');if(p.length<2)return true;
    return MM[parseInt(p[1])-1]+' '+(p[2]?'20'+p[2]:'')=== curMonth;
  });
  const butOpts=D.effectif.filter(j=>j.type!=='pret-sortant').map(j=>`<option value="${j.nom.split(' ').at(-1)}">${j.nom}</option>`).join('');
  document.getElementById('mb').innerHTML=list.map((m,_)=>{
    const ri=D.matchs.indexOf(m);
    return`<tr>
      <td class="mono dim">${m.id}</td>
      <td class="mono dim">${m.date}</td>
      <td><b>${m.adv}</b></td>
      <td>${lBadge(m.lieu)}</td>
      <td>${cBadge(m.comp)}</td>
      <td><div class="sr">
        <input type="number" min="0" max="20" value="${m.bm!==null?m.bm:''}" placeholder="—" style="width:34px" onchange="D.matchs[${ri}].bm=+this.value;updateStats();updateNM();sv()">
        <span class="ss">:</span>
        <input type="number" min="0" max="20" value="${m.be!==null?m.be:''}" placeholder="—" style="width:34px" onchange="D.matchs[${ri}].be=+this.value;updateStats();updateNM();sv()">
      </div></td>
      <td>${rBadge(m.bm,m.be)}</td>
      <td><div style="display:flex;gap:4px">
        <input type="text" value="${m.but}" placeholder="Saisir…" style="width:120px" onblur="D.matchs[${ri}].but=this.value;sv()">
        <select style="width:85px" onchange="if(this.value){D.matchs[${ri}].but=(D.matchs[${ri}].but?D.matchs[${ri}].but+', ':'')+this.value;sv();renderMatchs();this.value=''}">
          <option value="">+ Buteur</option>${butOpts}
        </select>
      </div></td>
      <td><input type="text" value="${m.notes}" placeholder="Notes…" style="width:115px" onblur="D.matchs[${ri}].notes=this.value;sv()"></td>
      <td><button class="btn dn sm" onclick="D.matchs.splice(${ri},1);sv();renderMonths();renderMatchs();updateStats();updateNM()">✕</button></td>
    </tr>`;
  }).join('')||'<tr><td colspan="10" style="text-align:center;padding:18px;color:var(--text3)">Aucun match pour ce filtre</td></tr>';
}
function addMatch(){
  const date=document.getElementById('mm-date').value.trim(),adv=document.getElementById('mm-adv').value.trim();
  if(!date||!adv)return alert('Date et adversaire requis');
  const bm=document.getElementById('mm-bm').value,be=document.getElementById('mm-be').value;
  D.matchs.push({id:D.nid++,date,adv,lieu:document.getElementById('mm-lieu').value,comp:document.getElementById('mm-comp').value,bm:bm!==''?+bm:null,be:be!==''?+be:null,but:document.getElementById('mm-but').value,notes:document.getElementById('mm-notes').value});
  sv();closeM('m-match');renderMonths();renderMatchs();updateStats();updateNM();
  ['mm-date','mm-adv','mm-but','mm-notes'].forEach(id=>document.getElementById(id).value='');
  document.getElementById('mm-bm').value='';document.getElementById('mm-be').value='';
}

// ── EFFECTIF ──
let effF='tous';
function filtEff(f,btn){effF=f;document.querySelectorAll('.ft').forEach(b=>b.classList.remove('active'));btn.classList.add('active');renderEffectif();}
function renderEffectif(){
  const list=D.effectif.filter(j=>effF==='tous'||j.type===effF);
  document.getElementById('eb').innerHTML=list.map((j)=>{
    const ri=D.effectif.indexOf(j);
    const dim=j.type==='pret-sortant';
    const tOpts=['Non dispo','Disponible','À vendre','Intransf\u00e9rable'].map(o=>`<option${j.transf===o?' selected':''}>${o}</option>`).join('');
    const clau=j.clause?fmtM(j.clause):'—';
    const salD=j.sal?fmtM(j.sal)+'/m':'—';
    const estBlesse=D.blessures.some(b=>b.j===j.nom);
    const notesEsc=(j.notes||'').replace(/"/g,'&quot;');
    return`<tr style="opacity:${dim?.6:1}" data-jid="${j.id}">
      <td><b>${j.nom}</b>${estBlesse?' <span style="font-size:9px;background:#fef2f2;color:#dc2626;border-radius:3px;padding:1px 4px">🏥</span>':''}</td>
      <td class="dim">${j.poste}</td><td class="dim">${j.age}</td><td>${j.nat}</td>
      <td class="mono dim">${j.val}</td>
      <td>${stars(j.ca)}</td><td>${stars(j.cp)}</td>
      <td>${tBadge(j.type)}</td><td>${sBadge(j.statut)}</td>
      <td><select style="width:95px" data-ri="${ri}" class="eff-transf">${tOpts}</select></td>
      <td>${at(j.acc)}</td><td>${at(j.vit)}</td><td>${at(j.pui)}</td>
      <td>${at(j.anti)}</td><td>${at(j.dec)}</td><td>${at(j.det)}</td>
      <td>${at(j.pass)}</td><td>${at(j.cb)}</td><td>${at(j.dri)}</td>
      <td>${at(j.fin)}</td><td>${at(j.tac)}</td><td>${at(j.mar)}</td>
      <td class="mono dim">${j.ctrt}</td><td class="dim">${j.preteur||'—'}</td>
      <td class="mono">${clau}</td><td class="mono dim">${salD}</td>
      <td><input type="text" value="${notesEsc}" style="width:100px" data-ri="${ri}" class="eff-note"></td>
      <td style="white-space:nowrap">
        <button class="btn sm eff-edit" style="background:var(--blue);margin-right:3px" data-jid="${j.id}" title="Modifier">✏️</button>
        <button class="btn sm eff-inf" style="background:var(--orange)" data-jid="${j.id}" title="Infirmerie">🏥</button>
        <button class="btn dn sm eff-del" style="margin-left:3px" data-ri="${ri}" title="Retirer">✕</button>
      </td>
    </tr>`;
  }).join('')||'<tr><td colspan="28" style="text-align:center;padding:18px;color:var(--text3)">Aucun joueur</td></tr>';
  const tb=document.getElementById('eb');
  tb.querySelectorAll('.eff-edit').forEach(b=>b.onclick=()=>openEditJoueur(+b.dataset.jid));
  tb.querySelectorAll('.eff-inf').forEach(b=>b.onclick=()=>openInfRapide(+b.dataset.jid));
  tb.querySelectorAll('.eff-del').forEach(b=>b.onclick=()=>{
    const ri=+b.dataset.ri,j=D.effectif[ri];
    if(j&&confirm('Retirer '+j.nom+' ?')){D.effectif.splice(ri,1);sv();renderEffectif();}
  });
  tb.querySelectorAll('.eff-transf').forEach(s=>s.onchange=()=>{D.effectif[+s.dataset.ri].transf=s.value;sv();});
  tb.querySelectorAll('.eff-note').forEach(i=>i.onblur=()=>{D.effectif[+i.dataset.ri].notes=i.value;sv();});
}
function addJoueur(){
  const nom=document.getElementById('j-nom').value.trim();if(!nom)return alert('Nom requis');
  D.effectif.push({id:D.nid++,nom,poste:document.getElementById('j-poste').value,age:+document.getElementById('j-age').value||0,nat:document.getElementById('j-nat').value||'🏳️',val:document.getElementById('j-val').value,ca:+document.getElementById('j-ca').value,cp:+document.getElementById('j-cp').value,type:document.getElementById('j-type').value,statut:document.getElementById('j-stat').value,transf:document.getElementById('j-transf').value,acc:+document.getElementById('j-acc').value||null,vit:+document.getElementById('j-vit').value||null,pui:+document.getElementById('j-pui').value||null,anti:+document.getElementById('j-anti').value||null,dec:+document.getElementById('j-dec').value||null,det:+document.getElementById('j-det').value||null,pass:+document.getElementById('j-pass').value||null,cb:+document.getElementById('j-cb').value||null,dri:+document.getElementById('j-dri').value||null,fin:+document.getElementById('j-fin').value||null,tac:+document.getElementById('j-tac').value||null,mar:+document.getElementById('j-mar').value||null,ctrt:document.getElementById('j-ctrt').value,preteur:document.getElementById('j-preteur').value,clause:document.getElementById('j-clause').value,sal:document.getElementById('j-sal').value,notes:document.getElementById('j-notes').value});
  sv();closeM('m-joueur');renderEffectif();
}

// ── MÉDICAL ──
function renderMedical(){
  document.getElementById('medb').innerHTML=D.blessures.map((b,i)=>`<tr>
    <td><b>${b.j}</b></td><td class="dim">${b.p}</td><td>${b.t}</td><td>${b.g}</td><td>${b.r}</td>
    <td><input type="text" value="${b.n}" style="width:140px" onblur="D.blessures[${i}].n=this.value;sv();renderDashMed()"></td>
    <td><button class="btn dn sm" onclick="D.blessures.splice(${i},1);sv();renderMedical();renderDashMed()">✕</button></td>
  </tr>`).join('')||'<tr><td colspan="7" style="text-align:center;padding:18px;color:var(--text3)">🎉 Aucune blessure</td></tr>';
}
function addBlessure(){
  D.blessures.push({j:document.getElementById('bl-j').value,p:'',t:document.getElementById('bl-t').value,g:document.getElementById('bl-g').value,r:document.getElementById('bl-r').value,n:document.getElementById('bl-n').value});
  sv();closeM('m-blessure');renderMedical();renderDashMed();
  ['bl-t','bl-r','bl-n'].forEach(id=>document.getElementById(id).value='');
}

// ── MERCATO ──
function renderCibles(){
  document.getElementById('cb').innerHTML=D.cibles.map((c,i)=>`<tr>
    <td>${c.pr}</td><td><b>${c.n}</b></td><td class="dim">${c.c}</td><td class="dim">${c.p}</td>
    <td class="dim">${c.a||'—'}</td><td class="mono">${c.v||'—'}</td><td class="mono">${c.b||'—'}</td>
    <td><input type="text" value="${c.s}" style="width:90px" onblur="D.cibles[${i}].s=this.value;sv()"></td>
    <td><input type="text" value="${c.no}" style="width:100px" onblur="D.cibles[${i}].no=this.value;sv()"></td>
    <td><button class="btn dn sm" onclick="D.cibles.splice(${i},1);sv();renderCibles()">✕</button></td>
  </tr>`).join('')||'<tr><td colspan="10" style="text-align:center;padding:18px;color:var(--text3)">Aucune cible</td></tr>';
}
function addCible(){
  D.cibles.push({n:document.getElementById('ci-n').value,c:document.getElementById('ci-c').value,p:document.getElementById('ci-p').value,a:document.getElementById('ci-a').value,v:document.getElementById('ci-v').value,b:document.getElementById('ci-b').value,pr:document.getElementById('ci-pr').value,s:document.getElementById('ci-s').value,no:document.getElementById('ci-no').value});
  sv();closeM('m-cible');renderCibles();
}
function renderTf(){
  const ins=D.transferts.filter(t=>t.d==='in'),outs=D.transferts.filter(t=>t.d==='out');
  const row=t=>`<tr><td class="mono dim">${t.dt}</td><td><b>${t.j}</b></td><td class="dim">${t.c}</td><td class="dim">${t.p}</td><td class="mono">${fmtM(t.m)}</td><td class="dim">${t.t}</td></tr>`;
  document.getElementById('tfin').innerHTML=ins.length?ins.map(row).join(''):'<tr><td colspan="6" style="text-align:center;padding:14px;color:var(--text3)">Aucune entrée</td></tr>';
  document.getElementById('tfout').innerHTML=outs.length?outs.map(row).join(''):'<tr><td colspan="6" style="text-align:center;padding:14px;color:var(--text3)">Aucune sortie</td></tr>';
}
function addTf(){
  D.transferts.push({j:document.getElementById('tf-j').value,c:document.getElementById('tf-c').value,p:document.getElementById('tf-p').value,m:document.getElementById('tf-m').value,dt:document.getElementById('tf-d').value,d:document.getElementById('tf-dir').value,t:document.getElementById('tf-t').value});
  sv();closeM('m-tf');renderTf();updateBudget();
}

// ── BUDGET ──
function saveBudget(){const v=parseInt(document.getElementById('b-inp').value.replace(/\D/g,''));if(!isNaN(v)&&v>0){D.budget.init=v;sv();updateBudget();}}
function saveSal(){const v=parseInt(document.getElementById('s-inp').value.replace(/\D/g,''));if(!isNaN(v)&&v>0){D.budget.salMax=v;sv();updateBudget();}}
function updateBudget(){
  const ins=D.transferts.filter(t=>t.d==='in').reduce((s,t)=>s+parseInt((t.m||'0').replace(/\D/g,'')||0),0);
  const outs=D.transferts.filter(t=>t.d==='out').reduce((s,t)=>s+parseInt((t.m||'0').replace(/\D/g,'')||0),0);
  const init=D.budget.init;
  document.getElementById('b-init').textContent=init?fmtM(String(init)):'—';
  document.getElementById('b-dep').textContent=fmtM(String(ins));
  document.getElementById('b-rec').textContent='+'+fmtM(String(outs));
  const rest=init?init-ins+outs:null;
  document.getElementById('b-rest').textContent=rest!==null?fmtM(String(rest)):'—';
  document.getElementById('b-bar').style.width=init?Math.max(0,Math.min(100,(rest/init)*100))+'%':'100%';
  const sal=D.budget.salMax;
  document.getElementById('s-max').textContent=sal?fmtM(String(sal))+'/m':'—';
  document.getElementById('s-marge').textContent=sal?fmtM(String(sal-3300000))+'/m':'—';
  document.getElementById('s-bar').style.width=sal?Math.min(100,(3300000/sal)*100)+'%':'0%';
  const inN=D.transferts.filter(t=>t.d==='in').length,outN=D.transferts.filter(t=>t.d==='out').length;
  document.getElementById('ri-n').textContent=inN;document.getElementById('ro-n').textContent=outN;
  document.getElementById('ri-m').textContent=fmtM(String(ins));document.getElementById('ro-m').textContent=fmtM(String(outs));
  const solde=outs-ins;document.getElementById('r-sol').innerHTML=`<b style="color:${solde>=0?'var(--green)':'var(--red)'}">${solde>=0?'+':''}${fmtM(String(solde))}</b>`;
}

// ── IA ──
let iaOpen=false;
function toggleIA(){iaOpen=!iaOpen;document.getElementById('ia-panel').classList.toggle('open',iaOpen);document.getElementById('ia-chev').textContent=iaOpen?'▼':'▲';}
function addMsg(txt,who){
  const d=document.createElement('div');d.className='msg '+who;d.innerHTML=txt;
  const c=document.getElementById('ia-msgs');c.appendChild(d);c.scrollTop=c.scrollHeight;return d;
}
async function sendIA(){
  const inp=document.getElementById('ia-inp');const q=inp.value.trim();if(!q)return;inp.value='';
  addMsg(q,'u');
  const typing=addMsg('<div class="typing"><span></span><span></span><span></span></div>','a');
  const stats={mj:0,v:0,n:0,d:0,bm:0,be:0};
  D.matchs.filter(m=>m.comp!=='Amical').forEach(m=>{if(m.bm!==null&&m.be!==null){stats.mj++;stats.bm+=m.bm;stats.be+=m.be;if(m.bm>m.be)stats.v++;else if(m.bm===m.be)stats.n++;else stats.d++;}});
  const context=`Tu es l'assistant coach de Leicester City FM26. Voici les données actuelles du manager :
DATE EN JEU : ${D.date}
STATS SAISON (Championship) : ${stats.mj} matchs, ${stats.v*3+stats.n} pts (${stats.v}V ${stats.n}N ${stats.d}D), ${stats.bm} buts pour, ${stats.be} buts contre
EFFECTIF (${D.effectif.length} joueurs) : ${D.effectif.filter(j=>j.type!=='pret-sortant').map(j=>`${j.nom} (${j.poste}, ${j.age}ans, CA:${j.ca}★, CP:${j.cp}★, statut:${j.statut}${j.type==='pret-entrant'?', PRÊT ENTRANT club:'+j.preteur:''})`).join(' | ')}
BLESSÉS : ${D.blessures.map(b=>b.j+' ('+b.g+', retour:'+b.r+')').join(' | ')||'Aucun'}
CIBLES MERCATO : ${D.cibles.map(c=>c.n+' ('+c.p+', '+c.pr+')').join(' | ')||'Aucune cible enregistrée'}
PROCHAIN MATCH : ${D.matchs.find(m=>m.bm===null)?D.matchs.find(m=>m.bm===null).adv+' ('+D.matchs.find(m=>m.bm===null).date+')':'Tous joués'}
Réponds en français, de manière concise et directe. Donne des conseils pratiques et précis basés sur les données réelles du manager. Utilise des emojis avec parcimonie.`;
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,system:context,messages:[{role:'user',content:q}]})});
    const data=await res.json();typing.remove();
    const reply=data.content?.[0]?.text||'Erreur de réponse.';
    addMsg(reply.replace(/\n/g,'<br>'),'a');
  }catch(e){typing.remove();addMsg('⚠️ Erreur de connexion à l\'IA.','a');}
}

// ── MODIFIER JOUEUR ──
function swEJ(tab,btn){
  ['infos','attrs','contrat'].forEach(t=>{document.getElementById('ejt-'+t).style.display=t===tab?'':'none';});
  document.querySelectorAll('#m-edit-joueur .tsb').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
}
function openEditJoueur(id){
  const j=D.effectif.find(x=>x.id===id);if(!j)return;
  document.getElementById('ej-id').value=id;
  document.getElementById('ej-nom').value=j.nom||'';
  document.getElementById('ej-poste').value=j.poste||'';
  document.getElementById('ej-age').value=j.age||'';
  document.getElementById('ej-nat').value=j.nat||'';
  document.getElementById('ej-val').value=j.val||'';
  document.getElementById('ej-ca').value=j.ca||3;
  document.getElementById('ej-cp').value=j.cp||4;
  document.getElementById('ej-stat').value=j.statut||'Rotation';
  document.getElementById('ej-notes').value=j.notes||'';
  ['acc','vit','pui','anti','dec','det','pass','cb','dri','fin','tac','mar'].forEach(k=>{
    const el=document.getElementById('ej-'+k);if(el)el.value=j[k]||'';
  });
  document.getElementById('ej-type').value=j.type||'propre';
  document.getElementById('ej-ctrt').value=j.ctrt||'';
  document.getElementById('ej-preteur').value=j.preteur||'';
  document.getElementById('ej-clause').value=j.clause||'';
  document.getElementById('ej-sal').value=j.sal||'';
  document.getElementById('ej-transf').value=j.transf||'Non dispo';
  // Reset tabs
  document.querySelectorAll('#m-edit-joueur .tsb').forEach((b,i)=>{b.classList.toggle('active',i===0);});
  ['infos','attrs','contrat'].forEach((t,i)=>{document.getElementById('ejt-'+t).style.display=i===0?'':'none';});
  openM('m-edit-joueur');
}
function saveEditJoueur(){
  const id=+document.getElementById('ej-id').value;
  const ri=D.effectif.findIndex(x=>x.id===id);if(ri<0)return;
  const j=D.effectif[ri];
  j.nom=document.getElementById('ej-nom').value;
  j.poste=document.getElementById('ej-poste').value;
  j.age=+document.getElementById('ej-age').value||j.age;
  j.nat=document.getElementById('ej-nat').value;
  j.val=document.getElementById('ej-val').value;
  j.ca=+document.getElementById('ej-ca').value;
  j.cp=+document.getElementById('ej-cp').value;
  j.statut=document.getElementById('ej-stat').value;
  j.notes=document.getElementById('ej-notes').value;
  ['acc','vit','pui','anti','dec','det','pass','cb','dri','fin','tac','mar'].forEach(k=>{
    const v=document.getElementById('ej-'+k).value;j[k]=v!==''?+v:j[k];
  });
  j.type=document.getElementById('ej-type').value;
  j.ctrt=document.getElementById('ej-ctrt').value;
  j.preteur=document.getElementById('ej-preteur').value;
  j.clause=document.getElementById('ej-clause').value;
  j.sal=document.getElementById('ej-sal').value;
  j.transf=document.getElementById('ej-transf').value;
  sv();closeM('m-edit-joueur');renderEffectif();renderPitch();
}

// ── INFIRMERIE RAPIDE (depuis effectif) ──
function openInfRapide(id){
  const j=D.effectif.find(x=>x.id===id);if(!j)return;
  document.getElementById('inf-id').value=id;
  document.getElementById('inf-nom').value=j.nom;
  document.getElementById('inf-t').value='';
  document.getElementById('inf-r').value='';
  document.getElementById('inf-n').value='';
  openM('m-inf-rapide');
}
function saveInfRapide(){
  const nom=document.getElementById('inf-nom').value;
  const t=document.getElementById('inf-t').value;if(!t)return alert('Type de blessure requis');
  const j=D.effectif.find(x=>x.nom===nom);
  D.blessures.push({j:nom,p:j?j.poste:'',t,g:document.getElementById('inf-g').value,r:document.getElementById('inf-r').value,n:document.getElementById('inf-n').value});
  if(j){const ri=D.effectif.indexOf(j);D.effectif[ri].statut='Blessé';}
  sv();closeM('m-inf-rapide');renderMedical();renderDashMed();renderEffectif();
}

// ── COMPO TERRAIN ──
const FORMATIONS={
  '4-3-3':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(D)',cls:'def',x:18,y:72},{pos:'D(C)',cls:'def',x:38,y:76},{pos:'D(C)',cls:'def',x:62,y:76},{pos:'D(G)',cls:'def',x:82,y:72},
    {pos:'MD',cls:'mid',x:25,y:52},{pos:'MD',cls:'mid',x:50,y:48},{pos:'MD',cls:'mid',x:75,y:52},
    {pos:'MO(D)',cls:'att',x:15,y:26},{pos:'BT',cls:'att',x:50,y:18},{pos:'MO(G)',cls:'att',x:85,y:26}
  ],
  '4-4-2':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(D)',cls:'def',x:15,y:72},{pos:'D(C)',cls:'def',x:38,y:76},{pos:'D(C)',cls:'def',x:62,y:76},{pos:'D(G)',cls:'def',x:85,y:72},
    {pos:'MD(D)',cls:'mid',x:15,y:50},{pos:'MD',cls:'mid',x:38,y:52},{pos:'MD',cls:'mid',x:62,y:52},{pos:'MD(G)',cls:'mid',x:85,y:50},
    {pos:'BT',cls:'att',x:35,y:22},{pos:'BT',cls:'att',x:65,y:22}
  ],
  '4-2-3-1':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(D)',cls:'def',x:15,y:72},{pos:'D(C)',cls:'def',x:38,y:76},{pos:'D(C)',cls:'def',x:62,y:76},{pos:'D(G)',cls:'def',x:85,y:72},
    {pos:'MD',cls:'mid',x:35,y:58},{pos:'MD',cls:'mid',x:65,y:58},
    {pos:'MO(D)',cls:'mid',x:18,y:36},{pos:'MO(C)',cls:'mid',x:50,y:34},{pos:'MO(G)',cls:'mid',x:82,y:36},
    {pos:'BT',cls:'att',x:50,y:18}
  ],
  '3-5-2':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(C)',cls:'def',x:25,y:76},{pos:'D(C)',cls:'def',x:50,y:78},{pos:'D(C)',cls:'def',x:75,y:76},
    {pos:'AL(D)',cls:'mid',x:8,y:54},{pos:'MD',cls:'mid',x:30,y:54},{pos:'MD',cls:'mid',x:50,y:50},{pos:'MD',cls:'mid',x:70,y:54},{pos:'AL(G)',cls:'mid',x:92,y:54},
    {pos:'BT',cls:'att',x:35,y:22},{pos:'BT',cls:'att',x:65,y:22}
  ],
  '5-3-2':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(D)',cls:'def',x:8,y:68},{pos:'D(C)',cls:'def',x:28,y:76},{pos:'D(C)',cls:'def',x:50,y:78},{pos:'D(C)',cls:'def',x:72,y:76},{pos:'D(G)',cls:'def',x:92,y:68},
    {pos:'MD',cls:'mid',x:25,y:50},{pos:'MD',cls:'mid',x:50,y:46},{pos:'MD',cls:'mid',x:75,y:50},
    {pos:'BT',cls:'att',x:35,y:22},{pos:'BT',cls:'att',x:65,y:22}
  ],
  '4-5-1':[
    {pos:'GB',cls:'gk',x:50,y:92},{pos:'D(D)',cls:'def',x:15,y:72},{pos:'D(C)',cls:'def',x:38,y:76},{pos:'D(C)',cls:'def',x:62,y:76},{pos:'D(G)',cls:'def',x:85,y:72},
    {pos:'MD(D)',cls:'mid',x:10,y:50},{pos:'MD',cls:'mid',x:30,y:52},{pos:'MD',cls:'mid',x:50,y:48},{pos:'MD',cls:'mid',x:70,y:52},{pos:'MD(G)',cls:'mid',x:90,y:50},
    {pos:'BT',cls:'att',x:50,y:18}
  ]
};

let compoSlots={};// slotIdx -> joueurId
let activeSlot=null;

function saveCompoNotes(){
  D.compo=D.compo||{};
  D.compo.form=document.getElementById('co-form').value;
  D.compo.style=document.getElementById('co-style').value;
  D.compo.tempo=document.getElementById('co-tempo').value;
  D.compo.notes=document.getElementById('co-notes').value;
  sv();
}

function renderPitch(){
  saveCompoNotes();
  const form=document.getElementById('co-form').value;
  const slots=FORMATIONS[form]||FORMATIONS['4-3-3'];
  const wrap=document.getElementById('pitch-wrap');
  const h=wrap.offsetHeight||520,w=wrap.offsetWidth||360;
  // Draw lines on canvas
  const canvas=document.getElementById('pitch-lines');
  canvas.width=w;canvas.height=h;
  const ctx=canvas.getContext('2d');
  ctx.clearRect(0,0,w,h);
  ctx.strokeStyle='rgba(255,255,255,.3)';ctx.lineWidth=1.5;
  // Centre line
  ctx.beginPath();ctx.moveTo(0,h*.5);ctx.lineTo(w,h*.5);ctx.stroke();
  // Centre circle
  ctx.beginPath();ctx.arc(w*.5,h*.5,w*.14,0,Math.PI*2);ctx.stroke();
  ctx.beginPath();ctx.arc(w*.5,h*.5,3,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,.5)';ctx.fill();
  // Penalty areas
  const pa=.28,pb=.75;
  ctx.strokeRect(w*(1-pa)/2,0,w*pa,h*pb*.18);
  ctx.strokeRect(w*(1-pa)/2,h-h*pb*.18,w*pa,h*pb*.18);
  // Small boxes
  ctx.strokeRect(w*.36,0,w*.28,h*.09);
  ctx.strokeRect(w*.36,h-h*.09,w*.28,h*.09);
  // Corner arcs
  [[0,0],[w,0],[0,h],[w,h]].forEach(([cx,cy])=>{ctx.beginPath();ctx.arc(cx,cy,w*.04,0,Math.PI*2);ctx.stroke();});
  // Penalty spots
  ctx.beginPath();ctx.arc(w*.5,h*.15,2.5,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,.4)';ctx.fill();
  ctx.beginPath();ctx.arc(w*.5,h*.85,2.5,0,Math.PI*2);ctx.fill();
  // Outer border
  ctx.strokeStyle='rgba(255,255,255,.5)';ctx.lineWidth=2;
  ctx.strokeRect(3,3,w-6,h-6);

  // Render slots
  const container=document.getElementById('pitch-slots');
  container.innerHTML='';
  slots.forEach((s,i)=>{
    const jId=compoSlots[i];
    const j=jId?D.effectif.find(x=>x.id===jId):null;
    const div=document.createElement('div');
    div.className='slot';
    div.style.left=s.x+'%';div.style.top=s.y+'%';
    const isEmpty=!j;
    div.innerHTML=`
      <div class="slot-circle ${isEmpty?'empty':s.cls}" onclick="toggleSlotMenu(${i},this)">
        ${isEmpty?'<span style="font-size:16px;opacity:.5">+</span>':`<span style="font-size:9px;font-weight:700;line-height:1.3">${j.nom.split(' ').at(-1)}</span>`}
      </div>
      <div class="slot-name">${isEmpty?s.pos:(j.nom.split(' ').at(-1))}</div>
      <div class="slot-pos">${s.pos}</div>
      <div class="slot-select" id="sel-${i}"></div>
    `;
    container.appendChild(div);
  });
  renderXIList(slots);
}

function toggleSlotMenu(idx,el){
  // Close all others
  document.querySelectorAll('.slot-select').forEach(s=>s.classList.remove('show'));
  const menu=document.getElementById('sel-'+idx);
  if(!menu)return;
  // Build player list
  const avail=D.effectif; // Tous les joueurs de l'effectif
  menu.innerHTML=`<div onclick="clearSlot(${idx})" style="color:var(--red)">🗑 Retirer</div>`+
    avail.map(j=>`<div onclick="assignSlot(${idx},${j.id})">${j.nom} <span style="color:var(--text3);font-size:10px">${j.poste}</span></div>`).join('');
  menu.classList.add('show');
  // Close on outside click
  setTimeout(()=>{document.addEventListener('click',function h(e){if(!menu.contains(e.target)){menu.classList.remove('show');document.removeEventListener('click',h);}});},10);
}

function assignSlot(idx,jId){
  // Remove from other slots
  Object.keys(compoSlots).forEach(k=>{if(compoSlots[k]===jId)delete compoSlots[k];});
  compoSlots[idx]=jId;
  D.compo=D.compo||{};D.compo.slots=compoSlots;sv();
  renderPitch();
}

function clearSlot(idx){
  delete compoSlots[idx];
  D.compo=D.compo||{};D.compo.slots=compoSlots;sv();
  renderPitch();
}

function resetCompo(){
  if(!confirm('Réinitialiser toute la compo ?'))return;
  compoSlots={};D.compo=D.compo||{};D.compo.slots={};sv();renderPitch();
}

function renderXIList(slots){
  // XI titulaire
  document.getElementById('xi-body').innerHTML=slots.map((s,i)=>{
    const j=compoSlots[i]?D.effectif.find(x=>x.id===compoSlots[i]):null;
    return`<tr>
      <td class="mono dim">${i+1}</td>
      <td class="dim">${s.pos}</td>
      <td>${j?`<b>${j.nom}</b>`:`<span style="color:var(--text3)">— Sélectionner</span>`}</td>
      <td>${j?stars(j.ca):'—'}</td>
      <td>${j?sBadge(j.statut):'—'}</td>
    </tr>`;
  }).join('');

  // Remplaçants = TOUS les joueurs de l'effectif pas dans le XI titulaire
  const xiIds=Object.values(compoSlots).map(Number);
  const remps=D.effectif.filter(j=>!xiIds.includes(j.id));
  const blessIcon=j=>D.blessures.some(b=>b.j===j.nom)?'<span style="font-size:9px;color:#dc2626"> 🏥</span>':'';
  document.getElementById('rem-body').innerHTML=remps.map((j,i)=>`<tr>
    <td class="mono dim">${12+i}</td>
    <td class="dim">${j.poste}</td>
    <td><b>${j.nom}</b>${blessIcon(j)}</td>
    <td>${stars(j.ca)}</td>
    <td>${sBadge(j.statut)}</td>
    <td><button class="btn sm" style="background:var(--blue);padding:3px 7px;font-size:10px" onclick="ajouterRemplacant(${j.id})">+ XI</button>
        <button class="btn sm eff-edit" style="background:#6366f1;padding:3px 7px;font-size:10px" data-jid="${j.id}">✏️</button></td>
  </tr>`).join('')||'<tr><td colspan="6" style="text-align:center;padding:12px;color:var(--text3)">Tout l\'effectif est dans le XI</td></tr>';

  // Activer bouton modifier dans la liste remplaçants
  document.querySelectorAll('#rem-body .eff-edit').forEach(b=>b.onclick=()=>openEditJoueur(+b.dataset.jid));
}

function ajouterRemplacant(jId){
  // Trouver un slot libre dans le XI
  const form=document.getElementById('co-form').value;
  const slots=FORMATIONS[form]||FORMATIONS['4-3-3'];
  const libre=slots.findIndex((_,i)=>!compoSlots[i]);
  if(libre<0){alert('Tous les postes du XI sont remplis !');return;}
  // Retirer joueur si déjà quelque part
  Object.keys(compoSlots).forEach(k=>{if(+compoSlots[k]===jId)delete compoSlots[k];});
  compoSlots[libre]=jId;
  D.compo=D.compo||{};D.compo.slots=compoSlots;sv();
  renderPitch();
}

function initCompo(){
  if(D.compo){
    if(D.compo.slots)compoSlots=D.compo.slots;
    if(D.compo.form)document.getElementById('co-form').value=D.compo.form;
    if(D.compo.style)document.getElementById('co-style').value=D.compo.style;
    if(D.compo.tempo)document.getElementById('co-tempo').value=D.compo.tempo;
    if(D.compo.notes)document.getElementById('co-notes').value=D.compo.notes;
  }
  // Re-render when tab becomes active
  document.querySelector('[onclick="goTab(\'compo\',this)"]').addEventListener('click',()=>setTimeout(renderPitch,50));
}

// ── INIT ──
ld();
renderMonths();renderMatchs();renderEffectif();renderMedical();renderDashMed();renderCibles();renderTf();updateStats();updateNM();updateBudget();
initCompo();
</script>
</body>
</html>
