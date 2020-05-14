4 fichier a modifier dans le container:

[configuration](https://github.com/AlexandreLefevre/WoodyToys/tree/master/VoIP/conf)

`cd /etc/asterisk`

 - users.conf -> création des utiisateurs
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

Les  commerciaux peuvent joindre l’extérieur et tout le monde en interne à l'exception du directeur.

La direction dispose d’un numéro et peut joindre tout le monde (interne comme externe). Ce numéro ne peut être joint directement, les appels sont redirigés vers la secrétaire qui peut alors transférer les appels vers la direction.
