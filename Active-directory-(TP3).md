# Table des matières

---

# Prérequis 

Pour cette procédure il est nécessaire d'avoir mis en place votre cluster et idéalement toutes la partie virtualisation viser par les procédures précédents ;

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


Nous allons simuler le réseaux d'une entreprise ; commençons donc par installez les vms clients , installer ensuite la vm windows server sur votre proxmox [Création de votre contrôleur de domaine et de ces client](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-Virtuale-Machine-(WINDOWS));

Une fois vos Vm créer , nous devons les démarrez, nous commencerons par, configurer notre contrôleur de domaine, nous parlerons des vm client ci-dessous dans ce documents!


# Installation et configuration du contrôleur de domaine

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

![image](https://github.com/user-attachments/assets/ab8d20df-def5-4ae3-949b-1bc4b0ba147d)



</details>

## Configuration de windows server

