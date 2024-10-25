# Table des matières
- [Page de documentation connexe](#page-de-documentation-connexe)
- [Proxmox : Accès au superviseur](#proxmox--accès-au-superviseur)
- [Créer deux Linux Bridge et une VM](#créer-deux-linux-bridge-et-une-vm)
- [Installer Debian](#installer-debian)
- [Configurer les IPs et Default Gateway](#configurer-les-ips-et-default-gateway)
- [Activer le routage](#activer-le-routage)
- [Vérification de la connectivité](#vérification-de-la-connectivité)
- [Liens utiles](#liens-utiles)

---

![Outils Windows](https://raw.githubusercontent.com/user-attachments/assets/b7ebda7d-68c7-4daa-a8ff-c61c1813a30f)
## Page de documentation connexe
- [Notre Infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)
- [Prise en Main de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

---

## Proxmox : Accès au superviseur
Pour accéder à votre espace de travail Proxmox une fois celui-ci mis en place :  
Connectez-vous avec un outil permettant les communications à distance (Remote Desktop Protocol, RDP).  
Comme son nom l'indique, RDP vous permettra, via un canal TCP/IP sur un port réseau dédié et chiffré (port 3389 par **défaut**), de vous connecter à distance sur un ordinateur et de le contrôler aisément avec un léger délai, en utilisant son clavier et sa souris à distance.  
Nous utiliserons l'adresse IP 193.190.65.82 et le port 33892 (modifier) ; veuillez vous référer à votre cas spécifique.  
[Notre infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure) ne permettra une telle opération que depuis le LAN de l'EPHEC, en fonction du PC ciblé. Une fois la connexion établie, ouvrez l'interface graphique de Proxmox sur votre navigateur.

<details>
  <summary>Outils Windows pour RDP</summary>
  ![Outils Windows](https://raw.githubusercontent.com/user-attachments/assets/b7ebda7d-68c7-4daa-a8ff-c61c1813a30f)
</details>

---

## Créer deux Linux Bridge et une VM
La prochaine étape pour réaliser [l'infrastructure visée](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure) consiste à configurer votre hyperviseur Proxmox afin de gérer tous les éléments nécessaires à son bon fonctionnement, vis-à-vis de l'hôte sur lequel l'hyperviseur Proxmox est installé.  
Vous pouvez configurer les parties relatives à la section hardware de votre hyperviseur. Nous configurerons les points suivants :
- Deux Linux bridges permettront de compléter notre infrastructure et de connecter entre elles nos trois machines virtuelles, créant ainsi un réseau au sein de notre hyperviseur.
- Nous choisirons la VM 103 comme routeur.

<details>
  <summary>Créer deux Linux bridges</summary>
  ![Créer deux Linux bridges 1](https://raw.githubusercontent.com/user-attachments/assets/0c38f915-4373-4dc3-ab4e-b20860f10115)  
  ![Créer deux Linux bridges 2](https://raw.githubusercontent.com/user-attachments/assets/fb6c2912-39b5-48c1-8206-6d44b292a4a5)
</details>

<details>
  <summary>ZFS</summary>
  ![ZFS](https://raw.githubusercontent.com/user-attachments/assets/ec15a54b-d495-45cb-86ce-6de46422a5ff)
</details>

**Note :** Pour la sécurité de vos disques virtuels, nous mettrons en place une solution RAID 1. [Doc](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Guide-RAID), n'oubliez pas de sauvegarder vos changements !

---

## Installer Debian
Proxmox vous permet d'installer l'OS de votre choix. Pour ce faire, procurez-vous une image ISO : dans notre cas, Debian 12 (parfaitement adaptée pour Proxmox) sera utilisée. Vous pouvez télécharger l'ISO ici : [Debian 12.7.0 ISO](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso).

La configuration des VM et de leurs OS est simple et linéaire. Cependant, faites attention à bien installer vos préférences ainsi que les informations réseau relatives à notre infrastructure, notamment le GRUB, sans quoi votre VM ne parviendra pas à démarrer Debian.

<details>
  <summary>Hardware virtuel de la VM 1 :</summary>
  ![Hardware VM 1](https://raw.githubusercontent.com/user-attachments/assets/1e3c9fd2-3bdc-4cc2-b3d0-49afaaf44f9f)
</details>

<details>
  <summary>Hardware virtuel de la VM 2 :</summary>
  ![Hardware VM 2](https://raw.githubusercontent.com/user-attachments/assets/550c041f-6cc6-49f4-b215-55e47d5eb27f)
</details>

<details>
  <summary>Hardware virtuel de la VM 3 :</summary>
  ![Hardware VM 3](https://raw.githubusercontent.com/user-attachments/assets/142cbb36-a765-45fa-bd17-7561f4a677eb)
</details>

**Note :** Proxmox offre la possibilité, par un simple double-clic sur votre VM, de la dupliquer. Pensez bien à vous assurer que votre hyperviseur Proxmox dispose de suffisamment d'espace de stockage pour toutes les VM, sans quoi vous devrez supprimer les VM trop volumineuses et recommencer l'installation de Debian 12.

---

## Configurer les IPs et Default Gateway
<details>
  <summary>Configuration réseau de la VM 1 :</summary>
  Il n'y a rien à changer dans la première VM puisque la configuration a été faite lors de l'installation :
  ![Configuration réseau VM 1](https://raw.githubusercontent.com/user-attachments/assets/a46d68ac-db98-447e-8a7d-bbc35c0ed97f)
</details>

<details>
  <summary>Configuration réseau de la VM 2 :</summary>
  Dans la VM 2, il faut mettre une IP différente, dans un sous-réseau différent (en /24). La default gateway est toujours l'IP de la VM 3 dans ce sous-réseau :
  ![Configuration réseau VM 2](https://raw.githubusercontent.com/user-attachments/assets/062913b8-4e81-437d-8663-f836ff5c7674)
</details>

<details>
  <summary>Configuration réseau de la VM 3 :</summary>
  La VM 3 doit avoir une IP pour chaque interface :
  ![Configuration réseau VM 3](https://raw.githubusercontent.com/user-attachments/assets/a3f62d71-0165-4f40-a19b-07822bb0d66d)
</details>

**Résolution possible de problèmes liés à notre infrastructure :**
<details>
  <summary>Si vous ne parvenez pas à éditer vos fichiers : Configurer SPICE pour les VMs</summary>
  Pour chaque VM, allez dans Matériel > Affichage et sélectionnez SPICE. Il faut utiliser le terminal SPICE pour que le clavier fonctionne correctement avec les VMs. Consultez également RDP et ses spécificités, ainsi que notre infrastructure, ce qui explique les difficultés de contrôle de notre clavier entre plusieurs couches de VM.
  ![Configurer SPICE](https://raw.githubusercontent.com/user-attachments/assets/c6a8374b-d7b6-4ce4-aaa1-3f81b0496776)
</details>

---

## Activer le routage
<details>
  <summary>Configurer le routage sur la VM 3 :</summary>
  Pour activer le routage sur la VM 3, il suffit de dé-commenter cette ligne dans le fichier `/etc/sysctl.d/99-sysctl.conf` :
  ![Configurer le routage](https://raw.githubusercontent.com/user-attachments/assets/675c7735-8392-46f6-9049-8d35d6040d84)
</details>

---

## Vérification de la connectivité
Une simple vérification de la connectivité de bout en bout via des pings entre les différentes VMs devrait confirmer la bonne mise en place de cette procédure. En cas d'erreur, veuillez vous référer à la [documentation officielle de Proxmox](https://pve.proxmox.com/pve-docs/) ou relire les points précédents.

<details>
  <summary>Vérifier le ping de la VM 1 vers la VM 3 :</summary>
  ![Ping VM 1 vers VM 3](https://raw.githubusercontent.com/user-attachments/assets/bb64041a-aae8-4137-9cef-f90573a0404c)
</details>

<details>
  <summary>Vérifier le ping de la VM 3 vers la VM 1 :</summary>
  ![Ping VM 3 vers VM 1](https://raw.githubusercontent.com/user-attachments/assets/7e27d59d-58e9-4820-b6dd-51e7b0187947)
</details>

<details>
  <summary>Vérifier le ping de la VM 1 vers la VM 2 :</summary>
  ![Ping VM 1 vers VM 2](https://raw.githubusercontent.com/user-attachments/assets/f9194f6e-d7e7-4ec6-b7b6-de0251930243)
</details>

---

## Liens utiles
- [Documentation Proxmox](https://pve.proxmox.com/wiki/Main_Page)
- [Documentation RDP](https://en.wikipedia.org/wiki/Remote_Desktop_Protocol)
- [Télécharger l'outil Bureau à distance pour Windows](https://support.microsoft.com/fr-fr/windows/utilisation-du-bureau-%C3%A0-distance-5fe128d5-8fb1-7a23-3b8a-41e636865e8c)
- [Bureau à distance pour Windows](https://support.microsoft.com/fr-fr/windows/utilisation-du-bureau-%C3%A0-distance-5fe128d5-8fb1-7a23-3b8a-41e636865e8c)
- [Documentation Debian](https://www.debian.org/doc/)
