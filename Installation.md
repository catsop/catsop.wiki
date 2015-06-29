# Steps
1. Follow the [CATMAID installation instructions](http://catmaid.org/installation.html), until (excluding) `pip install -r pip-frozen`. To keep things separated from other installations, pick a different name for the virtual environment, e.g, 'catsop'.
2. `workon catsop` (this will be needed whenever you install or run CATSOP).
3. Clone and install python-sopnet:
  `git clone https://github.com/catsop/python-sopnet`
  `cd python-sopnet`
  `git submodule update --init`
  `./setup.py install`
4. Clone and install celery-sopnet:
  `git clone https://github.com/catsop/celery-sopnet`
  `./setup.py install`
5. Continue with [CATMAID installation instructions](http://catmaid.org/installation.html), starting from `pip install -r pip-frozen`, until (including) step 9.
6. Add CATSOP configuration to CATMAID's `django/projects/mysite/settings/py`:
```
## Catsop configuration
SOPNET_BACKEND_TYPE = 'postgresql'
SOPNET_CATMAID_HOST = 'localhost:8000'
SOPNET_COMPONENT_DIR = '<component_dir>'
SOPNET_STACK_SCALE = 0 
SOPNET_BLOCK_WIDTH = 512 
SOPNET_BLOCK_HEIGHT = 512 
SOPNET_BLOCK_DEPTH = 10
SOPNET_CORE_WIDTH = 2 
SOPNET_CORE_HEIGHT = 2 
SOPNET_CORE_DEPTH = 2 
SOPNET_LOGLEVEL = 3 
SOPNET_POSTGRESQL_USER = '<CATMAID db user>'
SOPNET_POSTGRESQL_PASSWORD = '<CATMAID db passwd>'
SOPNET_POSTGRESQL_DATABASE = DATABASES['default']['NAME']
SOPNET_POSTGRESQL_HOST = ''
SOPNET_SEGMENTATION_CONFIGURATION_ID = 2

# comment this out before you run ./manage.py collectstatic
try:
     STATICFILES_DIRS += ('slicemasks', SOPNET_COMPONENT_DIR)
except NameError:
     STATICFILES_DIRS = (('slicemasks', SOPNET_COMPONENT_DIR),)
```
The `<component_dir>` is supposed to be a writable directory, where the slice images will be stored.

This concludes the installation. Next, [create stacks and a project](Create New Stacks and Project).