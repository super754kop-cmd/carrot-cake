# Carrot Cake — Static Site

Готов к публикации на **GitHub Pages** через GitHub Actions.

## Публикация (GitHub Actions)
1. Создай репозиторий на GitHub.
2. Залей все файлы и папки из этой директории в корень репозитория (включая `.github/workflows/pages.yml`).
3. Открой **Settings → Pages**, в **Build and deployment** выбери **Source: GitHub Actions**.
4. Сделай commit/push — сработает workflow и сайт будет доступен по адресу:
   `https://<твой-логин>.github.io/<имя-репозитория>/`.

## Локальный запуск
```bash
python -m http.server 8000
# http://localhost:8000/
```
