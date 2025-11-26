#  Troubleshooting-DNS 
* Auteur(s) : Audrey Ravalison
* Date : 25/11/25

## 1. Bug Report
Le directeur de Woodytoys se plaint de ne pas avoir accès à internet ni au service www.woodytoys.be 

Pour commencer,il faut démarrer le logiciel GNS3 dans la machine virtuelle
<img width="779" height="545" alt="image" src="https://github.com/user-attachments/assets/74cdb5db-98b9-457a-9bba-cb7e2b75e525" />

Ensuite, il faut tester si le pc de la direction et de l'atelier ont chacun des adresses ip fournit par le dhcp, avec la commande "ip a". 
<img width="796" height="569" alt="image" src="https://github.com/user-attachments/assets/5197cec3-c723-4240-9dfe-1bd88c5116d8" />

De plus, il faut lancer:
*le serveur DHCP : "dhcpd -d" dans le répertoire /etc/dhcp/.
*le résolveur DNS et SOA: "named -g" dans le répertoire /etc/bind/.

On test un ping vers www.google.com et wwww.woodytoys.lab à partir des pcs de la direction et de l'atelier, mais le ping échoue. 
## 2. Collecte des symptômes
J'ai donc essayé de faire un ping 8.8.8.8 à partir d'un pc client, le ping est réussi, je constate donc que le problème ne vient pas du serveur DHCP.
Quand j'essaie de faire un ping www.google.be ou www.woodytoys.lab, le ping échoue , ce qui nous montre que le problème vient du résolveur DNS.
J'ai donc analysé la configuration DNS via la commande "nano named.conf"

J'ai utilisé wireshark 
<img width="1875" height="759" alt="image" src="https://github.com/user-attachments/assets/cd115b96-5015-4891-b57d-cd1ab2a1c408" />

On peut bien constaté qu'au numéro de trame 6, c'est marqué que la connection avec "www.google.com" est REFUSE
En situation normale, il n'y a pas de ping refusé, comme sur la capture wireshark ci-dessous
<img width="1800" height="513" alt="image" src="https://github.com/user-attachments/assets/8c05e1dd-871f-4736-ad72-17e3a9f623ec" />

### Liste des outils :
*Wireshark
*ip a
*dig
*ping
*traceroute


## 3. Identification et description du problème
Après avoir bien analyser la configuration du résolveur DNS, j'ai remarqué que l'adresse ip était différent de ce qu'il y a sur le réseau de woodytoys qui est 192.168.0.0/24, donc j'ai modifié l'adresse ip dans la configuration qui était 192.168.1.0/24
<img width="828" height="578" alt="image" src="https://github.com/user-attachments/assets/09870e25-b34f-43b2-9abd-28ef33101569" />
<img width="818" height="572" alt="image" src="https://github.com/user-attachments/assets/19e3f596-3364-4fd6-b91a-501bd70cc9a9" />


Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

* Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
* J'investigue et récolte un indice : mon fils a du chocolat sur le visage
* Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
## 4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

* Expliquez les changements effectués pour rétablir l'état attendu du système.
* Validez votre résolution :
 * * donnez les commandes à utiliser pour prouver que le bug est résolu.
 * * montrer une preuve (screenshot) que c'est bien le cas