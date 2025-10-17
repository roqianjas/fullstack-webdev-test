# TEST 3: Modular Web Application
**Duration: 5-7 days**

## Project Overview
Create a Laravel 11 web application with a modular architecture that allows modules to be dynamically enabled/disabled. The application should include an admin panel, user authentication, role-based permissions, and a frontend website.

---

## Core Architecture Requirements

### 1. Modular System
Build a system where modules can be:
- Enabled/disabled from admin panel
- Automatically loaded when active
- Self-contained (migrations, routes, views, controllers)
- Have independent permissions

### 2. Module Structure
Each module must follow this structure:
```
Modules/
├── [ModuleName]/
│   ├── Config/
│   │   └── config.php (module metadata & configuration)
│   ├── Database/
│   │   ├── Migrations/
│   │   └── Seeders/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   └── Frontend/
│   │   ├── Requests/
│   │   └── Middleware/
│   ├── Models/
│   ├── Providers/
│   │   └── [ModuleName]ServiceProvider.php
│   ├── Resources/
│   │   └── Views/
│   │       ├── admin/
│   │       └── frontend/
│   ├── Routes/
│   │   ├── web.php
│   │   └── admin.php
│   └── Permissions/
│       └── permissions.php
```

---

## Required Modules

### Module 1: Blog System
**Functionality:**
- CRUD operations for blog posts (admin)
- Category management
- Featured posts
- Post status (draft, published, archived)
- SEO-friendly URLs
- Frontend blog listing and detail pages

**Database Tables:**
- `blog_posts` (id, title, slug, content, excerpt, featured_image, status, category_id, author_id, published_at, created_at, updated_at)
- `blog_categories` (id, name, slug, description, created_at, updated_at)

**Permissions:**
- `blog.view` - View blog posts
- `blog.create` - Create blog posts
- `blog.edit` - Edit blog posts
- `blog.delete` - Delete blog posts
- `blog.publish` - Publish blog posts

**Admin Features:**
- Blog post management with rich text editor
- Category management
- Featured post selection
- SEO meta fields

**Frontend Features:**
- Blog listing with pagination
- Category filtering
- Individual post pages
- Related posts

---

### Module 2: Product/Service Management
**Functionality:**
- CRUD operations for products/services
- Category and subcategory management
- Product gallery
- Price management
- Stock tracking (for products)
- Frontend product catalog

**Database Tables:**
- `products` (id, name, slug, description, short_description, price, stock, status, category_id, created_at, updated_at)
- `product_categories` (id, name, slug, description, parent_id, created_at, updated_at)
- `product_images` (id, product_id, image_path, alt_text, is_primary, created_at, updated_at)

**Permissions:**
- `product.view` - View products
- `product.create` - Create products
- `product.edit` - Edit products
- `product.delete` - Delete products
- `product.manage_categories` - Manage categories

**Admin Features:**
- Product management with image upload
- Category hierarchy management
- Bulk operations
- Product status management

**Frontend Features:**
- Product catalog with filtering
- Category browsing
- Product detail pages
- Search functionality

---

### Module 3: Contact Management
**Functionality:**
- Contact form on frontend
- Message management in admin
- Email notifications
- Auto-responder capability
- Message status tracking

**Database Tables:**
- `contact_messages` (id, name, email, subject, message, status, ip_address, user_agent, created_at, updated_at)
- `contact_settings` (id, key, value, created_at, updated_at)

**Permissions:**
- `contact.view` - View contact messages
- `contact.reply` - Reply to messages
- `contact.delete` - Delete messages
- `contact.settings` - Manage contact settings

**Admin Features:**
- Message inbox with filtering
- Message status management
- Email template management
- Contact form settings

**Frontend Features:**
- Contact form with validation
- Thank you page
- Auto-responder emails

---

## Authentication & Authorization System

### User Roles
1. **Super Admin**
   - Full system access
   - Module management
   - User and role management
   - System settings

2. **Admin**
   - Content management
   - Limited user management
   - Module content access

3. **Editor**
   - Content creation and editing
   - No user management

4. **User**
   - Frontend access only
   - Profile management

### Database Schema for Auth
```sql
-- Users table (extend Laravel's default)
users: id, name, email, email_verified_at, password, role_id, status, last_login_at, created_at, updated_at

-- Roles and permissions
roles: id, name, display_name, description, created_at, updated_at
permissions: id, name, display_name, description, module_name, created_at, updated_at
role_permissions: role_id, permission_id
user_permissions: user_id, permission_id (for additional permissions)

-- Module management
modules: id, name, display_name, description, version, status, created_at, updated_at
module_settings: id, module_name, key, value, created_at, updated_at
```

---

## Admin Panel Requirements

### Layout & Design
Choose one of the following:
- **Bootstrap 5** with AdminLTE 4 or similar theme
- **Tailwind CSS** with custom admin design

### Required Admin Features

#### 1. Dashboard
- System overview cards (users, posts, products, messages)
- Recent activity timeline
- Quick statistics
- Module status overview

#### 2. Module Management
- List all available modules
- Enable/disable modules
- View module information
- Module settings management

#### 3. User Management
- CRUD users
- Assign roles
- User status management
- Login activity logs

#### 4. Role & Permission Management
- Create/edit roles
- Assign permissions to roles
- Permission matrix view
- Module-based permission grouping

#### 5. System Settings
- Site configuration
- Email settings
- General settings
- Module configurations

#### 6. Profile Management
- Admin profile editing
- Password change
- Activity logs

### Navigation Structure
```
Dashboard
├── Modules
│   ├── Module Manager
│   └── Module Settings
├── Content Management
│   ├── Blog (if enabled)
│   ├── Products (if enabled)
│   └── Contact Messages (if enabled)
├── User Management
│   ├── Users
│   ├── Roles
│   └── Permissions
├── Settings
│   ├── System Settings
│   └── Module Configurations
└── Profile
    ├── Edit Profile
    └── Change Password
```

---

## Frontend Website Requirements

### Layout & Design
Choose one of the following:
- **Bootstrap 5** for responsive design
- **Tailwind CSS** for utility-first approach

### Required Pages
1. **Homepage**
   - Hero section
   - Featured content from active modules
   - Call-to-action sections

2. **Dynamic Module Pages**
   - Blog (if module active)
   - Products/Services (if module active)
   - Contact (if module active)

3. **Static Pages**
   - About
   - Privacy Policy
   - Terms of Service

### Navigation
- Dynamic menu based on active modules
- User authentication links
- Mobile-responsive menu

---

## Technical Implementation Requirements

### Laravel Specifications
- **Laravel Version**: 11.x (latest)
- **PHP Version**: 8.2+
- **Database**: MySQL 8.0+

### Architecture Patterns
Choose one:
- **Repository Pattern** with Service Layer
- **Service Layer** with Eloquent Models
- **Domain-Driven Design** approach

### Code Quality Requirements
- Follow PSR-12 coding standards
- Use Laravel best practices
- Implement proper validation (Form Requests)
- Use Eloquent relationships effectively
- Implement proper error handling

### Security Requirements
- CSRF protection on all forms
- XSS protection
- SQL injection prevention
- Input validation and sanitization
- Secure password hashing
- Rate limiting on sensitive endpoints

### Performance Requirements
- Efficient database queries (N+1 prevention)
- Caching implementation
- Image optimization
- Database indexing

---

## Module System Implementation

### Module Service Provider Template
```php
<?php

namespace Modules\Blog\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Route;

class BlogServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->app->register(RouteServiceProvider::class);
    }

    public function boot()
    {
        $this->loadMigrationsFrom(__DIR__.'/../Database/Migrations');
        $this->loadViewsFrom(__DIR__.'/../Resources/Views', 'blog');
        $this->loadRoutesFrom(__DIR__.'/../Routes/web.php');
        $this->loadRoutesFrom(__DIR__.'/../Routes/admin.php');
    }
}
```

### Module Configuration Template
```php
<?php
// Modules/Blog/Config/config.php

return [
    'name' => 'Blog',
    'display_name' => 'Blog Management',
    'description' => 'Complete blog management system with categories and posts',
    'version' => '1.0.0',
    'author' => 'Your Name',
    'dependencies' => [],
    'permissions' => [
        'blog.view' => 'View Blog Posts',
        'blog.create' => 'Create Blog Posts',
        'blog.edit' => 'Edit Blog Posts',
        'blog.delete' => 'Delete Blog Posts',
        'blog.publish' => 'Publish Blog Posts',
    ],
    'admin_menu' => [
        'title' => 'Blog',
        'icon' => 'fas fa-blog',
        'route' => 'admin.blog.index',
        'order' => 100,
        'children' => [
            [
                'title' => 'All Posts',
                'route' => 'admin.blog.posts.index',
            ],
            [
                'title' => 'Categories',
                'route' => 'admin.blog.categories.index',
            ],
            [
                'title' => 'Create Post',
                'route' => 'admin.blog.posts.create',
            ],
        ],
    ],
    'frontend_menu' => [
        'title' => 'Blog',
        'route' => 'blog.index',
        'order' => 200,
    ],
];
```

### Module Manager Service
Create a service to handle module operations:
```php
<?php

namespace App\Services;

class ModuleManager
{
    public function getActiveModules()
    {
        // Return list of active modules
    }

    public function enableModule($moduleName)
    {
        // Enable a module
    }

    public function disableModule($moduleName)
    {
        // Disable a module
    }

    public function getModuleConfig($moduleName)
    {
        // Get module configuration
    }

    public function installModule($moduleName)
    {
        // Install module (run migrations, seeders)
    }

    public function uninstallModule($moduleName)
    {
        // Uninstall module
    }
}
```

---

## Database Design & ERD

### Core Tables
```sql
-- Users and Authentication
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    role_id BIGINT UNSIGNED,
    status ENUM('active', 'inactive', 'suspended') DEFAULT 'active',
    last_login_at TIMESTAMP NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    FOREIGN KEY (role_id) REFERENCES roles(id)
);

-- Roles and Permissions
CREATE TABLE roles (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);

CREATE TABLE permissions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(255) NOT NULL,
    description TEXT,
    module_name VARCHAR(255),
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);

CREATE TABLE role_permissions (
    role_id BIGINT UNSIGNED,
    permission_id BIGINT UNSIGNED,
    PRIMARY KEY (role_id, permission_id),
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
    FOREIGN KEY (permission_id) REFERENCES permissions(id) ON DELETE CASCADE
);

-- Module Management
CREATE TABLE modules (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(255) NOT NULL,
    description TEXT,
    version VARCHAR(50),
    status ENUM('active', 'inactive') DEFAULT 'inactive',
    installed_at TIMESTAMP NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);

CREATE TABLE module_settings (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    module_name VARCHAR(255) NOT NULL,
    key VARCHAR(255) NOT NULL,
    value TEXT,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    UNIQUE KEY unique_module_key (module_name, key)
);
```

---

## Installation & Setup Instructions

### Development Environment Setup
1. **Requirements**
   - PHP 8.2+
   - Composer
   - MySQL 8.0+
   - Node.js & NPM (for asset compilation)

2. **Installation Steps**
   ```bash
   # Clone repository
   git clone [repository-url]
   cd modular-laravel-app

   # Install dependencies
   composer install
   npm install

   # Environment setup
   cp .env.example .env
   php artisan key:generate

   # Database setup
   php artisan migrate
   php artisan db:seed

   # Compile assets
   npm run dev

   # Start development server
   php artisan serve
   ```

3. **Default Credentials**
   - **Super Admin**: admin@example.com / password
   - **Admin**: manager@example.com / password
   - **Editor**: editor@example.com / password

---

## Deliverables

### 1. Source Code
- Complete Laravel application
- All required modules
- Database migrations and seeders
- Frontend and admin interfaces

### 2. Documentation
#### README.md Must Include:
- Project overview and features
- Installation instructions
- Module system explanation
- Default credentials
- API documentation (if applicable)
- Screenshots of admin panel and frontend

#### Additional Documentation:
- Module development guide
- Database schema documentation
- Deployment instructions
- Security considerations

### 3. Database
- Migration files for all tables
- Seeders with sample data
- Database schema export

### 4. Configuration Files
- `.env.example` with all required variables
- Module configuration files
- Web server configuration (optional)

---

## Evaluation Criteria

### Architecture & Code Quality (30%)
- **Modular Structure**: Clear separation of modules, proper service providers
- **Code Organization**: PSR-12 compliance, clear naming conventions
- **Design Patterns**: Proper use of repositories/services, SOLID principles
- **Laravel Best Practices**: Proper use of Eloquent, middleware, form requests

### Functionality (30%)
- **Module System**: Modules can be enabled/disabled dynamically
- **Admin Panel**: All admin features working correctly
- **User Authentication**: Role-based access control working properly
- **Frontend**: All frontend features functional

### Security (15%)
- **Input Validation**: Proper validation on all forms
- **Authorization**: Permission system working correctly
- **Security Best Practices**: CSRF protection, XSS prevention, secure coding

### UI/UX (15%)
- **Responsive Design**: Works on all device sizes
- **User Interface**: Clean, modern, intuitive design
- **User Experience**: Logical navigation, clear feedback messages
- **Accessibility**: Basic accessibility considerations

### Documentation (10%)
- **Code Documentation**: Clear comments and documentation
- **Setup Instructions**: Clear installation and setup guide
- **Feature Documentation**: Comprehensive README with screenshots
- **Module Documentation**: Clear guide for adding new modules

---

## Bonus Features (Extra Credit)

### Advanced Features
- **API Endpoints**: RESTful API for mobile app integration
- **Unit Testing**: Comprehensive test suite with PHPUnit
- **Real-time Notifications**: Using Laravel Echo and WebSockets
- **Advanced Caching**: Redis implementation for performance
- **File Management**: Advanced file upload and management system

### Modern Features
- **Multi-language Support**: Internationalization (i18n)
- **Dark Mode**: Theme switching capability
- **Progressive Web App**: PWA features for mobile experience
- **Email Templates**: Rich email template system
- **Export Features**: PDF/Excel export functionality

### DevOps & Deployment
- **Docker Configuration**: Containerized development environment
- **CI/CD Pipeline**: GitHub Actions or similar
- **Production Deployment**: Deployment scripts and documentation
- **Performance Monitoring**: Application performance monitoring

---

## Timeline Recommendations

### Day 1-2: Foundation
- Laravel installation and configuration
- Authentication system setup
- Basic admin panel structure
- Module system architecture

### Day 3-4: Core Modules
- Blog module implementation
- Product module implementation
- Contact module implementation

### Day 5-6: Integration & Polish
- Module manager implementation
- Frontend integration
- Permission system completion
- UI/UX improvements

### Day 7: Testing & Documentation
- Testing all features
- Writing documentation
- Bug fixes and optimization
- Final submission preparation

---

## Submission Guidelines

### Repository Structure
```
modular-laravel-app/
├── app/
├── modules/
├── database/
├── public/
├── resources/
├── routes/
├── tests/ (if implemented)
├── .env.example
├── composer.json
├── package.json
├── README.md
├── INSTALLATION.md
└── screenshots/
    ├── admin-dashboard.png
    ├── module-manager.png
    ├── frontend-home.png
    └── ...
```

### GitHub Repository Requirements
- Public repository (or provide access)
- Clear commit history with meaningful messages
- Proper branch structure (main/develop)
- Issues/milestones tracking (optional)

### Live Demo (Optional but Highly Recommended)
- Deploy to free hosting (Heroku, Railway, etc.)
- Provide demo credentials
- Include demo link in README

### Final Checklist
- [ ] All modules working correctly
- [ ] Admin panel fully functional
- [ ] Module enable/disable working
- [ ] Permission system working
- [ ] Frontend responsive
- [ ] Documentation complete
- [ ] Default data seeded
- [ ] Screenshots included
- [ ] Demo link provided (optional)

---

## Questions & Support
If you have any questions about the requirements or need clarification, please document your assumptions and proceed with your best interpretation. Include any questions or assumptions in your README file.
