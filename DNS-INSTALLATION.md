Pour accéder a notre site vitrine --> [https://www.wt2-7.ephec-ti.be](https://www.wt2-7.ephec-ti.be)

Pour accéder a notre site de vente b2b --> [https://b2b.wt2-7.ephec-ti.be](https://b2b.wt2-7.ephec-ti.be)

Pour accéder a notre site reservé aux employers --> [https://intranet.wt2-7.ephec-ti.be](https://intranet.wt2-7.ephec-ti.be)

## installation

on a repris une image docker préexistante --> [https://hub.docker.com/r/sameersbn/bind](https://hub.docker.com/r/sameersbn/bind)
 - _sameersbn/bind/_

construction de l'image sur le dockerhub
 - _sudo docker pull sameersbn/bind_

commande de lancement du container
 - _sudo docker run --name bind -d --restart=always \ --publish 53:53/tcp --publish 53:53/udp - v /home/gilles/bind/:/data/sameersbn/bind:latest_

commande pour entrer dans le container
 - _sudo docker exec -ti bind bash_

## terminer

 - _/etc/init.d/bind9 reload_
