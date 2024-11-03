# Table des matières

- [Page de documentation connexe](#page-de-documentation-connexe)
- [Prerequis](#prerequis)
- [Création des Linux Bridge](#création-des-linux-bridge)
- [Création du cluster](#création-du-cluster)
  - [Définir notre premier Nœud](#définir-notre-premier-nœud)
  - [Joindre notre second Nœud aux cluster](#joindre-notre-second-nœud-aux-cluster)
  - [Vérification](#vérification)
- [Configuration SAN](#configuration-san)
- [Validation](#validation)
- [Conclusion](#conclusion)
- [Liens Utiles](#liens-utiles)

---

## Pages de documentation connexe

Consultation conseillée:

- [Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

- [Notre Infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)

- [Connectez vos Machines Virtuelles à Internet](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Connectez-vos-Machine-Virtuelle-%C3%A0-Internet)

---

# Prerequis 

Pour cette procédure il est nécessaire d'avoir au moins 2 VMs avec Debian installé. Pour ce faire, suivez la [procédure d'installation](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1)#installer-debian).

Il vous faudra également une seconde instance de [proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox), que vous pouvez créer en suivant [ce tutoriel](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox).

Finalement connectez-vous a votre environnement de travail en suivant ce [tutoriel](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox-:-Acc%C3%A8s-au-superviseur)



# Création des Linux Bridge

On va créer six bridges, trois sur chacun des hyperviseurs. Ils se nommerons _san_, _migration_ et _lan_.

Sur le premier hyperviseur(hyp-stu-221), créez le bridge _san_, _migration_ et _lan_ : 


<details>
  <summary>Création des 3 bridges de Hyp-stu-221 </summary>

  Notre configuration est détaillée dans notre [infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure#tableau-d-adressage-reseaux)
  Nos bridges ressemblerons donc à ceci pour l'hyperviseur hyp-stu-221 (prenez soin de prendre les ip Idoine):
  Et rendez-vous sur https://hyp-02.lssystem.be/#v1:0:=qemu%2F4221:4:::::8:: pour pouvoir observer quelle interface correspond aux bridges que vous configurez, par exemple l'interface enp6s20 correspond au _san_ dans notre infrastructure. Pour vérifier aller en cli de vos proxmox et tappez la commande:
 ` nano /etc/network/interfaces `.

 
  ![Network](https://github.com/user-attachments/assets/1bc192d1-67d4-461f-82b7-6b1cba6ef695)




</details>

Note: Faites attention au MTU qui dois être a 9000 pour notre configuration sur l'interface enp6s20 également ! Cela permettra de réduire les fragments de paquets et d’améliorer les performances lors des transferts de données, il n'est donc pas logique et de ce fait pas possible de configurer votre san sur un MTU supérieur à ce que l'interface enp6s20 support (réglez donc l'interface physique PCI slote 20 (enp6s20) sur un MTU de 9000).

Répétez les trois étapes sur l'autre superviseur (hyp-stu-222) en gardant en tète qu'il sera un nœud de notre future cluster avec (hyp-stu-221). Il vous faudra donc adapter les IPs de manière adéquate (cf: [avec les IPs que vous avez sélectionner lors des procédures précedentes et en corrélation avec notre [infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure#tableau-d-adressage-reseaux)

<details>
  <summary>Résultat : création des bridge de hyp-stu-222 </summary>

 
  ![bridges](https://github.com/user-attachments/assets/c563683e-f948-4a0b-ba53-b04504713b39)

</details>

# Création du cluster

## Définir notre premier Nœud
 
Nous pouvons maintenant créer le cluster dans l'hyperviseur hyp-stu-221; ce cluster sera composé de nos deux proxmox;
Affin de créer le cluster rendez-vous dans Datacenter > Cluster > Create Cluster et créez-le avec le nom cluster-22 (ou celui de votre choix); Prenez le bridge _migration_ comme interface physique pour votre cluster network. Ainsi l'IP associée est 0.250.22.22 et ce sera donc l'IP par laquelle (via le bridge migration) l'autre/les autres nœud contacterons votre Vm.
  
## Joindre notre second Nœud aux cluster

Vous avez donc un cluster avec une seule machine proxmox (1 nœud).
La procedure pour joindre un autres nœud aux cluster sur proxmox VE : 

Allez dans Datacenter > Cluster > Join Information et copiez le lien (JSON Web Token). Celui-ci permettra si tout est valide d'ajouter votre second hyperviseur (hyp-stu-222) aux cluster :

<details>
  <summary> copiez le lien (JSON Web Token) </summary>

  ![Token](https://github.com/user-attachments/assets/eccbfcc9-3501-4f67-804f-897047cd8640)


</details>

Dans l'hyperviseur 2, allez dans Datacenter > Cluster > Join Cluster et collez le lien :
completez les information demandées , ajouter bien votre bridge migration aux cluster network !

<details>
  <summary> collez le lien (JSON Web Token) </summary>
  
  ![Collez le token](https://github.com/user-attachments/assets/51023f8d-2c65-4f53-bd82-867082041d27)



</details>

Enfin allez dans Datacenter > Options > Migration Settings et entrez l'IP du bridge _migration_ (il sera donc utilisé a cet effet):

<details>
  <summary> Datacenter > Options > Migration Settings </summary>
  
  ![Migration Settings](https://github.com/user-attachments/assets/a8baf351-d76c-4fd2-9489-b410dbbf967b)


</details>
Note: Il est important que vos proxmox n'entrent pas en conflit pour pouvoir rejoindre le même datacenter (cluster). Par exemple si vos proxmox ont le même nom, pensez a changer le nom du proxmox voulant rejoindre le cluster en modifiant ces fichiers : 

` nano /etc/hostname ` et ` nano /etc/hosts `



## Vérification

Félicitation, votre cluster est maintenant composé de 2 nœuds pouvant communiquer entre eux , ce n'est cependant pas terminé, nous allons configurer notre san !
Mais avant cela veuillez redémarrer vos proxmox et vérifier :

<details>
  <summary>Que vos cluster sont correctement mits à jour dans proxmox VE</summary>


  On voit bien nos 2 nœuds (ouf):


  
  ![Nœuds](https://github.com/user-attachments/assets/bd1c2d48-3fc2-4b04-9acb-713512216abc)



</details>

<details>
  <summary>Que vos Nœuds savent ce ping (communiquer) </summary>



 
  ![ping](https://github.com/user-attachments/assets/8eb8007c-edb7-4fc9-bd62-61cdb565759d)




</details>

  
 

# Configuration SAN

Nous allons maintenant configurer le "san" de notre réseau (équivalent du lan pour les fichiers) dédié au partage et au stockage de données. 

Nous voudrions donc que ce réseau soit accessible par nos deux hyperviseur; nous ajoutons donc un espace de stockage accessible avec le protocole ISCSI : 

**iSCSI** (Internet Small Computer Systems Interface) est un protocole qui permet de transférer des données entre nos dispositifs de stockage via un réseau IP. Il encapsule les commandes SCSI dans des paquets TCP/IP. Il nous permet d'accéder à des disques distants comme s'ils étaient locaux, ce qui est particulièrement utile dans notre environnement de virtualisation proxmox VE en combinaison avec lvm pour la flexibilité des disques logiques (cf plus d'explication [ici](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure#tableau-d-adressage-reseaux)).

<details>
  <summary>Datacenter > Storage > Add > iSCSI</summary>



  ![202020](https://github.com/user-attachments/assets/2f62311a-211e-45de-aac3-8781da9bf175)




</details>

<details>
  <summary>Datacenter > Storage > Add > LVM</summary>
  
  ![30303](https://github.com/user-attachments/assets/32477af3-2705-4f3b-83f9-a4288234b361)




</details>
Note: Veuillez bien compléter votre LVM et ISCSI avec les données propre a votre infrastructure.

# Validation

Maintenant nous possédons un cluster complètement configuré et nos vm101, vm102 et VM103 marchent correctement (VM103 est le routeur des deux autres).

Nous voudrions tirer parti de notre cluster, migrons donc via le bridge migration qui lie les 2 nœuds de notre cluster la VM101 (ou la VM102) dans l'autre hyperviseur pour répartir les charges et tester simplement que sa marche, pour ce faire : 

<details>
  <summary>click droit migrer</summary>
  
  ![101010](https://github.com/user-attachments/assets/0fa7b54e-cbcb-42a8-ba44-5d0ddf785759)


  ![131313](https://github.com/user-attachments/assets/cbfe2d24-ac46-478b-9e2b-fe46954db9c2)



</details>

Note: pour migrer vous devrez supprimer les connexion physiques avec votre Vmbr1 (Vmbr2 si vous migrer la VM102), et il ne sera plus possible pour proxmox de faire le lien vers cette interface depuis l'autre nœud. Supprimez-les du hardware de votre VM cible car cela empêche la migration. Si l'image ISO est montée dans le lecteur CD/DVD virtuel de votre VM et que cette image est stockée localement sur le nœud source (hyp-stu-221) alors il en vas de même : cette image dois être accessible depuis l'autre proxmox. Vous pouvez la désactiver le temps du transfert ou mieux : Créer un stockage de type NFS (il vous faudra un serveur (VM pour héberger vos fichier). Notre solution ISCSI + LVM marche mais n'est pas la mieux adaptée pour stocker des fichiers tel qu'une image iso malheureusement.

<details>
  <summary>Vérifiez que votre VM a bien migré</summary>
  
  ![1](https://github.com/user-attachments/assets/a4379608-86bc-439f-aa11-9d09ea33f64b)

</details>
 
Quand la migration de votre VM est réussie elle ne pourra plus immédiatement communiquer avec nos 2 autres VMs et internet (si ce n'est pas encore fait nous avons fait ce [tutoriel](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Connectez-vos-Machines-Virtuelles-%C3%A0-Internet) pour vous permettre de donner l’accès a internet a vos 3 VMs !) Testez tout de même de ping, les infrastructures de votre réseau et internet.

Maintenant réparons cela : rendez-vous dans la section hardware de votre vm3, supprimez le bridge vmbr1 (si c'est la vm101 que vous avez migré), et ensuite ajoutez une interface pour le bridge lan à vm103 et à VM101:

<details>
  <summary>Hardware VM103</summary>
  
  
  ![6](https://github.com/user-attachments/assets/168acf59-7abc-43c8-8dc2-376a73045670)



</details>
<details>
  <summary>Hardware VM101</summary>
  
  
  ![7](https://github.com/user-attachments/assets/7f4eb84e-9b85-4949-87e5-44dfac2d6abb)


</details>
 
Vos 2 VMs pourrons communiquer comme avant maintenant grâce à notre réseau lan (qui relie nos 2 nœuds).

## Vérification

<details>
  <summary>Test de connectivités de VM101</summary>
  
 
  ![OUI](https://github.com/user-attachments/assets/d267961a-254b-4388-8eb0-266509d37e66)



</details>
<details>
  <summary>Test de connectivités de VM102</summary>
  
 
  ![NON](https://github.com/user-attachments/assets/e937ebc2-89be-4b5e-81e2-82a84f1dc62d)



</details>
Note: vérifiez la communication de bout en bout par vous même!

# Conclusion

Notre Procédure touche à sa fin, vous possédez maintenant un cluster complet et fonctionnel. Nous ne nous sommes pas plus attardé que ça sur les raisons pour lesquelles nous réalisons un cluster dans cette procédure ni sur notre infrastructure.

Pour obtenir ces informations veuillez consulter respectivement ces 2 liens vers nos page dédies :

- [Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

- [Notre Infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)


---
## Liens Utiles

- [Documentation officielle Proxmox](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/documentation)

- [Forum officiel Proxmox](https://forum.proxmox.com/)