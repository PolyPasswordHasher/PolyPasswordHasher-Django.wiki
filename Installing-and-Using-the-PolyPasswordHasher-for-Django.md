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
After setting django pph, you can also modify some hasher-specific settings to meet your server's configuration. The following list displays the possible parameters 
* THRESHOLD: sets the minimum number of threshold accounts to unlock the store.
* PARTIALBYTES: sets the amount of bytes to leak from the hash in order to provide partial verification.
* SECRET_VERIFICATION_BYTES: this sets the number of bytes for the checksum to verify upon recombination. 
* SECRET_LENGTH: The length of the secret, this should match the length of the hash.

To set any of these values, you should overwrite them in your settings.py and in the PPH_SETTINGS variable. The following code listing shows an example of this:

```python
PPH_SETTINGS = (
    THRESHOLD = 2,
    PARTIAL_BYTES = 6,
)
```

Out of these fields, threshold and partial bytes are the ones that leave the most space for configuration. We will describe them next.

**Setting the threshold**
The threshold is a value that directly maps to the number of administrative users you want to consider in your server's configuration. 

For the PolyPasswordHasher, there exists two types of hashes: threshold and thresholdless. Threshold accounts are the ones that are able to unlock the store after a reboot. Because of this, it is important to only allow this capability to active and trusted users/administrators. 

If, for example, there are 5 administrators inside your server, a good idea is to set the threshold to 3 or 4, to ensure that after a reboot it is possible to unlock the store right away. You can look at [broken_link](broken) for more explanation about how to pick this value. Do not choose a threshold value higher than the number of trusted administrators of users or else it will be impossible to unlock the store after that.

**Setting the number of partial bytes**
Partial bytes provide partial verification. In essence we leak a part of the hash to allow users to login in case the threshold accounts take a while to respond upon a server reboot. The higher this number is set, the more information about the original hash is leaked, so try not to leak more information. However, if you set this value too low, it would be possible that someone can login with wrong credentials. A safe value for this is 4 bytes. 

You can learn more about partial bytes in this [broken_link](broken_link)

### Running the server and assigning a secret.
After the settings file is properly configured, we are able to use the server right away. In order to start the server we run the following admin command:

```bash
$ ./manage.py runserver
```

Once the server is running, we need to create the secret for the polypasswordhasher store. We create a secret and unlock the store for the first time by running the following command:

```bash
$ ./manage.py initialize_pph_context.py
```

Now we have a secret and the context is initialized. We can proceed to the last step. **Warning, using this command with an already running application could overwrite the secret and yield an inconsistent store**

### Adding threshold accounts.
Lastly, we want to create a number of threshold accounts higher than the threshold we configured in step one. We must issue the following commands for each user:

```bash
$ ./manage.py createsuperuser [username]
$ ./manage.py promote_user [username]
```

The first command creates an account and seccond command makes the account count towards the threshold. This should be repeated threshold-number of times.

Now we have a django_pph enabled application from scratch.

## Django_pph in an existing application (migration using south)

In case we already have a server running our Django application, we must migrate all of the information using south. In order to do this we must first install south:

```bash
$ pip install south
```

After a successful installation of south, we must add the following line to the settings.py file:

```python
INSTALLED_APPS = (
    'django.contrib.auth',
    ...
    'django_pph',
    'south',
)

SOUTH_MIGRATION_MODULES = {
    'auth' : 'django_pph.migrations'
}
```
This instructs south to search for the migration procedures for the authentication backend in the django_pph folder and installs both: django_pph and south to our server's applications. Remember that you must also add the config settings displayed in the previous section in order to have django_pph working.

Finally, in order to run the migration, we issue the following command

```bash
$ ./manage.py migrate auth
```

This will run our south migration script and leave the database in a consistent state. Threshold accounts in here are selected as the administrative accounts. **WARNING, consider backing up your database before this**

Now you have a complete setup of django_pph in your application.

# Using Django_pph.
In this section you can find extensions to the bare-bones installation of django_pph, as well as description of some administration commands that make it useful for maintaining your system. 

## Configuring the logger for break-in alerts
Here I will describe how to configure the logger to send emails when a possible break-in has been detected.

## Management commands
Here is a description of the management commands

