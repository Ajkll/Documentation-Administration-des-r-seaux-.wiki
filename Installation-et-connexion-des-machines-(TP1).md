#Table des matiere 

---
##Page de documentation connexe 

[Notre Infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure)

[Prise en Main de proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox)

---

#Proxmox : Accès au superviseur 

Pour acceder a votre espace de travail proxmox ; 
Connectez vous avec un outils permettant les communication (Remote Desktop Protocol),
Comme son nom l'indique rdp permettra par le biai d'un canale tcp/ip sur un port reseau dedier et chiffre (le port 3389) de vous connecter a distance sur un ordinateur et de controller aisie avec un leger delai son clavier et sa souris a distance.

[Notre infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure) ne permetra seulement une t'elle operation que depuis le lan de l'ephec relative au pc cibler , une fois la connexion etablie ouvrer l'interface grphique de proxmox sur votre navigateur.


<details>
  <summary>Outils windows pour RDP</summary>

  ![outils windows](https://github.com/user-attachments/assets/b7ebda7d-68c7-4daa-a8ff-c61c1813a30f)


</details>



---

## Créer deux Linux Bridge et une VM

La prochaine etape pour realiser [l'infrastructure viser](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure) consiste a configurer votre hyperviseur proxmox afin de gerer selon les besoins de votre hyperviseur tout les element necesair a son bon fonctionnemnt vise a vis de l'hote sur lequelle l'hyperviseur proxmox possede un acces.
Vous pouvez pour cela configurer les partie relative a la section hardware de votre hyperviseur , nous configureront les point suivants :

Deux linux brige permettron de completer notre infrastructure et de connecter entre eux nos 3 machine virtuelle creant aisie un reseau dans notre hyperviseur


<details>
  <summary>Créer deux Linux bridge </summary>

  ![45](https://github.com/user-attachments/assets/0c38f915-4373-4dc3-ab4e-b20860f10115)
  
  ![46](https://github.com/user-attachments/assets/fb6c2912-39b5-48c1-8206-6d44b292a4a5)
</details>

<details>
  <summary>Zfs</summary>
  
  ![zfss](https://github.com/user-attachments/assets/ec15a54b-d495-45cb-86ce-6de46422a5ff)

</details>
note: pour la securiter de vos disk virtuelle nous mettrons en place une solution de raid 1 .[doc](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Guide-RAID), n'oubliez pas de sauvegarder vos changement !

## Installer Debian

Proxmox vous permet d'installer l'os de votre choix ; pour ce faire nous nous proccureront une image iso : dans notre cas debian 12 (surtout pour proxmox) sera parfaitement adapter ("https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso") 

la configurations des vm et de leurs os est simple et lineaire , faite cependant attention a installer correctement vos preference et les information reseau relative a notre infrastrucure , installer notament correctement grubs sans quoi votre vm ne parviendra pas a boot debian 

<details>
  <summary>Hardware virtuel de la VM 1 :</summary>

  ![31](https://github.com/user-attachments/assets/1e3c9fd2-3bdc-4cc2-b3d0-49afaaf44f9f)
</details>

<details>
  <summary>Hardware virtuel de la VM 2 :</summary>

  ![32](https://github.com/user-attachments/assets/550c041f-6cc6-49f4-b215-55e47d5eb27f)
</details>

<details>
  <summary>Hardware virtuel de la VM 3 :</summary>

  ![33](https://github.com/user-attachments/assets/142cbb36-a765-45fa-bd17-7561f4a677eb)
</details>

<details>
  <summary>Pour la configuration réseau :</summary>

  ![3](https://github.com/user-attachments/assets/707f94d9-df6a-44e4-9763-edfa55ed04c3)

  On sélectionne l'option manuelle :

  ![4](https://github.com/user-attachments/assets/72a08d6d-02f0-4955-985a-7874c2b0f575)

  On met directement la bonne IP :

  ![5](https://github.com/user-attachments/assets/140467d1-9bbb-4845-9f58-cb855f7d15c1)

  Et la default gateway qui sera l'IP de la troisième machine sur ce sous-réseau :

  ![22](https://github.com/user-attachments/assets/de5fe79d-97c2-4819-ab84-b8c7b6a1a2b5)
</details>

<details>
  <summary>Si vous ne parvener pas a editer vos fichiez Configurer SPICE pour les VMs :</summary>

  Pour chaque VM, on va dans hardware > display, et on sélectionne SPICE. Il faut utiliser le terminal SPICE pour que le clavier fonctionne bien avec les VMs voir Rdp et ces specifisiter ainsi que notre infrastructure qui explique les difficultés pour le controlle de notre clavier entre plusieur couche de vm.

  ![24](https://github.com/user-attachments/assets/c6a8374b-d7b6-4ce4-aaa1-3f81b0496776)
</details>


## Configurer les IPs et Default Gateway

<details>
  <summary>Configuration réseau de la VM 1 :</summary>

  Il n'y a rien à changer dans la première VM puisque la configuration a été faite lors de l'installation :

  ![53](https://github.com/user-attachments/assets/a46d68ac-db98-447e-8a7d-bbc35c0ed97f)
</details>

<details>
  <summary>Configuration réseau de la VM 2 :</summary>

  Dans la VM 2, il faut mettre une IP différente, dans un sous-réseau différent (en /24). La default gateway est toujours l'IP de la VM 3 dans ce sous-réseau :

  ![52](https://github.com/user-attachments/assets/062913b8-4e81-437d-8663-f836ff5c7674)
</details>

<details>
  <summary>Configuration réseau de la VM 3 :</summary>

  La VM 3 doit avoir une IP pour chaque interface :

  ![61](https://github.com/user-attachments/assets/a3f62d71-0165-4f40-a19b-07822bb0d66d)
</details>

## Activer le routage

<details>
  <summary>Configurer le routage sur la VM 3 :</summary>

  Pour activer le routage sur la VM 3, il suffit de dé-commenter cette ligne dans le fichier `/etc/sysctl.d/99-sysctl.conf` :

  ![62](https://github.com/user-attachments/assets/675c7735-8392-46f6-9049-8d35d6040d84)
</details>

## Vérification de la connectivité

Une simple verification de la connectiviter de bout en bout cia des ping entre tout les intervenant du reseau devras vous comfirmer la bonne mise en place de cette procedure en cas d'errreur veullier vour referer a la documentation officielle de proxmox ou relire les points precedents

<details>
  <summary>Vérifier le ping de la VM 1 vers la VM 3 :</summary>

  ![41](https://github.com/user-attachments/assets/bb64041a-aae8-4137-9cef-f90573a0404c)
</details>

<details>
  <summary>Vérifier le ping de la VM 3 vers la VM 1 :</summary>

  ![43](https://github.com/user-attachments/assets/7e27d59d-58e9-4820-b6dd-51e7b0187947)
</details>
