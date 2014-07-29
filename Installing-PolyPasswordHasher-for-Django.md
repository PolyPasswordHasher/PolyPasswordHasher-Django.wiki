This page describes the basic setup and usage of the
[polypasswordhasher](http://polypasshash.poly.edu) for Django (or Django_pph).
The document is organized in two sections. The first section will describe how
to configure a new or existing server to use with the
[polypasswordhasher](http://polypasshash.poly.edu), while the second will
describe some management commands and extensions that can be applied to enhance
the performance of the hasher in a server.

In order to use Django_pph, there needs to be an installation, configuration
and initialization of the hasher. Afterwards, some commands are available to
manage the way the hasher handles different user accounts depending on the
level of trust and their privilege. 

* [Installation](#installation)
  * [Getting the sources](#getting_sources)
  * [Configuring the settings file](#settings file)
  * [Creating threshold accounts](#account_setup)
    * [Adding threshold accounts in a new server](#new_server)
    * [Adding threshold accounts in an existing application (migration using south)](#south)
* [Conclusion](#usage)


<a name="installation"/>
# Installation

In order to use Django_pph, there are two steps.   First, one must [install the
source files for the software](#getting_sources) and [select PolyPasswordHasher
in the Django settings file](#settings_file).   After this is complete, then
[create accounts](#set_threshold), if you have a new server, or [migrate an
existing password database](#south) and you are done!

The following steps will walk you through the process.

<a name="getting_sources" />
### Getting the sources

The sources can be downloaded
[here](https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/archive/master.zip).
After downloading, uncompress and copy the django_pph folder to the root of
your application.

```bash

$ wget https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/archive/master.zip
...
$ unzip master.zip
...
$ cp -r PolyPasswordHasher-Django-master/django_pph/ my_django_project/
```

Now, we move on to the configuration step. 

<a name="settings file" />
### Configuring the settings file.

The settings file will contain the elements for every application that's
installed. Django_pph specific settings are also set there. 

First, we will describe the basic setup to have a vanilla django_pph
application running. Afterwards, we will focus on setting
polypasswordhasher-specific settings to tailor the hasher to our needs. 



##### Basic setup.

In order to work, a Django PPH server must at least contain the following
elements in the settings.py file:

```python

# add django_pph to the INSTALLED APPS
INSTALLED_APPS = (
    'django.contrib.auth',
     ...
    'django_pph',
)

# set the django hasher as the default hasher, make it appear in the top
# of the list
PASSWORD_HASHERS = (
    'django_pph.hashers.PolyPasswordHasher',
    ...
)


# We will add a custom cache object ('pph') to store the shares locally.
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

# this is a default logger configuration with a file handler, you can copy
# all of this over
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
            # set this path to a location specific to your project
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


##### Customization
After setting django pph, you can also modify some hasher-specific settings to meet your server's configuration. The following list displays the possible parameters 
* THRESHOLD: sets the minimum number of threshold accounts to unlock the store. The default is 3.
* PARTIALBYTES: sets the amount of bytes to leak from the hash in order to provide partial verification. The default value is 4.
* SECRET_VERIFICATION_BYTES: this sets the number of bytes for the checksum to verify upon recombination. For this, the default value is 4.
* SECRET_LENGTH: The length of the secret, this should match the length of the hash. The default value is 32.

To set any of these values, you should overwrite them in your settings.py inside the PPH_SETTINGS variable. The following code listing shows an example of this:

```python
PPH_SETTINGS = (
    THRESHOLD = 2,
    PARTIAL_BYTES = 6,
)
```

Out of these fields, threshold and partial bytes are the ones that leave the
most space for configuration. Secret length and secret verification bytes offer
little space to play and we advise to leave them in their default setup. Having
said this, we will describe threshold and partial_bytes next.

**Setting the threshold**

The threshold is a value that directly maps to the number of administrative
users you want to consider in your server's configuration. 

For the PolyPasswordHasher, there exists two types of hashes: threshold and
thresholdless. Threshold accounts are the ones that are able to unlock the
store after a reboot. Because of this, it is important to only allow this
capability to active and trusted users/administrators. 

If, for example, there are 5 administrators inside your server, a good idea is
to set the threshold to 3 or 4, to ensure that after a reboot it is possible to
unlock the store right away. You can look at [the
FAQ](https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/wiki/Frequently-Asked-Questions#threshold_value)
for more explanation about how to pick this value. Do not choose a threshold
value higher than the number of trusted administrators of users or else it will
be impossible to unlock the store.

**Setting the number of partial bytes**

Partial bytes provide partial verification. In essence, we leak a part of the
hash to allow users to log-in when the store is locked. This is useful in case
the threshold accounts take time to respond upon a server reboot. The higher
this number is set, the more information about the original hash is leaked.
However, if you set this value too low, it could be possible that someone can
log-in with wrong credentials. A safe value for this is four to six bytes. 

You can learn more about partial bytes in [the
FAQ](https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/wiki/Frequently-Asked-Questions#partial_bytes_value).

<a name="configure_logger" />
###### Configuring the logger for break-in alerts

The django_pph application uses the default Django logger in order to notify
the administrator of certain errors and break-in attempts. One feature of this
logger is to send messages of certain level (e.g. error) as an e-mail
notification. By doing this, we are able to know when events such as a
database-leak has occurred. 

In this section we will provide an example configuration of the Django_pph
logger that notifies administrators of break-in scenarios by sending an email.
The following code snipped is to be modified in the original settings.py and
inside the logger variable:

```python
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': '/path/to/log.log',
            'formatter':'verbose',
        },
        'mail_admins': {
             'level': 'ERROR',
             'class': 'django.utils.log.AdminEmailHandler'
    },
    'loggers': {
        'django.security.PPH': {
            'handlers': ['mail_admins'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
```

Also, you might want to set the following variable:

```python
SERVER_EMAIL = '[application]@[domain].com'
```

This sets the form field of the email in the Django application, and it will
allow you to know exactly which server detected a compromise.

Some versions of Django require that you unset the DEBUG variable in order to
work.



<a name="account_setup" />
# Creating Threshold accounts

The last step to configure our application is to create a series of threshold
accounts that can unlock the store after rebooting. In new servers, we need to
create a secret and immediately create new accounts. In the case of existing
servers, we can use an automated script to update the existing hashes to work
with Django_pph.

If you are installing Django_pph in an already existing server, jump to the
[next section](#south).

<a name="new_server"/>
### (For New Password Databases Only!) Installing Django_pph.

To install and run Django_pph in a new server you must create a series of
threshold accounts. To achieve this, you must run the server, create accounts
and promote them to threshold status. The upcoming section will describe these
steps in depth

<a name="set_secret" />
##### Running the server and assigning a secret.

After the settings file is properly configured, we are able to use the server
right away. In order to start the server we run the following administrator
command:

```bash
$ ./manage.py runserver
```

Once the server is running, we need to create the secret for the
polypasswordhasher store. We create a secret and unlock the store for the first
time by issuing the following command:

> **Warning, using this command with an already running application could
> overwrite the secret and yield an inconsistent store**

```bash
$ ./manage.py initialize_pph_context
```

Now we have a secret and the context is initialized. We can proceed to the last
step. 


<a name="set_threshold" />
##### Adding threshold accounts.

Lastly, we want to create a number of threshold accounts higher than the
threshold we configured in step one. We must issue the following commands for
each user:

```bash
$ ./manage.py createsuperuser [username]
$ ./manage.py promote_user [username]
```

The first command creates an account and second command makes the account count
towards the threshold. This should be repeated threshold-number of times.
Notice that you could create non-superuser accounts with another command (e.g.
the administrator console) and then promote them in the same way.

Congratulations! Now we have a django_pph enabled application from scratch.   

**Skip the next section and go to the conclusion!**



<a name="south" />
### (Migrating An Existing Password Database)  Creating threshold accounts in an existing application

> **WARNING, consider backing up your database before running the migration script**

In order to migrate an existing password database to be stored with
PolyPasswordHasher, we leverage a tool called south. To use south, it must
first be installed:

```bash
$ pip install south
```

After installing south, you must add the following lines to the settings.py file:

```python
INSTALLED_APPS = (
    'django.contrib.auth',
    ...
    'django_pph',
# New line to add south
    'south',
)

# Add this block also
SOUTH_MIGRATION_MODULES = {
    'auth' : 'django_pph.migrations'
}
```

This instructs south to search for the migration procedures for the
authentication backend in the django_pph folder and installs both, django_pph
and south, to our server's applications. Remember that you must also add the
config settings displayed in the previous section in order to have django_pph
working.

Finally, in order to run the migration, we issue the following command

```bash
$ ./manage.py migrate auth
```

This will run our south migration script in the user database and leave it in a consistent state. Threshold accounts in here are selected as the administrative accounts by default. 


Congratulations! Now you have a complete setup of django_pph in your application.

<a name="usage" />
# Conclusion.

After setup, you are able to log in for both types of accounts seamlessly while
being protected by PolyPasswordHasher.

Now that you have a Django_pph-enabled application up and running, you can now
take a look at the [administration
commands](https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/wiki/Command-Reference)
to understand how to manage accounts and leverage extra capabilities provided.

You might also want to take a look at the the [frequently asked
questions](https://github.com/PolyPasswordHasher/PolyPasswordHasher-Django/wiki/Frequently-Asked-Questions)
page.
