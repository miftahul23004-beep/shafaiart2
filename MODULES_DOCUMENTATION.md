# 🧩 ShafaiArt - Modules Documentation

**Version:** 1.0.0  
**Last Updated:** January 12, 2026

---

## MODULE ARCHITECTURE OVERVIEW

ShafaiArt menggunakan **modular architecture** dengan nWidart Laravel Modules untuk memudahkan:
- Development parallel
- Maintenance & debugging
- Scalability
- Testing per module
- Reusability

---

## 📦 MODULE LIST (13 Modules)

| # | Module Name | Priority | Status | Dependencies |
|---|-------------|----------|--------|--------------|
| 1 | Core | 10 | Required | - |
| 2 | Localization | 9 | Required | Core |
| 3 | Theme | 8 | Required | Core, Localization |
| 4 | Security | 8 | Required | Core |
| 5 | Category | 7 | Required | Core, Localization |
| 6 | Media | 7 | Required | Core |
| 7 | Product | 6 | Required | Core, Category, Media, Localization |
| 8 | Blog | 5 | Required | Core, Category, Media, Localization |
| 9 | SEO | 4 | Required | Core, Product, Blog |
| 10 | Search | 4 | Required | Core, Product, Blog |
| 11 | Cache | 4 | Required | Core |
| 12 | CompanyProfile | 3 | Required | Core, Localization |
| 13 | Analytics | 2 | Optional | Core |

---

## 1️⃣ CORE MODULE

### Purpose
Base system functionality untuk semua module lainnya.

### Structure
```
Modules/Core/
├── Config/
│   └── core.php
├── Database/
│   ├── Migrations/
│   │   └── create_settings_table.php
│   └── Seeders/
├── Entities/
│   └── Setting.php
├── Http/
│   ├── Controllers/
│   │   └── CoreController.php
│   └── Middleware/
│       └── CoreMiddleware.php
├── Providers/
│   ├── CoreServiceProvider.php
│   └── RouteServiceProvider.php
├── Repositories/
│   ├── BaseRepository.php
│   └── BaseRepositoryInterface.php
├── Services/
│   ├── HelperService.php
│   └── SettingService.php
├── Traits/
│   ├── HasSlug.php
│   ├── HasTranslations.php
│   └── Cacheable.php
└── module.json
```

### Key Features
- Base repository pattern
- Global helper functions
- Setting management
- Core traits (Sluggable, Translatable, Cacheable)
- Common middleware
- Global configurations

### Code Examples

**BaseRepository:**
```php
namespace Modules\Core\Repositories;

abstract class BaseRepository implements BaseRepositoryInterface
{
    protected $model;
    
    public function all()
    {
        return $this->model->all();
    }
    
    public function find($id)
    {
        return $this->model->findOrFail($id);
    }
    
    public function create(array $data)
    {
        return $this->model->create($data);
    }
    
    public function update($id, array $data)
    {
        $record = $this->find($id);
        $record->update($data);
        return $record;
    }
    
    public function delete($id)
    {
        return $this->model->destroy($id);
    }
}
```

**HasSlug Trait:**
```php
namespace Modules\Core\Traits;

use Illuminate\Support\Str;

trait HasSlug
{
    protected static function bootHasSlug()
    {
        static::creating(function ($model) {
            if (empty($model->slug)) {
                $model->slug = Str::slug($model->name);
            }
        });
    }
}
```

---

## 2️⃣ LOCALIZATION MODULE

### Purpose
Multi-language support (Indonesian & English).

### Structure
```
Modules/Localization/
├── Config/
│   └── localization.php
├── Database/
│   └── Migrations/
│       └── create_translations_table.php
├── Entities/
│   └── Translation.php
├── Http/
│   ├── Controllers/
│   │   └── LanguageController.php
│   └── Middleware/
│       └── SetLocaleMiddleware.php
├── Resources/
│   ├── lang/
│   │   ├── id/
│   │   │   ├── general.php
│   │   │   ├── product.php
│   │   │   └── blog.php
│   │   └── en/
│   │       ├── general.php
│   │       ├── product.php
│   │       └── blog.php
│   └── views/
│       └── components/
│           └── language-switcher.blade.php
├── Routes/
│   └── web.php
├── Services/
│   └── TranslationService.php
└── module.json
```

### Key Features
- URL-based language detection (/id/, /en/)
- Session-based language persistence
- Fallback to default language (ID)
- Language switcher component with flags
- Translation helper functions

### Configuration
```php
// Config/localization.php
return [
    'default' => 'id',
    'supported' => ['id', 'en'],
    'hide_default_in_url' => true, // /produk instead of /id/produk
];
```

### Routes
```php
// Routes/web.php
Route::get('/lang/{locale}', [LanguageController::class, 'switch'])
    ->name('lang.switch');
```

### Language Files
```php
// Resources/lang/id/general.php
return [
    'home' => 'Beranda',
    'products' => 'Produk',
    'catalog' => 'Katalog',
    'blog' => 'Blog',
    'about' => 'Tentang Kami',
    'contact' => 'Kontak',
    'search' => 'Cari produk...',
    'view_detail' => 'Lihat Detail',
    'add_to_cart' => 'Tambah ke Keranjang',
];

// Resources/lang/en/general.php
return [
    'home' => 'Home',
    'products' => 'Products',
    'catalog' => 'Catalog',
    'blog' => 'Blog',
    'about' => 'About Us',
    'contact' => 'Contact',
    'search' => 'Search products...',
    'view_detail' => 'View Detail',
    'add_to_cart' => 'Add to Cart',
];
```

---

## 3️⃣ THEME MODULE

### Purpose
Frontend UI/UX components dan layout.

### Structure
```
Modules/Theme/
├── Assets/
│   ├── css/
│   │   └── tailwind.css
│   └── js/
│       └── alpine-components.js
├── Config/
│   ├── theme.php
│   └── tailwind.config.js
├── Resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php
│       │   ├── mobile.blade.php
│       │   └── guest.blade.php
│       └── components/
│           ├── navbar.blade.php
│           ├── footer.blade.php
│           ├── mobile-nav.blade.php
│           ├── breadcrumbs.blade.php
│           ├── product-card.blade.php
│           ├── article-card.blade.php
│           └── language-switcher.blade.php
├── View/
│   └── Components/
│       ├── ProductCard.php
│       ├── ArticleCard.php
│       └── CategoryCard.php
└── module.json
```

### Key Features
- Tailwind CSS configuration
- Reusable Blade components
- Mobile-first responsive layouts
- Alpine.js for interactivity
- Icon integration (Heroicons, Flag Icons)

### Tailwind Configuration
```javascript
// Config/tailwind.config.js
module.exports = {
  content: [
    './Modules/**/Resources/**/*.blade.php',
    './resources/views/**/*.blade.php',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50:  '#fff7ed',
          100: '#ffedd5',
          200: '#fed7aa',
          300: '#fdba74',
          400: '#fb923c',
          500: '#f97316',
          600: '#ea580c', // Primary orange tua
          700: '#c2410c',
          800: '#9a3412',
          900: '#7c2d12',
        }
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        display: ['Playfair Display', 'serif'],
        arabic: ['Amiri', 'serif'],
      }
    }
  }
}
```

### Component Examples
```php
// View/Components/ProductCard.php
namespace Modules\Theme\View\Components;

use Illuminate\View\Component;

class ProductCard extends Component
{
    public function __construct(
        public $product,
        public string $layout = 'grid'
    ) {}
    
    public function render()
    {
        return view('theme::components.product-card');
    }
}
```

---

## 4️⃣ SECURITY MODULE

### Purpose
Application security & protection.

### Structure
```
Modules/Security/
├── Config/
│   └── security.php
├── Http/
│   └── Middleware/
│       ├── SecurityHeadersMiddleware.php
│       ├── ContentSecurityPolicyMiddleware.php
│       └── RateLimitMiddleware.php
├── Services/
│   ├── SecurityService.php
│   └── SecurityAuditService.php
└── module.json
```

### Key Features
- Security headers (XSS, CSRF, Clickjacking)
- Rate limiting (login, API, forms)
- Content Security Policy
- Failed login logging
- IP blocking
- Security audit logs

### Middleware Examples
```php
// SecurityHeadersMiddleware.php
public function handle($request, Closure $next)
{
    $response = $next($request);
    
    $response->headers->set('X-Frame-Options', 'SAMEORIGIN');
    $response->headers->set('X-Content-Type-Options', 'nosniff');
    $response->headers->set('X-XSS-Protection', '1; mode=block');
    $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
    
    return $response;
}
```

---

## 5️⃣ CATEGORY MODULE

### Purpose
Product & article categorization.

### Structure
```
Modules/Category/
├── Database/
│   └── Migrations/
│       └── create_categories_table.php
├── Entities/
│   └── Category.php
├── Filament/
│   └── Resources/
│       └── CategoryResource.php
├── Http/
│   └── Controllers/
│       └── CategoryController.php
├── Repositories/
│   ├── CategoryRepository.php
│   └── CategoryRepositoryInterface.php
└── module.json
```

### Database Schema
```php
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('slug')->unique();
    $table->json('name');
    $table->json('description')->nullable();
    $table->foreignId('parent_id')->nullable();
    $table->enum('type', ['product', 'article']);
    $table->integer('order')->default(0);
    $table->timestamps();
});
```

### Key Features
- Multi-language category names
- Nested categories (parent-child)
- Category type (product, article)
- Ordering
- Slug-based routing

---

## 6️⃣ MEDIA MODULE

### Purpose
Image & file management with optimization.

### Structure
```
Modules/Media/
├── Config/
│   └── media.php
├── Database/
│   └── Migrations/
│       └── create_media_table.php
├── Entities/
│   └── Media.php
├── Http/
│   └── Controllers/
│       └── MediaController.php
├── Services/
│   ├── ImageUploadService.php
│   ├── ImageOptimizationService.php
│   ├── WebPConversionService.php
│   └── ThumbnailGeneratorService.php
└── module.json
```

### Key Features
- Multi-file upload
- Automatic WebP conversion
- Multiple thumbnail sizes (300x300, 800x800, 1500x1500)
- Image optimization (compression)
- Watermark service (optional)
- Storage management (local, S3)

### Configuration
```php
// Config/media.php
return [
    'disk' => env('MEDIA_DISK', 'public'),
    'max_size' => 5120, // KB
    'allowed_mimes' => ['jpg', 'jpeg', 'png', 'webp'],
    'thumbnails' => [
        'small' => [300, 300],
        'medium' => [800, 800],
        'large' => [1500, 1500],
    ],
    'optimize' => true,
    'convert_to_webp' => true,
];
```

---

## 7️⃣ PRODUCT MODULE

### Purpose
Product catalog & management system.

### Structure
```
Modules/Product/
├── Database/
│   └── Migrations/
│       ├── create_products_table.php
│       ├── create_product_images_table.php
│       └── create_product_tags_table.php
├── Entities/
│   ├── Product.php
│   ├── ProductImage.php
│   └── ProductTag.php
├── Filament/
│   └── Resources/
│       └── ProductResource.php
├── Http/
│   ├── Controllers/
│   │   └── ProductController.php
│   └── Resources/
│       └── ProductResource.php
├── Repositories/
│   ├── ProductRepository.php
│   └── ProductRepositoryInterface.php
├── Resources/
│   └── views/
│       ├── index.blade.php
│       ├── show.blade.php
│       └── partials/
├── Routes/
│   └── web.php
├── Services/
│   ├── ProductService.php
│   └── ProductSearchService.php
└── module.json
```

### Database Schema
```php
// products table
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->foreignId('category_id');
    $table->string('slug')->unique();
    $table->json('name');
    $table->json('description');
    $table->json('meta_title')->nullable();
    $table->json('meta_description')->nullable();
    $table->decimal('price', 12, 2);
    $table->integer('stock')->default(0);
    $table->boolean('is_featured')->default(false);
    $table->timestamps();
    $table->softDeletes();
});

// product_images table
Schema::create('product_images', function (Blueprint $table) {
    $table->id();
    $table->foreignId('product_id')->constrained()->cascadeOnDelete();
    $table->string('image_path');
    $table->string('alt_text')->nullable();
    $table->integer('order')->default(0);
    $table->timestamps();
});
```

### Key Features
- Multi-language product info
- Image gallery (multiple images per product)
- Stock management
- Featured products
- Product tags
- Related products
- Search & filtering
- SEO optimization per product

---

## 8️⃣ BLOG MODULE

### Purpose
Content marketing & SEO articles.

### Structure
```
Modules/Blog/
├── Database/
│   └── Migrations/
│       └── create_articles_table.php
├── Entities/
│   └── Article.php
├── Filament/
│   └── Resources/
│       └── ArticleResource.php
├── Http/
│   └── Controllers/
│       └── ArticleController.php
├── Resources/
│   └── views/
│       ├── index.blade.php
│       └── show.blade.php
├── Routes/
│   └── web.php
├── Services/
│   └── ArticleService.php
└── module.json
```

### Database Schema
```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();
    $table->foreignId('author_id')->constrained('users');
    $table->foreignId('category_id')->nullable();
    $table->string('slug')->unique();
    $table->json('title');
    $table->json('excerpt');
    $table->json('content');
    $table->string('featured_image')->nullable();
    $table->json('meta_title')->nullable();
    $table->json('meta_description')->nullable();
    $table->enum('status', ['draft', 'published', 'scheduled']);
    $table->timestamp('published_at')->nullable();
    $table->integer('views_count')->default(0);
    $table->integer('reading_time')->nullable();
    $table->timestamps();
    $table->softDeletes();
});
```

### Key Features
- Rich text editor (CKEditor/TipTap)
- Multi-language content
- Publishing workflow (draft, published, scheduled)
- Featured image
- Reading time calculation
- View counter
- Related articles
- SEO optimization per article

---

## 9️⃣ SEO MODULE

### Purpose
Search engine optimization features.

### Structure
```
Modules/SEO/
├── Config/
│   └── seo.php
├── Services/
│   ├── SeoService.php
│   ├── SitemapGenerator.php
│   └── SchemaMarkupService.php
├── Http/
│   └── Middleware/
│       └── SeoMetaMiddleware.php
└── module.json
```

### Key Features
- Dynamic meta tags per page
- XML sitemap generator (products, articles, pages)
- Schema.org JSON-LD markup
- Open Graph tags
- Twitter Cards
- Hreflang tags (multi-language)
- Robots.txt generator
- Canonical URLs

### Sitemap Structure
```
sitemap.xml (index)
├── sitemap_products.xml
├── sitemap_articles.xml
└── sitemap_pages.xml
```

---

## 🔟 SEARCH MODULE

### Purpose
Search & filtering functionality.

### Structure
```
Modules/Search/
├── Http/
│   └── Controllers/
│       └── SearchController.php
├── Services/
│   ├── SearchService.php
│   └── FilterService.php
└── module.json
```

### Key Features
- Full-text search (products, articles)
- Advanced filtering (category, price, tags)
- Search suggestions/autocomplete
- Sort options (relevance, price, newest, popular)
- Search history
- Popular searches tracking

### Technology Options
- Laravel Scout + Database (simple, free)
- Laravel Scout + Meilisearch (recommended)
- Laravel Scout + Algolia (premium)

---

## 1️⃣1️⃣ CACHE MODULE

### Purpose
Performance optimization via caching.

### Structure
```
Modules/Cache/
├── Config/
│   └── cache.php
├── Services/
│   ├── CacheService.php
│   └── CacheInvalidationService.php
└── module.json
```

### Key Features
- Query caching
- Full page caching (HTML)
- Cache tags for grouped invalidation
- Cache warming
- Automatic cache invalidation on data changes

### Caching Strategy
```php
// Featured products - 1 hour
Cache::remember('featured_products', 3600, function() {
    return Product::featured()->get();
});

// Homepage sections - 30 minutes
Cache::tags(['homepage'])->remember('hero', 1800, function() {
    return view('home.hero')->render();
});

// Invalidation on product update
Cache::tags(['products', 'homepage'])->flush();
```

---

## 1️⃣2️⃣ COMPANYPROFILE MODULE

### Purpose
Static pages & company information.

### Structure
```
Modules/CompanyProfile/
├── Database/
│   └── Migrations/
│       ├── create_pages_table.php
│       └── create_contact_submissions_table.php
├── Entities/
│   ├── Page.php
│   └── ContactSubmission.php
├── Filament/
│   └── Resources/
│       └── PageResource.php
├── Http/
│   └── Controllers/
│       ├── PageController.php
│       └── ContactController.php
├── Resources/
│   └── views/
│       ├── about.blade.php
│       ├── contact.blade.php
│       └── page.blade.php
└── module.json
```

### Key Features
- Dynamic page management
- Multi-language page content
- Contact form dengan validation
- Email notification
- FAQ management
- Company information

### Pages
- About Us
- Contact Us
- Privacy Policy
- Terms & Conditions
- Shipping Info
- Return Policy

---

## 1️⃣3️⃣ ANALYTICS MODULE (OPTIONAL)

### Purpose
Website statistics & insights.

### Structure
```
Modules/Analytics/
├── Database/
│   └── Migrations/
│       ├── create_page_views_table.php
│       └── create_product_views_table.php
├── Entities/
│   ├── PageView.php
│   └── ProductView.php
├── Services/
│   └── AnalyticsService.php
└── module.json
```

### Key Features
- Page view tracking
- Product view tracking
- Popular products report
- Popular articles report
- Traffic statistics
- Device breakdown (mobile/desktop)
- Admin dashboard widgets

---

## 🔧 MODULE COMMANDS REFERENCE

```bash
# Create new module
php artisan module:make ModuleName

# Generate module components
php artisan module:make-controller ControllerName ModuleName
php artisan module:make-model ModelName ModuleName
php artisan module:make-migration create_table_name ModuleName
php artisan module:make-seeder SeederName ModuleName
php artisan module:make-request RequestName ModuleName
php artisan module:make-resource ResourceName ModuleName

# Module operations
php artisan module:enable ModuleName
php artisan module:disable ModuleName
php artisan module:migrate ModuleName
php artisan module:migrate-rollback ModuleName
php artisan module:seed ModuleName
php artisan module:publish ModuleName

# List & status
php artisan module:list
php artisan module:dump

# Testing
php artisan module:test ModuleName
```

---

## 🔗 MODULE DEPENDENCIES GRAPH

```
Core (Foundation)
├── Localization
│   ├── Theme
│   │   └── (All frontend modules)
│   ├── Product
│   ├── Blog
│   └── CompanyProfile
├── Security
│   └── (Applied globally)
├── Category
│   ├── Product
│   └── Blog
├── Media
│   ├── Product
│   └── Blog
├── Product
│   ├── SEO
│   └── Search
├── Blog
│   ├── SEO
│   └── Search
├── Cache
│   └── (Applied globally)
└── Analytics
    └── (Optional, independent)
```

---

## ⚙️ MODULE CONFIGURATION FILES

Each module has `module.json`:
```json
{
    "name": "Product",
    "alias": "product",
    "description": "Product catalog and management",
    "keywords": ["product", "catalog", "ecommerce"],
    "priority": 6,
    "providers": [
        "Modules\\Product\\Providers\\ProductServiceProvider",
        "Modules\\Product\\Providers\\RouteServiceProvider"
    ],
    "aliases": {},
    "files": [],
    "requires": ["Core", "Category", "Media", "Localization"]
}
```

---

**Last Updated:** January 12, 2026  
**Version:** 1.0.0
