#  Troubleshooting-DNS (situation 1)
* Auteur(s) : Audrey Ravalison
* Date : 25/11/25

## 1. Bug Report
Le directeur de Woodytoys se plaint de ne pas avoir accès à internet ni au service www.woodytoys.be 


Pour commencer,il faut démarrer le logiciel GNS3 dans la machine virtuelle.

<img width="779" height="545" alt="image" src="https://github.com/user-attachments/assets/74cdb5db-98b9-457a-9bba-cb7e2b75e525" />


Ensuite, il faut lancer:
 * le serveur DHCP : "dhcpd -d" dans le répertoire /etc/dhcp/.
 * le résolveur DNS et SOA: "named -g" dans le répertoire /etc/bind/.

On teste un ping vers www.google.com et wwww.woodytoys.lab à partir des PCs de la direction et de l'atelier, mais le ping échoue. 


## 2. Collecte des symptômes

Tout d'abord, il faut tester si le pc de la direction et de l'atelier ont chacun des adresses ip fournit par le dhcp, avec la commande "ip a". 

<img width="796" height="569" alt="image" src="https://github.com/user-attachments/assets/5197cec3-c723-4240-9dfe-1bd88c5116d8" />


Ensuite, j'ai essayé de faire un ping 8.8.8.8 à partir d'un PC client, le ping est réussi, je constate donc que le problème ne vient pas du serveur DHCP.
Lorsque je tente de faire un ping sur www.google.be ou www.woodytoys.lab, le ping échoue, ce qui indique que le problème est dû au résolveur DNS.


J'ai utilisé wireshark 

<img width="1875" height="759" alt="image" src="https://github.com/user-attachments/assets/cd115b96-5015-4891-b57d-cd1ab2a1c408" />

On peut bien constater qu'au numéro de trame 6, il est marqué que la connexion avec "www.google.com" est refusée.
En situation normale, il n'y a pas de ping refusé, comme sur la capture wireshark ci-dessous
<img width="1800" height="513" alt="image" src="https://github.com/user-attachments/assets/8c05e1dd-871f-4736-ad72-17e3a9f623ec" />

Avant de consulter le fichier named.conf, j’ai d’abord exécuté un ps -A afin de vérifier que le service named était bien actif sur le résolveur. Une fois confirmé que le processus tournait correctement, j’ai ensuite analysé la configuration avec la commande "nano named.conf" pour poursuivre le diagnostic. 


### Liste des outils :

 * Wireshark
 * ip a
 * dig
 * ping
 * nano
 * ps -A



## 3. Identification et description du problème

Après avoir bien analysé la configuration du résolveur DNS, j'ai remarqué que l'adresse ip était différente de ce qu'il y a sur le réseau de woodytoys qui est 192.168.0.0/24, donc j'ai modifié l'adresse ip dans la configuration qui était 192.168.1.0/24


<img width="828" height="578" alt="image" src="https://github.com/user-attachments/assets/09870e25-b34f-43b2-9abd-28ef33101569" />
<img width="818" height="572" alt="image" src="https://github.com/user-attachments/assets/19e3f596-3364-4fd6-b91a-501bd70cc9a9" />



Après avoir modifié l'adresse IP dans la configuration du DNS avec la commande "nanonamed.conf", j'ai réessayé de faire un ping vers Google et le serveur web, et le ping a abouti. Enfin, j'ai aussi testé avec la commande "dig google.com" à partir du PC de la direction ou de l'atelier, et en effet on a bien les informations supplémentaires telles que toutes les ip des serveurs de google.


<img width="803" height="571" alt="image" src="https://github.com/user-attachments/assets/3895ceac-56a2-47e0-bff3-8bcda4680c47" />

## 4. Proposition de solution
La configuration du serveur DNS était donc la source du problème.
Effectivement, j'ai dû accéder à la configuration et modifier la partie de l'adresse IP qui ne correspondait pas.
 * * Maintenant, lorsque je fais un ping vers www.google.com ou www.woodytoys.lab, ça marche bien.
 * * <img width="986" height="744" alt="image" src="https://github.com/user-attachments/assets/2e0f3736-f301-464e-ac88-da6c1b377d29" />