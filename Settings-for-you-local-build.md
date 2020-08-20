### Get a python 3 virtual env: "/usr/local/bin/virtualenv3 ."

### Create a new project directory: "django-admin.py startproject project ."

### Update project/settings.py

   `INSTALLED_APPS = [ `
   `(Add the following)   `
    `'uw_oidc', `
    `'compressor', `
    `'django_client_logger', `
    `'userservice', `
    `'rc_django',`
    `'supporttools',`
    `'blti',`
    `'hx_toolkit',`
    `'django_user_agents',`
    `'myuw.apps.MyUWConfig',`
    `'django_prometheus',`
    `'webpack_loader',`
    `]`

   `MIDDLEWARE = [`
    `'django_prometheus.middleware.PrometheusBeforeMiddleware',`
    `'django.middleware.security.SecurityMiddleware',`
    `'django.contrib.sessions.middleware.SessionMiddleware',`
    `'django.middleware.common.CommonMiddleware',`
    `'django.middleware.csrf.CsrfViewMiddleware',`
    `'uw_oidc.middleware.IDTokenAuthenticationMiddleware',`
    `'django.contrib.auth.middleware.AuthenticationMiddleware',`
    `'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',`
    `'django.middleware.gzip.GZipMiddleware',`
    `'userservice.user.UserServiceMiddleware',`
    `'django_user_agents.middleware.UserAgentMiddleware',`
    `'rc_django.middleware.EnableServiceDegradationMiddleware',`
    `'django_prometheus.middleware.PrometheusAfterMiddleware',      `
    `]`

    ALLOWED_HOSTS = ['axd3.s.uw.edu'] (or your host)
    TIME_ZONE = 'America/Los_Angeles'
    USE_TZ = True
    COMPRESS_ENABLED = False
    COMPRESS_OFFLINE = False
    COMPRESS_ROOT = "../static/"
    STATIC_ROOT = '../static/'
    STATIC_URL = '/static/'
    MEDIA_ROOT = "../statics/hx_images"
    MEDIA_URL = "/uploaded_images/"
    THRIVE_OUTPUT = "/hx_toolkit_output"
    ENV = 'localdev'

    SUPPORTTOOLS_PARENT_APP = "MyUW"
    SUPPORTTOOLS_PARENT_APP_URL = "/"
    MYUW_ENABLED_FEATURES = []
    USERSERVICE_VALIDATION_MODULE = "myuw.authorization.validate_netid"
    USERSERVICE_OVERRIDE_AUTH_MODULE = "myuw.authorization.can_override_user"
    RESTCLIENTS_ADMIN_AUTH_MODULE = "myuw.authorization.can_proxy_restclient"

    In TEMPLATES context_processors, add:
        'supporttools.context_processors.supportools_globals',
        'supporttools.context_processors.has_less_compiled',

    WEBPACK_LOADER = {
    'DEFAULT': {
        'CACHE': not DEBUG,
        'BUNDLE_DIR_NAME': '../static/myuw/', # must end with slash
        'STATS_FILE': os.path.join('../static/', 'myuw-webpack-stats.json'),
        'POLL_INTERVAL': 0.1,
        'TIMEOUT': None,
        'IGNORE': [r'.+\.hot-update.js', r'.+\.map'],
        'LOADER_CLASS': 'webpack_loader.loader.WebpackLoader',
        }
    }

    from django.urls import reverse_lazy
    LOGIN_URL = reverse_lazy('saml_login')
    LOGOUT_URL = reverse_lazy('saml_logout')

    MYUW_DISABLE_ACTIONS_WHEN_OVERRIDE = False
    REMOTE_USER_FORMAT = "uwnetid"

    MOCK_SAML_ATTRIBUTES = {
    'uwnetid': ['javerage'],
    'affiliations': ['student', 'member', 'alum', 'staff', 'employee'],
    'eppn': ['javerage@washington.edu'],
    'scopedAffiliations': ['student@washington.edu', 'member@washington.edu'],
    'isMemberOf': ['u_test_group', 'u_test_another_group',
                   'u_astratest_myuw_test-support-admin'],
    }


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
