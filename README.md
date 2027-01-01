# converterImg

Веб-приложение на Express и Sharp: принимает изображение (например, JPEG или WebP), изменяет ширину до 800 px с сохранением пропорций и возвращает результат в формате PNG.

## Why it matters

converterImg is a small self-hosted web tool that turns an uploaded image (for example JPEG or WebP) into a PNG resized to 800 pixels wide, keeping the original proportions. It helps anyone who regularly needs images in one consistent format and size, for websites, online stores or documentation, without installing a graphics editor. It runs locally on Node.js, so images stay on your own machine and are not sent to a third-party service. You can use it from the browser or call it through a simple HTTP API, which makes it easy to plug into scripts and other tools. The project is maintained: in January 2027 version 1.1.0 added an MIT license, fixed a server startup crash and updated the documentation.

## Возможности

- Загрузка изображения через веб-интерфейс или HTTP API
- Изменение размера: ширина 800 px, высота подстраивается с сохранением пропорций
- Конвертация результата в PNG
- Отдача статической HTML-страницы из каталога `public`

## Установка и запуск

Требуется Node.js.

```bash
npm install
node server.js
```

После запуска сервер слушает порт **3000**. Откройте в браузере: [http://localhost:3000](http://localhost:3000).

На странице выберите файл изображения и нажмите «Конвертировать». Результат отображается на той же странице.

## API

### `POST /convert`

Конвертирует загруженное изображение.

- Тело запроса: `multipart/form-data`
- Поле файла: `image`
- Успешный ответ: `200` и тело с изображением PNG (`Content-Type: image/png`)
- Если файл не передан: `400` и текст `Нет изображения для конвертации`
- Если конвертация не удалась: `500` и текст `Ошибка конвертации изображения`

Пример:

```bash
curl -X POST http://localhost:3000/convert \
  -F "image=@photo.jpg" \
  --output result.png
```

Главная страница (`GET /`) отдаёт интерфейс из `public/index.html`.

## Лицензия

Проект распространяется по лицензии [MIT](LICENSE).

## История изменений

### v1.1.0

- Добавлена лицензия MIT
- Исправлен запуск сервера (устранён дублированный код в `server.js`)
- Обновлена документация
