If anyone interested to contribute OWASP Nettacker Project, we gladly support and appreciate that!


How to add new modules
======================

Modules separate into two categories for now, `brute` or `scan`.

if you intending to add a scan type module, you may go to `lib/scan` and create a new directory and name it as your module name would be. e.g. if your module name is `dir_scan` you must name the directory as `dir`, the next step you may create the `__init__.py` and `engine.py` files. `_scan` will add at the end of your module name automatically.

**engine structure modules**

All modules **MUST** have `start`  function which all inputs will handover to you from there and it's your main function to start the module.

```python
# scan type modules
def start(target, users, passwds, ports, timeout_sec, thread_number, num, total, log_in_file, time_sleep,
          language, verbose_level, show_version, check_update, proxies, retries, ping_flag,
          methods_args):

# brute type modules
def start(target, users, passwds, ports, timeout_sec, thread_number, num, total, log_in_file, time_sleep,
          language, verbose_level, show_version, check_update, proxies, retries, ping_flag,
          methods_args):
```

You may also add extra requirements for adding user extra inputs in `dict/json` type. your input name may also start with your module name and then your input name, Please use arrays to import the ports, username or passwords and anything user may need them in multiple values. 

```python
def extra_requirements_dict():
    return {
        "dir_scan_ports": ["80"],
        "dir_scan_http_method": ["GET"],
        "dir_scan_random_agent": ["True"],
        "dir_scan_list": ["~adm", "~admin", "~administrator", "~amanda", "~apache", "~bin", "~ftp", "~guest", "~http",
                          "~httpd", "~log", "~logs", "~lp", "~mail", "~nobody", "~operator", "~root", "~sys", "~sysadm",
                          "~sysadmin", "~test", "~tmp", "~user", "~webmaster", "~www", "wp-admin", "wp-login.php",
                          "administrator", "~backup", "backup.sql", "database.sql", "backup.zip", "backup.tar.gz",
                          "backup", "backup-db", "mysql.sql", "phpmyadmin", "admin", "administrator", "server-status",
                          "server-info", "info.php", "php.php", "info.php", "phpinfo.php", "test.php", ".git",
                          ".htaccess", ".htaccess.old", ".htaccess.save", ".htaccess.txt", ".php-ini", "php-ini",
                          "FCKeditor", "FCK", "editor", "Desktop.ini", "INSTALL", "install", "install.php", "update",
                          "upgrade", "upgrade.php", "update.php", "LICENSE", "LICENSE.txt", "Server.php", "WS_FTP.LOG",
                          "WS_FTP.ini", "WS_FTP.log", "Web.config", "Webalizer", "webalizer", "config.php",
                          "config.php.new", "config.php~", "controlpanel", "cpanel", "favicon.ico", "old", "php-error",
                          "php.ini~", "php.ini", "php.log", "robots.txt", "security", "webdav", "1"]
    }
```

By doing these steps, your module will automatically add in OWASP Nettacker, Now you can do whatever you want with information passed to you. A simple example we can look up [dir_scan](https://github.com/viraintel/OWASP-Nettacker/blob/master/lib/scan/dir/engine.py) module.

At the beginning, it just imports the libraries which will need in the module.
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import socket
import time
import json
import threading
import string
import random
import os
from core.alert import *
from core.targets import target_type
from core.targets import target_to_host
from lib.icmp.engine import do_one as do_one_ping
import requests
import random
```

Now it's time to define the function of the requirement, which you must also set default requirements value.

```python

def extra_requirements_dict():
    return {
        "dir_scan_ports": ["80"],
        "dir_scan_http_method": ["GET"],
        "dir_scan_random_agent": ["True"],
        "dir_scan_list": ["~adm", "~admin", "~administrator", "~amanda", "~apache", "~bin", "~ftp", "~guest", "~http",
                          "~httpd", "~log", "~logs", "~lp", "~mail", "~nobody", "~operator", "~root", "~sys", "~sysadm",
                          "~sysadmin", "~test", "~tmp", "~user", "~webmaster", "~www", "wp-admin", "wp-login.php",
                          "administrator", "~backup", "backup.sql", "database.sql", "backup.zip", "backup.tar.gz",
                          "backup", "backup-db", "mysql.sql", "phpmyadmin", "admin", "administrator", "server-status",
                          "server-info", "info.php", "php.php", "info.php", "phpinfo.php", "test.php", ".git",
                          ".htaccess", ".htaccess.old", ".htaccess.save", ".htaccess.txt", ".php-ini", "php-ini",
                          "FCKeditor", "FCK", "editor", "Desktop.ini", "INSTALL", "install", "install.php", "update",
                          "upgrade", "upgrade.php", "update.php", "LICENSE", "LICENSE.txt", "Server.php", "WS_FTP.LOG",
                          "WS_FTP.ini", "WS_FTP.log", "Web.config", "Webalizer", "webalizer", "config.php",
                          "config.php.new", "config.php~", "controlpanel", "cpanel", "favicon.ico", "old", "php-error",
                          "php.ini~", "php.ini", "php.log", "robots.txt", "security", "webdav", "1"]
    }
```
and after that, we can look into the `start` function for the progress. but there are some rules!


Considerations
==============
* **alerts**

if you want to print something, you have to use `core/alert.py`, it has several options.
`info`, you may use this to print information. 
```python
from core.aler import info
info('your information')
```
output:`[+] your information`

keep in mind, it automatically adds `\n` to end of your information.


`warn`, you may use it for warning messages
```python
from core.aler import warn
warn('your information')
```
output:`[!] your warning message`

keep in mind, it automatically adds `\n` to end of your information.

`error`, you may use it for error messages.
```python
from core.aler import error
error('your information')
```
output: `[X] your error message`

keep in mind, it automatically adds `\n` to end of your information.

`write`, you may use it for any kind of message you want to `sys.stdout.write`
```python
from core.aler import write
write('your information')
```
output: `anything your write!`

* **Messages** 

`messages` (`core/alert.py`), you may use it to call for a message in the selected language. you cannot just print your message directly through the alerts function. messages must be saved in [language.py](https://github.com/viraintel/OWASP-Nettacker/blob/master/core/languages.py), if `message` function could not find your message in the selected language it will automatically print in `en` (English).

```python
from core.alert import info
from core.alert import messages

info(messages("en", 0))
```
output: `[+] Nettacker engine started ...`

You must use `language` variable instead of `"en"` to replace selected language from user or default input.

* **Define or convert your target type**

In the next step, you may check up the target type in `start` function.

```python
from core.targets import target_type
from core.targets import target_to_host

def start...
    if target_type(target) != 'SINGLE_IPv4' or target_type(target) != 'DOMAIN' or target_type(target) != 'HTTP':
        if target_type(target) == 'HTTP':
            target = target_to_host(target)
    else:
        warn(messages(language, 69).format('dir_scan', target))
```

For now (16/11/2017) we have a few target types (`RANGE_IPv4`, `SINGLE_IPv4`, `CIDR_IPv4`, `DOMAIN`, `UNKNOW`). modules never will access the `RANGE_IPv4`, `CIDR_IPv4`, so you not need to check them.

* **Defaults**

After checking the target type, you may replace the user or default inputs with your default values in  `extra_requirements_dict()`. you may simply do that with a simple `for`.

```python
        if methods_args is not None:
            for extra_requirement in extra_requirements_dict():
                if extra_requirement in methods_args:
                    new_extra_requirements[extra_requirement] = methods_args[extra_requirement]
        extra_requirements = new_extra_requirements
```

Now you can use start to use inputs and values. but it's best to check if they are valid or not. We did this in all of our modules so here is an example of `dir_scan` module.

```python
        http_methods = ["GET", "HEAD"]
        if extra_requirements["dir_scan_http_method"][0] not in http_methods:
            warn(messages(language, 110))
            extra_requirements["dir_scan_http_method"] = ["GET"]
        if ports is None:
            ports = extra_requirements["dir_scan_ports"]
        random_agent_flag = True
        if extra_requirements["dir_scan_random_agent"][0] == "False":
            random_agent_flag = False
```

Please consider that you may NOT interrupt user scan, so if inputs were invalid, just replace the valid default value and warn the user.

* **Ping before scan**

Please attention to user input flag that's called (`ping_flag`) which if it's `True`, you must scan ping hosts before start the progress.

```python
from lib.icmp.engine import do_one as do_one_ping
...
codes
...

def start...
        if ping_flag and do_one_ping(target_to_host(target), timeout_sec, 8) is None:
            warn(messages(language, 100).format(target_to_host(target), 'dir_scan'))
            return None
```
