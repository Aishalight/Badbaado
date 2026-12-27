# 🏥 Badbaado: Inter-Hospital Emergency Referral System

**Connecting hospitals. Coordinating emergency referrals. Supporting faster patient care.**

Badbaado is an inter-hospital emergency referral system designed to improve coordination between healthcare facilities by streamlining the process of referring patients who require emergency medical attention.

The platform introduces a four-tier triage gateway to help organize and prioritize emergency referrals based on patient urgency, supporting more structured communication and coordination between hospitals.

## 🎯 Project Objectives

- Improve communication and coordination between hospitals.
- Streamline emergency patient referral procedures.
- Introduce a structured four-tier triage system for prioritizing referrals.
- Reduce delays associated with uncoordinated referral processes.
- Support better visibility and management of emergency referrals.

## ✨ Core Concept

### Four-Tier Triage Gateway

Badbaado uses a four-tier triage approach to categorize emergency referrals according to their level of urgency.

This approach is intended to help healthcare facilities identify referral priorities and coordinate appropriate responses.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.5.1 | Backend development |
| Laravel 13.32.0 | Web application framework |
| MariaDB | Database management |
| HTML, CSS, JavaScript | Frontend development |

## 🏗️ System Architecture

Badbaado follows a Laravel-based web application architecture:

- **Frontend:** User-facing interface for interacting with the referral platform.
- **Backend:** Laravel handles application logic and referral workflows.
- **Database:** MariaDB manages application data.
- **Triage Gateway:** Organizes emergency referrals into four urgency levels.

## 🚀 Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

Make sure you have installed:

- PHP 8.5 or compatible version
- Composer
- MariaDB or MySQL
- Node.js and npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Aishalight/Badbaado.git
```

**2. Navigate to the project directory**

```bash
cd Badbaado
```

**3. Install PHP dependencies**

```bash
composer install
```

**4. Configure environment variables**

```bash
cp .env.example .env
```

Update your `.env` file with your database credentials.

**5. Generate the application key**

```bash
php artisan key:generate
```

**6. Run database migrations**

```bash
php artisan migrate
```

**7. Install frontend dependencies**

```bash
npm install
npm run build
```

**8. Start the development server**

```bash
php artisan serve
```

The application should now be accessible at:

```text
http://127.0.0.1:8000
```

## 📁 Project Structure

The application follows Laravel's standard directory structure:

```text
Badbaado/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Providers/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── factories/
│   └── seeders/
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
│   ├── web.php
│   └── api.php
├── storage/
├── tests/
├── .env.example
├── artisan
├── composer.json
└── package.json
```

## 🔐 Security

Security is an important consideration for a healthcare-related platform. The project should account for:

- Secure authentication and authorization.
- Appropriate access restrictions for different users.
- Protection of sensitive patient information.
- Input validation and secure data handling.
- Secure communication between application components.

## 🌍 Vision

Badbaado aims to contribute to a more connected healthcare environment by making inter-hospital emergency referrals more organized, coordinated, and accessible.

The broader vision is to support healthcare facilities in responding to emergency referral needs through a centralized digital coordination system.

## 👩‍💻 Development Team

Developed as a collaborative project by a team of Computer Science students.

## 📌 Project Status

**Development in progress.**

---

*Badbaado — Better coordination for emergency care.*
