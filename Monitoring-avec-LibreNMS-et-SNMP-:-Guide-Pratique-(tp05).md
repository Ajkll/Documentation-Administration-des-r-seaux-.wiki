# Installation de LibreNMS sur une VM Debian hébergée sur Proxmox

## Réalisé par Jacobs Alexis et Louis Abraham

## Table des matières

1. [Introduction](#1-introduction)
2. [Conditions préalables](#2-conditions-préalables)
3. [Processus d'installation](#3-processus-dinstallation)
   - [Préparation du système](#31-préparation-du-système)
   - [Création d'un utilisateur pour LibreNMS](#32-création-dun-utilisateur-pour-librenms)
   - [Téléchargement de LibreNMS](#33-téléchargement-de-librenms)
   - [Configuration des permissions](#34-configuration-des-permissions)
   - [Installation des dépendances PHP](#35-installation-des-dépendances-php)
   - [Configuration du fuseau horaire PHP](#36-configuration-du-fuseau-horaire-php)
   - [Configuration de MariaDB](#37-configuration-de-mariadb)
   - [Paramétrage de PHP-FPM](#38-paramétrage-de-php-fpm)
   - [Mise en place de Nginx](#39-mise-en-place-de-nginx)
   - [Finalisation de l'installation](#310-finalisation-de-linstallation)
4. [Conclusion](#4-conclusion)
5. [Liens utiles](#5-liens-utiles)

---

## 1. Introduction
Ce guide détaille les étapes nécessaires pour installer LibreNMS sur une machine virtuelle Debian hébergée sous Proxmox. L'installation repose sur l'utilisation de Nginx, PHP et MariaDB, sans recourir à Docker.

---

## 2. Conditions préalables

- Avoir complété le TP 2 et le TP 3 des procédures précédentes :
  - [Procédure : Clustering et SAN (TP2)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))
  - [Active directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3))

---

## 3. Processus d'installation

### 3.1. Préparation du système

<details>
<summary>Mise à jour du système</summary>

#### 3.1.1. Mettre à jour le système

```
sudo apt update && sudo apt upgrade -y
```

#### 3.1.2. Installer les paquets nécessaires

```
sudo apt install -y curl wget bash-completion gnupg apt-transport-https software-properties-common unzip lsb-release ca-certificates
```

</details>

---

### 3.2. Création d'un utilisateur pour LibreNMS

<details>
<summary>Créer un utilisateur dédié</summary>

Ajoutez un utilisateur pour LibreNMS avec les commandes suivantes :

```
sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

</details>

---

### 3.3. Téléchargement de LibreNMS

<details>
<summary>Cloner le dépôt officiel</summary>

Clonez le dépôt Git officiel de LibreNMS dans le répertoire `/opt` :

```
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

</details>

---

### 3.4. Configuration des permissions

<details>
<summary>Configurer les permissions</summary>

Ajustez les permissions pour les fichiers et répertoires de LibreNMS :

```
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

</details>

---

### 3.5. Installation des dépendances PHP

<details>
<summary>Installer les dépendances via Composer</summary>

Utilisez l'utilisateur `librenms` pour installer les dépendances nécessaires :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

#### En cas de problème lié au proxy

Si Composer rencontre une erreur à cause d'un proxy, installez-le manuellement :

```
wget https://getcomposer.org/composer-stable.phar
sudo mv composer-stable.phar /usr/bin/composer
sudo chmod +x /usr/bin/composer
```

</details>

---

### 3.6. Configuration du fuseau horaire PHP

<details>
<summary>Définir le fuseau horaire correct</summary>

#### Modifier les fichiers de configuration PHP

```
sudo vi /etc/php/8.2/fpm/php.ini
sudo vi /etc/php/8.2/cli/php.ini
```

![Sans titre](https://github.com/user-attachments/assets/86e69f27-80f9-4aa8-ad1e-d4be07a7c7bf)

Ajoutez ou modifiez la ligne suivante pour indiquer le fuseau horaire souhaité :

```
date.timezone = "Etc/UTC"
```

#### Régler le fuseau horaire du système

```
sudo timedatectl set-timezone Etc/UTC
```

</details>

---

### 3.7. Configuration de MariaDB

<details>
<summary>Configurer MariaDB</summary>

#### Modifier la configuration

```
sudo vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez les lignes suivantes sous `[mysqld]` :

```
innodb_file_per_table=1
lower_case_table_names=0
```

#### Redémarrer le service MariaDB

```
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```

#### Créer une base de données et un utilisateur

Connectez-vous à MariaDB :

```
mysql -u root
```

Exécutez les commandes SQL :

```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
EXIT;
```

![image](https://github.com/user-attachments/assets/09a15d7f-7d35-4349-a4dc-030702fbf39c)

</details>

---

### 3.8. Paramétrage de PHP-FPM

<details>
<summary>Configurer PHP-FPM pour LibreNMS</summary>

#### Créer un fichier de configuration dédié

```
sudo cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
```

Modifiez le fichier `librenms.conf` :

```
sudo vi /etc/php/8.2/fpm/pool.d/librenms.conf
```

![image](https://github.com/user-attachments/assets/56d54437-93fc-4ca4-8351-0943a5fce73c)

- Remplacez `[www]` par `[librenms]` :

```
[librenms]
```

- Modifiez l'utilisateur et le groupe :

```
user = librenms
group = librenms
```

- Changez le chemin d'écoute :

```
listen = /run/php-fpm-librenms.sock
```

#### Redémarrer PHP-FPM

```
sudo systemctl restart php8.2-fpm
```

</details>

---

### 3.9. Mise en place de Nginx

<details>
<summary>Configurer Nginx</summary>

#### Ajouter un fichier de configuration Nginx

```
sudo vi /etc/nginx/sites-enabled/librenms.vhost
```

Ajoutez ce contenu en adaptant `server_name` :

```
server {
    listen      80;
    server_name librenms.example.com;
    root        /opt/librenms/html;
    index       index.php;

    charset utf-8;
    gzip on;
    gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ [^/]\.(php)(/|$) {
        fastcgi_pass unix:/run/php-fpm-librenms.sock;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi.conf;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### Supprimer la configuration par défaut

```
sudo rm /etc/nginx/sites-enabled/default
```

#### Redémarrer Nginx

```
sudo systemctl reload nginx
sudo systemctl restart php8.2-fpm
```

</details>

---

### 3.10. Finalisation de l'installation

<details>
<summary>Compléter l'installation</summary>

1. Accédez à l'interface Web de LibreNMS :

```
http://<IP_VM_Debian>
```

2. Suivez les instructions pour terminer la configuration.
3. Configurez le cron job :

```
sudo cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms
```

</details>

---

## 4. Conclusion

Ce guide vous a expliqué comment installer et configurer LibreNMS sur une VM Debian. Ce système vous permettra de superviser vos équipements SNMP efficacement.

---

## 5. Liens utiles

- [Documentation officielle de LibreNMS](https://docs.librenms.org/)
