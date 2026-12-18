<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:a3e635&height=200&section=header&text=Prataap%20M.S&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Senior%20%2F%20Lead%20Software%20Engineer&descAlignY=58&descSize=20&animation=fadeIn" width="100%" alt="Prataap M.S, Senior / Lead Software Engineer" />

<a href="https://www.linkedin.com/in/prataapms"><img src="https://img.shields.io/badge/LinkedIn-prataapms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="https://x.com/prataapms"><img src="https://img.shields.io/badge/X-@prataapms-000000?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)" /></a> <a href="https://prataap.github.io"><img src="https://img.shields.io/badge/Blog-prataap.github.io-a3e635?style=for-the-badge&logo=githubpages&logoColor=black" alt="Blog" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/%F0%9F%93%8D-Bangalore%2C%20India-1e293b?style=flat-square" alt="Bangalore, India" />
<img src="https://img.shields.io/badge/%F0%9F%8E%93-MTech%20CS%20(Big%20Data)-1e293b?style=flat-square" alt="MTech Computer Science, Big Data" />
<img src="https://komarev.com/ghpvc/?username=PrataapMS&style=flat-square&color=a3e635&label=profile+views" alt="Profile views" />

</div>

---

## Hi, I'm Prataap 👋

I'm a software engineer based in Bangalore. I've been writing code since 2016, mostly on backend services and data systems, and lately on full stack apps and AI.

I like simple, well-tested code that's easy for the next person to pick up. Outside work, I build small side projects to learn new things.

---

## Things I've built

Click a picture to open the project. The live ones run right in your browser, with no sign-up needed.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://prataapms.github.io/dip-lab/"><img src="https://raw.githubusercontent.com/PrataapMS/dip-lab/main/docs/assets/banner.png" width="100%" alt="Dip Lab stock market simulator" /></a>

### [Dip Lab](https://prataapms.github.io/dip-lab/)
A stock market game. Trade through the 2008 crash or the COVID dip with virtual cash, then replay the exact same market and see if you can do better.

<a href="https://prataapms.github.io/dip-lab/"><img src="https://img.shields.io/badge/%E2%96%B6%20Play%20now-a3e635?style=for-the-badge" alt="▶ Play now" /></a> <a href="https://prataapms.github.io/dip-lab/welcome/"><img src="https://img.shields.io/badge/Quick%20tour-a08bff?style=for-the-badge" alt="Quick tour" /></a> <a href="https://github.com/PrataapMS/dip-lab"><img src="https://img.shields.io/badge/Code-1e293b?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it's built</b></summary>
<br/>

- Seeded market engine: the same seed gives the same prices, headlines and earnings, so every run can be replayed exactly
- Simulation runs in a Web Worker; saves live in IndexedDB; works fully offline as an installable PWA
- Margin, short selling and a debrief that compares you with simply buying the index
- TypeScript, Preact, Vite; 220+ Vitest tests run in CI on every push

</details>

</td>
<td width="50%" valign="top">

<a href="https://ai-bookmarker.vercel.app"><img src="https://raw.githubusercontent.com/PrataapMS/ai-bookmarker/main/docs/assets/landing.png" width="100%" alt="BookmarkAI landing page" /></a>

### [BookmarkAI](https://ai-bookmarker.vercel.app)
Save a link and get a short summary, the key points and things to act on, which you can turn into todos.

<a href="https://ai-bookmarker.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20app-a3e635?style=for-the-badge" alt="▶ Open app" /></a> <a href="https://github.com/PrataapMS/ai-bookmarker"><img src="https://img.shields.io/badge/Code-1e293b?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it's built</b></summary>
<br/>

- Fetches and cleans each article, then uses Claude (via OpenRouter) to summarise and tag it
- AI work runs in the background, so saving a link stays instant
- Next.js, Prisma and PostgreSQL, deployed on Vercel with CI and tagged releases
- Sign-ups on the hosted app are invite-only to keep AI costs down; self-hosting is open

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/PrataapMS/reckon"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PrataapMS/reckon/main/docs/assets/hero-light.png" /><img src="https://raw.githubusercontent.com/PrataapMS/reckon/main/docs/assets/hero-dark.png" width="100%" alt="Reckon forecasting app" /></picture></a>

### [Reckon](https://github.com/PrataapMS/reckon)
Makes small daily predictions (will it rain, will air quality get bad) and checks every one against public data, so you can see how often it's right.

<a href="https://github.com/PrataapMS/reckon#screenshots"><img src="https://img.shields.io/badge/Screenshots-a08bff?style=for-the-badge" alt="Screenshots" /></a> <a href="https://github.com/PrataapMS/reckon"><img src="https://img.shields.io/badge/Code-1e293b?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it's built</b></summary>
<br/>

- Predictions are locked before the outcome is known: the database only allows appends, enforced by triggers
- Scored with Brier scores and a reliability chart; a forecast type only earns a trust label after 30 days of beating the base rate
- Contract tests in CI catch changes in the public data sources
- Accessible (WCAG 2.2 AA, checked with axe-core in CI); runs for $0 a month on free tiers

</details>

</td>
<td width="50%" valign="top">

<a href="https://github.com/PrataapMS/bhook"><img src="https://raw.githubusercontent.com/PrataapMS/bhook/main/docs/assets/hero.png" width="100%" alt="Bhook on a phone" /></a>

### [Bhook](https://github.com/PrataapMS/bhook)
Tell it what you're craving. It finds nearby places, ranks them by what reviewers actually say and tells you what to order.

<a href="https://github.com/PrataapMS/bhook#quick-start"><img src="https://img.shields.io/badge/Try%20demo%20mode-a08bff?style=for-the-badge" alt="Try demo mode" /></a> <a href="https://github.com/PrataapMS/bhook"><img src="https://img.shields.io/badge/Code-1e293b?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it's built</b></summary>
<br/>

- Bayesian rating, so 4.9 from 12 reviews doesn't beat 4.4 from 3,000
- An LLM reads recent reviews and returns a verdict, dishes to order and red flags
- API keys stay in serverless functions; your visit history stays on your device
- Demo mode runs on generated data with no API keys, so it starts in minutes

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://prataapms.github.io/MarioAirplaneRunner/"><img src="assets/airplane-runner.png" width="100%" alt="Airplane Runner game" /></a>

### [Airplane Runner](https://prataapms.github.io/MarioAirplaneRunner/)
A small side-scrolling browser game with day and night, seasons, weather and changing scenery.

<a href="https://prataapms.github.io/MarioAirplaneRunner/"><img src="https://img.shields.io/badge/%E2%96%B6%20Play%20now-a3e635?style=for-the-badge" alt="▶ Play now" /></a> <a href="https://github.com/PrataapMS/MarioAirplaneRunner"><img src="https://img.shields.io/badge/Code-1e293b?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it's built</b></summary>
<br/>

- Plain JavaScript and HTML5 Canvas, no game engine or libraries
- Day/night cycle, seasons, weather and biomes generated as you fly

</details>

</td>
<td width="50%" valign="top">

### More on GitHub
Older work, mostly backend and data:

- **Java / Spring:** [B2B registration and login services](https://github.com/PrataapMS/chocopay-registration), [hotel search](https://github.com/PrataapMS/Traventure)
- **Python:** [payment analytics API](https://github.com/PrataapMS/cheese-insight-api), [Django REST on DynamoDB](https://github.com/PrataapMS/Django-Rest-Dynamodb)
- **Data engineering:** [dbt unit testing](https://github.com/PrataapMS/dbt-unit-testing), [Hadoop MapReduce](https://github.com/PrataapMS/MRHadoop)

[See all repositories →](https://github.com/PrataapMS?tab=repositories)

</td>
</tr>
</table>

---

## What I work with

Grouped by how I use them. Click any logo to visit its website.

<table>
<tr>
<td width="150"><b>Services & APIs</b></td>
<td align="center" width="96"><a href="https://dev.java"><img src="https://skillicons.dev/icons?i=java&theme=dark" width="44" alt="Java" /><br/><sub><b>Java</b></sub></a></td>
<td align="center" width="96"><a href="https://spring.io/projects/spring-boot"><img src="https://skillicons.dev/icons?i=spring&theme=dark" width="44" alt="Spring Boot" /><br/><sub><b>Spring Boot</b></sub></a></td>
<td align="center" width="96"><a href="https://www.python.org"><img src="https://skillicons.dev/icons?i=python&theme=dark" width="44" alt="Python" /><br/><sub><b>Python</b></sub></a></td>
<td align="center" width="96"><a href="https://www.djangoproject.com"><img src="https://skillicons.dev/icons?i=django&theme=dark" width="44" alt="Django" /><br/><sub><b>Django</b></sub></a></td>
<td align="center" width="96"><a href="https://fastapi.tiangolo.com"><img src="https://skillicons.dev/icons?i=fastapi&theme=dark" width="44" alt="FastAPI" /><br/><sub><b>FastAPI</b></sub></a></td>
<td align="center" width="96"><a href="https://nodejs.org"><img src="https://skillicons.dev/icons?i=nodejs&theme=dark" width="44" alt="Node.js" /><br/><sub><b>Node.js</b></sub></a></td>
</tr>
<tr>
<td width="150"><b>Web apps</b></td>
<td align="center" width="96"><a href="https://www.typescriptlang.org"><img src="https://skillicons.dev/icons?i=ts&theme=dark" width="44" alt="TypeScript" /><br/><sub><b>TypeScript</b></sub></a></td>
<td align="center" width="96"><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://skillicons.dev/icons?i=js&theme=dark" width="44" alt="JavaScript" /><br/><sub><b>JavaScript</b></sub></a></td>
<td align="center" width="96"><a href="https://react.dev"><img src="https://skillicons.dev/icons?i=react&theme=dark" width="44" alt="React" /><br/><sub><b>React</b></sub></a></td>
<td align="center" width="96"><a href="https://nextjs.org"><img src="https://skillicons.dev/icons?i=nextjs&theme=dark" width="44" alt="Next.js" /><br/><sub><b>Next.js</b></sub></a></td>
</tr>
<tr>
<td width="150"><b>Data</b></td>
<td align="center" width="96"><a href="https://www.postgresql.org"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" width="44" alt="PostgreSQL" /><br/><sub><b>PostgreSQL</b></sub></a></td>
<td align="center" width="96"><a href="https://www.mysql.com"><img src="https://skillicons.dev/icons?i=mysql&theme=dark" width="44" alt="MySQL" /><br/><sub><b>MySQL</b></sub></a></td>
</tr>
<tr>
<td width="150"><b>Cloud & delivery</b></td>
<td align="center" width="96"><a href="https://aws.amazon.com"><img src="https://skillicons.dev/icons?i=aws&theme=dark" width="44" alt="AWS" /><br/><sub><b>AWS</b></sub></a></td>
<td align="center" width="96"><a href="https://azure.microsoft.com"><img src="https://skillicons.dev/icons?i=azure&theme=dark" width="44" alt="Azure" /><br/><sub><b>Azure</b></sub></a></td>
<td align="center" width="96"><a href="https://github.com/features/actions"><img src="https://skillicons.dev/icons?i=githubactions&theme=dark" width="44" alt="GitHub Actions" /><br/><sub><b>GitHub Actions</b></sub></a></td>
<td align="center" width="96"><a href="https://www.kernel.org"><img src="https://skillicons.dev/icons?i=linux&theme=dark" width="44" alt="Linux" /><br/><sub><b>Linux</b></sub></a></td>
<td align="center" width="96"><a href="https://git-scm.com"><img src="https://skillicons.dev/icons?i=git&theme=dark" width="44" alt="Git" /><br/><sub><b>Git</b></sub></a></td>
</tr>
</table>

---

## GitHub stats

<div align="center">

<img src="https://streak-stats.demolab.com?user=PrataapMS&theme=github-dark-blue&hide_border=true&background=0D1117&ring=A3E635&fire=A3E635&currStreakLabel=A3E635" alt="GitHub streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PrataapMS/PrataapMS/output/contribution-graph-dark.svg" />
  <img src="https://raw.githubusercontent.com/PrataapMS/PrataapMS/output/contribution-graph.svg" width="100%" alt="Contribution graph" />
</picture>

</div>

---

<div align="center">

Happy to chat about backend, data or anything in between. Say hi on [LinkedIn](https://www.linkedin.com/in/prataapms) or [X](https://x.com/prataapms).

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a3e635,50:1e293b,100:0f172a&height=110&section=footer" width="100%" alt="" />

</div>
