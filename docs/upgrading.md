[Back to the README](../README.md)

# Upgrading from 0.2.x

**Check `INSTALLED_APPS` for `"bootstrap3"` and `"drf_yasg"`.** Neither package is installed with the
dashboard any more, so a fresh install with either one still listed stops with
`ModuleNotFoundError`.

- `"bootstrap3"`: remove it. Keep it (and `pip install django-bootstrap3` yourself) only if your own
  templates use it.
- `"drf_yasg"`: if you want the Swagger and Redoc pages, install the extra,
  `pip install "django-simple-third-party-jwt-dev-dashboard[docs]"`; otherwise remove it.

**If you override the dashboard's templates**, three more things changed:

- The templates moved into the package's own folder, the usual Django layout. Move your overrides the
  same way and update their `{% extends %}` line:

  | 0.2.x | 0.3.0 |
  |---|---|
  | `templates/base.html` | `templates/django_simple_third_party_jwt_dev_dashboard/base.html` |
  | `templates/dashboard.html` | `templates/django_simple_third_party_jwt_dev_dashboard/dashboard.html` |
  | `templates/login.html` | `templates/django_simple_third_party_jwt_dev_dashboard/login.html` |
  | `{% extends "base.html" %}` | `{% extends "django_simple_third_party_jwt_dev_dashboard/base.html" %}` |

  An override left at the old name is simply ignored. In return, a `base.html` or `login.html` that
  belongs to your own site no longer replaces the dashboard's pages.
- The pages no longer use Bootstrap or jQuery: they bring their own CSS and plain JavaScript, and jQuery
  is not loaded any more. A `dashboard.html` or `login.html` of yours that relies on Bootstrap classes,
  `{% bootstrap_* %}` tags or `$` needs those back: load Bootstrap's CSS and jQuery in the
  `extra_head` block (see [Customizing the pages](dashboard.md#customizing-the-pages)), or move it to the new markup.
- `base.html` was rewritten. If you override it, start again from the new one.

Projects that only use the dashboard as it ships need nothing else. Optional clean-ups:

- Drop `SECURE_REFERRER_POLICY = "no-referrer-when-downgrade"` and `SECURE_CROSS_ORIGIN_OPENER_POLICY = None`:
  the dashboard now sends the headers Sign in with Google needs on its own pages, so the rest of your
  project can keep Django's safer defaults.
- Replace the hand-written `path()` lines with the `all_urls` include from the [quick start](../README.md#quick-start).
