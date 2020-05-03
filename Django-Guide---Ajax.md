# Django Guide - Ajax Usage 

### GET / POST method : 

To distinguish the method used to call the view from client-side us this in the view :

    
      if request.method == 'GET':
          # <view logic>
          return HttpResponse('result is me!')

      elif request.method == 'POST':
          # <view logic>
          sonuc = json.loads(request.POST.get('data', ''))

          return HttpResponse('You Send Me this : ' + sonuc['key1'])


### Cross-Site Request Forgery protection : 

Each ajax post call must send the 'X-CSRFToken' in the header !

To get the csrf token from the cookies use the JS cookie lib (https://github.com/js-cookie/js-cookie/)

      var csrftoken = Cookies.get('csrftoken'); 
      $.ajax({
            headers: {'X-CSRFToken': csrftoken},
            method: "POST",
            url: 'ajaxpost',
            data: {'data': JSON.stringify({'key1': 'value1', 'key2' : 'value2'})},
        });

Read more from [here](https://docs.djangoproject.com/en/dev/ref/csrf/#module-django.middleware.csrf).

### Get The Data At Server Side

  First you need this : 

     import json

  Then get the data in the view fnc :

      sonuc = json.loads(request.POST.get('data', ''))
      return HttpResponse('You Send Me this : ' + sonuc['key1'])


