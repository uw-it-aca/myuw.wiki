
Prerequisites

    A Python installation (2.5 or greater)
    pip or easy_install
    git

Step-by-step

    If you don't have it already, install virtualenv:

    $ pip install virtualenv

    if you don't have pip, you may be able to:

    $ easy_install virtualenv

     

    Checkout the master of the myuw project:

    $ git clone git@github.com:uw-it-aca/myuw.git OR https://github.com/uw-it-aca/myuw.git

    Turn myuw into a virtualenv:

    $ virtualenv  myuw   

    Activate your virtualenv:

    cd myuw
    source bin/activate

    Install required Python packages with pip:

    $ pip install -r requirements.txt

    If you receive errors with the above, ensure you have lib32z1-dev, libxslt1-dev, libxml2-dev, and python-dev installed. 

    Create a django project in the myuw dir:

    $ django-admin.py startproject project .

    That '.' at the end is important!

    Modify at least the following settings in project/settings.py:
        INSTALLED_APPS
        (add: 'south', 'compressor', 'restclients', 'templatetag_handlebars', 'myuw', 'userservice', 'django_client_logger', 'supporttools')

        Add to your MIDDLEWARE_CLASSES:

            'userservice.user.UserServiceMiddleware',


        Add to TEMPLATE_CONTEXT_PROCESSORS (may not exist in current django versions, so entire list):

            TEMPLATE_CONTEXT_PROCESSORS = (
            'django.contrib.auth.context_processors.auth',
            'django.core.context_processors.debug',
            'django.core.context_processors.i18n',
            'django.core.context_processors.media',
            'django.core.context_processors.static',
            'django.core.context_processors.tz',
            'django.contrib.messages.context_processors.messages',
            'django.core.context_processors.request',
            'myuw.context_processors.has_less_compiled'
            )
        Add: 
           AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'
           USERSERVICE_ADMIN_GROUP = 'g'

        Change TIME_ZONE to 'America/Los_Angeles'
    
Map urls to the myuw_mobile app by adding the following to urlpatterns in project/urls.py:


    url(r'^support', include('supporttools.urls')),
    url(r'^restclients', include('restclients.urls')),
    url(r'^users', include('userservice.urls')),
    url(r'^logging', include('django_client_logger.urls')),
    url(r'^', include('myuw.urls')),


    $ python manage.py syncdb
    $ python manage.py migrate

    You should now be able to run your development server:

    $ python manage.py runserver 0.0.0.0:<your port>

