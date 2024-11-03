# Table des matières

- 
- 
- 

---

## Page de documentation connexe


---

# Avant de commencer

Pour cette procédure il est nécessaire d'avoir au moins 2 VM avec Debian installé. Pour le ce fair, suivrez la [procédure d'installation](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proc%C3%A9dure-:-Installation-et-connexion-des-machines-(TP1)#installer-debian).

Il vous faut également une seconde instance de [proxmox](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox), que vous pouvez créer en suivant [ce tutoriel](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Installation-proxmox).

Finalement connectez-vous a votre environnement de travaille en suivant ce [tutorielle](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Proxmox-:-Acc%C3%A8s-au-superviseur)



# Création des Linux Bridge

On va créer six bridges, trois sur chacun des hyperviseurs. Ils se nommerons _san_, _migration_ et _lan_.

Sur le premier hyperviseur(hyp-stu-221), créez le bridge _san_, _migration_ et _lan_ : 


<details>
  <summary>Création des 3 bridges de Hyp-stu-221 </summary>

  Notre configuration est détailler dans notre [infrastructure](https://github.com/Ajkll/Documentation-Administration-des-r-seaux-/wiki/Infrastructure#tableau-d-adressage-reseaux)
  Nos bridges ressemble donc a ceci:

 
  ![effgffffffffffffffffffffffff](https://github.com/user-attachments/assets/1bc192d1-67d4-461f-82b7-6b1cba6ef695)




</details>


Puis répétez ces trois étapes sur l'autre hyperviseur, à la différence qu le bridge _san_ du deuxième hyperviseur doit avoir comme IP 10.250.2.22/24 10.250.2.222/24 :

[image]

# Création du cluster

On va créer le cluster dans l'hyperviseur 1. Allez dans Datacenter > Cluster > Create Cluster et créez-le avec le nom cluster-22 le bridge _migration_

[image]

Allez dans Datacenter > Cluster > Join Information et copiez le lien :

[image]

Dans l'hyperviseur 2, allez dans Datacenter > Cluster > Join Cluster et collez le lien :

[image]

Enfin allez dans Datacenter > Options > Migration Settings et entrez l'IP du bridge _migration_ :

[image]

# Configuration SAN






---
## Liens Utiles

- 