1. You will add the next part for your portfolio app in a branch called `Sprint01`
    - If you haven't created the `Sprint01` branch yet, you can create it and switch to it:
```sh
git checkout -b Sprint01
```

2. Activate your virtual environment:
```sh
source djvenv/bin/activate
```

3. Inside your `django_project` directory, create the portfolio app:
```sh
django-admin startapp portfolio_app
```

4. Edit your `settings.py` file in the `django_project` directory to add the portfolio app to the INSTALLED_APPS list:
```sh
INSTALLED_APPS = [
# ...
'django.contrib.auth',
'django.contrib.contenttypes',
'django.contrib.sessions',
'django.contrib.messages',
'Django.contrib.staticfiles',
# Add your app name here
'portfolio_app', 
]
# Add support for authenticating users
AUTHENTICATION_BACKENDS = [
'django.contrib.auth.backends.ModelBackend',
]
```

5. After adding the portfolio app, commit the changes to your local Git repository:
```sh
git add .
git commit -m "Added portfolio app"
```
6. Push the changes to GitHub:
```sh
git push origin Sprint01
```
