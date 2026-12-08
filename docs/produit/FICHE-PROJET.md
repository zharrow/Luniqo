# Fiche projet : Luniqo

1. **Le projet** : gérer le quotidien d'une crèche, du pointage des enfants sur
   tablette à la fiche de ménage sans papier, avec un suivi pour les familles.
2. **Qui appelle l'API** : le site web (direction, personnel, parents) et la
   tablette partagée de chaque crèche, où l'employé s'identifie par son PIN.
3. **Les 3 actions principales** : pointer l'arrivée ou le départ d'un enfant,
   cocher une tâche de la fiche de ménage, enregistrer la traçabilité
   alimentaire d'un repas.
4. **Les données principales** : crèche, employé, enfant, responsable légal,
   présence, tâche de ménage.
5. **Une règle métier** : un enfant ne part qu'avec un responsable autorisé à
   venir le chercher, sinon le départ est refusé (403 `pickup_not_authorized`).
