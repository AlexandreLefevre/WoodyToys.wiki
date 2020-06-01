# Welcome to the WoodyToys wiki!

[docker hub woodyToys <3](https://hub.docker.com/repository/docker/seletpoivre/woodytoys/general)

Pour accéder à notre site vitrine --> [https://www.wt2-7.ephec-ti.be](https://www.wt2-7.ephec-ti.be)

Pour accéder à notre site de vente b2b --> [https://b2b.wt2-7.ephec-ti.be](https://b2b.wt2-7.ephec-ti.be)

Pour accéder à notre site reservé aux employers --> [http://intranet.wt2-7.ephec-ti.be](http://intranet.wt2-7.ephec-ti.be)

Adresses mails créés --> 

                        contact@wt2-7.ephec-ti.be
                        
                        secretaire@wt2-7.ephec-ti.be

                        timothy@wt2-7.ephec-ti.be

## Projet admin 2 EPHEC

Dans le cadre de ce cours, il nous est demandé de mettre en place une
infrastructure réseaux répondant aux besoins d’une entreprise fictive "woody toys".

## Service a mettre en place

### **Service interne**
Au niveau des employés, il est intéressant que vous proposiez un plan
d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP
des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent
bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de
résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du traffic Web généré par les employés est souhaitable.
Il peut en outre être intéressant de réfléchir à la gestion des identités des
employés pour l’utilisation des services internes.
### **Web**
La vente des produits s’effectue uniquement en B2B (revendeurs). La
gestion des contacts clients, des commandes, des stocks et l’organisation de
la production est gérée par un outil ERP Web uniquement accessible sur
le réseau interne. L’entreprise dispose également d’un portail Web public
présentant ses produits (www.woodytoys.be), et d’un site de vente en ligne
réservé aux revendeurs (b2b.woodytoys.be). Le code source de ces trois sites
est pré-existant, il s’agit d’un site statique en HTML/CSS pour le site vitrine,
et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en
ligne.
### **Mail**
L’entreprise fournit une adresse mail à chacun de ses employés, au format nom.prenom@woodytoys.be. Elle dispose également d’adresse mail génériques, dont actuellement :
— contact@woodytoys.be, redirigée chez la secrétaire
— b2b@woodytoys.be, redirigée sur les commerciaux
Les employés doivent pouvoir consulter leur courrier électronique et en
envoyer à l’aide d’un client mail classique (i.e. pas webmail en interne)
depuis l’entreprise. Ils doivent également être en mesure d’utiliser leur mail
en déplacement ou à domicile.
### **Téléphonie IP**
Au niveau du service téléphonique, il vous faudra concevoir un nouveau
plan d’adressage en téléphonie IP reprenant les besoins suivant :
1. L’entreprise doit être accessible en VoIP depuis Internet, afin que des
clients puissent la contacter. L’adresse de contact est contact@woodytoys.be.
Les appels doivent aboutir sur le poste de la secrétaire.
2. Les employés de l’entreprise doivent pouvoir communiquer entre eux,
à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le
cas des commerciaux qui sont souvent en déplacement. Les communications identifiées sont les suivantes :
— Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur
atelier et dans le hangar pour joindre les autres départements
internes.
— La secrétaire : Elle dispose d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.
3
— Le service comptable : Réparti dans deux bureaux, il dispose d’un
numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à
l’exception du directeur.
— Les commerciaux : Réunis dans un même bureau, ils peuvent
joindre l’extérieur et tout le monde en interne à l’exception du
directeur. Ils disposent de smartphones avec lesquels ils peuvent
téléphoner en déplacement.
— La direction : Un numéro qui peut joindre tous les autres postes
internes ainsi que l’extérieur. Ce numéro ne peut pas être joint
directement, les appels devant transiter préalablement par la secrétaire.
3. Les employés doivent pouvoir disposer d’une boîte vocale.
L’entreprise est en outre engagée dans le rachat d’une entreprise concurrente. Il vous est donc demandé d’étudier dès maintenant la fusion des deux
réseaux téléphoniques.
Cela signifie que :
1. Les deux plans d’adressage doivent être fusionnés en minimisant les
changements nécessaires
2. Les deux serveurs de téléphonie doivent être configurés pour que les
deux sites puissent se contacter en utilisant le nouveau plan d’adressage interne.
Enfin, de manière secondaire, il vous est demandé d’explorer des fonctionnalités supplémentaires, comme par exemple la visio-conférence ou l’utilisation de téléphones ou de passerelles SIP vers la téléphonie classique.

## Groupe n° 7

- Timothy Gilles vps797994.ovh.net  ip  51.178.41.9
- Alexandre Lefèvre vps797995.ovh.net  ip  51.178.41.98
- Cyril Tongres vps797996.ovh.net  ip  51.178.41.32

## Schéma

### schéma woodyToys
![](https://github.com/AlexandreLefevre/WoodyToys/blob/master/Schemas/final/woodytoys.png)
### schéma prototype
![](https://github.com/AlexandreLefevre/WoodyToys/blob/master/Schemas/final/prototype.png)

