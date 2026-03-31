# 📘 LABORATORY 6: Laravel Connected using Tailwind CSS

## 🎯 Project Objectives
* Integrate **Tailwind CSS** into a Laravel 12 project using the official Vite plugin.
* Configure modern frontend asset management with **Vite**.
* Utilize Tailwind's `@source` directives for optimized class scanning in Blade files.
* Implement a responsive UI using utility-first CSS classes.

---

## 🗺️ File Location Map (Styling Related)
These are the primary files modified to enable Tailwind CSS:

```text
laravel-project/
├── resources/
│   ├── css/
│   │   └── app.css             <-- [Styles] Tailwind directives & source paths
│   └── views/
│       └── welcome.blade.php   <-- [View] Blade file loading Vite assets
├── vite.config.js              <-- [Config] Vite plugin registration
├── package.json                <-- [Dependencies] Tailwind & Vite versions
└── .env                        <-- [Environment] Local URL configuration