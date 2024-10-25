# Table des matières

1. [Installation Proxmox](#installation-proxmox)
2. [Configuration de Proxmox](#configuration-de-proxmox)
3. [Liens utiles](#liens-utiles)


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
- **Interface** : Connectée au bridge LAN pour que Proxmox ait accès à Internet (voir [Notre infrastructure réseau](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure))

---

## Liens utiles

- [Documentation Proxmox](https://pve.proxmox.com/wiki/Main_Page)
- [Prise en Main de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)
