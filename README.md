<div align="center">

<img src="https://raw.githubusercontent.com/Chirag-agg/Chirag-agg/main/assets/header.svg" alt="Chirag Aggarwal: agentic AI, knowledge graphs, safety-critical systems" width="100%" />

<a href="https://github.com/Chirag-agg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=7DD3FC&center=true&vCenter=true&width=760&height=40&lines=Agents+that+remember%2C+coordinate+and+act;Local-first+and+air-gapped+AI+that+never+phones+home;Safety+supervisors+for+AI+on+QNX+at+1+kHz;Hackathon+builds+shipped+end+to+end" alt="Typing animation" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-chirag--aggarwal--ca-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/chirag-aggarwal-ca)
[![Email](https://img.shields.io/badge/Email-ca.aggarwal2006@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ca.aggarwal2006@gmail.com)
[![Profile views](https://komarev.com/ghpvc/?username=Chirag-agg&label=Profile+views&color=7B5EA7&style=for-the-badge)](https://github.com/Chirag-agg)

</div>

---

## About

I build AI systems that have to be trusted: agents with memory, assistants that run fully on-premise, and supervisors that keep an unreliable model from doing damage. Most of my work started as hackathon builds, shipped end to end by small teams in a few days, with the backend, the frontend and the evaluation all working.

> **Focus:** multi-agent systems · knowledge graphs & RAG · private/on-prem LLMs · computer vision · real-time and embedded AI

---

## Featured

### Vigil: an emergency-braking guardian for AI driving stacks
<table>
<tr>
<td width="52%">
<a href="https://github.com/Chirag-agg/vigil"><img src="https://raw.githubusercontent.com/Chirag-agg/vigil/main/docs/img/dashboard.png" alt="Vigil dashboard" /></a>
</td>
<td valign="top">

A neural network drives, and a small deterministic supervisor **assumes the network will fail**. It checks every decision at **1 kHz** against an independent range sensor and braking physics, and stops the vehicle if the AI crashes, hangs, hogs the CPU or misses an obstacle.

Built on **QNX 8.0** in C, using the doer/checker (Simplex) pattern from automotive safety standards, with 317 unit-test checks on the decision core.

`C` `QNX` `real-time` `functional safety` `Raspberry Pi`

**[Read the project →](https://github.com/Chirag-agg/vigil)**

</td>
</tr>
</table>

### AstraSovereign: an AI workbench with no route to the internet
<table>
<tr>
<td valign="top">

An air-gapped, agentic workbench for confidential industrial work. It reads scanned inspection reports and P&IDs, grounds answers in your own procedures, **verifies its arithmetic in a sealed sandbox**, and hands back Word, Excel or PowerPoint files, all on one GPU server.

Built for Smart India Hackathon 2026. **829 backend tests**, a default-deny network guard, and 5 local models behind a routing layer.

`Python` `FastAPI` `Ollama` `React` `RAG`

**[Read the project →](https://github.com/Chirag-agg/AstraSovereign)**

</td>
</tr>
</table>

### Hearsay: a murder mystery where every villager has a memory graph
<table>
<tr>
<td width="52%">
<a href="https://github.com/Chirag-agg/hearsay"><img src="https://raw.githubusercontent.com/Chirag-agg/hearsay/main/docs/screenshots/village.png" alt="Hearsay: the village of Hollowmere" /></a>
</td>
<td valign="top">

Ten AI villagers each keep their own FalkorDB memory graph. **Rumors mutate as they pass from person to person**, and you (or a detective agent over MCP) solve the case by following exactly who told whom with graph queries.

Graph Hacks 2026, in the Agent Memory and Coordination track. Has CI, a live deployment and a full set of screenshots in the repo.

`FalkorDB` `MCP` `multi-agent` `React` `FastAPI`

**[Play / read it →](https://github.com/Chirag-agg/hearsay)**

</td>
</tr>
</table>

---

## More projects

| | Project | What it does |
|---|---|---|
| 🩺 | [**EchoSteady**](https://github.com/Chirag-agg/EchoSteady) | Real-time clinical voice intelligence. Flags when what a patient says ("I'm fine") doesn't match how they sound, with a one-line clinical gloss written by Claude. |
| 🏭 | [**Keystone**](https://github.com/Chirag-agg/Keystone) | Multi-agent platform that merges manuals and incident reports into one live knowledge graph for asset management and compliance checks. |
| 📡 | [**Quorum**](https://github.com/Chirag-agg/Quorum-qualcomm-hack) | Edge-first inference. A small on-device model answers first and escalates to a swarm of larger local devices only when its self-consistency is low. |
| 🔬 | [**ResearchOS**](https://github.com/Chirag-agg/ResearchOS) | Local-first research agent that exposes every step, from query planning to a verified, source-linked report. |
| 🧠 | [**Research Agent**](https://github.com/Chirag-agg/Research_Agent) | Hierarchical deep-research agent with claim validation and evidence graphs. |
| 🏥 | [**Provider Data Validation**](https://github.com/Chirag-agg/Provider_Data_Validation_AgenticAI) | Hybrid LLM and rule-based validation of healthcare provider data with interactive call/SMS verification. |
| 🌐 | [**PromptDOM**](https://github.com/Chirag-agg/promptDOM-v1) | Redesigns any live website from a plain-English prompt using a DOM knowledge graph and a multi-stage LLM pipeline. |

---

## Tech

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,cpp,c,react,nextjs,fastapi,nodejs,docker,pytorch,tensorflow,opencv,linux,aws,firebase,vercel,git&perline=9" alt="Tech stack icons" />

</div>

---

<div align="center">

**Want to talk about agents, on-prem LLMs, or safety for AI systems?** [ca.aggarwal2006@gmail.com](mailto:ca.aggarwal2006@gmail.com)

</div>
