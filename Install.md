# Step 1
1. Download the Github repository:

``` shell
git clone https://github.com/01rabbit/PAKURI-THON.git
```

2. Create a `service.ini` file under `PAKURI-THON/`.  

    service.ini  

    ``` ini
    [postgresql]
    user = YOUR_POSTGRESQL_USERNAME
    password = YOUR_POSTGRESQL_PASSWORD
    host = localhost
    database = YOUR_DBNAME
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

4. Setup PostgreSQL

    1. Create Tabele
    ``` sql
    CREATE TABLE t_command_list (
    	id serial NOT NULL,
	cmd_name varchar NULL,
	value varchar NULL,
	cmd_type varchar NULL,
	description text NULL,
	CONSTRAINT t_command_list_pk PRIMARY KEY (id)
    );
    ```

