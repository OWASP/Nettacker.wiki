If anyone interested to contribute OWASP Nettacker Project, we gladly support and appreciate that!


How to add new modules
======================

Modules separate to two categories for now, `brute` or `scan`.

if you want to add a scan type module, you may go to `lib/scan` and create a new folder and name it as your module name. for example, if your module name is `dir_scan` you must name the folder as `dir`, the next step you may create the `__init__.py` and `engine.py` files.

**engine structure for scan type modules**

All modules **MUST** have `start`  functions which all inputs will handover to you from there and it's your main function for start the module. 
```python
def start(target, users, passwds, ports, timeout_sec, thread_number, num, total, log_in_file, time_sleep,
          language, verbose_level, show_version, check_update, proxies, retries, ping_flag,
          methods_args):  # Main function
```

You may also add extra requirements for adding user extra inputs in `dict/json` type. your input name may also start with your module name and then your input name, Please use arrays to import the ports, username or passwords and anything user may need them in multiple values. 

```python
def extra_requirements_dict():
    return {
        "dir_scan_ports": ["80"],
        "dir_scan_http_method": ["GET"],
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


Rules
=====
* **alerts**
if you want to print something, you have to use `core/alert.py`, it has several options.
1- `info`, you may use this to print information. 

output:`[+] your information`

keep in mind, it automatically adds `\n` to end of your information.


2- `warn`, you may use it for warning messages

output:`[!] your warning message`

keep in mind, it automatically adds `\n` to end of your information.

3- `error`, you may use it for error messages.

output: `[X] your error message`

keep in mind, it automatically adds `\n` to end of your information.

4- `write`, you may use it for any kind of message you want to `sys.stdout.write`
output: `anything your write!`

5- `message`, you may use it to call for a message in the selected language. you cannot just print your message directly through the alerts function. messages must be saved in [language.py](https://github.com/viraintel/OWASP-Nettacker/blob/master/core/languages.py), if `message` function could not find your message in the selected language it will automatically print in `en` (English).