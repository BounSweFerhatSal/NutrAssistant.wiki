Django has a unique way to provide a url path for static media files : 
it serves a URL path for a physical folder for the static  media files such as images, videos etc. 
 
To have an accessible URL path in your app for those media files, follow the steps below:

1.  In settings.py  add  :+1: 

    
      `MEDIA_ROOT = os.path.join(BASE_DIR, 'media')`     
      `MEDIA_URL = '/media/'`

2.  In urls.py of the project ( not the app! this is in the same folder with setttings.py) add following codes:

      `from django.conf import settings`     
      `from django.conf.urls.static import static`


    `urlpatterns = [`   
        `path('admin/', admin.site.urls),`   
        `path(...., ......))`   
    `]`   
    `if settings.DEBUG:`   
          `urlpatterns = static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT) + urlpatterns `   

3. use it in a model , for example as an image path : 

      `image = models.ImageField(default='default.jpg', upload_to='profile_pics')`

4. be careful how to use an image filed of a model in template : 

      `<img src={{ user.profile.image.url }} alt="" title="click to upload a profile image." id="img_Avatar"/>`