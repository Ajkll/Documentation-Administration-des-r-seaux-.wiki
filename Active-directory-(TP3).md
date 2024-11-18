# Table des matières

---

# Prérequis 

Pour cette procédure il est nécessaire d'avoir mis en place votre cluster et idéalement toutes la parties virtualisation visées par les procédures précédentes ;

- [Procédure : Clustering et SAN](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))

- [installation Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox)

---

# Préparation


Vous disposerez donc à ce stade d'un cluster comportant au moins vos deux hyperviseurs ainsi que d'un san accessible via ISCSI et se reposant sur la technologie LVM , vous devriez également disposer d'un disk ZFS qui nous avais jusqu’à lors servie comme moyen de stokage et de récupération sur notre cluster , détruisez donc cette espace de stockage , nous le remplacerons par un active directory (C'est un service de gestion centralisé qui organisera et contrôlera les ressources et les utilisateurs de notre réseau, nous reviendrons sur ces termes);

C'est pour ce fair et à fin de répondre aux exigence de notre réseaux que nous vous conseillons de disposez de votre ZFS, cela libérera de la place de stockage et nous utiliserons l'Active Directory comme le cœur de la gestion de notre réseaux (Windows), plus besoin donc de disk ZFS.

<details>
  <summary> Suppresion du disk ZFS dans Proxmox > Datacenter > Storage </summary>

![image](https://github.com/user-attachments/assets/81bbc8b4-2256-4b48-877a-7e0279f8c2a9)


</details>
note: Faite de même dans vos stockage locale dans la partie disks > ZFS de vos hyperviseurs.

---

# Création d'un stockage de type directory

Nous pouvons maintenant commencer sur de bonne base ; 
Créer un stockage de type director sur votre hyperviseur ou vous installerez la vm windows.

 
<details>
  <summary>Création de notre stockage de type directory Proxmox > Hyperveur > Disk > Directory </summary>

 
![image](https://github.com/user-attachments/assets/7b6fb625-9711-4b3b-a169-05d208f934fa)

note: Prenez ext4 pour une fiabilité et une gestions rapide de grandes quantité de données.

</details>

Cela étant fait et afin que les nœuds de notres cluster puissen tout deux y accéder et stocker leurs images .iso ; il nous faudras également ajouter un directory dans Datacenter > Add > Directory 

<details>
  <summary> Directory dans votre Datacenter </summary>

![image](https://github.com/user-attachments/assets/32b9e4ef-151b-43a5-afb3-5958c8b18515)

note: assurez vous que les nodes en bénéficie en les sélectionnant tous.

</details>

# Téléchargement des iso

Vous disposez donc d'un cluster et de environnement nécessaire pour le stockage d'image (.iso) , il vous faudra donc prendre en compte dés maintenant en compte les contraintes de votre infrastructure ; Nous allons en raison des notre installer en plus de l'image de de notre contrôleur de domaine (windows server), des driver virtio (ceux ci nous permettrons de d'avoir un câble ethernet reconnue par windows (le cable ethernet etant le lan propre a notre infrastructure);

comment donc par la, installer l'image des driver virtio (tous comme sa nous aurons qu'a prendre un de ceux compatibles), ainsi que l'image du windows server :

- machine virtuelle Windows Server 2022 : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US

- driver "virtio" (pour gérer le matérielle réseaux windows) : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso 

<details>
  <summary>Télécharger les iso sur votre directory précédemment créer a cette effet Proxmox > Hyperveur > Directory(le nom que vous lui avez donner) > iso images > download from url </summary>

![image](https://github.com/user-attachments/assets/2dfc5330-88d5-4e98-aa17-66f145cca3d9)

Note: répéter l’opération pour tous les iso nécessaire.

</details>


# création de vos VM Windows


Nous allons simuler le réseaux d'une entreprise ; commençons donc par installez les vms clients , installer ensuite la vm windows server sur votre proxmox [Création de votre contrôleur de domaine et de ces client](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Cr%C3%A9ation-Virtuale-Machine-(WINDOWS));

Une fois vos Vm créer , nous devons les démarrez, nous commencerons par, configurer notre contrôleur de domaine, nous parlerons des vm client ci-dessous dans ce documents!


# Installation et configuration de base du contrôleur de domaine

## installation de windows server

Nous allons donc dans premier temps installer notre os Windows server sur une des VMs configurer dans le point précédent;

<details>
  <summary>Démarrer la vm dans l'onglet console de proxmox ve </summary>

![image](https://github.com/user-attachments/assets/8782d99b-cd1a-4c53-826c-770b626206a3)


note : si la vm refuse de boot correctement revérifier le lien sur la configuration de votre vm , si cela ne solutionne pas le probléme appuyer sur F12 au démarrage et vérifier bien que votre vm boot sur la bonne des deux images . 
L'allumage peut prendre du temps.

</details>

<details>
  <summary>Sélectionner Windows server xxxx Standard Evaluation (desktop experience) </summary>

![image](https://github.com/user-attachments/assets/fac0c8d2-2837-436a-8a65-6da7bbc6f841)

note: Prenez cette operating système pour avoir l'interface graphique !
</details>


<details>
  <summary>Accepter les termes d'utilisation </summary>

![image](https://github.com/user-attachments/assets/98f9ef1d-309b-4359-9f7e-38da36e1ad73)


</details>


<details>
  <summary>Accepter les termes d'utilisation </summary>

![image](https://github.com/user-attachments/assets/98f9ef1d-309b-4359-9f7e-38da36e1ad73)


</details>

<details>
  <summary>Scanner pour laisser windows trouver les drivers compatible ou sélectionner les à la mains(prenez nos drivers virtio sur la bonne architecture)</summary>

![image](https://github.com/user-attachments/assets/7d11ccb3-3bdd-48ce-8096-eb8c3169f377)


</details>

<details>
  <summary> Validé ou partitionner le disk </summary>


![image](https://github.com/user-attachments/assets/527ca94f-002b-4558-aea3-17937b11e56a)


</details>
<details>
  <summary>L'os devrais redémarrer, validé votre mots de passe </summary>

![image](https://github.com/user-attachments/assets/357303d8-4493-4ddd-ba32-caf05c6f2a3a)


![image](https://github.com/user-attachments/assets/4b3c8919-a677-4d3e-aea6-baf0e580234d)


</details>

## Configuration de windows server

Nous voila enfin sur l'interface graphique de notre contrôleur de domaine ;
Afin qu'il remplisse sont rôle nous allons le configurer sur les point suivant:

<details>
  <summary>Ajouter lui un nom et une heurs puis redémarrer</summary>

![image](https://github.com/user-attachments/assets/880d18eb-21d5-43d2-a2d8-ddfad8188cd7)

![image](https://github.com/user-attachments/assets/ea3b8bed-2b58-4a1e-88bc-672139c62ab0)

</details>

A ce stade windows ne détectent pas internet , remédions a cela;

<details>
  <summary>installer les drivers virtio</summary>

![image](https://github.com/user-attachments/assets/14445ee2-8782-43d7-bd2e-8e3b6f4af527)

puis lancer l’exécutable approprier a votre système (virtio-win-gt-x64.exe dans notre cas): 

![image](https://github.com/user-attachments/assets/4b2f0ee1-4bd7-4022-b00b-0740a92151c3)

l’installeur devrait démarrer sinon revérifier les point précédent; 
Accepter les conditions:

![image](https://github.com/user-attachments/assets/695845d4-d344-44be-9976-09ca670d9562)

Valider l'option "balloon" automatique par défaut :

![image](https://github.com/user-attachments/assets/72d0c0be-3692-45d7-9812-51d01d5a97a0)


confirmer et installer : 


![image](https://github.com/user-attachments/assets/46b4355e-c342-4ec3-8a69-f7effa2e0ba6)


</details>


<details>
  <summary>Valider un subnet de votre choix</summary>

sur base de notre tableau d'addressage (groupe 22):

![image](https://github.com/user-attachments/assets/ec58e11b-ea2c-4791-b5a0-bd00c8859e50)

Nous sélectionnons la carte Ethernet (reconnue par windows maintenant quelle a enfin ces drivers), windows offre la possibilité depuis panneaux de configuration > réseau et internet > connexion réseau > ethernet(ou autre) > propriété > Internet protocol version 4 (tcp/ipv4) d'associer une ipv4 a notre carte , ce sera donc l'ip fixe de notre serveur qui sera joignable via le bridge lan en ethernet:

![image](https://github.com/user-attachments/assets/7d2f7e1f-bdb7-4978-bcf6-43a46037d2b9)

vous devriez avoir internet à ce stade:

![image](https://github.com/user-attachments/assets/cd26705c-be09-4c1b-984e-75506050fd36)

</details>

Votre configuration de base est terminer , votre serveur est joignable mais n’exécute aucunement sa fonction de contrôleur de domaine , nous allons y remédier dans les point suivants.


<details>
  <summary>Résultat attendue </summary>

![image](https://github.com/user-attachments/assets/bea2f416-bfb2-47ba-bf9c-67d7bc86a7ef)

![image](https://github.com/user-attachments/assets/bf2c772f-619c-475c-81f5-587b4f85b8a2)


</details>


# Configuration fonctionnel du contrôleur de domaine


<details>
  <summary>Attribution du rôle de contrôleur de domain a notre windows server</summary>

Allez dans add roles and features:

![image](https://github.com/user-attachments/assets/a5d44b77-d2ea-408b-bc21-1f1c40e07582)

Suivez l'installation suivante: 

![image](https://github.com/user-attachments/assets/0901de74-9624-43d3-997e-1188988ff42c)


Nous prendrons l'option la plus simple pour commencer:

![image](https://github.com/user-attachments/assets/c56b6efe-4fb4-4a04-8a5d-2fff33a9e3ee)


![image](https://github.com/user-attachments/assets/71d69083-28af-4bd4-af0f-e0242c8e2686)

valider ceci:

- DNS Server
- File and Storage Services
- Active Directory Domain Services
- DHCP Server

se sont les service primordiale pour l'administration et la mise en place complete de notre petits réseau.

![image](https://github.com/user-attachments/assets/2f239e39-4bee-4f4e-94ab-67c4eadeca92)

note: il vous sera demandez de valider chaque features ajouter , confirmer selon vos besoins.

![image](https://github.com/user-attachments/assets/f5242a54-a92f-4b2e-8481-fdf5a1c36e82)

Ensuite confirmer les paramètres par défaut :

![image](https://github.com/user-attachments/assets/bf2fb133-06b6-49f7-b8d8-ee06f61b95a3)

---

![image](https://github.com/user-attachments/assets/a897bb56-13f3-4c27-bd4f-cfa1c666d652)

---

![image](https://github.com/user-attachments/assets/9426b2f2-26d2-4658-b4e7-eabd97c2cc11)

---

![image](https://github.com/user-attachments/assets/d93c33db-e515-4b31-85c2-d7fe6abfc4ab)

---

Finalement confirmer l'installation:

![image](https://github.com/user-attachments/assets/68004f4f-e727-415f-b98d-819b624c5072)

Confirmez que celle-ci s'installe bien:

![image](https://github.com/user-attachments/assets/e60876cf-b89b-49ae-a162-a069a3625bd1)


</details>

## Configuration des services du domaine contrôleur 

Après installation, nous allons maintenant configurer ces services pour qu'ils corresponde à notre infrastructure: 

<details>
  <summary>Configuration des services</summary>

commencer une nouvelle forest (si cette votre première configuration):

![image](https://github.com/user-attachments/assets/fdea59a8-78ba-437b-bb82-28205ad46b8d)

Prenez un DSRM que vous stockerez physiquement en cas de probléme:

![image](https://github.com/user-attachments/assets/8403e9c6-623e-4611-950a-7c59262d9bdd)

Ignorer le message d’alerte , cela est normale nous n'avons encore rien configurer de ce coter la , passer aux suivant: 

![image](https://github.com/user-attachments/assets/b647ce3d-e6ce-49fc-b79d-d38d038bdb43)

Le nom  et les chemins suggérer peuvent être modifiez si vous le souhaitez , nous validerons ces suggestions automatiques:

![image](https://github.com/user-attachments/assets/c5efcaed-ef66-4a9e-bad4-68ef1b222cf7)

![image](https://github.com/user-attachments/assets/40735084-4590-4c04-ba03-613619bbaf50)

Vérifier que les points de la review sont idoines:

![image](https://github.com/user-attachments/assets/9891aa03-5bed-4da5-8d74-4a1a0ffc3d65)

validés (installer si elle vous conviens) vôtres configuration et redémarrer votre os.

![image](https://github.com/user-attachments/assets/cbdd427f-3653-473b-bd85-b8d6861a39e5)

![image](https://github.com/user-attachments/assets/a520b63e-e985-40bd-a123-a4990fa8afdd)

</details>

### vérification du dns service

<details>
  <summary>Résultat attendue </summary>

![image](https://github.com/user-attachments/assets/b3c6b720-9821-4fd5-a317-7ba689d2ea61)

![image](https://github.com/user-attachments/assets/08c73826-e052-4735-ae5f-0d32eb1d7cdf)


</details>

# Gestion de l’Active directory avec la console Active Directory Users and Computers

<details>
  <summary>ADUC </summary>

Nous lançons donc l'interface graphique lier a ...
 
![image](https://github.com/user-attachments/assets/1b95de69-4332-4ce8-9830-6c2df722139f)

Puis nous ...

![image](https://github.com/user-attachments/assets/2ac42a65-6359-4ba8-9d73-91760bea75fc)


</details>



