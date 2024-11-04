# Table des matières

- [Notre infrastructure réseau](#Notre-infrastructure-réseau)
- [Schema reseau simplifier](#Schema-reseau-simplifier)
- [Description](#Description)
- [Tableau d'adressage reseaux](#tableau-dadressage-reseaux)


## Notre infrastructure réseau
---
## Schema reseau simplifier 

![fzefefeeeeeffe](https://github.com/user-attachments/assets/35e4d527-f829-4c67-b495-421cc5856950)

_Note : schéma non fini_

---

## Description

**En raison des spécificités techniques requises pour l'infrastructure de notre réseau et des considérations de sécurité, notre infrastructure se divise en plusieurs hyperviseurs (EPHEC) tournant sur un nombre défini de machines. Ces hyperviseurs vont de hyp01 à hyp04. Étant le groupe 22, nous nous trouvons sur l'hyperviseur 2 (ou, dit autrement, le second nœud du cluster Proxmox mis en place par l'EPHEC), accessible [ici](https://hyp-02.lssystem.be/#v1:0:=qemu%2F4221:4:::::8::).**

**Ces hyperviseurs** contiennent, pour leurs groupes respectifs, des hyperviseurs Proxmox que nous configurons lors des procédures. Le schéma ci-dessous donne une vision de ces hyperviseurs, avec un accès à Internet par le serveur Jump (accessible en RDP : 193.190.65.82:33892), propre à notre groupe. Ce serveur nous permet de ne pas passer par les pare-feu mis en place par l'EPHEC. Nous pouvons également remarquer les différentes interfaces et machines contenues dans nos hyperviseurs (étudiants), ainsi que les composants réseau qui constituent notre cluster de 2 Proxmox. 

Nous notons que nos VM accèdent à Internet via le Linux bridge vmbr0, que nos clusters/VM peuvent communiquer via le Linux bridge "lan", qui est un LAN privé pour notre cluster, et que le Linux bridge Migration qui assure la migration de nos VM grâce à notre réseau SAN dédié au partage et au stockage de données (MTU de 9000, ce qui permet de réduire les fragments de paquets et d’améliorer les performances lors des transferts de données). Ce réseau SAN est accessible par le protocole iSCSI. LVM est configuré sur notre SAN, ce qui permet d'avoir des espaces de stockage facilement redimensionnables sous la forme de volumes logiques qui peuvent également être déplacés. Tout cela dans notre réseau de stockage dédié (SAN) permet de centraliser les données et de faciliter la migration de VM. Notamment, nous avons une VM101 qui se trouve dans l'autre nœud de notre cluster (hautes performances, haute disponibilité, etc.). Veuillez trouver plus d'informations sur les avantages que le clustering offre via ce [lien](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox).

#### En Résumer

-Les bridges Vmbr1 et Vmbr2 sont juste des connections a nos interfaces physique de nos vm et agissent donc simplement comme des Switch en résolvant les adresse mac (couche 2 pas de routage ici) .

-Le bridge migration est donc le bridge réseau qui sera utilisé spécifiquement pour la communication entre les nœuds du cluster, en particulier pour les opérations de migration.

-Le bridge lan est un réseau(lan) privée pour nos 2 vm. 

-Le bridge san est notre réseau(lan pour les fichiers) dédié au partage et au stockage de données.

-Le bridge Mgmt est le bridge dédier aux management et nous donnes aux hyp et aux vm accès a internet, tout en assurant ces fonction de management (surveillance pour l'admin réseau ect, il est une interface non direct aux infrastructure sensible de l'ephec). 


#### Les ports indiquées:

-RDP ( protocole de contrôle a distance pour acceder au jump) :33892 (modifier)

-ISCSI (protocole d'acces au san utiliser par nos hyp) :3260 (default)

-Accès au superviseurs , :8006 (ex: https://172.16.0.222:8006)

#### Les ip indiquées:

-193.190.65.82 (Ip de la Jump 22 accessible depuis le lan de l'ephec)

-172.16.0.22 (hyp-stu-221)

-172.16.0.222 (hyp-stu-222)

-172.16.2.1 (Interface reseau de VM3 ,default-gateway de VM102)

-172.16.1.1 (Interface reseau de VM3 ,default-gateway coter LAN)  
 
---

Veuillez Notez: que les (ip,Mac adresse,..) des différents Linux bridges sont repris plus bas dans la section [Tableau d'adressage reseaux](#tableau-dadressage-reseaux) pour alléger le schéma (simplifier); Nous n'indiquons pas également les 3 autre hyperviseur de l'ephec (hyp01,hyp03,hyp04) ainsi que les infrastructure externes et l'hyperviseur sur laquelle tourne les 4 hyperviseur de l'ephec (hyp01-hyp04). 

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



  