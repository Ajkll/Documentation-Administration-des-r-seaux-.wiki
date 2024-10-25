# Administration des Réseaux : Outils

## Proxmox Virtual Environment (Proxmox VE)

**Proxmox** est un outil open source qui fournit un environnement de virtualisation complet, appelé **Proxmox Virtual Environment**. Cet environnement permet de gérer facilement l'infrastructure virtuelle via une interface graphique conviviale. Il est particulièrement utile pour l'administration des réseaux en permettant de créer et de gérer des machines virtuelles et des conteneurs dans un environnement contrôlé.

### Fonctionnalités principales :

- **Machines virtuelles** :
  - Proxmox supporte la création de machines virtuelles avec **KVM (Kernel-based Virtual Machine)** et **LXC (Linux Containers)**, permettant ainsi la gestion de serveurs virtuels avec isolation complète ou partielle.

- **Stockage et gestion des disques** :
  - Proxmox propose une gestion avancée du stockage, incluant le support des volumes **ZFS**, qui permet d'optimiser la résilience des données grâce aux fonctionnalités comme le **RAID** logiciel. Il supporte également d'autres systèmes de fichiers comme **LVM**, **Ceph**, et bien d'autres.

- **Réseaux virtuels** :
  - Proxmox permet de créer des réseaux virtuels complexes, avec la possibilité de configurer des **bridges** pour connecter les machines virtuelles entre elles ou avec le réseau physique. Il prend également en charge la gestion des **VLANs (Virtual Local Area Networks)**, permettant ainsi de segmenter le trafic réseau de manière fine et sécurisée.

- **Gestion des accès** :
  - Une des forces de Proxmox est sa capacité à définir de manière détaillée les accès utilisateurs, permettant une gestion granulée des droits pour chaque utilisateur ou groupe, notamment à travers l’hyperviseur.

- **Hyperviseur** :
  - Le hyperviseur de Proxmox, qui utilise **KVM**, permet une gestion performante des machines virtuelles avec un support matériel natif pour la virtualisation.

- **Clustering et haute disponibilité** :
  - Proxmox VE offre également la possibilité de configurer des **clusters**, permettant ainsi une gestion centralisée des différents nœuds physiques. Cela permet de créer une infrastructure à haute disponibilité, où les machines virtuelles peuvent être migrées d’un hôte à un autre sans interruption de service.

### Pourquoi utiliser Proxmox VE ?

Proxmox VE se distingue par la richesse de ses fonctionnalités et la simplicité de son interface graphique, ce qui en fait un outil essentiel pour l'administration des réseaux virtuels et physiques. 

Dans le cadre de ce cours, **nous utiliserons Proxmox pour déployer et gérer des infrastructures virtuelles**, en simulant des réseaux et des serveurs dans un environnement virtualisé.

## Liens utiles

- **Documentation officielle** : [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- **Forums et communauté** : [Proxmox Community Forum](https://forum.proxmox.com/)
- **Tutoriels et guides** : Une recherche sur YouTube ou GitHub peut fournir de nombreux guides vidéo et des exemples de configurations adaptées à différents cas d'utilisation.
