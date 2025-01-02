# Incrément fonctionnel

Cet incrément a été fait sur base du code sans interface https://github.com/Ajkll/DEV-2/tree/main/projet%20sans%20interface

## Liste des fonctionnalités implémentées

### Pion
La class pion permet de gérer les déplacements des pions sur le plateau 
### Plateau
La class plateau permet de gérer les différents cas spéciaux des cases et leurs effets
### Jeu
La class jeu contient la logique principale du plateau ou les pions avancent en fonction du dé, des déplacements, etc
### Changement de map
La class changement de map permet de d'implémenter un mécanisme de changement de map et de remise à zéro des pions de la map si un pion tombe dessus. Amélioration a faire dans le cas d'un changement de map serait de soit mettre moins de case soit mettre aussi les cases mystères
### Affichage
La class affichage permet de gérer tous les affichages pour voir évoluer le jeu
### Main
La class main permet d'exécuter le jeu plateau

Comme présent dans le cahier des charges, il y a les cases reculer, qui fait reculer de deux cases, la case changement de map qui réinitialise à zero la map et les cases questions qui fait reculer de 1 si on a une mauvaise réponse et avancer de 1 si on a une bonne réponse

------
------
 
## Présentation de l'évaluation
https://www.youtube.com/watch?v=rdWAn5wldkk&ab_channel=Th%C3%A9oMertens

## Linter
Lors de la validation du programme, j'ai utilisé PyLint sans changer sa configuration. Sa configuration ne respecte pas toutes les règles de la PEP8. 
J'ai également changer des options dans mon IDE (PyCharm) pour avoir plus de 'warnings' si le code ne respecte pas certaines règles et bonnes pratiques.
![image](https://github.com/user-attachments/assets/640966c1-36a2-41e2-bf92-e7897d0e87ff)
