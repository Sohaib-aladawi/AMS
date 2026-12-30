<img width="100%" alt="Advisee Management System" src="https://capsule-render.vercel.app/api?type=waving&color=0:7f1d1d,50:dc2626,100:f97316&height=200&section=header&text=Advisee%20Management%20System&fontSize=46&fontColor=ffffff&fontAlignY=35&desc=Pre-advising%20made%20simple%20for%20university%20advisors&descSize=18&descAlignY=55&animation=fadeIn" />

<div align="center">

<img src="public/images/logo.png" width="110" alt="AMS logo" />

<img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
<img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
<img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
<img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />

<p><i>A web app that helps university advisors pre-advise their students before registration.</i></p>

</div>

## 📖 About

Before registration, every university advisor has to meet their students and agree on the courses they will take. **AMS** puts that pre-advising work in one place: advisors see their students and record each student's status, and admins manage who advises whom.

> 👥 Team project (2022). I led the team and built the back end.

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧑‍🏫 For advisors</h3>
      Log in and see your students<br />
      Open a student's record<br />
      Mark their pre-advising status
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ For admins</h3>
      Add advisors and students<br />
      View each advisor's list of students
    </td>
  </tr>
</table>

**Data model:** departments · specializations · levels · courses · student courses

## 🛠️ Tech stack

<p align="center">
  <img alt="Tech stack" src="https://skillicons.dev/icons?i=laravel,php,mysql,bootstrap,html,css" />
</p>

## 🚀 Getting started

```bash
git clone https://github.com/Sohaib-aladawi/AMS.git
cd AMS
composer install
cp .env.example .env
php artisan key:generate
```

Set `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` in `.env`, then:

```bash
php artisan migrate
php artisan serve
```

Open **http://localhost:8000** 🎉

## 👤 Author

<table>
  <tr>
    <td><img src="https://github.com/Sohaib-aladawi.png" width="80" alt="Sohaib Al-Adawi" /></td>
    <td>
      <b>Sohaib Al-Adawi</b><br />
      Full-stack web developer · Oman 🇴🇲<br />
      <a href="https://github.com/Sohaib-aladawi">GitHub</a> · <a href="https://linkedin.com/in/sohaib-aladawi">LinkedIn</a>
    </td>
  </tr>
</table>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:f97316,50:dc2626,100:7f1d1d&height=100&section=footer" />
