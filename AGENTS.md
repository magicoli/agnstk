# AGENTS.md - AI Agent Development Log

This document tracks significant changes, improvements, and architectural decisions made during AI-assisted development sessions.

## Document Purpose

AGENTS.md serves as:
- A development changelog for AI agent contributions
- Architecture documentation for key design decisions
- Context for future AI agents working on the codebase
- Reference for understanding system evolution

---

## 2025-09-18 - Initial Framework Setup

### Commit: a00ccba - Add expected test error patterns for mail validation

**Context:** Initial setup of the AGNSTK Core Framework - a CMS-agnostic application framework built on Laravel 12.

### Key Changes

#### Testing Infrastructure
- **Test Framework:** Implemented Pest PHP testing framework with Laravel integration
- **BasicPagesTest:** Created comprehensive route testing with visual feedback (✅/❌/⚠️)
  - Tests all defined GET routes for successful responses
  - Validates HTML structure on all HTML-returning routes
  - Skips API routes, admin routes, and parameterized routes
  - Reports failed routes with HTTP status codes
- **Mail Validation Patterns:** Added regex patterns for test email validation
  - Handles example.com domain rejections
  - Manages test email prefix patterns expected to fail
  - Enables password reset tests to pass with expected mail errors

#### Core Architecture

##### Service Layer
Implemented comprehensive service architecture with:

**PageService** (`app/Services/PageService.php`)
- Dynamic page configuration with authentication-aware states
- Menu generation from config and service registrations
- Multiple content source support (markdown, HTML, views, callbacks)
- Intelligent content rendering with format auto-detection
- Service-based page registration system

**BlockService** (`app/Services/BlockService.php`)
- Unified block creation API with semantic parameters
- Content preprocessing (markdown → HTML conversion)
- Post-processing pipeline (shortcodes, HTML adjustments)
- Multiple content sources: direct content, files, views, callbacks
- Title extraction and management from content
- Integration with ShortcodeService for dynamic content

**ShortcodeService** (`app/Services/ShortcodeService.php`)
- Shortcode processing for dynamic content injection
- Format-aware processing (markdown vs HTML)

**BaseService** (`app/Services/BaseService.php`)
- Foundation for custom service implementations
- Service registration and lifecycle management

##### Content Management
- **Markdown Support:** GitHub-flavored markdown with CommonMark
- **Syntax Highlighting:** Prism.js integration for code blocks
- **Content Views:**
  - `sections/content-markdown.blade.php` - Markdown rendering wrapper
  - `sections/content.blade.php` - Standard content display
  - `sections/content-dashboard.blade.php` - Dashboard layouts

##### Component System
- **Block Components:**
  - `components/block.blade.php` - Base block component
  - `components/block/card.blade.php` - Card-style blocks
- **RenderableTrait:** Shared rendering functionality across services

##### Configuration System
- **pages.php:** Page definitions with authentication states
- **blocks.php:** Block type registrations
- Authentication-aware page enabling:
  - `logged_in` - Only for authenticated users
  - `logged_out`/`guest` - Only for guests
  - `auth_required` - Enable page but require authentication

##### Application Infrastructure
- **AppDetector:** Platform detection utilities
- **App.php:** Core application bootstrap and service registration
- **helpers.php:** Global helper functions (`base_url()`, `resolve_file_path()`, etc.)

#### Authentication System
Complete Laravel authentication scaffolding:
- Login/Register controllers
- Password reset flow (confirm, forgot, reset)
- Email verification
- Auth middleware integration

#### Frontend Assets
- **CSS:**
  - `agnstk-responsive.css` - Responsive design utilities
  - `markdown.css` - Markdown content styling
  - `prism.css` - Code syntax highlighting
  - SASS architecture with variables
- **JavaScript:**
  - `main-scripts.js` - Core application scripts
  - `prism.js` - Syntax highlighting engine
  - Bootstrap.js for Laravel Echo integration
- **Build System:** Vite configuration with asset manifest

#### Database & Models
- **User Model:** Sanctum-ready authentication model
- **Migrations:**
  - Users table with email verification
  - Cache table for application caching
  - Jobs table for queue management
- **Factories:** UserFactory for testing

#### Routing & Controllers
- **web.php:** Route definitions with authentication guards
- **PageController:** Dynamic page rendering through PageService
- **HomeController:** Dashboard/home page handling
- **Auth Controllers:** Complete authentication flow

#### Views & Layouts
- **layouts/html.blade.php:** Base HTML structure
- **page.blade.php:** Generic page rendering with BlockService
- **Error Pages:** Custom error layouts (minimal, layout)
- **Auth Views:** Login, register, password reset, email verification

#### Development Tools
- **DEVELOPERS.md:** Development kit instructions
- **README.md:** Comprehensive project documentation
- **.editorconfig:** Code style consistency
- **.github/copilot-instructions.md:** AI coding assistant guidelines
- **phpunit.xml:** Test configuration
- **composer.json/lock:** PHP dependencies (Laravel 12, CommonMark, etc.)
- **package.json/lock:** Node dependencies (Vite, Axios, etc.)

### Architecture Highlights

#### Service-Based Content Rendering
The framework implements a sophisticated content rendering pipeline:

1. **Content Source Determination:** PageService identifies content type (markdown, HTML, view, callback)
2. **Block Creation:** BlockService creates content blocks with preprocessing
3. **Markdown Processing:** CommonMark converts markdown to HTML
4. **Shortcode Processing:** Dynamic content injection via shortcodes
5. **View Rendering:** Blade templates with processed content
6. **Post-Processing:** Final HTML adjustments and optimizations

#### Extensibility Patterns
- **Service Registration:** Services can register pages, menus, and blocks
- **Callback-based Rendering:** Services provide rendering methods
- **View-based Blocks:** Laravel views as block content sources
- **Config-driven Pages:** Pages defined in configuration files
- **Trait-based Rendering:** Shared rendering logic via RenderableTrait

#### CMS-Agnostic Design
The framework is designed to work independently of any specific CMS:
- No direct CMS dependencies
- Platform detection for adaptive behavior
- Standalone Laravel application
- Subtree integration strategy for embedding in CMS packages

### Technical Stack
- **Framework:** Laravel 12
- **PHP:** 8.0+ (configured in composer.json)
- **Database:** SQLite default (MySQL/PostgreSQL supported)
- **Testing:** Pest PHP with Laravel integration
- **Frontend:** Vite + Vanilla JS (no heavy framework dependency)
- **Markdown:** League CommonMark with GitHub-flavored extensions
- **Syntax Highlighting:** Prism.js

### Testing Strategy
- Route-level functional tests
- HTML structure validation
- Visual test feedback with emoji indicators
- Expected error pattern handling for realistic test scenarios
- Test coverage for basic pages and authentication flows

---

## Development Guidelines for AI Agents

### When Working on This Codebase

1. **Service Architecture:** New features should typically be implemented as services extending `BaseService`
2. **Content Sources:** Support all content types: markdown files, views, callbacks, direct HTML
3. **Block Components:** Use BlockService for content rendering - it handles preprocessing and post-processing
4. **Configuration:** Page and block definitions belong in config files, not hardcoded
5. **Testing:** Add Pest tests for new routes and features
6. **Authentication:** Respect authentication-aware page states (`logged_in`, `auth_required`, etc.)

### Code Organization Principles

- **Services:** Core business logic and rendering (`app/Services/`)
- **Controllers:** Thin HTTP layer, delegate to services (`app/Http/Controllers/`)
- **Views:** Blade templates for presentation (`resources/views/`)
- **Config:** Application and page configuration (`config/`)
- **Helpers:** Global utility functions (`app/helpers.php`)

### Common Patterns

**Creating a New Service:**
```php
namespace Agnstk\Services;

class MyService extends BaseService {
    public function render(array $options = []): string {
        // Service logic
        return view('my-view', $data)->render();
    }
}
```

**Registering a Page:**
```php
// config/pages.php
'my-page' => [
    'enabled' => true,
    'uri' => '/my-page',
    'title' => 'My Page',
    'callback' => 'MyService@render',
    'menu' => ['enabled' => true, 'order' => 20],
]
```

**Creating a Block:**
```php
$blockService = app(\Agnstk\Services\BlockService::class);
$block = $blockService->create([
    'content' => $myContent,
    'title' => 'Block Title',
    'id' => 'my-block',
]);
echo $block->render();
```

---

## Future Development Considerations

### Planned Features (from commit messages and code structure)
- Admin interface for page/block management
- API routes for external integrations
- Enhanced theme system with multiple themes
- Security service implementation
- Manifest service for PWA support
- URL service for SEO-friendly routing

### Technical Debt & TODOs
- Complete SecurityService implementation (currently empty)
- Implement ManifestService for PWA features
- Add ConfigService functionality
- Develop TemplateService for advanced templating
- Expand ThemeService beyond basic layout support
- Complete UrlService for routing management

---

**Last Updated:** 2025-11-14  
**Git Commit:** a00ccba (Initial framework setup)  
**Repository:** [magicoli/agnstk](https://github.com/magicoli/agnstk)
