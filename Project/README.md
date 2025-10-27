# Практическая работа №6: Тестирование механизма управления доступом и сессиями

## Описание
Проект реализует систему управления доступом с использованием Laravel Breeze, Vue 3 и Inertia.js. Включает роли пользователей, Gate для админ-панели и Policy для управления постами.

## Технологии
- Laravel
- Laravel Breeze
- Vue 3
- Inertia.js
- Tailwind CSS

## Установка и настройка

### 1. Установка зависимостей
```bash
composer install
npm install
```

### 2. Настройка окружения
```bash
cp .env.example .env
php artisan key:generate
```

Отредактируйте `.env` файл с вашими настройками базы данных:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 3. Миграции базы данных
```bash
php artisan migrate
```

### 4. Заполнение базы тестовыми данными
```bash
php artisan db:seed --class=AdminUserSeeder
php artisan db:seed --class=DemoDataSeeder
```

### 5. Сборка фронтенда
```bash
npm run dev
# или для production:
npm run build
```

### 6. Запуск сервера
```bash
php artisan serve
```

## Тестовые пользователи

### Администратор
- Email: `admin@example.com`
- Password: `password`
- Роль: `admin`

### Обычный пользователь
- Email: `user@example.com`
- Password: `password`
- Роль: `user`

## Основные функции

### 1. Система ролей
- Поле `role` в таблице пользователей
- Роли: `admin`, `editor`, `user`

### 2. Gate для админ-панели
- Доступ только для пользователей с ролью `admin`
- Route: `/admin`
- Обычные пользователи получают ошибку 403

### 3. Policy для постов
- **Создание**: все залогиненные пользователи
- **Редактирование**: только автор поста или админ
- **Удаление**: только админ

### 4. Страницы
- `/admin` - Админ-панель (только для админов)
- `/posts` - Список постов
- `/posts/create` - Создание поста
- `/posts/{id}/edit` - Редактирование поста

## Структура проекта

```
app/
├── Http/Controllers/
│   ├── AdminController.php
│   └── PostController.php
├── Models/
│   └── Post.php
├── Policies/
│   └── PostPolicy.php
└── Providers/
    └── AuthServiceProvider.php

database/
├── migrations/
│   ├── xxxx_add_role_to_users_table.php
│   └── xxxx_create_posts_table.php
└── seeders/
    ├── AdminUserSeeder.php
    └── DemoDataSeeder.php

resources/js/Pages/
├── Admin/
│   └── Dashboard.vue
└── Posts/
    ├── Index.vue
    ├── Create.vue
    └── Edit.vue
```

## Тестирование

### 1. Тест сессии
1. Войдите как `user@example.com` / `password`
2. Проверьте DevTools → Cookies → наличие `laravel_session` (HttpOnly)

### 2. Тест Gate
1. Под пользователем: `/admin` → 403
2. Выйдите и войдите как `admin@example.com`
3. `/admin` → доступ разрешен

### 3. Тест Policy (под обычным пользователем)
1. Зайдите на `/posts`
2. У своего поста: есть "Редактировать", нет "Удалить"
3. У чужого поста: нет "Редактировать" и нет "Удалить"
4. Попробуйте открыть `/posts/{id_чужого}/edit` → 403

### 4. Тест Policy (под админом)
1. Зайдите на `/posts` как админ
2. У всех постов: есть "Редактировать" и "Удалить"
3. Удаление работает

## Скриншоты для проверки
- `/admin` (403 под user)
- `/admin` (ok под admin)
- `/posts` под user (видно только "Редактировать" у своего)
- Попытка редактировать чужой пост (403)
- Удаление поста под admin (ok)

## Дополнительная информация

### Авторские права на посты
- Автор может редактировать только свои посты
- Только администратор может удалять посты

### Безопасность
- Сессия хранится на сервере
- Cookie содержит только ключ (HttpOnly)
- Защита от XSS атак
