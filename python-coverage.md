pip install pytest

pip install pytest-django

pip install pytest-cov

pip install mixer

create - pytest.ini

[pytest]

DJANGO_SETTINGS_MODULE = XXX.test_settings

addopts = --nomigrations --cov=. --cov-report=html

create .coveragerc (hidden file)

[run]

omit = 

	*apps.py,

	*migrations/*,

	*settings*,

	*tests/*,

	*urls.py,

	*wsgi.py,

	manage.py,

