Developers always need to show a message after a form post etc. in the screen.
Without sending a data back to client ( if you are redirecting this is impossible) Django provides a way to pass message data to the client-side.


For example, when you send a create form post to a controller and if it is successful controller redirects to a listing page, but we want to show a temporary message about the add item was successful when the user sees the list page ( not the second time or after refreshing the list page).

Assuming we are using master page templates and inheriting them for pages.
Add below code just before the block content : 

         {% if messages %}
             {% for message in messages %}
                 <div class="alert alert-{{ message.tags }}" role="alert">
                     <button class="close">x</button>
                     {% message %}
                 </div>
             {% endfor %}
         {% endif %}


        ({% block content %}{% endblock %}):
        .....

This implementation will show if there is a message passed from server to the inherited page  

In the create func of the controller  : 

        from django.contrib import messages

         .....
         messages.success(request, f'Wellcome {uname}')






