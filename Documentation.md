# Joueur
Créez un joueur de hockey sur glace en lui donnant un nom et un niveau sur cent. Le joueur par défaut
s'appel Aboubakar et un niveau de 86.

## afficher()
Cette méthode permet d'afficher un joueur précédemment créé.

## getNom()
Getter sur l'attribut nom du joueur. 

## getNiveauJoueur()
Getter sur l'attribut niveau du joueur.

# Equipe
Créez une équipe en lui donnant un nom et un identifiant.

## engager(Joueur &)
Permet à une équipe de recruter un joueur.

## afficher()
Cette méthode permet d'afficher automatiquement tout les joueurs ayant été engagé par l'équipe.

## afficherPalmares()
En appelant cette méthode, il y aura affiché sur l'écran la liste des championnats remportés par l'équipe.

## getNiveauEquipe()
Getter sur l'attribut niveauEquipe.

## getPointEquipe()
Getter sur l'attribut PointEquipe.

## setPointEquipe(int)
Setter sur l'attribut PointEquipe. (à éviter. C'est de la triche :( !!!)

# Match
Créez des matchs donnant le lieu de la confrontation ainsi que les deux équipes qui s'affronteront.
L'utilisateur n'a en principe pas besoin de le faire car la classe championnat s'occupe
de faire le lien entre les équipe participantes et leur matchs respectifs. 

## getScoreHote()
Getter su l'attribut scoreHote.

## getScoreInvite()
Getter su l'attribut scoreInvite.

## getFinMatch()
Getter su l'attribut termine.

## setScoreHote(int)
Setter su l'attribut scoreHote.

## setScoreInvite(int)
Setter su l'attribut scoreInvite.

## setFinMatch()
Setter su l'attribut termine.

# Championnat
### Méthode 1
Créez un championnat en lui donnant un nom. Les lieux des rencontres sont déjà défini:
1. CDF
2. Neuch
3. Morteau
4. Villers-le-lac
5. Pontarlier
6. Besançon
7. Sagne
8. Brevine
9. Sonbeval
10. Cul-des-pres

### Méthode 2 
Créez un championnat en lui donnant un nom, un tableau de lieu ainsi que le nombre de lieu.

## ajouterEquipe(Equipe &e)
Cette fonction prend une équipe et l'ajoute au championnat. Aucune équipe ayant un nombre de joueur
différent de cinq ne sera admise.

## agenderMatch()
Il s'agit d'une fonction qui parcours la liste d'équipe et prépare les confrontations. Chaque équipe
jouera ainsi contre toute les autres. Les matchs sont automatiquement créé.

## jouerMatch(short t1, short t2)
Permet de jouer les matchs précédemment créé. La fonction prend en argument les deux ID des équipes.
Elle appel également la fonction computeClassement;

## computeClassement(Match &m)
Fonction gérer automatiquement, l'utilisateur n'a pas besoin de l'appeler. Elle attribut un
score en fonction du résultat du match. L'équipe gagnante gagne trois point, en cas d'égalité un point
est attribué à chaque équipe et en cas de défaite zéro point sont donnés à l'équipe.

## reinitialiser()
Efface le contenu du championnat, C'est à dire la liste d'équipe y participant ainsi que leurs matchs

## afficherEquipes()
Montre toute les équipes participants au championnat.

## afficherMatchesJoues()
Comme sont nom l'indique, cette fonction va afficher les matchs joués ainsi que le résultat de la rencontre.

## afficherClassement()
Une fois le championnat terminé. l'utilisateur peut appeler cette fonction afin de voir le résultat du championnat.

## finChampionnat()
Cette méthode doit être appelée une fois que tout les matchs ont été joué. Elle ajoute le nom du championnat au
palmarès de l'équipe victorieuse et remet tout les scores relatifs au championnat à zéro.

# Tools
Une classe outil

## randomScore(int)
Retourne un score aléatoire proportionnel au niveau passé en paramètre.

## compare(Equipe , Equipe)
Compare deux équipes

## afficherSeparation()
Affiche une vingtaine de '=' 