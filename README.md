# Advisee Management System

A web app that helps university advisors pre-advise their students before registration. Built as a team project in 2022; I led the team and built the back end.

## What it does

- **Advisors** log in, see their students, open a student's record and mark pre-advising status
- **Admins** add advisors and students and view each advisor's list
- Data model covers departments, specializations, levels, courses and student courses

## Tech stack

Laravel (PHP) · MySQL · Blade · Bootstrap · HTML

## Run it locally

```bash
git clone https://github.com/Sohaib-aladawi/AMS.git
cd AMS
composer install
cp .env.example .env
php artisan key:generate
# set DB_DATABASE, DB_USERNAME and DB_PASSWORD in .env
php artisan migrate
php artisan serve
```

<!-- Add 1 or 2 screenshots here -->
