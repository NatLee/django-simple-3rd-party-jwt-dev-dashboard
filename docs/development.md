[Back to the README](../README.md)

# Example project and development

## Example project

[`example/`](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard/tree/main/example/django_simple_third_party_jwt_dev_dashboard_example)
is a small Django project set up exactly like the quick start. Besides `docker compose up` (see
[Try it first](../README.md#try-it-first-docker)), you can run it with your own Python:

```bash
git clone https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard.git
cd django-simple-3rd-party-jwt-dev-dashboard/example/django_simple_third_party_jwt_dev_dashboard_example
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

To try your own Google or Microsoft app, export its values before `runserver` (or `docker compose up`);
anything you leave unset is left to django-simple-3rd-party-jwt (see [Google and Microsoft login](settings.md#google-and-microsoft-login)):

```bash
export SOCIAL_GOOGLE_CLIENT_ID="<your-client-id>.apps.googleusercontent.com"
export SOCIAL_MICROSOFT_CLIENT_ID="<your-application-client-id>"
export SOCIAL_MICROSOFT_CLIENT_SECRET="<your-client-secret>"
```

`requirements.txt` installs the dashboard from PyPI. To run the example against your local checkout
instead, run `pip install -e ../..` afterwards. The Docker demo always uses the checkout.

## Development

```bash
git clone https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard.git
cd django-simple-3rd-party-jwt-dev-dashboard
pip install tox
tox -e py
```

`tox -e py` checks the package manifest and runs the tests with pytest. For a quicker loop, run
`pip install -e . pytest pytest-django` once and then `pytest tests`. The tests use
`tests/settings.py`, which follows the quick start, and run against the django-simple-third-party-jwt
release on PyPI. CI runs them on Python 3.8 to 3.14, once more with every dependency at the lowest
version `setup.py` allows (read from the package metadata), and also builds and checks the package.
tox tests the installed package rather than `src/`, so a template missing from the package fails the
page tests.

```text
src/django_simple_third_party_jwt_dev_dashboard/
    views.py       the dashboard page, session login and logout
    all_urls.py    every URL the dashboard needs, for one include()
    checks.py      the startup checks
    settings.py    DEV_DASHBOARD_SETTINGS, its defaults and the Simple JWT URL table
    compat.py      what is kept only for code written for 0.2.x, to be dropped in 1.0
    templates/django_simple_third_party_jwt_dev_dashboard/
                   base.html, dashboard.html, login.html, and the CSS and JavaScript they include
example/           the runnable example project and its Docker Compose demo
tests/             the test suite; tests/settings.py mirrors the quick start
docs/images/       screenshots for the README and the docs
```

`dev-reinstall.sh` (or `dev-reinstall.ps1` on Windows) rebuilds the sdist and reinstalls it into the
current environment.
