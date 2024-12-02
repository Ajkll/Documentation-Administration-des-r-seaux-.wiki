Rédiger par Jacobs Alexis et Louis Abraham
---
# Table des matières

- [Page de documentation connexe](#page-de-documentation-connexe)
- [Proxmox : Accès au superviseur](#proxmox--accès-au-superviseur)
- [Créer deux Linux Bridge et vos deux disque virtuels](#Créer-deux-Linux-Bridge-et-vos-deux-disque-virtuels)
- [Installer Debian](#installer-debian)
- [Configurer les IPs et Default Gateway](#configurer-les-ips-et-default-gateway)
- [Activer le routage](#activer-le-routage)
- [Vérification de la connectivité](#vérification-de-la-connectivité)
- [Bonus Connectivite internet](#Bonus-Connectivite-internet)
- [Liens utile](#liens-utiles)

---

## Page de documentation connexe

- [Notre Infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)
- [Prise en Main de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

---
# Proxmox : Accès au superviseur 


Pour accéder à votre espace de travail Proxmox une fois [celui ci mis en place](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox) :  

Veuillez ensuite suivre ce tutorielle pour vous connecter a votre espace de travaille : [ici](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox-:-Acc%C3%A8s-au-superviseur)

---

## Créer deux Linux Bridge et vos deux disque virtuels

La prochaine étape pour réaliser [l'infrastructure visée](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure) consiste à configurer votre hyperviseur Proxmox afin de gérer tous les éléments nécessaires à son bon fonctionnement, vis-à-vis de l'hôte sur lequel l'hyperviseur Proxmox est installé.  
Vous pouvez configurer les parties relatives à la section hardware de votre hyperviseur. Nous configurerons les points suivants :

Deux Linux bridges permettront de compléter notre infrastructure et de connecter entre elles nos trois machines virtuelles, créant ainsi un réseau au sein de notre hyperviseur.
Nous choisirons la vm 103 comme routeur.

<details>
  <summary>vmbr</summary>

  ![vmbr](https://github.com/user-attachments/assets/973e6d49-a808-4ea4-bd83-1f4b362ed5ca)


</details>

<details>
  <summary>ZFS</summary>

  ![ZFS](https://github.com/user-attachments/assets/ec15a54b-d495-45cb-86ce-6de46422a5ff)

</details>

Note : Pour la sécurité de vos disques virtuels, nous mettrons en place une solution RAID 1. [Doc](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Guide-RAID), n'oubliez pas de sauvegarder vos changements !

---

## Installer Debian

Proxmox vous permet d'installer l'OS de votre choix. Pour ce faire, procurez-vous une image ISO : dans notre cas, Debian 12 (parfaitement adaptée pour Proxmox) sera utilisée. Vous pouvez télécharger l'ISO ici : [Debian 12.7.0 ISO](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso).

La configuration des VM et de leurs OS est simple et linéaire. Cependant, faites attention à bien installer vos préférences ainsi que les informations réseau relatives à notre [infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure), notamment le GRUB, sans quoi votre VM ne parviendra pas à démarrer Debian.

<details>
  <summary>Hardware virtuel de la VM 1 :</summary>

  ![31](https://github.com/user-attachments/assets/1e3c9fd2-3bdc-4cc2-b3d0-49afaaf44f9f)
</details>

<details>
  <summary>Hardware virtuel de la VM 2 :</summary>

  ![32](https://github.com/user-attachments/assets/550c041f-6cc6-49f4-b215-55e47d5eb27f)
</details>

<details>
  <summary>Hardware virtuel de la VM 3 :</summary>

  ![33](https://github.com/user-attachments/assets/142cbb36-a765-45fa-bd17-7561f4a677eb)
</details>

Note: Proxmox offre la possibilité par un simple double-click sur votre Vm de la dupliquez penser bien a cette effet a vous assurer que votre hyperviseur proxmox dispose de suffisamment d'espaces de stockage pour toutes les vm sans quoi vous devrez supprimer les vm Trop volumineuse et recommencer l'installation debian 12.

---

## Configurer les IPs et Default Gateway

<details>
  <summary>Configuration réseau de la VM 1 :</summary>

  Il n'y a rien à changer dans la première VM puisque la configuration a été faite lors de l'installation :

  ![VM101](https://github.com/user-attachments/assets/d2d2402d-e086-4776-bd5d-dd8d2e70314d)

</details>

<details>
  <summary>Configuration réseau de la VM 2 :</summary>

  Dans la VM 2, il faut mettre une IP différente, dans un sous-réseau différent (en /24). La default gateway est toujours l'IP de la VM 3 dans ce sous-réseau :

  ![VM102](https://github.com/user-attachments/assets/8781d900-592f-4d1f-a52f-393bc24b7a09)

</details>

<details>
  <summary>Configuration réseau de la VM 3 :</summary>

  La VM 3 doit avoir une IP pour chaque interface :

  ![VM103](https://github.com/user-attachments/assets/ba9648dd-111c-4518-bc13-e44839cb123c)

</details>

Note: Résolution possible de problème lier a notre infrastructure: 

<details>
  <summary>Si vous ne parvenez pas à éditer vos fichiers : Configurer SPICE pour les VMs</summary>


  Pour chaque VM, allez dans Matériel > Affichage et sélectionnez SPICE. Il faut utiliser le terminal SPICE pour que le clavier fonctionne correctement avec les VMs. Consultez également RDP et ses spécificités, ainsi que notre infrastructure, ce qui explique les difficultés de contrôle de notre clavier entre plusieurs couches de VM.

  ![24](https://github.com/user-attachments/assets/c6a8374b-d7b6-4ce4-aaa1-3f81b0496776)
</details>


---

## Activer le routage

<details>
  <summary>Configurer le routage sur la VM 3 :</summary>

  Pour activer le routage sur la VM 3, il suffit de dé-commenter cette ligne dans le fichier `/etc/sysctl.d/99-sysctl.conf` :

  ![62](https://github.com/user-attachments/assets/675c7735-8392-46f6-9049-8d35d6040d84)
</details>

---

## Vérification de la connectivité

Une simple vérification de la connectivité de bout en bout via des pings entre les différentes VMs devrait alors confirmer la bonne mise en place de cette procédure. En cas d'erreur, veuillez vous référer à la [documentation officielle de Proxmox](https://pve.proxmox.com/pve-docs/) ou relire les points précédents.

<details>
  <summary>Vérifier le ping de la VM 1 vers la VM 2 :</summary>

  ![1ver2](https://github.com/user-attachments/assets/3daab6a4-820e-461e-9f3b-cb2c1955f46f)


</details>

<details>
  <summary>Vérifier le ping de la VM 2 vers la VM 1:</summary>


  ![2vers1](https://github.com/user-attachments/assets/178b00af-d966-4abd-aa18-3d2a0329a2e3)


 
</details>

Note : continuer la vérification pour vous assurer de la connectivité de bout en bout.
---



## Bonus Connectivite internet

Si vous souhaité aller plus loin et connecter vos Vm à internet par le biais de Vmbr0:
veuillez suivre ce [tutorielle](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Connectez-vos-Machine-Virtuelle-%C3%A0-Internet)

## Liens Utiles

- [Documentation Proxmox](https://pve.proxmox.com/wiki/Main_Page)

- [Documentation Debian](https://www.debian.org/doc/)