# Paperclip Localizations

> **Кандидат beta.** Тег `v2026.12.23.1-beta.1` готовится в отдельной ветке. Для установки сейчас доступна [опубликованная beta v2026.12.22.1-beta.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1-beta.2).

**Русский** · [English](README.en.md)

> **Совместимость stable из примера установки:** пакет `v2026.12.22.1` предназначен для Paperclip `v2026.1214.0` на коммите `39ab339c76103f7731d7c6a9e81910985f3516a5`. Скачивайте готовый пакет по закреплённому тегу, а не рабочую ветку. Не применяйте старый патч к новой версии Paperclip. [Проверки и ограничения](verification/v2026.12.22.1.md). Установка патча не развёртывает приложение автоматически.

[![Проверки](https://github.com/DrMaks22/paperclip-localizations/actions/workflows/ci.yml/badge.svg)](https://github.com/DrMaks22/paperclip-localizations/actions/workflows/ci.yml) · [Stable](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1) · [Beta](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.23.1-beta.1) · [Каналы и проверки](docs/RELEASES.md)

![Paperclip Localizations — переводы интерфейса Paperclip](assets/cover.png)

Независимый проект переводов интерфейса [Paperclip](https://github.com/paperclipai/paperclip). Английский каталог содержит исходные строки, русский — их первый перевод. Репозиторий содержит каталоги, проверки и патч для конкретной ревизии Paperclip; это не официальный релиз Paperclip.

## Выбрать канал

Исправление, вошедшее в оба предыдущих выпуска, устраняет ошибку, из-за которой после перезагрузки страницы «Обзор» окно «Настройка» открывалось в организациях с задачами и без агентов. Для Paperclip `v2026.1214.0` используйте stable `v2026.12.22.1`. Для тестовой сборки на указанном снимке master используйте beta `v2026.12.23.1-beta.1`.

| Канал локализации | Совместимая версия Paperclip | Когда выбирать |
| --- | --- | --- |
| [Stable — v2026.12.22.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1) | Официальный стабильный выпуск **v2026.1214.0**, коммит `39ab339` | Для этой стабильной версии. Английский и русский интерфейс. |
| [Beta — v2026.12.23.1-beta.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.23.1-beta.1) | Проверенный снимок **master**, коммит `0d568864` | Для отдельной тестовой сборки на указанном коммите master и проверки новых языковых каталогов. |

**Stable и beta — разные патчи для разных исходников.** Beta не подходит к стабильному выпуску и не обновляется автоматически вместе с master. `Latest` в GitHub Releases относится только к stable. Номер релиза локализации не совпадает с номером Paperclip.

Для Paperclip `v2026.1023.0` остаётся доступен [stable v2026.11.3.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1). Более ранний [beta v2026.11.3.1-beta.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1-beta.1) сохраняет свою основу master `8ea2402`. Эти и более ранние выпуски неизменны. [Stable v2026.10.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.10.13.1) доступен для Paperclip `v2026.1012.0`. Опубликованный [stable v2026.10.7.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.10.7.2) остаётся доступен для Paperclip `v2026.1005.0`, [stable v2026.9.17.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.17.1) — для `v2026.916.0`, а [stable v2026.9.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.13.1) — для `v2026.831.1`. Их теги и файлы неизменны. Результаты и ограничения проверок нового пакета приведены в [отчёте v2026.12.22.1](verification/v2026.12.22.1.md).

В ветке `main` ведётся разработка beta. Для установки скачивайте выбранный **релиз**, а не текущую ветку. Полные коммиты, различия и результаты проверок приведены в [описании каналов](docs/RELEASES.md); сведения о каналах в формате JSON доступны в [`channels.json`](channels.json).

## Установить с помощью агента

Скопируйте задание в **Codex, Claude Code или OpenCode**. Замените путь на свой; остальные условия установки описаны в документации указанного релиза.

```text
Установи локализацию Paperclip из DrMaks22/paperclip-localizations,
стабильный релиз v2026.12.22.1 для Paperclip v2026.1214.0.
Мой исходный Git-репозиторий Paperclip: /absolute/path/to/paperclip.
Скачай ZIP и файл .zip.sha256 с этой страницы:
https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1
Порядок работы описан в инструкции из тега:
https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1/docs/AGENT-INSTALL.md
Сверь SHA-256 архива по файлу .zip.sha256. После распаковки проверь файлы
по SHA256SUMS. В manifest.json сверь kitVersion и baseCommit с версией релиза
и коммитом 39ab339c76103f7731d7c6a9e81910985f3516a5. Проверь releaseChannel
(stable), upstreamRef (v2026.1214.0) и runtimeProfile (pinned-en-ru).
Создай отдельный worktree на baseCommit. Из каталога пакета запусти установщик
сначала с --check, затем с --apply. Проверь сборку и сообщи результат.
Развёртывание действующего экземпляра требует отдельного указания.
```

Это обычное задание для агента, а не специальная команда продукта. Для beta используйте [отдельное задание](docs/RELEASES.md#установка-beta-с-агентом). Агент не должен самостоятельно менять выбранный канал или понижать версию работающего экземпляра. [Инструкция для агента](docs/AGENT-INSTALL.md) также описывает, как работать с уже установленным Paperclip.

## Установить вручную

Понадобятся **Node.js 24**, Git и исходный репозиторий Paperclip. Скачайте закреплённый релиз локализации в отдельный каталог. Выберите [инструкцию для stable](docs/INSTALL.ru.md#получить-и-проверить-релиз) или [инструкцию для beta](docs/INSTALL.ru.md#скачать-архив-beta). Основные команды из каталога локализации:

```bash
node apply.mjs --repo /absolute/path/to/paperclip-localized --check &&
node apply.mjs --repo /absolute/path/to/paperclip-localized --apply
```

Целевой worktree должен быть чистым и точно соответствовать `baseCommit` из `manifest.json` скачанного пакета. Установщик работает без сети: он проверяет и изменяет исходники. Установку зависимостей, работу с базой данных, запуск и развёртывание выполняйте в привычном порядке.

Условия сборки, результаты проверок и ограничения описаны в [отчёте stable](verification/v2026.12.22.1.md) и [отчёте beta](verification/v2026.12.23.1-beta.1.md).

Попытка повторно применить патч или выполнить `--check` после его применения завершится отказом. Для проверки установленного патча используйте `--reverse --check`; для снятия — `--reverse --apply`. Подробности и порядок обновления — в [инструкции](docs/INSTALL.ru.md#обновление-и-снятие-патча).

## Совместимость и границы перевода

Поддерживаемая ревизия указана в `manifest.json` выбранного релиза. Сверьте [манифест stable](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1/manifest.json) или [манифест beta](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.23.1-beta.1/manifest.json). Для обновления работающего экземпляра сначала подготовьте резервную копию и отдельную сборку. Не понижайте его версию ради применения патча.

Перевод охватывает включённые в релиз каталоги и проверенные изменения интерфейса. Наличие перевода в каталоге само по себе не доказывает, что любой динамический экран полностью переведён. Пользовательский контент, ответы агентов, журналы и исходные диагностические сообщения провайдеров могут оставаться на языке источника.

Если Paperclip установлен глобально через npm или запущен из готового Docker-образа, этот патч нельзя просто применить к установленному пакету или контейнеру. Нужна совместимая сборка из исходников; [варианты установки](docs/INSTALL.ru.md#уже-работающий-paperclip) описаны отдельно.

## Добавить язык или исправить перевод

Исправления и новые языки принимаются через пул-реквесты в `main`. Для нового языка создайте файл `locales/<BCP47>.json`, например `locales/de.json`, на основе [`locales/en.json`](locales/en.json) и добавьте перевод, сохранив вложенную структуру. В beta название языка на его собственном языке определяется средствами проекта; вручную менять переключатель языка не нужно. Stable использует профиль `pinned-en-ru` с английским и русским языками; перенос новых языков в stable требует отдельного проверенного выпуска.

Перед слиянием проверьте ключи, подстановки, формы множественного числа и разметку. Отдельно проверьте естественность перевода и его точность по отношению к английскому тексту, а также просмотрите основные экраны. Для языков с письмом справа налево требуется отдельная визуальная проверка. Полный порядок — в [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
npm test
npm run validate
```

Для сообщения об ошибке используйте [шаблон проблемы с переводом](https://github.com/DrMaks22/paperclip-localizations/issues/new?template=translation.yml) или [шаблон проблемы с установкой](https://github.com/DrMaks22/paperclip-localizations/issues/new?template=installation.yml).

## Обновления и происхождение

По понедельникам GitHub проверяет отдельно новый стабильный выпуск Paperclip и изменения master, а агент Codex готовит необходимые обновления перевода и патча в отдельных ветках для соответствующих каналов. Еженедельное задание Codex настроено на 10:00 по Москве. Слияние, публикация любого релиза и развёртывание требуют отдельного одобрения сопровождающего. Расписание, ограничения автоматизации и проверки перед выпуском описаны в [регламенте сопровождения](docs/MAINTENANCE.md).

Проект развивает работу, представленную в [upstream PR #11125](https://github.com/paperclipai/paperclip/pull/11125). Над ней работал Evyatar Bluzer ([@bluzername](https://github.com/bluzername)); пул-реквест первоначально отправил [@convergentaru](https://github.com/convergentaru). Дальнейшие изменения предложены для upstream в [пул-реквесте #12989](https://github.com/paperclipai/paperclip/pull/12989); пользоваться этим независимым репозиторием можно независимо от того, примут ли пул-реквест. Сопровождение — [@DrMaks22](https://github.com/DrMaks22). Вклад исходных авторов и записи `Co-authored-by` сохраняются; проверка агентом не обозначается как проверка человеком.

Лицензия — [MIT](LICENSE); атрибуция Paperclip и авторов исходной локализации сохраняется.

## Документация

- [Установка](docs/INSTALL.ru.md) · [Installation in English](docs/INSTALL.en.md)
- [Инструкция для Codex, Claude Code и OpenCode](docs/AGENT-INSTALL.md)
- [Участие в проекте](CONTRIBUTING.md)
- [Сопровождение и выпуск релизов](docs/MAINTENANCE.md)
- [Stable и beta: совместимость и выбор релиза](docs/RELEASES.md)
- [Правила для участников и агентов](AGENTS.md)

- [Подготовка релиза и повторные проверки упаковки](verification/2026-11-03-release-preparation.md)

[Подготовка публикации 16 ноября: проверки и ограничения / November 16 publication checks and limitations](verification/2026-11-16-release-preparation.md). Отчёты кандидатов сохраняют исторические формулировки этапа проверки; факт публикации проверяйте в GitHub Releases. Candidate reports retain their dated prepublication wording; GitHub Releases records publication.
