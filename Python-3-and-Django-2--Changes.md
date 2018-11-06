## project/settings.py

You need to make a fresh virtualenv with:
    /usr/local/bin/virtualenv3

    INSTALLED_APPS = [

        ADD 'django_user_agents',

        REMOVE 'django_mobileesp',

    ]

    MIDDLEWARE = [

        ADD 'django_user_agents.middleware.UserAgentMiddleware',

        REMOVE 'django_mobileesp.middleware.UserAgentDetectionMiddleware',

    ]

    Replace () with [] in ALLOWED_HOSTS

    REMOVE: DETECT_USER_AGENTS = ...


## urls.py

from django.urls import include, re_path

    urlpatterns = [

    re_path(r'^saml/', include('uw_saml.urls')),

    re_path(r'^support', include('userservice.urls')),

    re_path(r'^logging', include('django_client_logger.urls')),

    re_path(r'^logging', include('rc_django.urls')),

    re_path(r'^', include('myuw.urls')),

    ]

