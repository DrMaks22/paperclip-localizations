# Stable и beta / Stable and beta

[Русская главная](../README.md) · [English overview](../README.en.md)

> **Stable:** [v2026.12.23.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.23.1), Paperclip v2026.1214.0, Latest. **Beta:** [v2026.12.22.1-beta.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1-beta.2), проверенный снимок master / reviewed master snapshot, Pre-release.

> Опубликованный пакет stable / Published stable package: `v2026.12.23.1` для / for Paperclip `v2026.1214.0`. [Проверки и ограничения / Checks and limitations](../verification/v2026.12.23.1.md).

Опубликованные теги и файлы, включая [v2026.9.17.1 для Paperclip v2026.916.0](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.17.1), сохраняются неизменными. Published tags and assets, including that previous stable, remain immutable. Рабочая ветка не заменяет релиз; её можно удалить только после разрешённой публикации и [проверки сохранности результата](MAINTENANCE.md#after-publication-close-completed-branches). A working branch is not a release; remove it only after an approved publication and those preservation checks.

**Compare & pull request** — уведомление GitHub о недавних изменениях в ветке, не ошибка. Не объединяйте stable с `main` ради этой плашки. This GitHub banner indicates a recent branch push, not an error; never merge stable into `main` merely to remove it.

Предыдущий stable [v2026.10.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.10.13.1) предназначен для Paperclip `v2026.1012.0`; его тег и файлы неизменны. The previous stable targets only that official version; its tag and assets are unchanged.

## Кандидат stable / Stable candidate

`v2026.12.29.1` рассчитан на официальный [Paperclip v2026.1221.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0), точный коммит `f5ed6c430eaae358e0312eaaebfc5c9ea036c9d7`. Включает локализацию баз данных, аварийной остановки, правил оплаты ИИ, меток и новых форм интеграций. [Результаты проверок](../verification/v2026.12.29.1.md).

`v2026.12.29.1` targets official Paperclip `v2026.1221.0` at the exact commit above with `pinned-en-ru`. It covers Record Databases, emergency stop, AI billing rules, labels, and new integration forms. [Verification report](../verification/v2026.12.29.1.md).

## Русский

`v2026.12.23.1` обновляет русскую локализацию для официального Paperclip v2026.1214.0; `v2026.12.22.1-beta.2` — для отдельного проверенного снимка master. Вертикальный переключатель сохранён. Более ранний stable [v2026.11.3.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1) остаётся доступен для Paperclip v2026.1023.0; более ранний beta [v2026.11.3.1-beta.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1-beta.1) — для своей основы master. Их теги и файлы неизменны. Патчи не накладываются друг на друга.

У локализации два независимых канала. Номер нашего релиза обозначает выпуск пакета перевода, а не версию самого Paperclip. Stable `v2026.12.23.1` предназначен для официального выпуска Paperclip `v2026.1214.0`. Beta `v2026.12.22.1-beta.2` обновлена для проверенного снимка master от 21 декабря 2026 года.

| | Stable | Beta |
| --- | --- | --- |
| Релиз локализации | [v2026.12.23.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.23.1) | [v2026.12.22.1-beta.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1-beta.2) |
| Основа Paperclip | [Официальный стабильный v2026.1214.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0) | Снимок master от 21 декабря 2026 года |
| Точный коммит Paperclip | `39ab339c76103f7731d7c6a9e81910985f3516a5` | `0d5688646ae9d519eff5c88e8dd3fc0f7a64e377` |
| Метка GitHub | `Latest` | `Pre-release`, не `Latest` |
| Языки | Английский и русский, профиль `pinned-en-ru` | Английский и русский; подключение новых проверенных JSON-каталогов |
| Проверки | [Отчёт stable: результаты и ограничения](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.23.1/verification/v2026.12.23.1.md) | [Отчёт beta](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1-beta.2/verification/v2026.12.22.1-beta.2.md) |

Для Paperclip `v2026.1214.0` выбирайте stable `v2026.12.23.1`. Для Paperclip `v2026.1117.0` доступен [stable v2026.11.23.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.23.1). Для Paperclip `v2026.1005.0` остаётся доступен неизменяемый [stable v2026.10.7.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.10.7.2), а для `v2026.831.1` — [stable v2026.9.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.13.1). Для отдельной тестовой сборки на указанном в таблице коммите master выбирайте beta. Перед развёртыванием проверьте выбранный канал в своей среде: ошибки возможны в обоих. Обозначение beta связано с предварительной версией Paperclip и не означает, что русский перевод выполнен хуже.

У этой официальной базы проверена установка с неизменённым lockfile и отключёнными lifecycle-скриптами. [Отчёт](../verification/v2026.12.23.1.md) отдельно описывает результаты и ограничения локализации.

На коммите Paperclip для beta файл блокировки зависимостей не соответствует настройкам рабочего пространства. Для проверки сборки файл пересоздали в изолированной копии исходников. [Отчёт beta](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1-beta.2/verification/v2026.12.22.1-beta.2.md).

Новый коммит master не становится поддерживаемым только потому, что появился на GitHub. Установщик принимает только исходники на коммите `baseCommit`, указанном в `manifest.json` выбранного релиза. Если текущий экземпляр новее или отличается от этой базы, не понижайте его версию ради локализации. Подготовьте совместимый выпуск или дождитесь его. Переход между каналами — отдельное обновление приложения с учётом базы данных, а не обычное переключение языка.

В каждом архиве находятся собственные manifest, патч, установщик, каталоги и контрольные суммы. Не смешивайте файлы stable и beta. `channels.json` помогает выбрать релиз, но совместимость проверяется по manifest именно скачанного релиза. `main` — ветка разработки beta. Ветка проверки stable сохраняет историческое имя `release/stable-2026.916.1`; оно не обозначает совместимость текущего пакета. Для установки используйте закреплённый тег и его manifest, а не изменяемую ветку.

Перевод относится к строкам интерфейса, включённым в патч. Полный перевод каждого динамического экрана не гарантируется. Пользовательский контент, ответы агентов, журналы и исходные диагностические сообщения провайдеров сохраняются на языке источника.

### Установка beta с агентом

Для stable используйте задание из [README](../README.md#установить-с-помощью-агента). Для beta:

```text
Подготовь отдельную тестовую сборку Paperclip с локализацией beta
из DrMaks22/paperclip-localizations, релиз v2026.12.22.1-beta.2.
Я выбираю предварительный канал на снимке master 0d5688646ae9d519eff5c88e8dd3fc0f7a64e377.
Мой исходный Git-репозиторий: /absolute/path/to/paperclip.
Прочитай инструкции на странице релиза и скачай ZIP и файл .zip.sha256:
https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1-beta.2
Сверь SHA-256 архива по файлу .zip.sha256. После распаковки проверь файлы
по SHA256SUMS. В manifest.json проверь kitVersion и baseCommit, а также
releaseChannel (beta), upstreamRef (master) и runtimeProfile (community-json).
Создай отдельный worktree, проверь и примени патч.
Выполни проверки сборки и интерфейса EN/RU.
Не меняй действующий экземпляр, базу данных или выбранный канал.
Сообщи результаты и ограничения. Развёртывание требует отдельного указания.
```

### Что изменилось в названиях

Первый публичный `v2026.9.12.1` был выпущен без указания beta, хотя его основой был master. Его карточка исправлена на **предварительный выпуск**, а тег и скачиваемые файлы сохранены неизменными. Это исторический выпуск, заменённый явно обозначенным `v2026.9.13.1-beta.1`; он никогда не был патчем для `v2026.831.1`.

Исторический [stable v2026.9.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.13.1) для Paperclip `v2026.831.1`, коммит `65ec059bde30d98c92165b24a30a540800dd1f6f`, сохраняет перевод и поведение интерфейса из проверенной сборки `stable ru4` от 8 сентября. В нём изменены упаковка, документация и установщик. Его [отчёт](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.9.13.1/verification/v2026.9.13.1.md) разделяет исходные проверки интерфейса и проверки упаковки. Тег и файлы этого выпуска остаются неизменными.

Исторический stable `v2026.10.7.2` предназначен для официальной базы `v2026.1005.0` на коммите `467125fafb47a8520856504fecc48d6e32055db1` и использует профиль `pinned-en-ru`. В нём исправлено доступное имя ссылки «Скачать файл»; адрес, имя и содержимое скачиваемого файла не менялись. Его [отчёт](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.10.7.2/verification/v2026.10.7.2.md), тег и файлы сохранены без изменений. В beta `v2026.9.13.1-beta.1` сохранён прежний проверенный патч master и его метаданные.

### Как выходят обновления

Stable обновляется для официальных стабильных выпусков Paperclip и исправлений перевода на соответствующей базе. Beta обновляется для выбранных и проверенных снимков master. В обоих случаях нужны отдельные проверки, неизменяемый тег и разрешение сопровождающего на публикацию. Расписание проверок не означает автоматического выпуска или установки.

Новые языки сначала добавляются в `main` через JSON-каталоги и проходят языковую и интерфейсную проверку. Текущий stable использует профиль `pinned-en-ru`: добавление JSON-каталога само по себе не подключает новый язык к интерфейсу этой версии. Для переноса в stable нужен отдельный проверенный выпуск. В beta профиль `community-json` автоматически регистрирует языки на основе проверенных каталогов.

## English

`v2026.12.23.1` updates Russian localization for official Paperclip v2026.1214.0; `v2026.12.22.1-beta.2` targets a separately reviewed master snapshot. The vertical selector is retained. Earlier [stable v2026.11.3.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1) remains available for Paperclip v2026.1023.0; earlier [beta v2026.11.3.1-beta.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.3.1-beta.1) retains its own master base. Their tags and assets remain immutable. Do not stack patches.

The two channels target different Paperclip source revisions. Our release number identifies the localization package, not the Paperclip version. Stable `v2026.12.23.1` targets the official Paperclip `v2026.1214.0` release. Beta `v2026.12.22.1-beta.2` targets the master snapshot from December 21, 2026.

- **[Stable `v2026.12.23.1`](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.23.1):** official Paperclip [`v2026.1214.0`](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0), exact commit `39ab339c76103f7731d7c6a9e81910985f3516a5`. GitHub marks this release as Latest. English/Russian UI with the `pinned-en-ru` profile. [Stable verification results and limitations](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.23.1/verification/v2026.12.23.1.md).
- **Beta `v2026.12.22.1-beta.2`:** master snapshot `0d5688646ae9d519eff5c88e8dd3fc0f7a64e377` from 2026-12-21. GitHub `Pre-release`. English/Russian UI and registration of additional reviewed JSON catalogs. [Beta verification](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1-beta.2/verification/v2026.12.22.1-beta.2.md).

Choose stable `v2026.12.23.1` for Paperclip `v2026.1214.0`. For Paperclip `v2026.1117.0`, use [stable v2026.11.23.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.11.23.1). The immutable [stable v2026.10.7.2](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.10.7.2) remains available for Paperclip `v2026.1005.0`, and [stable v2026.9.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.13.1) for `v2026.831.1`. Choose beta only for a separate test build of the pinned master snapshot. Both require validation in your deployment environment. Beta identifies the development channel, not automatically inferior translation quality. Neither channel guarantees defect-free operation or compatibility with a newer commit.

The official base passed frozen-lockfile installation with lifecycle scripts disabled. The [report](../verification/v2026.12.23.1.md) records localization verification and its limits separately.

The beta base has a mismatch between Paperclip's workspace settings and its lockfile. Build verification used a temporary regenerated lockfile in an isolated checkout. [Beta report](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.12.22.1-beta.2/verification/v2026.12.22.1-beta.2.md).

The installer accepts only its own `manifest.baseCommit`. Never downgrade a running instance to fit a patch. Switching channels is an application upgrade decision, including database compatibility; it is not merely changing the UI language. Each archive contains its own manifest, patch, installer, catalogs and checksums. Do not mix channel files. `channels.json` is a release-selection index, not an override of the downloaded manifest.

`main` tracks beta development. The stable review branch retains the historical name `release/stable-2026.916.1`; its name does not define the current package's compatibility. Install immutable release tags and check their manifests, not moving branches.

Translation covers the interface strings included in the patch; it does not guarantee complete translation of every dynamic screen. User content, agent responses, logs, and raw provider diagnostics remain in their source language.

### Install beta with an agent

Use the [README task](../README.en.md#install-with-an-agent) for stable. For beta:

```text
Prepare a separate Paperclip test build with beta localization
from DrMaks22/paperclip-localizations, release v2026.12.22.1-beta.2.
I choose the prerelease channel at master snapshot 0d5688646ae9d519eff5c88e8dd3fc0f7a64e377.
My original Git repository is at /absolute/path/to/paperclip.
Read the release instructions and download the ZIP and .zip.sha256 file:
https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.12.22.1-beta.2
Verify the archive checksum and the internal SHA256SUMS. Check kitVersion and
baseCommit in manifest.json, along with releaseChannel (beta), upstreamRef
(master), and runtimeProfile (community-json). Create a separate worktree,
check and apply the patch, then run build and EN/RU interface checks.
Do not change the running instance, database or selected channel.
Report results and limitations. Deployment requires a separate instruction.
```

### Historical release and future updates

The first public release `v2026.9.12.1` omitted a beta designation despite targeting master. Its GitHub metadata is corrected to prerelease; its tag and download bytes remain unchanged. It is superseded by the explicitly named beta release, not a stable-version patch.

The historical [stable v2026.9.13.1](https://github.com/DrMaks22/paperclip-localizations/releases/tag/v2026.9.13.1) targets Paperclip `v2026.831.1` at `65ec059bde30d98c92165b24a30a540800dd1f6f`. It preserves the stable ru4 interface and catalog bytes reviewed on 2026-09-08. Packaging, documentation and the installer were updated; historical application evidence and packaging checks are distinguished in [its report](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.9.13.1/verification/v2026.9.13.1.md). Its tag and download bytes remain unchanged.

Historical stable `v2026.10.7.2` targets the official `v2026.1005.0` base at `467125fafb47a8520856504fecc48d6e32055db1` with `pinned-en-ru`. It corrected the “Download file” link's accessible name without changing download URLs, filenames or contents. Its [report](https://github.com/DrMaks22/paperclip-localizations/blob/v2026.10.7.2/verification/v2026.10.7.2.md), tag and assets remain unchanged. Beta `v2026.9.13.1-beta.1` retains its previously verified master patch and metadata.

Stable follows official stable Paperclip releases; beta follows selected reviewed master snapshots. Both require independent release gates and maintainer approval. A weekly review does not authorize publication or deployment. New languages enter `main` through reviewed JSON catalogs. Stable's historical `pinned-en-ru` runtime does not enable another language merely from a new JSON file; a separately verified backport is needed. Beta's `community-json` profile generates registration from reviewed catalogs.

See [MAINTENANCE.md](MAINTENANCE.md) for release naming, publishing and maintenance rules.

[Подготовка публикации 16 ноября: проверки и ограничения / November 16 publication checks and limitations](../verification/2026-11-16-release-preparation.md). Отчёты кандидатов сохраняют исторические формулировки этапа проверки; факт публикации проверяйте в GitHub Releases. Candidate reports retain their dated prepublication wording; GitHub Releases records publication.
