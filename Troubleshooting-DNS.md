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

J'ai ensuite décidé de regarder si le fichier named.conf se trouvais bien au etc/bind/ dans le résolveur (fig 2.2). Suite à ça j'ai regardé le fichier named.conf pour checker si tout était en ordre et j'ai tout de suite remarquer que le subnet /24 n'autorise que les ip sur le serveur 192.168.1.0 alors que nous sommes sur le serveur 192.168.0.0 (fig 2.3).

Puisque le DNS inverse ne fonctionnait pas c'était simplement les 2 forward qui étaient mal configuré (fig 2.4).

 
![sit 1 wireshark](https://github.com/user-attachments/assets/c203896d-6d6e-40eb-8cc4-7005da222af0) fig 2.1

![sit 1 name conf endroit](https://github.com/user-attachments/assets/253cc755-c443-419e-8a4e-5835a005a673) fig 2.2

![sit 1 issue name conf ip](https://github.com/user-attachments/assets/3cb0f854-7e36-418c-83a1-d7ef6a05fea2) fig 2.3

![ssit 1 forward only](https://github.com/user-attachments/assets/12d1e72b-4271-4a65-aeab-d98e18dbf5ee) fig 2.4




## Description du problème : 

Le problème était bien sur le résolveur qui était mal configurer. Le problème de requête refusé sur le dig www.google.com et sur la trace wireshark venait du faite le subnet whitelist était mal configuré car il autorisait les adresses ip sur le réseaux 192.168.0.0 en /24 alors qu'il n'autorisait que le réseaux 192.168.1.0/24. 

Pour le reverse DNS le manque de forward only dans les zones présentes dans le fichier de configuration du resolver empechaient le bon fonctionnement du DNS inverse.


## Proposition de solution : 

En modifiant le subnet whitelist en 192.168.0.0 et en mettant les 2 forwards en forward only dans le fichier named.conf dans le résolveur ça permet de régler le problème. Il ne faut pas oublier de redémarrer le réseaux, le relacer les différents protocoles et de donner une ip au client et le ping vers www.google.com et le dig vers www.woodytoys et le DNS inverse fonctionnent. (voir les 2 images ci dessous)
 
![sit 1 ping qui fonctionne bien](https://github.com/user-attachments/assets/e4c66dc5-441a-4a48-9c87-872ec203f9da)

![sit 1 DNS inverse qui fonctionne](https://github.com/user-attachments/assets/543b5f6d-455c-4c73-93c4-aac3ac433dc4)


# Situation 2 : 

## Identification du problème : 

Après avoir démarrer le réseau, lancer touts les protocoles sur les serveurs et donner une adresse ip au client avec la commande dhclient. Je commence à vérifier le réseau avec un ping vers internet 8.8.8.8 (fig 1.1) et tout se passe bien. Ensuite de décide de faire un dig vers www.google.com (fig 1.2), je reçois une réponse mais avec un certains temps d'attente qui me surprend. Je fais un dig vers www.woodytoys.lab pour vérifier le SOA et là je ne reçois aucune réponse (fig 1.3). Pour finir je décide de vérifier le DNS inverse et là encore une fois je ne reçois aucune réponse (fig 1.4).  

![ping 8 8 8 8](https://github.com/user-attachments/assets/98e26f55-1321-4815-8c13-4ad22f79eaf0) fig 1.1

![dig google com 6 answers](https://github.com/user-attachments/assets/5ceaf576-fedc-42a3-b74f-81db1df05515) fig 1.2

![dig woodytoys issue](https://github.com/user-attachments/assets/4dd9e274-5972-4b5d-9bfe-7f998a811ad5) fig 1.3

![dig inverse qui pose problème](https://github.com/user-attachments/assets/c49e8472-8302-4e70-b941-e468e77e6759) fig 1.4


## Collecte des symptômes : 

Avec identification du problème, je peux déjà savoir que le DHCP n'a aucun problème et qu'il est bien configurer puisque j'arrive à ping vers internet.
Je peux aussi me douter que le DNS à un problème donc soit le résolveur ou le SOA sont mal configuré. Surtout que le dig vers woodytoys renvoie un statut "NXDOMAIN" ce qui veut dire que le domaine n'existe pas et l'ip du SOA n'apparait pas non plus dans le dig. 

Je décide de faire une trace wireshark entre le pc du directeur et le switch lors du ping vers www.woodytoys.lab (fig 2.1)

![trace directeur switch](https://github.com/user-attachments/assets/4dd4d42a-42ef-44d0-b348-9c635ddf59e9) fig 2.1

Nous pouvons affirmer que les requêtes DNS sont correctement dirigées vers 192.168.0.2, mais le serveur SOA ne connait pas le serveur www.woodytoys.lab alors qu'il est sensé faire la connexion entre le résolveur et woodytoys. Je décide donc d'aller voir dans les fichier de configuration DNS dans le SOA.

Le fichier SOA se trouve bien dans le chemin etc/bind/named.conf et il tourne bien sur le SOA (fig 2.2), puis la commande netstat -lnptu pour analyser les ports ouverts (fig 2.3)

![named conf tourne bien](https://github.com/user-attachments/assets/561b0699-af19-40dd-8874-b65c74d17a71) fig 2.2

![par le bon port du SOA](https://github.com/user-attachments/assets/b8dfd1a1-04e8-42f2-bb60-ec235e62e8b7) fig 2.3

ps nous indique que le processus est bien en marche, mais netstat nous procure un résultat anormal. Le serveur écoute en effet sur le port 53, mais uniquement sur 127.0.0.1, qui est l'adresse liée à son interface de loopback.

Je vois clairement un problème sur le processus et je vérifie avec un cat le fichier named.conf.

![cat named conf](https://github.com/user-attachments/assets/d87003e9-dc9b-45d6-a839-bc315267c3f5)

Il y a clairement un problème puisque le SOA n'écoute que sur l'adresse 127.0.0.1


## Description du problème : 

Les différents dig et la trace Wireshark fait précédemment nous permettent de dire que le problème se trouve principalement sur le SOA. 
Lorsque le client souhaite ping vers le serveur www.woodytoys.lab passe d'abord par le résolveur qui lui envoie la requête au serveur SOA mais puisqu'il n'écoute que sur l'adresse 127.0.0.1 il ne connait pas woodytoys alors que c'est normalement son role.
Incapable de répondre à la requête du client, le résolveur se dirige donc vers la zone par défaut (zone racine . , Internet). Puisque le domaine woodytoys.lab n'existe pas sur Internet.   

## Proposition de solution : 

Le problème peut être résolu en configurant bien le fichier named.conf qui se trouve sur le chemin etc/bind/named.conf dans le serveur SOA. Il suffit de modifier l'adresse sur laquelle le SOA écoute par 192.168.0.3 au lieu de 127.0.0.1 dans le bloc listen-on.

Le client est maintenant capable de ping vers le serveur www.woodytoys.lab : 

![tout fonctionne](https://github.com/user-attachments/assets/a2775c5e-b950-4a8d-802c-bc44ff8a326e)


# Situation 3 : 

## Identification du problème : 

Pour trouver ou ce trouve le problème je décide de vérifier le protocole DHCP en faisant un ping vers internet (8.8.8.8). Tout fonctionne bien !

![ping internet fonctionne](https://github.com/user-attachments/assets/037cfb23-a6e4-4ea9-b95b-4df9d37f6306)

Je décide donc de faire un ping vers www.google.com puis un dig vers un serveur interne www.woodytoys.lab. Le ping vers www.google.com me renvoie la réponse attendu mais le dig vers le serveur interne me renvoie un réponse inattendu.

 
![ping google ok](https://github.com/user-attachments/assets/8af97f12-83ef-4dca-81d8-57dc73d55d5b)

![dig woodytoys issue](https://github.com/user-attachments/assets/67126c15-e638-4bef-afff-4662a7321e48)

Je peux donc conclure dans un premier temps que le client direction arrive a joindre des serveurs distants mais pas des serveurs internes.

## Collecte des symptômes : 

Pour trouver plus précisément ou se trouve le problème je décide de faire 2 choses. Le premier est un dig vers www.woodytoys.lab en spécifiant de passer par le résolveur avec son adresse ip (192.168.0.2). Puis une décide de faire la même chose mais cette fois ci en passant directement par le le SOA avec la commande 'dig @192.168.0.3 www.woodytoys.lab'.

![dig sur le résolveur problème](https://github.com/user-attachments/assets/20062d44-d02d-43c3-aca7-48055253a2b3)

![dig sur le SOA et tout est ok](https://github.com/user-attachments/assets/d6047143-afac-440d-af82-5738bfe8b1c9)

Suite à ça je remarque que le SOA me renvoie une bonne réponse contrairement au résolveur. Je décide donc de lancer une trace WireShark du switch vers le résolveur en faisant un ping depuis la direction vers www.woodytoys.lab

![trace wireshark sur le résolveur](https://github.com/user-attachments/assets/47fc0025-b69b-4a66-927f-39a39b3a0f2e)

Les paquets 3 et 4 identifient la demande du client d'obtenir une adresse IPv4 ou IPv6 correspondant à la machine www.woodytoys.lab. La première réaction du résolveur est de s'adresser aux root servers pour obtenir un serveur de noms autoritaire pour la zone lab. . Cette réaction diffère de nos attentes, car le résolveur aurait dû adresser sa première requête à la machine soa en 192.168.0.3.

Je décide donc d'aller voir la config named.conf dans le résolveur,  je constate directement qu'il ne prends pas en charge les zones internes de woodytoys.lab et par la même occasion la zone avec ip inverse pour DNS inverse.

![cat du résolveur](https://github.com/user-attachments/assets/ce85b823-5a62-48db-af82-3c8c3de18908)



## Description du problème : 

Lorsqu'on demande une requête vers le serveur interne woodytoys, le résolveur ne connait aucun serveur avec ce nom et donc ne sait pas qui contacter puisqu'on ne lui a jamais configurer. Il faut donc le rediriger vers le SOA (qui fonctionne bien) lorsqu'on souhaite communiquer avec le serveur www.woodytoys.lab. 

## Proposition de solution : 

Il suffit de rajouter la zone de woodytoys vers le SOA (192.168.0.3) et par la même occasion configurer le DNS inverse dans le fichier named.conf du résolveur. 

![solution au problème](https://github.com/user-attachments/assets/b142944d-f1ae-4583-a20c-5a3ba145869e)

Suite à ça ne pas oublié de relancer le processus named.conf ou de relancer le réseau. 

Lorsqu'on essaye de ping vers www.woodytoys.lab tout fonctionne bien et notre réseau est bien configuré

![Le ping fonctionne](https://github.com/user-attachments/assets/83db4b1e-9751-4014-9da4-a6c861f12213)



