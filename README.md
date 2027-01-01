<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Caixa de Junta Dinheiro</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: #0d1117;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }

  .app {
    background: #161b22;
    border-radius: 24px;
    width: 100%;
    max-width: 400px;
    padding: 24px;
    box-shadow: 0 25px 60px rgba(0,0,0,0.6);
    border: 1px solid #21262d;
  }

  /* Cabeçalho */
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
  }
  .header .titulo {
    color: #e6edf3;
    font-size: 1rem;
    font-weight: 600;
  }
  .header .avatar {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: linear-gradient(135deg, #00d4ff, #0057ff);
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fff;
    font-weight: bold;
    font-size: 0.9rem;
  }

  /* Cartão de saldo */
  .cartao {
    background: linear-gradient(135deg, #0057ff 0%, #00d4ff 100%);
    border-radius: 20px;
    padding: 22px;
    color: #fff;
    position: relative;
    overflow: hidden;
    margin-bottom: 20px;
  }
  .cartao::before {
    content: '';
    position: absolute;
    top: -50%; right: -30%;
    width: 200px; height: 200px;
    background: rgba(255,255,255,0.12);
    border-radius: 50%;
  }
  .cartao::after {
    content: '';
    position: absolute;
    bottom: -60%; left: -20%;
    width: 180px; height: 180px;
    background: rgba(255,255,255,0.08);
    border-radius: 50%;
  }
  .cartao .rotulo {
    font-size: 0.8rem;
    opacity: 0.85;
    position: relative;
    z-index: 1;
  }
  .cartao .saldo {
    font-size: 2.1rem;
    font-weight: 700;
    margin-top: 6px;
    position: relative;
    z-index: 1;
    letter-spacing: -0.5px;
  }
  .cartao .chips {
    display: flex;
    gap: 8px;
    margin-top: 16px;
    position: relative;
    z-index: 1;
  }
  .cartao .chip {
    background: rgba(255,255,255,0.2);
    border-radius: 20px;
    padding: 4px 12px;
    font-size: 0.72rem;
    backdrop-filter: blur(4px);
  }

  /* Ações rápidas */
  .acoes {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 20px;
  }
  .acao {
    background: #21262d;
    border: 1px solid #30363d;
    border-radius: 14px;
    padding: 14px 8px;
    color: #e6edf3;
    text-align: center;
    cursor: pointer;
    transition: 0.2s;
    font-size: 0.75rem;
    font-weight: 500;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
  }
  .acao:hover { background: #30363d; transform: translateY(-2px); }
  .acao .icone {
    width: 34px; height: 34px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
  }
  .acao.guardar .icone { background: rgba(39,174,96,0.15); color: #2ecc71; }
  .acao.retirar .icone { background: rgba(231,76,60,0.15); color: #e74c3c; }
  .acao.zerar .icone { background: rgba(149,165,166,0.15); color: #95a5a6; }

  /* Área de valor */
  .input-area {
    background: #0d1117;
    border: 1px solid #30363d;
    border-radius: 14px;
    padding: 14px 16px;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
    transition: border-color 0.2s;
  }
  .input-area:focus-within { border-color: #00d4ff; }
  .input-area span { color: #8b949e; font-size: 1.1rem; font-weight: 600; }
  .input-area input {
    flex: 1;
    background: transparent;
    border: none;
    color: #e6edf3;
    font-size: 1.3rem;
    font-weight: 600;
    outline: none;
    width: 100%;
  }
  .input-area input::placeholder { color: #484f58; font-weight: 400; }

  /* Botão principal */
  .btn-principal {
    width: 100%;
    padding: 15px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(135deg, #0057ff, #00d4ff);
    color: #fff;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: 0.2s;
    margin-bottom: 20px;
  }
  .btn-principal:hover { filter: brightness(1.1); transform: translateY(-1px); }
  .btn-principal:active { transform: translateY(0); }

  /* Extrato */
  .extrato-titulo {
    color: #8b949e;
    font-size: 0.78rem;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    font-weight: 600;
    margin-bottom: 10px;
  }
  .extrato {
    max-height: 150px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding-right: 4px;
  }
  .extrato::-webkit-scrollbar { width: 5px; }
  .extrato::-webkit-scrollbar-thumb { background: #30363d; border-radius: 3px; }

  .item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #0d1117;
    border: 1px solid #21262d;
    border-radius: 12px;
    padding: 10px 12px;
  }
  .item .info { display: flex; align-items: center; gap: 10px; }
  .item .bolinha {
    width: 30px; height: 30px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.85rem;
    font-weight: bold;
  }
  .item.add .bolinha { background: rgba(46,204,113,0.15); color: #2ecc71; }
  .item.rem .bolinha { background: rgba(231,76,60,0.15); color: #e74c3c; }
  .item .data { color: #8b949e; font-size: 0.72rem; }
  .item .valor { font-weight: 700; font-size: 0.9rem; }
  .item.add .valor { color: #2ecc71; }
  .item.rem .valor { color: #e74c3c; }

  .vazio {
    color: #484f58;
    font-size: 0.85rem;
    text-align: center;
    padding: 20px 0;
  }
</style>
</head>
<body>
  <div class="app">
    <!-- Cabeçalho -->
    <div class="header">
      <div class="titulo">🏦 Meu Cofre Digital</div>
      <div class="avatar">R$</div>
    </div>

    <!-- Cartão de saldo -->
    <div class="cartao">
      <div class="rotulo">Saldo disponível</div>
      <div class="saldo" id="saldo">R$ 0,00</div>
      <div class="chips">
        <div class="chip">💳 Conta Digital</div>
        <div class="chip">🔒 Seguro</div>
      </div>
    </div>

    <!-- Ações rápidas -->
    <div class="acoes">
      <div class="acao guardar" onclick="modo('add')">
        <div class="icone">↓</div>
        Guardar
      </div>
      <div class="acao retirar" onclick="modo('rem')">
        <div class="icone">↑</div>
        Retirar
      </div>
      <div class="acao zerar" onclick="zerar()">
        <div class="icone">✕</div>
        Zerar
      </div>
    </div>

    <!-- Input -->
    <div class="input-area">
      <span>R$</span>
      <input type="number" id="valor" placeholder="0,00" step="0.01" min="0">
    </div>

    <button class="btn-principal" id="btnAcao" onclick="executar()">Guardar Dinheiro</button>

    <!-- Extrato -->
    <div class="extrato-titulo">Extrato</div>
    <div class="extrato" id="extrato"></div>
  </div>

<script>
  let saldo = parseFloat(localStorage.getItem('saldoJunta')) || 0;
  let movimentos = JSON.parse(localStorage.getItem('movJunta')) || [];
  let acaoAtual = 'add';

  function modo(tipo) {
    acaoAtual = tipo;
    const btn = document.getElementById('btnAcao');
    if (tipo === 'add') {
      btn.textContent = 'Guardar Dinheiro';
      btn.style.background = 'linear-gradient(135deg, #0057ff, #00d4ff)';
    } else {
      btn.textContent = 'Retirar Dinheiro';
      btn.style.background = 'linear-gradient(135deg, #e74c3c, #c0392b)';
    }
    document.getElementById('valor').focus();
  }

  function formatar(v) {
    return 'R$ ' + v.toFixed(2).replace('.', ',').replace(/\B(?=(\d{3})+(?!\d))/g, '.');
  }

  function atualizar() {
    document.getElementById('saldo').textContent = formatar(saldo);
    localStorage.setItem('saldoJunta', saldo);
    localStorage.setItem('movJunta', JSON.stringify(movimentos));

    const ex = document.getElementById('extrato');
    ex.innerHTML = '';
    if (movimentos.length === 0) {
      ex.innerHTML = '<div class="vazio">Nenhuma movimentação ainda</div>';
      return;
    }
    movimentos.slice().reverse().forEach(m => {
      const div = document.createElement('div');
      div.className = 'item ' + m.tipo;
      div.innerHTML = `
        <div class="info">
          <div class="bolinha">${m.tipo === 'add' ? '+' : '−'}</div>
          <div>
            <div style="color:#e6edf3;font-size:0.85rem;font-weight:600;">
              ${m.tipo === 'add' ? 'Depósito' : 'Saque'}
            </div>
            <div class="data">${m.data}</div>
          </div>
        </div>
        <div class="valor">${m.tipo === 'add' ? '+' : '−'} ${formatar(m.valor)}</div>
      `;
      ex.appendChild(div);
    });
  }

  function executar() {
    const v = parseFloat(document.getElementById('valor').value);
    if (isNaN(v) || v <= 0) return alert('Digite um valor válido!');

    if (acaoAtual === 'add') {
      saldo += v;
      movimentos.push({ tipo: 'add', valor: v, data: new Date().toLocaleString('pt-BR') });
    } else {
      if (v > saldo) return alert('Saldo insuficiente!');
      saldo -= v;
      movimentos.push({ tipo: 'rem', valor: v, data: new Date().toLocaleString('pt-BR') });
    }

    document.getElementById('valor').value = '';
    atualizar();
  }

  function zerar() {
    if (!confirm('Zerar todo o saldo e o extrato?')) return;
    saldo = 0;
    movimentos = [];
    atualizar();
  }

  atualizar();
</script>
</body>
</html>
