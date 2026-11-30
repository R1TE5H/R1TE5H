<h1 align="center">Hey, I'm Ritesh 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&pause=1200&color=3FB950&center=true&vCenter=true&width=620&height=40&lines=Software+engineer+%26+tech+lead+%40+Vertex+Inc;Master+in+FinTech+%40+IE+University;Building+AI+agents+that+have+to+show+their+work;Where+money%2C+data+and+machines+meet" alt="Software engineer and tech lead at Vertex Inc · Master in FinTech at IE University · Building AI agents that have to show their work" />
</p>

<p align="center">
  I build software where <b>money, data and machines</b> meet.<br/>
  By day, payroll tax systems at <b>Vertex Inc</b>. By night, a <b>Master in FinTech</b> at IE University,<br/>
  plus whatever I'm taking apart that week.
</p>

```text
$RTEH  ▼ CI 30m→19m  ▼ test runs 14m→5m  ▲ ~1,000 Jest tests  ● 80–90% coverage  ▲ AWS + Azure
```

> **About the quiet contribution graph:** most of my commits live in Vertex's private repos, so my green squares are a bit shy. Here's what they'd show you.

---

## 🤖 The thing I'm proudest of

**An AI pipeline that has to show its work.**

I like shipping code with AI agents. I don't like trusting them blindly. So I built a six-phase Claude Code pipeline that takes a Jira ticket all the way to open pull requests, and leaves the paper trail on the ticket.

```mermaid
flowchart LR
    T(["📋 Jira ticket"]) --> I["/intake<br/>a goal you could prove wrong"]
    I --> A["/analysis<br/>what exists, cited file:line"]
    A --> D["/design<br/>test strategy first, then the plan"]
    D --> TA["🧪 tests agent<br/>sees only the strategy"]
    D --> CA["⚙️ code agent<br/>sees only the plan"]
    TA --> V["/verify<br/>every criterion mapped to a test"]
    CA --> V
    V --> DL["/deliver<br/>PRs opened, never merged"]
    DL --> PR(["🔀 pull requests"])
```

Three ideas make it work:

- **Tests are written blind.** One agent writes the tests from the test strategy and never sees the plan. Another writes the code from the plan and never sees the strategy. Neither can quietly bend itself to fit the other.
- **The guardrails live in the harness, not the prompt.** Hooks block pushes to protected branches, every merge, and secrets in files. An agent can't talk its way past them.
- **It's honest about what green means.** Every run says what it proved and what it didn't, including that a passing test isn't automatically a useful one.

---

## 📜 `git log --oneline --author="Ritesh"`

```text
a7f3c21 (HEAD -> main) feat(cloud): managed DB on AWS, Octopus Deploy releases, Azure VMs
9e1b4d0 feat(ai): six-phase Claude Code pipeline, from Jira ticket to pull request
c0ffee1 feat(life): start a Master in FinTech at IE University
4c8a2f7 feat(api): XML payloads next to JSON
b21d9e3 feat(data): batch import that rolls everything back if a single case fails
5c4e3a1 feat(db): schema diff tool that writes its own migration script
e5f0a19 perf(ci): automation tests 14 min → 5 min
3d7c6b2 perf(ci): PR pipeline tests 30 min → 19 min
8a4e1f5 test(ui): ~1,000 Jest tests at 80–90% coverage
1f9b3c8 feat(career): join Vertex Inc
   ⋮
```

---

## 🧪 Side quests

| | Project | What it is |
|---|---|---|
| 🌬️ | [zephyr-wind-turbine](https://github.com/R1TE5H/zephyr-wind-turbine) | An Arduino wind turbine with sensors streaming to a live Next.js dashboard |
| 💸 | [smd-app](https://github.com/R1TE5H/smd-app) | My own finance ledger: CLI, FastAPI and SQLite, with tests |
| ⛓️ | [blockchain-explorer](https://github.com/R1TE5H/blockchain-explorer) | Browsing the XRP Ledger through its public APIs |
| 📈 | [ML_Projects](https://github.com/R1TE5H/ML_Projects) | Time-series models for S&P 500 and Bitcoin |
| 🧱 | [mini-blockchain](https://github.com/R1TE5H/mini-blockchain) | A blockchain built from scratch to see how one really works |

**On the drawing board** 🛠️

- A local AI running on my own machine, to act as an engineering partner
- A tech-news radar for breakthroughs, patents, cyber alerts and acquisitions

---

## 🔭 Rabbit holes

FinTech and tokenization · blockchains · AI agents in regulated industries · robotics · semiconductors

---

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,hibernate,postgres,python,fastapi,ts,react,nextjs,nodejs,mongodb,sqlite,aws,azure,docker,githubactions,maven,jest,cypress,pytorch,sklearn,arduino,git,linux&perline=12" alt="Java, Spring, Hibernate, PostgreSQL, Python, FastAPI, TypeScript, React, Next.js, Node.js, MongoDB, SQLite, AWS, Azure, Docker, GitHub Actions, Maven, Jest, Cypress, PyTorch, scikit-learn, Arduino, Git, Linux" />
</p>

<p align="center"><sub>Plus Argo CD, Octopus Deploy, JFrog Artifactory, Snyk and a lot of Claude Code.</sub></p>

---

## 👋 Say hi

Ask me about making CI faster, AI agents with guardrails, or what a green test run actually proves.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/ritesh-persaud-6688562aa/)

<p align="center"><sub>No pull requests were auto-merged in the making of this README.</sub></p>
