# Параметры запросов для production workflow

Расширяемый справочник. Автор может дополнять параметры и добавлять новые типы задач. Не требовать заполнять все поля для простого запроса. Обязательные поля — идентификация задачи и достаточно контекста для однозначного результата. Пустые поля — неизвестно, а не разрешение придумывать канон.

Все промпты сохраняйте относительно корня проекта по схеме `prompts/WW.slug/prompts/NN.stage/promptNN.md`. Пример — [озвучка рассказа](prompts/01.raketa/08.audio/prompt08.md).

## 1. Общий формат запроса

```yaml
task: IDEA_CREATE
world_id: "01.raketa"
story_id: "01-01"
language: ua
agent_role: story-coauthor
source_files: []
goal: ""
constraints: []
output:
  format: markdown
  mode: preview_then_save   # preview_only | save | preview_then_save
approval:
  already_approved: []
  require_before_next_stage: true
```

| Параметр | Обязательность / смысл |
|---|---|
| task | Да: тип задачи из таблицы этапов AGENTS.md |
| world_id, story_id | Да для работы над историей; world_id для работы с миром |
| language | Да для текста/медиа: ua, en; для конкретного анализа допускается вопрос автору |
| agent_role | Да или явно предложить подходящую роль |
| source_files | Точные пути и версии; для нового замысла — контекст мира, не вымышленные файлы |
| goal | Что нужно сделать и какой результат должен получить автор |
| constraints | Канон, запрещённые элементы, формат, стиль, бюджет, сохраняемые фрагменты |
| output | Что вернуть: варианты, текст, review, новая версия, ZIP/patch |
| approval | Что уже утверждено и где остановиться для решения автора |

При отсутствии конкретной версии в запросе сначала прочитать history, определить утверждённые версии и запросить выбор, если их несколько. При preview не создавать версию до согласования; выбранный результат — в save.

## 2. Этап 1 — создание идеи (IDEA_CREATE)

Минимум: направление/тема, мир, желаемая аудитория, язык, пожелания автора и число вариантов. Можно явно попросить AI предложить тему или жанр.

| Параметр | Описание / пример |
|---|---|
| premise | Основная посылка или вопрос «что, если…» |
| genre, subgenres | Fantasy / Sci-Fi / Mystery; HFY, LitRPG, Isekai и т. п. — по решению автора |
| audience | Возрастная группа, интересы и ограничения контента |
| format | Самостоятельная история / продолжение / серия |
| duration_minutes, target_words | Например 15–20 мин, 2 300 слов; уточнять по речи |
| pov, tense | Первое/третье лицо, прошедшее/настоящее |
| tone, mood | Драматический, приключенческий, юмористический и др. |
| protagonist | Кто герой, его цель, внутренняя потребность, недостаток |
| conflict, antagonist | Основное препятствие и мотивация противодействия |
| stakes, choice, consequence | Что рискует потерять герой, цена выбора и последствия |
| setting, time | Где и когда происходит история в каноне |
| theme, message | Эмоциональное ядро, тема; без навязанной морали |
| ending | Авторский финал или REQUEST_OPTIONS; не изменять утверждённый финал |
| constraints | Правила мира, допустимые новые факты, запреты |
| hook, twist | Варианты первых 30 секунд, обещание истории, поворот |
| idea_count | Сколько разных вариантов (обычно 3) |
| references | Только разрешённые референсы, без копирования чужого текста |
| desired_output | Карточки замыслов, преимущества/риски, вопросы автору, один выбранный вариант |

Результат каждой карточки: рабочий заголовок, logline (1–2 предложения), герой, цель, конфликт, цена выбора, три ключевых события, возможная развязка, почему подходит аудитории, риски канона, вопросы. Не писать полный рассказ. После выбора автора сохранить idea-vNN.

## 3. Этап 2 — пополнение идеи (IDEA_EXPAND)

- `source_idea`, `append_author_notes`, `approved_elements`, `open_questions`.
- `expand_what`: персонажи, конфликт, правило мира, сцены, твист, финал, эмоциональная дуга.
- `alternatives_count`, `keep_unchanged`, `rejected_ideas`, `canon_proposal_allowed`.
- Результат: отдельные предложения по пунктам, решение автора, новая idea-vNN с предыдущим источником. Ручные дополнения автора отметить отдельно. Не подменять одобренный замысел.

## 4. Этап 3 — план и сценарий (OUTLINE_CREATE / STORY_WRITE)

- `source_idea`, `source_outline`, `scene_count`, `target_words`, `duration_minutes`, `words_per_minute` (из теста озвучки).
- `pov`, `tense`, `narrator_voice`, `dialogue_ratio`, `tone`, `language`, `age_rating_target`.
- `scene_ids` (all / S01–S03), `facts_to_keep`, `required_beats`, `forbidden_changes`, `ending`.
- План: ID сцены, цель, препятствие, изменение ситуации, лимит слов, звуковая деталь. Предложить согласование до полной истории.
- Текст: стабильные Scene S01, S02, ..., только произносимая нарация отдельно от технических комментариев. Сохранять состояние героя, известные ему факты и причинность; указать фактический объём и оценку длительности.
- Результат: outline-vNN, затем story-ua-vNN с точными источниками; новые факты в отдельном блоке согласования, не в утверждённом каноне.

## 5. Этап 4 — проверка сценария (STORY_REVIEW)

- `source_story`, `review_role`: critic-editor (review), canon-keeper, audience-simulator.
- `review_focus`: сюжет, логика, канон, хронология, герой, диалог, ритм, первые 30 секунд, концовка, произносимость.
- `strictness`, `max_major_issues`, `audience`, `independent_review`.
- Результат: review block в result точной версии + event REVIEW в history. Проблемы с цитатами и ID сцен, severity, последствия, минимальная правка. Не переписывать исходник. Результат AI-аудитории — симуляция.

## 6. Этап 5 — коррекция (STORY_REVISE)

- `source_story`, `review_refs` (result filename + RNN), `accepted_issue_ids`, `rejected_issue_ids`, `manual_changes`.
- `revision_scope`: сцены / весь рассказ; `preserve`: финал, голос рассказчика, длина, имена, факты.
- `allow_new_facts`: false по умолчанию; `max_word_change` при необходимости.
- Результат: новая story-vNN (полный текст), список применённых/неприменённых правок, CREATE_VERSION в history, отметки STALE зависимых материалов, запрос новой проверки. Не редактировать старый файл.

## 7. Этапы 6–8 — аудио (AUDIO_CREATE / AUDIO_REVISE / AUDIO_REVIEW)

| Параметр | Описание |
|---|---|
| source_story | Утверждённая точная версия, язык |
| voice / voice_license | Голос, допустимое коммерческое использование, источник разрешения |
| provider / model | TTS-сервис и модель либо запись человеком |
| reading_style | Темп, эмоциональность, дистанция рассказчика, диалоги |
| pronunciation | Имена, ударения, словарь произношения |
| segments | Scene IDs, паузы, разделение дорожек, локальные перезаписи |
| format | WAV master, при необходимости MP3; sample rate/bit depth по инструменту |
| budget_limit | USD/кредиты, максимальная стоимость генерации |
| source_audio | Точный audio-vNN-aNN и доступ к бинарному файлу |
| revision_scope | Точные таймкоды/сцены, исправляемые ошибки |
| review_focus | Пропуски, произношение, шумы, клиппинг, паузы, темп, выразительность и синхронизация |

Результаты: narration-файл, манифест, реальные аудиофайлы (только при доступном разрешённом инструменте), новая аудиоредакция, аудиоотчёт с таймкодами, history. При наличии только транскрипта можно проверить текст, но нельзя подтвердить звук/эмоции/шумы — указать ограничения. Разрешение на платную генерацию обязательно; иначе подготовить текст и план.

## 8. Этап 9 — визуал (VISUAL_CREATE)

- `source_story`, `source_audio` (если готово), `scene_ids`, `image_count`, `style`, `aspect_ratio` (обычно 16:9).
- `character_refs`, `location_refs`, `palette`, `composition`, `lighting`, `negative_constraints`, `thumbnail_variants`.
- `generator`, `budget_limit`, `license`, `seed` (если доступно).
- Результат: storyboard с привязкой к сценам/таймкодам, отдельные промпты кадров, фактически созданные изображения/обложка при наличии инструмента, манифест визуалов и история. Не менять внешность утверждённых героев, не генерировать защищённые чужие материалы без прав.

## 9. Этап 10 и 16 — публикация (YOUTUBE_RELEASE)

- `release_language`, `source_story`, `master_video`, `audio_tracks`, `subtitle_files`, `thumbnail`, `license_manifest`.
- `title`, `description`, `tags`, `playlist`, `chapters`, `language_code_external` (uk/en), `channel`.
- `release_mode`: отдельное видео / дополнительная языковая дорожка (если доступно).
- `visibility`: private / unlisted / public, `publish_at`, `approval`, `check_current_platform_requirements`.
- Результат: release-file, checklist готовности, черновик метаданных; URL/дата/ID после фактической публикации, history. Без согласия — только подготовка, никаких публикаций. Перед публичным выпуском полный просмотр и проверка прав/субтитров.

## 10. Этап 11 — перевод (TRANSLATE_EN)

- `source_story`: утверждённый UA файл; `target_language: en`; `english_variant`: US/UK/neutral.
- `translation_mode`: spoken adaptation (по умолчанию) / literal when specifically asked.
- `glossary`, `preserve_scene_ids`, `preserve_names`, `tone`, `audience`, `duration_target`, `constraints`.
- Результат: story-en-vNN с точным source_story и теми же ID сцен. Смысл, причины, отрицания, цена выбора, улики и правила мира должны сохраниться. Стилевые адаптации отдельно отмечать. Не добавлять новый канон.

## 11. Этапы 12–13 — EN проверки

**EN_FIDELITY_REVIEW**:
- `source_ua`, `source_en`, `glossary`, `review_focus`: пропуски, добавления, времена, масштаб, причинность, отрицания, имена, подтекст и концовка.
- Сравнить по ID сцен, для замечаний привести UA и EN цитаты и предложить локальную замену. Сохранить RNN в result-en, не изменять перевод.

**EN_NATURALNESS_REVIEW**:
- `source_en`, `english_variant`, `audience`, `voice_style`, `review_focus`: органичность, идиомы, кальки, коллокации, диалоги, ритм, произношение.
- Независимое чтение English как оригинала (без опоры на объяснения переводчика). Предлагаемые исправления дополнительно сверяются с UA при редактуре. Сохранить новый RNN в том же result-en.
- Не называть проверку человеческой/нативной, если её провёл AI. Независимость указать честно.

## 12. Этапы 14–17 — доработка и аналитика

- EN_REVISE: source_story, accepted_issue_ids, original UA, preserve_meaning, parent_version → новая EN версия и проверки 12–13.
- EN production: повтор 6–9 с language=en и утверждённым EN; проверить разницу времени дорожек, субтитры, раскадровку.
- RELEASE_ANALYSIS: фактические даты, language, video_id, окно 7/28 дней, просмотры, CTR, удержание, watch time, часы производства, расходы, выводы. Не подменять отсутствующие данные оценками; AI-симуляция непригодна вместо реальной аналитики.

## 13. Пример запроса на проверку

```yaml
task: STORY_REVIEW
world_id: "01.raketa"
story_id: "01-01"
language: ua
agent_role: critic-editor
source_files:
  - scenarious/01.raketa/stories/story-01-01/story-01-01-ua-v01.md
goal: "Найти до пяти существенных проблем сюжета и логики."
constraints:
  - "Не переписывать сценарий."
  - "Сверить канон и хронологию."
  - "Цитаты должны существовать в источнике."
output:
  format: markdown
  mode: save
  expected_files:
    - scenarious/01.raketa/stories/story-01-01/result-01-01-ua-v01.md
    - scenarious/01.raketa/stories/story-01-01/history-01-01.md
approval:
  require_before_next_stage: true
```

## 14. Расширение справочника

| Дата | Новый тип/параметр | Для какого этапа | Причина / пример | Решение автора |
|---|---|---|---|---|
| — | — | — | — | — |

Добавлять строки по мере работы. Если новое поле не определено, уточнить его смысл, а не сломать существующий формат.
