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
.
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions pipeline: runs PHPUnit & lint on push/PR
├── src/                        # PSR‑4–autoloaded library code
│   ├── Config.php              # Loads and validates API credentials & endpoints
│   ├── HttpClient.php          # Wraps eWeLink REST calls (token management, retries)
│   ├── Devices.php             # Device service: fetch list, read status, send control commands
│   ├── WebSocket.php           # WebSocket client for realtime device updates
│   └── Utils.php               # Shared helper methods (e.g. JSON handling, logging)
├── tests/                      # PHPUnit tests
│   ├── ConfigTest.php          # Tests Config loading & error conditions
│   ├── HttpClientTest.php      # Tests HTTP request/response flows & token refresh
│   ├── DevicesTest.php         # Tests device‑related methods (list, status, control)
│   └── WebSocketTest.php       # Tests WebSocket connect/receive logic
├── .gitattributes              # Git attribute settings (EOL normalization, diff drivers)
├── .gitignore                  # Local ignores (e.g. vendor/, debug.log, *.cache)
├── LICENSE                     # MIT license text
├── README.md                   # Project overview, install & basic usage examples
├── composer.json               # Package metadata, PSR‑4 autoload rules & dependencies
├── gateway.php                 # Example “gateway” script showing quick end‑to‑end use
└── debug.log                   # HTTP debug output (generated when DEBUG=1; git‑ignored)
```

All classes are located in src directory.

> [!TIP]
> .json files outputs as well as `config.json` will be saved by default in project_root. You can define directory in Constants.php.

## Configuration Options

You can configure the library in three ways, with each layer overriding the previous one:

1. **Constants.php**  
   Ships with default values for your `APPID`, `APP_SECRET`, `REDIRECT_URL`, `EMAIL`, `PASSWORD`, `REGION`, and debug/log settings. These serve as your “fallback” if nothing else is provided.

2. **config.json**  
   After a successful first‑time OAuth flow, your access tokens (and any edited defaults) are stored here. On every run, `Config::load()` will merge this file on top of the constants, so you don’t need to re‑authenticate unless you delete or invalidate the file.

3. **Runtime Overrides**  
   For one‑off or per‑script settings you can bypass both `Constants.php` and `config.json` by passing an associative array into the `HttpClient` constructor (or by calling `Config::setOverrides([...])` directly). These overrides get merged last, so you can point at a different user, region, or log directory without touching any files.

---

### Example in `gateway.php`

```php
<?php
use pjanisio\ewelinkapiphp\HttpClient;

// 1) Default (Constants + config.json)
$http = new HttpClient();

// 2) With runtime overrides
$overrides = [
    'EMAIL'  => 'anotheruser@example.com',
    'REGION' => 'us',
    // any supported config keys…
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
