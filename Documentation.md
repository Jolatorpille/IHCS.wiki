# Joueur
## F1()
## F2()
## F3()
## F4()
## F5()
# Equipe
## F1()
## F2()
## F3()
## F4()
## F5()
# Match
## F1()
## F2()
## F3()
## F4()
## F5()
# Championnat
## AjouterEquipe(Equipe &e)
Cette fonction prend une équipe et l'ajoute au championnat. Aucune équipe ayant un nombre de joueur
différent de cinq ne sera admise.
## AgenderMatch()
Il s'agit d'une fonction qui parcours la liste d'équipe et prépare les confrontations. Chaque équipe
jouera ainsi contre toute les autres.
## JouerMatch(short t1, short t2)
Permet de jouer les matchs précédemment créé. La fonction prend en argument les deux ID des équipes.
Elle appel également la fonction computeClassement;
## ComputeClassement(Match &m)
Fonction gérer automatiquement, l'utilisateur n'a pas besoin de l'appeler. Elle attribut un
score en fonction du résultat du match. L'équipe gagnante gagne trois point, en cas d'égalité un point
est attribué à chaque équipe et en cas de défaite zéro point sont donnés à l'équipe.
## Reinitialiser()
Efface le contenu du championnat, C'est à dire la liste d'équipe y participant ainsi que leurs matchs
## AfficherEquipes()
Montre toute les équipes participants au championnat.
## AfficherMatchesJoues()
Comme sont nom l'indique, cette fonction va afficher les matchs joués ainsi que le résultat de la rencontre.
## AfficherClassement()
Une fois le championnat terminé. l'utilisateur peut appeler cette fonction afin de voir le résultat du championnat.
# Tools