# Audio manifest 01-01 / ru / v04

- Source story (exact path + version): scenarious/01.raketa/stories/story-01-01/story-01-01-ru-v04.md
  - SHA-256: 2adec7a93b40f5b7cce1c5176811ff430e0794d0a92ec711fb4677846ebe299a
- Author approval event: **НЕТ** — статус источника DRAFT, событие APPROVE в history-01-01.md отсутствует
- Audio revision: не назначена — ожидает выбора движка и разрешения SAMPLE
- Provider/model or human narrator: не определён (allow_external_tts: false, budget_limit_usd: 0)
- Voice ID / rights: не определён
- Pronunciation glossary: scenarious/01.raketa/world/glossary.md
- Parameters (tempo, pauses, sample rate, format): 125–140 слов/мин без тире; WAV PCM; sample rate и bit depth — по движку; параметры паузы см. direction.md
- Budget limit / actual cost: 0 USD / 0 USD
- Status: PLANNED

| Scene | Narration file | Audio file | Duration est. (мин) | Слов (без тире) | Символов | Revision | Note |
|---|---|---|---|---|---|---|---|
| S01 | prep-v04/S01.txt | — | 3.9–4.4 | 551 | 3572 | — | Открывающая сцена; начало sample.txt |
| S02 | prep-v04/S02.txt | — | 3.1–3.5 | 437 | 2762 | — | |
| S03 | prep-v04/S03.txt | — | 2.4–2.7 | 338 | 2103 | — | |
| S04 | prep-v04/S04.txt | — | 1.7–1.9 | 243 | 1516 | — | |
| S05 | prep-v04/S05.txt | — | 1.6–1.8 | 230 | 1457 | — | Первое использование имени «Пол» |
| S06 | prep-v04/S06.txt | — | 1.5–1.7 | 204 | 1286 | — | |
| S07 | prep-v04/S07.txt | — | 2.9–3.3 | 404 | 2389 | — | Появление Элис |
| S08 | prep-v04/S08.txt | — | 3.4–3.8 | 465 | 2863 | — | Восьмая капсула |
| S09 | prep-v04/S09.txt | — | 2.5–2.8 | 346 | 2111 | — | Имена из шкафа |
| S10 | prep-v04/S10.txt | — | 1.5–1.7 | 208 | 1377 | — | |
| S11 | prep-v04/S11.txt | — | 1.8–2.0 | 249 | 1516 | — | Личный архив |
| S12 | prep-v04/S12.txt | — | 7.9–8.8 | 1092 | 6607 | — | Финальная сцена; домашнее видео + запись |

**Итого: 4637 слов без тире / 4819 токенов / 29559 символов**
**Оценка длительности полного рассказа: 33–38 минут при 125–140 слов/мин**

---

## Пробный фрагмент

- Файл: prep-v04/sample.txt
- Диапазон: начало S01 — «Двести тридцать девять.» … «Невесомость.»
- Слов без тире: 198 (~1,4–1,6 мин)
- Аудиофайл пробы: не создан — ожидает выбора движка

---

Master file: не создан
Transcription/subtitles: не создан
Rights/source links: —

---

## Несоответствие в счётчике слов

Промпт (prompt08.md) указывает «около 4 636 слов» — соответствует подсчёту без диалоговых тире (4637 слов).
Журнал history-01-01.md (E006) приводит «4591 слов без заголовков» — разница 46 слов; вероятно, иной метод подсчёта ChatGPT.
Текущий подсчёт (Python split, исключая символ —) принят как рабочий.