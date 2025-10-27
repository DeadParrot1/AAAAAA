Практическая работа №6
Тема: Тестирование механизма управления доступом и сессиями
Теоретическая основа
1. Аутентификация — проверка, кто пользователь. Реализуется в Laravel Breeze «из коробки» (формы
входа/регистрации, сессия, кука laravel_session).
2. Авторизация — проверка, что пользователь может делать. Реализуется через Gate и Policy.
3. Сессия хранится на сервере, в куке только ключ (HttpOnly). Это защищает от XSS.
4. Gate — простая точечная проверка, например, «может ли пользователь открыть админку».
5. Policy — набор правил для конкретной модели, например, «может ли пользователь редактировать
пост».
0) Подготовка проекта
composer require laravel/breeze --dev
php artisan breeze:install vue
npm install
npm run dev
php artisan migrate
1) Роли + Gate для админки
1.1. Поле role у пользователей
php artisan make:migration add_role_to_users_table
database/migrations/xxxx_add_role_to_users_table.php
public function up(): void
{
Schema::table('users', function (Blueprint $table) {
$table->string('role')->default('user')->index();
});
}
php artisan migrate
1.2. Gate
app/Providers/AuthServiceProvider.php
use Illuminate\Support\Facades\Gate;
public function boot(): void
{
Gate::define('view-admin-panel', fn($user) => $user->role === 'admin');
}
1.3. Админ-контроллер и маршрут
php artisan make:controller AdminController
app/Http/Controllers/AdminController.php
<?php
namespace App\Http\Controllers;
use Illuminate\Http\Request;
use Inertia\Inertia;
class AdminController extends Controller
{
public function index()
{
return Inertia::render('Admin/Dashboard');
}
}
routes/web.php
use App\Http\Controllers\AdminController;
Route::get('/admin', [AdminController::class, 'index'])
->middleware(['auth', 'can:view-admin-panel'])
->name('admin.index');
1.4. Vue-страница админки
resources/js/Pages/Admin/Dashboard.vue
<script setup>
import { usePage, Link } from '@inertiajs/vue3'
const user = usePage().props.auth.user
</script>
<template>
<div class="max-w-xl mx-auto py-10">
<h1 class="text-2xl font-bold mb-4">Админ-панель</h1>
<p class="mb-4">Здравствуйте, {{ user.name }}!</p>
<Link href="/posts" class="underline">К постам</Link>
</div>
</template>
Примечание: корневой шаблон Inertia/Вreeze — resources/views/app.blade.php (его не трогаем). Мы не
создаём Blade-лейауты.
2) Мини-блог (Post) для проверки Policy
2.1. Модель, миграция, контроллер, фабрика
php artisan make:model Post -m
php artisan make:factory PostFactory --model=Post
php artisan make:controller PostController --resource
database/migrations/xxxx_create_posts_table.php
Schema::create('posts', function (Blueprint $table) {
$table->id();
$table->string('title');
$table->text('body');
$table->foreignId('user_id')->constrained()->onDelete('cascade');
$table->timestamps();
});
app/Models/Post.php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;
class Post extends Model
{
use HasFactory;
protected $fillable = ['title', 'body', 'user_id'];
public function user()
{
return $this->belongsTo(User::class);
}
}
database/factories/PostFactory.php
<?php
namespace Database\Factories;
use App\Models\Post;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
class PostFactory extends Factory
{
protected $model = Post::class;
public function definition(): array
{
return [
'title' => $this->faker->sentence(4),
'body' => $this->faker->paragraph(3),
'user_id' => User::factory(),
];
}
}
php artisan migrate
2.2. Policy
php artisan make:policy PostPolicy --model=Post
app/Providers/AuthServiceProvider.php
protected $policies = [
\App\Models\Post::class => \App\Policies\PostPolicy::class,
];
app/Policies/PostPolicy.php (ключевые правила)
<?php
namespace App\Policies;
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;
class PostPolicy
{
/**
* Determine whether the user can view any models.
*/
public function viewAny(User $user): bool
{
//
}
/**
* Determine whether the user can view the model.
*/
public function view(User $user, Post $post): bool
{
//
}
/**
* Determine whether the user can create models.
*/
public function create(User $user): bool
{
return in_array($user->role, ['admin', 'editor', 'user']); // можно всем залогиненным
}
/**
* Determine whether the user can update the model.
*/
public function update(User $user, Post $post): bool
{
return $user->role === 'admin' || $user->id === $post->user_id;
}
/**
* Determine whether the user can delete the model.
*/
public function delete(User $user, Post $post): bool
{
return $user->role === 'admin';
}
/**
* Determine whether the user can restore the model.
*/
public function restore(User $user, Post $post): bool
{
//
}
/**
* Determine whether the user can permanently delete the model.
*/
public function forceDelete(User $user, Post $post): bool
{
//
}
}
2.3. Роуты
routes/web.php
use App\Http\Controllers\PostController;
Route::middleware('auth')->group(function () {
Route::resource('posts', PostController::class);
});
2.4. Контроллер (минимально рабочий)
app/Http/Controllers/PostController.php
<?php
namespace App\Http\Controllers;
use App\Models\Post;
use Illuminate\Http\Request;
use Inertia\Inertia;
class PostController extends Controller
{
public function index()
{
$posts = Post::with('user:id,name')->latest()->get();
return Inertia::render('Posts/Index', [
'posts' => $posts,
]);
}
public function create()
{
$this->authorize('create', Post::class);
return Inertia::render('Posts/Create');
}
public function store(Request $request)
{
$this->authorize('create', Post::class);
$data = $request->validate([
'title' => ['required','string','max:255'],
'body' => ['required','string'],
]);
$data['user_id'] = auth()->id();
Post::create($data);
return to_route('posts.index');
}
public function edit(Post $post)
{
$this->authorize('update', $post);
return Inertia::render('Posts/Edit', [
'post' => $post,
]);
}
public function update(Request $request, Post $post)
{
$this->authorize('update', $post);
$data = $request->validate([
'title' => ['required','string','max:255'],
'body' => ['required','string'],
]);
$post->update($data);
return to_route('posts.index');
}
public function destroy(Post $post)
{
$this->authorize('delete', $post);
$post->delete();
return to_route('posts.index');
}
}
2.5. Vue-страницы постов
resources/js/Pages/Posts/Index.vue
<script setup>
import { Link, usePage, router } from '@inertiajs/vue3'
const props = defineProps({ posts: Array })
const user = usePage().props.auth.user
const canUpdate = (post) => user && (user.role === 'admin' || user.id === post.user_id)
const canDelete = (post) => user && user.role === 'admin'
const destroyPost = (post) => {
if (confirm('Удалить пост?')) {
router.delete(route('posts.destroy', post.id))
}
}
</script>
<template>
<div class="max-w-3xl mx-auto py-10 space-y-6">
<h1 class="text-2xl font-bold">Список постов</h1>
<div class="flex gap-4">
<Link href="/admin" class="underline">Админ-панель</Link>
<Link href="/" class="underline">Главная</Link>
</div>
<div v-if="user" class="mt-2">
<Link v-if="['admin','editor','user'].includes(user.role)"
:href="route('posts.create')" class="underline">Создать пост</Link>
</div>
<ul class="space-y-4">
<li v-for="post in props.posts" :key="post.id" class="border p-4 rounded">
<div class="text-lg font-semibold">{{ post.title }}</div>
<div class="text-sm text-gray-600 mb-2">
Автор: {{ post.user?.name }} (id: {{ post.user_id }})
</div>
<div class="mb-3 whitespace-pre-wrap">{{ post.body }}</div>
<div class="flex gap-3">
<Link v-if="canUpdate(post)" :href="route('posts.edit', post.id)" class="underline">
Редактировать
</Link>
<button v-if="canDelete(post)" @click="destroyPost(post)" class="underline">
Удалить
</button>
</div>
</li>
</ul>
</div>
</template>
resources/js/Pages/Posts/Create.vue
<script setup>
import { Link, useForm } from '@inertiajs/vue3'
const form = useForm({
title: '',
body: '',
})
const submit = () => {
form.post(route('posts.store'))
}
</script>
<template>
<div class="max-w-xl mx-auto py-10">
<h1 class="text-2xl font-bold mb-6">Создать пост</h1>
<form @submit.prevent="submit" class="space-y-4">
<div>
<label class="block mb-1">Заголовок</label>
<input v-model="form.title" class="border rounded w-full p-2" required />
<div v-if="form.errors.title" class="text-red-600 text-sm">{{ form.errors.title }}</div>
</div>
<div>
<label class="block mb-1">Текст</label>
<textarea v-model="form.body" rows="6" class="border rounded w-full p-2" required />
<div v-if="form.errors.body" class="text-red-600 text-sm">{{ form.errors.body }}</div>
</div>
<div class="flex gap-3">
<button class="px-4 py-2 border rounded" :disabled="form.processing">Сохранить</button>
<Link class="underline" :href="route('posts.index')">Отмена</Link>
</div>
</form>
</div>
</template>
resources/js/Pages/Posts/Edit.vue
<script setup>
import { Link, useForm } from '@inertiajs/vue3'
const props = defineProps({
post: Object,
})
const form = useForm({
title: props.post.title,
body: props.post.body,
})
const submit = () => {
form.put(route('posts.update', props.post.id))
}
</script>
<template>
<div class="max-w-xl mx-auto py-10">
<h1 class="text-2xl font-bold mb-6">Редактировать пост</h1>
<form @submit.prevent="submit" class="space-y-4">
<div>
<label class="block mb-1">Заголовок</label>
<input v-model="form.title" class="border rounded w-full p-2" required />
<div v-if="form.errors.title" class="text-red-600 text-sm">{{ form.errors.title }}</div>
</div>
<div>
<label class="block mb-1">Текст</label>
<textarea v-model="form.body" rows="6" class="border rounded w-full p-2" required />
<div v-if="form.errors.body" class="text-red-600 text-sm">{{ form.errors.body }}</div>
</div>
<div class="flex gap-3">
<button class="px-4 py-2 border rounded" :disabled="form.processing">Сохранить</button>
<Link class="underline" :href="route('posts.index')">Отмена</Link>
</div>
</form>
</div>
</template>
Везде использован @inertiajs/vue3: Link, useForm, router. Маршруты генерируются через route() — в
Breeze обычно подключён ziggy; если нет — можно заменить на строковые пути ('/posts', '/posts/'+id, и т.д.).
3) Тестовые пользователи и начальные данные (сидеры)
3.1. Админ
php artisan make:seeder AdminUserSeeder
database/seeders/AdminUserSeeder.php
<?php
namespace Database\Seeders;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;
use App\Models\User;
use Illuminate\Support\Facades\Hash;
class AdminUserSeeder extends Seeder
{
/**
* Run the database seeds.
*/
public function run(): void
{
User::updateOrCreate(
['email' => 'admin@example.com'],
['name' => 'Admin', 'password' => Hash::make('password'), 'role' => 'admin']
);
}
}
3.2. Обычный пользователь + пара постов
php artisan make:seeder DemoDataSeeder
database/seeders/DemoDataSeeder.php
<?php
namespace Database\Seeders;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;
use App\Models\User;
use App\Models\Post;
use Illuminate\Support\Facades\Hash;
class DemoDataSeeder extends Seeder
{
/**
* Run the database seeds.
*/
public function run(): void
{
$user = User::updateOrCreate(
['email' => 'user@example.com'],
['name' => 'User', 'password' => Hash::make('password'), 'role' => 'user']
);
// пост юзера
Post::updateOrCreate(
['title' => 'Мой пост', 'user_id' => $user->id],
['body' => 'Текст поста обычного пользователя.']
);
// пост "чужой" — создадим второму юзеру
$other = User::factory()->create(['role' => 'user']);
Post::factory()->create(['user_id' => $other->id]);
}
}
Запуск сидеров:
php artisan db:seed --class=AdminUserSeeder
php artisan db:seed --class=DemoDataSeeder
Теперь есть:
• админ: admin@example.com / password
• юзер: user@example.com / password
• минимум 2 поста (один свой для user, один чужой).
4) Как проверять
1. Login сессия: войди user@example.com/password. В DevTools → Cookies видна laravel_session
(HttpOnly).
2. Gate: под user открой /admin → 403; выйди, войди admin@example.com/password → /admin
открывается.
3. Policy:
o под userзайди на /posts:
▪ У своего поста кнопка «Редактировать» есть, «Удалить» нет.
▪ У чужого поста — нет «Редактировать» и нет «Удалить».
▪ Попробуй вручную открыть /posts/{id_чужого}/edit → 403.
o под admin зайди на /posts:
▪ «Редактировать» будет у всех,
▪ «Удалить» будет у всех → удаление проходит.
5) Частые ошибки и фикс
• View [layouts.app] not found — ты на Breeze Vue. Используй полный HTML (как в примерах), без
@extends.
• Target class [AdminController] does not exist — импортируй use
App\Http\Controllers\AdminController; или пиши полный класс.
• 403 у админа — проверь роль в БД, очисти кэш: php artisan optimize:clear.
• Кнопки не видны, но доступ есть — Blade @can прячет кнопки, но доступ решают
authorize()/мидлвар. Проверяй прямые урлы — должно быть 403.
Дополнительно (по желанию)
1. Добавьте двухфакторную аутентификацию с пакетом pragmarx/google2fa-laravel (см. раздел 7
лекции).
2. Реализуйте простое Vue-уведомление при ошибке 403 («Доступ запрещён»).
6) Что сдавать
• Ссылка на публичный GitHub-репозиторий.
• README с шагами:
o composer install
o .env + php artisan key:generate
o php artisan migrate
o npm install && npm run dev
o php artisan db:seed --class=AdminUserSeeder
o php artisan db:seed --class=DemoDataSeeder
• Скриншоты:
o /admin (403 под user),
o /admin (ok под admin),
o /posts под user (видно только «Редактировать» у своего),
o попытка редактировать чужой пост (403),
o удаление поста под admin (ok).
Проверьте результат: автор может редактировать только свои посты, а удалять — только админ