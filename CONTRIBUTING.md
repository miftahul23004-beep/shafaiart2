# Contributing to ShafaiArt

First off, thank you for considering contributing to ShafaiArt! 🎉

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed**
- **Explain which behavior you expected**
- **Include screenshots if possible**
- **Include your environment details** (OS, PHP version, browser, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description**
- **Explain why this enhancement would be useful**
- **List any examples of similar features**

### Pull Requests

1. Fork the repository
2. Create a new branch from `develop`:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Make your changes following our coding standards
4. Write or update tests as needed
5. Update documentation if needed
6. Commit your changes with clear messages:
   ```bash
   git commit -m "feat: add amazing feature"
   ```
7. Push to your fork:
   ```bash
   git push origin feature/amazing-feature
   ```
8. Open a Pull Request

## Development Process

### Branch Strategy

- `main` - Production-ready code
- `develop` - Development branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Urgent production fixes

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Examples:
```
feat: add product filtering by category
fix: resolve image upload issue in admin panel
docs: update installation instructions
```

### Coding Standards

#### PHP/Laravel

- Follow [PSR-12](https://www.php-fig.org/psr/psr-12/) coding standard
- Use type hints for parameters and return types
- Write PHPDoc comments for classes and methods
- Follow Laravel best practices
- Use dependency injection
- Keep controllers thin, move logic to services

Example:
```php
<?php

namespace Modules\Product\Services;

use Modules\Product\Repositories\ProductRepositoryInterface;

class ProductService
{
    public function __construct(
        private ProductRepositoryInterface $productRepository
    ) {}
    
    /**
     * Get all products with pagination
     *
     * @param array $filters
     * @return \Illuminate\Pagination\LengthAwarePaginator
     */
    public function getAllProducts(array $filters = []): LengthAwarePaginator
    {
        return $this->productRepository->getWithFilters($filters);
    }
}
```

#### JavaScript

- Use ES6+ features
- Use `const` and `let`, avoid `var`
- Use arrow functions when appropriate
- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)

#### CSS/Tailwind

- Use Tailwind utility classes
- Group related classes logically
- Use responsive prefixes consistently
- Create components for repeated patterns

#### Blade Templates

- Use proper indentation (4 spaces)
- Use Blade components for reusable UI
- Escape output with `{{ }}` unless raw HTML is needed
- Use `@` directives instead of plain PHP

### Testing

- Write tests for new features
- Maintain or improve code coverage
- Run tests before submitting PR:
  ```bash
  php artisan test
  ```

### Module Development

When creating a new module:

1. Use artisan command:
   ```bash
   php artisan module:make ModuleName
   ```

2. Follow the standard module structure
3. Register dependencies in `module.json`
4. Create migrations for database tables
5. Write seeders for sample data
6. Create Filament resources for admin
7. Write tests
8. Update documentation

## Documentation

- Update README.md for user-facing changes
- Update MODULES_DOCUMENTATION.md for module changes
- Update PROJECT_PLAN.md for architectural changes
- Add inline comments for complex logic
- Write PHPDoc for all public methods

## Questions?

Feel free to open an issue with the `question` label or contact the maintainers.

## Thank You! 🙏

Your contributions make ShafaiArt better for everyone!
