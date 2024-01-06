<!-- markdownlint-disable MD041 -->

![Linux Architecture](img/Linux-Architecture-1.png)

## Linux Files Architecture

![Linux Architecture](img/Linux-Architecture-2.jpeg)

sbin = superbin

- ### /proc

Représente l’état du système. (Stocké dans mémoire vive)

- ### /sys

Représente les périphériques et indique les caractéristiques et états matériels.

- ### /etc

Contient les fichiers ne trouvant pas leur place dans les répertoires (fichiers de configuration, script de démarrage du système, etc.).

- #### /etc/rc.d

Scripts de démarrage et de contrôle différents services.

- #### /etc/skel

Contient les fichiers Template lors d’une création d’une session utilisateur.

- #### /etc/sysconfig

## Linux Documentation Hierarchy

etc/manpath.config ou etc/man.config

Contient le fichier de configuration du manuel pour l’ordre des sections de recherche.

### Sections du Manuel

- Section 1 : Commandes utilisateurs
- Section 2 : Appels Systèmes
- Section 3 : Bibliothèques
- Section 4 : Fichiers spéciaux et périphériques
- Section 5 : Fichiers de configuration, formats et conventions
- Section 6 : Jeux
- Section 7 : Divers
- Section 8 : Commandes d’administration
- Section 9 : Routines Noyaux

### Documentation info

- n = nœud suivant
- p = nœud précédent
- u = nœud parent
- t = nœud racine du fichier de configuration

## Sources

[Filesystem Hierarchy Standard (LSB Workgroup, The Linux Foundation)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)

[Filesystem Hierarchy Standard (Wikipedia)](https://fr.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)
