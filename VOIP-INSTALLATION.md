Image docker utilisée actuellement pour le serveur voip.

https://hub.docker.com/layers/seletpoivre/woodytoys/latest

`docker pull seletpoivre/woodytoys:latest`

Lancement image.

`docker run -dti --name=voip -p 5060:5060/udp -p 5060:5060/tcp -p 4569:4569/udp -p 4569:4569/tcp seletpoivre/woodytoys:latest`
