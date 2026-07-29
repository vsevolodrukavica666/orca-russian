# Orca Russian language pack

Плагин с русским интерфейсом для [Orca](https://github.com/stablyai/orca).

## Установка

### Вариант 1 — из Git (удобнее всего)

1. Скачай или клонируй этот репозиторий (кнопка **Code** → **Download ZIP**, либо `git clone`).
2. В Orca открой **Settings** → включи **Plugins**.
3. Нажми **Install plugin** → вкладка **Git URL**.
4. Вставь адрес репозитория:

   `https://github.com/vsevolodrukavica666/orca-russian.git`

5. Установи плагин, при необходимости включи его.
6. **Appearance** → **Language** → **Русский** (`plugin:rukavica.orca-russian/ru`).

### Вариант 2 — папка для разработки

1. Склонируй или распакуй проект в любую постоянную папку на диске.
2. В Orca: **Settings** → включи **Plugins**.
3. В разделе разработки плагинов добавь полный путь к этой папке в **development plugin paths** (`devPluginPaths`).
4. **Appearance** → **Language** → **Русский**.

## Что внутри

- `orca-plugin.json` — манифест плагина
- `locales/ru.json` — переводы интерфейса

## Статус

- v1.0.0 — меню, трей, настройки языка, дашборд, браузерные ошибки, компоненты чата (частично)
- v1.1.x — полный каталог UI на базе community PR #5351 + локальные правки

Защищённые ключи Plugin* / PluginsSettingsSection намеренно отсутствуют (иначе Orca отклоняет language pack).
