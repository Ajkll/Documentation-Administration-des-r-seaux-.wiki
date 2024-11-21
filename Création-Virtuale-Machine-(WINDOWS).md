# Table des matières

- [Prérequis](#prérequis)
- [Création de vos VM Windows](#création-de-vos-vm-windows)
- [Validation](#validation)

---

# Prérequis 

Pour cette procédure, il est nécessaire d'avoir mis en place votre cluster et idéalement toute la partie virtualisation visée par les procédures précédentes, ainsi que d'avoir réalisé les étapes de préparation indiquées dans la page de la procédure [Active Directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3)) :

- [Procédure : Clustering et SAN](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))

- [Installation Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox)

---

# Création de vos VM Windows

Nous allons, par cette procédure, vous indiquer comment installer vos VM Windows dans votre cluster :

1. Créez une VM sur un de vos nœuds.
2. Choisissez un nom et un ID VM unique :

   ![image](https://github.com/user-attachments/assets/8fcb8f64-3306-4576-97d2-c21d30dfed61)

3. Sélectionnez l'ISO de la VM (Windows Server .iso précédemment téléchargé). Prenez également les drivers VirtIO (car notre VM n'aura pas internet, donc, par simplicité, nous fournissons les drivers nécessaires pour qu'elle puisse se connecter à internet après installation). Ces drivers permettront à Windows de reconnaître le câble Ethernet attaché.

   ![image](https://github.com/user-attachments/assets/3a399f9a-fcc3-4539-a372-11f852d3a208)

4. Configurez la carte graphique en "Spice" et cochez "Qemu agent". Assurez-vous de sélectionner nos répertoires disposant de suffisamment d'espace pour nos VMs (maximum 50 Go dans notre cas) :

   ![image](https://github.com/user-attachments/assets/40142478-5334-4081-8264-a973a51d4881)

   ![image](https://github.com/user-attachments/assets/f0bb4304-8d73-4268-9eb9-5a53a4491d15)

5. Adoptez les spécifications suivantes ou celles qui vous conviennent le mieux :

   ![image](https://github.com/user-attachments/assets/72bfe3d0-85d0-4b56-bd68-9dc4a64eae66)

   ![image](https://github.com/user-attachments/assets/b1c7a32c-b862-4ee4-bbc1-e1a31bde7b9d)

6. Enfin, sélectionnez le LAN comme bridge (il fera office de câble Ethernet et, grâce aux drivers VirtIO, Windows le reconnaîtra). Cela permettra de connecter la VM à notre infrastructure. Assurez-vous également de choisir l'adaptateur VLAN correspondant à votre groupe :

   ![image](https://github.com/user-attachments/assets/9ef11bbe-2b08-44c0-a83d-d08565e90b0c)

---

# Validation

Vérifiez que votre VM est configurée comme suit :

![image](https://github.com/user-attachments/assets/33214a5b-449e-4d98-9dcb-0b0ce55c22a5)
