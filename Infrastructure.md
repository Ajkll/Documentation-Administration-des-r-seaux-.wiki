#Notre infrastructure réseau
---
## Schéma réseau simplifier 
![Sans titre](https://github.com/user-attachments/assets/a1937447-f684-4dcc-a21a-7933cb7bda06) 
note : schéma non finit
---

De par les spécificités techniques requises pour l'infrastructure de notre réseau et les considérations de sécurité, notre infrastructure se divise en plusieurs hyperviseurs tournant sur un nombre défini de ressources machines (ces hyperviseurs allant de hyp01 à hyp04).

**Ces hyperviseurs** se divisent également en plusieurs groupes. Le schéma ci-dessous donne une vision de ces hyperviseurs avec accès à internet par le serveur jump, propre à notre groupe. Ce serveur nous permet de ne pas passer par les pare-feu mis en place par l'ephec.