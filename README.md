# SEO индексация сайта: полная инструкция

## Содержание
1. [Статический сайт (index.html)](#1-статический-сайт-indexhtml)
2. [Laravel приложение](#2-laravel-приложение)
3. [Google Search Console](#3-google-search-console)
4. [Яндекс Вебмастер](#4-яндекс-вебмастер)
5. [JSON-LD разметка](#5-json-ld-разметка)
6. [SPA (Vue 3)](#6-spa-vue-3)
7. [Чеклист](#7-чеклист)

---

## 1. Статический сайт (index.html)

### Создать sitemap.xml
Положить рядом с `index.html`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://твой-сайт.uz/</loc>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

### Создать robots.txt
```
User-agent: *
Allow: /

Sitemap: https://твой-сайт.uz/sitemap.xml
```

### Добавить JSON-LD в `<head>`
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Название сайта",
  "url": "https://твой-сайт.uz"
}
</script>
```

### Проверить доступность
```
https://твой-сайт.uz/sitemap.xml  — должен открываться XML
https://твой-сайт.uz/robots.txt   — должен открываться текст
```

---

## 2. Laravel приложение

### Установить пакет
```bash
composer require spatie/laravel-sitemap
```

### Создать команду
```php
// app/Console/Commands/GenerateSitemap.php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Spatie\Sitemap\SitemapGenerator;
use Spatie\Sitemap\Sitemap;
use Spatie\Sitemap\Tags\Url;

class GenerateSitemap extends Command
{
    protected $signature = 'sitemap:generate';
    protected $description = 'Generate sitemap.xml';

    public function handle(): void
    {
        // Вариант 1 — автоматически обходит все роуты
        SitemapGenerator::create(config('app.url'))
            ->writeToFile(public_path('sitemap.xml'));

        // Вариант 2 — вручную указать страницы
        // Sitemap::create()
        //     ->add(Url::create('/'))
        //     ->add(Url::create('/about'))
        //     ->add(Url::create('/contact'))
        //     ->writeToFile(public_path('sitemap.xml'));
    }
}
```

### Динамический sitemap из базы данных
```php
$sitemap = Sitemap::create()
    ->add(Url::create('/')->setPriority(1.0));

Post::published()->each(function (Post $post) use ($sitemap) {
    $sitemap->add(
        Url::create("/blog/{$post->slug}")
            ->setLastModificationDate($post->updated_at)
            ->setPriority(0.8)
            ->setChangeFrequency('weekly')
    );
});

$sitemap->writeToFile(public_path('sitemap.xml'));
```

### Запустить генерацию
```bash
php artisan sitemap:generate
```

### Автоматическая генерация (планировщик)
```php
// routes/console.php
Schedule::command('sitemap:generate')->daily();
```

### robots.txt
Файл `public/robots.txt`:
```
User-agent: *
Allow: /

Sitemap: https://твой-сайт.uz/sitemap.xml
```

### JSON-LD в Blade layout
```html
<!-- resources/views/layouts/app.blade.php -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "{{ config('app.name') }}",
  "url": "{{ config('app.url') }}",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "{{ config('app.url') }}/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
```

---

## 3. Google Search Console

### Шаги
1. Открыть [search.google.com/search-console](https://search.google.com/search-console)
2. Добавить ресурс → указать домен
3. Подтвердить владение (через DNS или HTML-файл)
4. **Индексирование → Файлы Sitemap** → вставить полный URL:
   ```
   https://твой-сайт.uz/sitemap.xml
   ```
   → нажать **Отправить**
5. **Проверка URL** → вставить `https://твой-сайт.uz/` → **Запросить индексацию**

### Проверить индексацию
В строке поиска Google:
```
site:твой-сайт.uz
```

### Сроки
| Действие | Срок |
|---|---|
| Обработка sitemap | 1 день |
| Первая индексация | 1–3 дня |
| Данные в консоли | 1–2 дня |

---

## 4. Яндекс Вебмастер

### Шаги
1. Открыть [webmaster.yandex.ru](https://webmaster.yandex.ru)
2. Добавить сайт → подтвердить владение
3. **Индексирование → Файлы Sitemap** → добавить:
   ```
   https://твой-сайт.uz/sitemap.xml
   ```
4. **Инструменты → Переобход страниц** → добавить главную страницу

### Проверить индексацию
В строке поиска Яндекс:
```
site:твой-сайт.uz
```

### Сроки
| Действие | Срок |
|---|---|
| Обработка sitemap | 1–2 недели |
| Первая индексация | 7–14 дней |

---

## 5. JSON-LD разметка

### Базовый (для любого сайта)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Название",
  "url": "https://твой-сайт.uz"
}
</script>
```

### С поиском (Sitelinks Searchbox)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Название",
  "url": "https://твой-сайт.uz",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://твой-сайт.uz/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
```

### Организация
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Название компании",
  "url": "https://твой-сайт.uz",
  "logo": "https://твой-сайт.uz/logo.png",
  "sameAs": [
    "https://t.me/канал",
    "https://github.com/профиль"
  ]
}
</script>
```

---

## 6. SPA (Vue 3)

### Проблема
Vue SPA отдаёт пустой `<div id="app">` — поисковики могут не дождаться JS-рендеринга.

### Решение 1 — Prerendering (для статических страниц)
Подходит для лендингов и портфолио.

```bash
npm install -D vite-plugin-prerender
```

```js
// vite.config.js
import prerender from 'vite-plugin-prerender'

export default {
  plugins: [
    prerender({
      routes: ['/', '/about', '/contact']
    })
  ]
}
```

### Решение 2 — Nuxt 3 (полноценный SSR)
Подходит для сложных приложений.

```bash
npx nuxi init my-app
cd my-app
npm install
npm run dev
```

### Решение 3 — Inertia.js + Laravel SSR
Подходит если уже используется Laravel + Vue 3.

```bash
composer require inertiajs/inertia-laravel
npm install @inertiajs/vue3
npm install @vue/server-renderer
```

```js
// vite.config.js — включить SSR
export default {
  ssr: {
    noExternal: ['@inertiajs/vue3']
  }
}
```

---

## 7. Чеклист

### Минимум для любого сайта
- [ ] Сайт доступен по `https://` с валидным SSL
- [ ] Создан `sitemap.xml` с правильным namespace
- [ ] Создан `robots.txt` со ссылкой на sitemap
- [ ] Добавлен JSON-LD в `<head>`
- [ ] Сайт зарегистрирован в Google Search Console
- [ ] Сайт зарегистрирован в Яндекс Вебмастере
- [ ] Sitemap отправлен в оба сервиса
- [ ] Запрошена индексация главной страницы

### Дополнительно для роста
- [ ] Есть хотя бы одна внешняя ссылка на сайт
- [ ] Заполнены `<title>` и `<meta name="description">` на каждой странице
- [ ] Сайт адаптивен для мобильных устройств
- [ ] Скорость загрузки < 3 секунд
- [ ] Нет ошибок в Google Search Console

### Проверка через N дней
```
# Google
site:твой-сайт.uz

# Яндекс
site:твой-сайт.uz
```
