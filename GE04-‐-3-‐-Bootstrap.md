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
### Buttons as Links
The primary purpose of buttons in our projects was using them to link to a different page
```
<a class="btn btn-primary" href="{% url 'project_detail' i.id %}">View</a>
```
This code has a primary button as the link to the project_detail page\
You start by setting it as an "a" class ``` <a class=```\
Next you declare the type of button ```"btn btn-primary" ```\
A primary is used here, but another good example for this one would be ```"btn btn-link"```\
You then set the link itself using href. My link goes to 'project detail' and it passes in i.id, the identification for i
```
href="{% url 'project_detail' i.id %}"
```
Finally, you put the text that will appear on the button, in this case "View" and then end the tag ```View</a>```\
That will give you a button that links to a different page

### Cards
Cards are a nice way of separating out something that repeats a lot, in this example it shows all the different projects in a portfolio. I will be basing it off of this code.
```
    {% for i in projects %}
        <div class="card">
            <div class="card-header"> {{ i.title }} </div>
            <div class="card-body"> 
                <a class="btn btn-primary" href="{% url 'project_detail' i.id %}">View</a>
                <a class="btn btn-primary" href="{% url 'update_project' i.id %}">Update</a>
                <a class="btn btn-primary" href="{% url 'delete_project' i.id %}">Delete</a>
            </div> 
        </div>
        <br>
    {% endfor %}
```
This code is looping through all the projects contained in the list "projects"
The line ```<div class="card">``` declares a card\
This line ```<div class="card-header"> {{ i.title }} </div>``` declares the next part as a "card-header" which sections it off from the body.
i.title is a member of i, so whatever is contained in i.title will be shown in the head of the card\
This line ```<div class="card-body">``` declares the body of the card as what comes after\
Everything else is just the body itself or ending the tags