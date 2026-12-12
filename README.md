# Сайт-визитка Minecraft-сервера

Статический сайт на Jekyll для GitHub Pages (тема `jekyll-theme-minimal`).

## Что изменить перед публикацией

В файле `_config.yml` заполните:

- `title` и `description` — название и подзаголовок в боковой панели;
- `server_address`, `mc_version`, `admin_contact` — подставляются на страницах;
- `baseurl` — `""` для сайта `username.github.io`, `"/репозиторий"` для сайта-проекта.

## Структура

| Файл | Назначение |
| --- | --- |
| `index.md` | Главная: приветствие и ссылки на разделы |
| `join.md`, `rules.md`, `world-border.md`, `commands.md`, `claims.md`, `spawn.md`, `help.md` | Разделы руководства игрока |
| `_data/nav.yml` | Порядок и названия пунктов меню |
| `_includes/nav.html` | Верхнее меню страниц |
| `assets/css/style.scss` | Небольшая доработка стилей темы |

## Публикация

1. Загрузите все файлы в корень репозитория на GitHub.
2. В Settings → Pages выберите ветку (`main`) и каталог `/ (root)`.
3. Через минуту-две сайт появится по адресу из настроек Pages.
