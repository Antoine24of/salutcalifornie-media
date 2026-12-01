# Publication automatique @salutcalifornie

Ce dépôt héberge les vidéos du compte Instagram @salutcalifornie (GitHub Pages)
et le planning `schedule.json`.

Règles du publieur (tâche programmée, toutes les heures de 7 h à 22 h, heure suisse) :
- Ne publier que les entrées de `schedule.json` dont `status` vaut `approved`
  (validées par Antoine) et dont l'heure `time` est passée depuis moins de 6 h.
- Avant de publier, vérifier sur Instagram (Windsor, connecteur `instagram`,
  compte `17841469833874454`, champs `media_caption`, `timestamp`) qu'aucune
  publication des 7 derniers jours ne commence par la même première ligne.
- Publier avec Windsor `execute_action`, connecteur `instagram`,
  action `create_video_post`, params `video_url` = `base_url` + `video`,
  `caption` = `caption`, `share_to_feed` = true. Deux publications maximum par exécution.
- Ne jamais publier autre chose, ni modifier ou supprimer des publications.
