Pour installer git, si un soucis :
dans le terminal, se loguer en root :
#vi /etc/apt/sources.list

modifier les 3 lignes ou il y a marqué "deb http://172.16.63.134/depot/debian/ ......" (les lignes 7, 9, et 15)
Vous remplacez ces lignes par : "deb http://http.debian.net/debian ......."
vous enregistrez et quitter
vous refaites apt-get update en root
et enfin apt-get install git