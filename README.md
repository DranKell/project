# Проекты · Пульт управления

Статический сайт-реестр объектов: 4 пульта капремонта кровли + 1 ППР (отмостка).
Файлы обезличены (подписи и ФИО заменены на прочерки).

## Вход
- Логин: `admin`
- Пароль: `admin`

## Структура
- `index.html` — главная «Проекты»: авторизация, живые превью, полный просмотр внутри страницы
- `projects/*.html` — обезличенные пульты объектов

## Публикация на GitHub Pages
1. Создайте репозиторий на github.com (например `proekty-pult`).
2. Загрузите содержимое этой папки в ветку `main`:
   ```bash
   git init -b main
   git add .
   git commit -m "Проекты: пульт"
   git remote add origin https://github.com/<ваш-логин>/proekty-pult.git
   git push -u origin main
   ```
3. В репозитории: **Settings → Pages → Source: GitHub Actions**
   (workflow `.github/workflows/pages.yml` уже в комплекте — после пуша сайт опубликуется автоматически).
4. Сайт будет доступен по адресу `https://<ваш-логин>.github.io/proekty-pult/`.
