# Table des matières

- [Notre infrastructure réseau](#Notre-infrastructure-réseau)
- [Tableau d'adressage reseaux](#tableau-dadressage-reseaux)


## Notre infrastructure réseau
---
## Schéma réseau simplifier 
![fzefefeeeeeffe](https://github.com/user-attachments/assets/80b9148e-3036-49c9-adef-80430227a5b2)

_Note : schéma non fini_

---

## Description:

De par les spécificités techniques requises pour l'infrastructure de notre réseau et les considérations de sécurité, notre infrastructure se divise en plusieurs hyperviseurs(ephec) tournant sur un nombre défini de ressources machines (ces hyperviseurs allant de hyp01 à hyp04), Étant le groupe 22 nous nous trouvons sur l'hyperviseur 2 (ou dit autrement le second nœuds du cluster proxmox mis en place par l'ephec) accessible [ici](https://hyp-02.lssystem.be/#v1:0:=qemu%2F4221:4:::::8::).

**Ces hyperviseurs** contienne pour leurs groupes respective des hyperviseur proxmox que nous configurons lors des procédure . Le schéma ci-dessous donne une vision de ces hyperviseurs avec accès à internet par le serveur jump ( accessible en rdp : 193.190.65.82:33892), propre à notre groupe. Ce serveur nous permet de ne pas passer par les pare-feu mis en place par l'ephec; nous pouvons également remarquer les différents interfaces et machines contenue dans nos hyperviseurs(étudiants) ainsi que les composants réseau qui constitue notre cluster de 2 proxmox , nous remarquons que nos vm accèdent internet via  le linux bridge Vmbr0 , que nos Cluster/vm peuvent communiquer via le linux bridge "lan" qui est un lan priver pour notre cluster , que le linux bridge Migration assure la migration de nos vm grâce a notre reseau san dedier au partage et stockage de données (MTU de 9000 qui permet de réduire les fragments de paquets et d’améliorer les performances lors des transferts de données.); ce reseau san accesible par le protocole ISCSI , et Lvm est configuré sur notre san ce qui permet d'avoir des espace de stockage facilement redimentionnable sous la forme de de volume logique qui peuvent egalement etre deplace le tout dans notre reseau de stockage dedier (san) cela permet de centralliser les donner de faciliter la migration de vm notament, nous avons des lors une vm101 ce trouvant dans l'autre noeud de notre cluster (haut performance , haute disponibiliter ect) ; veuillez trouver par ce [lien](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox) plus d'information sur les avantage que le clustering offre .


    Nos hyperviseurs (HYP-STU-221 et HYP-STU-222) se connectent au SAN via iSCSI. Ce lien peut être symbolisé par une flèche ou une ligne allant de chaque hyperviseur vers le carré bleu (SAN).
    Une fois la connexion iSCSI établie, le SAN est accessible à Proxmox, et LVM permet d’organiser cet espace de stockage en plusieurs volumes logiques, partagés entre les hyperviseurs. Ces volumes logiques sont les emplacements où les VMs peuvent être stockées.
    Le fait que les deux hyperviseurs accèdent au même SAN via iSCSI et que LVM gère le stockage facilite la migration des VMs, puisque leurs données sont centralisées et disponibles à partir de n'importe quel hyperviseur. 

## Tableau d'adressage reseaux

---
### Hyperviseur : **hyp-stu-221**

| **Interface**         | **Adresse MAC**      | **Adresse IP/CIDR** | **Nom Linux** | **Bridge Linux**                    | **MTU** | **VLAN-Aware** |
|-----------------------|----------------------|----------------------|---------------|-------------------------------------|---------|----------------|
| Network Device 0      | BC:24:11:79:CC:CE    | 172.16.0.22/24      | enp6s18       | **vmbr0** (Mgmt "management")       | 1500    | Non            |
| Network Device 1      | -                    | -                    | aucun        | vmbr1                               | 1500    | Non            |
| Network Device 2      | -                    | -                    | aucun        | vmbr2                               | 1500    | Non            |
| Network Device 4      | BC:24:11:CF:10:5F    | 10.250.22.22/24     | enp6s19      | migration                           | 1500    | Non            |
| Network Device 3      | BC:24:11:AF:CE:70    | 10.250.2.22/24      | enp6s20      | san                                 | 9000    | Non            |
| Network Device 5      | BC:24:11:02:75:5C    | -                    | enp6s21      | lan                                 | 1500    | **Oui**        |

---
### Hyperviseur : **hyp-stu-222**

| **Interface**         | **Adresse MAC**      | **Adresse IP/CIDR** | **Nom Linux** | **Bridge Linux**                   | **MTU** | **VLAN-Aware** |
|-----------------------|----------------------|----------------------|---------------|------------------------------------|---------|----------------|
| Network Device 0      | BC:24:11:F7:22:DD    | 172.16.0.222/24     | enp6s18       | **vmbr0** (Mgmt "management")      | 1500    | Non            |
| Network Device 2      | BC:24:11:4C:EE:FD    | 10.250.22.222/24    | enp6s19      | migration                          | 1500    | Non            |
| Network Device 1      | BC:24:11:97:69:08    | 10.250.2.222/24     | enp6s20      | san                                | 9000    | Non            |
| Network Device 3      | BC:24:11:49:60:9C    | -                    | enp6s21      | lan                                | 1500    | **Oui**        |



  