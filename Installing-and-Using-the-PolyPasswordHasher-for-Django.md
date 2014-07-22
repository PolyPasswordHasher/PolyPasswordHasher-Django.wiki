This page describes the basic setup and usage of the polypasswordhasher for django. The first section will describe how to configure a new or existing server to use with polypasshash; the second section will describe some management commands and extensions that can be applied to better the performance of the hasher in a server.

# Installation
This section describes breifly how to setup django_pph on a new or existing server
## New server.
To install and run django_pph in a new server you must do three basic steps:
1. Edit the settings.py file inside your configuration script
2. Run the server
3. Create a secret and add administrative accounts.

The upcoming subsections will describe these steps in depth.

### Configuring the settings file.
The settings file will contain the elements for every application that's installed. Django_pph specific settings are also set here. 

Here, we will describe the basic setup and, then, will describe the customizable settings for your application.

#### Basic setup.

In order to work, a Django PPH server must at least contain the following elements in the settings.py file:

```python
INSTALLED_APPS = (
    'django.contrib.auth',
     ...
     'django_pph',
)

PASSWORD_HASHERS = (
    'django_pph.hashers.PolyPasswordHasher',
    ...
)

CACHES={
    'default': {
        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
    },
    'pph': {
        'BACKEND': 'django.core.cache.backends.filebased.FileBasedCache',
        'LOCATION': 'pph_cache',
        'TIMEOUT': None,
    }
}

LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s',
        },
        'simple': {
            'format': '%(levelname)s %(message)s',
        },
    },
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': '/path/to/log.log',
            'formatter':'verbose',
        },
    },
    'loggers': {
        'django.security.PPH': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
}

```

#### Customization
After setting django pph, you can also modify some hasher-specific settings to meet your needs. The following list displays the possible parameters 

# Using