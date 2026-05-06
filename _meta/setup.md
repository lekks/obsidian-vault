# Технический сетап

Этот файл — инструкция по поднятию окружения с нуля на новой машине, и описание принятых технических решений.

## Стек

- **Формат:** plain Markdown + YAML frontmatter
- **Версионирование и синхронизация:** git, приватный репозиторий на GitHub
- **Редактор десктоп:** Obsidian (Linux)
- **Редактор мобильный:** Obsidian (Android)
- **Синхронизация:** плагин Obsidian Git на обоих устройствах (автокоммит + автопуш)

## Принятые решения и почему

| Решение | Почему |
|---|---|
| Plain Markdown, не Notion / Logseq DB / SaaS | Пережить смену любого инструмента и LLM. Открывается чем угодно через 30 лет. |
| Git, не Obsidian Sync / Yandex.Disk / Google Drive | Open standard, не lock-in. Стабильнее облачных папок на мобильном. |
| Приватный GitHub | Бесплатно, надёжно, удобно для Obsidian Git на Android. |
| `.gitignore` исключает `.obsidian/workspace*.json` | Состояние UI у каждого устройства своё; не порождать конфликты. |
| Никаких Dataview-запросов / Templater-логики в файлах | Это plugin lock-in. Шаблоны — статичный текст. |

## Поднятие на новой машине (Linux desktop)

> Секции «Поднятие…» предполагают, что репо уже опубликован на GitHub. Если только начинаешь — сначала создай приватный репо на github.com, добавь remote (`git remote add origin <url>`) и сделай первый push (`git push -u origin main`).

1. Установить Obsidian (Flatpak / AppImage / .deb).
2. Установить git (если ещё нет).
3. `git clone <url-репо> ~/Documents/Obsidian` (или другая удобная папка).
4. Открыть Obsidian → «Open folder as vault» → выбрать папку клона.
5. Settings → Community plugins → выключить Restricted mode → Browse → найти **Obsidian Git** → Install + Enable.
6. Настройки Obsidian Git:
   - Vault backup interval: `15` минут (или по вкусу)
   - Auto pull interval: `15` минут
   - Auto pull on startup: вкл
   - Commit message: оставить дефолт, либо свой шаблон
7. Проверить identity: `git -C ~/Documents/Obsidian config user.email` — должно быть личное.

## Поднятие на новом Android-устройстве

1. Установить Obsidian из Google Play.
2. На стартовом экране: «Create new vault» → нет; «Open folder as vault» — обычно нужно сперва иметь папку. Удобнее:
   - Установить плагин **Obsidian Git** (потребуется создать пустой vault временно, поставить плагин из Community plugins, потом склонировать в него — либо использовать вариант ниже).
   - Альтернатива: через Termux склонировать репо в `/sdcard/Obsidian-vault`, затем в Obsidian «Open folder as vault» указать на эту папку.
3. В Obsidian Git настроить те же интервалы что и на десктопе.
4. Авторизация: см. секцию «Аутентификация GitHub» ниже.

## Аутентификация GitHub

Два пути.

### SSH (предпочтительно для десктопа)

- Создать SSH-ключ: `ssh-keygen -t ed25519 -C "lekks@yandex.ru"`.
- Добавить публичный ключ в GitHub: Settings → SSH and GPG keys → New SSH key.
- Remote-URL вида `git@github.com:USER/repo.git`.

### HTTPS + Personal Access Token (нужен для Android)

Плагин Obsidian Git на Android работает по HTTPS и требует токен.

- GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic).
- Scope: `repo` (приватные репо).
- Срок: на свой вкус (можно 1 год, потом перевыпустить).
- Сохранить токен в надёжном месте — GitHub покажет его один раз.
- В плагине Obsidian Git на Android: Username = логин GitHub, Password = токен.

## Бэкапы

- GitHub держит репо — это уже бэкап.
- Дополнительно: периодически `git bundle create vault.bundle --all` и копия на внешний носитель — **полный** офлайн-снимок включая всю историю. Раз в полгода-год достаточно.

## Что делать если git конфликт на мобильном

Плагин Obsidian Git показывает уведомление. Открыть конфликтный файл, разрешить руками (маркеры `<<<<<<<` `=======` `>>>>>>>`) — затем плагин докоммитит. Конфликты редкие при автопуше каждые 15 минут.

## История важных решений

- **2026-05-06** — выбран стек: Markdown + git + GitHub + Obsidian Git plugin. Метод PARA + Zettel-зона.
