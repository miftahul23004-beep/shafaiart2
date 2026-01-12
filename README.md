# ShafaiArt - Islamic Calligraphy & Quote E-Commerce

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-orange)
![Laravel](https://img.shields.io/badge/Laravel-12-red)
![PHP](https://img.shields.io/badge/PHP-8.3+-blue)
![License](https://img.shields.io/badge/license-MIT-green)

**Elegant Islamic Calligraphy & Quote Products for Wall Art & Apparel**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📖 About

ShafaiArt adalah platform e-commerce modern yang mengkhususkan diri dalam:
- **Kaligrafi Arab** berkualitas tinggi untuk hiasan dinding
- **Quote Islami** untuk produksi kaos dan merchandise
- **Desain Custom** untuk kebutuhan personal & bisnis

Website ini dibangun dengan fokus pada:
- 🎨 **Design Modern** - UI/UX yang elegant dengan tema orange tua
- 📱 **Mobile-First** - Optimized untuk pengalaman mobile yang sempurna
- 🌍 **Multi-Language** - Support Bahasa Indonesia & English
- 🚀 **High Performance** - Load time < 2 detik, PageSpeed > 90
- 🔒 **Security First** - Built-in security best practices
- 📈 **SEO Optimized** - Structured data, sitemap, meta tags

---

## ✨ Features

### 🛍️ E-Commerce
- Product catalog dengan filtering & sorting
- Multi-image gallery per product
- Stock management
- Featured products
- Related products recommendation
- Search & advanced filters

### 📝 Content Management
- Multi-language blog/articles (ID/EN)
- Rich text editor
- SEO-optimized content
- Category & tag system
- Reading time calculator
- View counter

### 🎨 Design System
- **Color Scheme:** Orange theme (#ea580c)
- **Typography:** Inter, Playfair Display, Amiri (Arabic)
- **Components:** Tailwind CSS + Flowbite
- **Icons:** Heroicons + Flag Icons

### 🌐 Multi-Language
- Indonesian (Default)
- English
- SEO-friendly URLs per language
- Hreflang tags
- Language switcher component

### 🔐 Security
- HTTPS enforcement
- CSRF protection
- XSS prevention
- Rate limiting
- Two-factor authentication (Admin)
- Security headers
- Failed login logging

### ⚡ Performance
- Redis caching
- Image optimization (WebP)
- Lazy loading
- Response caching
- Query optimization
- CDN ready

### 📊 SEO & Analytics
- Meta tags per page
- XML sitemap (auto-generated)
- Schema.org structured data
- Open Graph & Twitter Cards
- Google Analytics integration
- Internal analytics

### 🎛️ Admin Panel
- Modern Filament admin
- Compact sidebar with icons
- Multi-language forms
- Media library
- Role-based access control
- Dashboard widgets

---

## 🛠️ Tech Stack

### Backend
- **Framework:** Laravel 12
- **Database:** MySQL 8.0
- **Cache:** Redis
- **Server:** Apache 2.4
- **PHP:** 8.3+

### Frontend
- **CSS:** Tailwind CSS 3.x
- **Components:** Flowbite
- **JavaScript:** Alpine.js
- **Build Tool:** Vite
- **Icons:** Heroicons

### Packages
- **Admin:** Filament 3.x
- **Modules:** nWidart Laravel Modules
- **SEO:** artesaos/seotools, spatie/laravel-sitemap
- **Images:** intervention/image, spatie/laravel-image-optimizer
- **Localization:** spatie/laravel-translatable
- **Security:** spatie/laravel-permission, spatie/laravel-csp
- **Cache:** spatie/laravel-responsecache

---

## 📦 Architecture

Modular architecture dengan 13 independent modules:

```
Modules/
├── Core                # Base system functionality
├── Localization        # Multi-language support
├── Theme               # Frontend UI/UX
├── Security            # Security features
├── Category            # Categorization
├── Media               # Image management
├── Product             # Product catalog
├── Blog                # Content marketing
├── SEO                 # Search optimization
├── Search              # Search & filters
├── Cache               # Performance caching
├── CompanyProfile      # Static pages
└── Analytics           # Statistics (optional)
```

Setiap module adalah mini Laravel app yang bisa di-enable/disable secara independent.

---

## 🚀 Installation

### Prerequisites
```bash
PHP 8.3 or higher
Composer 2.x
Node.js 20+
MySQL 8.0
Redis (optional but recommended)
Apache 2.4 with mod_rewrite
```

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/shafaiart.git
cd shafaiart
```

### Step 2: Install Dependencies
```bash
# PHP dependencies
composer install

# JavaScript dependencies
npm install
```

### Step 3: Environment Setup
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Configure database in .env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=shafaiart
DB_USERNAME=root
DB_PASSWORD=
```

### Step 4: Database Setup
```bash
# Run migrations
php artisan migrate

# Seed database (optional)
php artisan db:seed
```

### Step 5: Build Assets
```bash
# Development
npm run dev

# Production
npm run build
```

### Step 6: Storage Link
```bash
php artisan storage:link
```

### Step 7: Start Development Server
```bash
php artisan serve
```

Visit: http://localhost:8000

---

## 📚 Documentation

- **[Project Plan](PROJECT_PLAN.md)** - Comprehensive project documentation
- **[Modules Documentation](MODULES_DOCUMENTATION.md)** - Detailed module architecture
- **[API Documentation](#)** - Coming soon
- **[User Guide](#)** - Coming soon

---

## 🧪 Testing

```bash
# Run all tests
php artisan test

# Run specific module tests
php artisan module:test Product

# Run with coverage
php artisan test --coverage
```

---

## 📱 Mobile-First Design

Prioritas utama adalah pengalaman mobile:
- Bottom tab navigation (thumb-friendly)
- Touch-optimized buttons (min 44x44px)
- Swipe gestures
- Fast load on 3G/4G
- Compact layouts
- Progressive Web App ready

---

## 🌍 Multi-Language URLs

```
Indonesian (Default):
/                    → Homepage
/produk              → Products
/blog                → Blog
/tentang             → About

English:
/en                  → Homepage
/en/products         → Products
/en/blog             → Blog
/en/about            → About
```

---

## 🔧 Development

### Create New Module
```bash
php artisan module:make ModuleName
```

### Enable/Disable Module
```bash
php artisan module:enable ModuleName
php artisan module:disable ModuleName
```

### Module Commands
```bash
php artisan module:make-controller ControllerName ModuleName
php artisan module:make-model ModelName ModuleName
php artisan module:migrate ModuleName
php artisan module:seed ModuleName
```

---

## 🎯 Performance Targets

- ✅ Page Load: < 2 seconds
- ✅ Google PageSpeed: > 90
- ✅ Lighthouse Score: > 90
- ✅ Time to First Byte: < 500ms
- ✅ Core Web Vitals: Passed

---

## 🔒 Security Features

- ✅ HTTPS enforcement
- ✅ CSRF protection
- ✅ XSS prevention
- ✅ SQL injection protection
- ✅ Rate limiting
- ✅ Security headers
- ✅ Two-factor authentication
- ✅ Password hashing (Bcrypt)
- ✅ File upload validation
- ✅ Content Security Policy

---

## 📈 SEO Features

- ✅ Meta tags per page
- ✅ XML sitemap (auto-generated)
- ✅ Schema.org structured data
- ✅ Open Graph tags
- ✅ Twitter Cards
- ✅ Hreflang tags (multi-language)
- ✅ Robots.txt
- ✅ Canonical URLs
- ✅ Clean URL structure

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

- **Developer:** [Your Name]
- **Designer:** [Designer Name]
- **Content:** [Content Writer Name]

---

## 📞 Support

- **Email:** support@shafaiart.com
- **Website:** https://shafaiart.com
- **Documentation:** [Project Docs](PROJECT_PLAN.md)

---

## 🙏 Acknowledgments

- Laravel Community
- Tailwind CSS Team
- Filament Team
- All package contributors

---

<div align="center">

**Made with ❤️ for the Muslim Community**

⭐ Star us on GitHub — it helps!

[Report Bug](https://github.com/yourusername/shafaiart/issues) • [Request Feature](https://github.com/yourusername/shafaiart/issues)

</div>
