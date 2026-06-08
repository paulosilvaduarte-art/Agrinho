<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="EcoAgro - Simulador do Concurso Agrinho 2026 para avaliar práticas agrícolas sustentáveis." />
  <title>EcoAgro - Futuro Sustentável | Agrinho 2026</title>
  <style>
    :root {
      --primary: #2d6a4f;
      --secondary: #52b788;
      --accent: #d8f3dc;
      --accent-dark: #40916c;
      --dark: #1b4332;
      --muted: #495057;
      --surface: #ffffff;
      --surface-soft: #f8f9fa;
      --shadow: 0 20px 45px rgba(15, 37, 27, 0.08);
      --transition: 0.25s ease;
      --radius: 1.25rem;
    }

    *, *::before, *::after { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(180deg, #f7f9f8 0%, #eff3ef 100%);
      color: var(--dark);
      line-height: 1.6;
    }

    a { color: inherit; text-decoration: none; }

    .container {
      width: min(1120px, calc(100% - 2rem));
      margin: 0 auto;
    }

    header {
      position: fixed;
      top: 0;
      inset-inline: 0;
      background: rgba(255, 255, 255, 0.96);
      border-bottom: 1px solid rgba(34, 70, 49, 0.08);
      box-shadow: 0 10px 30px rgba(15, 37, 27, 0.08);
      z-index: 20;
      backdrop-filter: blur(10px);
    }

    .header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      padding: 1rem 0;
    }

    .logo {
      font-size: 1.4rem;
      font-weight: 900;
      letter-spacing: -0.04em;
      color: var(--primary);
    }

    .logo span { color: var(--secondary); }

    nav ul {
      display: flex;
      gap: 1.5rem;
      list-style: none;
      flex-wrap: wrap;
    }

    nav a {
      font-weight: 700;
      transition: color var(--transition);
    }

    nav a:hover,
    nav a:focus-visible {
      color: var(--secondary);
      outline: none;
    }

    .hero {
      padding: 9rem 0 5rem;
      position: relative;
      background: linear-gradient(135deg, rgba(216, 243, 220, 0.95), #e9ecef 60%);
      text-align: center;
      overflow: hidden;
    }

    .hero::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top left, rgba(82, 183, 136, 0.18), transparent 30%);
      pointer-events: none;
    }

    .hero-content { position: relative; }

    .badge {
      display: inline-flex;
      align-items: center;
      margin-bottom: 1rem;
      padding: 0.45rem 1rem;
      border-radius: 999px;
      background: var(--primary);
      color: var(--surface);
      font-weight: 700;
      font-size: 0.9rem;
      letter-spacing: 0.02em;
    }

    .hero h1 {
      font-size: clamp(2.4rem, 4vw, 4.25rem);
      line-height: 1.05;
      color: var(--dark);
      margin: 0 0 1rem;
    }

    .hero p {
      max-width: 44rem;
      margin: 0 auto 2rem;
      color: var(--muted);
      font-size: 1.1rem;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      border: 0;
      border-radius: 0.85rem;
      padding: 0.95rem 1.6rem;
      background: var(--primary);
      color: var(--surface);
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 16px 30px rgba(45, 106, 79, 0.18);
      transition: transform var(--transition), background var(--transition), box-shadow var(--transition);
    }

    .btn:hover,
    .btn:focus-visible {
      background: var(--accent-dark);
      transform: translateY(-1px);
      outline: none;
    }

    .section { padding: 4.5rem 0; }
    .section.alt { background: #eff3ef; }

    .section-title {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .section-title h2 {
      font-size: clamp(2rem, 2.5vw, 2.75rem);
      color: var(--primary);
      margin-bottom: 0.75rem;
    }

    .section-title p {
      max-width: 42rem;
      margin: 0 auto;
      color: var(--muted);
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--surface);
      padding: 1.75rem 1.5rem;
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      border: 1px solid rgba(45, 106, 79, 0.08);
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 24px 45px rgba(15, 37, 27, 0.1);
    }

    .card-icon {
      font-size: 2rem;
      margin-bottom: 1rem;
    }

    .card h3 {
      margin-bottom: 0.85rem;
      color: var(--dark);
      font-size: 1.2rem;
    }

    .card p { color: var(--muted); line-height: 1.75; }

    .how-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.3rem;
    }

    .step {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 1.8rem;
      border: 1px solid rgba(45, 106, 79, 0.08);
      box-shadow: var(--shadow);
    }

    .step strong {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 2.6rem;
      height: 2.6rem;
      margin-bottom: 1rem;
      border-radius: 50%;
      background: var(--secondary);
      color: var(--surface);
      font-size: 1rem;
    }

    .step h3 {
      margin: 0 0 0.8rem;
      font-size: 1.15rem;
      color: var(--dark);
    }

    .step p { color: var(--muted); line-height: 1.75; }

    .simulator-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.9fr;
      gap: 2rem;
      align-items: start;
    }

    .simulator-panel,
    .result-panel {
      background: var(--surface);
      padding: 2rem;
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      border: 1px solid rgba(45, 106, 79, 0.08);
    }

    .simulator-panel h3,
    .result-panel h3 {
      margin-top: 0;
      margin-bottom: 1.25rem;
      color: var(--primary);
      font-size: 1.4rem;
    }

    .field { margin-bottom: 1.25rem; }

    .field label {
      display: block;
      margin-bottom: 0.45rem;
      font-weight: 700;
      color: var(--dark);
    }

    .field select,
    .field input[type='range'] {
      width: 100%;
      min-height: 3.25rem;
      padding: 0.95rem 1rem;
      border: 1px solid #d5dcda;
      border-radius: 0.9rem;
      background: var(--surface-soft);
      font-size: 1rem;
      transition: border-color var(--transition);
    }

    .field select:focus,
    .field input[type='range']:focus {
      border-color: var(--secondary);
      outline: none;
      box-shadow: 0 0 0 4px rgba(82, 183, 136, 0.12);
    }

    .field small {
      display: block;
      margin-top: 0.35rem;
      color: var(--muted);
    }

    .field-range { display: grid; gap: 0.55rem; }

    .field-range output {
      display: block;
      text-align: right;
      color: var(--dark);
      font-weight: 700;
    }

    .progress {
      width: 100%;
      height: 0.95rem;
      border-radius: 999px;
      background: #e6ece5;
      overflow: hidden;
      margin: 1rem 0 1.3rem;
    }

    .progress-bar {
      width: 0%;
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, var(--secondary), var(--accent-dark));
      transition: width 0.45s ease;
    }

    .result-panel { display: grid; gap: 1rem; }

    .result-panel strong {
      display: block;
      font-size: 1.15rem;
      color: var(--primary);
      margin-bottom: 0.5rem;
    }

    .result-panel p { margin: 0; color: var(--muted); line-height: 1.7; }

    .result-details { display: grid; gap: 1rem; }

    .result-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 1rem;
    }

    .metric-card {
      padding: 1rem;
      border-radius: 0.95rem;
      background: rgba(82, 183, 136, 0.1);
      border: 1px solid rgba(82, 183, 136, 0.18);
    }

    .metric-card strong { display: block; margin-bottom: 0.45rem; color: var(--dark); }
    .metric-card span { color: var(--muted); line-height: 1.6; }

    .result-badges {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 0.8rem;
      margin-top: 1rem;
    }

    .badge-card {
      background: #f7faf7;
      padding: 1rem;
      border-radius: 0.85rem;
      border: 1px solid rgba(45, 106, 79, 0.08);
      font-size: 0.95rem;
      color: var(--muted);
    }

    .badge-card strong { display: block; margin-bottom: 0.35rem; color: var(--dark); }

    .result-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .secondary-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.95rem 1.4rem;
      border-radius: 0.85rem;
      border: 1px solid rgba(45, 106, 79, 0.15);
      background: #ffffff;
      color: var(--dark);
      font-weight: 700;
      cursor: pointer;
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .secondary-btn:hover,
    .secondary-btn:focus-visible {
      transform: translateY(-1px);
      box-shadow: 0 10px 22px rgba(45, 106, 79, 0.08);
      outline: none;
    }

    .faq-grid { display: grid; gap: 1rem; }

    details {
      background: var(--surface);
      padding: 1.2rem 1.3rem;
      border-radius: var(--radius);
      border: 1px solid rgba(45, 106, 79, 0.08);
      box-shadow: var(--shadow);
    }

    summary {
      cursor: pointer;
      font-weight: 700;
      color: var(--dark);
      list-style: none;
    }

    summary::-webkit-details-marker { display: none; }

    footer {
      background: var(--dark);
      color: var(--surface);
      text-align: center;
      padding: 2rem 1rem;
    }

    footer p { margin: 0; opacity: 0.85; font-size: 0.95rem; }

    .footer-brand {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 1rem;
      color: #cbd5cd;
    }

    .footer-brand strong { color: var(--surface); }

    @media (max-width: 960px) {
      .simulator-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 700px) {
      .header-row { flex-direction: column; text-align: center; }
      .hero { padding-top: 10.5rem; }
      .cards,
      .how-grid,
      .result-badges,
      .faq-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container header-row">
      <div class="logo">🌱 Eco<span>Agro</span></div>
      <nav aria-label="Navegação principal">
        <ul>
          <li><a href="#inicio">Início</a></li>
          <li><a href="#pilares">Pilares</a></li>
          <li><a href="#como-funciona">Como funciona</a></li>
          <li><a href="#simulador">Simulador</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="container hero-content">
        <span class="badge">CONCURSO AGRINHO 2026</span>
        <h1>Agro Forte, Futuro Sustentável</h1>
        <p>Conecte inovação, gestão da água e práticas regenerativas para aumentar produtividade com equilíbrio ambiental.</p>
        <div class="hero-actions">
          <a href="#simulador" class="btn">Testar o Simulador</a>
          <a href="#pilares" class="btn" style="background: #ffffff; color: var(--primary); box-shadow: 0 10px 24px rgba(45, 106, 79, 0.1);">Ver os Pilares</a>
          <a href="projecoes.html" target="_blank" rel="noopener" class="btn" style="background: linear-gradient(90deg, #52b788, #2d6a4f);">Testar meu rendimento ao longo dos anos</a>
        </div>
      </div>
    </section>

    <section class="section" id="pilares">
      <div class="container">
        <div class="section-title">
          <h2>Pilares da Agricultura Sustentável</h2>
          <p>Conheça os quatro pilares que ajudam o produtor a unir tecnologia, conservação e retorno financeiro.</p>
        </div>
        <div class="cards">
          <article class="card">
            <div class="card-icon">🚜</div>
            <h3>Tecnologia de Precisão</h3>
            <p>Mapeamento de solo, irrigação por gotejamento e monitoramento remoto para aplicar insumos apenas onde há necessidade.</p>
          </article>
          <article class="card">
            <div class="card-icon">💧</div>
            <h3>Manejo Hídrico</h3>
            <p>Colheita de chuva, reservatórios inteligentes e práticas de conservação que reduzem o consumo e melhoram a eficiência.</p>
          </article>
          <article class="card">
            <div class="card-icon">🌱</div>
            <h3>Solo Vivo</h3>
            <p>Rotação de culturas, adubação verde e cobertura permanente aumentam a saúde do solo e a resiliência da lavoura.</p>
          </article>
          <article class="card">
            <div class="card-icon">♻️</div>
            <h3>Círculo de Resíduos</h3>
            <p>Compostagem, reciclagem de embalagens e reaproveitamento de sobras transformam resíduos em recursos.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section alt" id="impacto">
      <div class="container">
        <div class="section-title">
          <h2>Impactos Reais</h2>
          <p>Veja como pequenas mudanças geram grande diferença no consumo, no solo e na qualidade da produção.</p>
        </div>
        <div class="cards">
          <article class="card">
            <div class="card-icon">⚡</div>
            <h3>Economia de energia</h3>
            <p>Fazendas inteligentes podem reduzir até 40% do consumo energético ao usar fontes renováveis e controle automático.</p>
          </article>
          <article class="card">
            <div class="card-icon">💦</div>
            <h3>Redução de água</h3>
            <p>Sistemas eficientes economizam até 35% da água, conservando recursos e garantindo o suprimento nos períodos secos.</p>
          </article>
          <article class="card">
            <div class="card-icon">🌿</div>
            <h3>Solo mais saudável</h3>
            <p>Práticas regenerativas aumentam a capacidade de retenção de água e estimulam a biodiversidade do solo.</p>
          </article>
          <article class="card">
            <div class="card-icon">📈</div>
            <h3>Produtividade estável</h3>
            <p>Campos preparados para variações climáticas apresentam safras mais consistentes e menor risco de perdas.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="como-funciona">
      <div class="container">
        <div class="section-title">
          <h2>Como funciona o simulador</h2>
          <p>Selecione as opções que representam sua fazenda e receba uma análise clara com recomendações práticas.</p>
        </div>
        <div class="how-grid">
          <article class="step">
            <strong>1</strong>
            <h3>Escolha suas práticas</h3>
            <p>Defina energia, manejo, água, solo e destino de resíduos para gerar um perfil sustentável.</p>
          </article>
          <article class="step">
            <strong>2</strong>
            <h3>Calcule sua pontuação</h3>
            <p>O simulador soma os indicadores e mostra a classificação que mais se aproxima do seu desempenho.</p>
          </article>
          <article class="step">
            <strong>3</strong>
            <h3>Compare resultados</h3>
            <p>Veja se sua fazenda está no caminho Ouro, Prata, Bronze ou se precisa de ações urgentes de recuperação.</p>
          </article>
          <article class="step">
            <strong>4</strong>
            <h3>Receba recomendações</h3>
            <p>Use as dicas para ajustar práticas rapidamente e criar um campo mais produtivo e resiliente.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section alt" id="simulador">
      <div class="container">
        <div class="section-title">
          <h2>Simulador de Impacto Sustentável</h2>
          <p>Avalie a sustentabilidade da sua fazenda com indicadores práticos e uma classificação visual.</p>
        </div>
        <div class="simulator-grid">
          <form class="simulator-panel" id="simulador-form">
            <h3>Selecione suas práticas</h3>
            <div class="field">
              <label for="energia">Fonte de energia</label>
              <select id="energia" name="energia">
                <option value="0">Combustíveis fósseis / rede comum</option>
                <option value="35">Energia solar fotovoltaica (+35 pts)</option>
                <option value="30">Biomassa / biodigestor (+30 pts)</option>
                <option value="20">Energia híbrida com eficiência (+20 pts)</option>
              </select>
              <small>Opte por fontes limpas e autônomas para reduzir emissões e custos.</small>
            </div>
            <div class="field">
              <label for="defensivos">Manejo de pragas</label>
              <select id="defensivos" name="defensivos">
                <option value="0">Uso convencional e contínuo</option>
                <option value="40">Controle biológico e orgânico (+40 pts)</option>
                <option value="25">Uso consciente e rotação de culturas (+25 pts)</option>
                <option value="15">Monitoramento integrado (+15 pts)</option>
              </select>
              <small>Reduza insumos químicos e preserve fauna útil do campo.</small>
            </div>
            <div class="field">
              <label for="residuos">Destinação de resíduos</label>
              <select id="residuos" name="residuos">
                <option value="0">Descarte padrão</option>
                <option value="40">Compostagem e reciclagem completa (+40 pts)</option>
                <option value="20">Reuso de sobras e embalagens (+20 pts)</option>
              </select>
              <small>Transforme resíduos em insumos valiosos para o seu sistema.</small>
            </div>
            <div class="field">
              <label for="agua">Gestão da água</label>
              <select id="agua" name="agua">
                <option value="0">Irrigação convencional</option>
                <option value="30">Irrigação por gotejamento / sensores (+30 pts)</option>
                <option value="18">Captação de chuva / reservatórios (+18 pts)</option>
                <option value="12">Pastagens e coberturas conservadoras (+12 pts)</option>
              </select>
              <small>Otimize o uso e garanta fontes adicionais nos períodos secos.</small>
            </div>
            <div class="field">
              <label for="cobertura">Cobertura do solo</label>
              <select id="cobertura" name="cobertura">
                <option value="0">Solo exposto entre culturas</option>
                <option value="30">Adubos verdes e cobertura permanente (+30 pts)</option>
                <option value="20">Mulching e palhada conservada (+20 pts)</option>
              </select>
              <small>Proteja o solo, evite erosão e mantenha a umidade.</small>
            </div>
            <div class="field field-range">
              <label for="biodiversidade">Índice de biodiversidade</label>
              <input id="biodiversidade" name="biodiversidade" type="range" min="0" max="40" step="5" value="0" aria-valuemin="0" aria-valuemax="40" aria-valuenow="0">
              <output id="biodiversidade-value">0 pts</output>
              <small>Use árvores, faixas de vegetação e integração lavoura-pecuária para ganhar pontos.</small>
            </div>
            <div class="field field-range">
              <label for="tecnologia">Adoção tecnológica</label>
              <input id="tecnologia" name="tecnologia" type="range" min="0" max="30" step="5" value="0" aria-valuemin="0" aria-valuemax="30" aria-valuenow="0">
              <output id="tecnologia-value">0 pts</output>
              <small>Sistemas de monitoramento, sensores e automação aumentam eficiência e sustentabilidade.</small>
            </div>
            <div class="result-actions">
              <button class="btn" type="submit">Calcular impacto</button>
              <button class="secondary-btn" type="button" id="resetar">Reiniciar</button>
            </div>
          </form>

          <aside class="result-panel" id="resultado" aria-live="polite" aria-atomic="true" hidden>
            <h3>Resultado da Análise</h3>
            <strong id="resultado-titulo">Aguardando seleção...</strong>
            <div class="progress" aria-hidden="true">
              <span class="progress-bar" id="progress-bar"></span>
            </div>
            <p id="resultado-desc">Escolha diferentes combinações para ver como a pontuação muda e qual certificado sua fazenda pode obter.</p>
            <div class="result-details">
              <div class="result-grid">
                <div class="metric-card">
                  <strong>Pontuação total</strong>
                  <span id="resultado-pontos">0</span>
                </div>
                <div class="metric-card">
                  <strong>Categoria</strong>
                  <span id="resultado-categoria">Sem análise</span>
                </div>
                <div class="metric-card">
                  <strong>Recomendação</strong>
                  <span id="resultado-sugestao">Selecione suas práticas para receber uma orientação.</span>
                </div>
                <div class="metric-card">
                  <strong>Confiança</strong>
                  <span id="resultado-qualidade">Dados baseados em boas práticas do setor.</span>
                </div>
              </div>
            </div>
            <div class="result-badges">
              <div class="badge-card"><strong>Ouro</strong><span>90 a 160 pontos — Máxima sustentabilidade e eficiência.</span></div>
              <div class="badge-card"><strong>Prata</strong><span>65 a 89 pontos — Boas práticas com espaço para evolução.</span></div>
              <div class="badge-card"><strong>Bronze</strong><span>40 a 64 pontos — Iniciativa sustentável, mas exige ajustes.</span></div>
              <div class="badge-card"><strong>Alerta</strong><span>0 a 39 pontos — Priorize ações urgentes de conservação.</span></div>
            </div>
          </aside>
        </div>
      </div>
    </section>

    <section class="section" id="faq">
      <div class="container">
        <div class="section-title">
          <h2>Perguntas frequentes</h2>
          <p>Dúvidas comuns sobre sustentabilidade agrícola e uso do simulador.</p>
        </div>
        <div class="faq-grid">
          <details>
            <summary>Como o simulador calcula a pontuação?</summary>
            <p>Cada opção recebe uma pontuação baseada em impacto ambiental, eficiência de recursos e adoção de boas práticas.</p>
          </details>
          <details>
            <summary>Posso usar o resultado para melhorar minha candidatura?</summary>
            <p>Sim, o resultado mostra quais áreas têm maior potencial de melhoria para ganhar nota extra no concurso.</p>
          </details>
          <details>
            <summary>O que significa o resultado 'Ouro'?</summary>
            <p>Ouro indica que a fazenda já aplica tecnologias limpas, gestão hídrica eficiente e práticas que mantêm o solo saudável.</p>
          </details>
          <details>
            <summary>Onde são armazenadas minhas escolhas?</summary>
            <p>As seleções são guardadas no navegador por meio de localStorage. Assim, ao retornar, seus dados são restaurados automaticamente.</p>
          </details>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div class="footer-brand"><strong>EcoAgro</strong> | Concurso Agrinho 2026</div>
      <p>© 2026 EcoAgro. Projeto inspirado em práticas agrícolas sustentáveis para o futuro do campo.</p>
    </div>
  </footer>

  <script>
    const STORAGE_KEY = 'ecoagro-simulador-v2';
    const form = document.getElementById('simulador-form');
    const resultado = document.getElementById('resultado');
    const titulo = document.getElementById('resultado-titulo');
    const desc = document.getElementById('resultado-desc');
    const progressBar = document.getElementById('progress-bar');
    const pontos = document.getElementById('resultado-pontos');
    const categoria = document.getElementById('resultado-categoria');
    const sugestao = document.getElementById('resultado-sugestao');
    const valorBiodiversidade = document.getElementById('biodiversidade-value');
    const valorTecnologia = document.getElementById('tecnologia-value');
    const resetarBtn = document.getElementById('resetar');

    const thresholds = [
      {
        min: 90,
        title: '🏆 Certificado Ouro: Fazenda Altamente Sustentável!',
        description: 'Pontuação: {p} pontos. Excelente equilíbrio! Sua fazenda combina tecnologia, água e manejo regenerativo de forma muito eficaz.',
        suggestion: 'Continue evoluindo com monitoramento e boas práticas para manter o padrão Ouro.',
        color: '#d8f3dc'
      },
      {
        min: 65,
        title: '🌱 Certificado Prata: Em Transição Verde',
        description: 'Pontuação: {p} pontos. Bom caminho! Há oportunidades de aperfeiçoar energia, solo ou gestão de resíduos.',
        suggestion: 'Agende melhorias em irrigação e cobertura do solo para subir ao Ouro.',
        color: '#fff3cd'
      },
      {
        min: 40,
        title: '🔰 Certificado Bronze: Fundamentos Sustentáveis',
        description: 'Pontuação: {p} pontos. Você já iniciou práticas sustentáveis, mas é importante avançar em cobertura do solo e gestão de água.',
        suggestion: 'Invista em adubação verde e monitoramento hídrico para melhorar rapidamente sua nota.',
        color: '#e8f1ff'
      },
      {
        min: 0,
        title: '⚠️ Alerta: Necessita de Adequação Ambiental',
        description: 'Pontuação: {p} pontos. Baixo equilíbrio. Priorize rotação de culturas, energia limpa e reciclagem para proteger o solo e a água.',
        suggestion: 'Comece pelas mudanças mais simples: compostagem, coleta de chuva e rotação de culturas.',
        color: '#f8d7da'
      }
    ];

    const fields = ['energia', 'defensivos', 'residuos', 'agua', 'cobertura', 'biodiversidade', 'tecnologia'];

    const updateRangeLabel = (range, output) => {
      output.textContent = `${range.value} pts`;
      range.setAttribute('aria-valuenow', range.value);
    };

    const getValues = () => {
      return fields.reduce((acc, id) => {
        const element = document.getElementById(id);
        acc[id] = Number(element.value);
        return acc;
      }, {});
    };

    const getTotal = () => Object.values(getValues()).reduce((sum, value) => sum + value, 0);

    const getCategory = (score) => thresholds.find((threshold) => score >= threshold.min);

    const buildSuggestions = () => {
      const lowFields = fields.filter((id) => Number(document.getElementById(id).value) === 0);
      if (!lowFields.length) return 'Seu perfil está equilibrado. Continue mantendo as melhores práticas.';
      const labels = {
        energia: 'energia limpa',
        defensivos: 'manejo de pragas',
        residuos: 'destinação de resíduos',
        agua: 'gestão da água',
        cobertura: 'cobertura do solo',
        biodiversidade: 'biodiversidade',
        tecnologia: 'adoção tecnológica'
      };
      return `Considere melhorar: ${lowFields.map((id) => labels[id]).join(', ')}.`;
    };

    const updateResult = () => {
      const total = getTotal();
      const category = getCategory(total);
      resultado.hidden = false;
      resultado.style.backgroundColor = category.color;
      titulo.textContent = category.title;
      desc.textContent = category.description.replace('{p}', total);
      pontos.textContent = total;
      categoria.textContent = category.title.replace(/^[^:]+:\s*/, '');
      sugestao.textContent = `${category.suggestion} ${buildSuggestions()}`;
      progressBar.style.width = `${Math.min(100, Math.round((total / 160) * 100))}%`;
      localStorage.setItem(STORAGE_KEY, JSON.stringify(getValues()));
    };

    const restoreSelection = () => {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (!saved) return;
      try {
        const values = JSON.parse(saved);
        fields.forEach((id) => {
          if (values[id] !== undefined) document.getElementById(id).value = values[id];
        });
        updateRangeLabel(document.getElementById('biodiversidade'), valorBiodiversidade);
        updateRangeLabel(document.getElementById('tecnologia'), valorTecnologia);
        updateResult();
      } catch (error) {
        console.warn('Falha ao restaurar preferências:', error);
      }
    };

    const resetForm = () => {
      form.reset();
      updateRangeLabel(document.getElementById('biodiversidade'), valorBiodiversidade);
      updateRangeLabel(document.getElementById('tecnologia'), valorTecnologia);
      resultado.hidden = true;
      localStorage.removeItem(STORAGE_KEY);
    };

    form.addEventListener('submit', (event) => {
      event.preventDefault();
      updateResult();
    });

    resetarBtn.addEventListener('click', resetForm);

    document.getElementById('biodiversidade').addEventListener('input', (event) => {
      updateRangeLabel(event.target, valorBiodiversidade);
    });

    document.getElementById('tecnologia').addEventListener('input', (event) => {
      updateRangeLabel(event.target, valorTecnologia);
    });

    fields.forEach((id) => {
      const element = document.getElementById(id);
      if (element && element.tagName === 'SELECT') element.addEventListener('change', updateResult);
    });

    window.addEventListener('DOMContentLoaded', restoreSelection);
  </script>
</body>
</html>

