# FreelanceDE

Practical long-form guides about freelancing, Gewerbe, taxes, accounting, insurance, contracts, visas, and working independently in Germany.

Практические подробные гайды о фрилансе, Gewerbe, налогах, бухгалтерии, страховках, контрактах, визах и самостоятельной работе в Германии.

## Choose Language / Выберите язык

- [English README](README_EN.md)
- [Русский README](README_RU.md)

## Main Guides / Основные гайды

- RU: [articles/2025/freelancer-gewerbe-guide.md](articles/2025/freelancer-gewerbe-guide.md)
- EN: [articles/2025/freelancer-gewerbe-guide-en.md](articles/2025/freelancer-gewerbe-guide-en.md)
- Article index / Индекс статей: [articles/README.md](articles/README.md)

## Current Status / Актуальность

Latest release: `2026.Q4`. The main freelancer/Gewerbe guide was last updated on `20.11.2026` (kept under `articles/2025/` to preserve existing links). Recent 2026 updates cover 2026 tax, insurance, filing-deadline, and visa figures, targeted legal and tax corrections with official sources, restored examples, Chapter 10 on AI in freelancing (Claude, Codex, GDPR, EU AI Act), Chapter 11 on closing or pausing a business, restructured headings and TOC, English tables and screenshots, and WordPress publishing tools.

Последний релиз: `2026.Q4`. Основной гайд по фрилансу и Gewerbe последний раз обновлён `20.11.2026` (файлы остаются в `articles/2025/`, чтобы не ломать существующие ссылки). Обновления 2026 года включают актуальные на 2026 год цифры по налогам, страховкам, срокам деклараций и визам, юридические и налоговые уточнения со ссылками на официальные источники, возвращённые примеры, главу 10 об ИИ во фрилансе (Claude, Codex, GDPR, EU AI Act), главу 11 о закрытии или приостановке деятельности, обновлённую структуру заголовков и оглавления, английские таблицы и скриншоты, а также инструменты публикации в WordPress.

This content is educational and practical, but it is not tax, legal, accounting, or immigration advice. Always verify current requirements with official sources, Finanzamt, Ausländerbehörde, Krankenkasse, or a qualified Steuerberater.

Материалы носят образовательный и практический характер, но не являются налоговой, юридической, бухгалтерской или миграционной консультацией. Проверяйте актуальные требования в официальных источниках, Finanzamt, Ausländerbehörde, Krankenkasse или у Steuerberater.

## Repository Layout / Структура

```text
articles/
  2025/
    freelancer-gewerbe-guide.md       Russian Markdown guide (updated 2026-11-20)
    freelancer-gewerbe-guide-en.md    English Markdown guide (updated 2026-11-20)
  assets/
    freelancer-gewerbe-guide/         Images used by the guide (RU & EN)
  README.md                           Article index

tools/
  wp_export.py                        Markdown-to-WordPress HTML exporter
  wp_publish.sh                       Dry-run / publish wrapper for WordPress

sources/
  freelanceguide.html                 Source/export copy
  freelancer_gewerbe_guide_v0.5.docx  DOCX source/export

blog/
  freelance-guide.ru.html             Local WordPress HTML export (gitignored)

podcasts/
  FreelancerDE-Podcast-*.mp4          Local related podcast/video files (gitignored)
```

## Editing Rule / Правило обновления

Update Markdown first, then mirror the change in the second language, and update HTML only when the public/blog version must match.

Сначала обновляйте Markdown, затем зеркальте изменение во втором языке, и только потом обновляйте HTML, если публичная/blog-версия должна совпадать.

More details:

- [English README](README_EN.md)
- [Русский README](README_RU.md)

## License / Лицензия

CC BY-NC 4.0. Use at your own risk; no warranty.

CC BY-NC 4.0. Использование на свой страх и риск, без гарантий.
