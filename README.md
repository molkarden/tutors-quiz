# Привет от тьюторов ИПМКН: интерактив

Статический сайт-тест: один файл `index.html`, без сборки и зависимостей (шрифты подгружаются с Google Fonts).

## Деплой на GitHub Pages
1. Создай репозиторий на GitHub и загрузи в него все файлы из этой папки (включая скрытые `.github` и `.nojekyll`).
2. Открой **Settings → Pages**, в разделе **Build and deployment** выбери **Source: GitHub Actions**.
3. Сделай push в ветку `main`: workflow `Deploy to GitHub Pages` сам опубликует сайт.
   Адрес появится в Settings → Pages: `https://<логин>.github.io/<репозиторий>/`.

Без Actions: **Source → Deploy from a branch → main / (root)**.

## Что править
Всё в начале `<script>` в `index.html`:
- `QUESTIONS`: вопросы, варианты и баллы за ответы;
- `PAGES`: какие вопросы на одной странице;
- `RESULTS`: герои (тексты, цвета, картинки) и ссылка на стикеры в поле `sticker` (кнопка «Забрать стикерпак»).
