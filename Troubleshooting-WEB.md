## Nathan Colson (HE202388) - 2TL1 - 11/12/2024 et Tiago Carmo Silveirinha (HE202353) - 2TL2 - 11/12/2024

# Situation 1 (Nathan Colson) :

## Identification du problème : 

J'ai commencé par allumer le réseau et démarrer tous les serveurs DHCP, DNS et SOA, puis attribuer une adresse IP au client à l'aide de la commande dhclient.

Ensuite, j'ai vérifié la connexion entre le client et les serveurs web blog.woodytoys.lab et www.woodytoys.lab avec les commandes links http://blog.woodytoys.lab et links http://www.woodytoys.lab. Je me suis rendu compte que les deux serveurs redirigeaient vers la même page, ce qui n'est pas normal.

![issue links blog](https://github.com/user-attachments/assets/ee98d796-0ed2-4ffc-ae8a-4fb08bc8310a)

![issue links www](https://github.com/user-attachments/assets/92d06a57-c7ba-4ff2-9fff-c15c9dff968d)

Pour finir, j'ai vérifié si le SOA était bien configuré pour rediriger les connexions de blog.woodytoys.lab vers le serveur woodytoys.lab avec l'adresse IP 192.168.0.4. En utilisant la commande dig blog.woodytoys.lab, j'ai constaté que la connexion répondait correctement avec un passage par woodytoys.lab et son IP 192.168.0.4. Le SOA est donc bien configuré.

![dig blog](https://github.com/user-attachments/assets/e1b5b803-92ce-4788-83f1-322ebcc4f610)


## Collecte des symptômes : 

Étant donné que mon client dispose d'une IP valide et que la commande dig vers blog.woodytoys.lab donne une réponse correcte, je peux en conclure que les serveurs DHCP, DNS et SOA sont bien configurés. Je décide donc d'analyser le serveur [WWW](http://www/).

J'ai d'abord vérifié si les processus Apache2 étaient bien lancés à l'aide de la commande ps -A. Ils le sont, mais leur nombre semble anormal.

![issue ps -A](https://github.com/user-attachments/assets/1b1b4fd5-7982-43fb-ae7c-25707bae187f)

## Analyse avec Wireshark :
J'ai commencé par une trace du client au switch avec un links vers blog.woodytoys.lab et voici ce qu'il en est ressorti : 

### **ARP et ICMPv6 :**

On observe plusieurs requêtes ARP pour résoudre des adresses IP (par exemple, qui est 192.168.0.x) ainsi que des sollicitations ICMPv6. 

Ces messages sont normaux, mais ils indiquent une communication initiale pour établir des connexions.

### **DNS :**

Il y a une résolution DNS pour le domaine blog.woodytoys.lab, qui retourne une adresse IP correctement (CNAME et A records visibles).
Cela signifie que le DNS semble fonctionner normalement.

### **TCP et HTTP :**

Une connexion TCP vers le port 80 est établie avec un handshake complet (SYN, SYN-ACK, ACK).

Une requête HTTP GET / (HTTP 1.1) est envoyée au serveur web, et celui-ci répond avec un code 200 OK. La réponse contient également un contenu (probablement la page demandée). 

Aucun problème ici.

### **Déconnexion :**

Les connexions TCP sont terminées proprement avec des messages FIN-ACK. Cela montre que la session est gérée correctement.

![links blog marche pas](https://github.com/user-attachments/assets/39d7e7d6-6afb-4674-8500-3ef8e2f56b48)

**Ensuite ** j'ai décidé de relancer une trace du serveur web en lançant la commande `links http://www.woodytoys.lab` pour plus d'information 

### **ICMPv6 :**

On observe une requête ICMPv6 pour l'adresse de destination ff02::2. 

Cela correspond à des sollicitations router pour IPv6. Ce n'est pas problématique.

### **TCP et HTTP :**

Une connexion similaire est établie vers le port 80, et le serveur web répond avec un code HTTP 200 OK. Cela indique que le contenu demandé via HTTP est disponible.

Le contenu des messages TCP (séries d'ACK) est transmis correctement.

### **Déconnexion TCP :**

Les connexions TCP sont également fermées proprement.

## Conclusion et diagnostic :

Côté réseau : Les échanges DNS, ARP, et ICMP montrent que la résolution des adresses et la communication de base fonctionnent correctement. Les connexions TCP et les réponses HTTP sont également valides.

Côté serveur web : Les requêtes HTTP GET aboutissent avec un code 200, ce qui indique que le serveur répond bien aux requêtes. Il n'y a pas d'erreur visible au niveau des échanges réseau.
 
![links www](https://github.com/user-attachments/assets/56db2098-71ca-4927-bccd-cc4e389cbde2)


Pour localiser précisément le problème, j'ai utilisé la commande netstat -lntp et remarqué que les serveurs écoutaient sur deux ports. Bien qu'Apache2 soit conçu pour écouter sur deux ports, une mauvaise configuration des ports pourrait être à l'origine du problème.  

![netstat ](https://github.com/user-attachments/assets/ca20a464-9129-4888-872b-7ef9a0c106ef)

Pour en avoir le cœur net, j'ai utilisé la commande apache2ctl -S et découvert que le Virtual Host de blog écoutait sur le port 8000, tandis que celui de www.woodytoys.lab écoutait sur le port 80.

![apache2ctl -S](https://github.com/user-attachments/assets/f4a40dbb-965e-4dc3-8ba5-2a6f35eac15e)

J'ai ensuite vérifié les configurations des Virtual Hosts, situées dans le répertoire /etc/apache2/sites-available/. Un cat des fichiers de configuration de blog et www confirme que les ports d'écoute des Virtual Hosts ne sont pas configurés correctement.


![cat woody](https://github.com/user-attachments/assets/81bfa101-017d-40d6-83ef-1bf509cd4e78)

![cat blog](https://github.com/user-attachments/assets/7bad9e9d-1465-4416-95a2-2987c10788af)


## Description du problème : 

Apache est correctement configuré pour écouter sur les ports 80 et 8000, comme le confirme la commande netstat. Cependant, les Virtual Hosts de blog et de www n'écoutent chacun que sur un seul port : le port 8000 pour le blog et le port 80 pour www.

Ainsi, lorsqu'on essaie d'accéder au site web http://blog.woodytoys.lab (port 80 par défaut), il ne trouve pas de blog sur ce port et renvoie le site web de www.woodytoys.lab. De la même manière, si on accède à www.woodytoys.lab via le port 8000, il renvoie le blog.


## Proposition de solution : 

Pour résoudre le problème, il suffit de modifier les ports d'écoute des deux Virtual Hosts afin qu'ils écoutent sur les ports 80 et 8000. La configuration des Virtual Hosts peut être mise à jour comme suit : <VirtualHost *:80 *:8000>

Cette configuration permet à Apache d'écouter sur deux ports sans en désactiver un, tout en assurant le fonctionnement des deux sites web.

![cat verif blog](https://github.com/user-attachments/assets/ff403aeb-9aad-4e98-9e35-883303140c91)

![cat verif www](https://github.com/user-attachments/assets/14646e00-63d5-4c58-bbf8-e79993e7a225)

Après ces modifications, j'ai vérifié la connexion avec les serveurs web depuis le client à l'aide des commandes links http://blog.woodytoys.lab et links http://www.woodytoys.lab. Tout fonctionne parfaitement : la commande links http://blog.woodytoys.lab redirige vers le site blog, et links http://www.woodytoys.lab redirige vers le site www.

![links www](https://github.com/user-attachments/assets/094328fd-d9aa-4585-98e8-43ee9a080b1f)

![links blog](https://github.com/user-attachments/assets/d3d86cf0-3d37-42ab-bcd6-de1263060210)


# Situation 2 (Tiago Carmo Silveirinha) :

## Identification du problème : 

J'ai commencé par allumer le réseau et démarrer tous les serveurs DHCP, DNS et SOA, puis attribuer une adresse IP au client à l'aide de la commande dhclient.

Ensuite, j'ai vérifié la connexion entre le client et les serveurs web blog.woodytoys.lab et [www.woodytoys.lab](http://www.woodytoys.lab/) avec les commandes links http://blog.woodytoys.lab/ et links http://www.woodytoys.lab/. Je me suis rendu compte que j'avais une erreur 404 pour la page du www (indique que la ressource n'a pas été trouvé) et pour la page du blog tout fonctionne bien.

![screen-1](https://github.com/user-attachments/assets/e31a359d-27ae-4c8b-9675-3e0b3d9fbc0d)

![screen-2](https://github.com/user-attachments/assets/600dc9dc-e8b0-4c85-9e8f-503316021eec)

Par contre j'arrive à accéder à la page du www quand je fais un links http://blog.woodytoys.lab/index.html

![screen-3](https://github.com/user-attachments/assets/2aa435ea-950d-4f3d-95cc-fc66c6338bc6)


## Collecte des symptômes :
 
Je commence par faire une analyse wireshark afin de voir si le problème vient bien du coté serveur (confirmation de l'erreur 404 du links).
Je lance wireshark et je fais un links http://woodytoys.lab. Je remarque que la connexion tcp est valide (SYN, SYN-ACK, ACK).
Il y a bien l'envoie de la requête GET afin d'obtenir la page racine du serveur. Mais il n'arrive pas à trouver la ressource (erreur 404).
Ducoup le problème vient surement soit d'une mauvaise configuration de l'apache, d'un chemin invalide ou encore du fichier de la page racine manquante.

![Capture d’écran 2024-12-16 022627](https://github.com/user-attachments/assets/7bc8bde6-487f-4cf9-927f-17f668dd561c)

![wireshark ](https://github.com/user-attachments/assets/8c3c474e-f588-4172-bca7-2e11204f6158)

Etant donné que le problème vient du résultat renvoyé par le server, je vais analyser le comportement du serveur www.
Je fais un netstat -ptln et ps -A afin d'observer si on écoute bien sur le port 80 et que le processus apache est bien lancé.

![netstat](https://github.com/user-attachments/assets/3d85d4f2-51ff-416c-8270-0e8b64db0527)

![ps_A](https://github.com/user-attachments/assets/d6d354e4-2542-4392-834f-bee23bb5a773)

Le processus apache est bien lancé et on voit aussi qu'on écoute bien sur le port 80.
Vu que le problème vient uniquement de www.woodytoys.lab, je vais aller voir si mes fichiers conf existe et je vais aussi aller voir si le fichier conf du www est bien configuré.

![cat_www_woodytoys_conf](https://github.com/user-attachments/assets/b5dc6615-aed1-4b1b-b120-1ed58d588e6d)

J'analyse le fichier conf et je note que le VirtualHost écoute bien sur le port 80, le ServeurName est bon.
Je remarque que dans ma DocumentRoot on pointe home.html.
Ducoup je vais vérifier si ma DocumentRoot /var/www/html/www/home.html est bonne.

![ls_index](https://github.com/user-attachments/assets/36b748f7-c76c-4ece-8031-dedd9dac0959)

Je remarque que le seul fichier html disponible ne s'appelle pas home.html mais index.html .

## Description du problème : 

l'erreur 404 se trouve dans la configuration de l'hôte virtuel www.woodytoys.lab . Dans ce fichier conf on pointe un fichier html qui n'existe pas.
En effet on peut observer dans le dernier screen que le seul fichier html s'apelle index.html et non home.html . C'est donc pour ça que le serveur ne peut pas accéder à la ressource. 

## Proposition de solution : 

Afin de resoudre le problème, on doit juste changer le home.html dans le fichier conf par index.html. Après avoir fait cette correction et après avoir relancer le processus apache (apache2ctl restart), on peut observer en faisant links http://www.woodytoys.lab que tout fonctionne bien.

![screen-final](https://github.com/user-attachments/assets/3328aa15-e389-4929-a71a-bfc0bd10016e)
