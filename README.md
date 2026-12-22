<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/dashboard-dark.webp">
    <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/dashboard-light.webp" alt="The dev dashboard after a JWT login and a session login: a verified token split into header, payload and signature, its decoded claims, the session card, and the Google and Microsoft buttons">
  </picture>
</p>

<p align="center">
  <a href="https://pypi.org/project/django-simple-third-party-jwt-dev-dashboard/"><img src="https://img.shields.io/pypi/v/django-simple-third-party-jwt-dev-dashboard" alt="PyPI version"></a>
  <a href="https://pypi.org/project/django-simple-third-party-jwt-dev-dashboard/"><img src="https://img.shields.io/pypi/pyversions/django-simple-third-party-jwt-dev-dashboard" alt="Python versions"></a>
  <a href="https://www.djangoproject.com/"><img src="https://img.shields.io/badge/Django-4.0%2B-092E20?logo=django&amp;logoColor=white" alt="Django 4.0+"></a>
  <a href="https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/actions/workflows/test.yml"><img src="https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <a href="https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

A hidden developer page for your Django project's login. Sign in with a username and password, with Google or with Microsoft, and watch the dashboard refresh, verify and decode the token, before you have written a single line of frontend.

It is the companion of [django-simple-3rd-party-jwt](https://github.com/NatLee/django-simple-3rd-party-jwt), which does the actual "Google / Microsoft account → JWT" work. This package brings the pages to try it with.

> **Development only.** The dashboard shows your OAuth client IDs, its login view skips CSRF checks,
> and it keeps tokens in the browser's `localStorage`. Mount it on a hidden URL and keep it out of
> production, for example by adding its routes only when `DEBUG` is on.

## What you can try

- **Log in both ways**: as a Django session, or as a JWT kept in `localStorage`.
- **Google and Microsoft**: the real sign-in buttons, answering with a JWT.
- **Read the token**: header, payload and signature in colour, and the decoded claims below.
- **Refresh and verify**: on every visit, or with **Refresh now**.
- **See what went wrong**: every card says what state it is in and what the server answered.
- **Checked at start-up**: `manage.py check` names a path that does not line up, and how to fix it.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/gallery/login-error.webp" alt="The login page after a wrong password: JWT login did not work: No active account found with the given credentials" width="100%">
      <br><b>Login page</b><br>A wrong password, with the server's own answer
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/gallery/phone.webp" alt="The dashboard on a phone, in the light and the dark theme" width="100%">
      <br><b>On a phone</b><br>Follows the light or dark theme of the system
    </td>
  </tr>
</table>

## Try it first (Docker)

No Django project needed: the example project runs in a container.

```bash
git clone https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard.git
cd django-simple-3rd-party-jwt-dev-dashboard/example
docker compose up --build
```

Open <http://localhost:8000/api/__hidden_dev_dashboard/> and log in as `demo` / `demo-pass-123`.
Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop it and `docker compose down` to throw it away.

## Installation

```bash
pip install django-simple-third-party-jwt-dev-dashboard
```

Needs Python 3.8+ and Django 4.0+. It also installs Django REST framework and
django-simple-third-party-jwt, which brings Simple JWT. For the optional Swagger and Redoc pages, install
the `docs` extra instead: `pip install "django-simple-third-party-jwt-dev-dashboard[docs]"` (see
[API docs](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/settings.md#api-docs-swagger-and-redoc)).

> **Upgrading from 0.2.x?** Check `INSTALLED_APPS` for `"bootstrap3"` and `"drf_yasg"` first: see the [upgrade notes](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/upgrading.md).

## Quick start

Three steps in a Django project, for example a new one from `django-admin startproject mysite`.

**1. Settings.** Add this to the end of `settings.py`:

```python
INSTALLED_APPS += [
    "rest_framework",
    "django_simple_third_party_jwt",  # Google and Microsoft login
    "django_simple_third_party_jwt_dev_dashboard",  # this dashboard
]

# Paths without a leading slash
DEV_DASHBOARD_SETTINGS = {
    "dashboard_url": "api/__hidden_dev_dashboard",
    "jwt_token_url": "api/auth/token",
    "jwt_refresh_url": "api/auth/token/refresh",
    "jwt_verify_url": "api/auth/token/verify",
    "admin_url": "admin",  # the navbar's Admin link: your project's admin
}
JWT_3RD_PREFIX = "api"  # Google and Microsoft routes live under /api/auth/...
LOGIN_REDIRECT_URL = "/" + DEV_DASHBOARD_SETTINGS["dashboard_url"]  # where a Microsoft login lands
```

**2. URLs.** Add one line to `urls.py` (a new project's `urls.py` already imports `path`):

```python
from django.urls import include

urlpatterns += [
    path("", include("django_simple_third_party_jwt_dev_dashboard.all_urls")),
]
```

That serves the dashboard, Simple JWT's token, refresh and verify views, and the Google and Microsoft
routes, all at the paths from step 1. Your own `admin/` stays where it is.

**3. Run it:**

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://localhost:8000/api/__hidden_dev_dashboard/> and log in with the user you just created.
Username and password logins work right away; Google and Microsoft need [their settings](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/settings.md#google-and-microsoft-login).

If a path does not line up, `runserver` and `manage.py check` tell you which one and how to fix it
(see [startup checks](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/settings.md#startup-checks)).

## Documentation

| Document | What's in it |
|---|---|
| [Using and customizing the dashboard](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/dashboard.md) | What each button does and who answers it, overriding templates, colours and JavaScript |
| [Settings](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/settings.md) | `DEV_DASHBOARD_SETTINGS`, startup checks, Google and Microsoft credentials, Swagger and Redoc, wiring the URLs by hand |
| [Upgrading from 0.2.x](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/upgrading.md) | Dropped packages, templates that moved |
| [Example project and development](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/docs/development.md) | Running the example with your own Python, tests, what is in which file |

## License

[MIT](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/blob/main/LICENSE)

The Microsoft logo on the sign-in button is Microsoft's trademark. The package ships Microsoft's own file
for sign-in buttons, unaltered, as its
[Sign in with Microsoft branding guidelines](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-branding-in-apps)
provide it.
