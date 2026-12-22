# Russian-language examples

The examples use fictional facts. The report language, content language, market and engines can vary independently. Use the [scope rules](../SKILL.md#choose-the-scope) for each request.

## Russian copy for Dubai with an English report

**Request.** “Audit this Russian landing page for Dubai and explain your changes in English. We serve Dubai Marina only. Same-day service requires a booking by noon local time and dispatcher confirmation. The page says «Выезд сегодня по всему Дубаю».”

**Example response**

Correct the coverage promise before publication. The existing text invites bookings from districts the service cannot reach. Google is the assumed search engine for this Dubai page.

> Выезд мастера сегодня возможен в районе Dubai Marina. Оставьте заявку до 12:00 по времени Дубая. Диспетчер подтвердит, сможет ли мастер приехать сегодня.

Reader risk is 3/3. For searches about same-day visits in Dubai Marina, both query fit and page quality improve substantially. Google ranking potential for those queries is high with medium confidence, based on the importance of eligibility to the task. The effect on citywide queries is unknown. Check that the area, cutoff and confirmation appear before the booking action. [Google on useful answers](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)

## Russian category for Russia

**Запрос.** «Оцени подборку для Москвы по запросу “стиральные машины до 45 см включительно”. Из 20 товаров подходят шесть, все внизу. Глубина измерена с учётом дверцы».

**Пример ответа**

Вынесите шесть подходящих моделей в начало подборки. Остальные покажите отдельно как более глубокие альтернативы. Заголовок — «Стиральные машины глубиной до 45 см включительно с учётом дверцы».

Риск для читателя — 2 из 3. Соответствие запросу улучшится существенно, качество страницы — умеренно. Проверьте, что модель ровно 45 см проходит фильтр, а модель 45,1 см остаётся за пределами основной подборки.

- **Google.** Потенциал роста средний, уверенность низкая. Подборка станет полезнее. Влияние одной сортировки на позицию неизвестно. [Рекомендации Google](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- **Яндекс.** Потенциал роста высокий, уверенность средняя. В справке есть прямой пример с подходящими товарами, до которых приходится долго листать. [ЭПОС](https://yandex.ru/support/webmaster/ru/epos)

## An explicit single-engine request

**Запрос.** «Только Google. Сервис требует ещё пять повторов “фильтр R22” в карточке российского магазина. Модель и совместимость уже понятны. Насколько это важно?»

**Пример ответа**

Приоритет для читателя — 0 из 3. Соответствие запросу и качество страницы останутся прежними. Самостоятельного роста в Google от пяти повторов не ожидаю, уверенность низкая. Сохраните точное обозначение там, где оно помогает проверить модель. [Руководство Google](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

## A misleading snippet

**Запрос.** «В выдаче Яндекса вижу “бесплатная доставка” из description. На странице и в заказе указано 500 ₽. Бесплатная доставка определяет выбор. Оцени только Яндекс».

**Пример ответа**

Замените обещание в description на «Стоимость доставки — 500 ₽». Риск для читателя — 3 из 3. Видимый текст уже верен, его соответствие запросу и качество не изменятся. Эффект на позицию Яндекса неизвестен. Для исправления обещания в сниппете потенциал высокий, если поисковик снова возьмёт текст из description. После переобхода проверьте тот же запрос в том же регионе. Кликабельность может снизиться. [Описания в Яндексе](https://yandex.ru/support/webmaster/ru/indexing-options/description)
