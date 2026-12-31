# Artyom Akimov

LLM engineer with a background in manufacturing research. I build assistants, agents and document search, and I measure whether they work.

- About 7 years in development, LLM systems since 2025. At work I built two RAG assistants for a travel company, one for customers and one for agents, from architecture to production.
- Python, PostgreSQL and pgvector, tool calling, Django, FastAPI, Airflow, Docker. Local models on Ollama and vLLM in closed networks.
- Published on data aggregation, simulation and digital twins of production systems.

**Projects**

- [shopfloor-analyst](https://github.com/akimov2804/shopfloor-analyst): an LLM agent that finds what went wrong in a simulated assembly shop. The experiment behind it: hourly data beats five-minute data, 86% against 61% correct diagnoses with a rule-based baseline, on a table 11 times smaller.
- [fastapi-docs-assistant](https://github.com/akimov2804/fastapi-docs-assistant): answers questions about FastAPI and links to the sections it used. RAG without frameworks, tuned on a test set of real-style questions.
- [prompt-regress](https://github.com/akimov2804/prompt-regress): tells a real drop in prompt quality from noise. For the same 200 requests, 200 cases catch a bad prompt far more often than 20 cases with 10 repeats, 70% against 20% in a simulation.
- [llm-priority-proxy](https://github.com/akimov2804/llm-priority-proxy): a queue for a shared local model, so that batch jobs do not hold up people in the chat.
- [ru-pii-gateway](https://github.com/akimov2804/ru-pii-gateway): hides personal data in Russian text before it reaches a model and puts it back in the answer.
- [postgres-readonly-mcp](https://github.com/akimov2804/postgres-readonly-mcp): an MCP server that lets a model query PostgreSQL without being able to change anything.
- [hh-vacancy-bot](https://github.com/akimov2804/hh-vacancy-bot): collects vacancies from hh.ru, scores them with Claude and sends the best ones to Telegram.
- [passengers](https://github.com/akimov2804/passengers): a puzzle game about the Moscow metro for Android and the browser. Three.js and a little Kotlin.

**Research**

Postgraduate research at STANKIN (Moscow): data aggregation and simulation of production logistics systems. The thesis is not yet defended. Papers I would start with:

- *Data aggregation method for performance analysis of production and logistics systems of machine-building enterprises*, with S. Grigoriev. Avtomatizatsiya v promyshlennosti, 2025 (in Russian).
- *Life cycle model of the production and logistics system of a machine-building enterprise*, with S. Ivashin. ASEDU-IV 2024, published 2025.
- [*Modern approaches to building digital twins of products, processes, and systems*](https://doi.org/10.1134/S1052618823080046), with V. Dolgov et al. Journal of Machinery Manufacture and Reliability, 2023.
- *Control and remote monitoring of a CNC lathe using a software-based controller*, with P. Nikishechkin. RusAutoCon 2022.

[ORCID](https://orcid.org/0009-0006-8534-3935) · [All publications on eLibrary](https://elibrary.ru/author_items.asp?authorid=1205581)

Telegram: [@akimov_art](https://t.me/akimov_art)

[На русском](README.ru.md)
