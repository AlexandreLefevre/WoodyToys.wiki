Serveur web --> NGINX

## Installation

Lancement de l'image docker:
 - _docker run --name nginx -p 80:80 -p 443:443 -v /home/gilles/siteWeb:/usr/share/nginx/html:rw -d nginx_

Les différents sites se trouvent dans un répertoire **"siteWeb"** sur le vps de Timothy Gilles
 - _cd /siteWeb/www_
 - utilisation de "nano" pour modifier chaque fichier texte

Pour entrer dans le container et modifier.
 - _sudo docker exec -ti ngnix bash_

On modifie la config du ficher:
 - _sudo nano /etc/nginx/conf.d/default.conf_