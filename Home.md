# Administration des Réseaux : Outils Table des matiéres


- [PROXMOX Introduction](#Proxmox_intro_test)

---

## <a name="Proxmox_intro_test"> Virtual Environment (Proxmox VE)

**Proxmox** est un outil open source qui fournit un environnement de virtualisation complet, appelé **Proxmox Virtual Environment**. Cet environnement permet de gérer facilement l'infrastructure virtuelle via une interface graphique . Il est particulièrement utile pour l'administration des réseaux en permettant de créer et de gérer des machines virtuelles et des conteneurs dans un environnement contrôlé par l'hyperviseur proxmox utilisant un kernel baser sur l'architechture debian 12 pour kvm et une architechture linux optimiser pour Lxc.

### Fonctionnalités principales :

- **Machines virtuelles** :
  - Proxmox supporte la création de machines virtuelles avec **KVM (Kernel-based Virtual Machine)** et **LXC (Linux Containers)**, permettant ainsi la gestion de serveurs virtuels avec isolation complète ou partielle permetant un acces plus au moin important sur le matériel de l'os hote.

- **Stockage et gestion des disques** :
  - Proxmox propose une gestion avancée du stockage, incluant le support des volumes **ZFS**, permettant ainsie de definire une résilience des données adapter au besoin de l'utilisateur; grâce aux fonctionnalités comme le **RAID** logiciel ces données peuvent etre notament reconstituer ou avoir avoir des performance plus au moins accrue.

### Guide sur le RAID

<details>

## Table des matières

- [Performance seule](#performance-seule)
- [Tolérance de panne avec performance en lecture](#tolerance-de-panne-lecture)
- [Tolérance de panne avec espace optimisé](#tolerance-de-panne-espace)
- [Haute disponibilité et performance](#haute-disponibilite-performance)

---

### <a name="performance-seule"></a>Performance seule

  RAID 0 offre la meilleure performance mais n'a pas de tolérance de panne. 
  - **Avantage :** Très rapide, parfait pour des applications exigeantes en vitesse.
  - **Inconvénient :** Perte de données en cas de panne d'un disque.


### <a name="tolerance-de-panne-lecture"></a>Tolérance de panne avec performance en lecture


  RAID 1 offre une redondance des données avec une tolérance de panne.
  - **Avantage :** Lecture rapide, sécurité accrue avec redondance.
  - **Inconvénient :** Espace disque réduit de moitié.

  RAID 10 combine les avantages de RAID 1 et RAID 0.
  - **Avantage :** Performance élevée en lecture et tolérance de panne.
  - **Inconvénient :** Nécessite un grand nombre de disques, espace disque réduit.


### <a name="tolerance-de-panne-espace"></a>Tolérance de panne avec espace optimisé


  RAID 5 optimise l'espace et offre une tolérance de panne.
  - **Avantage :** Bon compromis entre espace disque et sécurité.
  - **Inconvénient :** Performance moindre comparée à RAID 10.


  RAID 6 est similaire à RAID 5 mais peut tolérer la panne de deux disques.
  - **Avantage :** Sécurité accrue avec tolérance de panne pour deux disques.
  - **Inconvénient :** Performance en écriture plus lente que RAID 5.


### <a name="haute-disponibilite-performance"></a>Haute disponibilité et performance

  Combinaison de RAID 1 et RAID 0 offrant haute disponibilité et grande performance.


  Combinaison de RAID 5 et RAID 0 pour une haute disponibilité et une meilleure performance.

  Combinaison de RAID 6 et RAID 0 pour haute disponibilité avec une tolérance de panne plus élevée.


</details>

- **Réseaux virtuels** :
  - Proxmox permet de créer des réseaux virtuels complexes, avec la possibilité de configurer des **bridges** pour connecter les machines virtuelles entre elles ou avec le réseau physique. Il prend également en charge la gestion des **VLANs (Virtual Local Area Networks)**, permettant ainsi de segmenter le trafic réseau de manière fine et sécurisée.

- **Gestion des accès** :
  - Une des forces de Proxmox est sa capacité à définir de manière détaillée les accès utilisateurs, permettant une gestion granulée des droits pour chaque utilisateur ou groupe, notamment à travers l’hyperviseur.

- **Hyperviseur** :
  - L'hyperviseur de Proxmox, qui utilise **KVM**, permet une gestion performante des machines virtuelles avec un support matériel natif pour la virtualisation.

- **Clustering et haute disponibilité** :
  - Proxmox VE offre également la possibilité de configurer des **clusters**, permettant ainsi une gestion centralisée des différents nœuds physiques. Cela permet de créer une infrastructure à haute disponibilité, où les machines virtuelles peuvent être migrées d’un hôte à un autre sans interruption de service.


## Liens utiles

- **Documentation officielle** : [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- **Forums et communauté** : [Proxmox Community Forum](https://forum.proxmox.com/)

