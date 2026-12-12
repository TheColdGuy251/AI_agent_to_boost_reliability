# ИИ-агент для повышения надёжности оборудования

Проект с хакатона «Роснефти» (2025). Команда из 5 человек, я в ней был единственным разработчиком:
весь код в репозитории мой.

Ассистент помогает персоналу нефтепромысла работать с регламентами: отвечает на вопросы по
стандартам операционных процедур (СОП) и ГОСТам о надёжности, ведёт задачи с дедлайнами и сам
напоминает о них. Модели работают локально через Ollama, поэтому документы не уходят во внешние сервисы.

## Возможности

- **Ответы по документам (RAG).** Вопрос ищется по базе СОП и ГОСТов, модель отвечает по найденным
  фрагментам и указывает документ и часть, откуда взят ответ.
- **Задачи.** У каждой задачи есть срок; чат можно открыть по конкретной задаче, и ассистент учитывает её контекст.
- **Напоминания.** Планировщик проверяет задачи в 9:00 и 17:00. Текст напоминания пишет модель,
  тон зависит от срочности: за 3 дня, за 1 день и через 2 дня после срока.
- **Загрузка документов из чата.** Новые `.docx` индексируются сразу; уже обработанные файлы
  распознаются по хешу и повторно не индексируются.
- **Потоковые ответы.** Генерация идёт в фоне, ответ появляется по мере написания и не теряется при перезагрузке страницы.

## Как устроен поиск

1. Текст `.docx` режется на фрагменты по абзацам (до 1000 символов, перекрытие 200).
2. Фрагменты векторизуются моделью `nomic-embed-text` и хранятся в ChromaDB.
3. На вопрос берутся 5 ближайших фрагментов.
4. Модель `Saiga Llama3 8B` отвечает только по этим фрагментам, с указанием источника.

## Стек

Python, Flask, Flask-Login, SQLAlchemy + Alembic, SQLite, ChromaDB, Ollama
(Saiga Llama3 8B, nomic-embed-text), HTML/CSS/JavaScript.

## Запуск

```bash
pip install -r requirements.txt
ollama pull dimweb/ilyagusev-saiga_llama3_8b:kto_v5_Q4_K
ollama pull nomic-embed-text
# положите документы .docx в папку docs/ (создаётся при первом запуске)
python app.py            # http://127.0.0.1:5000
```

Документы хакатона (СОП и ГОСТы) в репозиторий не входят: это материалы организаторов.

## Что я сделал бы иначе сейчас

Этот проект был первым моим RAG. В следующих проектах я:

- заменил `nomic-embed-text` на `bge-m3`. Позже я замерил модели на русских перефразированных
  вопросах: `nomic-embed-text` находит нужный фрагмент первым в 12% случаев, а `bge-m3` — в 100%;
- добавил гибридный поиск (векторный + BM25 с лемматизацией) и переранжирование кросс-энкодером;
- добавил проверку ответа по источникам и собственный набор вопросов для оценки качества.

Эти улучшения есть в моих более поздних проектах:
[HR-помощник](https://github.com/TheColdGuy251/HR_Helper) и [«Почтовый аналитик»](https://github.com/TheColdGuy251/mail-insight).

---

## English summary

**AI agent for equipment reliability** — built for the Rosneft hackathon (2025). I was the only developer
on a 5-person team. A local-LLM assistant for oilfield staff: answers questions over standard operating
procedures and GOST reliability standards with source references (RAG on ChromaDB + Ollama, Saiga Llama3 8B),
tracks tasks with deadlines and sends LLM-written reminders with escalating urgency. Stack: Python, Flask,
SQLAlchemy, ChromaDB, Ollama. Later projects replace `nomic-embed-text` with `bge-m3` (12% → 100% top-1 on
Russian paraphrased questions) and add hybrid BM25 + dense retrieval with reranking.
