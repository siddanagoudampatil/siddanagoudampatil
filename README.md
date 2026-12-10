<h1 align="left">Hi there, I'm Siddanagouda (Sid) Patil 👋</h1>
<h3 align="left">Backend & Distributed Systems Engineer | Applied AI | MS CS @ ASU</h3>

---

### 👨‍💻 A little about me

- 🎓 MS in Computer Science at **Arizona State University** (Jan 2026 – Dec 2027).
- 🧪 Student Developer at **ASU MCH-iLab**, working on **PAIR-Mom**, a maternal health research app. I split a 4,799-line React `App.tsx` into shared components with no UI or behavior change, co-built the V1 rebuild in SvelteKit, and mapped out the V1 and MVP backend architecture.
- 💼 Before ASU I spent about 3 years as a Software Engineer at **Tata AIA** and **BYJU'S**: event pipelines on AWS and Kafka (500,000+ events a day), keeping MongoDB and PostgreSQL in sync without dual-write drift, and workflow engines that recover from failures without corrupting state.
- 🧠 **Current focus:** distributed systems, event-driven backends, and LLM agents that check their own work: schema-validated tool calls, preflight checks, rollback, and verification before anything irreversible runs.
- 💬 **Ask me about:** concurrency control, idempotent consumers, rate limiting, and putting guardrails on LLM tool use.

---

### 🛠️ Tech Stack & Tools

<p align="left">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,go,ts,js,java,cpp,bash,nodejs,express,fastapi,react,nextjs,svelte,tailwind,vite,html,css,pytorch,aws,docker,kafka,redis,postgres,mysql,mongodb,dynamodb,grafana,githubactions,git,linux&perline=10" alt="My Skills" />
  </a>
</p>

---

### 🚀 Featured Projects

**⚡ [ai-api-gateway](https://github.com/siddanagoudampatil/ai-api-gateway)** | Go, Redis, Docker, Grafana
Reverse proxy in Go with tuned TCP connection pooling (<2ms routing overhead), Token Bucket rate limiting in Redis via atomic Lua scripts, fail-open behavior behind a `/healthz` control plane, and Grafana dashboards.

**📦 [event-driven-order-engine](https://github.com/siddanagoudampatil/event-driven-order-engine)** | TypeScript, Node.js, SQS, DynamoDB
Order fulfillment backend that decouples API ingress from processing through SQS, prevents overselling with optimistic concurrency control on DynamoDB, and uses idempotent consumers for at-least-once delivery. Runs locally on LocalStack with 35+ Jest tests.

**🔀 [collisionguard](https://github.com/siddanagoudampatil/collisionguard)** | Python, LightGBM, DuckDB, SimPy
Predicts merge conflicts between concurrent AI coding-agent PRs before they run. Labeled 1,936 PR pairs across 370 repos by replaying 3-way merges; in a replay of 2,035 task arrivals the risk-gated scheduler avoided 82.35% of collisions vs 41.97% for random holding.

**🏙️ [TempeSense](https://github.com/siddanagoudampatil/TempeSense)** | Python, Pydantic v2, ArcGIS REST
ReAct agent that turns plain-English questions into validated queries against City of Tempe ArcGIS data (387,000+ records). Validation errors are fed back to the model for self-repair, reaching a 100% tool call success rate on live endpoints and 56/56 regression tests.

**🗄️ [aegis-sql](https://github.com/siddanagoudampatil/aegis-sql)** | Python, LangGraph, DuckDB, SQLGlot
Text-to-SQL engine with foreign-key graph join resolution, a DuckDB sandbox that cross-checks candidate queries, and an EXPLAIN-plan cost guardrail. 92.8% execution accuracy on multi-table queries.

**🛡️ [Steward](https://github.com/siddanagoudampatil/CSE-598_Steward-Capstone-Project)** | Python, vLLM, BFCL *(team capstone)*
Agent for irreversible multi-step operations with preflight read probes, a mutation journal for rollback, and end-of-turn verification. Multi-turn task completion went from 42.1% to 59.6% and tool error rate from 30.5% to 1.3%.

**✈️ Trajectory-Grounded NOTAM Intelligence** | Python, LightGBM, Shapely
Won a $10,000 Phase I research award from Honeywell Aerospace and ASU. Grounds NOTAMs against 4D flight trajectories to cut cockpit alert fatigue by 73% across 396 flight logs and 234,205 NOTAMs.

---

### 📫 Let's Connect

[![LinkedIn](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/s-m-patil/)
[![Email](https://skillicons.dev/icons?i=gmail)](mailto:siddanagoudampatil@gmail.com)
