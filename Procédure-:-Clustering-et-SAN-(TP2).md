# Table des matières

- 
- 
- 

---

## Page de documentation connexe

- [Cluster D'hyperviseurs](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Cluster-d'hyperviseurs)

---

# Avant de commencer

Pour cette procédure il est nécessaire d'avoir au moins 2 VM avec Debian installé. Pour le faie, suivre la [procédure d'installation](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1)#installer-debian).

Il vous faut également une seconde instance de [proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox), que vous pouvez créer en suivant [ce tutoriel](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1)#proxmox--acc%C3%A8s-au-superviseur).

# (optionnel mais recommandé) permettre les mise à jour Debian

Pour recevoir des mises à jour sur les installation Debian, il faut indiquer aux systèmes les liens des dépôts à utiliser. Par défaut ceux de proxmox sont configurés, remplacer le contenu du fichier /etc/apt/sources.list par ceci :

`deb http://ftp.debian.org/debian bookworm main contrib`

`deb http://ftp.debian.org/debian bookworm-updates main contrib`

`deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription`

`deb http://security.debian.org/debian-security bookworm-security main contrib`

[image]

# Création des Linux Bridge

On va créer six bridges, trois sur chacun des hyperviseurs. Ils se nommerons _san_, _migration_ et _lan_.

Sur le premier hyperviseur, créez le bridge _san_, avec les informations si-dessous :

[image]

Créez ensuite _migration_ avec cette configuration :

[image]

Et enfin _lan_ avec cette configuration :

[image]

Puis répétez ces trois étapes sur l'autre hyperviseur, à la différence qu le bridge _san_ du deuxième hyperviseur doit avoir comme IP 10.250.2.22/24 10.250.2.222/24 :

[image]

# Création du cluster






---
## Liens Utiles

- 