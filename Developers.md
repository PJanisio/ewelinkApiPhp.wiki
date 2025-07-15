# Technical stuff goes here

Here you can find my thoughts about the class and possibilities to enhance in the future.

Additionally there will be some doubts that [docu](https://coolkit-technologies.github.io/eWeLink-API/#/en/PlatformOverview) doesnt tells off and maybe you can verify this :)

## Project statements

- main branch when commited used to be operative (Till now I made it :))
- enable DEBUG = 1; in Constants to log every API requests with output and parameters to **debug.log**

## Structure of project

``` rust
ewelinkApiPhp/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions – PHPUnit | PHPStan | PHPCS
│
├── src/                              # Production code (PSR-4)
│   ├── Constants.php
│   ├── Devices.php
│   ├── Home.php
│   ├── HttpClient.php
│   ├── Token.php
│   ├── Utils.php
│   └── WebSocketClient.php
│
├── tests/                            # Test-suite & static-analysis configs
│   ├── config/
│   │   ├── phpunit.xml.dist          # PHPUnit config (uses ConstantsTest.php)
│   │   └── phpstan.neon.dist         # PHPStan config
│   │
│   ├── ConstantsTest.php             # Stubbed Constants for test runs
│   ├── HttpClientGatewayTest.php     # REST gateway reachability tests
│   └── WebSocketResolveTest.php      # WebSocket URL-builder test
│
├── .gitignore
├── composer.json
├── README.md
└── LICENSE
```

All classes are located in src directory.

.json files outputs will be saved by default in project_root. You can define directory in Constants.php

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
