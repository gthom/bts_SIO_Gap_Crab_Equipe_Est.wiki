# GIT
##  Pour installer le client git 
    #apt-get update
    #apt-get install git

si il y a un soucis :
dans le terminal, se loguer en root :
modifier la configuration d'apt (gestionnaire des paquets debian).
le serveur miroir local nommé 172.16.63.134 à priori n'est pas fonctionnel, on va donc le remplacer
#vi /etc/apt/sources.list
remplacer "172.16.63.134/depot" par "http.debian.net"
partout ou se trouve "172.16.63.134/depot"
vous enregistrez et quitter
vous refaites apt-get update en root
et enfin apt-get install git

##  génération de la clef ssh
dans un terminal en utilisateur normal
générer la clef avec la commande suivante:
$ssh-keygen -t rsa
lorsqu'il vous demande une passPhrase ne tapez rien.
votre clé est créée il n'y a plus qu'à la fournir à github
view Profile and more(icône en haut à droite)->settings->ssk_keys-->Add SSH key
et vous collez alors le contenu de votre clef qui se trouve dans le fichier ~/.ssh/id_rsa.pub
en ne retenant que la première partie située avant l'adresse mail et sans l'espace final:
par exemple:
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDGAh7tIq7wMLlBor5BhpAJ3xbwX63mcDulxR03fufGF1JWKIdpecwmBsl1PG4zi712+Wjs+DBazt8xH5Y+7u6w2E4nKGsCh2GINphHdNqlYeq76ceYq+5ee8jc8ZJxWdECkeZCLNCqVF1PZKL+50GsnnCO88zOA4hcU4aotcGkBurS+fmfDrXUcWcOGYUk7pj6UiNiCDtIJ4px2MPoohYAvQutnEQDVusm+hwVmdVyfP3W+dlvljawwaqMJ60ykCzR9I1GXYgEtrrZcJ6pZVGXupiEKhTc9n9PRtWw7AGno26KK/S3sMefa2kosJvrpI40ZbiANUuClWmoPSB+K0gk


##  obtenir 