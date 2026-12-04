<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo - Lucas Gabriel Martendal</title>
  <style>
    :root {
      --navy: #17324d;
      --blue: #2f6288;
      --light: #eef3f7;
      --text: #263442;
      --muted: #5c6b78;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px;
      background: #e9eef2;
      color: var(--text);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.5;
    }
    .resume {
      max-width: 850px;
      margin: 0 auto;
      background: #fff;
      box-shadow: 0 8px 28px rgba(20, 42, 60, .12);
    }
    header {
      padding: 34px 42px 28px;
      color: white;
      background: var(--navy);
    }
    h1 {
      margin: 0 0 8px;
      font-size: 29px;
      letter-spacing: .5px;
    }
    .subtitle { margin: 0; color: #dbe7f0; }
    .contact {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px 24px;
      margin-top: 20px;
      font-size: 13px;
      color: #f1f5f8;
      overflow-wrap: anywhere;
    }
    main { padding: 28px 42px 40px; }
    section { margin: 0 0 23px; }
    h2 {
      margin: 0 0 10px;
      padding-bottom: 6px;
      color: var(--navy);
      font-size: 16px;
      text-transform: uppercase;
      letter-spacing: 1px;
      border-bottom: 2px solid #d8e2ea;
    }
    p { margin: 5px 0; }
    .entry { margin: 0 0 12px; }
    .entry strong { color: #203d57; }
    .period { color: var(--muted); font-size: 13px; }
    ul { margin: 6px 0 0; padding-left: 20px; }
    li { margin: 3px 0; }
    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px 32px;
    }
    .note { color: var(--muted); font-size: 12px; }
    @media (max-width: 620px) {
      header { padding: 28px 24px; }
      main { padding: 24px; }
      .contact, .two-col { grid-template-columns: 1fr; }
    }
    @media print {
      body { padding: 0; background: white; }
      .resume { max-width: none; box-shadow: none; }
      header { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
    }
  </style>
</head>
<body>
  <article class="resume">
    <header>
      <h1>LUCAS GABRIEL MARTENDAL</h1>
      <p class="subtitle">15 anos | Solteiro</p>
      <div class="contact">
        <div><strong>Endereço:</strong> Rua Olavo Bilac, Bairro Industrial, Casa 156</div>
        <div><strong>Telefone:</strong> +55 (47) 99227-6415</div>
        <div><strong>E-mail:</strong> lucas_g_martendal@estudante.sesisenai.org.br</div>
        <div><strong>Nascimento:</strong> 22/01/2026</div>
        <div><strong>CPF:</strong> 139.595.219-10</div>
      </div>
    </header>

    <main>
      <section>
        <h2>Resumo profissional</h2>
        <p>Sou estudante do primeiro ano do Ensino Médio, tenho 15 anos e grande interesse em aprender. Atualmente, participo de um curso do SENAI pela Metisa. Tenho interesse em aprender idiomas e conteúdos relacionados à área elétrica.</p>
      </section>

      <section>
        <h2>Formação acadêmica</h2>
        <div class="entry">
          <strong>Ensino Médio — Em andamento</strong><br>
          E.E.B Júlio Scheidemantel
          <div class="period">Primeiro ano — 12/02/2026 a 18/12/2026</div>
        </div>
        <div class="entry">
          <strong>Curso Técnico — Em andamento</strong><br>
          SENAI
        </div>
      </section>

      <section>
        <h2>Experiência profissional</h2>
        <div class="entry">
          <strong>Jovem Aprendiz — Metisa</strong>
          <div class="period">Período não informado</div>
        </div>
      </section>

      <section>
        <h2>Cursos e capacitações</h2>
        <div class="entry">
          <strong>Curso de Informática Básica</strong>
          <div class="period">05/08/2025 a 16/12/2025</div>
          <p>Capacitação para utilizar ferramentas de informática com foco em produtividade.</p>
        </div>
        <div class="entry">
          <strong>Curso de Princípios da Automação</strong>
          <div class="period">18/06 a 10/12 — ano não informado</div>
        </div>
      </section>

      <section>
        <h2>Projetos e participação em atividades</h2>
        <p>Princípios da Automação e Informática Básica no SENAI.</p>
        <p>Experiência em liderança estudantil como Líder e Vice-líder de sala, desenvolvendo comunicação, organização, responsabilidade e mediação entre alunos e direção.</p>
      </section>

      <section class="two-col">
        <div>
          <h2>Habilidades</h2>
          <ul>
            <li>Trabalho em equipe</li>
            <li>Comunicação</li>
            <li>Organização</li>
            <li>Criatividade</li>
            <li>Responsabilidade</li>
            <li>Facilidade para aprender</li>
          </ul>
        </div>
        <div>
          <h2>Idiomas</h2>
          <ul>
            <li>Português — Fluente</li>
            <li>Alemão — Básico</li>
            <li>Inglês — Básico</li>
          </ul>
        </div>
      </section>
    </main>
  </article>
</body>
</html>
