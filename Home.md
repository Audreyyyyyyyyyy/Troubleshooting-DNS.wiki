#  Troubleshooting-DNS 
* Auteur(s) : Audrey Ravalison
* Date : 25/11/25

## 1. Bug Report
Le directeur de Woodytoys se plaint de ne pas avoir accès à internet ni au service www.woodytoys.be 

Pour commencer,il faut démarrer le logiciel GNS3 dans la machine virtuelle
<img width="779" height="545" alt="image" src="https://github.com/user-attachments/assets/74cdb5db-98b9-457a-9bba-cb7e2b75e525" />

Ensuite, il faut tester si le pc de la direction et de l'atelier ont chacun des adresses ip fournit par le dhcp, avec la commande ip a. 
De plus, il faut lancer:
*le serveur DHCP : "dhcpd -d" dans le répertoire /etc/dhcp/.
*le résolveur DNS : "named -g" dans le répertoire /etc/bind/.

 

Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
Démarrer les deux postes clients et les deux serveurs.
Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
Il doit donc contenir les informations suivantes :

* Description du système sur lequel le bug s'est produit (quel OS dans quelle version, quel logiciel dans quelle version, etc.).
* Les circonstances dans lesquelles le bug s'est produit (quelles étapes pour arriver au bug? Quels inputs?)
* Le bug observé : description du résultat obtenu par rapport au résultat normalement attendu.

## 2. Collecte des symptômes
Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

* Nommez-le
* Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
* Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
* Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
* Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)

### Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

* Wireshark,
* netstat,
* les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

* ping,
* traceroute,
* ip a,
* dig/nslookup,
* affichage de fichiers systèmes,
* nmap, ...

Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

## 3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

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