[English](README.md) | العربية

<div dir="rtl">

# Notes · الملاحظات

أبلكيشن ملاحظات شخصية بسيط. كل مستخدم بيعمل حساب ويسجّل دخول ويدير ملاحظاته هو بس (إضافة، عرض، تعديل، مسح). مشروع تدريب معمول بـ Laravel 11 مع Laravel Breeze.

## المميزات

- إنشاء حساب، تسجيل دخول، تأكيد الإيميل، واسترجاع الباسورد (Laravel Breeze).
- إضافة وعرض وتعديل ومسح الملاحظات على `/note` (للمستخدمين اللي سجّلوا دخول وأكدوا الإيميل بس)، و`/` بيحوّلك هناك.
- كل ملاحظة تبع صاحبها (`notes.user_id`).
- صفحة البروفايل: تعدّل بياناتك، أو تغيّر الباسورد، أو تمسح حسابك.

## التقنيات المستخدمة

- **التقنيات:** Laravel 11 · PHP 8.2 · Blade · Tailwind CSS · Alpine.js · Vite · MySQL
- **الـ Pattern:** MVC (Controllers في Laravel + صفحات Blade)
- **أهم الجداول:** `users`, `notes`

## التشغيل على جهازك

المطلوب: PHP، وComposer، وMySQL، وNode.js.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

اعمل داتابيز MySQL وحط اسمها وبيانات الدخول بتاعتها في مفاتيح `DB_*` في `.env`، وبعدها:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

وبعدها افتح http://127.0.0.1:8000.

</div>
