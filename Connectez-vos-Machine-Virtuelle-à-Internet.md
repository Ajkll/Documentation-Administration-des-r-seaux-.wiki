# Table des matières

- [Liens utiles](#liens-utiles)
- [Prérequis](#prérequis)
- [Comment acceder a Internet](#comment-acceder-a-internet)
- [Connexion de la VM103 au Linux Bridge Vmbr0](#connexion-de-la-vm103-au-linux-bridge-vmbr0)
- [Connexion des autres VMs a Internet via la VM103](#connexion-des-autres-vms-a-internet-via-la-vm103)
- [Verification](#verification)
- [Liens utiles](#liens-utiles)

---

## Prerequis

vous devriez avoir terminer cette procédure avant d’accéder aux présent document : 

- [Installation-et-connexion-des-machines-(TP1)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1))


## Comment acceder a Internet 

Premièrement il nous faudrait idéalement pour accéder à internet une ip publique , une passerelle par défaut ainsi que un dns , éventuellement de la nat.
Heureusement nous avons accès grâce à notre administrateur réseau en charge des tp à un linux bridge au niveau de nos proxmox ce linux bridge Vmbr0(Mgmt) seras donc essentielle pour que nos proxmox aient accès a internet , tester que vos proxmox arrivent à `ping 8.8.8.8` : 

<details>
  <summary>Ping depuis le shell de votre proxmox 1 et 2</summary>


 
  ![edeeeeeeeeeeeeeeeeeeeeeeee](https://github.com/user-attachments/assets/aa4f1a0a-272b-455c-b85d-07ba85e901e2)



</details>

## Connexion de la VM103 au Linux Bridge Vmbr0

Comme nous avons accès a internet depuis notre vmbr0 nous y connecterons simplement une interface de notre vm103 : 

<details>
  <summary>Ajouter à votre VM103 une interface network connecter à Vmbr0</summary>

  Vous pouvez observer que nous avons bien un network connecter a notre Vmbr0.


  ![fzefefef](https://github.com/user-attachments/assets/7fdb5aa0-721a-4322-8486-c04c9faa48da)


</details>
Note: nous supposons que votre VM103 est la vm fessant office de routeur pour vos autres vm

## Connexion des autres VMs a Internet via la VM103

Vous l'aurez surement remarquer , nous travaillons avec des ip privé (ex: `172.16.0.22` ) défini par la norme RFC 1918 pour les réseaux internes, les tranches `172.16.1.0/24` et `172.16.2.0/24` ne sont donc pas routables (sur internet du moins);

Il nous faut donc mettre en place de la NAT (Network Address Translation);
Ce mécanisme de transformation d'une ip en une autre lors du passage par un routeru (ici se sera VM103) nous permet dans nos réseau locale de cacher nos ip privé derrier une ip publique (celle accessible par vmbr0) et ainsi nous pourrons avoir plusieurs ip priver qui sont routable (en une ip publique) sur internet, plusieurs possibilités s'offrent a nous pour réaliser cela; `iptables -t nat -A POSTROUTING -o ens20 -j MASQUERADE` ; 

Cette configuration active le NAT (via la chaîne POSTROUTING dans la table nat) et effectue un masquage sur l'interface ens20, permettant aux VMs de sortir vers Internet en utilisant l'adresse IP de l'interface de la VM3.


ou alors la modification du fichier nftables , ce qui est plus performant mais plus sujet à erreur;

Nous prendrons donc l'option n°2 évidement : 

<details>
  <summary>Configuration de nftables</summary>

    Explication des taches a accomplire: 

    - Création de la table NAT : Gère la translation d'adresses réseau (NAT) pour masquer les IP privées.
    - Chaîne `POSTROUTING` : S'exécute après le routage des paquets, lorsqu'ils quittent la machine.
    - `type nat hook postrouting priority 100; policy accept;` : Définit cette chaîne pour les opérations NAT en sortie, avec une priorité de 100.
    - `oifname "ens20" masquerade` : Applique un masquage sur l'interface `ens20`, permettant aux VMs d'accéder à Internet en utilisant l'IP de `ens20` de la VM103.


    - Création de la table `filter` : Définit les règles de filtrage pour les paquets IPv4 transitant par la VM.

    - Chaîne `forward` : Gère les paquets transférés entre interfaces.
    - `type filter hook forward priority 0; policy accept;` : Configure la chaîne `forward` pour accepter les paquets avec priorité 0.
    - `iif "ens18" oif "ens19" accept` : Autorise les paquets de `ens18` vers `ens19`.
    - `iif "ens19" oif "ens18" accept` : Autorise les paquets de `ens19` vers `ens18`.
  
  En utilisant la commande `nano /etc/nftables.conf`

  ajouter donc ceci en plus du contenue déjà existant du fichier: 
  ```plaintext
  # Table NAT pour masquer l'IP
table ip nat {
    chain POSTROUTING {
        type nat hook postrouting priority 100; policy accept;
        oifname "ens20" masquerade
    }
}

# Filtrage des paquets transférés entre interfaces
table ip filter {
    chain forward {
        type filter hook forward priority 0; policy accept;
        iif "ens18" oif "ens19" accept
        iif "ens19" oif "ens18" accept
    }
}
  ```






</details>

## Verification

Vous devriez maintenant pouvoir Ping Internet depuis n’importe quelle Vm connecter a notre VM103 , n'oublier pas d’applique les modification sauvegarder , avec cette commande: `sudo nft -f /etc/nftables.conf`.

<details>
  <summary>Ping de internet depuis VM101 et VM102</summary>

   
  ![erfrrrrr](https://github.com/user-attachments/assets/074c27ff-8402-4af5-952f-67ae082e559d)



  ![erzereeeeee](https://github.com/user-attachments/assets/e9f4e294-52a7-4e7d-aea6-6f10284d2645)



</details>

## Liens utile 

- [Nat: rfc3022](https://www.rfc-editor.org/rfc/rfc3022)