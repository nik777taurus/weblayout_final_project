# Blanchard — художественная галерея

Адаптивный одностраничный сайт художественной галереи по макету Figma. Финальная работа модуля «Веб-вёрстка» (Skillbox).

## Демо

[https://weblayoutfinalproject.vercel.app](https://weblayoutfinalproject.vercel.app)

## Макет

[Figma — Blanchard](https://www.figma.com/design/pHFaiCp91NIqpiyqU34U3D/Blanchard?node-id=0-1)

## Стек

- HTML5 (семантическая разметка)
- CSS3 (Flexbox, Grid, медиазапросы)
- JavaScript (ES6+, без сборки)
- Библиотеки: Swiper, Choices, SimpleBar, Accordion, Tippy.js, Just-Validate, Inputmask, Popper
- Адаптивная вёрстка под 4 разрешения: 320 / 640 / 960 / 1280

## Что реализовано

- Слайдеры: hero, галерея, события, партнёры проектов (Swiper)
- Модальное окно галереи с описанием картины
- Каталог с табами по векам и аккордеоном художников
- Кастомный select и радиокнопки (Choices)
- Тултипы в тексте проектов (Tippy.js)
- Бургер-меню, поиск по сайту, выпадающий список в шапке
- Плавный скролл по якорям
- Валидация формы обратной связи (Just-Validate + Inputmask)
- Карта контактов (Яндекс.Карты)

## Запуск локально

Откройте `index.html` в браузере или используйте Live Server.

## Примечания

- Форма обратной связи использует PHP (`mail.php` + PHPMailer) и не задеплоена на Vercel. На демо работает только клиентская валидация.
- Карта Яндекс требует API-ключ: в `index.html` замените `apikey=ваш_API-ключ` на свой.

## Автор

[nik777taurus](https://github.com/nik777taurus)
