# FRONTIER-001 — Unified AI Commander

**Status / Статус:** submitted / отправлено · 18 December 2026  
**Author / Автор:** Alexey Kolesnikov (@AlexHDman), EXPC Development  
**Official request / Официальное предложение:** [openai/codex #69226](https://github.com/openai/codex/issues/69226)  
**Community:** submitted to OpenAI Developer Community, Codex Feature Requests; moderation pending at submission.

## English

### Problem

Managing multiple parallel projects across browser ChatGPT and Codex Desktop requires repetitive copying, switching sessions, searching for results and remembering the current state of each project. This creates friction and loses context.

### Proposed solution

- Optional dual-pane Commander workspace: Codex projects, sessions and executions on the left; ChatGPT conversations and task preparation/review on the right. Adjustable panes, persistent Edge sidebar and customizable shortcuts (e.g. F5 Send, F6 Receive, F7 Roadmap, F8 History).
- Stable ChatGPT Conversation ID ↔ Codex Thread UUID bindings, with working-directory verification and preserved history. Select task blocks or several visible messages, preview a package and explicitly send it. Never transmit hidden reasoning or unrelated UI traces.
- Bidirectional reports correlated to the original request and thread. Open or focus the corresponding chat on demand; explicit confirmation before submitting a report to ChatGPT.
- Projects / Outgoing / Incoming tabs; roadmap, current versions, milestones, queued/running/completed/failed states, unread reports and next actions. Parallel execution without losing continuity.
- Rich, accessible project colors, searchable icon library, optional leading/trailing icons and subtle status animations with reduced-motion support.
- Supported integration APIs for discovery, UUID-based dispatch, lifecycle events and read-only result retrieval without a competing writer.

### Field test: CoBr (CodexBridge) on Windows and Edge

A writer-lock conflict (BUSY) prevented CoBr from dispatching into an already-open Codex Desktop thread via a separate App Server. Instead of building a new transport, we checked the installed official CLI. The bundled Desktop build supported:

```powershell
codex queue --thread UUID --message "Test message"
```

On the existing EXPC Radar thread, the command returned a queue message ID; the user confirmed that the message appeared in Codex Desktop. The test used the existing thread UUID and did not create a new conversation. This establishes a working **test of outbound delivery**, not proof that all CoBr integrations, large packets, live steering or the incoming channel are complete.

Documentation: [Codex App Server](https://developers.openai.com/codex/app-server/). Related requests: [#59070](https://github.com/openai/codex/issues/59070), [#60088](https://github.com/openai/codex/issues/60088), [#68909](https://github.com/openai/codex/issues/68909), [#22070](https://github.com/openai/codex/issues/22070).

## Русский

### Проблема

При параллельной работе над несколькими проектами приходится постоянно копировать задания из ChatGPT в Codex Desktop, искать нужную сессию, переносить ответы обратно и вручную отслеживать состояние каждого проекта.

### Предложение

- Двухпанельный Commander: слева проекты, сессии и задания Codex, справа чаты ChatGPT и обсуждение. Изменяемая ширина, постоянно открытая боковая панель, настраиваемые горячие клавиши.
- Постоянная привязка Conversation ID ↔ Thread UUID и проверка рабочего каталога. Выбор отдельных блоков задания или нескольких сообщений, предпросмотр и явная отправка без служебных элементов.
- Обратная связь с идентификацией задания и сессии. Нажатие на отчёт открывает соответствующий чат; отправка отчёта в ChatGPT только после подтверждения пользователя.
- Единый центр проектов, исходящих заданий и входящих отчётов: статусы, Roadmap, версии, этапы, ожидающие решения и непрочитанные результаты.
- Расширенная кастомизация цветов и значков проектов, независимые индикаторы состояния, опциональная деликатная анимация.
- Стабильный официальный API для поиска сессий, отправки по UUID, событий выполнения и безопасного чтения результатов.

### Практическая проверка

В CoBr обнаружена ошибка BUSY при попытке передать задание в открытую сессию Desktop через конкурирующий App Server. Вместо разработки нового транспорта проверена штатная команда `codex queue`. В реальном проекте EXPC Radar команда с UUID успешно вернула идентификатор сообщения в очереди, а пользователь подтвердил появление сообщения в существующей сессии.

**Подтверждён исходящий тест.** Обратный канал, все сценарии корректировок, большие пакеты и полномасштабная интеграция ещё требуют проверки.

### Acceptance / Критерий успеха

One coherent, human-controlled development workspace for parallel project work, reliable routing and traceable reports. / Единая управляемая человеком рабочая среда для параллельной разработки, с надёжной адресной доставкой заданий и отчётов.

**FRONTIER-001 · EXPC Frontier 2035**
