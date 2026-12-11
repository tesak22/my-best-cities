# Мої 3 найкращі міста світу

Статичний багатосторінковий блог, створений у межах **лабораторної роботи 1** з дисципліни «WEB-програмування».
Сайт написано на чистому семантичному HTML (без CSS та JavaScript), версіоновано за допомогою Git і опубліковано через GitHub Pages.

**Опублікований сайт:** https://tesak22.github.io/my-best-cities/

## Обрані міста

| Місце | Місто | Сторінка | Оцінка |
|---|---|---|---|
| 1 | Київ, Україна | `city-kyiv.html` | 10 / 10 |
| 2 | Барселона, Іспанія | `city-barcelona.html` | 9.5 / 10 |
| 3 | Токіо, Японія | `city-tokyo.html` | 9 / 10 |

## Структура проєкту

```
my-best-cities/
├── index.html            головна сторінка: вступ, навігація, рейтинг
├── city-kyiv.html        сторінка міста №1
├── city-barcelona.html   сторінка міста №2
├── city-tokyo.html       сторінка міста №3
├── form.html             форма «Запропонувати місто»
├── images/
│   ├── city-kyiv.jpg
│   ├── city-barcelona.jpg
│   └── city-tokyo.jpg
└── README.md
```

## Карта сайту (sitemap)

```
                 index.html
        /        |         |        \
       ↓         ↓         ↓         ↓
 city-kyiv → city-barcelona → city-tokyo → form.html
```

- З головної сторінки можна перейти до кожного міста та до форми.
- На кожній сторінці є однакова основна навігація (`<nav>`) і посилання «На головну».
- Сторінки міст пов'язані між собою посиланнями «попереднє / наступне».
- Усі внутрішні посилання **відносні** (`city-kyiv.html`, `images/city-kyiv.jpg`), тому сайт коректно працює
  і локально, і як project site на GitHub Pages (`/my-best-cities/`).

## Що містить кожна сторінка міста

назва міста, основне зображення з `alt` і `figcaption`, коротка характеристика (`<dl>`), пояснення особистого вибору,
цікаві факти (`<ul>`), визначні місця (`<ol>`), особиста оцінка (таблиця), зовнішні посилання на Вікіпедію,
посилання на головну.

## Форма

`form.html` використовує `form`, `fieldset`, `legend`, `label`, `input` (text, email, number, month, url, radio, checkbox),
`datalist`, `select`/`option`, `textarea` та `button`. Кожен `label[for]` відповідає `input[id]`, кожне поле має `name`,
обов'язкові поля позначені `required`. Сайт статичний, тому дані нікуди не надсилаються.

## Локальний запуск

Відкрийте `index.html` у браузері або запустіть локальний сервер:

```bash
python -m http.server 8000
# http://localhost:8000
```

## Git і публікація

```bash
git init
git add .
git commit -m "Initial project structure"
git branch -M main
git remote add origin https://github.com/tesak22/my-best-cities.git
git push -u origin main
```

GitHub Pages: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.**

## Автор

Ім'я Прізвище, група ______, 2026 р.

Ілюстрації міст створено спеціально для цього проєкту.
