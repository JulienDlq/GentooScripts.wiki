# Bienvenue sur le wiki de GentooScripts !

Cet ensemble de scripts permet la gestion simple et rapide d'une Gentoo en terme de mise à jour du système, mise à jour de la configuration de grub et sauvegarde du système.

Il est composé de 3 scripts, d'un fichier d'initialisation et d'un fichier de configuration (pour le moment).

## init

Ce fichier est sourcé par tous les scripts, il contient un moyen rapide de déterminer si l'utilisateur courant est administrateur ou non. En effet, chacun de ces scripts nécessitent des droits d'administrateur pour fonctionner.

## gentoo-save-config

Ce fichier n'est sourcé que par le script gentoo-save.sh, il contient un moyen simple de préciser quels sont les fichiers ou dossiers concernés par la sauvegarde.

## gentoo-maj.sh

## gentoo-grub.sh

## gentoo-save.sh