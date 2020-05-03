# How to Create and Develop a Web Application Using Django

Assumptions : 

OS: Linux 
IDE: PyCharm 
DB : PostgreSQL

1. Create the Django project (SocialChefPrj) with Pycharm ( it creates virtual env automatic )
2. Create the web app in the project :

    ` $ python manage.py startapp scwebapp`

3. Add App to Installed apps setting :
    in the settings.py file :

    INSTALLED_APPS = [`
        `'scwebapp.apps.ScwebappConfig', // add this line 

4. Configure the main URL path of the web app :
    put below codes the SocialChefPrj/urls.py file :

        from django.contrib import admin
        from django.urls import path, include // add the include

        urlpatterns = [
            path('admin/', admin.site.urls),
            path('',include('scwebapp.urls')) // add this line to route to the '' path
            # alternative :
            # path('socialwebapp/',include('scwebapp.urls')) // add this line to route to the 'socialwebapp' path
        ]
 

5. Add a urls.py file to app folder and add codes below :

    from django.urls import path
    from . import views

    urlpatterns = [
        path('', views.home, name='scwebapp-home'),
        # path('about/', views.about, name='scwebapp-about'), //use this to add another route
    ]
 

6. Place static files and folders ( css,js,images etc)

    6.1 - create "static" folder under the app folder :
    6.2 -  in that "static" folder create a folder using the same name of the app :
             result will be :  scwebapp/static/scwebapp
    6.3 - create a css,js,images.. folders under this folder :
             result will be :
                scwebapp/static/scwebapp/css
                scwebapp/static/scwebapp/js
                scwebapp/static/scwebapp/images
                ....


7. Create a base template file :

    7.1  Create the "templates" folder in the app folder ( not in the project there is already one there !)
    7.2  in that "templates" folder create a folder using the same name of the app :
            result will be : scwebapp/templates/scwebapp

    7.3  Create a base.html file  :

        {% load static %} // this is so important to use css,js vb folders
        <!DOCTYPE html>
        <html lang="en">
        <head>
            //this is how to link css files in static folder :
            <link rel="stylesheet" href="{% static 'scwebapp/css/style.css' %}" />
            <link rel="shortcut icon" href="{% static '/scwebapp/images/favicon.ico' %}" />
        </head>
        <body>
         {% block content %}{% endblock %} // here is the content area which other pages will use
        </body>
        </html>

         note : if you will use an html theme this were you will organize the general layout
                add scripts & css links meta tags etc.


8. Create A contentxxxx.html page :

        In the "templates" create the contentxxxx.html ( e.g : dashboard.html)
        add codes below :

            {% extends 'scwebapp/base.html' %}
            {% load static %} // this is so important to use css,js vb folders
            {% block content %}
                ...
                <img src="{% static 'scwebapp/images/intro.jpg' %}" alt="" />
                ...
                .. html codes here
                ...
             {% endblock content %}

9. Create a home view in the views.py :

    from django.shortcuts import render

    def home(request):
        # return HttpResponse('<h1>Blog Home Page</h1>')
        # context = {'posts': posts} // the data ( get it from db / models )
        # return render(request, 'scwebapp/home.html', context)
        return render(request, 'scwebapp/home.html', {'title' : 'Title of the blog'})


10. Use links as below:

        <a href="{% url 'scwebapp-recipes' %}" title="Recipes">

        here the 'scwebapp-recipes' name corresponds to the url pattern in the urls.py file under app folder :

        urlpatterns = [
            path('', views.home, name='scwebapp-home'),
            path('recipes/', views.recipes, name='scwebapp-recipes'),
            # path('about/', views.about, name='scwebapp-about'),
        ]

11. Connect to Postgre database

    In terminal run commands to be able to use postgre:

        $ sudo apt-get install libpq-dev ( what is it : it contains a minimal set of `PostgreSQL`_ binaries and headers requried for building 3rd-party applications for `PostgreSQL`_.)
        then run :
        $ pip install psycopg2-binary ( not the pip install psycopg2 , explictly tell to use 'binary')


    Set default database connection parameters in settings.py :


    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'SocialChef_DB',
            'USER' : 'postgreusr',
            'PASSWORD' : '30071985',
            'HOST' : '127.0.0.1',
            'PORT': '5432'
        }
    }

12. Create The Models

    .............
    ..........


13. Migrate models to db :

    13.1. First Create the migration
            run :
            $ python manage.py makemigrations scwebapp

            then to migrate them to db , run :
                $ python manage.py migrate

    13.2.  create a user who can login to the admin site :
            run :
            $ python manage.py createsuperuser ( ex: admin , admin@nomail.com pass=30071985)

    13.3. Make the app (scwebapp) modifiable in the admin :

            We need to tell the admin that Question objects have an admin interface.
            To do this open the scwebapp/admin.py file, and edit it to look like this:

                from django.contrib import admin
                from .models import ModelClassName

                admin.site.register(ModelClassName)