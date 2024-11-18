# Table des matières

- [Prérequis](#prérequis)
- [Création de vos Vm Windows](#création-de-vos-vm-windows)
- [Validation](#validation)
---

# Prérequis 

Pour cette procédure il est nécessaire d'avoir mis en place votre cluster et idéalement toutes la partie virtualisation viser par les procédures précédents ainsi que d'avoir réaliser les étapes de péparation indiquer dans la page de la procédure [Active directory (TP3)](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Active-directory-(TP3)) ;

- [Procédure : Clustering et SAN](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Clustering-et-SAN-(TP2))

- [installation Proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox)

---

# Création de vos Vm Windows

Nous allons par cette procédure vous indiquer comment installer vos vm Windows dans votre cluster:

Create vm sur un de vos nœud;
Prenez un nom et un VM id unique:

![image](https://github.com/user-attachments/assets/8fcb8f64-3306-4576-97d2-c21d30dfed61)

Sélectionner l'iso de la vm (Windows server .iso précédemment télécharger) : 
Prenez également les driver virtio (car notre vm n'auras pas internet donc par simplicité nous lui donnons les driver qui lui donnerons internet en installant les drivers windows reconnaitra les le câble ethernet qui lui est attacher)

![image](https://github.com/user-attachments/assets/3a399f9a-fcc3-4539-a372-11f852d3a208)

Indiquer spice comme graphique card et cocher Quemu agent, prenez bien nos directory (qui on l'espace suffisant pour nos vm de maximums 50 go dans notre cas):

![image](https://github.com/user-attachments/assets/40142478-5334-4081-8264-a973a51d4881)

![image](https://github.com/user-attachments/assets/f0bb4304-8d73-4268-9eb9-5a53a4491d15)

Prenez les spécification suivantes ou celle qui vous conviennes le mieux: 

![image](https://github.com/user-attachments/assets/72bfe3d0-85d0-4b56-bd68-9dc4a64eae66)

![image](https://github.com/user-attachments/assets/b1c7a32c-b862-4ee4-bbc1-e1a31bde7b9d)

---

Finalement prenez le lan comme bridge (il sera notre câble ethernet donc (c'est pour lui les driver virtio , pour que windows le reconnais) il nous connecteras a notre infrastructure, prenez également le vlan adapter (nous prenons celui de notre groupes):

![image](https://github.com/user-attachments/assets/9ef11bbe-2b08-44c0-a83d-d08565e90b0c)


# Validation

Vérifier que votre vm est bien configurer comme cela : 


![image](https://github.com/user-attachments/assets/33214a5b-449e-4d98-9dcb-0b0ce55c22a5)
