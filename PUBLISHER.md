# Règles de publication @salutcalifornie

- Une vidéo n'est publiée qu'une seule fois. Dans le doute, on ne publie pas.
- Seules les entrées `"status": "approved"` sont publiables (validées par Antoine). Une entrée `"published"` ne se republie jamais.
- Fenêtre : une entrée n'est publiable que si `time ≤ maintenant < time + 45 min` (heure Europe/Zurich). La tâche tourne une fois par heure, donc chaque entrée ne passe que dans une seule exécution.
- Au maximum 1 publication par exécution.
- Avant de publier : si Instagram montre déjà une publication créée entre `time − 10 min` et `time + 2 h`, ou une publication dont la légende commence par la même première ligne, on ne publie pas.
- Une vidéo (fichier) et une première ligne de légende ne peuvent apparaître qu'une fois dans le planning.
- Reels d'essai seulement si `"trial": true` et au moins 200 abonnés. La vidéo de 18 h n'est jamais en essai.
- Après publication, l'entrée passe en `"status": "published"` dans schedule.json (si le dépôt peut être mis à jour).
