# HTML Templates
1. In the portfolio_app folder make a folder titled “templates”
2. In the templates folder make a folder called “portfolio_app”
3. In this new templates/portfolio_app/ folder, make two files called base_template.html and index.html

```
portfolio_app/
 | - templates/
      | - portfolio_app
           | - base_template.html
           | - index.html
 | - __init__.py
 | - admin.py
 | - ...
```

4. In base_template.html add the following code
   Don't worry about understanding it at this point, it will be explained at a later time

```
{% load static %}


<!DOCTYPE html>
<html lang="en">
 <head>
   <title>UCCS CS Students</title>
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1">
   <title>Bootstrap demo</title>
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-4bw+/aepP/YC94hEpVNVgiZdgIC5+VKNBQNGCHeKRQN+PtmoHDEXuppvnDJzQIu9" crossorigin="anonymous">
 </head>


 <body>
   <div class="container-fluid">


     <!-- Navbar-->
     <nav class="navbar navbar-expand-lg bg-body-tertiary">
       <img src="{% static 'images/uccs_logo.gif' %}">
       <div class="container-fluid">
         <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
           <span class="navbar-toggler-icon"></span>
         </button>
         <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
           <div class="navbar-nav">
             <!--  {% url 'index' %}  is defined in url path to dynamically create url -->
             <a class="nav-link active" aria-current="page" href="{% url 'index' %}">Home</a>
             <a class="nav-link" href="#">Menu 2</a>
             <a class="nav-link" href="#">Menu 3</a>
             {% if user.is_authenticated %}
               <a class="nav-link" href="{% url 'logout' %}?next={{ request.path }}">Logout {{user}}</a>
             {% else %}
               <a class="nav-link" href="'login'?next={{ request.path }}">Login </a>
             {% endif %}
           </div>
         </div>
       </div>
     </nav>


       <div class="col-sm-10">
         <!-- add block content from html template -->
         {% block content %}
         {% endblock %}
       </div>
     </div>
   </div>
 </body>
</html>
```

5. In the index.html file, put the following code in
```
<!-- inherit from base.html-->
{% extends "portfolio_app/base_template.html" %}


<!-- Replace block content in base_template.html -->
{% block content %}
<h1>Computer Science Portfolios</h1>


<h2>More to come from [and your name goes here]</h2>


{% endblock %}
```

6. Restart the server and go to http://127.0.0.1:8000
   You should see the server with a navigation bar at the top

7. Update your git version and push to the remote repository once it's working

## Possible Issues
1. Code not formatting correctly
   Install the Django Template extension, this should help it format without issues

2. If you get an issue when you restart the server saying "NoReverseMatch at /"
   The issue is with line 35 in the base_template.html file, the "login" line
   To solve it, at least temporarily, you can either remove the line or change it from 
```
<a class="nav-link" href="{% url 'login' %}?next={{ request.path }}">Login</a>
```
to
```
<a class="nav-link" href="'login'?next={{ request.path }}">Login</a>
```


# Static Files
1. In the portfolio folder (not portfolio_app), make a directory called "static"
2. In this folder, make a folder called "images"
3. Download this: https://brand.uccs.edu/sites/g/files/kjihxj1416/files/inline-images/uccs-signature-email.gif and put it in the images folder with the title uccs_logo.gif

The names must be exact to work with this line of provided code from earlier
```
<img src="{% static 'images/uccs_logo.gif' %}">
```

Next settings.py has to be updated so Django can find the static file
4. In settings.py, update it to import os
```
import os

from pathlib import Path
```

   Then add this near the bottom so Django knows where to find the file
```
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/


STATIC_URL = 'static/'


STATICFILES_DIRS = [
os.path.join(BASE_DIR, 'static')
]


MEDIA_URL = '/images/'
```

5. Refreseh the server and go back to http://127.0.0.1:8000 and you should see the UCCS logo in the top left
6. Version the sprint01 branch and update the remote repository
7. Merge the branches without deleting sprint01, then tag the code