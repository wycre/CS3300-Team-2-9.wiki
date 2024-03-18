## What is Bootstrap?
Bootstrap is a front-end framework that has prebuilt javascript and CSS components. Basically, you use their prebuilt components on your website instead of making your own. This saves a lot of time and is very convenient.

## Installing Bootstrap
1. Make sure you are in your virtual environment. [Found Here](https://github.com/wycre/CS3300-Team-2-9/wiki/GE02-%E2%80%90-1-%E2%80%90-Environment-Setup)
2. Next you install it with ``` pip install django-bootstrap5 ```
3. Add bootstrap to the downloaded apps in your settings.py file. It should look something like this (note bootstrap towards the bottom)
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
4. At the top of your base_template.html file, add ``` {% load django_bootstrap5 %} ```
It should look like this
```
{% load static %}
{% load django_bootstrap5 %}

<!DOCTYPE html>
```
5. Just below the <head> tag of your base_template, add these two lines of code. It needs to be in the head of the file
```
{% bootstrap_css %} 
{% bootstrap_javascript %}
```
6. This will allow you to start using bootstrap in your base_template and all the files that inherit from it

## Using Bootsrap
Bootstrap has a lot of different functionality, to get a full idea of all the things you can do, I would go to [Bootstrap's Website](https://getbootstrap.com/docs/4.0/components/alerts/)
or [W3Schools Tutorial](https://www.w3schools.com/bootstrap/default.asp)

I will go over some of what I found to be most useful though
### Buttons