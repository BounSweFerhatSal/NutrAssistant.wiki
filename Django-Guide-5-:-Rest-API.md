Django provides  "restframework" for Restful API 

The steps below are for creating a REST API app and add to project : 

1. Install the framework : 

        $ pip install djangorestframework

2. Add the API app to the project:

        $ python manage.py startapp myapi

3. Add app to the Intalled_Apps of projects setting.py:

        INSTALLED_APPS = [
             'NA_WebApp.apps.NaWebappConfig',
             'NA_RestApi.apps.NaRestapiConfig', <----- here
             'crispy_forms',
             'django.contrib.admin',
             'django.contrib.auth',]
    
     And add the below setting to the same file (settings.py) : 

         REST_FRAMEWORK = {
             # Use Django's standard `django.contrib.auth` permissions,
             # or allow read-only access for unauthenticated users.
             'DEFAULT_PERMISSION_CLASSES': (
                 'rest_framework.permissions.IsAuthenticated',),

         }
 



4.Add the main URL routing of API app to the projects urls.py:


         urlpatterns = [
                path('admin/', admin.site.urls),
                path('', include('NA_WebApp.urls')),
                path('api/', include('NA_RestApi.urls')), <---- here

5. Create the "urls.py" file under Rest App's folder  
6. Add some paths to that Rest App's urls.py :
 
        from django.urls import path
        from . import views

        urlpatterns = [
            path('test/', views.test, name='NA_RestApi-test'),
            path('test/subfolder', views.testsubfolder, name='NA_RestApi-testsubfolder'),

         ]


7. Create the "serializers.py" file under Rest App's folder  
8. Add some serializer functions in the "serializers.py"

         from rest_framework import serializer
         from NA_WebApp.models import Recipe

         class RecipeSerializer(serializers.ModelSerializer):
             class Meta:
                 model = Recipe
                 fields = ('id', 'title', 'prepTime', 'cookTime', 'difficulity', 'description')

9.Add a function to the views.py : 

         from django.http import JsonResponse
         from django.shortcuts import render
         from rest_framework.decorators import api_view

         from NA_RestApi.serializers import RecipeSerializer
         from NA_WebApp.models import Recipe


         @api_view(['GET', 'POST'])
         def test(request):
             if request.method == 'GET':
        
                      recipes = Recipe.objects.all()
                      serializer = RecipeSerializer(recipes, many=True)
                      return JsonResponse(serializer.data, safe=False)



 
 