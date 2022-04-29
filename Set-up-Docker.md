PAKURI-THON uses Docker. If you do not have it installed, follow the steps below. If you have already installed it, go to 4.

1. Add the GPG key from the official Docker repository to the system.
```shell
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
```

2. Add the Docker repository to the APT source. (kali base debian)

```shell
echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list
```

3. Update the repository and install docker-ce and docker-compose.

```shell
apt update
apt install docker-ce -y
apt install docker-compose -y
```

4. WebSSH

``` shell
cd PAKURI-THON/docker
git clone https://github.com/huashengdun/webssh.git webssh
cd webssh
docker-compose up -d
```
    
5. Mattermost

``` shell
cd PAKURI-THON/docker/
git clone https://github.com/mattermost/mattermost-docker.git
cd mattermost-docker
mkdir -pv ./volumes/app/mattermost/{data,logs,config,plugins,client-plugins}
chown -R 2000:2000 ./volumes/app/mattermost/
```

Edit docker-compose.yml before launching Docker. The edited part is shown below.

``` diff
PAKURI-THON/docker/mattermost-docker/docker-compose.yml

  app:
    build:
      context: app
      # uncomment following lines for team edition or change UID/GID
-     # args:
-     #  - edition=team
+     args:
+      - edition=team
      restart: unless-stopped

snip

  web:
    build: web
    ports:
-     - "80:8080"
+     - "8065:8080"
      - "443:8443"

```

After editing, start with docker-compose.

``` shell
docker-compose up -d
```

Once installation is complete and you have confirmed activation, please access the site with your browser. After registering as an administrator, please create a Bot account, Incoming Webhooks, and Outgoing Webhooks.

6. postgres

``` shell
cd PAKURI-THON/docker/postgres
docker-compose up -d
```

_Running Docker commands without Sudo (optional)_

By default, the docker command can only be run by the root user or a user in the docker group that is automatically created during the Docker installation process.

If you try to run the docker command without prefixing it with sudo or without belonging to the docker group, you will see output similar to the following

``` shell
Output
docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.
See 'docker run --help'.
```

To avoid typing sudo every time you run a docker command, add the username to the docker group.

``` shell
sudo usermod -aG docker ${USER}
```