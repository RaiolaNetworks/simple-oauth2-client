# Easily add OAuth2 access to your projects

[![Latest Version on Packagist](https://img.shields.io/packagist/v/raiolanetworks/oauth.svg?style=flat-square)](https://packagist.org/packages/raiolanetworks/simple-oauth2-client)
[![GitHub Tests Action Status](https://img.shields.io/github/actions/workflow/status/raiolanetworks/oauth/run-tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/raiolanetworks/oauth/actions?query=workflow%3Arun-tests+branch%3Amain)
[![GitHub Code Style Action Status](https://img.shields.io/github/actions/workflow/status/raiolanetworks/oauth/fix-php-code-style-issues.yml?branch=main&label=code%20style&style=flat-square)](https://github.com/raiolanetworks/oauth/actions?query=workflow%3A"Fix+PHP+code+style+issues"+branch%3Amain)
[![Total Downloads](https://img.shields.io/packagist/dt/raiolanetworks/oauth.svg?style=flat-square)](https://packagist.org/packages/raiolanetworks/simple-oauth2-client)

This OAuth for Laravel package provides a simple and reusable integration for implementing OAuth authentication in Laravel projects. The main goal is to allow developers to extend and customize their application's authentication system without needing to modify their existing user models.

The package is designed to work flexibly with any user model that implements the Authenticatable interface, ensuring that it can be easily adapted to various projects without direct dependencies on a specific user model.

## Get to know us

[<img src="https://cdn-assets.raiolanetworks.com/dist/images/logos/logo-blue.svg" width="419px" />](https://raiolanetworks.com)

## Requirements

- PHP `8.2`, `8.3`, `8.4` or `8.5`
- Laravel `12.x` or `13.x`

> Using Laravel 11 or older? Stay on the `2.x` release line of this package — Composer will keep you on a compatible version automatically. See [UPGRADE](UPGRADE.md) for the `2.x` → `3.x` migration.

## Installation

You can install the package via composer:

```bash
composer require raiolanetworks/simple-oauth2-client
```

The next step is to configure the package using this command:

```bash
php artisan oauth:install
```

When this command is executed, the user will be guided through a series of steps to properly configure the necessary variables in both the configuration file and the environment file.

#### Steps in the installation process:

### Setting variables in the configuration file
- **Authenticatable model name**: Here you need to enter the name of the user management model used in the project, which must implement the `Authenticatable` interface.

- **Main guard name**: You should specify the name of the guard that handles the login process in the project.

- **Login route**: You need to provide the route defined in the project where the login process takes place.

- **Route name when callback is OK**: Here you indicate the name of your project path where the redirection will be made after a correct response from the provider.

- **Will you use the refresh token system in your app?**: Checking 'Yes' will allow the 'offline_access' scope to be added to the provider configuration. Which will allow the use of refresh token (as long as it is enabled in your OAuth provider).

### Other configuration values
- **`preserve_intended_url`**: After a successful callback the user is sent back to the URL they were trying to reach before being asked to authenticate, so a shared deep link survives the login. When no such URL was stored, they land on `redirect_route_name_callback_ok` as usual. Set it to `false` to always end at that route.

- **`throttle`** (`OAUTH_THROTTLE`, `20,1` by default): rate limit for the package routes, as `attempts,minutes` for Laravel's `throttle` middleware. It is counted per IP and shared by both routes, so each login uses two attempts, and users behind one NAT share it. Raise it if many people log in from the same network; an empty value disables it.

### Creation of variables in the .env file
- **OAuth base URL**: Enter the base URL of the OAuth provider, which will be used for authorization and authentication requests.

- **OAuth client ID**: Provide the unique identifier of the OAuth client, issued by the OAuth authentication service being used.

- **OAuth client secret key**: Enter the secret key associated with the OAuth client, which is used to validate the authentication between the client and the OAuth server.

- **Group source**: Which claim is handed to your group handler, `groups` (default) or `entitlements`. See [Groups or application entitlements](#groups-or-application-entitlements).

- **OAuth admin group name**: Specify the name of the user group with administrative privileges that will be managed within the OAuth system. With `OAUTH_GROUP_SOURCE=entitlements`, put the name of the admin entitlement here instead.

- **OAuth mode**: Select the mode of operation of the OAuth system, which will allow 3 modes: “OAUTH”, “PASSWORD” or “BOTH”.

- **OAuth route prefix**: Path prefix for the package routes, `oauth` by default, which serves them at `/oauth/request` and `/oauth/callback`. Set `OAUTH_ROUTE_PREFIX` to serve them elsewhere, for example `auth`. The redirect URI announced to the provider is `APP_URL` plus the callback route path, so it follows the prefix and the two can never disagree. Register that URI in your provider. It is rooted in `APP_URL` on purpose, never in the incoming request, so a reverse proxy terminating TLS, a spoofed `Host` header or serving the app under several hostnames cannot change what the provider is asked to match.

  `OAUTH_CALLBACK_URI` is deprecated and no longer read. It used to build the redirect URI while the route itself was fixed at `/oauth/callback`, so any other value produced a 404 after authenticating.

## IMPORTANT

~~~
If the process is not completed correctly or is aborted, the implementation and use of the package will result in errors, such as:

- Missing the new database table required to store OAuth user data.
- Incorrectly configured configuration file.
- Environment variables that are improperly defined or missing.
~~~

Once all steps are completed, the migrations will be automatically executed and the configuration file will be published.

You can publish different files:

#### Migrations
```bash
php artisan vendor:publish --tag="oauth-migrations"
```

#### Config file
```bash
php artisan vendor:publish --tag="oauth-config"
```

#### Translations
```bash
php artisan vendor:publish --tag="oauth-translations"
```

## Implementing the Package in the Project


Before starting to develop the workflow, it is recommended to understand how the package works when creating or modifying users and groups.

To achieve this, two interfaces have been created: [OAuthUserHandlerInterface](src/Contracts/OAuthUserHandlerInterface.php) and [OAuthGroupHandlerInterface](src/Contracts/OAuthGroupHandlerInterface.php). These interfaces can be implemented in the user model of your application, allowing you to override the `handleUser()` and `handleGroup()` methods, respectively.

There are also two predefined classes: [BaseOAuthUserHandler](src/Handlers/BaseOAuthUserHandler.php) and [BaseOAuthGroupHandler](src/Handlers/BaseOAuthGroupHandler.php), which implement these interfaces with default logic. These will serve as an example for the developer and will also help, if it is a simple application, for the package to work without having to overwrite anything.

#### How the default user handler identifies people

`BaseOAuthUserHandler` identifies the account by the provider subject (`sub`), which never changes, not by the email, which a person may be able to change in the provider. The email is only used the first time a subject logs in, to link it to an existing account, and only when the provider sends `email_verified: true` and that account is not linked to another subject yet. Otherwise the login is rejected rather than handing one person's account to whoever claims their email. A missing `sub` or an invalid email is rejected too.

A verified email change in the provider is copied to the account, unless another account already uses that email. An unverified one is ignored.

**authentik reports every email as unverified.** Its default `email` scope mapping always sends `email_verified: false`, because users can usually change their own email. With it, new people and already linked accounts log in normally, but an existing account that never logged in through OAuth is not linked by email: that login is rejected. To link them, send `email_verified: true` from a custom scope mapping, and only if emails in your authentik are verified or cannot be changed by users. Otherwise, link those accounts by hand by inserting their `sub` in the `oauth` table.

**Accounts pre-created with someone else's email.** By default, someone logging in for the first time with an unverified email that no account uses yet gets a new account with that email. If your application also lets people recover an account by email (password reset in `BOTH` or `PASSWORD` mode), the real owner of that address could later take over that account while its creator keeps logging in to it through the provider. In that case set `require_verified_email` to `true`, so logins without a verified email are rejected, and make the provider send `email_verified: true` for verified emails.

If you write your own user handler, keep the same rule: never resolve an account by email alone.

**IMPORTANT**

It is likely necessary to implement these interfaces to override the logic for handling the users and groups returned by the OAuth service.

However, **do not forget** to override the `user_handler` and `group_handler` variables in the [configuration file](config/oauth.php), specifying which model will override the interface methods.

```php
return [
    ...

    'user_handler'  => App\Models\User::class,
    'group_handler' => App\Models\User::class,
];
```

---

Once you have installed the package in your project, the next step is to configure your own login flow. This can be done through a button, link, or any other interface element that triggers a function in a controller. In this function, you'll implement the package and call the `request()` function:

```php
$authController = new OAuthController;
$authController->request();
```

### 1. Create a Controller to Handle OAuth Authentication

First, you'll need to create a controller that handles the OAuth authentication logic. You can use the `OAuthController` provided by the package or create your own controller. The main goal is to call the `request()` method from the package to start the OAuth authentication process.

##### Example Controller:

```php
<?php

namespace App\Http\Controllers;

use Raiolanetworks\OAuth\OAuthController;

class AuthController extends Controller
{
    public function loginWithOAuth()
    {
        $authController = new OAuthController;
        return $authController->request();
    }
}
```

### 2. Set Up a Login Route

In your routes file (`routes/web.php`), define a route that points to the controller you just created. This route will trigger the OAuth authentication process when the user interacts with the login button or link.

```php
use App\Http\Controllers\AuthController;

Route::get('/login/oauth', [AuthController::class, 'loginWithOAuth'])->name('login.oauth');
```

### 3. Create a Login Button or Link in the View

In your application's view (e.g., `resources/views/auth/login.blade.php`), add a button or link that points to the route you defined in the previous step. When the user clicks the button, the OAuth authentication process will begin.

```html
<a href="{{ route('login.oauth') }}" class="btn btn-primary">
    Log in with OAuth
</a>
```

### 4. Authentication Process

When the user clicks the button or link, a request will be sent to the `login()` function of the `AuthController`. From there, the controller will call the `request()` method of the package's `OAuthController`, which handles the OAuth authentication flow by redirecting the user to the OAuth provider for authorization.

Once the user completes the authorization process, the OAuth provider will redirect back to your application, where you can handle the response and authenticate the user in your system.

This will complete the integration of the OAuth package into your project, allowing you to set up a login flow that triggers the OAuth authentication process with a button or link.

### Other features

This section talks about certain functions of the package, which are good to know.

#### Groups or application entitlements

The group handler (`handleGroups()`) and the `OAuthTokenUpdated` event receive the names from one claim of the user, chosen with `OAUTH_GROUP_SOURCE` (`oauth.group_source`):

| Value | Claim | What it holds |
|---|---|---|
| `groups` (default) | `groups` | Directory groups of the user, shared by every application. Sent with the `profile` scope. |
| `entitlements` | `entitlements` | [Application entitlements](https://docs.goauthentik.io/add-secure-apps/applications/manage_apps) of the user, scoped to this application only. The package also requests the `entitlements` scope. |

Entitlements are an authentik feature (2024.12+), not part of standard OIDC. They let each application own its roles, so a directory group grants nothing in an application unless you bind it to one of its entitlements.

The two sources are never merged. In `entitlements` mode the directory groups are ignored entirely, so a group named like one of your entitlements cannot grant it, and a missing `entitlements` claim gives the handler an empty list, never the groups. An unknown value throws `InvalidArgumentException` rather than falling back to `groups`. The handler contract does not change: in `entitlements` mode, the `$groups` argument holds entitlement names.

To use entitlements in authentik:

1. Open the application, go to the **Application entitlements** tab and create the entitlements (for example `app-admin`). Bind each one to the users or groups that should have it.
2. Edit the OAuth2 provider and, under **Advanced protocol settings** > **Selected Scopes**, add `authentik default OAuth Mapping: Application Entitlements`. The provider only returns the claim when that mapping is selected **and** the client requests the scope. If either is missing, the claim is silently absent and every user ends up with no entitlements.
3. Set `OAUTH_GROUP_SOURCE=entitlements` and, if your handler uses it, `OAUTH_ADMIN_GROUP` to the admin entitlement name.

An already published `config/oauth.php` without the `group_source` key still honours `OAUTH_GROUP_SOURCE`, because the package config is merged underneath it.

**Switching an existing app to `entitlements`:** a refresh grant keeps the scopes of the original login, so users who were already logged in get no `entitlements` claim on renewal, and `OAuthTokenUpdated` carries an empty list until they log in again. If a listener of that event syncs or revokes roles, it would strip them in the meantime. Either make it only grant, or force a new login after switching.

The same mapping currently also sends a `roles` claim with the same names. The package reads `entitlements`.

#### Renew tokens

For token renewal, simply set the 'offline_access' variable in [the configuration file](config/oauth.php) to `true`; the package will handle the rest.

A [middleware](src/Middleware/OAuthTokenRenewal.php) is available that calls the `renew()` function of the `OAuthController`. This function checks whether the authenticated user has an OAuth token and if the expiration time has not passed. If the token has expired, it will determine if a refresh token is being handled. It will either generate a new token or reject and unauthenticate the user's session accordingly.

## Testing

```bash
composer test
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security Vulnerabilities

Please review [our security policy](../../security/policy) on how to report security vulnerabilities.

## Credits

- [Martín Gómez](https://github.com/soymgomez)
- [Víctor Escribano](https://github.com/victore13)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
