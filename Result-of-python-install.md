This is the console result when installing `python-ant`:

```sh
$ sudo python setup.py install
running install
running bdist_egg
running egg_info
creating src/ant.egg-info
writing requirements to src/ant.egg-info/requires.txt
writing src/ant.egg-info/PKG-INFO
writing top-level names to src/ant.egg-info/top_level.txt
writing dependency_links to src/ant.egg-info/dependency_links.txt
writing manifest file 'src/ant.egg-info/SOURCES.txt'
reading manifest file 'src/ant.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
writing manifest file 'src/ant.egg-info/SOURCES.txt'
installing library code to build/bdist.linux-armv7l/egg
running install_lib
running build_py
creating build
creating build/lib.linux-armv7l-2.7
creating build/lib.linux-armv7l-2.7/ant
copying src/ant/__init__.py -> build/lib.linux-armv7l-2.7/ant
creating build/lib.linux-armv7l-2.7/ant/fs
copying src/ant/fs/__init__.py -> build/lib.linux-armv7l-2.7/ant/fs
creating build/lib.linux-armv7l-2.7/ant/plus
copying src/ant/plus/__init__.py -> build/lib.linux-armv7l-2.7/ant/plus
creating build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/__init__.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/driver.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/message.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/exceptions.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/event.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/constants.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/log.py -> build/lib.linux-armv7l-2.7/ant/core
copying src/ant/core/node.py -> build/lib.linux-armv7l-2.7/ant/core
creating build/bdist.linux-armv7l
creating build/bdist.linux-armv7l/egg
creating build/bdist.linux-armv7l/egg/ant
copying build/lib.linux-armv7l-2.7/ant/__init__.py -> build/bdist.linux-armv7l/egg/ant
creating build/bdist.linux-armv7l/egg/ant/fs
copying build/lib.linux-armv7l-2.7/ant/fs/__init__.py -> build/bdist.linux-armv7l/egg/ant/fs
creating build/bdist.linux-armv7l/egg/ant/plus
copying build/lib.linux-armv7l-2.7/ant/plus/__init__.py -> build/bdist.linux-armv7l/egg/ant/plus
creating build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/__init__.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/driver.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/message.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/exceptions.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/event.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/constants.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/log.py -> build/bdist.linux-armv7l/egg/ant/core
copying build/lib.linux-armv7l-2.7/ant/core/node.py -> build/bdist.linux-armv7l/egg/ant/core
byte-compiling build/bdist.linux-armv7l/egg/ant/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/fs/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/plus/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/__init__.py to __init__.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/driver.py to driver.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/message.py to message.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/exceptions.py to exceptions.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/event.py to event.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/constants.py to constants.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/log.py to log.pyc
byte-compiling build/bdist.linux-armv7l/egg/ant/core/node.py to node.pyc
creating build/bdist.linux-armv7l/egg/EGG-INFO
copying src/ant.egg-info/PKG-INFO -> build/bdist.linux-armv7l/egg/EGG-INFO
copying src/ant.egg-info/SOURCES.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying src/ant.egg-info/dependency_links.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying src/ant.egg-info/requires.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying src/ant.egg-info/top_level.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
zip_safe flag not set; analyzing archive contents...
creating dist
creating 'dist/ant-0.1.1-py2.7.egg' and adding 'build/bdist.linux-armv7l/egg' to it
removing 'build/bdist.linux-armv7l/egg' (and everything under it)
Processing ant-0.1.1-py2.7.egg
Copying ant-0.1.1-py2.7.egg to /usr/local/lib/python2.7/dist-packages
Removing ant develop from easy-install.pth file
Adding ant 0.1.1 to easy-install.pth file

Installed /usr/local/lib/python2.7/dist-packages/ant-0.1.1-py2.7.egg
Processing dependencies for ant==0.1.1
Searching for six
Reading https://pypi.python.org/simple/six/
Best match: six 1.10.0
Downloading https://pypi.python.org/packages/source/s/six/six-1.10.0.tar.gz#md5=34eed507548117b2ab523ab14b2f8b55
Processing six-1.10.0.tar.gz
Writing /tmp/easy_install-lL0KEU/six-1.10.0/setup.cfg
Running six-1.10.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-lL0KEU/six-1.10.0/egg-dist-tmp-oM9zsX
no previously-included directories found matching 'documentation/_build'
zip_safe flag not set; analyzing archive contents...
six: module references __path__
Adding six 1.10.0 to easy-install.pth file

Installed /usr/local/lib/python2.7/dist-packages/six-1.10.0-py2.7.egg
Searching for msgpack-python==0.4.7
Best match: msgpack-python 0.4.7
Processing msgpack_python-0.4.7-py2.7-linux-armv7l.egg
msgpack-python 0.4.7 is already the active version in easy-install.pth

Using /usr/local/lib/python2.7/dist-packages/msgpack_python-0.4.7-py2.7-linux-armv7l.egg
Searching for pyusb==1.0.0rc1
Best match: pyusb 1.0.0rc1
Processing pyusb-1.0.0rc1-py2.7.egg
pyusb 1.0.0rc1 is already the active version in easy-install.pth

Using /usr/local/lib/python2.7/dist-packages/pyusb-1.0.0rc1-py2.7.egg
Searching for pyserial==3.0.1
Best match: pyserial 3.0.1
Processing pyserial-3.0.1-py2.7.egg
pyserial 3.0.1 is already the active version in easy-install.pth
Installing miniterm.py script to /usr/local/bin

Using /usr/local/lib/python2.7/dist-packages/pyserial-3.0.1-py2.7.egg
Finished processing dependencies for ant==0.1.1
```