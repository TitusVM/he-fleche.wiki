# Emploi du temps
Pour pouvoir faire un affichage d'emploi du temps, il faut prévoir de remplir les périodes pré-definies par l'école avec des matières, des noms de Professeurs (grâce à une liste défilante de tous les professeurs). 
* Il serait nécessaire d'établir une classe "Jour" composée d'attributs "Périodes" qui elles sont définies à partir de nom de matières, enseignants et salle de classe
* Les periodes seront listées en ordre chronologique dans la journée
* La modification et édition de l'emploi du temps se fera dans une fenêtre séparée

# Gestion des notes

Afin de pouvoir implémenter une visualisation intuitive de notes, il faut penser à plusieurs classes parentes :
* Une classe "Module" qui rassemble plusieurs unités d'enseignement et qui porte une moyenne calculée à partir d'une formule entre les unités d'enseignement
* Une classe "Unité d'enseignement" qui contient plusieurs notes et qui comporte un coefficient de 
* Une classe "Note" qui comporte une note et un coefficient
* La classe Unité d'enseignement a un attribut facultatif "Examen" qui comporte une note et un coefficient
   * Si l'attribut Examen d'une classe Unité d'enseignement existe, la moyenne de l'Unité doit être calculé après la validation de l'examen -> si l'examen n'est pas fait, on calcule la moyenne des notes, soit la moyenne du module sans l'examen