                    

# Memento des commandes de base en console Linux






## C’est quoi Linux ?
	Linux est un système d’exploitation informatique libre, incluant GNU /Linux.
Il a été développé pour les ordinateurs personnels compatibles (PC) et devait être accompagné des logiciels GNU pour constituer un système d’exploitation.

## Qu’est-ce que s’est le Système d’exploitation ?

	Le système d’exploitation est le premier programme chargé dans un système informatique.
Un ordinateur ne peut pas fonctionné sans un système d’exploitation, parmi les système d’exploitation les plus utilisé nous avons : Microsoft Windows, Mac OS X, Linux qui fait parti de OS Unix, et Android.








## Les distributeurs Linux             
	parmi les distributeurs Linux nous avons : Ubuntu, Linux Mint, Mandriva, redhat Linux, Gentoo, Archilinux, Debian, Fedora, OpenSUSE, FrugalWare


## Shell Linux 
	Un Shell est un programme qui permet aux utilisateur de lancer d’autre programmes.

## Qu’est-ce qu’une commande Unix ?
	Une commande est programme réalisant une tache spécifique et pouvant être exécutée par un utilisateur.



    • ls : permet de lister un répertoire 
ls associer avec -l (ls -l) permet d’afficher les détails d’un répertoire 
ls associer avec -a (ls -a) permet d’afficher les fichiers et les répertoires caché 
ls associer avec -lct (ls -lct) permet de trier les fichiers et répertoire par date de modification décroissante 

    • cd : permet  se promener dans les répertoires 
      cd - permet de revenir au répertoire précédent
      cd .. permet de remonter au répertoire parent
      cd / permet de remonter a la racine de l’ensemble du système de fichiers
      
    • mv : move en anglais, elle permet de déplacer ou renommer des fichiers et des répertoires.
       mv avec l’option -f (mv -f) permet d’écraser le fichier sans confirmation
		mv avec l’option -i (mv -i) permet d’écraser le fichier avec confirmation avant d’executer la commande.
       mv avec l’option -u (mv u) n’écraser pas le fichier de destination si celui-ci est récent.
   mv monFic/newFic : permet de déplacer dans le fichier newFic dans le répertoire du fichier monFic.

    • cp : permet de copier le fichier ou un répertoire 
      cp -a : Archive. Copie en gardant les droits, dates, propriétaires, groupes, etc.
cp -i : Demande une confirmation avant d'écraser
cp -f : Si le fichier de destination existe et ne peut être ouvert alors le détruire et essayer à nouveau
cp -R ou cp -r : Copie un répertoire et tout son contenu, y compris les éventuels sous-répertoires
cp -u : Ne copie que les fichiers plus récents ou qui n'existent pas
cp -v : permet de suivre les copies réalisées en temps réel 
   
    • rm : remove en anglais, rm est une commande dangereuse qui permet d’effacer un fichier.
      
rm -i : Demande confirmation avant d'effacer
rm -f : Ne demande pas de confirmation avant d'effacer
rm -r : Efface récursivement. Ce mot signifie "y compris ses sous-répertoires et leur contenu".
      rm -rf /* 
…La commande qui "tue"… Disparition immédiate de tous vos fichiers.
    • mkdir : permet de créer un répertoire vide
        mkdir associer avec -p (mkdir -p) créer un répertoire parent s’il n’existe pas 
    • rmdir : permet de supprimer un répertoire vide
    • chmod : Modifie les permissions d'accès à un fichier ou à un répertoire.
Type d'autorisations (une autorisation d'exécution sur un répertoire autorise son ouverture) :
chmod+ : Ajoute une permission
chmod- : Enlève une permission
chmod= : Autorise uniquement l'autorisation indiquée
r : Lecture ; Valeur octale 4
w : Écriture ; Valeur octale 2
x : Exécution ; Valeur octale 1
s : Utilise les droits du propriétaire ou du groupe lors de l'exécution
u : Propriétaire du fichier
g : Groupe propriétaire du fichier
o : Tous les autres utilisateurs
Options les plus fréquentes :
-R : Récursif, modifie les autorisations d'un répertoire et tout ce qu'il contient
-c : Ne montrer que les fichiers ayant été réellement modifiés
-f : Ne pas afficher les messages d'erreur
Exemples d'utilisation :
chmod ugo+x nomdurepertoire
Ajoute l'exécution (ouverture) du répertoire monRep à tous (propriétaire, groupe, autres)
chmod go-wx monRep 
Supprime l'autorisation d'écriture et l'exécution de nomdurepertoire au groupe et aux autres
chmod u=rw,go=r nomduFichier 
Fixe l'autorisation de lecture et d'écriture au propriétaire de nomduFichier et une autorisation de lecture au groupe et aux autres.
chmod 644 nomFichier 
Exactement la même chose que ci-dessus mais en utilisant les valeurs octales (Nota : 6 = 4+2 = lecture + écriture)
chmod u=rw,g=r nomFichier 
Fixe l'autorisation d'ouverture et de lecture de nomFichier au propriétaire, uniquement la lecture au groupe et interdit tout accès aux autres.
chmod 640 nomFichier 


    •  chown : Change le propriétaire et le groupe propriétaire d'un fichier
Options les plus fréquentes :
-R : Modifie récursivement un répertoire et tout ce qu'il contient
    • sudo : Permet d'exécuter des commandes en tant qu'un autre utilisateur, donc avec d'autres privilèges que les siens.
sudo  -s : Importe les variables d'environnement du shell
sudo  -k : Lorsque l'on utilise sudo, il garde en mémoire le mot de passe ; cette option déconnecte l'utilisateur et forcera à redemander un mot de passe si sudo est exécuté avant le timeout défini.
    • shutdown : Permet d'éteindre ou relancer la machine au bout d'un temps déterminé (requis : on peut mettre now pour éteindre immédiatement). Les nouvelles connexions seront bloquées quelques minutes avant l'extinction et les utilisateurs connectés sont prévenus à l'avance.
Options les plus fréquentes :
shutdown  -r : pour relancer
shutdown  -P : pour éteindre.
shutdown  -t : pour programmer le temps (en secondes)
shutdown  -c : pour annuler
      
##       Installation des package sous Linux
    • apt-get : Permet l'​installation et la désinstallation ​de paquets ​en tenant compte des dépendances ainsi que le téléchargement des paquets ​s'ils sont sur une source réseau.
sudo apt-get  update : Met à jour la liste des paquets disponibles en fonction des sources fournies.
sudo apt-get upgrade : Met à jour tous les paquets déjà installés.
dist-upgrade : Pareil ​à upgrade ​mais permet ​en plus de passer à une version ​supérieure du noyau et de certains paquets, sans changer de version d'​ubuntu.
sudo apt-get install : Installe un ou plusieurs paquets.
sudo apt-get remove : Supprime un ou plusieurs paquets.
clean : Efface du système ​les installateurs,​ sans désinstaller de paquets.

-f : Utilisée avec install ou remove cette option permet de réparer un système dont les dépendances sont défectueuses.
-m : Ignore les paquets manquants (à éviter si on ne sait pas exactement ce que l'on fait).
-s : Fait une simulation des actions à mener sans rien toucher au système.
-y : Répond automatiquement oui à toutes les questions.
-u : Affiche les paquets mis à jour.
--purge : À utiliser conjointement avec remove pour supprimer tout ce qui peut l'​être (fichiers de configuration par exemple, sauf ceux éventuellement présents dans /home).
      sudo apt-get ​--purge remove ​paquet3 
Supprime ​paquet3 ​ainsi que tous ses fichiers de configuration ​sauf ceux éventuellement présents dans /home
--reinstall : Réinstaller les paquets avec leur version plus récente.
         

                                                                 
                                                                                     ###  Giresse KIFOUANI

