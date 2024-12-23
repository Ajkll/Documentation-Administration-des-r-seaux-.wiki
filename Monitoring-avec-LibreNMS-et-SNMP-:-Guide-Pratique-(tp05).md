# Installation de LibreNMS sur une VM Debian hébergée sur Proxmox

## Réalisé par Jacobs Alexis et Louis Abraham - groupe 22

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
   - [Synthèse sur les Concepts Clés de SNMP](#Synthèse-sur-les-Concepts-Clés-de-SNMP)
4. [SNMTP sur proxmox](#SNMTP-sur-proxmox)
5. [Conclusion](#4-conclusion)
6. [Liens utiles](#5-liens-utiles)

---

## 1. Introduction
Ce guide détaille les étapes nécessaires pour installer LibreNMS sur une machine virtuelle Debian hébergée sous Proxmox. L'installation repose sur l'utilisation de Nginx, PHP et MariaDB, sans recourir à Docker.

---

## 2. Conditions préalables

- Savoir ce connecter à sont hyperviseur ! pour rappel vous trouverez de plus ample information sur cela ici:
  - [Proxmox : Accès au superviseur ](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox-:-Acc%C3%A8s-au-superviseur)

- Avoir complété le TP 2 et le TP 3 des procédures précédentes :
  - [Procédure : Clustering et SAN (TP2)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))
  - [Active directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3))

Note: ce qui impliques dit autrement que vous devez disposer d'un cluster proxmox (en soit pas forcément selon ce que vous voulez surveiller avec libre nms) et vous devez aussi posséder une vm ubuntu avec un accés a internet .
voila ou vous pouvez trouver un fichier .iso débiant fonctionnel : 

```

`https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.8.0-amd64-netinst.iso`

```

procéder ensuite a la procédure du tp 01 mentionner plus haut si vous ne disposez pas de vm sur votre cluster proxmox .

---

## 3. Processus d'installation

Ce qui suit est une reformulation/tirer directement de https://docs.librenms.org/Installation/Install-LibreNMS/#prepare-linux-server qui est la documentation officiel des étapes pour installer libre NMS.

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

![image](https://github.com/user-attachments/assets/cb7fb8f1-22f8-41d1-8c87-9fbe39034cac)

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

### Synthèse sur les Concepts Clés de SNMP

SNMP, ou Simple Network Management Protocol, est un protocole essentiel pour superviser et gérer les dispositifs réseaux. Dans cette synthèse, nous vous  proposons une explication des concepts fondamentaux liés à SNMP.

#### 1. OID et MIB

- Un Object Identifier (OID) est une suite numérique hiérarchique qui identifie de manière unique une information spécifique sur un dispositif réseau. En résumer, chaque OID correspond à une donnée précise, comme l'utilisation CPU ou l'état d'un port.

- Les Management Information Bases (MIB) sont comme des "dictionnaires" qui associent les OID à des descriptions humaines. Elles structurent les OID en une arborescence et permettent de comprendre quelle donnée est associée à chaque OID. Avec les MIB, tu peux interpréter correctement les données collectées.

#### 2. Authentification et Community

La notion de Community : 

Dans SNMPv1 et SNMPv2c, l'accès aux informations des dispositifs se fait via une "community string". C'est une sorte de mot de passe utilisé pour contrôler l'accès. Typiquement, ont trouve deux types de community :

- Read-only (RO) : pour consulter les informations sans les modifier.

- Read-write (RW) : pour consulter et modifier les informations.

Les limites de l'authentification de base : 

- Les versions précédentes de SNMP (v1 et v2c) utilisent des communities transmises en clair sur le réseau, ce qui les rend vulnérables aux attaques.

#### 3. Les Apports de SNMPv3

SNMPv3 introduit des améliorations significatives, notamment en matière de sécurité. Voici ce que cette version apporte :

Authentification : Tu peux vérifier que les messages proviennent d’une source fiable.

Confidentialité : Les données sont chiffrées pour éviter qu'elles soient interceptées.

Contrôle d'accès : Des niveaux de privilèges peuvent être définis pour chaque utilisateur.

Avec SNMPv3, c'est une solution beaucoup plus pertinente pour la supervision de nos réseaux.

#### 4. SNMP Traps

Un SNMP Trap est un message non sollicité envoyé par un dispositif à une station de supervision pour signaler un événement important, comme une panne ou une alerte de seuil.

Fonctionnement des Traps : 

Contrairement aux requêtes classiques (get, set), le Trap est "push". Cela signifie que nous n'avons pas besoin d'interroger le dispositif pour recevoir l'information. Grace a cela nous pourrions hypothétiquement réagir plus vite si nos alert sont bien définit .


## 4. Installation SNMTP sur proxmox

Procéder ainsi; rendez vous sur une machine dans le même subnet que la ou vous avez mis votre vm ubuntu qui héberge libre NMS , vous devrez vous connecter depuis votre navigateur préférer à l'ip de votre machine libre NMS (ifconfig/ ip a pour obtenire l'ip):

Et procéder a l'installation en veillant a entrez des information adapter a votre objectifs : 

![image](https://github.com/user-attachments/assets/aa253690-be02-4901-84ed-99753c03aafd)

laisser l'user libre nms si vous le souhaiter , ou changer le pour la sécuriter !

![image](https://github.com/user-attachments/assets/759033f6-9571-42b6-a2de-55415fbac4b1)

procéder à la création des tables : 

![image](https://github.com/user-attachments/assets/5dcb677d-62ff-4bcb-9217-4c824f11e616)

et de la db !

![image](https://github.com/user-attachments/assets/989c96f4-9246-4679-8164-56ea90eb3bbc)


Créer ensuite un user admin !

![image](https://github.com/user-attachments/assets/0156ad09-4e8d-4837-96d7-a68c254923ec)

Finaliser l'installation !

![image](https://github.com/user-attachments/assets/605f1c0b-2843-46b9-95a8-991b82859334)


Pour configurer SNMP sur l’hyperviseur, nous commençons par nous connecter à celui-ci afin d’installer les composants nécessaires. Une simple commande permet d’installer le service SNMP :

```
apt install snmpd
```

Une fois l'installation réalisée, nous passons à la configuration du fichier principal de SNMP, situé à l’emplacement « /etc/snmp/snmpd.conf ». Cette étape est cruciale car elle permet de définir les paramètres requis pour que le service puisse communiquer correctement avec la machine de supervision.

Dans ce fichier, certaines lignes doivent être modifiées. En particulier, nous édition les sections concernant les propriétés "agentAddress" et "rocommunity". Les paramètres sont mis à jour comme suit :

```
agentAddress udp:122
rocommunity public default -V systemonly
```

Ensuite, nous nous assurons que les modifications soient prises en compte. Pour cela, le service SNMPD doit être redémarré. Nous utilisons la commande suivante :

```
systemctl restart snmpd
```

Une fois le service configuré et redémarré, nous retournons sur l’interface de monitoring pour procéder à l’ajout de l’hyperviseur. Les informations nécessaires sont saisies dans les champs appropriés, puis nous validons l'ajout en cliquant sur le bouton « Add device ».

![image](https://github.com/user-attachments/assets/17569e19-9590-4470-9cf4-13f7aaa3137d)


Cette même procédure est répétée pour un second hyperviseur, identifié comme "hyp-stu-222", afin de garantir que tous les nœuds prévus soient supervisés efficacement.


## 5. Conclusion

Ce guide vous a expliqué comment installer et configurer LibreNMS sur une VM Debian. Ce système vous permettra de superviser vos équipements SNMP efficacement et d'incorporer cela sur votre hyperviseur proxmox pour avoir des log gérer efficacement le tout avec libre NMS.

---

## 6. Liens utiles

- [Documentation officielle de LibreNMS](https://docs.librenms.org/)
