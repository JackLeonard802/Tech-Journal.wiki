# Update System

## Update Packages
```
sudo apt update && sudo apt -y full-upgrade
[ -f /var/run/reboot-required ] && sudo reboot -f
```

## Set Hostname

```
sudo hostnamectl set-hostname <HOSTNAME>
```

## Edit `/etc/hosts`

```
$ sudo vim /etc/hosts
<IP> <HOSTNAME>
```

# Install and enable SSH

## Install openssh-server

```
sudo apt update
sudo apt install openssh-server
```

## Verify status

```
sudo systemctl status ssh
```

## Open firewall if needed

```
sudo ufw allow ssh
```

# Install and Configure MySQL/MariaDB

## Update packages and install DB

```
sudo apt update
sudo apt install mariadb-server -y
```

## Secure DB

```
sudo mysql_secure_installation
```

## Log in as DB root user, create DB and user

```
$ sudo mysql -u root -p
CREATE DATABASE <MY_DB>;
GRANT ALL PRIVILEGES ON <MY_DB>.* TO <MY_USER>@localhost IDENTIFIED BY "<STRONG PASSWORD>";
FLUSH PRIVILEGES;
QUIT;
```

# Install Apache

## Install with apt

```
sudo apt install apache2 -y
```

## Start and enable service

```
sudo systemctl start apache2
sudo systemctl enable apache2
```

# Install PHP and extensions

## Adding a repository

```
sudo apt update
sudo apt install lsb-release ca-certificates apt-transport-https software-properties-common -y
sudo add-apt-repository <REPOSITORY>
```

## Install PHP 8.1

```
sudo apt update
sudo apt install php8.1 php8.1-common -y
```

## Install PHP extensions

```
sudo apt install php8.1-imap php8.1-apcu php8.1-intl php8.1-cgi php8.1-mbstring php8.1-gd php8.1-mysql php8.1-bcmath php8.1-xml -y
```

## Verify PHP version

```
php -v
```