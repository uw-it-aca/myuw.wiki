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

REMOVE:
DETECT_USER_AGENTS = ...

   


