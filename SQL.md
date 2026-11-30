# SQL-проверки данных: MySQL и DBeaver

Учебный проект по проверке данных в базах данных, выполненный в рамках курса QA. Проводил работу с базой данных https://db.demoshopping.ru/ в которой хранится информация про пользователей, товары, корзину, заказы и платежные данные.

## 🎯 О проекте

Цель: научиться проверять, что данные, созданные через интерфейс или API, корректно сохраняются в базе и находить расхождения.

> Работа выполнена на учебной базе данных: intern_shop в DBeaver

## 🛠 Инструменты

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white)



## 🗄 Примеры запросов DBeaver

SELECT * FROM qa_shop.products;

SELECT * FROM qa_shop.products WHERE manufacturer = 'Apple' AND category = 'Phones';

SELECT name, price FROM qa_shop.products WHERE name LIKE '%sa%';

SELECT name, price FROM qa_shop.products WHERE price BETWEEN 100 AND 1000;

SELECT SUM(price) AS 'SAMSUNG TOTAL PRICE' FROM qa_shop.products WHERE manufacturer = 'Samsung';

SELECT name, price FROM qa_shop.products ORDER BY price DESC;

SELECT DISTINCT manufacturer FROM qa_shop.products;

SELECT name FROM qa_shop.products WHERE name LIKE 'A___________';

SELECT users.LastName, bonuses.Salary
FROM users
INNER JOIN bonuses
ON users.UserID = bonuses.UserID;

SELECT users.LastName, bonuses.Salary
FROM users
LEFT JOIN bonuses
ON users.UserID = bonuses.UserID;

SELECT users.LastName, bonuses.Salary
FROM users
RIGHT JOIN bonuses
ON users.UserID = bonuses.UserID;

SELECT users.LastName, bonuses.Salary
FROM users
FULL OUTER JOIN bonuses
ON users.UserID = bonuses.UserID;

## Скриншоты запросов 

https://drive.google.com/file/d/1AfHRy5KD830dk73t8BNSiy4bl2tDLfIF/view?usp=sharing

https://drive.google.com/file/d/176tFXzgthBJtUOkZ1DdFHN9f70piI8IE/view?usp=sharing

https://drive.google.com/file/d/1hbc6gq0juYxbTvBQ-SF63dTtuRaelyRM/view?usp=sharing

## 🦫 Работа в DBeaver

- Подключение к базе данных MySQL
- Просмотр структуры таблиц и связей между ними
- Написание и выполнение SQL-запросов в редакторе
- Просмотр и проверка результатов запросов
- Сохранение запросов в файлы .sql

## ✅ Как использовалось в тестировании

1. Выполнил действие в приложении (например, регистрация).
2. Проверил запись в базе через DBeaver.
3. Сравнил данные в БД с тем, что отображается в интерфейсе или приходит в API.
4. При расхождении оформил баг-репорт.

## 💡 Выводы

- Проверка данных в базе помогает находить дефекты, которые не видны в интерфейсе: например, неверную сумму заказа или заказ без товаров.
- Баззы двнных удобны для тестировщика: в нём можно быстро посмотреть структуру базы, выполнить запрос и проверить результат.
- Перед проверкой полезно изучить структуру таблиц и связи между ними (`DESCRIBE`), чтобы запросы были точными.
- С платёжными и личными данными нужно обращаться аккуратно и не публиковать их в портфолио.

