# History 01-01

Единый журнал всех операций, языков и медиа. Существующие события не переписывать. Следующий ID E001, E002, ...; для review указывать точное имя файла результата и его RNN. Пути относительно fiction/.

| Event ID | Дата/время ISO | Исполнитель / роль | Action | Artifact (точный путь) | Reference / review ID | Итог / решение |
|---|---|---|---|---|---|---|
| E001 | 2026-12-19 | ChatGPT / создание стартового комплекта | INIT | scenarious/01.raketa/stories/story-01-01/ | — | Созданы пустые шаблоны; не написано и не проверено |

Действия: INIT, CREATE_IDEA, EXPAND_IDEA, CREATE_OUTLINE, CREATE_VERSION, REVIEW, DECISION, APPROVE, MARK_STALE, AUDIO_CREATE, AUDIO_REVISE, AUDIO_REVIEW, VISUAL_CREATE, RELEASE_PREPARE, PUBLISH, ANALYSIS, CORRECTION.

Пример формата (не событие): E001 / дата / Claude, critic-editor / REVIEW / story-...-ua-v01.md / result-...-ua-v01.md#R01 / CHANGES_REQUIRED. На фактическую проверку добавить реальную строку, не копировать пример как факт.

| Event ID | Дата/время ISO | Исполнитель / роль | Action | Artifact (точный путь) | Reference / review ID | Итог / решение |
|---|---|---|---|---|---|---|
| E002 | 2026-12-21 | ChatGPT / story-coauthor | EXPAND_IDEA | scenarious/01.raketa/stories/story-01-01/idea-01-01-ua-v02.md | scenarious/01.raketa/stories/story-01-01/idea-01-01-ua-v01.md | DRAFT · Джон, Пол, Элис, запись агента и связь с Марсом. Авторские вводные отделены от предложений. Канон без изменений. |
| E003 | 2026-12-21 | ChatGPT / story-coauthor | CREATE_OUTLINE | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v01.md | scenarious/01.raketa/stories/story-01-01/idea-01-01-ua-v02.md | DRAFT · RU · S01–S12. По просьбе автора план сохранён как story. Учтены два рукописных листа. Полный рассказ не написан. |

| E004 | 2026-12-21 | ChatGPT / story-coauthor | CREATE_VERSION | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v02.md | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v01.md | STORY_WRITE · DRAFT · RU · S01–S12 · 2962 слов без заголовков · ориентир 20–25 мин при 120–145 слов/мин. Канон без изменений. |

| E005 | 2026-12-25 | ChatGPT / story-coauthor | CREATE_VERSION | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v03.md | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v02.md | STORY_WRITE · DRAFT · RU · S01–S12 · 4079 слов без заголовков. По четырём фото замечаний автора после согласования предпросмотра. Уточнены пробуждение, записка, воспоминания, действия Элис, просмотр архива и финал. Канон без изменений. |
| E006 | 2026-12-25 | ChatGPT / story-coauthor | CREATE_VERSION | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v04.md | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v03.md | STORY_WRITE · DRAFT · RU · S01–S12 · 4591 слов без заголовков. По выбору автора число 239 связывает пробуждение, подсчёт капсул и последнюю перекличку. Личность отсутствующего остаётся открытой. Канон без изменений. |
| E007 | 2026-12-25T00:00:00 | Claude Sonnet 4.6 / audio-assistant | AUDIO_CREATE | audio/01.raketa/story-01-01/ru/prep-v04/ | scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v04.md (SHA-256: 2adec7a93b40f5b7cce1c5176811ff430e0794d0a92ec711fb4677846ebe299a) | PREPARE · RU · v04 · Созданы S01–S12.txt, sample.txt (198 слов), direction.md, manifest.md (PLANNED). 4637 слов без тире, 33–38 мин. TTS и FFmpeg на системе не обнаружены. Допуск к генерации отсутствует: v04 имеет статус DRAFT, APPROVE в журнале не зафиксирован. Синтез не запускался. |
