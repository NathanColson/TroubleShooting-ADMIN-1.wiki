# Situation 1 : 

## Identification du problème : 

Pour la situation 1, j'ai commencé par activé le dhcpd sur le serveur dhcp, le DNS sur resolveur et le SOA. J'ai donné une IP au client direction et j'ai ping internet (8.8.8.8) pour vérifier internet et le ping fonctionne (fig 1.1). J'ai ensuite ping www.google.com et www.woodytoys.lab et là il y a un problème de name resolution. J'ai ensuite fait un dig www.google.com pour avoir des informations plus précise (fig 1.2) et un dig avec un DNS inverse pour voir si ça fonctionnait (fig 1.3) et dans les 2 cas je reçois une réponse inattendue.
Pour vérifier le bon fonctionnement du SOA, j'ai fais un dig en passant directement par le SOA vers woodytoys et tout est OK (fig 1.4).

![sit 1 ping probleme](https://github.com/user-attachments/assets/7828bc86-c4be-4043-89ba-6e3b3cfc96b7) fig 1.1
![dig google issue](https://github.com/user-attachments/assets/fde2fa5e-153c-4194-92e2-3b6387fc832f) fig 1.2
![sit 1 dig inverse issue](https://github.com/user-attachments/assets/4482d5d2-c06b-4bb8-8659-5e344e99cfec) fig 1.3
![sit 1 dig inverse issue](https://github.com/user-attachments/assets/69294f7c-6462-43b0-be27-918cc4e8648e) fig 1.4


## Collecte des symptômes : 

- Avec le ping vers internet (fig 1.1), je constate que le ping nous renvoie les bonnes valeurs et que donc le dhcpd est bien configuré.  
- Avec le dig www.google.com (fig 1.3), j'observe qu'il y a un problème de "recursion request" et que le status est "refusé".
- Avec le dig vers woodytoys (fig 1.4), en sachant que tout fonctionne je peux conclure que le SOA est bien configuré et que le problème vient surement du résolveur. 
- Le dig DNS inverse (fig 1.3), ne fonctionne pas non plus car le client ne reçois aucune réponse. Ce qui pourrait faire penser à une mauvaise configuration du résolveur au niveau des requêtes récursives. 

J'ai décidé de faire une trace Wireshark entre le switch et le résolveur (fig 2.1). Je peux constater que le résolveur (son ip 192.168.0.2) et la on peut confirmer que le résolveur refuse que je ping vers www.google.com donc il faut aller vérifier les fichiers dans le résolveur. 

 
![sit 1 wireshark](https://github.com/user-attachments/assets/c203896d-6d6e-40eb-8cc4-7005da222af0) fig 2.1

![sit 1 name conf endroit](https://github.com/user-attachments/assets/253cc755-c443-419e-8a4e-5835a005a673) fig 2.2

![sit 1 issue name conf ip](https://github.com/user-attachments/assets/3cb0f854-7e36-418c-83a1-d7ef6a05fea2) fig 2.3

![ssit 1 forward only](https://github.com/user-attachments/assets/12d1e72b-4271-4a65-aeab-d98e18dbf5ee) fig 2.4




## Description du problème : 

Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution : 

Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu.


# Situation 2 : 

## Identification du problème : 

Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

## Collecte des symptômes : 

Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 
Nommez-le 
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème : 

Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution : 

Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu.



# Situation 3 : 

## Identification du problème : 

Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

## Collecte des symptômes : 

Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 
Nommez-le 
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème : 

Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution : 

Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu.
