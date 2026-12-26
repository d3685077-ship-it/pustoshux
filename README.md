# Пустошь — онлайн-версия (PeerJS) + комплект для APK

Что сделано:
1. В `www/index.html` заменён `window.claude` на **PeerJS (WebRTC)** — лобби по коду работают в режиме «хост + гости» без собственного сервера.
2. Добавлен `www/manifest.webmanifest` для запуска как PWA.
3. В `.github/workflows/build-apk.yml` оставлен запасной вариант сборки APK через GitHub Actions.

## Самый быстрый путь до APK с онлайном
1. Залей `www/index.html` (как `index.html`) и `www/manifest.webmanifest` в корень репозитория `d3685077-ship-it/pustoshu` и убедись, что включён **GitHub Pages**.
2. Открой `https://d3685077-ship-it.github.io/pustoshu/` в браузере и проверь вход в лобби.
3. Вставь эту ссылку в любой онлайн-конвертер URL → APK (включив JavaScript и DOM Storage) и скачай APK.
