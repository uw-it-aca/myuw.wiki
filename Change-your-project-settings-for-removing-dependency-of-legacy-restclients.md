1. replace 'restclients' with 'rc_django' in INSTALLED_APPS
2. replace 'restclients.middleware.EnableServiceDegradationMiddleware' with  'rc_django.middleware.EnableServiceDegradationMiddleware' in MIDDLEWARE_CLASSES if you have it.
3. remove restclients from urls.py
4. Run 'pip uninstall uw-restclients'

You would need to uninstall the old restclients.  
Or rebuild your virtualenv.