4 fichiers à modifier dans le container:

lien vers configuration :  [configuration](https://github.com/AlexandreLefevre/WoodyToys/tree/master/VoIP/conf)

`cd /etc/asterisk`

 - users.conf -> création des utilisateurs
 - extensions.conf -> Dialplan
 - sip.conf -> configuration sip
 - voicemail.conf -> configuration boite vocale

DialPlan : 

L’entreprise doit être accessible en VoIP depuis internet pour les clients (adresse de   contact : contact@woodytoys.be) et les appels doivent aboutir chez la secrétaire. 

Les employés doivent pouvoir communiquer entre eux à l'intérieur de l’entreprise mais également depuis l'extérieur.

Les ouvriers disposent d’un poste de téléphonie ip dans le hangar pour joindre les autres départements internes.

La secrétaire peut contacter n’importe qui.

Le service comptable dispose d’un numéro unique permettant de joindre le premier comptable disponible ainsi qu’un numéro spécifique pour chaque bureau. 

Les comptables peuvent joindre l’extérieur et tout le monde en interne à l'exception du directeur.

Les commerciaux peuvent joindre l’extérieur et tout le monde en interne à l'exception du directeur.

La direction dispose d’un numéro et peut joindre tout le monde (interne comme externe). Ce numéro ne peut être joint directement, les appels sont redirigés vers la secrétaire qui peut alors transférer les appels vers la direction.

### DIALPLAN



**Numéro - username -**
**Département -**
**Voicemail**

5001 - directeur -
Directorat -
5001

5002 - secretaire -
Directorat -
5002

6000 - comptableBureau -
Comptabilite -
/

6001 - comptable1 -
Comptabilite -
6000

6002 - comptable2 -
Comptabilite -
6000

7001 - commercial1 -
Commercial -
7001

7002 - commercial2 -
Commercial -
7002

8001 - gilles -
Atelier -
8001

8002 - alexandre -
Atelier -
8002

8003 - cyril -
Atelier -
8003
