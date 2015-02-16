First you should be able to modify the configuranções files to your server security and integrity.

## Raiz of core 

In core raiz edit file 'core.py' and change debug mode to false.

with below.

```
    12	manager.add_command("runserver", Server(
    13	    use_debugger = False,
    14	    use_reloader = True,
    15	    host = '0.0.0.0')
    16	)
```

## Auths 

Auths is authentication module to HTTPDigestAuth, edit __init__.py from auths/ and change.

see below how to do:

```
$ ls -1
core
$ cd core
$ ls -l
-rw-r--r--  1 wesley users   224 Fev 11 14:05 config.py
-rw-r--r--  1 wesley users   336 Fev 11 14:05 config.pyc
drwxr-xr-x 10 wesley users  4096 Fev 12 00:29 core
-rw-r--r--  1 wesley users   431 Fev  2 19:42 core.py
-rw-r--r--  1 wesley users 18027 Fev  2 19:41 LICENSE
-rw-r--r--  1 wesley users  1219 Fev 11 15:47 README.md
-rw-r--r--  1 wesley users    70 Fev 11 14:18 requirements.txt
$ cd core/auths
$ ls -1
__init__.py
$ chmod 600 __init__.py

```

core is a directory in Core app, all modules must be found in this place.


```
  6	authuser = {
  7	        "admin": "admin"
  8	}
```

order 'username': 'password'

change username and password or only password.

## Install mod-wsgi

**Debian**
```
# apt-get install libapache2-mod-wsgi
```

**OpenSuSE**
```
# zypper in apache2-mod_wsgi
```

**FreeBSD**
```
# pkg_add -r mod_wsgi
```

## runserver.wsgi

you created file runserver.wsgi in core of raiz, respecting path as below.

```python
#!/usr/bin/python

import sys
import sys
sys.stdout = sys.stderr
sys.path.insert(0,'/home/disco/Develop/midware/core')
from core import app as application
```

you must modify the path to meet the need of the application, to the root path according your system.

## Apache virtualhost
```apache
NameVirtualHost *:80

<VirtualHost *:80>
    ServerName core.example.com.br
    ServerAdmin wesley@example.com.br

    WSGIDaemonProcess coreapp user=apache group=apache threads=5
    WSGIScriptAlias / /home/disco/Develop/midware/core/runserver.wsgi

    <Directory /home/disco/Develop/midware/core>
        WSGIProcessGroup coreapp
        WSGIApplicationGroup %{GLOBAL}
        WSGIPassAuthorization On
        Order deny,allow
        Allow from all
    </Directory>
    ErrorLog /var/log/httpd/core-error_log
    CustomLog /var/log/httpd/core-access_log combined

</VirtualHost>
```
