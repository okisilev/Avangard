План улучшения лендинга The Avangard club
Цель и критерии успеха
Привести статический лендинг «The Avangard club» к продакшн-состоянию: заявки с форм реально доходят до владельца, страница быстро грузится (особенно мобильные), интерфейс доступен и корректен, SEO-разметка указывает на боевой домен theavangardclub.ru.

Критерии готовности:

Тестовая заявка с обеих форм доходит до Telegram-чата владельца; при сбое сети формы показывают ошибку и сохраняют ввод.
Hero-видео весит ≤ 8 МБ, на мобильном показывается poster до старта; Lighthouse Mobile Performance ≥ 80 на throttled 4G.
Нет emoji-иконок, мёртвых ссылок (#testimonials, href="#"), плейсхолдеров picsum и «ваш-домен.ru».
Keyboard-only навигация работает (виден focus, модалка с focus-trap), формы have labels/autocomplete/inline-ошибки.
snake.html удалён, Readme переписан, неиспользуемые видео убраны из репозитория.
Технический стек не меняется: чистые HTML/CSS/JS, без сборщиков и фреймворков.

Этап 1. Доставка заявок через Telegram-бот (критично для бизнеса)
Файлы: js/script.js (или новый js/leads.js, подключаемый из index.html), обе формы в index.html.

Настройка (делает владелец): @BotFather → токен бота; создать группу/канал и узнать chat_id (через @username канала или getUpdates).
Общая функция sendLead({name, phone, email, messenger, source, page}):
fetch POST 
https://api.telegram.org/bot<TOKEN>/sendMessage
, Content-Type: application/json, текст: имя, телефон, email, выбранный мессенджер, источник (форма контактов / модалка / карточка тура), страница, timestamp (Москва).
Токен лежит в клиентском JS — публично доступен. Компенсирующие меры: скрытый honeypot-элемент (если заполнен — молчаreject), проверка «форма отправлена менее чем через 3 секунды после загрузки → reject», нормализация телефона до +7XXXXXXXXXX. В Readme зафиксировать риск и рекомендацию по лимитам бота.
Подключение форм:
#contactForm (index.html): заменить заглушку на реальную отправку. Состояния: отправка (disabled + «Отправляем…»), успех (сообщение в #formNote, форма очищается), ошибка сети (inline-ошибка, ввод сохраняется, кнопка разблокируется — по правилу «не сбрасывать форму при ошибке»).
#modalForm: заменить alert(...) на инлайн-статус в модалке; после успеха — автозакрытие через 1.5 с.
Валидация: телефон — 10 цифр после +7; email — простой regex; ошибки инлайн (aria-invalid, текст под полем), ошибка снимается при исправлении значения (правило «Clear Errors After Correction»).
Маска телефона применяется к обоим input[type="tel"] (сейчас маской покрыт только первый) — переписать на единый обработчик по классу.
Этап 2. Производительность и медиа
Hero-видео (главная проблема — 59 МБ):
Перекодировать video/main_compress.mp4: 1080p, H.264, CRF 26–28, audio удалить, target ≤ 8 МБ (ffmpeg: -vf scale=1920:-2 -an -movflags +faststart).
Extract poster-кадр → img/hero-poster.webp (~100–200 КБ), добавить poster= и preload="metadata" в <video>.
При prefers-reduced-motion видео не автоплэйится (показываем poster).
Убрать из репозитория неиспользуемые медиа: video/IMG_6272.MOV, video/Img 6272.mp4, video/Img_1080.mp4 (git rm --cached + удалить файлы; подтвердить у владельца). Добавить .gitignore с правилом для видео >10 МБ.
Плейсхолдеры picsum: 4 карточки туров (Байкал, Япония, Исландия, Камчатка) и fallback-hero используют picsum.photos. Контентная зависимость: запросить у владельца реальные фото; до этого — локальные нейтральные заглушки (градиент + название тура), никаких внешних запросов на чужой домен.
Изображения: переименовать кирилличные файлы в ASCII (Байкал.jfif → baikal.jpg, Баня.jfif → banya.jpg), обновить ссылки в js/script.js и Schema.org; добавить width/height атрибуты карточкам и hero (против CLS); карточки — фиксированный aspect-ratio в CSS.
JS-гигиена и скролл:
Удалить мёртвый код: секция 3 (burger/nav — нет в DOM), секция 8 (widgetBurger), секция 4 (animateStats — нет секции .stats), дубль initStackingCards (секция 10) и дубль resize-листенера.
Скролл-листенеры: { passive: true } + rAF-троттлинг для header и stack-эффекта.
Курсы валют: распараллелить CBR и BTC-запросы (Promise.allSettled, не последовательно); для BTC — цепочка fallback: Binance public API (/api/v3/ticker/price?symbol=BTCRUB) → Coinbase v2 → «— ₽»; кэш в sessionStorage (TTL 10 мин); обновление только при видимой вкладке (document.visibilityState).
Этап 3. UX, доступность, визуал
Иконки: все emoji-иконки (преимущества 👥🏰🔑✨✈️🔒, контакты 📞✉️📍, флаги 🇷🇺🇬🇧🇨🇳) заменить на inline SVG одного стиля (линейные, stroke 2px, 20–24px; как уже есть в шапке/соцсетях). Флаги — текстовые коды RU/EN/ZH (Windows не рендерит флаги).
Контраст: восстановить .hero__overlay (сейчас закомменчен — белый текст на видео без скримма); --color-dusty-blue (#8BA4BE) для текста на белом не проходит 4.5:1 — завести токен --color-dusty-blue-text (≈ #56718C) для .section-label и ссылок, оставить пыльно-голубой только для декора/бордеров.
Карточки туров: сейчас cursor: pointer, но клик ничего не делает. Решить: клик по карточке открывает модалку бронирования с подстановкой названия тура (Заявка: «Кавказ на Harley-Davidson»). Добавить видимый :focus-visible стиль, карточка — <a>/button-семантика или tabindex+Enter/Space.
Формы: labels (можно visually-hidden), autocomplete="name|tel|email", инлайн-ошибки с aria-describedby, состояние disabled при отправке, honeypot (из этапа 1).
Модалка: role="dialog", aria-modal="true", aria-labelledby; focus-trap по Tab; возврат фокуса на кнопку-триггер при закрытии; блокировка скролла на iOS через position: fixed + scroll-position save; кнопка закрытия 40→44 px, aria-label.
Выпадающие меню: aria-expanded на кнопках бургера и глобуса; focus-trap для контактного меню (оно на весь экран); safe-area: padding: env(safe-area-inset-*) для .contact-dropdown, шапки и футера.
Тапчапади: все интерактивные элементы ≥ 44×44 (modal-close, contact-close, social-icon уже 44).
prefers-reduced-motion: отключить zoomSlow, scroll-reveal (элементы сразу видимы), stacking-анимации, видео-autoplay.
Косметика: вынести inline-стили из HTML (padding-bottom: 20px, position:static; transform:none у футер-логотипа) в CSS-классы; хардкод hex (#2c3034, #5E1219, #122a1e и т.п.) свести к токенам в :root.
Этап 4. SEO и метаданные (домен theavangardclub.ru)
Заменить «ваш-домен.ru» → 
https://theavangardclub.ru
 во всём Schema.org (@graph), добавить canonical.
<head> index.html: meta description (≤ 160 зн.), Open Graph (og:title/description/image/type/locale ru_RU + twitter:card), theme-color, favicon (сгенерировать простой монограммный «A» в фирменной палитре; logo.png для Schema — спросить владельца, временно использовать halokopter.webp), apple-touch-icon.
robots.txt + sitemap.xml (index, privacy-policy, data-transfer-terms).
Legal-страницы: meta description, ссылка «← На главную», проверить актуальность реквизитов туроператора.
Удалить snake.html (не относится к проекту, не в git) — подтвердить.
Social-ссылки: у Instagram/TikTok убрать мусорные query-параметры; у MAX/WeChat href="#" — заполнить или скрыть иконки.
Этап 5. Репозиторий и документация
Переписать Readme.md: убрать служебный текст («Готово. Ниже — …») и хвост с HEX; описать стек, структуру, настройку бота (где хранится токен, как получить chat_id), деплой, авторские права.
.gitignore: *.MOV, крупные видео, мусор ОС.
Коммиты по этапам, отдельный коммит на удаление медиа.
Явные допущения
Токен бота и chat_id предоставляет владелец после создания бота (без них этап 1 заканчивается кодом с плейсхолдером).
Реальные фото для 4 туров-плейсхолдеров предоставит владелец; до этого — локальные заглушки.
Домен theavangardclub.ru будет指向 этот хостинг; DNS/хостинг/SSL — вне объёма.
Favicon-монограмма — генерируется простой SVG→PNG; если будет логотип — заменим.
Переключатель языка полностью скрывается из шапки (решение владельца); код меню языка оставляем в JS закомментированным/мёртвым кодом удаляем.
кирилличные имена файлов переименовываем (ломает только старые закладки/кэш).
Проверка приёмки
 Тестовые заявки с форм → сообщение в Telegram (тест: успех, сеть off, honeypot).
 Lighthouse Mobile ≥ 80 Performance; hero-видео ≤ 8 МБ в Network.
 Keyboard-only проход:focus виден везде, модалка не отпускает фокус, Escape закрывает всё.
 375px: стек-карточки работают, шапка не перекрывает, safe-area учтён; нет горизонтального скролла.
 prefers-reduced-motion: видео-стоп, анимации выключены.
 0 console errors; нет picsum/placeholder-ссылок; Schema валиден (Rich Results Test).
 Контраст текста: .section-label и hero-текст проходят 4.5:1.