### Александр Задорожний — LLM-инженер

Строю на LLM рабочие системы: агентов, инструменты для них и автоматизацию процессов.
11 лет backend-разработки за плечами, поэтому довожу LLM-решения до эксплуатации: API, очереди, мониторинг, тесты, безопасность данных.

**Чем занимаюсь**
- **Агенты в разработке.** Каждый день веду несколько ИИ-агентов параллельно: разработка, ревью, проверки, исследование. Пишу для них протоколы, правила, скиллы и MCP-серверы.
- **База знаний для агентов.** Скиллы, регламенты и стандарты кода для команды из 15–20 разработчиков: типовые задачи закрываются в 2–3 раза быстрее.
- **LLM в продукте.** Извлечение и классификация данных из объявлений маркетплейсов с помощью LLM.
- **Оценка качества.** Структурированный вывод, проверки на выдумки, eval на размеченных наборах.

### Проекты

| Проект | Что это | Презентация |
|---|---|---|
| [idea-validation-agents](https://github.com/sandroauskas1987/idea-validation-agents) | Шесть агентов Claude Code проверяют бизнес-идею: рынок, экономика, риски, MVP, допрос инвестора. Python-валидатор пересчитывает рекомендацию GO/PIVOT/PARK/KILL и ловит расхождения | [слайды](https://sandroauskas1987.github.io/idea-validation-agents/) |
| [agent-harness](https://github.com/sandroauskas1987/agent-harness) | Обвязка для агентов-кодеров: протокол работы по задаче S0–S5, скиллы, guard-хуки (секреты, прод, force-push), сканер ПДн, единые правила для Claude Code, Codex, Copilot | [слайды](https://sandroauskas1987.github.io/agent-harness/) |
| [job-match-agent](https://github.com/sandroauskas1987/job-match-agent) | Оценка вакансий LLM: предфильтр без модели, строгая JSON-схема с повтором, письмо только из фактов профиля с проверкой на выдумки, eval: accuracy 83%, precision «откликнуться» 100% | [слайды](https://sandroauskas1987.github.io/job-match-agent/) |

<p>
  <a href="https://sandroauskas1987.github.io/idea-validation-agents/"><img src="https://raw.githubusercontent.com/sandroauskas1987/idea-validation-agents/main/docs/preview.png" width="32%" alt="idea-validation-agents"></a>
  <a href="https://sandroauskas1987.github.io/agent-harness/"><img src="https://raw.githubusercontent.com/sandroauskas1987/agent-harness/main/docs/preview.png" width="32%" alt="agent-harness"></a>
  <a href="https://sandroauskas1987.github.io/job-match-agent/"><img src="https://raw.githubusercontent.com/sandroauskas1987/job-match-agent/main/docs/preview.png" width="32%" alt="job-match-agent"></a>
</p>

### Fullstack / backend

| Проект | Что это | Презентация |
|---|---|---|
| [window-configurator](https://github.com/sandroauskas1987/window-configurator) | Онлайн-конструктор окон: редактор на Vue 3/TS, серверная проверка конструкции, расчёт цены и спецификации, КП в PDF, админка на Filament. 46 тестов, Docker | [слайды](https://sandroauskas1987.github.io/window-configurator/) · [демо](https://sandroauskas1987.github.io/window-configurator/demo/) |
| [university-site](https://github.com/sandroauskas1987/university-site) | Сайт вуза на Laravel 12 + Filament 3: конструктор страниц из 15 типов блоков, админка с ролями, перенос новостей со старой CMS (windows-1251) и 301-редиректы, Docker | [слайды](https://sandroauskas1987.github.io/university-site/) |

### Стек
- **LLM:** Claude / Anthropic API, OpenAI-совместимые API, Claude Code, MCP, tool use, структурированный вывод, prompt engineering, RAG, eval
- **Код:** Python, PHP (Laravel), JavaScript, SQL, Bash
- **Данные и инфраструктура:** PostgreSQL, ClickHouse, MySQL, Redis, Docker, Linux, CI/CD, Grafana / Prometheus
