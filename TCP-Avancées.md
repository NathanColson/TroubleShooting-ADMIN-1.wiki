## Synthèse : Les Mécanismes TCP Avancés

### Introduction
Le protocole TCP (Transmission Control Protocol) est un protocole de transport essentiel pour les communications réseau fiables. Défini dans le RFC 793, il garantit une transmission précise des données en mettant en œuvre des mécanismes avancés de contrôle et de gestion. Contrairement à UDP, TCP est orienté connexion et propose une approche en mode flux d’octets, assurant une transmission fiable et ordonnée. Ces fonctionnalités en font un pilier des protocoles réseau modernes. Cette synthèse approfondit deux thèmes clés : les mécanismes de fiabilité (TRANSP-1) et de contrôle de congestion (TRANSP-2).

---

### TRANSP-1 : Les Mécanismes de Fiabilité

#### 1. Numérotation des séquences et accusés de réception
TCP numérote chaque octet transmis pour garantir un suivi précis des données. Ce système de numérotation :
- Permet la reconstitution du flux de données, même si les segments arrivent hors ordre.
- Aide à détecter les segments manquants, qui peuvent ensuite être retransmis.

Le destinataire envoie un accusé de réception (ACK) pour indiquer que les données ont été correctement reçues. L’ACK contient le numéro du prochain octet attendu, permettant à l’émetteur de vérifier l’intégrité des transmissions.

![Capture d’écran 2024-12-29 131652](https://github.com/user-attachments/assets/a6e50743-72b3-4700-84e0-b2bb46514b41)


- **SYN** : Initiation de la connexion avec un premier numéro de séquence.
- **ACK** : Confirmation de réception et synchronisation des numéros de séquence.
- **Payload** : Transmission des données avec incrémentation des numéros de séquence en fonction de la taille des données.
- **FIN** : Signal de fin de transmission.

Ces différents flags sont visibles dans Wireshark et permettent de suivre le flux d'une session TCP, avec des numéros de séquence adaptés au fur et à mesure des échanges.

#### 2. Gestion des pertes de segments
Lorsque des segments se perdent dans le réseau, TCP intervient avec des algorithmes adaptés :
- **Algorithme Go-Back-N** : L’émetteur retransmet tous les segments non acquittés après une perte, garantissant ainsi la réception d’un ensemble complet de données.

![Capture d’écran 2024-12-29 131935](https://github.com/user-attachments/assets/9cf63bf3-df5e-46a6-af20-7d454cd79e7c)


- **Algorithme Selective Repeat** : Le destinataire stocke les segments reçus hors séquence dans un tampon, permettant de ne retransmettre que les segments perdus grâce aux accusés sélectifs (SACK).


![Capture d’écran 2024-12-29 132002](https://github.com/user-attachments/assets/f3f25af5-1710-4752-afa8-577139b02313)


#### 3. Optimisation de la retransmission
TCP intègre des optimisations telles que le "Fast Retransmit", qui déclenche une retransmission rapide lorsqu’au moins trois accusés de réception dupliqués sont reçus. Cela évite d’attendre l’expiration du timer pour retransmettre un segment manquant.


![Capture d’écran 2024-12-29 132222](https://github.com/user-attachments/assets/76a9a0c6-7594-4156-8a0a-019d329e1cae)


---

### TRANSP-2 : Les Mécanismes de Contrôle de Congestion

#### 1. Fenêtre glissante (Sliding Window)
La fenêtre glissante est un mécanisme clé permettant de contrôler le flux de données transmises. Le champ "Window" dans l’en-tête TCP spécifie la quantité maximale d’octets que le destinataire peut traiter sans risquer un débordement. Cette fenêtre est ajustée dynamiquement pour refléter les ressources disponibles et les conditions réseau, optimisant ainsi l’équilibre entre débit et fiabilité.

#### 2. Contrôle de la congestion
TCP dispose de plusieurs algorithmes pour prévenir et résoudre les problèmes de congestion :
- **Slow Start** : Lors de l’initialisation, la taille de la fenêtre de congestion augmente de manière exponentielle pour évaluer la capacité du réseau.

![Capture d’écran 2024-12-29 132445](https://github.com/user-attachments/assets/031372ef-abfd-4a14-a5e0-00b85b3ff5c7)


- **Congestion Avoidance** : Une fois un seuil critique atteint, l’augmentation devient linéaire pour réduire les risques de congestion.
- **Fast Recovery** : En cas de perte de segments détectée (via des ACKs dupliqués), TCP ajuste immédiatement la fenêtre pour rétablir un débit stable sans interrompre totalement la transmission.

#### 3. Timeout et retransmission
Le contrôle de la retransmission repose également sur des temporisations adaptatives. Si un ACK n’est pas reçu dans le délai imparti, l’émetteur retransmet les segments concernés. Ce délai est calculé en fonction des conditions réseau précédentes, évitant ainsi des retransmissions inutiles et préservant les ressources du réseau.

![Capture d’écran 2024-12-29 132555](https://github.com/user-attachments/assets/e0e2dbe4-f43e-4927-9f7c-7b908b106f74)


---

### Illustration avec Wireshark (TRANSP-3)

#### 1. Établissement de la connexion : Three-Way Handshake
Le "Three-Way Handshake" est l’étape initiale pour établir une connexion TCP fiable. Une capture Wireshark montre trois échanges consécutifs :
- Un segment SYN pour initier la connexion.
- Un segment SYN-ACK confirmant la demande.
- Un segment ACK finalisant l’établissement de la connexion.

##### Exemple de capture :
- **Premier échange** : SYN avec le numéro de séquence initial (ex. 1000).
- **Deuxième échange** : SYN-ACK avec le numéro de séquence (ex. 2000) et ACK (ex. 1001).
- **Troisième échange** : ACK final confirmant les deux directions (ex. 2001).

#### 2. Transmission de données et pertes
Dans Wireshark, les pertes de segments peuvent être observées via des retransmissions. Les SACKs (Selective Acknowledgments) apparaissent dans les options TCP, signalant les segments reçus hors séquence.

#### 3. Fermeture de connexion
Deux scénarios de fermeture sont visibles :
- **Fermeture gracieuse** : Les segments FIN et ACK sont échangés pour mettre fin à la connexion de manière ordonnée.
- **Fermeture abrupte** : Un segment RST signale une interruption brutale, souvent due à une erreur ou un arrêt imprévu.

---

### Conclusion
TCP reste l’un des protocoles les plus robustes et adaptés pour les communications réseau modernes. Ses mécanismes de fiabilité assurent une transmission précise des données, tandis que le contrôle de congestion optimise les performances, même dans des conditions réseau variables. Bien que ces fonctionnalités puissent introduire des délais, elles garantissent une expérience de transmission fiable pour les applications critiques.

---

### Bibliographie
1. RFC 793 - Transmission Control Protocol (1981)  
2. Kurose, J. F., & Ross, K. W. (2017). *Computer Networking: A Top-Down Approach* (7th ed.). Pearson.  
3. Captures Wireshark réalisées localement pour l’illustration des mécanismes.  
4. Notes de cours d'administration réseau, 2024.

