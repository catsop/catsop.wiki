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
6. Add CATSOP configuration to CATMAID's `django/projects/mysite/settings.py`:
```
## Catsop configuration
SOPNET_COMPONENT_DIR = '/dev/shm' # Should be something else on non-Linux platforms
SOPNET_LOG_LEVEL = pysopnet.LogLevel.User
SOPNET_DATABASE = DATABASES['default']

SOPNET_TEST_STACK_SCALE = 0 
SOPNET_TEST_BLOCK_WIDTH = 512 
SOPNET_TEST_BLOCK_HEIGHT = 512 
SOPNET_TEST_BLOCK_DEPTH = 10
SOPNET_TEST_CORE_WIDTH = 2 
SOPNET_TEST_CORE_HEIGHT = 2 
SOPNET_TEST_CORE_DEPTH = 2 
SOPNET_TEST_SEGMENTATION_CONFIGURATION_ID = 2
```
The `SOPNET_COMPONENT_DIR` is supposed to be a writable directory for temporary file I/O. On Linux this should be `/dev/shm`.

This concludes the installation. Next, [create stacks and a project](Create New Stacks and Project).