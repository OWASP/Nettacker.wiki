Help Menu
#########
```



   ______          __      _____ _____
  / __ \ \        / /\    / ____|  __ \
 | |  | \ \  /\  / /  \  | (___ | |__) |
 | |  | |\ \/  \/ / /\ \  \___ \|  ___/
 | |__| | \  /\  / ____ \ ____) | |     Version 0.0.1
  \____/   \/  \/_/    \_\_____/|_|     SAME
                          _   _      _   _             _
                         | \ | |    | | | |           | |
  github.com/viraintel   |  \| | ___| |_| |_ __ _  ___| | _____ _ __
  owasp.org              | . ` |/ _ \ __| __/ _` |/ __| |/ / _ \ '__|
  viraintel.com          | |\  |  __/ |_| || (_| | (__|   <  __/ |
                         |_| \_|\___|\__|\__\__,_|\___|_|\_\___|_|



usage: Nettacker [-L LANGUAGE] [-v VERBOSE_LEVEL] [-V] [-c] [-o LOG_IN_FILE]
                 [--graph GRAPH_FLAG] [-h] [-W] [--profile PROFILE]
                 [-i TARGETS] [-l TARGETS_LIST] [-m SCAN_METHOD]
                 [-x EXCLUDE_METHOD] [-u USERS] [-U USERS_LIST] [-p PASSWDS]
                 [-P PASSWDS_LIST] [-g PORTS] [-T TIMEOUT_SEC] [-w TIME_SLEEP]
                 [-r] [-s] [-t THREAD_NUMBER] [-M THREAD_NUMBER_HOST]
                 [-R SOCKS_PROXY] [--retries RETRIES] [--ping-before-scan]
                 [--method-args METHODS_ARGS] [--method-args-list]

Engine:
  Engine input options

  -L LANGUAGE, --language LANGUAGE
                        select a language ['el', 'fr', 'en', 'nl', 'ps', 'tr',
                        'de', 'ko', 'it', 'ja', 'fa', 'hy', 'ar', 'zh-cn',
                        'vi', 'ru', 'hi', 'ur', 'id', 'es']
  -v VERBOSE_LEVEL, --verbose VERBOSE_LEVEL
                        verbose mode level (0-5) (default 0)
  -V, --version         show software version
  -c, --update          check for update
  -o LOG_IN_FILE, --output LOG_IN_FILE
                        save all logs in file (results.txt, results.html,
                        results.json)
  --graph GRAPH_FLAG    build a graph of all activities and information, you
                        must use HTML output. available graphs:
                        ['d3_tree_v1_graph', 'd3_tree_v2_graph',
                        'jit_circle_v1_graph']
  -h, --help            Show Nettacker Help Menu
  -W, --wizard          start wizard mode
  --profile PROFILE     select profile ['information_gathering', 'all']

Target:
  Target input options

  -i TARGETS, --targets TARGETS
                        target(s) list, separate with ","
  -l TARGETS_LIST, --targets-list TARGETS_LIST
                        read target(s) from file

Method:
  Scan method options

  -m SCAN_METHOD, --method SCAN_METHOD
                        choose scan method ['ftp_brute', 'smtp_brute',
                        'ssh_brute', 'dir_scan', 'subdomain_scan',
                        'tcp_connect_port_scan',
                        'viewdns_reverse_ip_lookup_scan', 'all']
  -x EXCLUDE_METHOD, --exclude EXCLUDE_METHOD
                        choose scan method to exclude ['ftp_brute',
                        'smtp_brute', 'ssh_brute', 'dir_scan',
                        'subdomain_scan', 'tcp_connect_port_scan',
                        'viewdns_reverse_ip_lookup_scan']
  -u USERS, --usernames USERS
                        username(s) list, separate with ","
  -U USERS_LIST, --users-list USERS_LIST
                        read username(s) from file
  -p PASSWDS, --passwords PASSWDS
                        password(s) list, separate with ","
  -P PASSWDS_LIST, --passwords-list PASSWDS_LIST
                        read password(s) from file
  -g PORTS, --ports PORTS
                        port(s) list, separate with ","
  -T TIMEOUT_SEC, --timeout TIMEOUT_SEC
                        read passwords(s) from file
  -w TIME_SLEEP, --time-sleep TIME_SLEEP
                        time to sleep between each request
  -r, --range           scan all IPs in the range
  -s, --sub-domains     find and scan subdomains
  -t THREAD_NUMBER, --thread-connection THREAD_NUMBER
                        thread numbers for connections to a host
  -M THREAD_NUMBER_HOST, --thread-hostscan THREAD_NUMBER_HOST
                        thread numbers for scan hosts
  -R SOCKS_PROXY, --socks-proxy SOCKS_PROXY
                        outgoing connections proxy (socks). example socks5:
                        127.0.0.1:9050, socks://127.0.0.1:9050,
                        socks5://127.0.0.1:9050 or socks4:
                        socks4://127.0.0.1:9050, authentication:
                        socks://username:password@127.0.0.1,
                        socks4://username:password@127.0.0.1,
                        socks5://username:password@127.0.0.1
  --retries RETRIES     Retries when the connection timeout (default 3)
  --ping-before-scan    ping before scan the host
  --method-args METHODS_ARGS
                        enter methods inputs, example: "ftp_brute_users=test,a
                        dmin&ftp_brute_passwds=read_from_file:/tmp/pass.txt&ft
                        p_brute_port=21"
  --method-args-list    list all methods args


Please read license and agreements https://github.com/viraintel/OWASP-Nettacker
```

***

By using `python nettacker.py --help` you can see this help menu.OWASP Nettacker is supporting multi language, languages are available in menu which right now are `fa` and `en`. By using `-L`,`--language` command you can define the language you may use!

```
$ python nettacker.py --help -L fa



   ______          __      _____ _____
  / __ \ \        / /\    / ____|  __ \
 | |  | \ \  /\  / /  \  | (___ | |__) |
 | |  | |\ \/  \/ / /\ \  \___ \|  ___/
 | |__| | \  /\  / ____ \ ____) | |     Version 0.0.1
  \____/   \/  \/_/    \_\_____/|_|     SAME
                          _   _      _   _             _
                         | \ | |    | | | |           | |
  github.com/viraintel   |  \| | ___| |_| |_ __ _  ___| | _____ _ __
  owasp.org              | . ` |/ _ \ __| __/ _` |/ __| |/ / _ \ '__|
  viraintel.com          | |\  |  __/ |_| || (_| | (__|   <  __/ |
                         |_| \_|\___|\__|\__\__,_|\___|_|\_\___|_|



Usage: python nettacker.py [گزینه ها]

منوی راهنمای Nettacker

Options:
  -h, --help            show this help message and exit

  انجین:
    گزینه های ورودی انجین

    -L LANGUAGE, --language=LANGUAGE
                        لطفا یک زبان انتخاب کنید ['fa', 'en']
    -v VERBOSE_LEVEL, --verbose=VERBOSE_LEVEL
                        سطح حالت پرگویی (0-5) (پیشفرض 0)
    -V, --version       نمایش ورژن نرم افزار
    -c, --update        چک کردن جهت آپدیت
    -o LOG_IN_FILE, --output=LOG_IN_FILE
                        ذخیره کردن کل لاگ ها در فایل (result.txt، result.html)
    --graph=GRAPH_FLAG  ساخت گراف از همه فعالیت ها و اطلاعات، شما باید از
                        خروجی HTML استفاده کنید. گراف های در دسترس:
                        ['d3_tree_v1_graph', 'jit_circle_v1_graph',
                        'd3_tree_v2_graph']

  هدف:
    گزینه های ورودی هدف

    -i TARGETS, --targets=TARGETS
                        لیست هدف (ها)، با "," جدا کنید
    -l TARGETS_LIST, --targets-list=TARGETS_LIST
                        خواندن هدف (ها) از فایل

  Method:
    گزینه های متود های اسکن

    -m SCAN_METHOD, --method=SCAN_METHOD
                        متود اسکن را انتخاب کنید ['smtp_brute', 'ftp_brute',
                        'ssh_brute', 'port_scan', 'all']
    -x EXCLUDE_METHOD, --exclude=EXCLUDE_METHOD
                        انتخاب متود اسکن استثنا ['smtp_brute', 'ftp_brute',
                        'ssh_brute', 'port_scan']
    -u USERS, --usernames=USERS
                        لیست نام کاربری (ها)، با "," جدا شود
    -U USERS_LIST, --users-list=USERS_LIST
                        خواندن نام کاربری (ها) از لیست
    -p PASSWDS, --passwords=PASSWDS
                        لیست کلمه عبور (ها)، با "," جدا شود
    -P PASSWDS_LIST, --passwords-list=PASSWDS_LIST
                        خواندن کلمه عبور (ها) از فایل
    -g PORTS, --ports=PORTS
                        لیست درگاه (ها)، با "," جدا شود
    -T TIMEOUT_SEC, --timeout=TIMEOUT_SEC
                        خواندن کلمه عبور (ها) از فایل
    -w TIME_SLEEP, --time-sleep=TIME_SLEEP
                        زمان مکث بین هر درخواست
    -r, --range         اسکن کل آی پی ها در رنج
    -s, --sub-domains   یافتن و اسکن کردن ساب دامین ها
    -t THREAD_NUMBER, --thread-connection=THREAD_NUMBER
                        تعداد ریسه ها برای ارتباطات با یک هاست
    -M THREAD_NUMBER_HOST, --thread-hostscan=THREAD_NUMBER_HOST
                        تعداد ریسه ها برای اسکن هاست ها
    -R PROXIES, --proxy=PROXIES
                        لیست پروکسی (ها)، جدا سازی به وسیله "," (ارتباطات
                        خروجی)
    --proxy-list=PROXIES_FILE
                        خواندن پروسی ها از فایل (ارتباطات خروجی)
    --retries=RETRIES   سعی مجدد وقتی که ارتباط قطع شد (پیشفرض 3)

لطفا مجوز و موافقت نامه را مطالعه فرمایید
https://github.com/Nettacker/Nettacker
```

***

Target inputs Option
####################

OWASP Nettacker support several Type of target which could be `IPv4`, `IPv4_Range`, `IPv4_CIDR`, `DOMAIN`, `HTTP` (which it maybe useful for some of the modules)

examples:
```
192.168.1.1
192.168.1.1-192.168.255.255
192.168.1.1.1-192.255.255.255
192.168.1.1/24
owasp.org
http://owasp.org
https://owasp.org
```

Targets could be read from a list by using `-l` or `--target-list` command line. or also you can split them with `,` if you don't want to use a text list.

```
python nettacker.py -i 192.168.1.1,192.168.1.2-192.168.1.10,127.0.0.1,owasp.org,192.168.2.1/24 -m port_scan -g 20-100 -t 10
python nettacker.py -l targets.txt -m all -x port_scan -g 20-100 -t 5 -u root -p 123456,654321,123123
```

here are more command line examples
```
python nettacker.py -i 192.168.1.1/24 -m port_scan -t 10 -M 35 -g 20-100 --graph d3_tree_v2_graph
python nettacker.py -i 192.168.1.1/24 -m port_scan -t 10 -M 35 -g 20-100 -o file.html --graph jit_circle_v1_graph
python nettacker.py -i 192.168.1.1/24 -m all -t 10 -M 35 -g 20-100 -o file.txt -u root,user -P passwords.txt
python nettacker.py -i 192.168.1.1/24 -m all -x ssh_brute -t 10 -M 35 -g 20-100 -o file.txt -U users.txt -P passwords.txt -T 3 -w 2
```

Nettacker also can scan subdomains by using this command (`-s`)

```
python nettacker.py -i owasp.org -s -m port_scan -t 10 -M 35 -g 20-100 --graph d3_tree_v2_graph
```

and if you use `-r` command, it will scan IP range automaticlly by getting the range from RIPE database online.
```
python nettacker.py -i owasp.org -s -r -m port_scan -t 10 -M 35 -g 20-100 --graph d3_tree_v2_graph
python nettacker.py -i nettackerwebsiteblabla.com,owasp.org,192.168.1.1 -s -r -m all -t 10 -M 35 -g 20-100 -o file.txt -u root,user -P passwords.txt
```

Notice: if host scan was finished, and couldn't get any result nothing will be list in result output file unless you change verbosity mod to 1-5 

```
python nettacker.py -i 192.168.1.1/24 -m all -t 10 -M 35 -g 20-100 -o file.txt -u root,user -P passwords.txt -v 1
```

