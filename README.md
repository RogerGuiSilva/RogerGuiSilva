<!-- HEADER -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D4E,100:0891B2&height=180&section=header&text=Roger%20Guilherme%20da%20Silva&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=Software%20Developer&descSize=18&descAlignY=62"/>

**Estudante de ADS · Técnico em Desenvolvimento de Sistemas**

Desenvolvo APIs, aplicações web e soluções de inteligência artificial aplicadas ao contexto industrial.

<a href="https://www.linkedin.com/in/rogerguisilva/">
  <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=22D3EE"/>
</a>
<a href="https://github.com/RogerGuiSilva?tab=repositories">
  <img src="https://img.shields.io/badge/Reposit%C3%B3rios-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE"/>
</a>

</div>

---

<!-- FEATURED PROJECTS -->

## `01` — Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Classificador de Chamados

<img src="https://img.shields.io/badge/API-Funcional-238636?style=flat-square"/>
<a href="https://github.com/RogerGuiSilva/classificador-chamados/actions/workflows/tests.yml"><img src="https://github.com/RogerGuiSilva/classificador-chamados/actions/workflows/tests.yml/badge.svg?branch=main" alt="CI Classificador de Chamados"/></a>

Motor híbrido de classificação de chamados com ML local, regras, revisão humana e integração opcional com Gemini.

`FastAPI` `Streamlit` `scikit-learn` `SQLite` `Docker`

**Diferenciais técnicos**

- 207 testes aprovados localmente e CI aprovada.
- Roteamento por confiança, fallback e revisão humana.
- Docker, pytest e GitHub Actions.

<sub>Dataset sintético e limitações experimentais documentadas. Commit `818bc18`.</sub>

<br><br>

<a href="https://github.com/RogerGuiSilva/classificador-chamados">
  <img src="https://img.shields.io/badge/Ver_projeto-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE"/>
</a>

<sub>
<a href="https://github.com/RogerGuiSilva/classificador-chamados/blob/main/reports/benchmark.json">Benchmark</a> ·
<a href="https://github.com/RogerGuiSilva/classificador-chamados/tree/main/tests">Testes</a> ·
<a href="https://github.com/RogerGuiSilva/classificador-chamados/actions/runs/52548000710">CI</a>
</sub>

</td>
<td width="50%" valign="top">

### 🎯 ProMatch

<img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-238636?style=flat-square"/>
<a href="https://github.com/RogerGuiSilva/ProMatch/actions/workflows/ci.yml"><img src="https://github.com/RogerGuiSilva/ProMatch/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI ProMatch"/></a>

Plataforma de recrutamento com matching local de competências, autenticação JWT, privacidade e integridade transacional.

`FastAPI` `Streamlit` `SQLAlchemy` `RapidFuzz` `SQLite`

**Diferenciais técnicos**

- 124 testes aprovados localmente e CI aprovada.
- 14 cenários fictícios de avaliação controlada.
- Claude opcional, testado com mocks.

<sub>Matching local implementado. Commit `57df300`.</sub>

<br><br>

<a href="https://github.com/RogerGuiSilva/ProMatch">
  <img src="https://img.shields.io/badge/Ver_projeto-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE"/>
</a>

<sub>
<a href="https://github.com/RogerGuiSilva/ProMatch/blob/main/backend/app/ai_matching.py">Algoritmo</a> ·
<a href="https://github.com/RogerGuiSilva/ProMatch/tree/main/backend/tests">Testes</a> ·
<a href="https://github.com/RogerGuiSilva/ProMatch/actions/runs/52869929903">CI</a>
</sub>

</td>
</tr>

<tr>
<td width="50%" valign="top">

### ⚙️ MainTech

<img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-238636?style=flat-square"/>
<a href="https://github.com/RogerGuiSilva/MainTech/actions/workflows/ci.yml"><img src="https://github.com/RogerGuiSilva/MainTech/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI MainTech"/></a>

Sistema web de gestão de manutenção industrial com máquina de estados consistente entre `PUT` e `PATCH`.

`Flask` `React` `Vite` `SQLite` `Recharts`

**Diferenciais técnicos**

- 42 testes de backend aprovados localmente (pytest).
- ESLint, build React e CI aprovados.
- API destinada ao uso local, sem autenticação.

<sub>Sem testes funcionais de frontend. Commit `d343689`.</sub>

<br><br>

<a href="https://github.com/RogerGuiSilva/MainTech">
  <img src="https://img.shields.io/badge/Ver_projeto-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE"/>
</a>

<sub>
<a href="https://github.com/RogerGuiSilva/MainTech/blob/main/README.md">Documentação</a> ·
<a href="https://github.com/RogerGuiSilva/MainTech/tree/main/Back/tests">Testes</a> ·
<a href="https://github.com/RogerGuiSilva/MainTech/actions/runs/52552788795">CI</a>
</sub>

</td>
<td width="50%" valign="top">

### 🔬 Triagem de Chamados NLP

<img src="https://img.shields.io/badge/Status-Experimental-1f6feb?style=flat-square"/>
<a href="https://github.com/RogerGuiSilva/triagem-chamados-nlp/actions/workflows/ci.yml"><img src="https://github.com/RogerGuiSilva/triagem-chamados-nlp/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI Triagem de Chamados NLP"/></a>

Clustering, classificação zero-shot por múltiplos protótipos e classificação supervisionada para triagem de chamados.

`Sentence Transformers` `E5` `MiniLM` `scikit-learn` `Streamlit`

**Diferenciais técnicos**

- 12 testes determinísticos aprovados localmente.
- CI aprovada com GitHub Actions.
- Limitações e ausência do dataset v4 documentadas.

<sub>Sem dataset v4 e scripts originais para reprodução histórica. Commit `977c72f`.</sub>

<br><br>

<a href="https://github.com/RogerGuiSilva/triagem-chamados-nlp">
  <img src="https://img.shields.io/badge/Ver_projeto-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE"/>
</a>

<sub>
<a href="https://github.com/RogerGuiSilva/triagem-chamados-nlp/blob/main/README.md">Experimentos</a> ·
<a href="https://github.com/RogerGuiSilva/triagem-chamados-nlp/tree/main/tests">Testes</a> ·
<a href="https://github.com/RogerGuiSilva/triagem-chamados-nlp/actions/runs/52875631211">CI</a>
</sub>

</td>
</tr>
</table>

<details>
<summary><b>📂 Outros projetos</b></summary>

<br>

| Projeto | Descrição | Tecnologias |
|---|---|---|
| [Catálogo de Veículos](https://github.com/RogerGuiSilva/catalogo-veiculos) | CRUD de veículos com arquitetura MVC | PHP, CodeIgniter, MySQL |
| [BRLanches](https://github.com/RogerGuiSilva/brLanches) | Catálogo de lanches com carrinho | JavaScript, Supabase |
| [Passat Shrine](https://github.com/RogerGuiSilva/passat-shrine) | Catálogo histórico interativo | React, Vite |

</details>

---

<!-- TECH STACK -->

## `02` — Tech Stack

<div align="center">

<table>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=python,fastapi,flask&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=js,react,html,css&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Banco de Dados</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=sqlite,supabase,mysql&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>DevOps & Ferramentas</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=git,github,docker,githubactions&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>IA & Dados</b></td>
    <td align="center">
      <img src="https://img.shields.io/badge/scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=F7931E"/>
      <img src="https://img.shields.io/badge/Pandas-0D1117?style=flat-square&logo=pandas&logoColor=FFFFFF"/>
      <img src="https://img.shields.io/badge/Streamlit-0D1117?style=flat-square&logo=streamlit&logoColor=FF4B4B"/>
      <img src="https://img.shields.io/badge/Sentence_Transformers-0D1117?style=flat-square&logo=huggingface&logoColor=FFD21E"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Testes & ORM</b></td>
    <td align="center">
      <img src="https://img.shields.io/badge/pytest-0D1117?style=flat-square&logo=pytest&logoColor=22D3EE"/>
      <img src="https://img.shields.io/badge/SQLAlchemy-0D1117?style=flat-square&logo=sqlalchemy&logoColor=FFFFFF"/>
      <img src="https://img.shields.io/badge/Pydantic-0D1117?style=flat-square&logo=pydantic&logoColor=E92063"/>
    </td>
  </tr>
</table>

</div>

---

<!-- GITHUB ANALYTICS -->

## `03` — GitHub Analytics

<div align="center">

<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=RogerGuiSilva&theme=github_dark" alt="GitHub Stats"/>
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=RogerGuiSilva&theme=github_dark" alt="Top Languages"/>

<br>

<img width="65%" src="https://streak-stats.demolab.com?user=RogerGuiSilva&hide_border=true&background=0D1117&stroke=1E293B&ring=22D3EE&fire=22D3EE&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=22D3EE&sideLabels=94A3B8&dates=64748B" alt="GitHub Streak"/>

</div>

<!-- FOOTER -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D4E,100:0891B2&height=100&section=footer"/>
