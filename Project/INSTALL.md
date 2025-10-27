# Инструкция по установке и запуску

## Предварительные требования

1. PHP >= 8.1
2. Composer
3. Node.js и npm
4. MySQL или другая база данных

## Шаги установки

### 1. Клонирование проекта
```bash
git clone <repository-url>
cd Project
```

### 2. Установка зависимостей PHP
```bash
composer install
```

### 3. Настройка окружения
```bash
cp .env.example .env
php artisan key:generate
```

Отредактируйте файл `.env` и укажите настройки базы данных:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 4. Создание базы данных
Создайте базу данных MySQL с помощью команды или через phpMyAdmin:
```sql
CREATE DATABASE your_database_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Запуск миграций
```bash
php artisan migrate
```

### 6. Заполнение тестовыми данными
```bash
php artisan db:seed --class=AdminUserSeeder
php artisan db:seed --class=DemoDataSeeder
```

### 7. Установка зависимостей Node.js
```bash
npm install
```

### 8. Сборка фронтенда
Для разработки:
```bash
npm run dev
```

Для продакшена:
```bash
npm run build
```

### 9. Запуск сервера разработки
```bash
php artisan serve
```

Откройте браузер и перейдите по адресу: http://localhost:8000

## Тестовые аккаунты

После выполнения всех шагов вы сможете войти с помощью следующих аккаунтов:

### Администратор
- Email: admin@example.com
- Password: password

### Обычный пользователь
- Email: user@example.com
- Password: password

## Возможные проблемы

### Ошибка: Target class does not exist
Решение: Очистите кэш
```bash
php artisan optimize:clear
```

### Ошибка: View not found
Решение: Убедитесь, что запущен `npm run dev` для компиляции Vue компонентов

### Ошибка подключения к базе данных
Решение: Проверьте настройки в файле `.env`
