Rédigé par Jacobs Alexis et Louis Abraham
---
# Table des matières

- [Prérequis](#prérequis)
- [Préparation](#préparation)
- [Création d'un stockage de type Directory](#création-dun-stockage-de-type-directory)
- [Téléchargement des ISO](#téléchargement-des-iso)
- [Création de vos VM Windows](#création-de-vos-vm-windows)
- [Installation et configuration de base du contrôleur de domaine](#installation-et-configuration-de-base-du-contrôleur-de-domaine)
  - [Installation de Windows Server](#installation-de-windows-server)
  - [Configuration de Windows Server](#configuration-de-windows-server)
- [Configuration fonctionnelle du contrôleur de domaine](#configuration-fonctionnelle-du-contrôleur-de-domaine)
  - [Attribution du rôle de contrôleur de domaine](#attribution-du-rôle-de-contrôleur-de-domaine)
  - [Configuration des services du contrôleur de domaine](#configuration-des-services-du-contrôleur-de-domaine)
    - [Configuration du service DHCP](#configuration-du-service-dhcp)
    - [Configuration du service DNS](#configuration-du-service-dns)
    - [Configuration NTP](#Configuration-NTP)
- [Questions](#Questions-du-cours)
- [connectivité](#connectivité)
- [Conclusion](#conclusion)
- [lien utiles](#Liens-Utiles)
---

# Prérequis 

Pour cette procédure il est nécessaire d'avoir mis en place votre cluster et idéalement toutes la parties virtualisation visées par les procédures précédentes ;

- [Procédure : Clustering et SAN](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))

- [installation de Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox)

---

# Préparation


Vous disposez donc à ce stade d'un cluster comportant au moins vos deux hyperviseurs ainsi que d'un SAN accessible via ISCSI et se reposant sur la technologie LVM, vous devriez également disposer d'un disque ZFS qui nous avais jusqu’à lors servi comme moyen de stokage et de récupération sur notre cluster. Détruisez donc cet espace de stockage, nous le remplacerons par un Active Directory (c'est un service de gestion centralisé qui organisera et contrôlera les ressources et les utilisateurs de notre réseau, nous reviendrons sur ces termes).

Afin de répondre aux exigences de notre réseaux que nous vous conseillons de disposez de votre ZFS, cela libérera de la place de stockage et nous utiliserons l'Active Directory comme le cœur de la gestion de notre réseaux (Windows), plus besoin donc de disque ZFS.

<details>
  <summary> Suppression du disque ZFS dans Proxmox > Datacenter > Storage </summary>

![image](https://github.com/user-attachments/assets/81bbc8b4-2256-4b48-877a-7e0279f8c2a9)


</details>
Note : Faites de même dans vos stockages locaux dans la partie disks > ZFS de vos hyperviseurs.

---

# Création d'un stockage de type Directory

Nous pouvons maintenant commencer sur de bonne base.
Créer un stockage de type Directory sur l'hyperviseur ou vous installerez la vm windows.

 
<details>
  <summary>Création de notre stockage de type Directory Proxmox > Hyperveur > Disk > Directory </summary>

 
![image](https://github.com/user-attachments/assets/7b6fb625-9711-4b3b-a169-05d208f934fa)

Note : Choisissez ext4 pour une fiabilité et une gestions rapide de grandes quantité de données.

</details>

Cela étant fait et afin que les nœuds de notres cluster puissent tout deux y accéder et stocker leurs images .iso, il nous faudra également ajouter un directory dans Datacenter > Add > Directory 

<details>
  <summary> Directory dans votre Datacenter </summary>

![image](https://github.com/user-attachments/assets/32b9e4ef-151b-43a5-afb3-5958c8b18515)

Note : assurez-vous que les nodes en bénéficient en les sélectionnant tous.

</details>

# Téléchargement des iso

Vous disposez donc d'un cluster et de environnement nécessaire pour le stockage d'image (.iso), il vous faudra donc prendre en compte dés maintenant les contraintes de votre infrastructure. Nous allons pour cette raison installer en plus de l'image de notre contrôleur de domaine (windows Server) des drivers virtio (ceux ci nous permettrons d'avoir un câble ethernet reconnu par windows (le cable ethernet étant le LAN propre a notre infrastructure)).

Commençons donc par là, installez l'image des drivers virtio (comme ça nous n'aurons qu'à prendre un de ceux compatibles), ainsi que l'image du Windows Server :

- machine virtuelle Windows Server 2022 : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US

- driver "virtio" (pour gérer le matériel réseaux windows) : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso 

<details>
  <summary>Téléchargez les iso sur votre Directory précédemment créé à cette effet Proxmox > Hyperveur > Directory (le nom que vous lui avez donné) > iso images > download from url </summary>

![image](https://github.com/user-attachments/assets/2dfc5330-88d5-4e98-aa17-66f145cca3d9)

Note : répétez l’opération pour toutes les iso nécessaires.

</details>


# Création de vos VM Windows


Nous allons simuler le réseaux d'une entreprise. Commençons donc par installer les VMs client. Installez ensuite la VM Windows Server sur votre proxmox [Création de votre contrôleur de domaine et de ces clients](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Cr%C3%A9ation-Virtuale-Machine-(WINDOWS));

Une fois vos VMs créées, nous devons les démarrer. Nous commencerons par configurer notre contrôleur de domaine, et nous parlerons des VMs client ci-dessous dans ce document.


# Installation et configuration de base du contrôleur de domaine

## installation de Windows Server

Nous allons donc dans un premier temps installer notre os Windows Server sur une des VMs configurée dans le point précédent.

<details>
  <summary>Démarrer la VM dans l'onglet console de proxmox ve </summary>

![image](https://github.com/user-attachments/assets/8782d99b-cd1a-4c53-826c-770b626206a3)


Note : si la VM refuse de boot correctement revérifiez le lien sur la configuration de votre VM ; si cela ne résout pas le problème appuyez sur F12 au démarrage et vérifiez bien que votre VM boot sur la bonne des deux images. 
L'allumage peut prendre du temps.

</details>

<details>
  <summary>Sélectionnez Windows Server xxxx Standard Evaluation (desktop experience) </summary>

![image](https://github.com/user-attachments/assets/fac0c8d2-2837-436a-8a65-6da7bbc6f841)

Note : Prenez ce système d'exploitation pour avoir l'interface graphique !
</details>


<details>
  <summary>Acceptez les termes d'utilisation </summary>

![image](https://github.com/user-attachments/assets/98f9ef1d-309b-4359-9f7e-38da36e1ad73)


</details>


<details>
  <summary>Scannez pour laisser Wwindows trouver les drivers compatibles ou sélectionnez-les à la main (prenez nos drivers virtio sur la bonne architecture)</summary>

![image](https://github.com/user-attachments/assets/7d11ccb3-3bdd-48ce-8096-eb8c3169f377)


</details>

<details>
  <summary>Valider ou partitionner le disk </summary>


![image](https://github.com/user-attachments/assets/527ca94f-002b-4558-aea3-17937b11e56a)


</details>
<details>
  <summary>L'OS devrait redémarrer, validez votre mot de passe </summary>

![image](https://github.com/user-attachments/assets/357303d8-4493-4ddd-ba32-caf05c6f2a3a)


![image](https://github.com/user-attachments/assets/4b3c8919-a677-4d3e-aea6-baf0e580234d)


</details>

## Configuration de Windows Server

Nous voilà enfin sur l'interface graphique de notre contrôleur de domaine.
Afin qu'il remplisse sont rôle nous allons le configurer sur les point suivants :

<details>
  <summary>Ajouter lui un nom et une heure puis redémarrez-le</summary>

![image](https://github.com/user-attachments/assets/880d18eb-21d5-43d2-a2d8-ddfad8188cd7)

![image](https://github.com/user-attachments/assets/ea3b8bed-2b58-4a1e-88bc-672139c62ab0)

</details>

A ce stade Windows ne détecte pas le réseau, remédions à cela;

<details>
  <summary>Installez les drivers virtio</summary>

![image](https://github.com/user-attachments/assets/14445ee2-8782-43d7-bd2e-8e3b6f4af527)

puis lancez l’exécutable approprié à votre système (virtio-win-gt-x64.exe dans notre cas) : 

![image](https://github.com/user-attachments/assets/4b2f0ee1-4bd7-4022-b00b-0740a92151c3)

L’installeur devrait démarrer, sinon revérifiez les point précédent. 
Acceptez les conditions :

![image](https://github.com/user-attachments/assets/695845d4-d344-44be-9976-09ca670d9562)

Validez l'option "balloon" automatique par défaut :

![image](https://github.com/user-attachments/assets/72d0c0be-3692-45d7-9812-51d01d5a97a0)


confirmez et installez : 


![image](https://github.com/user-attachments/assets/46b4355e-c342-4ec3-8a69-f7effa2e0ba6)


</details>


<details>
  <summary>Validez un subnet de votre choix</summary>

Sur base de notre tableau d’adressage (groupe 22) :

![image](https://github.com/user-attachments/assets/ec58e11b-ea2c-4791-b5a0-bd00c8859e50)

et après avoir suivit les points détaillez ici : [connectivité](#connectivité).

Nous sélectionnons la carte Ethernet (reconnue par Windows maintenant qu'elle a enfin ces drivers). Windows offre la possibilité depuis panneaux de configuration > réseau et internet > connexion réseau > ethernet (ou autre) > propriété > Internet protocol version 4 (tcp/ipv4) d'associer une ipv4 a notre carte, ce sera donc l'ip fixe de notre serveur qui sera joignable via le bridge LAN en ethernet :

![image](https://github.com/user-attachments/assets/7d2f7e1f-bdb7-4978-bcf6-43a46037d2b9)

Vous devriez avoir une connexion internet à ce stade :

![image](https://github.com/user-attachments/assets/cd26705c-be09-4c1b-984e-75506050fd36)

</details>

Votre configuration de base est terminée, votre serveur est joignable mais n’exécute aucunement sa fonction de contrôleur de domaine, nous allons y remédier dans les points suivants.


<details>
  <summary>Résultat attendu </summary>

![image](https://github.com/user-attachments/assets/bea2f416-bfb2-47ba-bf9c-67d7bc86a7ef)

![image](https://github.com/user-attachments/assets/bf2c772f-619c-475c-81f5-587b4f85b8a2)


</details>


# Configuration fonctionnelle du contrôleur de domaine


<details>
  <summary>Attribution du rôle de contrôleur de domaine à notre Windows Server</summary>

Allez dans add roles and features :

![image](https://github.com/user-attachments/assets/a5d44b77-d2ea-408b-bc21-1f1c40e07582)

Suivez l'installation suivante : 

![image](https://github.com/user-attachments/assets/0901de74-9624-43d3-997e-1188988ff42c)


Nous prendrons l'option la plus simple pour commencer :

![image](https://github.com/user-attachments/assets/c56b6efe-4fb4-4a04-8a5d-2fff33a9e3ee)


![image](https://github.com/user-attachments/assets/71d69083-28af-4bd4-af0f-e0242c8e2686)

validez ceci :

- DNS Server
- File and Storage Services
- Active Directory Domain Services
- DHCP Server

Ce sont des service primordiaux pour l'administration et la mise en place complète de notre petit réseau.

![image](https://github.com/user-attachments/assets/2f239e39-4bee-4f4e-94ab-67c4eadeca92)

Note : il vous sera demandé de valider chaque feature ajoutée, confirmez selon vos besoins.

![image](https://github.com/user-attachments/assets/f5242a54-a92f-4b2e-8481-fdf5a1c36e82)

Ensuite, confirmez les paramètres par défaut :

![image](https://github.com/user-attachments/assets/bf2fb133-06b6-49f7-b8d8-ee06f61b95a3)

---

![image](https://github.com/user-attachments/assets/a897bb56-13f3-4c27-bd4f-cfa1c666d652)

---

![image](https://github.com/user-attachments/assets/9426b2f2-26d2-4658-b4e7-eabd97c2cc11)

---

![image](https://github.com/user-attachments/assets/d93c33db-e515-4b31-85c2-d7fe6abfc4ab)

---

Finalement, confirmez l'installation :

![image](https://github.com/user-attachments/assets/68004f4f-e727-415f-b98d-819b624c5072)

Confirmez que celle-ci s'installe bien :

![image](https://github.com/user-attachments/assets/e60876cf-b89b-49ae-a162-a069a3625bd1)


</details>

## Configuration des services du domaine contrôleur 

Après installation, nous allons maintenant configurer ces services pour qu'ils correspondent à notre infrastructure : 

<details>
  <summary>Configuration des services</summary>

commencer une nouvelle forest (si cette votre première configuration):

![image](https://github.com/user-attachments/assets/fdea59a8-78ba-437b-bb82-28205ad46b8d)

Prenez un DSRM que vous stockerez physiquement en cas de problème :

![image](https://github.com/user-attachments/assets/8403e9c6-623e-4611-950a-7c59262d9bdd)

Ignorez le message d’alerte, c'est normal car nous n'avons encore rien configuré de ce côté là, passez au suivant : 

![image](https://github.com/user-attachments/assets/b647ce3d-e6ce-49fc-b79d-d38d038bdb43)

Le nom  et les chemins suggérés peuvent être modifiez si vous le souhaitez, nous validerons ces suggestions automatiques :

![image](https://github.com/user-attachments/assets/c5efcaed-ef66-4a9e-bad4-68ef1b222cf7)

![image](https://github.com/user-attachments/assets/40735084-4590-4c04-ba03-613619bbaf50)

Vérifiez que les points de la review sont corrects:

![image](https://github.com/user-attachments/assets/9891aa03-5bed-4da5-8d74-4a1a0ffc3d65)

Validez (installez si elle vous convient) vôtre configuration et redémarrer votre os.

![image](https://github.com/user-attachments/assets/cbdd427f-3653-473b-bd85-b8d6861a39e5)

![image](https://github.com/user-attachments/assets/a520b63e-e985-40bd-a123-a4990fa8afdd)

</details>

Configurez maintenant votre service dhcp;

<details>
  <summary>Configuration du service dhcp de votre domaine contrôleur</summary>

Sélectionner DHCP dans l'onglet tools : 

![image](https://github.com/user-attachments/assets/0c6d30f0-504c-4a88-af25-57152eff2788)

Dépliez l'onglet IPV4 et définisse une range dhcp relative a votre réseaux :

 
![image](https://github.com/user-attachments/assets/6466ee63-a332-4a65-b85d-9297a9083872)

Donnée un nom à votre pool dhcp : 

![image](https://github.com/user-attachments/assets/042da358-ce77-4b1e-a7f4-396596309d49)

Dans notre cas nous configurerons les range pour correspondre à notre vlan 1 définit pour le premier nœud de notre cluster proxmox:


![image](https://github.com/user-attachments/assets/58634a27-0b81-468e-837c-e5aa8035db9f)


Dans notre cas nous n'excluons pas d'ip de notre pool pour le moment: 

![image](https://github.com/user-attachments/assets/dec3e4fd-94b0-4b24-b2c2-aa4c9c2f0bea)

Les ip fournit pas ce service dhcp seront valide pour une durée de 16 heurs par exemple.

![image](https://github.com/user-attachments/assets/3aacb1c2-629d-453b-94ce-cd1fca0cb099)

Validées:

![image](https://github.com/user-attachments/assets/41723148-80e2-419a-b340-513f2e7369e9)

fournisse votre default gateway pour ce vlan : 

![image](https://github.com/user-attachments/assets/0adf4dce-f7cc-4b8c-8350-0c94c0fada1d)

validées le serveur dns que recevrons les hôtes : 

![image](https://github.com/user-attachments/assets/ae7de9ba-b6b7-4ff1-b2ff-c2ede0e3c058)
Note : si la vérification échoue revérifier l’étape précédente concernant la default gateway que vous venez de fournire.

Validée votre scope:

![image](https://github.com/user-attachments/assets/16f42354-5a57-4318-a201-ad9be1f6b87f)


recommencer pour chaque vlan / réseau couvert par votre service dhcp.
Note : fournisse les ip idoine c'est a dire le range dois correspondre a votre vlan , l'ip de la gatway dns doivent être cohérente également (Dans notre cas le service DNS est héberger sur notre domaine contrôleur !)  

Nos Range (qui couvre les vlan respective de chaque nœud de notre cluster proxmox): 
- Range VLAN 222 : Plage d’adresses de 10.11.1.30 à 10.11.1.120.
- Range VLAN 223 : Plage d’adresses de 10.11.2.30 à 10.11.2.120.

</details>

configurons maintenant le service DNS ;

<details>
  <summary>Configuration du service DNS de notre domaine contrôleur</summary>

Ajouter une nouvelle zone a votre Reverse look up zone : 

![image](https://github.com/user-attachments/assets/9e0d4de8-45bb-47c5-a1a9-ad6515d746f7)

Note: Ajouter une nouvelle zone de recherche inversée (Reverse Lookup Zone) dans un contrôleur de domaine permet de résoudre des adresses IP en noms de domaine. Cela facilite la gestion réseau, le diagnostic (troubleshooting) et la compatibilité avec certains services comme la gestion DNS ou Active Directory.

Procéder à l'installation : 

![image](https://github.com/user-attachments/assets/5fcb26ba-a45b-4980-b5e8-7a8b6519a9c3)

![image](https://github.com/user-attachments/assets/bf0e9567-f751-4f09-bd6a-98c3d7960eec)

répliquer la zone sur l'ensemble des serveurs DNS du domaine (que vous aviez créer) :
 
![image](https://github.com/user-attachments/assets/0f2345c3-e605-4a3b-892d-6104e828e875)

Prenez IPV4:

![image](https://github.com/user-attachments/assets/5c9b3d4b-518e-4d68-8f8a-6e222fa9170f)


l'ID réseau correspondant à votre VLAN et permettra de définir la plage d'adresses IP pour laquelle cette zone de recherche inversée sera utilisée. Cela permet au DNS de résoudre les adresses IP du VLAN en noms de domaine, dans ce sous-réseau.


![image](https://github.com/user-attachments/assets/8a1aa8e0-9fad-4e3e-b355-10509e31eb9d)

Laisser l'option proposer pour un active directory (ce que nous fessons justement) : 

![image](https://github.com/user-attachments/assets/c7412fa2-1916-4c17-bdd4-aaf09485b9f5)

Validé la création: 

![image](https://github.com/user-attachments/assets/638d515c-b3de-4361-b392-333716082f20)

Configurons maintenant notre zone en lui ajoutant un record PTR pour permettre la résolution inverse (reverse DNS lookup): 

![image](https://github.com/user-attachments/assets/2d62e88b-4d11-40fd-a7c1-5e8addaf2875)

![image](https://github.com/user-attachments/assets/6fe1ed73-05f4-4cae-9d21-bed0ab5b7afa)

Recommencer pour chaque record PTR dont vous auriez besoin.
</details> 

### vérification du service DNS et dhcp

<details>
  <summary>Résultat attendu </summary>

Pour votre DNS : 

![image](https://github.com/user-attachments/assets/b3c6b720-9821-4fd5-a317-7ba689d2ea61)

![image](https://github.com/user-attachments/assets/08c73826-e052-4735-ae5f-0d32eb1d7cdf)

![image](https://github.com/user-attachments/assets/d5c26978-1120-42fc-b2e2-8a7312275f06)

lancer `nslookup` dans l'invite de commande pour vérifier que votre service dns retourne bien les hôte spécifier (reverse DNS lookup) dans la zone de recherche inversée.

Pour votre dhcp :

![image](https://github.com/user-attachments/assets/82563a7f-70bc-4d42-8d8f-62399b21aeec)


</details>


# Gestion de l’Active Directory avec la console Active Directory Users and Computers

<details>
  <summary>ADUC </summary>

Nous lançons donc notre ADUC dans l'interface graphique : 

Dans cette section, nous allons procéder à la configuration de base de l'Active Directory, en organisant les objets du domaine à l'aide d'Organizational Units (OU), de groupes et d'utilisateurs.

Objectif :
Cette configuration permettra de structurer efficacement le domaine, de simplifier la gestion des permissions et des ressources, et d'assurer une administration centralisée des utilisateurs, groupes et ordinateurs dans notre environnement Windows Server.
 
![image](https://github.com/user-attachments/assets/1b95de69-4332-4ce8-9830-6c2df722139f)


![image](https://github.com/user-attachments/assets/80909e9f-3194-48bd-89c9-fd7a171d111d)


![image](https://github.com/user-attachments/assets/37072bca-5101-4a5b-b691-2648012f21a1)


![image](https://github.com/user-attachments/assets/eddd6897-8b19-48a7-b03f-219c5db42aa5)


![image](https://github.com/user-attachments/assets/1425dea2-798f-4997-9e17-1e4cf7f471a0)


![image](https://github.com/user-attachments/assets/4e487bae-7cf1-4de8-b203-6655975fd2da)


![image](https://github.com/user-attachments/assets/54c52474-1e0f-46e7-9efb-36cc31b33b5d)

![image](https://github.com/user-attachments/assets/673c721d-9abe-4751-bc2b-aba2aebf963c)

![image](https://github.com/user-attachments/assets/4b4bf1e6-7f8e-4d74-9940-90cfd07b1d1a)

![image](https://github.com/user-attachments/assets/a19a2495-f8ff-4222-ab83-6183c8d2252b)

</details>

## Configuration NTP

<details>
<summary><strong>Configurer NTP sur Windows Server</strong></summary>
configurons maintenant ntp pour permettre de synchroniser les ordinateurs sur notre réseau; cela est essentielle pour les logs , la securiter (certificats dater donc ect), et les applications qui requirent une synchronisation temporelle.

**Configurer NTP en ligne de commandes** :
   Ouvrez une invite de commande en administrateur et exécutez :
`w32tm /config /manualpeerlist:"0.europe.pool.ntp.org 1.europe.pool.ntp.org europe.pool.ntp.org 3.europe.pool.ntp.org" /syncfromflags:manual /reliable:YES /update`
Vous pouvez redémarrer le service Windows Time  avec :

`net stop w32time`
puis redémarrez celui-ci: 
`net start w32time`

Vous pouvez également changer la fréquence de synchronisation : Pour modifier l’intervalle (en secondes) :

`reg add HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpClient /v SpecialPollInterval /t REG_DWORD /d 3600 /f`

pour forcer la synchronisation :
- `w32tm /resync`

</details>

---

# Questions du cours

1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez
brièvement le concept associé.
2. Qu’est-ce qu’une GPO? A quoi ça sert?
3. Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope?


FSMO (Flexible Single Master Operations)
Dans le cadre de ce cours, FSMO désigne des rôles spécifiques dans un Active Directory qui doivent être détenus par des contrôleurs de domaine pour assurer certaines fonctions critiques. Par exemple, il y a cinq rôles comme le PDC Emulator, qui gère les changements de mots de passe et la synchronisation temporelle.

les 5 roles FSMO sont donc les suivants:

- Schema Master : Gère les modifications au schéma Active Directory au niveau de la forêt.
- Domain Naming Master : Contrôle l’ajout ou la suppression de domaines dans la forêt.
- RID Master : Attribue des pools d’identificateurs uniques (RID) pour créer des objets dans un domaine.
- PDC Emulator : Fournit la synchronisation horaire et émule un contrôleur principal pour la compatibilité.
- Infrastructure Master : Maintient la mise à jour des références entre objets dans des domaines différents.

GPO (Group Policy Object)
Une GPO est une configuration qu’on applique sur des utilisateurs ou ordinateurs dans un domaine Active Directory. Ça sert à automatiser des règles ou paramètres, comme la restriction d’accès à certains logiciels ou le changement automatique du fond d’écran.

Différence entre Security Group et Distribution Group
Un Security Group est utilisé pour donner des permissions d’accès à des ressources, comme des fichiers ou des imprimantes, alors qu’un Distribution Group est uniquement utilisé pour des emails, par exemple avec Exchange.

Les scopes possibles pour un Security Group sont :

- Global : Accessible pour les utilisateurs du domaine où le groupe est défini.
- Domain Local : Peut inclure des membres de plusieurs domaines, mais pour des ressources locales seulement.
- Universal : Peut être utilisé dans tout le forest pour partager des ressources entre domaines.

## connectivité
<details>
  <summary>connectivité configurations </summary>
Nous avions 2 possibilité lors de Travaux pratique , nous pouvions utiliser simplement la machine détaillé dans le [tp 1](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1)) dont la connectivité a internet et le routage pour les hôte est explicités dans le documents cité , et ensuite assurer la nat et donc la connectivité de ces hôte avec les étapes détaille ici [Connectez vos Machines Virtuelles à Internet](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Connectez-vos-Machines-Virtuelles-%C3%A0-Internet);

Ou alors nous pouvions configurer notre vm a notre machine pfsens mises en place par notre professeur sur l'hyperviseur de notre professeur dont celui-ci nous a également fournit le schémas suivant : 
(lien vers l'hyp professorale : https://hyp-01.lssystem.be/#v1:0:=qemu%2F4223:4:::::8::)
 
![diagram-l2_l3-full](https://github.com/user-attachments/assets/4d1b7533-1dcf-4036-aa48-98fcd6af0eb2)


ainsi l'option numéros 1 étant déjà a votre portés grâce a nos procédure cité plus haut, nous vous partageons ici l'option numéros 2 avec pfsens :

configurer l’installation de pfsens comme cela:

note: penser a valider cette option pour acceder a l'interface graphique de pfsens depuis votre le réseau de votre hyperviseur en utilisant l'address suivant dans votre navigateur https://172.16.0.122 : 

![image](https://github.com/user-attachments/assets/b0b7f6d9-872e-4f89-85e6-fa69ef868e58)



laisser passer dans les rules de votre firewall les élément suivants : 
cmd pour laisser les rules firewall: `easy rule pass ...` 
interface graphique : firewal > rules > interface > add

![image](https://github.com/user-attachments/assets/7a42c464-74df-4bc5-b6c7-4adaf6565baf)

![image](https://github.com/user-attachments/assets/34254b61-30a6-43db-94ea-23ba857a171a)

activer l'option 14 si vous voulez vous connecter en ssh a l'interface graphique de pfsens!

![image](https://github.com/user-attachments/assets/4aab7cef-f316-4830-b1e3-cfda498b32a9)

</details>

# conclusion

Nous avons vue les bases pour mettre en place un controleur de domaine, sur Windows Server; en passant par la configuration des services ; comprenant le service DNS , c'est à dire la configuration serveur DNS pour qu’il gère bien les noms de domaines. Pareil pour le DHCP, pour que chaque machines de notre réseau puisse récupère dynamiquement une ip ainsi que les information dhcp adéquate(dns server ip , domain-name,ect).

Nous avons ensuite mis en place les base de la gestion des client de notre active directory de manière unifier , avec des GPO , les paramètre NTP et une politique de mots de passe basique. 

Notre Windows server étant donc maintenant le serveur centrale du bon fonctionnement de notre réseau nous pouvons nous concentrer sur la configuration et la gestion de celui ci principalement , cela simplifie la gestion de notre réseau.



## Liens Utiles

- [Configurer un serveur DHCP sur Windows Server](https://www.it-connect.fr/)

- [Guide complet sur la configuration d'un contrôleur de domaine sous Windows Server](https://www.infomaestro.net/)




