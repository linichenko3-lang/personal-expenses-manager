# Мій Python-проєкт
Personal Expenses Manager

Навчальний Python-проєкт для обліку особистих фінансів.

Personal Expenses Manager — це навчальний репозиторій, який об'єднує консольний застосунок Expense Tracker, вебзастосунок на Django з REST API, а також навчальні приклади роботи з Python, SQL, базами даних і автоматизованим тестуванням.

🌐 Демо застосунку

Працюючий вебзастосунок:
https://expense-tracker-django-0xrr.onrender.com

Вихідний код:
https://github.com/linichenko3-lang/personal-expenses-manager

Можливості проєкту

1. Консольний Expense Tracker

облік доходів і витрат;

перегляд транзакцій та балансу;

робота з категоріями й бюджетами;

формування фінансових звітів;

збереження даних.

2. Django-застосунок і REST API

керування транзакціями, категоріями та бюджетами;

реєстрація й автентифікація користувачів;

JWT-авторизація API;

обмеження доступу до чужих транзакцій;

фільтрація транзакцій за типом;

перегляд статистики;

документація API через Swagger UI.

3. Навчальні матеріали

приклади Python, SQL і CRUD-операцій;

робота з базами даних;

автоматизовані тести;

колекція Postman для перевірки API.

Структура репозиторію

PERSONAL-EXPENSES-MANAGER/
├── calculator/              # Навчальний проєкт калькулятора
├── data/                    # Дані проєкту
├── django_app/              # Django-проєкт і застосунок
├── expense_tracker/         # Консольний Expense Tracker
├── exports/                 # Експортовані файли
├── postman/                 # Колекції Postman
├── src/                     # Навчальні модулі
├── tests/                   # Автоматизовані тести
├── .gitignore
├── main.py                  # Точка входу консольного застосунку
├── pyproject.toml           # Налаштування та залежності uv
├── requirements.txt         # Залежності для pip
├── uv.lock                  # Зафіксовані версії залежностей
└── README.md                # Документація проєкту

Технології

Python - основна мова програмування

uv - керування залежностями та віртуальним середовищем

SQLite - локальна база даних

PostgreSQL - база даних розгорнутого застосунку

Django

Вебфреймворк

Django REST Framework

Створення REST API

Simple JWT

JWT-автентифікація API

drf-spectacular

OpenAPI та Swagger UI

Postman

Ручне тестування API

pytest

Автоматизоване тестування

Django TestCase, DRF APITestCase

Тестування Django-застосунку

Render

Розгортання вебзастосунку

Встановлення

1. Клонування репозиторію

git clone https://github.com/linichenko3-lang/personal-expenses-manager.git
cd personal-expenses-manager

2. Встановлення залежностей

Команди виконуються з кореневої папки репозиторію:

uv sync

Команда встановлює залежності, визначені в pyproject.toml та uv.lock.

Якщо uv ще не встановлено, скористайтеся офіційною інструкцією:
https://docs.astral.sh/uv/

3. Налаштування середовища

За потреби створіть локальний файл .env і заповніть необхідні змінні середовища.

Не додавайте до Git паролі, секретні ключі, токени та інші конфіденційні дані.

Запуск застосунків

Усі команди виконуються з кореневої папки репозиторію.

Консольний Expense Tracker

uv run python main.py

Django-застосунок

Застосувати міграції:

uv run python django_app/manage.py migrate

Запустити локальний сервер розробки:

uv run python django_app/manage.py runserver

Після запуску доступні:

Сайт: http://127.0.0.1:8000/

Swagger UI: http://127.0.0.1:8000/api/docs/

OpenAPI schema: http://127.0.0.1:8000/api/schema/

Для зупинки сервера натисніть Ctrl + C у терміналі.

REST API

Основні маршрути Django REST API:

Метод

Endpoint

Призначення

GET, POST

/api/transactions/

Перегляд і створення транзакцій

GET, PUT, PATCH, DELETE

/api/transactions/{id}/

Перегляд, редагування та видалення транзакції

GET

/api/transactions/?transaction_type=income

Фільтрація доходів

GET

/api/transactions/?transaction_type=expense

Фільтрація витрат

GET

/api/transactions/statistics/

Статистика транзакцій

GET

/api/categories/

Перегляд категорій

GET, POST

/api/budgets/

Перегляд і створення бюджетів

POST

/api/token/

Отримання JWT-токенів

POST

/api/token/refresh/

Оновлення access-токена

Повний перелік операцій доступний у Swagger UI.

Тестування

Django-тести

uv run python django_app/manage.py test django_expenses

Тести pytest

uv run pytest

За потреби можна запустити окрему папку:

uv run pytest tests/

Postman

Колекція запитів для тестування REST API зберігається в папці postman/.

Очікувана назва файлу:

postman/postman_collection_transactions.json

Імпортуйте JSON-файл у Postman, налаштуйте адресу сервера та тестові облікові дані, після чого виконуйте запити до Django API.

Перед публікацією перевірте, що колекція не містить реальних паролів і токенів.

Безпека

.env призначений для локальних налаштувань і не повинен потрапляти до Git.

Паролі, токени та секретні ключі не публікуються в репозиторії.

Для доступу до захищених API-маршрутів потрібен JWT access-токен.

Доступ користувачів до транзакцій обмежений їхніми обліковими записами.

Розгортання

Django-застосунок розгорнуто на платформі Render.

Вебсервер: Gunicorn.

База даних: PostgreSQL.

Статичні файли: WhiteNoise.

Конфігурація: змінні середовища.

Посилання на застосунок:
https://expense-tracker-django-0xrr.onrender.com

Статус проєкту

Проєкт навчальний і перебуває в процесі розвитку. Його мета — закріплення практичних навичок Python, Django, REST API, роботи з базами даних, тестування та розгортання вебзастосунків.

Структура та функціональність можуть змінюватися.