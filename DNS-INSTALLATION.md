Pour accéder à notre site vitrine --> [https://www.wt2-7.ephec-ti.be](https://www.wt2-7.ephec-ti.be)

Pour accéder à notre site de vente b2b --> [https://b2b.wt2-7.ephec-ti.be](https://b2b.wt2-7.ephec-ti.be)

Pour accéder à notre site réservé aux employés --> [http://intranet.wt2-7.ephec-ti.be](http://intranet.wt2-7.ephec-ti.be)

## Installation

On a repris une image docker préexistante --> [https://hub.docker.com/r/sameersbn/bind](https://hub.docker.com/r/sameersbn/bind)
 - _sameersbn/bind/_

Construction de l'image sur le dockerhub.
 - _sudo docker pull sameersbn/bind_

Commande de lancement du container.
 - _sudo docker run --name bind -d --restart=always \ --publish 53:53/tcp --publish 53:53/udp - v /home/gilles/bind/:/data/sameersbn/bind:latest_

Commande pour entrer dans le container.
 - _sudo docker exec -ti bind bash_

## Terminer

 - _/etc/init.d/bind9 reload_
