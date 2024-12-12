## Nathan Colson (HE202388) - 2TL1 - 11/12/2024 et Tiago Carmo Silveirinha (HE202353) - 2TL2 - 11/12/2024

# Situation 1 (Nathan Colson) :

## Identification du problème : 

J'ai commencé par allumer le réseau et à démarré tout les serveurs DHCP, DNS et SOA et avoir donné une ip avec mon client avec la commande dhclient.
Je décide de vérifier la connexion entre le client et les serveurs web blog.wootytoys.lab et www.woodytoys.lab avec les 2 commandes links http://blog.woodytoys.lab et links http://www.woodytoys.lab et je me rend compte que les 2 serveurs ramènent à  la même page. Ce qui n'est pas normal.

![issue links blog](https://github.com/user-attachments/assets/ee98d796-0ed2-4ffc-ae8a-4fb08bc8310a)

![issue links www](https://github.com/user-attachments/assets/92d06a57-c7ba-4ff2-9fff-c15c9dff968d)

Je décide pour finir avec le client de vérifié si le SOA a bien été configuré pour ramener les connexions de blog.woodytoys.lab vers le serveur woodytoys.lab avec son ip 192.168.0.4. Avec la commande dig blog.woodytoys.lab, je remarque que la connexion nous ramène bien une réponse avec un passage par woodytoys.lab et son ip 192.168.0.4. Le SOA est donc bien configuré.

![dig blog](https://github.com/user-attachments/assets/e1b5b803-92ce-4788-83f1-322ebcc4f610)




## Collecte des symptômes : 

En sachant que mon client a une ip valide et que le dig vers blog.woodytoys.lab m'a ramené une bonne réponse je peux en conclure que le DHCP, DNS et SOA sont bien configuré. Je décide donc de me tourné vers le serveur WWW. 

Je décide d'abord de vérifié si les protocole Apache2 sont bien lancé avec la commande ps -A. Ils sont bien lancé mais leurs nombres me semblent anormales. 

![issue ps -A](https://github.com/user-attachments/assets/1b1b4fd5-7982-43fb-ae7c-25707bae187f)

Pour trouver plus précisément ou se trouve le problème je décide de faire un netstat -lntp. Et je remarque que les serveurs écoutent sur 2 ports. Les serveurs apache2 sont destiné à écouter sur 2 ports mais une mauvaise configuration des écoutes de ports pourrait être le problème.  

![netstat ](https://github.com/user-attachments/assets/ca20a464-9129-4888-872b-7ef9a0c106ef)

Pour en avoir le coeur net je décide de vérifié sur quels ports écoutent les sites web avec la commande apache2ctl -S et je me rends compte que en effet le Virtual host de blog écoute sur le port 8000 alors que je Virtual Host de www.woodytoys.lab écoute sur le port 80. 

![apache2ctl -S](https://github.com/user-attachments/assets/f4a40dbb-965e-4dc3-8ba5-2a6f35eac15e)

Suite à ça je vais vérifié les configurations des Virtuals Host qui se trouve dans le serveur WWW au chemin etc/apache2/site-available/. Un cat sur les fichiers de configuration de blog et de www me confirme que les ports d'écoute des Virtuals Host n'ont pas été configuré. 


![cat woody](https://github.com/user-attachments/assets/81bfa101-017d-40d6-83ef-1bf509cd4e78)

![cat blog](https://github.com/user-attachments/assets/7bad9e9d-1465-4416-95a2-2987c10788af)


## Description du problème : 

Etant donné que apache à correctement configuré, justifé par le netstat, car il écoute sur les ports 80 et 8000. Cependant les VirutalHost de blog et de www n'écoutent chaqu'un que sur 1 port. Le port 8000 pour le blog et le port 80 pour le www. 
Lorsqu'on essaye de contacter le site web http://blog.woodytoys.lab:80 (le port d'écoute de base), il ne reconnait pas de blog sur le port d'écoute 80 et donc il nous renvoie le site web de www.woodytoys.lab. C'est la même chose si on essaye de contacter www.woodytoys.lab en spécifiant le port 8000, il nous renvoie le blog.


## Proposition de solution : 

Pour résoudre le problème, il suffit de modifié le port d'écoute des 2 VirtualsHost, en mettant les mettant commme ça : VirtualHost *:80 *:8000. Comme dit plus tôt les serveurs apache ont été pensé pour écouter sur 2 serveurs ce qui nous permet de ne pas supprimé un port d'écoute et de garder les 2 fonctionnelles. 

![cat verif blog](https://github.com/user-attachments/assets/ff403aeb-9aad-4e98-9e35-883303140c91)

![cat verif www](https://github.com/user-attachments/assets/14646e00-63d5-4c58-bbf8-e79993e7a225)

Après toutes ses modifications lorsque je retourne sur le client directeur et que je décide de vérifier la connexion avec les serveurs web en utilisant la commande links http://blog.woodytoys.lab et links http://www.woodytoys.lab, tout fonctionne parfaitement et j'arrive bien sur le site web blog avec la commande blog et sur le site web avec la commande web. 

![links www](https://github.com/user-attachments/assets/094328fd-d9aa-4585-98e8-43ee9a080b1f)

![links blog](https://github.com/user-attachments/assets/d3d86cf0-3d37-42ab-bcd6-de1263060210)


# Situation 2 (Tiago Carmo Silveirinha) :

## Identification du problème : 

## Collecte des symptomes : 

## Description du problème : 

## Proposition de solution : 