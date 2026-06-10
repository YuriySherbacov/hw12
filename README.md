# Student REST API

Цей проект реалізує REST API для керування студентами за допомогою **Flask** та зберігає дані у `students.csv`.

## Функціональність

- **GET** /students — отримати всіх студентів
- **GET** /students/<id> — отримати студента за ID
- **GET** /students/lastname/<lastname> — отримати студента за прізвищем
- **POST** /students — створити нового студента
- **PUT** /students/<id> — повністю оновити дані студента
- **PATCH** /students/<id> — оновити тільки вік
- **DELETE** /students/<id> — видалити студента

## Технології

- Python + Flask
- Pandas (для роботи з CSV)
- Requests (для тестування)

## Як запустити

1. Активувати віртуальне середовище:
   ```powershell
   venv\Scripts\activate