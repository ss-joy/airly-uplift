# Uplift NW

> Community-focused web platform built with Craft CMS - Supporting nonprofit initiatives and community engagement

[![Craft CMS](https://img.shields.io/badge/Craft%20CMS-4.16-red.svg)](https://craftcms.com/)
[![PHP](https://img.shields.io/badge/PHP-8.0.2-777bb4.svg)](https://www.php.net/)
[![Commercial](https://img.shields.io/badge/License-Commercial-orange.svg)](LICENSE)
[![Live](https://img.shields.io/badge/Live-upliftnw.org-success.svg)](https://upliftnw.org/)

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Available Scripts](#available-scripts)
- [Build & Deployment](#build--deployment)
- [Team](#team)
- [License](#license)

## 🎯 About

**Uplift NW** is a community-focused web platform serving nonprofit initiatives and community engagement programs. Built with Craft CMS, it provides a robust content management system with powerful form handling, flexible content structures, and seamless user experience.

Visit the live platform at **[upliftnw.org](https://upliftnw.org/)**

Developed by **Airly Studio**, Uplift NW helps communities connect, engage, and grow through digital experiences.

## ✨ Features

- **Content Management**: Powerful Craft CMS backend for content editing
- **Form Builder**: Advanced form handling with Freeform
- **Flexible Structures**: Super Table for complex content layouts
- **Rich Text Editor**: Redactor for enhanced content editing
- **Contact Forms**: Wheelform integration for simple contact forms
- **Responsive Design**: Mobile-first, optimized for all devices
- **SEO Optimized**: Built-in SEO tools and best practices
- **Secure**: Industry-standard security practices
- **Performance**: Optimized for fast loading and smooth navigation

## 🛠️ Tech Stack

### Core
- **CMS**: [Craft CMS](https://craftcms.com/) 4.16.11
- **Language**: PHP 8.0.2
- **Framework**: Yii 2

### Plugins
- **Rich Text**: [Redactor](https://plugins.craftcms.com/redactor) 3.1.0
- **Forms**: [Freeform](https://plugins.craftcms.com/freeform) 5.11.13 by Solspace
- **Content Structure**: [Super Table](https://plugins.craftcms.com/super-table) 3.0.16 by Verbb
- **Contact Forms**: [Wheelform](https://plugins.craftcms.com/wheelform) 3.2.2

### Utilities
- **Environment**: [PHP dotenv](https://github.com/vlucas/phpdotenv) 5.4.0

### Development
- **Generator**: Craft Generator 1.3.0
- **Shell**: Yii2 Shell 2.0.3

## 📋 Prerequisites

Before getting started, ensure you have:

- **PHP**: Version 8.0.2 or higher
- **Composer**: Latest version ([Download](https://getcomposer.org/))
- **Database**: MySQL 5.7+ or PostgreSQL 9.5+
- **Web Server**: Apache or Nginx
- **Git**: Latest version ([Download](https://git-scm.com/))

Recommended:
- **Node.js**: For frontend asset compilation (if applicable)
- **ImageMagick** or **GD**: For image manipulation

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Airly-Studio/uplift-nw.git
   cd uplift-nw
   ```

2. **Install Composer dependencies**
   ```bash
   composer install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example.dev .env
   ```
   Configure database and other environment settings in `.env` file.

4. **Set permissions**
   ```bash
   chmod -R 774 storage
   chmod -R 774 web/cpresources
   ```

5. **Install Craft CMS**
   ```bash
   php craft install
   ```

6. **Access the site**
   Configure your web server and navigate to your local URL.

## 🏃 Running the Application

### Development

```bash
# Access the control panel
https://your-domain.test/admin

# Frontend
https://your-domain.test
```

### Craft Console Commands

```bash
# Clear caches
php craft clear-caches/all

# Run migrations
php craft migrate/all

# Backup database
php craft backup/db

# Generate content
php craft generator/generate
```

## 🏗️ Project Structure

```
├── config/                   # Craft CMS configuration
│   ├── general.php          # General config
│   ├── db.php               # Database config
│   └── routes.php           # URL routes
├── modules/                 # Custom modules
├── storage/                 # Cache and logs
├── templates/               # Twig templates
│   ├── _layouts/           # Layout templates
│   ├── _partials/          # Partial templates
│   └── pages/              # Page templates
├── web/                    # Public web root
│   ├── assets/            # Frontend assets
│   └── index.php          # Entry point
├── composer.json           # PHP dependencies
├── .env                    # Environment config
└── craft                   # Craft console
```

## 🛠️ Available Scripts

```bash
composer install            # Install dependencies
php craft install          # Install Craft CMS
php craft clear-caches/all # Clear all caches
php craft migrate/all      # Run migrations
php craft backup/db        # Backup database
```

## 🚀 Build & Deployment

### Production Deployment

1. **Install dependencies**
   ```bash
   composer install --no-dev --optimize-autoloader
   ```

2. **Set environment**
   ```bash
   cp .env.example.production .env
   ```

3. **Run migrations**
   ```bash
   php craft migrate/all
   ```

4. **Clear caches**
   ```bash
   php craft clear-caches/all
   ```

### Deployment Checklist

- [ ] Update environment variables
- [ ] Configure database connection
- [ ] Set proper file permissions
- [ ] Enable asset caching
- [ ] Configure SSL certificate
- [ ] Set up automated backups
- [ ] Configure email settings
- [ ] Test form submissions

## ⚡ Performance

### Optimization Features

- **Template Caching**: Craft's built-in template caching
- **Asset Optimization**: Optimized images and assets
- **Database Optimization**: Indexed queries and efficient structures
- **CDN Ready**: Asset delivery optimization
- **Lazy Loading**: Deferred image loading

## 🔐 Security

### Security Features

- **Secure Authentication**: Craft's built-in user management
- **CSRF Protection**: Built-in CSRF token validation
- **XSS Prevention**: Template output escaping
- **SQL Injection Prevention**: Parameterized queries
- **Secure File Uploads**: Validated file uploads
- **Environment Variables**: Secure credential storage

### Best Practices

1. Keep Craft CMS and plugins updated
2. Use strong passwords for admin accounts
3. Enable HTTPS in production
4. Regular database backups
5. Monitor error logs
6. Restrict CP access by IP (optional)

## 📄 License

This project is proprietary software owned by **Airly Studio**. All rights reserved.

**© 2025 Airly Studio.**

This software and its documentation are proprietary to Airly Studio and are protected by copyright law. Unauthorized copying, distribution, or modification is strictly prohibited.

## 👥 Team

**Developed by Airly Studio**

- **[Taraqul Islam Rony](https://github.com/TIRony)** - *Senior Full Stack Engineer*
- **[Sakil Sazzad Joy](https://github.com/ss-joy)** - *Full Stack Engineer*
- **[Shams Shahriar Bhuiyan](https://github.com/Shams000)** - *Developer*

## 🙏 Acknowledgments

- Craft CMS team for the powerful CMS platform
- Plugin developers for extending functionality
- Community contributors
- Nonprofit partners

## 📞 Support & Contact

- **Website**: [upliftnw.org](https://upliftnw.org/)
- **Company**: [Airly Studio](https://airlystudio.com)
- **Email**: hello@airlystudio.com

For platform support, technical assistance, or community inquiries, contact our development team.

---

⭐ **Supporting Communities | Built with precision by Airly Studio**
