# Table des matières

- [Installation Proxmox](#installation-proxmox)
- [Configuration de Proxmox](#configuration-de-proxmox)
- [Proxmox Enterprise Repository](#Proxmox-Enterprise-Repository)
- [Liens utiles](#liens-utiles)


## Document connexe :

-[Proxmox Prise en main](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

# Installation Proxmox

L'adresse [https://hyp-01.lssystem.be](https://hyp-01.lssystem.be) nous a été fournie. Depuis cette adresse, nous accédons au superviseur Proxmox déjà configuré. Nous allons configurer notre propre serveur Proxmox en suivant une installation graphique depuis l'onglet console de l'interface graphique du Proxmox déjà mis en place par notre administrateur. 
Veuillez noter les spécificités réseau de notre infrastructure et adapter les configurations à vos besoins.

### Configuration de Proxmox

- **Disque** : 8 Go
- **IP** : 172.16.0.16/24
- **Passerelle par défaut** : 172.16.0.1
- **DNS** : 1.1.1.1
- **FQDN** : hyp-stu-221.ephec.lab
- **Interface** : Connectée au bridge MGMT(bridge de managment ) pour que Proxmox ait accès à Internet (voir [Notre infrastructure réseau](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure))



<details>
  <summary>Exemple: Notre Proxmox</summary>
  Il est important de s'assurer que tout la partie hardware a bien été configurer;
  vous trouverez des indication sur les different network devices de notre proxmox [ici]()  

  ![efefezfef](https://github.com/user-attachments/assets/b91e162c-5ba9-413b-bdcb-65504400d30f)
  

</details>

Note: Dans le cadre ou vous voudriez mettre en œuvre un cluster constituer de plusieurs proxmox, veuillez choisire une ip differentes et cohérentes avec votre infrastructure.

## Proxmox Enterprise Repository

Bien que Proxmox soit un logiciel gratuit et open source, il est important de noter qu'il propose également un repository payant. Ce repository contient des mises à jour testées et validées par l'équipe de Proxmox, ce qui garantit une plus grande stabilité pour les environnements de production.

Cependant, pour nos tests dans un contexte éducatif, nous allons désactiver ce service payant et utiliser le repository gratuit proposé par Proxmox. Bien que celui-ci soit moins fiable.

**Supprimez le contenu payant** se trouvant dans `/etc/apt/sources.list.d/*`.

<details>
  <summary>Commande pour supprimer le contenu de /etc/apt/sources.list.d/*</summary>

  ```bash
  sudo rm -rf /etc/apt/sources.list.d/*
  ```

  ![zerezree](https://github.com/user-attachments/assets/743994b3-0c4f-4122-9540-de732bb9431e)

</details>

**Ajoutez ensuite les listes de repositories gratuits** en modifiant le contenu du fichier `/etc/apt/sources.list` :

<details>
  <summary>Liste des repositories gratuits</summary>

  ```plaintext
  deb http://ftp.debian.org/debian bookworm main contrib
  deb http://ftp.debian.org/debian bookworm-updates main contrib
  # Proxmox VE pve-no-subscription repository fourni par proxmox.com,
  # Non recommandé pour un usage en production
  deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
  # Mises à jour de sécurité
  deb http://security.debian.org/debian-security bookworm-security main contrib
  ```

  ![zefzefeeee](https://github.com/user-attachments/assets/06e28c9a-f441-4888-9db9-29173f49643e)

</details>


  
---

## Liens utiles

- [Documentation Proxmox](https://pve.proxmox.com/wiki/Main_Page)
- [Prise en Main de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)
- [Notre infrastructure réseau](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)
