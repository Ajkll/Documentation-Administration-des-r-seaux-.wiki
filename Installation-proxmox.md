# Table des matières

- [Installation Proxmox](#installation-proxmox)
- [Configuration de Proxmox](#configuration-de-proxmox)
- [Liens utiles](#liens-utiles)


## Document connexe :

-[Proxmox Prise en main](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

# Installation Proxmox

L'adresse [https://hyp-01.lssystem.be](https://hyp-01.lssystem.be) nous a été fournie. Depuis cette adresse, nous accédons au superviseur Proxmox déjà configuré. Nous allons configurer notre propre serveur Proxmox en suivant une installation graphique depuis l'onglet console de l'interface graphique de Proxmox déjà en place (pas la nôtre). Veuillez noter les spécificités réseau de notre infrastructure et adapter les configurations à vos besoins.

### Configuration de Proxmox

- **Disque** : 8 Go
- **IP** : 172.16.0.16/24
- **Passerelle par défaut** : 172.16.0.1
- **DNS** : 1.1.1.1
- **FQDN** : hyp-stu-221.ephec.lab
- **Interface** : Connectée au bridge MGMT(bridge de managment qui dans notre cas est gérer par l'administrateur) pour que Proxmox ait accès à Internet (voir [Notre infrastructure réseau](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure))

<details>
  <summary>Notre Proxmox</summary>

  ![efefezfef](https://github.com/user-attachments/assets/b91e162c-5ba9-413b-bdcb-65504400d30f)

</details>

Note: Dans le cadre ou vous voudriez mettre en œuvre un cluster constituer de plusieurs proxmox, veuillez choisire une ip differentes et cohérentes avec votre infrastructure.


  
---

## Liens utiles

- [Documentation Proxmox](https://pve.proxmox.com/wiki/Main_Page)
- [Prise en Main de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)
