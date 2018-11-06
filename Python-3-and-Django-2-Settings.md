INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'compressor',
    'templatetag_handlebars',
    'django_client_logger',
    'userservice',
    'rc_django',
    'supporttools',
    'blti',
    'hx_toolkit',
    ADD 'django_user_agents',
    REMOVE 'django_mobileesp',
    'myuw.apps.MyUWConfig',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'userservice.user.UserServiceMiddleware',
    ADD 'django_user_agents.middleware.UserAgentMiddleware',
    REMOVE 'django_mobileesp.middleware.UserAgentDetectionMiddleware',
    'rc_django.middleware.EnableServiceDegradationMiddleware'
]