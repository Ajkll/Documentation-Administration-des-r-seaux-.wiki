# Installation de LibreNMS sur Debian dans Proxmox

### Rédigé par : Jacobs Alexis et Louis Abraham

---

## Table des matières

1. [Présentation](#présentation)
2. [Pré-requis](#pré-requis)
3. [Procédure d'installation](#procédure-dinstallation)
   - [Préparation du système](#préparation-du-système)
   - [Création d'un utilisateur LibreNMS](#création-dun-utilisateur-librenms)
   - [Téléchargement de LibreNMS](#téléchargement-de-librenms)
   - [Attribution des permissions](#attribution-des-permissions)
   - [Installation des dépendances PHP](#installation-des-dépendances-php)
   - [Configuration du fuseau horaire PHP](#configuration-du-fuseau-horaire-php)
   - [Configuration de MariaDB](#configuration-de-mariadb)
   - [Mise en place de PHP-FPM](#mise-en-place-de-php-fpm)
   - [Paramétrage de Nginx](#paramétrage-de-nginx)
   - [Finalisation de l'installation](#finalisation-de-linstallation)
4. [Liens utiles](#liens-utiles)

---

## Présentation

<details><summary>Afficher la section</summary>

Ce guide propose une méthode détaillée pour installer LibreNMS sur une machine virtuelle Debian hébergée sur Proxmox. L'installation repose sur Nginx, PHP et MariaDB, sans recours à Docker.

</details>

---

## Pré-requis

<details><summary>Afficher la section</summary>

- Avoir complété les TP précédents :
  - [Clustering et SAN (TP2)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))
  - [Active Directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3))

</details>

---

## Procédure d'installation

### Préparation du système

<details><summary>Afficher la section</summary>

#### Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

#### Installation des outils requis

```bash
sudo apt install -y curl wget bash-completion gnupg apt-transport-https software-properties-common unzip lsb-release ca-certificates
```

</details>

---

### Création d'un utilisateur LibreNMS

<details><summary>Afficher la section</summary>

Ajoutez un utilisateur dédié pour LibreNMS :

```bash
sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

</details>

---

### Téléchargement de LibreNMS

<details><summary>Afficher la section</summary>

Clonez le dépôt officiel dans le répertoire `/opt` :

```bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

</details>

---

### Attribution des permissions

<details><summary>Afficher la section</summary>

Configurez les permissions pour les fichiers et répertoires de LibreNMS :

```bash
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

</details>

---

### Installation des dépendances PHP

<details><summary>Afficher la section</summary>

Passez à l'utilisateur `librenms` et installez les dépendances :

```bash
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

Si une erreur proxy se produit, procédez manuellement :

```bash
wget https://getcomposer.org/composer-stable.phar
sudo mv composer-stable.phar /usr/bin/composer
sudo chmod +x /usr/bin/composer
```

</details>

---

### Configuration du fuseau horaire PHP

<details><summary>Afficher la section</summary>

#### Ajustement des fichiers `php.ini`

Modifiez les fichiers pour définir le fuseau horaire :

```bash
sudo vi /etc/php/8.2/fpm/php.ini
sudo vi /etc/php/8.2/cli/php.ini
```

Ajoutez :

```ini
date.timezone = "Etc/UTC"
```

#### Réglage du fuseau horaire système

```bash
sudo timedatectl set-timezone Etc/UTC
```

</details>

---

### Configuration de MariaDB

<details><summary>Afficher la section</summary>

#### Ajustement de la configuration MariaDB

Modifiez le fichier :

```bash
sudo vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez les lignes suivantes :

```ini
innodb_file_per_table=1
lower_case_table_names=0
```

Redémarrez MariaDB :

```bash
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```

#### Création de la base de données

```bash
mysql -u root
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
EXIT;
```

</details>

---

### Mise en place de PHP-FPM

<details><summary>Afficher la section</summary>

#### Création d'une configuration spécifique

Copiez le fichier de pool :

```bash
sudo cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
```

Éditez et remplacez :

```ini
[librenms]
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

Redémarrez PHP-FPM :

```bash
sudo systemctl restart php8.2-fpm
```

</details>

---

### Paramétrage de Nginx

<details><summary>Afficher la section</summary>

#### Création d'une configuration Nginx

Ajoutez un fichier de configuration :

```bash
sudo vi /etc/nginx/sites-enabled/librenms.vhost
```

Insérez :

```nginx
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

```bash
sudo rm /etc/nginx/sites-enabled/default
```

#### Redémarrez Nginx

```bash
sudo systemctl reload nginx
sudo systemctl restart php8.2-fpm
```

</details>

---

### Finalisation de l'installation

<details><summary>Afficher la section</summary>

1. Accédez à l'interface web via :

   ```
   http://<IP_VM_Debian>
   ```

2. Suivez l'assistant de configuration.
3. Configurez le cron job :

```bash
sudo cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms
```

</details>

---

## Liens utiles

- [Documentation officielle LibreNMS](https://docs.librenms.org/)
