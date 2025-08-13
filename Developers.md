# Intro

Official [documentation](https://coolkit-technologies.github.io/eWeLink-API/#/en/PlatformOverview)

Possible API endpoints for standard role:

<img width="853" height="690" alt="image" src="https://github.com/user-attachments/assets/7c4bf94f-0272-4bf0-8bad-9c191ac28ff2" />


## Project statement

- MIT license (use it whatever you like but leave copyrights)
- main branch when commited used to be operative
- enable DEBUG = 1; in Constants to log every API requests with output and parameters to **debug.log**

## Structure of project

```lua
ewelinkApiPhp/
├── .github/
│   └── workflows/
│       └── ci.yml            # GitHub Actions matrix CI: PHP 7.4‑8.5, Composer install, tests & QA checks
├── src/
│   ├── Config.php            # Loads + merges runtime config (config.json ⇆ Constants) and persists updates
│   ├── Constants.php         # (APP IDs, secrets, SAVE_CONFIG_JSON, JSON_LOG_DIR, DEBUG, error codes)
│   ├── HttpClient.php        # Signs requests, exposes helper factories (Token, Devices, Home)
│   ├── Token.php             # OAuth flow: get/refresh/validate tokens, persist to `token.json`, security redirects{index=4}
│   ├── Utils.php             # Shared helpers – nonce/signature generation, config & JSON validation, pretty debug logger, security warnings
│   ├── Home.php              # Thin façade over **/v2/family** endpoints: caches family/room lists, exposes current family ID
│   └── Devices.php           # High‑level device API: discovery, live‑status, multi‑channel helpers, search & control wrappers
├── tests/
│   ├── ConstantsTest.php     # PHPUnit smoke tests for constant values (autoload‑dev excluded from classmap)
│   └── config/
│       ├── phpunit.xml.dist  # PHPUnit bootstrap, coverage & colours settings (run via `composer test`)
│       └── phpstan.neon.dist # PHPStan rules for static analysis (run via `composer stan`)
├── gateway.php               # Drop‑in demo gateway: composer‑autoload bootstrap → OAuth login → lists devices live in the browser
├── README.md                 
├── composer.json             # Package metadata, PSR‑4 map, QA scripts (`test`, `stan`, `cs`, `cs‑fix`)
├── LICENSE (MIT)             # MIT license text – do‑what‑you‑want, keep attribution
├── .gitignore                # Ignores vendor/, debug.log, *.json, IDE files, etc.
└── .gitattributes            # Normalises line endings & export settings for archives

```

All classes are located in src directory.

> [!TIP]
> .json files outputs will be saved by default in project_root. You can define directory in Constants.php.

## Configuration Options

You can configure the library in three ways, with each layer overriding the previous one:

1. **Constants.php**

   Ships with default values for your `APPID`, `APP_SECRET`, `REDIRECT_URL`, `EMAIL`, `PASSWORD`, `REGION`, `SAVE_CONFIG_JSON` and debug/log settings. These serve as your “fallback” if nothing else is provided.

2. **Config.json** 

> [!TIP]
> Only used when SAVE_CONFIG_JSON === true (default).

After a successful first‑time OAuth flow, your access tokens (and any edited defaults) are stored in config.json. On every run, `Config::load()` will merge this file on top of the constants, so you don’t need to re‑authenticate unless you delete or invalidate the file.

3. **Runtime Overrides** (best for mutli-site / multi-users)

   You can bypass both `Constants.php` and `config.json` by passing an associative array into the `HttpClient` constructor (or by calling `Config::setOverrides([...])` directly). These overrides get merged last, so you can point at a different user, region, or log directory without touching any files.

---

### Example in `gateway.php`

```php
<?php
use pjanisio\ewelinkapiphp\HttpClient;

// 1) Default (Constants + config.json)
$http = new HttpClient();

//To use runtime overrides (for example, different credentials for this run only):
 
     $overrides = [
    'APPID'        => 'your_app_id',
    'APP_SECRET'   => 'your_app_secret',
    'REDIRECT_URL' => 'https://yourdomain.com/ewelinkApiPhp/gateway.php',
    'EMAIL'        => 'you@domain.com',
    'PASSWORD'     => 'your_password',
    'REGION'       => 'eu',
    'JSON_LOG_DIR' => __DIR__ . '/json_logs', // must be writable
    'DEBUG'        => 0,
];
$http = new HttpClient($overrides);
```

## Contribution Guidelines

Thank you for your interest in contributing! Please follow these steps:

### 1. Fork the Repository
- Click the **Fork** button at the top-right of this page to create your own copy of the repository.

### 2. Work on the Code
- Clone your forked repository to your machine.
- Work on a code, test it via composer

Use composer commands to check code:

```
composer install        # install dependencies first if you already done it, omit
composer cs             # run sniffer, warnings allowed
composer cs-fix         # auto-fix (phpcbf)
```

### 3. Create pull request
- label it
- add reviewer

## CI test

Currently we tests:
- gateways of ewelink API,
- compatibility with php versions,
-  composer installation test with code style and [phpstan (level 3)](https://phpstan.org/user-guide/rule-levels)

Therefore before drafting a PR or making a commit to repo do:
(section scripts in See scripts section in [composer.json](https://github.com/PJanisio/ewelinkApiPhp/blob/main/composer.json))

```
composer install        # install dependencies first if you already done it, omit
composer cs             # run sniffer, warnings allowed
composer cs-fix         # auto-fix (phpcbf)
```

All tests are managed by [ci.yml](https://github.com/PJanisio/ewelinkApiPhp/blob/main/.github/workflows/ci.yml).

## Versioning

Versioning methodology inline with [semver](https://semver.org/)
