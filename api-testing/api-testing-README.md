# API-тестирование: [Создать свою первую коллекцию для "Интернет-магазин"]

Учебный проект по тестированию API, выполненный в рамках курса QA.

## 🎯 О проекте

Что тестировалось: [REST API сервиса для работы с пользователями,продуктами и картами].
Цель: Проверить корректность работы эндпоинтов, обработку ошибок и валидацию данных.

> Тестирование проводилось на открытом учебном API: https://intern.demoshopping.ru/api-docs/ Postman Collections https://www.postman.com/orange-spaceship-681091/web-shop-api-for-intern/overview?sideView=agentMode

## 🛠 Инструменты

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)


## 📁 Структура репозитория

```
├── register/           
├── login/       
├── products/        
├── cart/        
```

## ▶️ Как запустить

1. Установить [Postman](https://www.postman.com/downloads/).
2. Импортировать файл из папки `collections/` (Import → выберите файл).
3. Импортировать окружение из папки `environments/`.
4. Указать свои значения переменных (например, `base_url`, `token`).
5. Запустить коллекцию через Runner.

## ✅ Примеры проверок

| Эндпоинт | Метод | Сценарий | Ожидаемый результат |
|----------|-------|----------|--------------------|
| /users | GET | Получение списка | 200 OK, массив пользователей |
| /users | POST | Создание с валидными данными | 201 Created |
| /users | POST | Создание с пустым обязательным полем | 400 Bad Request |
| /users/{id} | GET | Несуществующий id | 404 Not Found |

## 💡 Выводы чему научился: 
- Отправка запросов GET, POST, PUT, PATCH, DELETE
- Работа с параметрами, заголовками и телом запроса (JSON)
- Авторизация: Bearer Token, Basic Auth, API Key
- Переменные и окружения (environments)
- Написание проверок во вкладке Tests: статус-код, время ответа, поля в теле
- Организация запросов в коллекции и папки
- Запуск коллекции через Collection Runner
- Экспорт и импорт коллекций


