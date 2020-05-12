Pour effectuer des modifications au niveau de l’adressage voip (ajout d’utilisateur …), il sera nécessaire de modifier plusieurs dossiers.

 - se connecter sur le container SIP.
 - cd /etc/asterisk
 - ajout utilisateur users.conf
 - modifier extensions.conf / voicemail.conf..

Il est préférable de ne pas se lancer dans une modification du plan d’adressage sans avoir au préalable des connaissances en voip.

### DIALPLAN



**Numéro - username -**
**Département - **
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
