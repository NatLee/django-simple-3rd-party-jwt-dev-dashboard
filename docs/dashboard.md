[Back to the README](../README.md)

# Using and customizing the dashboard

## What you can try

| Try this | How | Served by |
|---|---|---|
| Session login and logout | **Session Login** on the login page, **Session Logout** in the top bar | this dashboard |
| JWT login | **JWT Login** (or Enter) on the login page; the tokens go to `localStorage` | Simple JWT |
| Refresh and verify | every dashboard visit, or **Refresh now**: the token is refreshed, verified and decoded | Simple JWT |
| Google login | the **Sign in with Google** button | django-simple-3rd-party-jwt |
| Microsoft login | **Sign in with Microsoft**, which comes back with a JWT | django-simple-3rd-party-jwt |
| JWT logout | **JWT Logout** forgets the stored tokens | your browser |
| Admin, Swagger, Redoc | top bar links, shown while their pages are served | your project; [API docs](settings.md#api-docs-swagger-and-redoc) |

Each card says what state it is in (not logged in, checking, verified, rejected) and, when something
fails, what the server answered:

![The login page after a wrong password: "JWT login did not work: No active account found with the given credentials"](https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/login-error.webp)

The pages follow your system's light or dark theme and fit a phone screen:

![The dashboard on a phone, in the light and the dark theme](https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/main/docs/images/phone.webp)

## How it fits with django-simple-3rd-party-jwt

This package only brings pages. The work happens in two other places:

- [Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/) issues, refreshes and verifies
  tokens for username and password logins.
- [django-simple-3rd-party-jwt](https://github.com/NatLee/django-simple-3rd-party-jwt) turns a Google
  credential or a Microsoft sign-in into the same kind of token pair. It serves
  `/<JWT_3RD_PREFIX>/auth/google/token` and `/<JWT_3RD_PREFIX>/auth/microsoft/...`.

The dashboard is a set of buttons wired to those URLs, so you can see the whole flow working in your
project. Its CSS, plain JavaScript and the Microsoft logo ship inside the package; only Google's Sign-In
script comes from the internet.

## Customizing the pages

The pages are three templates you can override from your project's templates folder, under
`django_simple_third_party_jwt_dev_dashboard/`: `base.html` (top bar, side card, shared JavaScript),
`dashboard.html` and `login.html`. For example, `templates/django_simple_third_party_jwt_dev_dashboard/dashboard.html`
that starts with `{% extends "django_simple_third_party_jwt_dev_dashboard/base.html" %}` replaces the
dashboard page and keeps the rest.

- **Blocks** in `base.html`: `title`, `extra_head` (extra `<style>` or `<script>`), `content`, and
  `aside` (the side column; `{{ block.super }}` keeps the Google and Microsoft card).
- **Styles** live in the template `django_simple_third_party_jwt_dev_dashboard/dashboard.css` (next to the pages) and use
  CSS variables, so a few lines in `extra_head` can recolour everything:
  `<style>:root { --dd-accent: #0a7c55; }</style>`.
- **JavaScript** functions you can call from your own templates: `show_verified_token(token, message)`,
  `show_login_error(xhr)`, `refresh_stored_token()`, `get_jwt_using_google_credential(response)` and
  `logout()`. No JavaScript library is loaded, so bring your own in `extra_head` if you need one.
