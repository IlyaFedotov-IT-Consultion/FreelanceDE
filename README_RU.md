# FreelanceDE — русский README

[English version](README_EN.md) | [Главная](README.md)

Практический контентный проект о фрилансе и Gewerbe в Германии. Основной формат — Markdown-статьи с изображениями, плюс HTML/DOCX-экспорты для публикации и переноса.

В проекте нет приложения и отдельного build-step: это репозиторий для статей, источников, экспортов и сопутствующих материалов.

## Быстрый старт

- Основной русский гайд: [articles/2025/freelancer-gewerbe-guide.md](articles/2025/freelancer-gewerbe-guide.md)
- Английская версия: [articles/2025/freelancer-gewerbe-guide-en.md](articles/2025/freelancer-gewerbe-guide-en.md)
- Индекс статей: [articles/README.md](articles/README.md)
- Локальный HTML-экспорт для WordPress (в `.gitignore`, обновляется через `tools/wp_publish.sh`): `blog/freelance-guide.ru.html`

## Что покрывает основной гайд

- разница между Freiberufler и Gewerbe;
- регистрация через Finanzamt, ELSTER и Gewerbeamt;
- Einkommensteuer, Umsatzsteuer, Kleinunternehmerregelung, Gewerbesteuer;
- EÜR и годовая налоговая декларация;
- формы декларации по статусам: Freiberufler, Gewerbe, Kleinunternehmer, работа по найму плюс подработка;
- счета, e-Rechnung, Reverse Charge и международные клиенты;
- банковские счета, платежные сервисы и бухгалтерский софт;
- медицинское, пенсионное и профессиональное страхование;
- контракты, Scheinselbstständigkeit, поиск клиентов и расчет ставки;
- подработка как самозанятый;
- основы freelance-визы и полезные официальные ресурсы;
- ИИ во фрилансе (Claude, Codex, GDPR/AVV, NDA, EU AI Act и учёт подписок на ИИ);
- закрытие или приостановка деятельности (Freiberufler, Gewerbe, налоги последнего года, страховки и ВНЖ).

## Актуальность

Последний релиз: `2026.Q4`. Основной гайд последний раз обновлён `20.11.2026`. Файлы остаются в каталоге `articles/2025/`, чтобы не ломать существующие ссылки, при этом содержание поддерживается актуальным на 2026 год.

Ключевые обновления 2026 года:

- **20.11.2026:** добавлена глава 11 о закрытии или приостановке деятельности (Freiberufler и Gewerbe, налоги последнего года, страховки, ВНЖ, чек-лист), перестроены заголовки глав и пересобрано оглавление в обеих версиях, почищены форматирование, ссылки, alt-описания изображений и опечатки с кириллицей в слове `Gewerbe`.
- **18.11.2026:** добавлена глава 10 об ИИ во фрилансе (Claude, Codex, GDPR, EU AI Act, Reverse Charge для подписок, реальные примеры автора), внесены юридические и налоговые уточнения со ссылками на официальные источники (§ 141 AO, правило ежемесячной Voranmeldung с 2027 года для новых бизнесов, зачёт Gewerbesteuer, KUR, НДС по автомобилю, сроки хранения, страховки, подработка), возвращены авторские примеры, русские таблицы-картинки в английской версии заменены на английские Markdown-таблицы и скриншоты, добавлены `tools/wp_export.py` и `tools/wp_publish.sh`.
- **02.05.2026:** обновлены показатели 2026 года: Grundfreibetrag, зоны Einkommensteuer, Kinderfreibetrag, лимиты Kleinunternehmerregelung, пороги Umsatzsteuer-Voranmeldung, сроки подачи годовой декларации, GKV/Pflege/Rentenversicherung/JAEG, визовые заметки и полезные ресурсы.

Подробная история изменений приведена в таблице «Список изменений» в начале каждой версии гайда.

## Важно

Материалы носят образовательный и практический характер. Это не налоговая, юридическая, бухгалтерская или миграционная консультация.

Перед подачей документов или принятием решений проверяйте актуальные требования в официальных источниках, Finanzamt, Ausländerbehörde, Krankenkasse или у квалифицированного Steuerberater.

## Структура репозитория

```text
articles/
  2025/
    freelancer-gewerbe-guide.md       русский Markdown-гайд (обновлён 2026-11-20)
    freelancer-gewerbe-guide-en.md    английский Markdown-гайд (обновлён 2026-11-20)
  assets/
    freelancer-gewerbe-guide/         изображения основного гайда (RU и EN)
  README.md                           индекс статей

tools/
  wp_export.py                        экспорт Markdown в HTML для WordPress
  wp_publish.sh                       пробный прогон и публикация в WordPress

sources/
  freelanceguide.html                 source/export copy
  freelancer_gewerbe_guide_v0.5.docx  DOCX source/export

blog/
  freelance-guide.ru.html             локальный HTML-экспорт для WordPress (в .gitignore)

podcasts/
  FreelancerDE-Podcast-*.mp4          локальные podcast/video-файлы (в .gitignore)
```

## Как обновлять материалы

Для обычных текстовых изменений:

1. Сначала обновите [articles/2025/freelancer-gewerbe-guide.md](articles/2025/freelancer-gewerbe-guide.md).
2. Если тема есть в обеих версиях, зеркально обновите [articles/2025/freelancer-gewerbe-guide-en.md](articles/2025/freelancer-gewerbe-guide-en.md).
3. Обновите changelog в начале соответствующей статьи.
4. Чтобы обновить записи в WordPress, запустите `tools/wp_publish.sh ru` или `tools/wp_publish.sh en` для пробного прогона, затем добавьте `--apply` для публикации. Скрипт сохраняет текущую запись в `.wp-backups/`, переносит старые якоря, изображения и блоки, которые есть только в WordPress, обновляет локальный `blog/freelance-guide.ru.html` для `ru` и проверяет сохранённое содержимое. URL и заголовки не меняются.
5. Файлы в [sources/](sources/) обновляйте только при сознательном обновлении source/export-версий.

Для налоговых, страховых и визовых изменений сначала сверяйтесь с официальными источниками: BMF, ELSTER, BMG, DRV, Bundesagentur für Arbeit, Make it in Germany, Berlin LEA, IHK, BZSt и актуальными текстами законов.

## Полезные проверки

```bash
# Найти старые или подозрительные значения
rg -n "2024|2025|12 096|10 096|450 евро|€450|bmf-steuerrechner.de/ekst" articles/2025 blog

# Проверить внутренние якоря HTML
node - <<'NODE'
const fs = require('fs');
const html = fs.readFileSync('blog/freelance-guide.ru.html', 'utf8');
const ids = new Set([...html.matchAll(/\bid=["']([^"']+)["']/g)].map(m => m[1]));
const hrefs = [...html.matchAll(/href=["']#([^"']+)["']/g)].map(m => m[1]);
const missing = [...new Set(hrefs.filter(h => !ids.has(h)))];
console.log({ internalLinks: hrefs.length, missing: missing.length });
if (missing.length) console.log(missing.join('\n'));
NODE

# Проверить HTML warnings
tidy -utf8 -qe blog/freelance-guide.ru.html
```

`tidy` может показывать legacy warnings из WordPress/Word HTML: missing doctype, старые generated IDs, missing image alt или nested emphasis. Проблемой считаются malformed links, broken anchors и новые структурные ошибки.

## Как внести вклад

```bash
git clone git@github.com:IlyaFedotov-IT-Consultion/FreelanceDE.git
cd FreelanceDE
git checkout -b article/<slug>
```

Дальше внесите изменения, проверьте ссылки/якоря, сделайте commit/push и откройте pull request.

## Лицензия

CC BY-NC 4.0. Использование на свой страх и риск, без гарантий.
