If anyone interested to contribute OWASP Nettacker Project, we gladly support and appreciate that!


How to add new modules
======================

Modules separate into 4 categories for now, [brute](https://github.com/viraintel/OWASP-Nettacker/tree/master/lib/brute), [scan](https://github.com/viraintel/OWASP-Nettacker/tree/master/lib/scan), [vuln](https://github.com/viraintel/OWASP-Nettacker/tree/master/lib/vuln) and `graph` which you don't need to do anything with graph modules at the time.

Let's start with analyzing a scan module [dir_scan](https://github.com/viraintel/OWASP-Nettacker/tree/master/lib/scan/dir) to see if you intending to add a scan type module, what you have to do?

* First, you may go to `lib/scan` and create a new directory and name it as your module name would be. e.g. if your module name is `dir_scan` you must name the directory as `dir`, the next step you may create the `__init__.py` and `engine.py` files. `_scan` will add at the end of your module name automatically.

Engine structure modules
========================
* All of modules with any type (`vuln`, `scan` or `brute`) must have the `start` and `extra_requirements_dict` functions. the `start` function is the main function for the modules and `extra_requirements_dict` defines the module inputs for users through the command line.

* `extra_requirements_dict` function, it must return a JSON, (even empty JSON if your module does not have any options).
* The `keys` name in JSON must be started with your module name, so if your module name is `dir_scan` your key names should be `dir_scan_keys`. 
* All keys must have `array` values even they have one value.

* See an example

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
* A module with no options would be like this

```python
def extra_requirements_dict():
    return {}
```

* Let's go to check the `start` function. This function is the first (and last) function that the core framework would call it (with passing information to it) which I'll explain how to use them.
* Notice: `users`, `passwds` will pass to the module in `array or `None` type!

```python
def start(target, users, passwds, ports, timeout_sec, thread_number, num, total, log_in_file, time_sleep, language,
          verbose_level, show_version, check_update, socks_proxy, retries, ping_flag, methods_args, scan_id,
          scan_cmd):  # Main function
```

* After calling the `start` function, it's depended on your module what your module would do with them. but you **MUST** get us your result by saving them in the `log_in_file` with the **defined structure**. 
* Structure for `log_in_file` is JSON with
```json
{"USERNAME": "", "CATEGORY": "scan", "HOST": "z3r0d4y.com", "SCAN_ID": "000882204a189bf07d95b3e941c9e848", "DESCRIPTION": "http://z3r0d4y.com:80/robots.txt found! (200:OK)", "SCAN_CMD": "nettacker.py -i z3r0d4y.com -m dir_scan -o f.json", "TIME": "2018-01-15 14:02:50", "PASSWORD": "", "TYPE": "dir_scan", "PORT": 80}
```
* `HOST` is the target, but if `target_type` is `HTTP`, you must turn it to `DOMAIN` or `IP` type by using `target_to_host` function.
* `USERNAME` in non-brute module is `None` so leave it empty. `'USERNAME': ''`, and same for the `PASSWORD`
* `PORT` type must be integer, or if you it's really not matters (like `viewdns_reverse_ip_scan` module, leave it empty `'PORT': ''`.
* `TYPE` is your module_name
* `DESCRIPTION` must contain a description of the event. (for example file found, or port is open).
* `TIME` is the time of event happens. you can use `now` function in module.
* `CATEGORY` is the category of your module
* `SCAN_ID` and `SCAN_CMD` are passed to use in `start` function! use their varible (`scan_id`, `scan_cmd`).
* DO NOT FORGET TO PUT `\n` (new line) at the end of event!
* if `verbose_level` is not equal to `0` and you didn't have any results/event, at the end you may write a single event to say didn't find anything! (in the description) and leave the port empty.
* Python example
```python
from core.alert import *
from core.targets import target_type
from core.targets import target_to_host
from core._time import now
save = open(log_in_file, 'a')
save.write(json.dumps({'HOST': target_to_host(target), 'USERNAME': '', 'PASSWORD': '',
                       'PORT': int(target.rsplit(':')[2].rsplit('/')[0]), 'TYPE': 'dir_scan',
                       'DESCRIPTION': messages(language, 38).format(target, r.status_code, r.reason),
                       'TIME': now(), 'CATEGORY': "scan", 'SCAN_ID': scan_id, 'SCAN_CMD': scan_cmd}) + '\n')
save.close()
```

* **Multi-threaded Module**

* Some of the modules does not need to be multi-threaded (e.g. `viewdns_reverse_ip_tool_scan`) but often it needs to be! you can see an example of a multi-threaded module in `dir_scan` or other modules, and use their pattern.
```python
        for port in ports:
            port = int(port)
            if target_type(target) == 'SINGLE_IPv4' or target_type(target) == 'DOMAIN':
                url = 'http://{0}:{1}/'.format(target, str(port))
            else:
                if target.count(':') > 1:
                    error(messages(language, 105))
                    from core.color import finish
                    finish()
                    sys.exit(1)
                http = target.rsplit('://')[0]
                host = target_to_host(target)
                path = "/".join(target.replace('http://', '').replace('https://', '').rsplit('/')[1:])
                url = http + '://' + host + ':' + str(port) + '/' + path
            if test(url, retries, timeout_sec, user_agent, extra_requirements["dir_scan_http_method"][0],
                    socks_proxy, verbose_level, trying, total_req, total, num, port, language) is 0:
                for idir in extra_requirements["dir_scan_list"]:
                    # check target type
                    if target_type(target) == 'SINGLE_IPv4' or target_type(target) == 'DOMAIN':
                        url = 'http://{0}:{1}/{2}'.format(target, str(port), idir)
                    else:
                        http = target.rsplit('://')[0]
                        host = target_to_host(target)
                        path = "/".join(target.replace('http://', '').replace('https://', '').rsplit('/')[1:])
                        url = http + '://' + host + ':' + str(port) + '/' + path + '/' + idir

                    if random_agent_flag is True:
                        user_agent = {'User-agent': random.choice(user_agent_list)}
                    t = threading.Thread(target=check,
                                         args=(url, user_agent, timeout_sec, log_in_file, language, time_sleep,
                                               thread_tmp_filename, retries,
                                               extra_requirements["dir_scan_http_method"][0], socks_proxy, scan_id,
                                               scan_cmd))
                    threads.append(t)
                    t.start()
                    trying += 1
                    if verbose_level is not 0:
                        info(messages(language, 72).format(trying, total_req, num, total, target_to_host(target), port,
                                                           'dir_scan'))
                    while 1:
                        try:
                            if threading.activeCount() >= max:
                                time.sleep(0.01)
                            else:
                                break
                        except KeyboardInterrupt:
                            break
                            break
            else:
                warn(messages(language, 109).format(url))

        # wait for threads
        kill_switch = 0
        kill_time = int(timeout_sec / 0.1) if int(timeout_sec / 0.1) is not 0 else 1
        while 1:
            time.sleep(0.1)
            kill_switch += 1
            try:
                if threading.activeCount() is 1 or kill_switch is kill_time:
                    break
            except KeyboardInterrupt:
                break
```


Considerations
==============
* **alerts**

if you want to print something, you have to use `core/alert.py`, it has several options.
`info`, you may use this to print information. 
```python
from core.alert import info
info('your information')
```
output:`[+] your information`

keep in mind, it automatically adds `\n` to end of your information.


`warn`, you may use it for warning messages
```python
from core.alert import warn
warn('your information')
```
output:`[!] your warning message`

keep in mind, it automatically adds `\n` to end of your information.

`error`, you may use it for error messages.
```python
from core.alert import error
error('your information')
```
output: `[X] your error message`

keep in mind, it automatically adds `\n` to end of your information.

`write`, you may use it for any kind of message you want to `sys.stdout.write`
```python
from core.alert import write
write('your information')
```
output: `anything your write!`

* **Messages** 

`messages` (`core/alert.py`), you may use it to call for a message in the selected language. you cannot just print your message directly through the alerts function. messages must be saved in [message_[language].py](https://github.com/viraintel/OWASP-Nettacker/blob/master/lib/language/messages_en.py), if `messages` function could not find your message in the selected language it will automatically print in `en` (English).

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

* **Use socks proxy for outgoing connections**
* you can use this code, right before the connections to use the socks proxy (if enabled) for your connections.

```python
import socket
import socks
from lib.socks_resolver.engine import getaddrinfo
codes...

            if socks_proxy is not None:
                socks_version = socks.SOCKS5 if socks_proxy.startswith('socks5://') else socks.SOCKS4
                socks_proxy = socks_proxy.rsplit('://')[1]
                if '@' in socks_proxy:
                    socks_username = socks_proxy.rsplit(':')[0]
                    socks_password = socks_proxy.rsplit(':')[1].rsplit('@')[0]
                    socks.set_default_proxy(socks_version, str(socks_proxy.rsplit('@')[1].rsplit(':')[0]),
                                            int(socks_proxy.rsplit(':')[-1]), username=socks_username,
                                            password=socks_password)
                    socket.socket = socks.socksocket
                    socket.getaddrinfo = getaddrinfo
                else:
                    socks.set_default_proxy(socks_version, str(socks_proxy.rsplit(':')[0]),
                                            int(socks_proxy.rsplit(':')[1]))
                    socket.socket = socks.socksocket
                    socket.getaddrinfo = getaddrinfo
codes ...
```



* **Ping before scan**

Please attention to user input flag that's called (`ping_flag`) which if it's `True`, you must scan ping hosts before start the progress.

```python
from lib.icmp.engine import do_one as do_one_ping
...
codes
...

def start...
        if ping_flag:
            if socks_proxy is not None:
                socks_version = socks.SOCKS5 if socks_proxy.startswith('socks5://') else socks.SOCKS4
                socks_proxy = socks_proxy.rsplit('://')[1]
                if '@' in socks_proxy:
                    socks_username = socks_proxy.rsplit(':')[0]
                    socks_password = socks_proxy.rsplit(':')[1].rsplit('@')[0]
                    socks.set_default_proxy(socks_version, str(socks_proxy.rsplit('@')[1].rsplit(':')[0]),
                                            int(socks_proxy.rsplit(':')[-1]), username=socks_username,
                                            password=socks_password)
                    socket.socket = socks.socksocket
                    socket.getaddrinfo = getaddrinfo
                else:
                    socks.set_default_proxy(socks_version, str(socks_proxy.rsplit(':')[0]),
                                            int(socks_proxy.rsplit(':')[1]))
                    socket.socket = socks.socksocket
                    socket.getaddrinfo = getaddrinfo
            warn(messages(language, 100).format(target, 'heartbleed_vuln'))
```

* Notice: You don't need to update `readme.md` or `setup.py` for your new module, these files will update after a release or daily.
* Notice: It's bests to check one of the modules and see the structure, edit them and create a new module. recommended modules: `smtp_brute`, `ssh_brute`, `tcp_connect_port_scan`, `subdomain_scan`, `dir_scan`, `ftp_brute`, `viewdns_reverse_ip_scan`, `subdomain_scan`, `heartbleed_vuln`
* Please test your codes on Python `2` and `3` before pushing it. Don't forget to apply the PEP8 style.