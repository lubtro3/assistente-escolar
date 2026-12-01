# assistente<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Assistente Escolar</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI',system-ui,sans-serif; }
  body {
    background: linear-gradient(135deg,#667eea 0%,#764ba2 100%);
    min-height:100vh; display:flex; justify-content:center; align-items:center; padding:20px;
  }
  .container {
    width:100%; max-width:850px; background:#fff;
    border-radius:24px; box-shadow:0 25px 50px rgba(0,0,0,0.25);
    overflow:hidden; display:flex; flex-direction:column; height:92vh; max-height:900px;
  }
  header {
    background:linear-gradient(135deg,#667eea,#764ba2);
    color:white; padding:18px; text-align:center;
  }
  header h1 { font-size:1.4rem; }
  header p { opacity:.9; font-size:.82rem; margin-top:3px; }

  .tabs { display:flex; background:#f5f6ff; border-bottom:2px solid #e0e4ff; }
  .tab {
    flex:1; padding:14px 6px; text-align:center; cursor:pointer;
    font-weight:600; color:#888; font-size:.85rem;
    border-bottom:3px solid transparent; transition:.2s;
  }
  .tab:hover { background:#eceeff; color:#667eea; }
  .tab.active { color:#667eea; background:#fff; border-bottom-color:#667eea; }

  .content { flex:1; display:none; flex-direction:column; overflow:hidden; }
  .content.active { display:flex; }

  /* CHAT */
  .chat-area { flex:1; overflow-y:auto; padding:20px; display:flex; flex-direction:column; gap:14px; }
  .message { display:flex; gap:10px; max-width:85%; animation:fadeIn .3s; }
  @keyframes fadeIn { from{opacity:0;transform:translateY(10px);} to{opacity:1;transform:none;} }
  .message.user { align-self:flex-end; flex-direction:row-reverse; }
  .avatar {
    width:36px; height:36px; border-radius:50%; display:flex;
    align-items:center; justify-content:center; font-size:1.1rem; flex-shrink:0;
  }
  .user .avatar { background:#667eea; color:#fff; }
  .bot .avatar { background:#f0f2ff; color:#667eea; }
  .bubble {
    padding:12px 18px; border-radius:18px; line-height:1.5;
    font-size:.92rem; word-wrap:break-word; white-space:pre-wrap;
  }
  .user .bubble { background:#667eea; color:#fff; border-bottom-right-radius:4px; }
  .bot .bubble { background:#f0f2ff; color:#333; border-bottom-left-radius:4px; }

  .suggestions { padding:0 20px 10px; display:flex; flex-wrap:wrap; gap:6px; max-height:80px; overflow-y:auto; }
  .chip {
    background:#f0f2ff; color:#667eea; padding:6px 12px; border-radius:20px;
    font-size:.74rem; cursor:pointer; border:1px solid #e0e4ff;
  }
  .chip:hover { background:#e0e4ff; }

  .input-area {
    padding:14px 20px; background:#fff; border-top:1px solid #e0e0e0;
    display:flex; gap:10px;
  }
  .input-area input {
    flex:1; padding:13px 16px; border:2px solid #e0e0e0; border-radius:30px;
    font-size:.9rem; outline:none;
  }
  .input-area input:focus { border-color:#667eea; }
  .input-area button {
    padding:13px 26px; background:linear-gradient(135deg,#667eea,#764ba2);
    color:#fff; border:none; border-radius:30px; font-weight:600;
    cursor:pointer; font-size:.9rem;
  }
  .input-area button:hover { transform:scale(1.02); }

  /* FORMULÁRIOS */
  .scroll-area { flex:1; overflow-y:auto; padding:22px; }
  .intro {
    background:#f5f6ff; border-left:4px solid #667eea; padding:14px 18px;
    border-radius:10px; margin-bottom:20px; font-size:.86rem; color:#555; line-height:1.5;
  }
  .intro strong { color:#667eea; }
  .group { margin-bottom:16px; }
  .group label { display:block; margin-bottom:6px; color:#555; font-weight:600; font-size:.85rem; }
  .group input, .group textarea, .group select {
    width:100%; padding:12px 16px; border:2px solid #e0e0e0; border-radius:12px;
    font-size:.9rem; outline:none; font-family:inherit;
  }
  .group input:focus, .group textarea:focus, .group select:focus { border-color:#667eea; }
  .group textarea { min-height:100px; resize:vertical; }
  .btn-full {
    width:100%; padding:14px; background:linear-gradient(135deg,#667eea,#764ba2);
    color:#fff; border:none; border-radius:12px; font-weight:600;
    font-size:.95rem; cursor:pointer;
  }
  .sucesso {
    display:none; background:#d4edda; color:#155724; padding:12px 16px;
    border-radius:10px; margin-bottom:16px; font-size:.86rem; border-left:4px solid #28a745;
  }
  .sucesso.show { display:block; }
  .lista { margin-top:25px; }
  .lista h3 {
    font-size:1rem; color:#333; margin-bottom:12px; padding-bottom:8px;
    border-bottom:2px solid #e0e4ff;
  }
  .card {
    background:#f9fafc; border-left:4px solid #667eea; padding:12px 15px;
    border-radius:8px; margin-bottom:10px; font-size:.85rem;
  }
  .card-header { display:flex; justify-content:space-between; flex-wrap:wrap; gap:6px; margin-bottom:6px; }
  .tag { background:#667eea; color:#fff; padding:2px 9px; border-radius:12px; font-size:.7rem; font-weight:600; }
  .tag.pendente { background:#f0ad4e; }
  .data { color:#999; font-size:.72rem; }
  .autor { font-weight:600; color:#444; font-size:.82rem; }
  .texto { color:#555; margin-top:6px; line-height:1.5; white-space:pre-wrap; }
  .vazio { text-align:center; color:#999; font-size:.85rem; padding:20px; font-style:italic; }

  @media(max-width:600px){
    .container{height:96vh;}
    .tab{font-size:.75rem;padding:12px 4px;}
    .message{max-width:95%;}
  }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>🤖 Assistente Escolar</h1>
    <p>Dúvidas de matérias + recados para os setores</p>
  </header>

  <div class="tabs">
    <div class="tab active" onclick="mudarAba('chat',this)">💬 Dúvidas</div>
    <div class="tab" onclick="mudarAba('minhas',this)">❓ Minhas Dúvidas</div>
    <div class="tab" onclick="mudarAba('setores',this)">📨 Setores</div>
  </div>

  <!-- ABA CHAT -->
  <div class="content active" id="content-chat">
    <div class="chat-area" id="chatArea">
      <div class="message bot">
        <div class="avatar">🤖</div>
        <div class="bubble">
          Olá, aluno! 👋 Sou o assistente escolar.
          Pergunte sobre Matemática, Português, História, Geografia, Ciências, Física, Química, Inglês, Filosofia e Artes!
        </div>
      </div>
    </div>
    <div class="suggestions" id="suggestions"></div>
    <div class="input-area">
      <input type="text" id="userInput" placeholder="Digite sua pergunta..." autocomplete="off">
      <button onclick="perguntar()">Enviar</button>
    </div>
  </div>

  <!-- ABA MINHAS DÚVIDAS -->
  <div class="content" id="content-minhas">
    <div class="scroll-area">
      <div class="intro">
        Não achou sua resposta? Escreva aqui sua dúvida. Ela fica <strong>registrada</strong> aguardando resposta de um professor. 📝
      </div>
      <div class="sucesso" id="msgDuvida">✅ Dúvida registrada com sucesso!</div>
      <form onsubmit="enviarDuvida(event)">
        <div class="group"><label>Seu nome</label><input type="text" id="dNome" required placeholder="Ex: Maria Santos"></div>
        <div class="group"><label>Turma (opcional)</label><input type="text" id="dTurma" placeholder="Ex: 8º Ano B"></div>
        <div class="group">
          <label>Matéria</label>
          <select id="dMateria" required>
            <option value="">Selecione</option>
            <option>Matemática</option><option>Português</option><option>História</option>
            <option>Geografia</option><option>Ciências</option><option>Biologia</option>
            <option>Física</option><option>Química</option><option>Inglês</option>
            <option>Filosofia</option><option>Artes</option><option>Outra</option>
          </select>
        </div>
        <div class="group"><label>Sua dúvida</label><textarea id="dTexto" required placeholder="Escreva aqui..."></textarea></div>
        <button class="btn-full" type="submit">Registrar Dúvida 📝</button>
      </form>
      <div class="lista">
        <h3>❓ Dúvidas Registradas</h3>
        <div id="duvidasContainer"><p class="vazio">Nenhuma dúvida ainda.</p></div>
      </div>
    </div>
  </div>

  <!-- ABA SETORES -->
  <div class="content" id="content-setores">
    <div class="scroll-area">
      <div class="intro">Escolha o setor e escreva seu recado. 📨</div>
      <div class="sucesso" id="msgRecado">✅ Recado enviado!</div>
      <form onsubmit="enviarRecado(event)">
        <div class="group"><label>Seu nome</label><input type="text" id="rNome" required placeholder="Ex: João Silva"></div>
        <div class="group"><label>Turma (opcional)</label><input type="text" id="rTurma" placeholder="Ex: 9º Ano A"></div>
        <div class="group">
          <label>Setor</label>
          <select id="rSetor" required>
            <option value="">Selecione</option>
            <option>Diretoria</option><option>Manutenção</option><option>Almoxarifado</option>
            <option>Secretaria</option><option>Coordenação</option><option>Biblioteca</option>
          </select>
        </div>
        <div class="group"><label>Recado</label><textarea id="rTexto" required placeholder="Escreva seu recado..."></textarea></div>
        <button class="btn-full" type="submit">Enviar Recado 📨</button>
      </form>
      <div class="lista">
        <h3>📬 Recados Enviados</h3>
        <div id="recadosContainer"><p class="vazio">Nenhum recado ainda.</p></div>
      </div>
    </div>
  </div>
</div>

<script>
/* ============ BASE DE CONHECIMENTO ============ */
const BASE_CONHECIMENTO = [
  // MATEMÁTICA
  { perguntas:["quanto é 1 + 1","1 + 1","1+1","um mais um"], resposta:"🔢 1 + 1 = 2 (dois)!" },
  { perguntas:["teorema de bhaskara","bhaskara","fórmula de bhaskara","equação de 2 grau","equação do segundo grau"],
    resposta:"📐 TEOREMA DE BHASKARA\n\nax² + bx + c = 0 (a ≠ 0)\n\n1) Δ = b² - 4ac\n2) x = (-b ± √Δ) / 2a\n\nΔ>0 → 2 raízes\nΔ=0 → 1 raiz dupla\nΔ<0 → nenhuma raiz real\n\nEx: x² - 5x + 6 = 0 → Δ = 1 → x = (5±1)/2 → x₁=3, x₂=2 ✅" },
  { perguntas:["teorema de pitágoras","pitagoras","hipotenusa","catetos"],
    resposta:"📐 PITÁGORAS\n\na² = b² + c² (triângulo retângulo)\n\na = hipotenusa, b e c = catetos\n\nEx: 3 e 4 → a² = 9+16 = 25 → a = 5 ✅" },
  { perguntas:["regra de três","regra de tres","proporção"],
    resposta:"🔢 REGRA DE TRÊS\n\n2 kg → R$10\n5 kg → x\n2x = 50 → x = 25 ✅ R$25" },
  { perguntas:["fração","frações","somar frações","multiplicar frações"],
    resposta:"🍕 FRAÇÕES\n\nSoma: mesmo denominador → soma numeradores.\nDiferentes → MMC.\nEx: 1/2 + 1/3 = 3/6 + 2/6 = 5/6\n\nMultiplicação: numerador×numerador, denominador×denominador.\nEx: 2/3 × 4/5 = 8/15" },
  { perguntas:["porcentagem","como calcular porcentagem"],
    resposta:"💯 PORCENTAGEM\n\n20% de 150 = 0,20 × 150 = 30\n\nAumento 10% → ×1,10\nDesconto 10% → ×0,90" },
  { perguntas:["mdc","máximo divisor comum"], resposta:"🔢 MDC(12,18) = 6 ✅" },
  { perguntas:["mmc","mínimo múltiplo comum"], resposta:"🔢 MMC(4,6) = 12 ✅" },
  { perguntas:["raiz quadrada","como calcular raiz"], resposta:"🔢 √4=2 | √9=3 | √16=4 | √25=5 | √100=10" },
  { perguntas:["equação de 1 grau","equação do primeiro grau"],
    resposta:"📐 EQUAÇÃO 1º GRAU\n\n2x+6=14 → 2x=8 → x=4 ✅" },
  { perguntas:["área do quadrado","área quadrado"], resposta:"📐 Área quadrado = L²" },
  { perguntas:["área do retângulo","área retangulo"], resposta:"📐 Área retângulo = base × altura" },
  { perguntas:["área do triângulo","área triangulo"], resposta:"📐 Área triângulo = (base × altura)/2" },
  { perguntas:["números primos","numeros primos"],
    resposta:"🔢 PRIMOS: 2,3,5,7,11,13,17,19,23,29...\n\n1 NÃO é primo. 2 é o único par primo." },

  // PORTUGUÊS
  { perguntas:["substantivo","o que é substantivo"],
    resposta:"📚 SUBSTANTIVO\n\nDá nome aos seres, objetos, lugares e ideias.\n• Próprio: específico (Brasil, Maria) — maiúscula.\n• Comum: geral (cidade, menino) — minúscula." },
  { perguntas:["verbo","o que é verbo","tempos verbais"],
    resposta:"📝 VERBO\n\nExpressa ação, estado ou fenômeno.\nVaria em tempo, pessoa, número e modo." },
  { perguntas:["adjetivo","o que é adjetivo"],
    resposta:"📚 ADJETIVO\n\nCaracteriza o substantivo (menino alto, casa bonita)." },
  { perguntas:["sujeito","predicado","sujeito e predicado"],
    resposta:"📝 SUJEITO E PREDICADO\n\n\"O menino correu\"\nSujeito = O menino\nPredicado = correu" },
  { perguntas:["crase","quando usar crase"],
    resposta:"📝 CRASE (à)\n\nAntes de palavra feminina: Vou à escola.\nNÃO antes de verbo, palavra masculina ou pronome." },
  { perguntas:["figuras de linguagem","metáfora","comparação","personificação"],
    resposta:"📚 FIGURAS DE LINGUAGEM\n\n• Metáfora: comparação implícita (Ele é um leão).\n• Comparação: usa \"como\".\n• Personificação: dá vida ao inanimado.\n• Hipérbole: exagero.\n• Ironia: dizer o contrário." },
  { perguntas:["gêneros textuais","tipos de texto"],
    resposta:"📚 GÊNEROS\n\nNarrativo, descritivo, dissertativo, injuntivo, poético." },

  // HISTÓRIA
  { perguntas:["revolução francesa","o que foi a revolução francesa"],
    resposta:"🇫🇷 REVOLUÇÃO FRANCESA (1789)\n\nCausas: crise econômica, desigualdade social, Iluminismo.\nFim do Antigo Regime." },
  { perguntas:["descobrimento do brasil","quem descobriu o brasil"],
    resposta:"🇧🇷 Cabral, 22/04/1500, em Porto Seguro (BA).\n\nO território já era habitado por indígenas." },
  { perguntas:["independência do brasil","7 de setembro","independencia"],
    resposta:"🇧🇷 7/09/1822 — Dom Pedro I: \"Independência ou Morte!\" no rio Ipiranga (SP)." },
  { perguntas:["segunda guerra mundial","2 guerra","segunda guerra"],
    resposta:"🌍 2ª GUERRA (1939-1945)\n\nAliados × Eixo.\nInício: invasão da Polônia.\nFim: rendição da Alemanha e bombas atômicas no Japão." },
  { perguntas:["escravidão","abolição","lei áurea"],
    resposta:"⛓️ Abolição: 13/05/1888 — Lei Áurea, Princesa Isabel." },

  // GEOGRAFIA
  { perguntas:["biomas","biomas brasileiros"],
    resposta:"🌎 BIOMAS: Amazônia, Cerrado, Mata Atlântica, Caatinga, Pampa, Pantanal." },
  { perguntas:["placas tectônicas","terremoto"],
    resposta:"🌍 PLACAS TECTÔNICAS\n\nCausam terremotos, vulcões, montanhas e tsunamis." },
  { perguntas:["relevo","tipos de relevo"],
    resposta:"⛰️ RELEVO: planície, planalto, montanha, depressão." },
  { perguntas:["clima","tempo","clima e tempo"],
    resposta:"🌦️ CLIMA × TEMPO\n\nTempo: momento (hoje chove).\nClima: padrão de anos (Nordeste é seco)." },

  // CIÊNCIAS / BIOLOGIA
  { perguntas:["fotossíntese","como funciona a fotossíntese"],
    resposta:"🌱 FOTOSSÍNTESE\n\nLuz solar + CO₂ + água → glicose + O₂\nAcontece nos cloroplastos das folhas." },
  { perguntas:["célula","partes da célula"],
    resposta:"🔬 CÉLULA\n\nMembrana, citoplasma e núcleo (DNA).\nAnimal: sem parede. Vegetal: com parede e cloroplastos." },
  { perguntas:["ecossistema","cadeia alimentar"],
    resposta:"🌳 ECOSSISTEMA\n\nProdutores → consumidores → decompositores." },
  { perguntas:["sistema solar","planetas"],
    resposta:"🪐 PLANETAS: Mercúrio, Vênus, Terra, Marte, Júpiter, Saturno, Urano, Netuno." },
  { perguntas:["dna"],
    resposta:"🧬 DNA\n\nDupla hélice com bases A, T, C, G. Fica no núcleo." },

  // FÍSICA
  { perguntas:["leis de newton","primeira lei de newton","segunda lei de newton","terceira lei de newton"],
    resposta:"⚙️ LEIS DE NEWTON\n\n1ª (Inércia): corpo mantém seu estado.\n2ª: F = m × a\n3ª: Ação e reação." },
  { perguntas:["velocidade média","como calcular velocidade"],
    resposta:"🏃 Vm = ΔS / Δt\n\nEx: 100 km em 2h → 50 km/h" },
  { perguntas:["energia","tipos de energia"],
    resposta:"⚡ ENERGIA: cinética, potencial, térmica, elétrica, química, solar.\nEla se transforma, não se cria nem destrói." },
  { perguntas:["eletricidade","corrente elétrica","lei de ohm"],
    resposta:"🔌 Lei de Ohm: U = R × i" },

  // QUÍMICA
  { perguntas:["átomo","partes do átomo"],
    resposta:"⚛️ ÁTOMO\n\nPrótons (+) e nêutrons (0) no núcleo; elétrons (-) na eletrosfera." },
  { perguntas:["tabela periódica"],
    resposta:"🧪 TABELA PERIÓDICA\n\nOrganiza elementos por número atômico.\nEx: H, O, Fe, Au." },
  { perguntas:["reação química"],
    resposta:"⚗️ REAÇÃO QUÍMICA\n\nReagentes → produtos.\nEx: 2H₂ + O₂ → 2H₂O" },

  // INGLÊS
  { perguntas:["verbo to be","to be"],
    resposta:"🇬🇧 TO BE\n\nPresente: I am / You are / He is / She is / It is / We are / They are\nPassado: I was / You were / He was / We were / They were" },
  { perguntas:["simple present","presente simples"],
    resposta:"🇬🇧 SIMPLE PRESENT\n\nI play / He plays\nNegativa: don't / doesn't\nInterrogativa: Do / Does" },
  { perguntas:["past simple","passado simples"],
    resposta:"🇬🇧 PAST SIMPLE\n\nRegulares: +ed (played)\nIrregulares: go→went, eat→ate\nNegativa: didn't + verbo base" },

  // FILOSOFIA / SOCIOLOGIA / ARTES
  { perguntas:["filosofia","o que é filosofia"],
    resposta:"🤔 FILOSOFIA: amor à sabedoria. Reflexão sobre existência, ética e verdade." },
  { perguntas:["sócrates","platão","aristóteles"],
    resposta:"🏛️ Sócrates (maiêutica), Platão (mundo das ideias), Aristóteles (lógica e ética)." },
  { perguntas:["sociologia","o que é sociologia"],
    resposta:"👥 SOCIOLOGIA: estuda sociedade, cultura e instituições.\nDurkheim, Weber, Marx." },
  { perguntas:["arte","artes","tipos de arte"],
    resposta:"🎨 ARTES: música, pintura, escultura, dança, teatro, literatura, cinema." }
];

const RESPOSTA_PADRAO = "🤔 Ainda não tenho resposta pronta para essa pergunta.\n\nRegistre sua dúvida na aba \"❓ Minhas Dúvidas\" para um professor responder!\n\nTente perguntar sobre: Bhaskara, Pitágoras, fotossíntese, Revolução Francesa, leis de Newton, verbo to be...";

/* ============ LÓGICA ============ */
function mudarAba(nome, el) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.content').forEach(c => c.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('content-' + nome).classList.add('active');
  if (nome === 'minhas') renderizarDuvidas();
  if (nome === 'setores') renderizarRecados();
}

function renderizarSugestoes() {
  const sug = ["quanto é 1 + 1","teorema de bhaskara","fotossíntese","revolução francesa","leis de newton","verbo to be","porcentagem","placas tectônicas"];
  const el = document.getElementById('suggestions');
  sug.forEach(t => {
    const c = document.createElement('div');
    c.className = 'chip';
    c.textContent = t;
    c.onclick = () => { document.getElementById('userInput').value = t; perguntar(); };
    el.appendChild(c);
  });
}

function normalizar(txt) {
  return txt.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'')
    .replace(/[^\w\s+\-*/=]/g,'').replace(/\s+/g,' ').trim();
}

function buscarResposta(perguntaUsuario) {
  const pn = normalizar(perguntaUsuario);
  const palavrasU = pn.split(/\s+/).filter(p => p.length > 1);
  let melhor = null, maior = 0;
  for (const item of BASE_CONHECIMENTO) {
    for (const pb of item.perguntas) {
      const bn = normalizar(pb);
      const palavrasB = bn.split(/\s+/).filter(p => p.length > 1);
      let pts = 0;
      for (const p of palavrasU) if (palavrasB.includes(p)) pts++;
      if (pn.includes(bn) || bn.includes(pn)) pts += 5;
      if (pts > maior) { maior = pts; melhor = item; }
    }
  }
  return maior >= 1 ? melhor.resposta : RESPOSTA_PADRAO;
}

function adicionarMensagem(texto, tipo) {
  const div = document.createElement('div');
  div.className = 'message ' + tipo;
  const av = document.createElement('div');
  av.className = 'avatar';
  av.textContent = tipo === 'user' ? '👤' : '🤖';
  const b = document.createElement('div');
  b.className = 'bubble';
  b.textContent = texto;
  div.appendChild(av); div.appendChild(b);
  document.getElementById('chatArea').appendChild(div);
  document.getElementById('chatArea').scrollTop = document.getElementById('chatArea').scrollHeight;
}

function perguntar() {
  const inp = document.getElementById('userInput');
  const p = inp.value.trim();
  if (!p) return;
  adicionarMensagem(p, 'user');
  inp.value = '';
  setTimeout(() => adicionarMensagem(buscarResposta(p), 'bot'), 300);
}

document.getElementById('userInput').addEventListener('keypress', e => {
  if (e.key === 'Enter') perguntar();
});

/* ===== DÚVIDAS ===== */
function getDuvidas() { return JSON.parse(localStorage.getItem('duvidasEscolares') || '[]'); }
function setDuvidas(a) { localStorage.setItem('duvidasEscolares', JSON.stringify(a)); }

function enviarDuvida(e) {
  e.preventDefault();
  const nova = {
    nome: document.getElementById('dNome').value.trim(),
    turma: document.getElementById('dTurma').value.trim(),
    materia: document.getElementById('dMateria').value,
    texto: document.getElementById('dTexto').value.trim(),
    data: new Date().toLocaleString('pt-BR')
  };
  const arr = getDuvidas();
  arr.unshift(nova);
  setDuvidas(arr);
  e.target.reset();
  document.getElementById('msgDuvida').classList.add('show');
  setTimeout(() => document.getElementById('msgDuvida').classList.remove('show'), 3000);
  renderizarDuvidas();
}

function renderizarDuvidas() {
  const cont = document.getElementById('duvidasContainer');
  const arr = getDuvidas();
  if (!arr.length) {
    cont.innerHTML = '<p class="vazio">Nenhuma dúvida ainda.</p>';
    return;
  }
  cont.innerHTML = arr.map(d => `
    <div class="card">
      <div class="card-header">
        <span class="autor">${escapar(d.nome)} ${d.turma ? '('+escapar(d.turma)+')' : ''}</span>
        <span class="tag pendente">Aguardando resposta</span>
        <span class="data">${d.data}</span>
      </div>
      <div class="autor">📚 ${escapar(d.materia)}</div>
      <div class="texto">${escapar(d.texto)}</div>
    </div>
  `).join('');
}

/* ===== RECADOS ===== */
function getRecados() { return JSON.parse(localStorage.getItem('recadosSetores') || '[]'); }
function setRecados(a) { localStorage.setItem('recadosSetores', JSON.stringify(a)); }

function enviarRecado(e) {
  e.preventDefault();
  const novo = {
    nome: document.getElementById('rNome').value.trim(),
    turma: document.getElementById('rTurma').value.trim(),
    setor: document.getElementById('rSetor').value,
    texto: document.getElementById('rTexto').value.trim(),
    data: new Date().toLocaleString('pt-BR')
  };
  const arr = getRecados();
  arr.unshift(novo);
  setRecados(arr);
  e.target.reset();
  document.getElementById('msgRecado').classList.add('show');
  setTimeout(() => document.getElementById('msgRecado').classList.remove('show'), 3000);
  renderizarRecados();
}

function renderizarRecados() {
  const cont = document.getElementById('recadosContainer');
  const arr = getRecados();
  if (!arr.length) {
    cont.innerHTML = '<p class="vazio">Nenhum recado ainda.</p>';
    return;
  }
  cont.innerHTML = arr.map(r => `
    <div class="card">
      <div class="card-header">
        <span class="autor">${escapar(r.nome)} ${r.turma ? '('+escapar(r.turma)+')' : ''}</span>
        <span class="tag">${escapar(r.setor)}</span>
        <span class="data">${r.data}</span>
      </div>
      <div class="texto">${escapar(r.texto)}</div>
    </div>
  `).join('');
}

function escapar(txt) {
  const div = document.createElement('div');
  div.textContent = txt || '';
  return div.innerHTML;
}

/* ===== INICIALIZAR ===== */
renderizarSugestoes();
document.getElementById('userInput').focus();
</script>
</body>
</html>-escolar