Welcome to the minbar wiki!

La Base pour les Best Practice de Pgm

Dans l'éditeur de Text:

* Pas de Tab dans le code // => Double Espace
* Pas de Quote // => Double Quote

* Pour le shell privilégiez: ohmyz.sh


**Best Practices Git**

On fait tout avec des branches assignées par étape, chaque personne est responsable du passage des étapes de sa branche.

Pas de Merge avec le Master, prérogative d Adil

Dans le cas ou l'on souhaite explorer une branche on ajoute dans le nom WIP_

Interdiction de réécrire l'historique à partir du moment que je push //=> rebase-i du master en local, pas de submit s'ils ne sont pas propres.

git.ignore: on met dedans tous les fichier DS_Store / et aussi tous les fichier de mots de passe

**Home Brew**

Home brew to install en ligne de commande 
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

**Node**

Installer la dernière version de Node:  v4.5.0 (includes npm 2.15.9)

lien https://nodejs.org/en/download/

**RVM**

Installer RVM pour Ruby

lien http://rvm.io/

si gpg ne marche pas, via la ligne de commande:

\curl -sSL https://get.rvm.io | bash -s stable

**Polymer**

Lien https://www.polymer-project.org/1.0/start/first-element/intro

ne pas hésiter a sudo sur mac pour forcer l'installation si npm ne répond pas

**Postgre**

Installer PostgeSQL en ligne de commande

brew install postgresql

Créer les users

which createuser
createuser Eki-Keynote --login --createdb --pwprompt

alias pgsqlstart="pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start"
alias pgsqlstop="pg_ctl -D /usr/local/var/postgres stop -s -m fast"

