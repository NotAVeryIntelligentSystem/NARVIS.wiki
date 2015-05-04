# Comment initialiser un projet avec git : #

## Télécharger git ##

Windows : http://git-scm.com/download/win
Ubuntu  : apt-get install git

## Utilisation ##

Toujours lancer git en console, avec l'application sous la forme "Git Bash". Il se comportera comme une console Linux (ls, rm, cd etc...)

### Installer la dernière version du dépot ###

- Aller dans le dossier :
C:/Users/VotreUser/Documents
(ou sur Git BASH : /c/Users/VotreUser/Documents/)
- Lancer la commande :

```
#!bash

git clone https://github.com/NotAVeryIntelligentSystem/NARVIS.git
```

### Mettre a jour votre dépot ###

On est pas encore organisé en branches de développement par features, on a donc 2 uniques branches :
- master  : branche des futures releases, pas toucher pour l'instant.
- develop : branche de développement, c'est sur elle qu'on tape.

Pour mettre a jour votre dépot local avec la dernière version en date (a faire à chaque début de session de dev, et en fin de session, pour régler les conflits si un fichier a été modifié par plusieurs devs) :

```
#!bash

git pull origin develop
```

Pour mettre à jour le dépôt local tout en supprimant les changements faits sur les fichiers locaux:

```
#!bash

git reset --hard
```

### Ajouter des fichiers du dépot ###

Si vous créez des scripts, des assets ou quoi que ce soit, il faut ajouter chaque fichier à la main avec la commande :

```
#!bash

cd DossierDuProjet/
git add VotreFichier
```

ou pour un dossier complet :

```
#!bash

cd DossierDuProjet/
git add VotreDossier
git add VotreDossier/*
```

### Commiter ses changements ###

Les commits sont les versions du programme. On peut commiter quand on considère avoir ajouter une fonctionnalité, viré un ; en trop, ou pour l'ajout d'un commentaire. C'est arbitraire, et pas critique, donc use it as you want.
Mais, pour qu'un changement soit pris en compte, il faut qu'il soit commité avant d'être envoyé vers le dépot.
On fait donc :


```
#!bash

git commit -am "Votre commentaire"
```

### Envoyer ses changements sur le dépot distant ###


```
#!bash

git push origin develop
```

## Récapitulatif rapide du processus d'utilisation en développement ##

J'allume mon ordi, je vais dans Git Bash, je fais :


```
#!bash

cd Documents/MonProjetDeOuf/
```

Ensuite :

```
#!bash

git pull origin develop

```
Je travail sur mon code, j'ajoute un script lambda.java.
J'ai fini je fais :


```
#!bash

git add ForTheLolFolder/lambda.java

```
Ensuite, je fais :


```
#!bash

git commit -am "Ajout du fichier lambda.java ForTheLol. Permet de chier des arcs en ciel..."

```
Et ensuite je fais :


```
#!bash

git push origin develop
```

Et je vais me coucher.