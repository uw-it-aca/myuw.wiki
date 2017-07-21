These directions will get you started with the Django development server, running MyUW as javerage.

Prerequisites

    A Python installation 2.7
    pip or easy_install
    git

Step-by-step

If you don't have it already, install virtualenv:

    pip install virtualenv

if you don't have pip, you may be able to:

    easy_install virtualenv

     

Checkout the master of the myuw project:

    git clone https://github.com/uw-it-aca/myuw.git 

OR

    git clone git@github.com:uw-it-aca/myuw.git

Turn myuw into a virtualenv:

    virtualenv  myuw   

Activate your virtualenv:

    cd myuw
    source bin/activate

Install required Python packages with pip:

    pip install -r requirements.txt

If you receive errors with the above, ensure you have lib32z1-dev, libxslt1-dev, libxml2-dev, and python-dev installed. 

Create a django project in the myuw dir:

    django-admin.py startproject project .

That '.' at the end is important!

Modify at least the following settings in project/settings.py:

For INSTALLED_APPS, add: 
        (add: 'compressor', 'rc_django', 'django_mobileesp', 
              'templatetag_handlebars', 'myuw', 'userservice',
              'django_client_logger', 'supporttools')

        'compressor',
        'rc_django',
        'django_mobileesp',
        'templatetag_handlebars',
        'myuw',
        'userservice',
        'django_client_logger',
        'supporttools',

        You need to use MIDDLEWARE_CLASSES instead of MIDDLEWARE.  Add these:

            'django.contrib.auth.middleware.RemoteUserMiddleware',  
            'userservice.user.UserServiceMiddleware',
            'django_mobileesp.middleware.UserAgentDetectionMiddleware',
            'rc_django.middleware.EnableServiceDegradationMiddleware',

       The full list should look something like:
    MIDDLEWARE_CLASSES = [                                                      
        'django.middleware.security.SecurityMiddleware',                        
        'django.contrib.sessions.middleware.SessionMiddleware',                 
        'django.middleware.common.CommonMiddleware',                            
        'django.middleware.csrf.CsrfViewMiddleware',                            
        'django.contrib.auth.middleware.AuthenticationMiddleware',              
        'django.contrib.messages.middleware.MessageMiddleware',                 
        'django.middleware.clickjacking.XFrameOptionsMiddleware',               
        'django.contrib.auth.middleware.RemoteUserMiddleware',                  
        'django_mobileesp.middleware.UserAgentDetectionMiddleware',            
        'userservice.user.UserServiceMiddleware',                               
        'rc_django.middleware.EnableServiceDegradationMiddleware',            
    ]    

        Below that add:

            AUTHENTICATION_BACKENDS = ( 'django.contrib.auth.backends.RemoteUserBackend', )

        In TEMPLATES:
            'OPTIONS': {                                                            
              'context_processors': [                                             
                  'django.template.context_processors.debug',                     
                  'django.template.context_processors.request',                   
                  'django.contrib.auth.context_processors.auth',                  
                  'django.contrib.messages.context_processors.messages',          
                  'myuw.context_processors.has_less_compiled'

              ],                                                                  
          },     
           
        Add: 
           AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'
           USERSERVICE_ADMIN_GROUP = 'g'

           MEDIA_URL = '/media/'
           MEDIA_ROOT = 'media/'
           STATIC_URL = '/static/'
           STATIC_ROOT = 'static/'
           MYUW_ADMIN_GROUP = []
           RESTCLIENTS_ADMIN_GROUP = []
           MAILMAN_COURSEREQUEST_RECIPIENT = ""

        Change TIME_ZONE to 'America/Los_Angeles'
    
    In addition, certain functionality may be disabled by default.  Too enable, add or modify:

     MYUW_ENABLED_FEATURES = []

To enable teaching page add 'instructor_schedule' in the list.
To enable instructor textbooks add 'instructor_textbooks' to this list.

If you're not running your dev server on your local computer, you'll need to update your ALLOWED_HOSTS setting.  If you're on ipe.cac, it should be this:

    ALLOWED_HOSTS = ['ipe.cac.washington.edu']

Add include to your imports in project/urls.py:

    from django.conf.urls import url, include

Map urls to the myuw_mobile app by adding the following to urlpatterns in project/urls.py:

    url(r'^support', include('userservice.urls')),
    url(r'^logging', include('django_client_logger.urls')),
    url(r'^', include('myuw.urls')),

Migrate your database:

    python manage.py migrate

You should now be able to run your development server:

    REMOTE_USER=javerage python manage.py runserver 0.0.0.0:<your port>


