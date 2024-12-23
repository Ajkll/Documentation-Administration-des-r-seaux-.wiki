# Installation de LibreNMS sur une VM Debian hébergée sur Proxmox

Réaliser par Jacobs Alexis et Louis Abraham

## 1. Introduction
Ce guide explique comment installer LibreNMS sur une machine virtuelle Debian hébergée dans Proxmox. Nous allons détailler les étapes nécessaires pour mettre en place LibreNMS sans utiliser Docker, en s'appuyant sur Nginx, PHP et MariaDB.

---

## 2. Prérequis

- avoir réaliser le tp 2 et 3 des procédure précédente [Procédure : Clustering et SAN (TP2)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2)) et [Active directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3)) 
---

## 3. Étapes d'installation

### 3.1. Préparer le système

#### 3.1.1. Mise à jour du système

```
sudo apt update && sudo apt upgrade -y
```

#### 3.1.2. Installation des dépendances requises

```
sudo apt install -y curl wget bash-completion gnupg apt-transport-https software-properties-common unzip lsb-release ca-certificates
```

---

### 3.2. Ajouter un utilisateur pour LibreNMS

Créez un utilisateur dédié pour LibreNMS :

```
sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

### 3.3. Télécharger LibreNMS

Clonez le dépôt officiel de LibreNMS dans le répertoire `/opt` :

```
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

---

### 3.4. Configurer les permissions

Ajustez les permissions pour les fichiers et répertoires de LibreNMS :

```
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

---

### 3.5. Installer les dépendances PHP

Passez à l'utilisateur `librenms` et installez les dépendances PHP avec Composer :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

#### 3.5.1. Si une erreur liée au proxy survient

En cas d’échec du script Composer à cause d’un proxy, installez-le manuellement :

```
wget https://getcomposer.org/composer-stable.phar
sudo mv composer-stable.phar /usr/bin/composer
sudo chmod +x /usr/bin/composer
```

---

### 3.6. Configurer le fuseau horaire PHP

Assurez-vous de définir le bon fuseau horaire dans les fichiers de configuration PHP :

1. Modifiez les fichiers `php.ini` pour PHP-FPM et PHP CLI :

```
sudo vi /etc/php/8.2/fpm/php.ini
sudo vi /etc/php/8.2/cli/php.ini
```
![Sans titre](https://github.com/user-attachments/assets/86e69f27-80f9-4aa8-ad1e-d4be07a7c7bf)

2. Ajustez la ligne `date.timezone` pour refléter votre fuseau horaire, par exemple :

```
date.timezone = "Etc/UTC"
```

3. Réglez également le fuseau horaire du système :

```
sudo timedatectl set-timezone Etc/UTC
```

---

### 3.7. Configurer MariaDB

#### 3.7.1. Modifier la configuration de MariaDB

Éditez le fichier de configuration MariaDB pour activer les paramètres recommandés :

```
sudo vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez les options suivantes sous la section `[mysqld]` :

```
innodb_file_per_table=1
lower_case_table_names=0
```

#### 3.7.2. Redémarrer MariaDB

Appliquez les modifications en redémarrant MariaDB :

```
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```

#### 3.7.3. Créer une base de données et un utilisateur pour LibreNMS

Connectez-vous à MariaDB pour configurer la base de données et les accès :

```
mysql -u root
```

Puis exécutez les commandes SQL suivantes :

```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
EXIT;
```
![image](https://github.com/user-attachments/assets/09a15d7f-7d35-4349-a4dc-030702fbf39c)

---

### 3.8. Configurer PHP-FPM

#### 3.8.1. Créer une configuration PHP-FPM spécifique

Copiez et modifiez le fichier de pool PHP-FPM pour LibreNMS :

```
sudo cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
```

Éditez le fichier `librenms.conf` :

```
sudo vi /etc/php/8.2/fpm/pool.d/librenms.conf
```

![image](https://github.com/user-attachments/assets/56d54437-93fc-4ca4-8351-0943a5fce73c)


1. Remplacez `[www]` par `[librenms]` :

```
[librenms]
```

2. Mettez à jour l’utilisateur et le groupe :

```
user = librenms
group = librenms
```

3. Ajustez le chemin d’écoute pour correspondre à celui de Nginx :

```
listen = /run/php-fpm-librenms.sock
```

#### 3.8.2. Redémarrer PHP-FPM

Appliquez les modifications :

```
sudo systemctl restart php8.2-fpm
```

---

### 3.9. Configurer Nginx

#### 3.9.1. Créer une configuration Nginx pour LibreNMS

Ajoutez un fichier de configuration Nginx :

```
sudo vi /etc/nginx/sites-enabled/librenms.vhost
```

Ajoutez le contenu suivant, en adaptant le `server_name` :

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

#### 3.9.2. Supprimer la configuration par défaut

Désactivez la configuration par défaut :

```
sudo rm /etc/nginx/sites-enabled/default
```

#### 3.9.3. Redémarrer Nginx

Appliquez les nouvelles configurations :

```
sudo systemctl reload nginx
sudo systemctl restart php8.2-fpm
```

---

### 3.10. Finaliser l'installation

1. Accédez à l’interface LibreNMS via votre navigateur :

   ```
   http://<IP_VM_Debian>
   ```

2. Suivez l’assistant de configuration pour terminer l’installation.
3. Configurez le cron job de LibreNMS :

```
sudo cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms
```

---

## 4. Conclusion

Ce tutoriel vous guide pour installer et configurer LibreNMS sur une VM Debian afin de surveiller vos hôtes SNMP. Pour des informations supplémentaires, visitez la [documentation officielle de LibreNMS](https://docs.librenms.org/).




