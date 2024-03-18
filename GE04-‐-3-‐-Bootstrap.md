## What is Bootstrap?
Bootstrap is a front-end framework that has prebuilt javascript and CSS components. Basically, you use their prebuilt components on your website instead of making your own. This saves a lot of time and is very convenient.

## Installing Bootstrap
1. Make sure you are in your virtual environment. [Found Here](https://github.com/wycre/CS3300-Team-2-9/wiki/GE02-%E2%80%90-1-%E2%80%90-Environment-Setup)
2. Next you install it with ``` pip install django-bootstrap5 ```
3. Add bootstrap to the downloaded apps in your settings.py file. It should look something like this
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # added bootstrap5
    'django_bootstrap5',
    # added my app
    'portfolio_app',
]
```
4.