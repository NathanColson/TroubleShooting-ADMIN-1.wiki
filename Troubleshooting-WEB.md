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




## Description du problème : 



## Proposition de solution : 



# Situation 2 (Tiago Carmo Silveirinha) :

## Identification du problème : 

## Collecte des symptomes : 

## Description du problème : 

## Proposition de solution : 