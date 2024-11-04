# Administration des Réseaux : Outils Table des matiéres


- [PROXMOX Introduction](#Proxmox_intro_test)
- [Fonctionnalités principales](#Fonctionnalites_principales)
- [Liens utiles](#Liens_utiles)

---

## <a name="Proxmox_intro_test"> Virtual Environment (Proxmox VE)

**Proxmox** est un outil open source qui fournit un environnement de virtualisation complet, appelé **Proxmox Virtual Environment**. Cet environnement permet de gérer facilement l'infrastructure virtuelle via une interface graphique . Il est particulièrement utile pour l'administration des réseaux en permettant de créer et de gérer des machines virtuelles et des conteneurs dans un environnement contrôlé par l'hyperviseur proxmox utilisant un kernel baser sur l'architechture debian 12 pour kvm et une architechture linux optimiser pour Lxc.

---

## <a name="Fonctionnalites_principales"> Fonctionnalités principales 

- **Machines virtuelles** :
  - Proxmox supporte la création de machines virtuelles avec **KVM (Kernel-based Virtual Machine)** et **LXC (Linux Containers)**, permettant ainsi la gestion de serveurs virtuels avec isolation complète ou partielle permettant un accès plus au moins important sur le matériel de l'os hôte.

- **Stockage et gestion des disques** :
  - Proxmox propose une gestion avancée du stockage, incluant le support des volumes **ZFS**, permettant ainsi de définir une résilience des données adapter au besoin de l'utilisateur; grâce aux fonctionnalités comme le **RAID** logiciel ces données peuvent être notamment reconstituer ou avoir avoir des performance plus au moins accrue. [lien-guide-raide](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Guide-RAID)

  - Lvm est un système pour gérer nos disques logique avec une flexibilité pour redimensionner nos disques ,les déplacer , se sera donc très pratique en combinaison avec ISCSI , nous pourrons donc gérer ces disque depuis le réseau , réseau qui peut être partager entre différent nœud cluster.



- **Réseaux virtuels** :
  - Proxmox permet de créer des réseaux virtuels complexes, avec la possibilité de configurer des **bridges** pour connecter les machines virtuelles entre elles ou avec le réseau physique. Il prend également en charge la gestion des **VLANs (Virtual Local Area Networks)**, permettant ainsi de segmenter le trafic réseau de manière fine et sécurisée.
Un bridge nommé VmbrX (virtuale machine bridge) par proxmox est un bridge linux virtuelle permettant aux machine virtuelle qui y sont connecter de parler entre elle grace au vmbridge qui réservera les adresses mac et agira comme un switch dans un lan les VM pourront des lors s'envoyer des paquets ou plus généralement de connecter des interfaces réseau entre elle ces bridge sont comme leurs nom l'indique des pont entre les interface virtuelle des vm et les interface physique de leur machine / serveur hôte.

   Les bridge utilise donc l'interface réseau physique de l’hôte par exemple `enp6sxx` : 

   - "en" signifie que c'est une interface Ethernet.
   - "p6" indique le bus PCI sur lequel la carte réseau est connectée (6 dans notre cas).
   - "sxx" fait référence au slot sur ce bus PCI


- **Gestion des accès** :
  - Une des forces de Proxmox est sa capacité à définir de manière détaillée les accès utilisateurs, permettant une gestion granulée des droits pour chaque utilisateur ou groupe, notamment à travers l’hyperviseur.

- **Hyperviseur** :
  - L'hyperviseur de Proxmox, qui utilise **KVM**, permet une gestion performante des machines virtuelles avec un support matériel natif pour la virtualisation, l'hyperviseur proxmox reste accessible en ligne de commandes via la console.

- **Clustering et haute disponibilité** 
 Les avantages sont nombreux : 
   - Haute disponibilité (si un nœud tombes les autre prenne le relais )
   - Gestion centralisé (nous pouvons avec un san gérer partager entres les nœud les disques (ex: ISCSI +LVM) / les fichier(NFT) , ...
   - Performance (nous pouvons équilibrer les charges entre nos nœuds )
   - Scalabilité (une fois notre infrastructure (san) + cluster en place il est facile d'ajouter des neud et de bien les intégrer dans notre infrastructure.  
   - ect ...

---

## <a name="Liens_utiles"> Liens utiles

- **Documentation officielle** : [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- **Forums et communauté** : [Proxmox Community Forum](https://forum.proxmox.com/)

