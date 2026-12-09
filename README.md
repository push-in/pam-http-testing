<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <img src=".github/assets/banner-light.svg" width="880" alt="pam-http-testing: Exercise your PAM HTTP application without opening a socket.">
</picture>

**Exercise your HTTP application without opening a socket.**<br>
In-memory requests and fluent response assertions for applications built with `pushinbr/pam-http`.

[![Packagist](https://img.shields.io/packagist/v/pushinbr/pam-http-testing?label=packagist&color=f53003)](https://packagist.org/packages/pushinbr/pam-http-testing)
![PHP 8.5](https://img.shields.io/badge/php-8.5-777bb4)
[![CI](https://img.shields.io/github/actions/workflow/status/push-in/pam-http-testing/ci.yml?branch=main&label=ci)](https://github.com/push-in/pam-http-testing/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/push-in/pam-http-testing?color=1f6feb)](LICENSE)

[Install](#install) · [Quick example](#quick-example) · [API](#api) · [Docs](#docs) · [Issues](https://github.com/push-in/pam-http-testing/issues)

</div>

<a id="install"></a>
## <picture><img src=".github/assets/icons/terminal.svg" width="22" height="22" alt=""></picture> Install

Add it as a development dependency, with PHPUnit if the project does not have it yet (projects from `pam init my-api --template api` do):

```sh
pam composer require --dev pushinbr/pam-http-testing phpunit/phpunit
pam test
```

<a id="quick-example"></a>
## <picture><img src=".github/assets/icons/code.svg" width="22" height="22" alt=""></picture> Quick example

```php
<?php

declare(strict_types=1);

use Nimbus\App;
use Pam\Http\Request;
use Pam\Http\Response;
use Pam\Http\Testing\TestClient;
use PHPUnit\Framework\TestCase;

final class PingTest extends TestCase
{
    public function test_ping_endpoint(): void
    {
        $app = new App();
        $app->get('/api/ping', static fn (Request $request, Response $response): Response => $response->json(['message' => 'pong']));

        (new TestClient($app))
            ->get('/api/ping')
            ->assertSuccessful()
            ->assertJson(['message' => 'pong']);

        // The assertions throw on failure; count them so PHPUnit does not report the test as risky.
        $this->addToAssertionCount(1);
    }
}
```

Save it as `tests/PingTest.php` and run `pam test`. The client accepts any `Pam\Contracts\Http\ApplicationInterface`: `Nimbus\App` above, the application a Nimbus project returns from `bootstrap/app.php` (`new TestClient(require __DIR__ . '/../bootstrap/app.php')`), or `Pam\App` from the older `pushinbr/pam-http`. The old `Pam\Testing\TestClient` and `Pam\Testing\TestResponse` names remain available as aliases.

<a id="what-you-can-build"></a>
## <picture><img src=".github/assets/icons/sparkle.svg" width="22" height="22" alt=""></picture> What you can build

- Fast controller and middleware tests
- JSON, headers, status, and validation assertions
- Regression suites for routes without network flakiness

| | |
| --- | --- |
| **Role** | Testing toolkit |
| **Execution path** | PHPUnit-compatible in-memory HTTP harness |
| **This repository owns** | Application-level HTTP test ergonomics |
| **Boundary** | Transport, TLS, proxy, and kernel behavior still require integration tests |

<a id="api"></a>
## <picture><img src=".github/assets/icons/code.svg" width="22" height="22" alt=""></picture> API

| Surface | Methods |
| --- | --- |
| `TestClient` | `request()`, `get($target, $headers)`, `postJson($target, $payload, $headers)` |
| `TestResponse` | `assertStatus()`, `assertSuccessful()`, `assertHeader()`, `assertJson()`, `assertJsonPath()`, `header()`, `json()` |

```php
$client = new Pam\Http\Testing\TestClient($app);
$client->get('/users/42')
    ->assertSuccessful()
    ->assertJsonPath('id', '42');
```

<a id="docs"></a>
## <picture><img src=".github/assets/icons/book.svg" width="22" height="22" alt=""></picture> Docs

- [PAM HTTP documentation](https://push-in.github.io/pam-docs/packages/http/)
- [PAM HTTP](https://github.com/push-in/pam-http)
- [Changelog](CHANGELOG.md)

<a id="pam-ecosystem"></a>
## <picture><img src=".github/assets/icons/plug.svg" width="22" height="22" alt=""></picture> Part of the PAM ecosystem

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/pam-wordmark-dark.svg">
  <img src=".github/assets/pam-wordmark-light.svg" height="56" alt="PAM">
</picture></p>

PAM runs PHP natively on servers, desktops and phones. This repository is one piece of it.

| [**PAM**](https://github.com/push-in/pam) | [**PAM Desktop**](https://github.com/push-in/pam-desktop) | [**PAM Native**](https://github.com/push-in/pam-native) | [**Ecosystem**](https://github.com/push-in/pam#ecosystem) |
| --- | --- | --- | --- |
| the runtime and CLI | native desktop apps in PHP | native Android and iOS apps in PHP | every official package and plugin |

<sub>Docs: [push-in.github.io/pam-docs](https://push-in.github.io/pam-docs/introduction/) · [Issues](https://github.com/push-in/pam-http-testing/issues)</sub>

<p align="center"><sub><a href="LICENSE">Apache License 2.0</a>: use, modify and distribute for any purpose, including commercially · Made in Brazil by Pushin</sub></p>
