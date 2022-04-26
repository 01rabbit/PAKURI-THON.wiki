1. Download the Github repository:

    ``` shell
    git clone https://github.com/01rabbit/PAKURI-THON.git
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
    password = SET_YOUR_PASSWORD(encode base64)
    [empire]
    username = empireadmin(empire default)
    password = password123(empire default)
    server = https://YOUR_PAKURI-THON_IP:1337
    listener = pakuri
    port = 8088
    [mattermost]
    server = http://YOUR_PAKURI-THON_IP:8065
　　　　　　　　webhooks = http://YOUR_PAKURI-THON_IP:8065/hooks/[Create webhooks token]
    ```

3. Set up the environment.

    ``` shell
    sudo pipenv sync
    ```

    _If the installation of psycopg2 fails, please execute the following command._

    ``` shell
    sudo apt install libpq-dev
    ```

    After installing psycopg2, run it again.
