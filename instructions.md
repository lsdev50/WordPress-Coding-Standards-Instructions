
# WordPress Coding Standards - Global Setup (Windows)
This setup enforces WordPress best practices locally, works in all projects, and prevents bad code from going to production.

## 1. Requirements (Must be installed)
- PHP 7.4+
- Composer (global)

Verify: 
php -v
composer -V


## 2. Install PHPCS (supported version for WPCS)
composer global require squizlabs/php_codesniffer:"^3.9"


## 3. Install WordPress Coding Standards + Dependencies
composer global require wp-coding-standards/wpcs
composer global require phpcsstandards/phpcsutils
composer global require phpcsstandards/phpcsextra


## 4. Register WordPress Standards with PHPCS
phpcs --config-set installed_paths %APPDATA%\Composer\vendor\wp-coding-standards\wpcs


## 5. Confirm Everything is Installed
phpcs -i

Should show: `WordPress, WordPress-Core, WordPress-Docs, WordPress-Extra`


## 6. Usage Examples

### Check entire project
phpcs --standard=WordPress .


### Check a single file
phpcs --standard=WordPress index.php

### Check a theme
phpcs --standard=WordPress wp-content/themes/your-theme

### Auto-fix issues
phpcbf --standard=WordPress .


## 7. Set WordPress as Default Standard (optional)
phpcs --config-set default_standard WordPress

Then run:
phpcs .


## 8. Ignore vendor, node_modules, etc. (optional)
Create a `phpcs.xml` file inside the project root:

<?xml version="1.0"?>
<ruleset name="WP Rules">
  <rule ref="WordPress"/>
  <exclude-pattern>vendor/*</exclude-pattern>
  <exclude-pattern>node_modules/*</exclude-pattern>
  <exclude-pattern>wp-admin/*</exclude-pattern>
  <exclude-pattern>wp-includes/*</exclude-pattern>
</ruleset>

Then run:
phpcs


## 9. VS Code Setup (optional)
Install extension: **"phpcs" by Ioannis Kappas**

Settings example:
"phpcs.standard": "WordPress"


## 10. Git Pre-Commit Hook (block bad code)
Create `.git/hooks/pre-commit`:

#!/bin/sh
phpcs --standard=WordPress .
[ $? -ne 0 ] && echo "PHPCS found errors. Fix before commit!" && exit 1
exit 0

Make executable:
chmod +x .git/hooks/pre-commit


## Summary
- PHPCS checks code quality
- WPCS enforces WordPress best practices
- PHPCBF auto-fixes issues
- Works globally for all projects
