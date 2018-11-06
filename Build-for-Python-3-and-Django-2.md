### Get a python 3 virtual env: "/usr/local/bin/virtualenv3 ."

### Create a new project directory: "django-admin.py startproject project ."

### Update project/settings.py

    INSTALLED_APPS = [
        (Add the following)
        'compressor',
        'templatetag_handlebars',
        'django_client_logger',
        'userservice',
        'rc_django',
        'supporttools',
        'blti',
        'hx_toolkit',
        'django_user_agents',
        'myuw.apps.MyUWConfig',

    ]

    MIDDLEWARE = [
        (Add the following)
        'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',
        'userservice.user.UserServiceMiddleware',
        'django_user_agents.middleware.UserAgentMiddleware',
        'rc_django.middleware.EnableServiceDegradationMiddleware'
    ]

    Replace () with [] in ALLOWED_HOSTS

    REMOVE: DETECT_USER_AGENTS = ...


### Update project/urls.py

from django.urls import include, re_path

    urlpatterns = [
        re_path(r'^saml/', include('uw_saml.urls')),
        re_path(r'^support', include('userservice.urls')),
        re_path(r'^logging', include('django_client_logger.urls')),
        re_path(r'^logging', include('rc_django.urls')),
        re_path(r'^', include('myuw.urls')),
    ]
