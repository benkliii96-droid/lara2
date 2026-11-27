
## 1. В `routes/web.php` описано 5–6 маршрутов

В файле ровно **6 маршрутов**: главная, «О нас», пользователь по `{id}`, приветствие с `{name?}`,
комментарии к статье с двумя параметрами и просмотр статьи по `{id}`.

```php
<?php

use Illuminate\Support\Facades\Route;

// 1. Главная страница (именованный маршрут)
Route::get('/', function () {
    return '<h1>Главная страница</h1>';
})->name('home');

// 2. Статическая страница «О нас»
Route::get('/about', function () {
    return 'Страница о нашем проекте';
});

// 3. Маршрут с обязательным параметром (только числа)
Route::get('/user/{id}', function (string $id) {
    return 'Страница пользователя №' . $id;
})->whereNumber('id');

// 4. Маршрут с необязательным параметром и именем
Route::get('/hello/{name?}', function (string $name = 'гость') {
    return 'Привет, ' . $name . '!';
})->name('hello');

// 5. Маршрут с двумя параметрами
Route::get('/posts/{post}/comments/{comment}', function (string $post, string $comment) {
    return "Статья №{$post}, комментарий №{$comment}";
});

// 6. Именованный маршрут с параметром
Route::get('/posts/{id}', function (string $id) {
    return 'Просмотр статьи №' . $id;
})->whereNumber('id')->name('posts.show');
```



---

## 2. Минимум 2 маршрута принимают параметр из адреса

Параметры есть у **4 маршрутов**: `{id}`, `{name?}`, `{post}` + `{comment}`, `{id}`.
Значения из адреса попадают в ответ страницы.

| Адрес | Ответ |
|---|---|
| `http://127.0.0.1:8000/user/7` | Страница пользователя №7 |
| `http://127.0.0.1:8000/hello/Анна` | Привет, Анна! |
| `http://127.0.0.1:8000/posts/3/comments/12` | Статья №3, комментарий №12 |
| `http://127.0.0.1:8000/posts/5` | Просмотр статьи №5 |

![Маршрут с параметром {id}](screenshots/03-user-id.png)

![Маршрут с необязательным параметром {name?}](screenshots/05-hello-name.png)

![Маршрут с двумя параметрами](screenshots/06-posts-comments.png)

![Именованный маршрут с параметром](screenshots/07-posts-show.png)



---

## 3. Минимум 2 маршрута именованные — с `->name()`

Имена заданы у **3 маршрутов**: `home`, `hello`, `posts.show`.
Имена видны в таблице `route:list` (колонка справа от адреса) — см. скриншот в пункте 5.

```php
Route::get('/', ...)->name('home');
Route::get('/hello/{name?}', ...)->name('hello');
Route::get('/posts/{id}', ...)->whereNumber('id')->name('posts.show');
```



---

## 4. Каждый адрес проверен в браузере и возвращает свой текст

| № | Адрес | Ответ | Скриншот |
|---|---|---|---|
| 1 | `http://127.0.0.1:8000/` | Главная страница | [01-home.png](screenshots/01-home.png) |
| 2 | `http://127.0.0.1:8000/about` | Страница о нашем проекте | [02-about.png](screenshots/02-about.png) |
| 3 | `http://127.0.0.1:8000/user/7` | Страница пользователя №7 | [03-user-id.png](screenshots/03-user-id.png) |
| 4 | `http://127.0.0.1:8000/hello` | Привет, гость! | [04-hello-default.png](screenshots/04-hello-default.png) |
| 5 | `http://127.0.0.1:8000/hello/Анна` | Привет, Анна! | [05-hello-name.png](screenshots/05-hello-name.png) |
| 6 | `http://127.0.0.1:8000/posts/3/comments/12` | Статья №3, комментарий №12 | [06-posts-comments.png](screenshots/06-posts-comments.png) |
| 7 | `http://127.0.0.1:8000/posts/5` | Просмотр статьи №5 | [07-posts-show.png](screenshots/07-posts-show.png) |
| 8 | `http://127.0.0.1:8000/user/abc` | 404 (ограничение `whereNumber`) | [08-user-404.png](screenshots/08-user-404.png) |



---

## 5. Вывод `php artisan route:list` показывает все маршруты и их имена

```
GET|HEAD  / ................................ home › routes/web.php:6
GET|HEAD  about ..................................... routes/web.php:11
GET|HEAD  hello/{name?} ..................... hello › routes/web.php:21
GET|HEAD  posts/{id} .................... posts.show › routes/web.php:31
GET|HEAD  posts/{post}/comments/{comment} ........... routes/web.php:26
GET|HEAD  user/{id} ................................. routes/web.php:16
```

![Вывод php artisan route:list](screenshots/09-route-list.png)

Служебные маршруты `storage/{path}` и `up` добавляет сам Laravel — к практической работе они не относятся.

