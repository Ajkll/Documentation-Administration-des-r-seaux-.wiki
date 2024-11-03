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

De par les spécificités techniques requises pour l'infrastructure de notre réseau et les considérations de sécurité, notre infrastructure se divise en plusieurs hyperviseurs tournant sur un nombre défini de ressources machines (ces hyperviseurs allant de hyp01 à hyp04).

**Ces hyperviseurs** se divisent également en plusieurs groupes. Le schéma ci-dessous donne une vision de ces hyperviseurs avec accès à internet par le serveur jump, propre à notre groupe. Ce serveur nous permet de ne pas passer par les pare-feu mis en place par l'ephec.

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



  