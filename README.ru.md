# Артём Акимов

[English](README.md)

Разработчик систем ИИ с научной базой в производстве. Делаю ассистентов, агентов и поиск по документам и измеряю, насколько хорошо они работают.

- Около 7 лет в разработке, с 2025 года занимаюсь LLM. На работе сделал двух RAG-ассистентов для туристической компании, для клиентов и для агентов, от архитектуры до продакшена.
- Python, PostgreSQL и pgvector, вызов инструментов, Django, FastAPI, Airflow, Docker. Локальные модели на Ollama и vLLM в закрытом контуре.
- Публикации об агрегации данных, моделировании и цифровых двойниках производственных систем.

**Проекты с LLM**

- [shopfloor-analyst](https://github.com/akimov2804/shopfloor-analyst): LLM-агент ищет, что пошло не так в смоделированном цехе. Внутри эксперимент: почасовые данные лучше пятиминутных, 86% верных диагнозов против 61% у диагноста на правилах, а таблица в 11 раз меньше.
- [fastapi-docs-assistant](https://github.com/akimov2804/fastapi-docs-assistant): отвечает на вопросы по документации FastAPI со ссылками на разделы. RAG без фреймворков, с оценкой качества поиска.
- [prompt-regress](https://github.com/akimov2804/prompt-regress): отличает настоящее ухудшение промпта от шума. При тех же 200 запросах 200 примеров ловят плохой промпт куда чаще, чем 20 примеров по 10 повторов: 70% против 20% в моделировании.
- [llm-priority-proxy](https://github.com/akimov2804/llm-priority-proxy): очередь к общей локальной модели, чтобы пакетные задачи не задерживали людей в чате.
- [ru-pii-gateway](https://github.com/akimov2804/ru-pii-gateway): прячет персональные данные в русском тексте перед отправкой в модель и возвращает их в ответе.
- [postgres-readonly-mcp](https://github.com/akimov2804/postgres-readonly-mcp): MCP-сервер, через который модель читает PostgreSQL, но ничего не может изменить.
- [hh-vacancy-bot](https://github.com/akimov2804/hh-vacancy-bot): собирает вакансии с hh.ru, оценивает их с помощью Claude и присылает лучшие в Telegram.

**Другие проекты**

- [webhook-relay](https://github.com/akimov2804/webhook-relay): доставляет вебхуки и не теряет их. 10 000 событий дошли все, хотя воркеров убивали каждую секунду.
- [job-shop-planner](https://github.com/akimov2804/job-shop-planner): планирует заказы в механическом цехе. В примере при работе по срокам опаздывают 12 заказов из 14, с решателем 2.
- [pypi-pulse](https://github.com/akimov2804/pypi-pulse): Airflow и ClickHouse. Библиотеки для LLM выходят вчетверо чаще веба.
- [vyshka](https://github.com/akimov2804/vyshka): симулятор авиадиспетчера для Android на Kotlin и OpenGL ES, без игрового движка. Движок собирается и в JavaScript: [играть в браузере](https://akimov2804.github.io/vyshka/).
- [passengers](https://github.com/akimov2804/passengers): головоломка про московское метро для Android и браузера. Three.js и немного Kotlin. [Играть](https://akimov2804.github.io/passengers/).

**Наука**

В аспирантуре СТАНКИНа занимался агрегацией данных и моделированием производственно-логистических систем, диссертация пока не защищена. С чего начать, все работы в соавторстве:

- Метод агрегации данных для проведения анализа производительности производственно-логистической системы машиностроительных предприятий. Автоматизация в промышленности, 2025.
- Life cycle model of the production and logistics system of a machine-building enterprise. ASEDU-IV 2024, вышла в 2025.
- [Modern approaches to building digital twins of products, processes, and systems](https://doi.org/10.1134/S1052618823080046). Journal of Machinery Manufacture and Reliability, 2023.
- Control and remote monitoring of a CNC lathe using a software-based controller. RusAutoCon 2022.

[ORCID](https://orcid.org/0009-0006-8534-3935) · [Все публикации на eLibrary](https://elibrary.ru/author_items.asp?authorid=1205581)

Telegram: [@akimov_art](https://t.me/akimov_art)
