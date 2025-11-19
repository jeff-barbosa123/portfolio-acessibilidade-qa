# <span style="font-size:1.25em;font-weight:bold">Portfólio Pessoal de QA em Acessibilidade</span>

![Banner do projeto](assets/banner-acessibilidade-qa.png)

Este repositório compõe o meu portfólio pessoal como Analista de QA com foco em acessibilidade digital.
Reúno estudos, apresentações, evidências em vídeo e uma suíte de testes E2E com Cypress que cobre um fluxo completo de Internet Banking, garantindo aderência às WCAG 2.1, responsividade, usabilidade por teclado e imagens de referência para regressão visual.

---

## <span style="font-size:1.15em;font-weight:bold">Sumário</span>

1. [Visão geral](#visão-geral)
2. [Quem sou eu](#quem-sou-eu)
3. [Projetos dentro do portfólio](#projetos-dentro-do-portfólio)
4. [Estrutura do repositório](#estrutura-do-repositório)
5. [Tecnologias e plugins](#tecnologias-e-plugins)
6. [Pré-requisitos](#pré-requisitos)
7. [Setup e execução](#setup-e-execução)
8. [Fluxos validados nos testes](#fluxos-validados-nos-testes)
9. [Artefatos gerados](#artefatos-gerados)
10. [Boas práticas e próximos passos](#boas-práticas-e-próximos-passos)
11. [Créditos e contato](#créditos-e-contato)

---

## <span style="font-size:1.15em;font-weight:bold">Visão geral</span>

- **Objetivo**: apresentar, em formato de portfólio pessoal, um processo completo de QA voltado para acessibilidade — do estudo teórico à automação e coleta de evidências.
- **Formato**: dois projetos integrados — um estudo manual com recomendações WCAG e uma suíte automatizada com Cypress.
- **Aplicação-alvo**: tela de login de um banco fictício que roda localmente em `http://localhost:4000`.
- **Escopo de testes**: fluxo de login, verificações WCAG 2.1 nível A/AA, responsividade em múltiplas resoluções, navegação por teclado, contraste, tempo de resposta e comparação visual.

---

## <span style="font-size:1.15em;font-weight:bold">Quem sou eu</span>

Olá! Sou QA especializado em acessibilidade digital, apaixonado por construir experiências inclusivas ponta a ponta.

- **Experiência prática** com Cypress, axe-core, Lighthouse e métricas de qualidade sob a ótica WCAG 2.1.
- **Produção de materiais**: apresentações, vídeos e GIFs (como o exibido abaixo) para evangelizar acessibilidade.
- **Atuação multifuncional** conectando requisitos funcionais, usabilidade, performance e inclusão.

![Execução curta dos testes](assets/execucao-curta.gif.gif)
<sub>GIF gravado por mim durante uma demo rápida da suíte.</sub>

---

## <span style="font-size:1.15em;font-weight:bold">Projetos dentro do portfólio</span>

Este portfólio reúne dois trabalhos complementares:

1. <span style="font-size:1.05em;font-weight:bold">Estudo e documentação manual de acessibilidade</span>  
   - Relatório em PDF (`documentacao/estudo-acessibilidade-manual.pdf`) cobrindo checklist WCAG 2.1, heurísticas Nielsen e recomendações de ajustes.  
   - Inclui priorização de problemas, evidências visuais e plano de ação para squads.

2. <span style="font-size:1.05em;font-weight:bold">Automação de acessibilidade com Cypress</span>  
   - Projeto `banco-web-tests/` focado no fluxo de login do Internet Banking.  
   - Engloba testes E2E, scripts de auditoria (axe-core, Lighthouse), screenshots de responsividade e vídeos das execuções.

Os dois materiais foram pensados para mostrar uma abordagem completa: primeiro o diagnóstico manual detalhado e, em seguida, a cobertura automática contínua.

- **Resumo do estudo manual ([PDF](documentacao/estudo-acessibilidade-manual.pdf))**  
  Checklist WCAG 2.1 nível A/AA aplicado página a página, com evidências (print + descrição), classificação por severidade e recomendações rápidas para design, backend e conteúdo.

- **Resumo da apresentação ([PDF](documentacao/apresentacao-acessibilidade-cypress.pdf.pdf))**  
  Slides usados em workshops internos para mostrar o fluxo automatizado: arquitetura do projeto Cypress, métricas coletadas (axe-core, Lighthouse), screenshots e vídeos de execução, além de um roadmap de evolução.

---

## <span style="font-size:1.15em;font-weight:bold">Estrutura do repositório</span>

```text
.
├── assets/                # Imagens e GIFs usados em apresentações e no README
├── banco-web-tests/       # Projeto Cypress com os testes automatizados
├── documentacao/          # PDFs com estudo teórico e apresentação
└── videos/                # Gravação completa da apresentação do portfólio
```

| Pasta / Arquivo    | Conteúdo                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `assets/`          | `banner-acessibilidade-qa.png` e `execucao-curta.gif.gif` para uso em divulgações.        |
| `documentacao/`    | `estudo-acessibilidade-manual.pdf` e `apresentacao-acessibilidade-cypress.pdf.pdf`.       |
| `videos/`          | `video-de-gravacao-apresentacao.mp4` com uma demo guiada do projeto.                      |
| `banco-web-tests/` | Suíte Cypress contendo código-fonte, relatórios, screenshots e vídeos das execuções.      |

---

## <span style="font-size:1.15em;font-weight:bold">Tecnologias e plugins</span>

- **Node.js 18+** — ambiente de execução.
- **Cypress 14** — automação E2E moderna.
- **axe-core** + **cypress-axe** — auditoria WCAG 2.1 (impactos *minor* a *critical*).
- **cypress-real-events** — simulação fiel de navegação por teclado (Tab, Enter etc.).
- **cypress-image-snapshot** — baseline para regressão visual.
- **lighthouse** + **cypress-audit** — medições de performance e boas práticas via `cy.task('auditPerformance')`.
- **open** — abre relatórios HTML gerados durante a execução.

---

## <span style="font-size:1.15em;font-weight:bold">Pré-requisitos</span>

1. **Node.js** versão 18 ou superior e **npm** configurados.
2. **Aplicação alvo** disponível em `http://localhost:4000` (ajuste `baseUrl` no `cypress.config.js` se necessário).
3. **Sistema operacional** capaz de executar Cypress (Windows, macOS ou Linux com Chrome/Edge/Firefox instalados).

---

## <span style="font-size:1.15em;font-weight:bold">Setup e execução</span>

```bash
# 1. Clonar este repositório
git clone https://github.com/<sua-organizacao>/portfolio-acessibilidade-qa.git
cd portfolio-acessibilidade-qa

# 2. Instalar dependências do projeto de testes
cd banco-web-tests
npm install

# 3. Garantir que o front-end está rodando em http://localhost:4000

# 4. Abrir a GUI do Cypress para exploração manual
npx cypress open

# 5. Rodar toda a suíte em modo headless (CI)
npx cypress run
```

### <span style="font-size:1.1em;font-weight:bold">Validação local</span>

1. `cd banco-web-tests && npm install`  
2. ``npx cypress run`` (ou `npx cypress open` para GUI)  

> Observação: execute os comandos acima no seu ambiente para instalar dependências e validar a suíte completa. Mantive o repositório enxuto (sem `node_modules`), então a instalação precisa ser feita localmente.

### <span style="font-size:1.1em;font-weight:bold">Executando cenários específicos</span>

- Apenas o fluxo principal de login:  
  `npx cypress run --spec "cypress/e2e/login_master.cy.js"`

- Rodar em modo interativo e manter screenshots e vídeos:  
  `npx cypress run --browser chrome --headed`

- Incluir uma auditoria de performance com Lighthouse de maneira programática:  
  ```js
  cy.task('auditPerformance', 'http://localhost:4000').then((score) => {
    cy.log(`Score de performance: ${score}`);
  });
  ```

Para trocar o ambiente alvo, ajuste `baseUrl` em `banco-web-tests/cypress.config.js` ou utilize `npx cypress run --config baseUrl=https://url-desejada`.

---

## <span style="font-size:1.15em;font-weight:bold">Fluxos validados nos testes</span>

- **Acessibilidade WCAG 2.1 (A/AA)**  
  Utiliza `cy.injectAxe()` e `cy.checkA11y()` para mapear violações entre os impactos *minor* e *critical*, salvando relatórios JSON/HTML em `cypress/reports`.

- **Login funcional**  
  Autenticação com usuário `julio.lima` e senha `123456`, validando que o componente `Realizar Transferência` aparece após o sucesso.

- **Responsividade**  
  Loop automático por resoluções (`macbook-16`, `ipad-mini`, `iphone-x`, 1920x1080, 1366x768, 360x760 etc.) com captura de screenshots `cypress/screenshots/login-*.png`.

- **Regressão visual**  
  `cy.matchImageSnapshot('login-visual')` garante que o layout continua fiel ao baseline de referência.

- **Navegação acessível**  
  Fluxo completo apenas com teclado (Tab/Enter) via `cypress-real-events`, confirmando foco correto e envio do formulário.

- **Contraste e legibilidade**  
  Checagens dedicadas aos impactos *serious/critical* para garantir contraste mínimo em textos e botões.

- **Desempenho e tempo de resposta**  
  Medição do tempo total do login local (< 2 segundos) e task opcional de Lighthouse para obter o score de performance.

---

## <span style="font-size:1.15em;font-weight:bold">Artefatos gerados</span>

| Pasta                  | Descrição                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| `cypress/reports/`     | Arquivos `violations-*.json` e `a11y-report-*.html` com detalhes das violações detectadas.    |
| `cypress/screenshots/` | Capturas por dispositivo usadas como baseline visual ou evidência da responsividade.         |
| `cypress/videos/`      | Gravações `*.mp4` de cada spec; úteis para auditorias ou revisão assíncrona.                 |
| `assets/`              | Materiais visuais prontos para apresentações e README (banner e GIF).                         |
| `videos/`              | Vídeo completo (`video-de-gravacao-apresentacao.mp4`) apresentando o portfólio.              |

Para abrir rapidamente um relatório HTML salvo, use `npx open-cli cypress/reports/a11y-report-XXXXXXXXXXXX.html` ou abra o arquivo diretamente no navegador.

---

## <span style="font-size:1.15em;font-weight:bold">Boas práticas e próximos passos</span>

- [ ] Adicionar pipeline CI (GitHub Actions, Azure DevOps etc.) para executar `npx cypress run` e publicar os relatórios automaticamente.
- [ ] Conectar o task `saveViolations` a um painel (Power BI / Looker) para acompanhar evolução dos problemas WCAG ao longo do tempo.
- [ ] Expandir os testes para outros fluxos críticos (cadastro, transferências, componentes dinâmicos).
- [ ] Incluir testes de leitores de tela simulados (NVDA/VoiceOver) e validações de ARIA Live Regions.
- [ ] Versionar baseline de `cypress-image-snapshot` e adicionar opção para atualização controlada (`UPDATE_SNAPSHOTS=true`).

---

## <span style="font-size:1.15em;font-weight:bold">Créditos e contato</span>

Projeto autoral mantido por mim como parte do meu portfólio de QA focado em acessibilidade digital.
Contribuições, sugestões e bugs são bem-vindos via *Issues* ou *Pull Requests*.
