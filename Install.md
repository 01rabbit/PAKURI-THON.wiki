1. Download the Github repository:

``` shell
git clone https://github.com/01rabbit/PAKURI-THON.git
```

``` shell
┌──(kali㉿kali)-[~]
└─$ git clone https://github.com/01rabbit/PAKURI-THON.git
Cloning into 'PAKURI-THON'...
remote: Enumerating objects: 219, done.
remote: Counting objects: 100% (219/219), done.
remote: Compressing objects: 100% (180/180), done.
remote: Total 219 (delta 77), reused 76 (delta 30), pack-reused 0
Receiving objects: 100% (219/219), 1.76 MiB | 4.33 MiB/s, done.
Resolving deltas: 100% (77/77), done.
```

2. Create a `service.ini` file under `PAKURI-THON/`.  

    service.ini  

    ``` ini
    [postgresql]
    user = root
    password = password
    host = localhost
    port = 15432
    database = pakuri
    [nextcloud]
    server = http://YOUR_PAKURI-THON_IP:8080
    username = pitto
    password = SET_YOUR_PASSWORD
    inforoom = Information
    [webssh]
    username = SET_YOUR_USERNAME
    password = SET_YOUR_PASSWORD
    [empire]
    username = empireadmin(empire default)
    password = password123(empire default)
    server = https://YOUR_PAKURI-THON_IP:1337
    listener = pakuri
    port = 8088
     ```
