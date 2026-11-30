# Star_Raiting: виджет оценки звёздами

Небольшая страница на чистом HTML, CSS и JavaScript: пользователь ставит оценку от 1 до 5, а при низкой оценке может написать, что улучшить. Сделана 3 февраля 2023 года (по датам коммитов), автор: Олег ([Oleg4311](https://github.com/Oleg4311)), full-stack разработчик.

**Демо (GitHub Pages):** https://oleg4311.github.io/star-rating-widget/

![Виджет после оценки и комментария](docs/screenshot.png)

*Снимок локально запущенной страницы, комментарий введён для примера.*

## Что работает

- Выбор оценки от 1 до 5; после выбора оценку изменить нельзя.
- При оценке 1–3 появляется поле комментария и кнопка «Ввести».
- Оценка и комментарий сохраняются в `localStorage` и восстанавливаются после перезагрузки.

## Запуск

Сборка не нужна: откройте `index.html` в браузере или поднимите любой статический сервер:

```bash
python -m http.server 8000
```

Линтер (ESLint, конфиг airbnb-base):

```bash
npm ci
npx eslint app.js
```

В Windows с `core.autocrlf=true` правило `linebreak-style` сообщит о переводах строк CRLF.

## Ограничения

- Серверной части нет: оценка остаётся только в браузере пользователя и никуда не отправляется.
- Сбросить оценку можно только очисткой `localStorage`.
- Звёзды нельзя выбрать с клавиатуры: radio-кнопки скрыты через `display: none`.
- Пустой комментарий тоже сохраняется.
- Автоматических тестов нет.

## Что поправлено позже

В 2026 году с помощью Claude Code: клик мимо звёзд больше не записывает оценку `undefined` и не вызывает ошибку при следующей загрузке; оценка и комментарий выводятся как текст, а не как HTML; указан язык страницы и заголовок вкладки; добавлено это описание. Исходное состояние отмечено тегом `original`.

## English

A small vanilla HTML/CSS/JS star rating widget (February 2023). Ratings of 1–3 reveal a comment field; the rating and comment are kept in `localStorage` only, there is no backend. No build step: open `index.html`. Known limitations: no reset, no keyboard selection, no automated tests. Small fixes and this README were added in 2026 with Claude Code; the original state is tagged `original`.
