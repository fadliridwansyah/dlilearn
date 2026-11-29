# DliLearn — Setup & Deployment Guide

| 🌐 Live Demo Application: https://dlilearn.vercel.app/

Platform pembelajaran interaktif berbasis web yang dibangun menggunakan **Laravel 12**, **Inertia.js**, **React 19**, **TypeScript**, dan **Tailwind CSS**.

## 🔐 Akun Demo (Seeded Users)

Semua akun demo di bawah ini telah dibuat melalui seeder database dengan password default: `123123123`

| Role | Nama / Akun | Username | Email | Password |
|---|---|---|---|---|
| **Admin** | Admin | `admin` | `admin@sekolah.id` | `123123123` |
| **Guru** | Pak Budi Santoso | `guru1` | `guru1@sekolah.id` | `123123123` |
| **Guru** | Bu Siti Aminah | `guru2` | `guru2@sekolah.id` | `123123123` |
| **Siswa (1–31)** | Siswa 1 s.d. Siswa 31 | `siswa1` s.d. `siswa31` | `siswa1@sekolah.id` s.d. `siswa31@sekolah.id` | `123123123` |

---

This document describes how to set up the DliLearn project locally (backend + frontend), run it in development, and build for production.

## Repository layout (high level)

- Laravel PHP backend (app/, routes/, config/, bootstrap/, resources/views/)
- React + Inertia frontend (resources/js/, vite config)
- Key files:
  - [resources/js/app.tsx](resources/js/app.tsx)
  - [resources/js/ssr.tsx](resources/js/ssr.tsx)
  - [vite.config.ts](vite.config.ts)
  - [package.json](package.json)
  - [.env.example](.env.example)
  - [artisan](artisan)
  - [resources/views/app.blade.php](resources/views/app.blade.php)
  - [bootstrap/app.php](bootstrap/app.php)
  - [`useMissionForm`](resources/js/hooks/useMissionForm.ts)
  - [`MaterialViewer`](resources/js/components/mission/materialViewer.tsx)
  - [`MissionPageTitle`](resources/js/components/mission/ui/missionPageTitle.tsx)
  - [`NativeCppRunnerService`](app/Services/Mission/NativeCppRunnerService.php)
  - [config/inertia.php](config/inertia.php)

## Prerequisites

- PHP 8.1+ and required PHP extensions
- Composer
- Node.js 18+ (or LTS) and npm/yarn/pnpm
- Git
- A database (MySQL/Postgres/SQLite)
- Optional: Docker / Laravel Valet for local server

## 1. Clone repository

```sh
git clone [https://github.com/rehaansekap/DliLearn.git](https://github.com/rehaansekap/DliLearn.git)
cd DliLearn
