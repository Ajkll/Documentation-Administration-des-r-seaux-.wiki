Créer deux Linux bridge
Créer une VM
![45](https://github.com/user-attachments/assets/0c38f915-4373-4dc3-ab4e-b20860f10115)
![46](https://github.com/user-attachments/assets/fb6c2912-39b5-48c1-8206-6d44b292a4a5)
installer Debian
pour la config réseau :
![3](https://github.com/user-attachments/assets/707f94d9-df6a-44e4-9763-edfa55ed04c3)
On sélectionne l'option manuelle :
![4](https://github.com/user-attachments/assets/72a08d6d-02f0-4955-985a-7874c2b0f575)
On met directement la bonne IP :
![5](https://github.com/user-attachments/assets/140467d1-9bbb-4845-9f58-cb855f7d15c1)
Et la default gateway qui sera l'IP de la troisième machine sur ce sous-réseau
![22](https://github.com/user-attachments/assets/de5fe79d-97c2-4819-ab84-b8c7b6a1a2b5)

Pour chaque VM, on va dans hardware > display, et on sélectionne SPICE. Il faut utiliser le terminal SPICE pour que le clavier fonctionne bien avec les VMs.
![24](https://github.com/user-attachments/assets/c6a8374b-d7b6-4ce4-aaa1-3f81b0496776)

Voici à quoi ressemble le hardware virtuel à cet étape :
De la VM 1 :
![31](https://github.com/user-attachments/assets/1e3c9fd2-3bdc-4cc2-b3d0-49afaaf44f9f)
De la VM 2 :
![32](https://github.com/user-attachments/assets/550c041f-6cc6-49f4-b215-55e47d5eb27f)
De la VM 3 :
![33](https://github.com/user-attachments/assets/142cbb36-a765-45fa-bd17-7561f4a677eb)

Il faut maintenant configurer les IPs et default gateway de chaque VM, par le fichier /etc/network/interfaces
Il n'y a rien à changer dans la première VM puisqu'on avais déjà mis la bonne ocnfiguration lors de l'installation :
![53](https://github.com/user-attachments/assets/a46d68ac-db98-447e-8a7d-bbc35c0ed97f)
Dans la VM 2, il faut mettre une IP différente, dans un sous-réseau différent (ici on fait des /24). La default gateway est toujours l'IP de la VM 3 dans ces sous-réseau.
![52](https://github.com/user-attachments/assets/062913b8-4e81-437d-8663-f836ff5c7674)
La VM 3 doit avoir une IP pour chaque interface :
![61](https://github.com/user-attachments/assets/a3f62d71-0165-4f40-a19b-07822bb0d66d)

Pour activer le routing par la troisième VM, il suffit de dé-commenter cette ligne dans le fichier /etc/sysctl.d/99-sysctl.conf :
![62](https://github.com/user-attachments/assets/675c7735-8392-46f6-9049-8d35d6040d84)

La dernière étape est de redémarrer chaque machine.

Une fois redémarrées, la connectivité devrait être fonctionnelle.

On vérifie que le ping passe de la première VM à la troisième :
![41](https://github.com/user-attachments/assets/bb64041a-aae8-4137-9cef-f90573a0404c)
Ainsi que de la troisième à la première :
![43](https://github.com/user-attachments/assets/7e27d59d-58e9-4820-b6dd-51e7b0187947)


