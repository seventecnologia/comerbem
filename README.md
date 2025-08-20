<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>RESTAURANTE CHAPADÃO TATUAPÉ - Pedidos</title>
  <meta name="description" content="Faça seu pedido de marmitex de feijoada e envie direto para o WhatsApp do Restaurante Chapadão Tatuapé." />
  <style>
    :root{
      --bg:#0f172a; /* slate-900 */
      --card:#111827; /* gray-900 */
      --muted:#94a3b8; /* slate-400 */
      --text:#e5e7eb; /* gray-200 */
      --accent:#22c55e; /* green-500 */
      --accent-contrast:#0b3b1e;
      --danger:#ef4444; /* red-500 */
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,"Helvetica Neue",Arial,"Apple Color Emoji","Segoe UI Emoji";background:linear-gradient(180deg,#0b1022,#0f172a);color:var(--text)}
    header{padding:24px 16px;text-align:center;background:transparent;position:sticky;top:0;backdrop-filter:saturate(160%) blur(6px)}
    .container{max-width:980px;margin:0 auto;padding:16px}
    .title{font-size:clamp(1.4rem,2.5vw,2rem);font-weight:800;letter-spacing:.4px}
    .subtitle{color:var(--muted);margin-top:6px}

    .grid{display:grid;gap:16px;grid-template-columns:repeat(12,1fr)}
    .card{grid-column:span 12;background:linear-gradient(180deg,rgba(255,255,255,.02),rgba(255,255,255,.01));border:1px solid rgba(255,255,255,.08);border-radius:18px;box-shadow:0 10px 30px rgba(0,0,0,.35);padding:16px}
    @media(min-width:700px){
      .card.sm-6{grid-column:span 6}
      .card.sm-4{grid-column:span 4}
    }

    .product{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .product h3{margin:0;font-size:1.05rem}
    .muted{color:var(--muted)}
    .price{font-weight:700}

    .qty{display:flex;align-items:center;gap:8px}
    .qty button{width:36px;height:36px;border-radius:10px;border:1px solid rgba(255,255,255,.15);background:#0b1022;color:var(--text);font-size:18px;cursor:pointer}
    .qty input{width:56px;text-align:center;padding:8px;border-radius:10px;border:1px solid rgba(255,255,255,.15);background:#0b1022;color:var(--text)}

    .row{display:grid;gap:10px;grid-template-columns:1fr}
    @media(min-width:700px){.row.two{grid-template-columns:1fr 1fr}}

    label{font-size:.9rem;color:var(--muted)}
    input, textarea, select{width:100%;padding:12px 14px;border-radius:12px;border:1px solid rgba(255,255,255,.15);background:#0b1022;color:var(--text)}
    textarea{min-height:90px;resize:vertical}

    .total{display:flex;align-items:center;justify-content:space-between;background:linear-gradient(180deg,rgba(34,197,94,.08),rgba(34,197,94,.03));border:1px solid rgba(34,197,94,.3);padding:14px 16px;border-radius:14px}

    .summary{white-space:pre-wrap;background:transparent;border:1px dashed rgba(255,255,255,.2);padding:12px;border-radius:12px}

    .btn{display:inline-flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:14px 18px;border-radius:14px;border:1px solid rgba(255,255,255,.15);background:linear-gradient(180deg,rgba(34,197,94,.95),rgba(34,197,94,.85));color:#052e16;font-weight:800;letter-spacing:.3px;text-decoration:none}
    .btn:disabled{opacity:.6;cursor:not-allowed;filter:grayscale(.3)}

    .error{color:var(--danger);font-size:.9rem}
    footer{color:var(--muted);text-align:center;padding:18px}
  </style>
</head>
<body>
  <header>
    <div class="title">RESTAURANTE CHAPADÃO TATUAPÉ</div>
    <div class="subtitle">Faça seu pedido e envie pelo WhatsApp</div>
  </header>

  <main class="container">
    <!-- PRODUTOS -->
    <section class="grid">
      <article class="card sm-4">
        <div class="product">
          <div>
            <h3>Marmitex de Feijoada <span class="muted">(Grande)</span></h3>
            <div class="muted">Serve bem 1 pessoa com fome</div>
          </div>
          <div class="price" data-price="70" id="p-price-grande">R$ 70,00</div>
        </div>
        <div class="qty" style="margin-top:10px">
          <button type="button" data-action="dec" data-target="qtd-grande" aria-label="Diminuir">−</button>
          <input id="qtd-grande" type="number" inputmode="numeric" min="0" value="0" aria-label="Quantidade grande" />
          <button type="button" data-action="inc" data-target="qtd-grande" aria-label="Aumentar">+</button>
        </div>
      </article>

      <article class="card sm-4">
        <div class="product">
          <div>
            <h3>Marmitex de Feijoada <span class="muted">(Médio)</span></h3>
            <div class="muted">Serve 1 pessoa</div>
          </div>
          <div class="price" data-price="50" id="p-price-medio">R$ 50,00</div>
        </div>
        <div class="qty" style="margin-top:10px">
          <button type="button" data-action="dec" data-target="qtd-medio" aria-label="Diminuir">−</button>
          <input id="qtd-medio" type="number" inputmode="numeric" min="0" value="0" aria-label="Quantidade médio" />
          <button type="button" data-action="inc" data-target="qtd-medio" aria-label="Aumentar">+</button>
        </div>
      </article>

      <article class="card sm-4">
        <div class="product">
          <div>
            <h3>Marmitex de Feijoada <span class="muted">(Pequeno)</span></h3>
            <div class="muted">Serve 1 pessoa leve</div>
          </div>
          <div class="price" data-price="35" id="p-price-pequeno">R$ 35,00</div>
        </div>
        <div class="qty" style="margin-top:10px">
          <button type="button" data-action="dec" data-target="qtd-pequeno" aria-label="Diminuir">−</button>
          <input id="qtd-pequeno" type="number" inputmode="numeric" min="0" value="0" aria-label="Quantidade pequeno" />
          <button type="button" data-action="inc" data-target="qtd-pequeno" aria-label="Aumentar">+</button>
        </div>
      </article>

      <article class="card sm-6">
        <div class="row two">
          <div>
            <label for="opcao">Opção de escolha (ex.: sem torresmo, com farofa, etc.)</label>
            <input id="opcao" placeholder="Escreva suas preferências (opcional)" />
          </div>
          <div>
            <label for="obs">Observações</label>
            <input id="obs" placeholder="Ex.: Portaria, alergias, ponto de referência" />
          </div>
        </div>
      </article>

      <article class="card sm-6">
        <div class="row two">
          <div>
            <label for="nome">Nome completo</label>
            <input id="nome" autocomplete="name" placeholder="Seu nome" />
          </div>
          <div>
            <label for="whats">Seu WhatsApp (DDD+Número)</label>
            <input id="whats" inputmode="numeric" autocomplete="tel" placeholder="11999999999" />
          </div>
        </div>
        <div class="row two" style="margin-top:10px">
          <div>
            <label for="endereco">Endereço (Rua/Avenida)</label>
            <input id="endereco" autocomplete="address-line1" placeholder="Rua Exemplo" />
          </div>
          <div>
            <label for="numero">Número</label>
            <input id="numero" inputmode="numeric" placeholder="123" />
          </div>
        </div>
        <div class="row two" style="margin-top:10px">
          <div>
            <label for="complemento">Complemento</label>
            <input id="complemento" autocomplete="address-line2" placeholder="Ap 12, Casa 2, Fundos..." />
          </div>
          <div>
            <label for="bairro">Bairro</label>
            <input id="bairro" placeholder="Seu bairro" />
          </div>
        </div>
      </article>

      <article class="card sm-6">
        <div class="total">
          <strong>Total</strong>
          <strong id="total">R$ 0,00</strong>
        </div>
        <div id="erros" class="error" style="margin-top:10px"></div>
        <div style="margin-top:10px">
          <label class="muted">Resumo do pedido</label>
          <div id="resumo" class="summary">Nenhum item selecionado.</div>
        </div>
      </article>

      <article class="card sm-6">
        <button id="btnEnviar" class="btn" type="button">
          📲 Enviar pedido pelo WhatsApp
        </button>
        <div class="muted" style="margin-top:8px;font-size:.9rem">O pedido será enviado para o WhatsApp do restaurante: <strong>+55 11 97551-6223</strong></div>
      </article>
    </section>
  </main>

  <footer>
    <small>© <span id="year"></span> RESTAURANTE CHAPADÃO TATUAPÉ — Seven Automação Comercial</small>
  </footer>

  <script>
    const BRL = new Intl.NumberFormat('pt-BR',{ style:'currency', currency:'BRL' });
    const restaurantNumber = '5511975516223';

    const ids = {
      grande:{ qty:'qtd-grande', price:70, label:'Marmitex de Feijoada (Grande)' },
      medio:{ qty:'qtd-medio', price:50, label:'Marmitex de Feijoada (Médio)' },
      pequeno:{ qty:'qtd-pequeno', price:35, label:'Marmitex de Feijoada (Pequeno)' }
    };

    const inputs = Object.fromEntries(Object.entries(ids).map(([k,v])=>[k, document.getElementById(v.qty)]));
    const btns = Array.from(document.querySelectorAll('button[data-action]'));
    const totalEl = document.getElementById('total');
    const resumoEl = document.getElementById('resumo');
    const errosEl = document.getElementById('erros');

    const campos = {
      opcao: document.getElementById('opcao'),
      obs: document.getElementById('obs'),
      nome: document.getElementById('nome'),
      whats: document.getElementById('whats'),
      endereco: document.getElementById('endereco'),
      numero: document.getElementById('numero'),
      complemento: document.getElementById('complemento'),
      bairro: document.getElementById('bairro')
    };

    function sanitizeInt(v){
      const n = parseInt(String(v).replace(/\D/g,''),10);
      return Number.isFinite(n) && n>0 ? n : 0;
    }

    function updateTotals(){
      let total = 0;
      let linhas = [];

      for(const [k,conf] of Object.entries(ids)){
        const q = sanitizeInt(inputs[k].value);
        inputs[k].value = q; // normaliza
        if(q>0){
          const sub = q*conf.price;
          total += sub;
          linhas.push(`- ${conf.label} x${q} — ${BRL.format(sub)}`);
        }
      }

      totalEl.textContent = BRL.format(total);
      resumoEl.textContent = linhas.length ? linhas.join('\n') : 'Nenhum item selecionado.';
      return total;
    }

    function validar(){
      const total = updateTotals();
      const msgs = [];
      if(total <= 0) msgs.push('Selecione ao menos 1 item.');
      if(!campos.nome.value.trim()) msgs.push('Informe seu nome.');
      if(!campos.endereco.value.trim()) msgs.push('Informe o endereço.');
      if(!campos.numero.value.trim()) msgs.push('Informe o número da casa/prédio.');
      if(!campos.bairro.value.trim()) msgs.push('Informe o bairro.');
      const w = campos.whats.value.replace(/\D/g,'');
      if(w.length < 10) msgs.push('Informe um WhatsApp válido (com DDD).');
      errosEl.textContent = msgs.join(' ');
      return msgs.length === 0;
    }

    function buildOrderText(){
      const total = updateTotals();
      const linhas = [];
      linhas.push('RESTAURANTE CHAPADÃO TATUAPÉ — NOVO PEDIDO');
      linhas.push('');
      linhas.push('Itens:');
      for(const [k,conf] of Object.entries(ids)){
        const q = sanitizeInt(inputs[k].value);
        if(q>0){
          const sub = q*conf.price;
          linhas.push(`• ${conf.label} x${q} — ${BRL.format(sub)}`);
        }
      }
      linhas.push('');
      if(campos.opcao.value.trim()) linhas.push(`Opções/Preferências: ${campos.opcao.value.trim()}`);
      if(campos.obs.value.trim()) linhas.push(`Observações: ${campos.obs.value.trim()}`);
      linhas.push('');
      linhas.push(`Total: ${BRL.format(total)}`);
      linhas.push('');
      linhas.push('Dados do cliente:');
      const comp = campos.complemento.value.trim() ? `, ${campos.complemento.value.trim()}` : '';
      linhas.push(`• Nome: ${campos.nome.value.trim()}`);
      linhas.push(`• Endereço: ${campos.endereco.value.trim()}, Nº ${campos.numero.value.trim()}${comp} — Bairro ${campos.bairro.value.trim()}`);
      const w = campos.whats.value.replace(/\D/g,'');
      linhas.push(`• WhatsApp: +55 ${w}`);
      linhas.push('');
      linhas.push('Obrigado!');
      return linhas.join('\n');
    }

    // Eventos
    btns.forEach(b=>{
      b.addEventListener('click', ()=>{
        const target = document.getElementById(b.dataset.target);
        const act = b.dataset.action;
        const v = sanitizeInt(target.value);
        target.value = Math.max(0, v + (act==='inc'?1:-1));
        updateTotals();
      });
    });

    Object.values(inputs).forEach(inp=>{
      inp.addEventListener('input', updateTotals);
      inp.addEventListener('change', updateTotals);
    });

    // Atualiza resumo e ano
    updateTotals();
    document.getElementById('year').textContent = new Date().getFullYear();

    document.getElementById('btnEnviar').addEventListener('click', ()=>{
      if(!validar()) return;
      const texto = buildOrderText();
      const url = `https://wa.me/${restaurantNumber}?text=${encodeURIComponent(texto)}`;
      window.open(url,'_blank');
    });
  </script>
</body>
</html>
