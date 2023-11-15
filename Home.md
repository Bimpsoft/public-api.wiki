## Інтерактивна документація OpenAPI3
Тут можна знайти перелік роутів та їх схеми: https://app.bimpsoft.com/docs.

## Механізм авторизації
Авторизація реалізована шляхом додавання [JWT](https://jwt.io/introduction) токену до `access-token` заголовку запиту. Існує 2 види `access-token`: базовий та з даними про компанію. Базовий отримується через роут [auth/api-login](https://app.bimpsoft.com/docs/static/index.html#/auth/post_org2_auth_api_login), параметрами якого є пошта та пароль користувача BIMP, тому необхідно зареєструвати окремого користувача спеціально для API. За допомогою базового токену можна виконувати дії які не прив'язані до компаній, наприклад отримання списку компаній ([company/api-readDetailedList](https://app.bimpsoft.com/docs/static/index.html#/company/post_org2_company_api_readDetailedList)). Токен з даними про компанію отримується через роут [auth/api-selectCompany](https://app.bimpsoft.com/docs/static/index.html#/auth/post_org2_auth_api_selectCompany) і може бути використаний замість базового токену та у роутах для отримання даних специфічних для компанії, наприклад: отримання списку користувачів ([nomenclature/api-readList](https://app.bimpsoft.com/docs/static/index.html#/public/post_org2_user_api_readList)), отримання залишку товарів ([nomenclature/api-readLeftovers](https://app.bimpsoft.com/docs/static/index.html#/public/post_org2_nomenclature_api_readLeftovers)).

## Скільки живуть токени?
`access-token` будь-якого типу живе 1 годину. Після чого його необхідно оновлювати через роут [auth/refresh](https://app.bimpsoft.com/docs/static/index.html#/auth/post_org2_auth_api_refresh) за допомогою `refresh-token` отриманого під час логіну або попереднього refresh. `refresh-token` живе 1 тиждень, після чого знову варто викликати [auth/login](https://app.bimpsoft.com/docs/static/index.html#/auth/post_org2_auth_api_login).

## Формати помилок
Формат виведення помилок поки не стандартизований. Єдине чому варто довіряти, це статусу відповіді:
- 200 - все добре
- 4xx - помилка зі сторони користувача або обмеження сервісу
- 5xx - помилка сервісу

## Обмеження
Максимальна кількість одночасних запитів що виконуються з одного IP - 15/сек. Запити, що перевищують це обмеження потрапляють у чергу розміром 30 запитів для обробки у наступні секунди. Запити, що не вміщаються у чергу повертаються з 429 помилкою.