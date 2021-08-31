**Contents**:

* [Before Installation](#before-installation)
* [Installation methods](#installation)
* [After Installation](#after-installation)

## Before Installation

### Supported Platforms

OWASP Nettacker runs on Linux operating system. Latest version(v0.0.3) is only compatible with Python 3.x. For windows Mac OSX, users can use Docker image.

Latest supported/tests versions of Python are Python 3.8. If you are running more recent versions of Python ex: 3.9.1+ you might get some warnings/errors. These are currently being worked on.

**Note**: To use OWASP Nettacker in Python 2.x use [V0.0.2](https://github.com/OWASP/Nettacker/releases).

### Dependencies

Before installing this software, please verify that these packages are already installed on your machine. There are two ways to do that:

1.
* `apt-get install -y aptitude`
* `cat requirements-apt-get.txt | xargs aptitude install -y`
2.
* `libcurl4-openssl-dev`
* `libcurl4-gnutls-dev`
* `librtmp-dev`
* `libssl-dev`
* `python3-dev`
* `libpq-dev`
* `libffi-dev `
* `musl-dev `
* `make `
* `gcc `
* `git`
Open your command line interface (You might call it a terminal or a console, we'll use *CLI* after this) and use any package manager (`yaourt` , `apt`, `apt-get`, `brew`) for the installation. For example: 

`apt-get install <package_name_from_above_list>`

OR 

`sudo apt-get install <package_name_from_above_list>`

Also make sure that you have the latest version of PIP by running:

`pip3 install --upgrade pip3`

on Windows you might need to do it like this:

`python3 -m pip3 install --upgrade pip3`


## Installation 

You can install OWASP Nettacker by using one of the following options:

- [GitHub](#github)
- [Zip](#zip)
- [Docker](#docker)
- [PyPI](#pypi) (**Not available until the 1.0 release**)


### GitHub
To install directly from GitHub using git, execute this command:

`git clone https://github.com/OWASP/Nettacker.git && cd Nettacker && pip3 install -r requirements.txt && python3 nettacker.py`

If you're done, proceed to ["After Installation"](#after-installation).


### Zip
To install from a zip file, follow these steps:
1. Download the [source code](https://github.com/OWASP/Nettacker/archive/master.zip). 
1. Uncompress the file: 
`unzip master.zip`
1. In your CLI, go to the extracted directory (Nettacker-master) and run this command:

`pip3 install -r requirements.txt && python3 nettacker.py`

If you're done, proceed to ["After Installation"](#after-installation).

### Docker
To install from Docker, run this command:

```
batman@batmans-MacBook-Pro ~/Documents/GitHub/Nettacker (docker) $ docker-compose up
Starting nettacker_nettacker_1 ... done
Attaching to nettacker_nettacker_1
nettacker_1  | /usr/local/lib/python2.7/site-packages/paramiko/transport.py:33: CryptographyDeprecationWarning: Python 2 is no longer supported by the Python core team. Support for it is now deprecated in cryptography, and will be removed in a future release.
nettacker_1  |   from cryptography.hazmat.backends import default_backend
nettacker_1  |     
nettacker_1  |    ______          __      _____ _____  
nettacker_1  |   / __ \ \        / /\    / ____|  __ \ 
nettacker_1  |  | |  | \ \  /\  / /  \  | (___ | |__) |
nettacker_1  |  | |  | |\ \/  \/ / /\ \  \___ \|  ___/ 
nettacker_1  |  | |__| | \  /\  / ____ \ ____) | |     Version 0.0.1  
nettacker_1  |   \____/   \/  \/_/    \_\_____/|_|     SAME
nettacker_1  |                           _   _      _   _             _            
nettacker_1  |                          | \ | |    | | | |           | |            
nettacker_1  |   github.com/zdresearch  |  \| | ___| |_| |_ __ _  ___| | _____ _ __ 
nettacker_1  |   owasp.org              | . ` |/ _ \ __| __/ _` |/ __| |/ / _ \ '__|
nettacker_1  |   zdresearch.com         | |\  |  __/ |_| || (_| | (__|   <  __/ |   
nettacker_1  |                          |_| \_|\___|\__|\__\__,_|\___|_|\_\___|_|   
nettacker_1  |                                                
nettacker_1  |     
nettacker_1  | 
nettacker_1  |  * API Key: 132613b57c675d9d18cc9eb2dfea327e
nettacker_1  |  * Serving Flask app "api.engine" (lazy loading)
nettacker_1  |  * Environment: production
nettacker_1  |    WARNING: This is a development server. Do not use it in a production deployment.
nettacker_1  |    Use a production WSGI server instead.
nettacker_1  |  * Debug mode: off
nettacker_1  |  * Running on https://0.0.0.0:5000/ (Press CTRL+C to quit)

```

Now you can access Nettacker WebUI from https://127.0.0.1:5000(after running API Locally, you can go to: nettacker-api.z3r0d4y.com) while the docker is running, open a new terminal and use your command line.

```
batman@batmans-MacBook-Pro ~/Documents/GitHub/Nettacker (docker) $ docker exec -it nettacker_nettacker_1 python3 nettacker.py --help
/usr/local/lib/python2.7/site-packages/paramiko/transport.py:33: CryptographyDeprecationWarning: Python 2 is no longer supported by the Python core team. Support for it is now deprecated in cryptography, and will be removed in a future release.
  from cryptography.hazmat.backends import default_backend


    
   ______          __      _____ _____  
  / __ \ \        / /\    / ____|  __ \ 
 | |  | \ \  /\  / /  \  | (___ | |__) |
 | |  | |\ \/  \/ / /\ \  \___ \|  ___/ 
 | |__| | \  /\  / ____ \ ____) | |     Version 0.0.2  
  \____/   \/  \/_/    \_\_____/|_|     SAME
                          _   _      _   _             _            
                         | \ | |    | | | |           | |            
  github.com/OWASP  |  \| | ___| |_| |_ __ _  ___| | _____ _ __ 
  owasp.org              | . ` |/ _ \ __| __/ _` |/ __| |/ / _ \ '__|
  zdresearch.com         | |\  |  __/ |_| || (_| | (__|   <  __/ |   
                         |_| \_|\___|\__|\__\__,_|\___|_|\_\___|_|   
                                               
    

usage: Nettacker [-L LANGUAGE] [-v VERBOSE_LEVEL] [-V] [-c] [-o LOG_IN_FILE]
                 [--graph GRAPH_FLAG] [-h] [-W] [--profile PROFILE]
                 [-i TARGETS] [-l TARGETS_LIST] [-m SCAN_METHOD]
                 [-x EXCLUDE_METHOD] [-u USERS] [-U USERS_LIST] [-p PASSWDS]
                 [-P PASSWDS_LIST] [-g PORTS] [-T TIMEOUT_SEC] [-w TIME_SLEEP]
                 [-r] [-s] [-t THREAD_NUMBER] [-M THREAD_NUMBER_HOST]
                 [-R SOCKS_PROXY] [--retries RETRIES] [--ping-before-scan]
                 [--method-args METHODS_ARGS] [--method-args-list]
                 [--start-api] [--api-host API_HOST] [--api-port API_PORT]
                 [--api-debug-mode] [--api-access-key API_ACCESS_KEY]
                 [--api-client-white-list]
                 [--api-client-white-list-ips API_CLIENT_WHITE_LIST_IPS]
                 [--api-access-log]
                 [--api-access-log-filename API_ACCESS_LOG_FILENAME]
                 [--api-cert API_CERT] [--api-cert-key API_CERT_KEY]


```
If you're done, proceed to ["After Installation"](#after-installation).

## PyPI 
 **(Not available until the first release!)**

* Use PyPI by running this command: 
<strike>`pip3 install OWASP-Nettacker`</strike>  (not yet working)

### Installing Nettacker on KALI Linux
check out the video [here](https://www.youtube.com/watch?v=Ksi-EXHIO6o)

## After Installation

Use the following command to run Nettacker after installation is done. For example: 

`python3 nettacker.py --version`

The above command should result in output similar to this: 
```

   ______          __      _____ _____
  / __ \ \        / /\    / ____|  __ \
 | |  | \ \  /\  / /  \  | (___ | |__) |
 | |  | |\ \/  \/ / /\ \  \___ \|  ___/
 | |__| | \  /\  / ____ \ ____) | |     Version 0.0.2
  \____/   \/  \/_/    \_\_____/|_|     BIST
                          _   _      _   _             _
                         | \ | |    | | | |           | |
  github.com/OWASP       |  \| | ___| |_| |_ __ _  ___| | _____ _ __
  owasp.org              | . ` |/ _ \ __| __/ _` |/ __| |/ / _ \ '__|
  z3r0d4y.com            | |\  |  __/ |_| || (_| | (__|   <  __/ |
                         |_| \_|\___|\__|\__\__,_|\___|_|\_\___|_|




[2021-08-31 08:41:13][+] you are running OWASP Nettacker version 0.0.2 with code name BIST
```

To see a help directory, with a list of available commands, run this: 

`python3 nettacker.py --help`

You will see relatively long output, and it will be an up-to-date list of commands for the version you installed. 

You can run the software without fully installing, by changing to the nettacker directory and using `python3 nettacker.py`. Remember to install the requirements first, by executing `pip3 install -r requirements.txt`

If you're ready to move on with using OWASP Nettacker, continue to the Usage section in the right-hand menu at the [top of this page](#prerequisites).

If you need help or have a question, feel free to contact us through our mailing list or create an [issue](https://github.com/OWASP/Nettacker/issues/new).
