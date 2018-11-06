INSTALLED_APPS = [

    `ADD 'django_user_agents',`

    `REMOVE 'django_mobileesp',`

]

MIDDLEWARE = [

    `ADD 'django_user_agents.middleware.UserAgentMiddleware',`

    `REMOVE 'django_mobileesp.middleware.UserAgentDetectionMiddleware',`

]

ALLOWED_HOSTS = [

]

REMOVE:
`DETECT_USER_AGENTS = {`
   `'is_tablet' : agent.detectTierTablet,`
   `'is_mobile': agent.detectMobileQuick,`
   `}`


