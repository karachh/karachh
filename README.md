### Cauã Karach

Analista de Desenvolvimento de Sistemas na **Tributech Gestão Pública** e estudante de Engenharia de Software na **UEM** (7º semestre), construindo minha trajetória em direção à **Engenharia de Dados e IA**.

Portfólio: [cauakarach.vercel.app](https://cauakarach.vercel.app)

- Construo integrações de dados entre sistemas tributários municipais e um SIG: extração por API, tratamento, validação e carga em PostgreSQL/PostGIS.
- Desenvolvo em Java (Spring Boot) e Angular, escrevo SQL avançado com dados georreferenciados e automatizo rotinas com Python.
- Uso IA como parte do processo de engenharia: montei um [ecossistema de agentes no Claude Code](https://github.com/karachh/claude-code-ecosystem), com skills, servidor MCP e hooks de segurança, que uso no trabalho todos os dias.
- Tenho noções de cibersegurança, com dois cursos da Google sobre o tema e conhecimento de ISO 27001.
- Contato: [LinkedIn](https://www.linkedin.com/in/cauakarach/) · karachbr@gmail.com

---

#### 🛠️ Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![ETL](https://img.shields.io/badge/-ETL-2F6B4C?style=flat-square)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/-PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/-Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![Claude Code](https://img.shields.io/badge/-Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/-MCP-1F2937?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Cibersegurança](https://img.shields.io/badge/-Ciberseguran%C3%A7a-1C4232?style=flat-square)
![ISO 27001](https://img.shields.io/badge/-ISO_27001-555555?style=flat-square)
![Scrum](https://img.shields.io/badge/-Scrum-009FDA?style=flat-square&logo=scrumalliance&logoColor=white)

**Já usei em projetos**

![Django](https://img.shields.io/badge/-Django-092E20?style=flat-square&logo=django&logoColor=white)
![React](https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/-HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/-CSS-663399?style=flat-square&logo=css&logoColor=white)

---

#### 💼 Trajetória

**Analista de Desenvolvimento de Sistemas** · Tributech Gestão Pública · ago/2026 – atual
- Integração da base imobiliária de municípios a partir da API do sistema tributário: extração paginada, tratamento, deduplicação de pessoas por CPF/CNPJ e carga em PostgreSQL/PostGIS, com autoconferência automatizada antes da entrega.
- Devolução dos dados de recadastramento para os sistemas tributários, em Python.
- Gerador de Relatórios (Java/Spring Boot, Angular): usuários de banco com menor privilégio em cerca de 60 bases municipais, aplicados por um script idempotente e testado em container.
- Evolução do cadastro de edificações no SIG e mapeamento da destinação de lotes para o padrão nacional (SINTER).

**Estagiário de Suporte** · Tributech Gestão Pública · abr/2026 – ago/2026
- Scripts SQL de criação e atualização de dados em PostgreSQL, manutenção de camadas no QGIS e GeoServer e migração de dados entre sistemas.
- Automatizei a geração de views, que era feita uma a uma à mão, para rodar em lote numa única execução.

**Estagiário de Atendimento ao Cliente** · Publisoft · jul/2025 – mar/2026

---

#### 📌 Projetos em destaque

**[Ecossistema de IA para desenvolvimento](https://github.com/karachh/claude-code-ecosystem)**
O ambiente de agentes que uso no trabalho, versionado como código. Skills que planejam, implementam e revisam mudanças (a revisão roda um subagente por eixo: padrões, testes, critérios e escopo), um servidor MCP em Python que dá ao agente a estrutura das tabelas do banco, e hooks testados que impedem o agente de ler credenciais, forçar push ou implementar sem a minha aprovação.
`Tecnologias: Claude Code, MCP, Python, Bash, gitleaks, Obsidian`

**[FORMATECH](https://github.com/karachh/formatech)** · [protótipo acadêmico](https://github.com/karachh/formatech-faculdade)
Sistema web que organiza as formações de um ministério jovem da RCC: turmas, escala de formadores, presença, responsabilidades e relatórios em Excel e PDF. Começou como trabalho em equipe da disciplina de Construção de Software na UEM e seguiu evoluindo: arquitetura em camadas, restrições no PostgreSQL, deploy na Vercel e 842 testes automatizados.
`Tecnologias: Python, Django, PostgreSQL, Docker, Vercel`

**[Pipeline do Dólar (PTAX)](https://github.com/karachh/pipeline-dolar)**
Pipeline ETL que extrai a cotação diária do dólar da API do Banco Central, carrega em SQLite e agrega um resumo mensal em SQL, de forma idempotente.
`Tecnologias: Python, SQLite, SQL`

**[Estudos](https://github.com/karachh/estudos-app)**
PWA offline que reúne meus estudos em módulos, com progresso por etapa e o roadmap de Engenharia de Dados e IA que estou seguindo. Construído em par com o Claude Code.
`Tecnologias: React, TypeScript, Tailwind, IndexedDB`

**[CineTrack](https://github.com/brunovfelix/cinetrack_progweb_UEM)**
*Em desenvolvimento.* Catálogo de filmes com busca, filtro por status, nota e comentário. Projeto em dupla com [@brunovfelix](https://github.com/brunovfelix) na disciplina de Programação Web da UEM: começou em HTML, CSS e JavaScript puro e foi migrado para React.
`Tecnologias: HTML, CSS, JavaScript, React, Vite`

---

#### 🎓 Formação e certificações

- **Engenharia de Software** · UEM · cursando o 7º semestre
- **Foundations of Cybersecurity** · Google / Coursera · out/2025 · [verificar](https://coursera.org/verify/IKFIVAHLE3IG)
- **Play It Safe: Manage Security Risks** · Google / Coursera · out/2025 · [verificar](https://coursera.org/verify/2FL65I1OONKY)

#### 🌎 Idiomas

Português (nativo) · Inglês (intermediário/avançado)

---

![GitHub stats](https://github-readme-stats.vercel.app/api?username=karachh&show_icons=true&theme=default)
