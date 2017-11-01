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

