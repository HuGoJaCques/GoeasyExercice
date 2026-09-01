# Changelog

Toutes les __évolutions notables du projet__ doivent être consignées dans ce document en suivant ces consignes (cf. <https://keepachangelog.com/fr/>) :

- Conservez une section `Unreleased` en haut du fichier afin de lister tous les changements qui n'ont pas encore été publiés.
- Créer une nouvelle section dans le fichier `CHANGELOG.md` pour chaque version du projet. La version la plus récente se situe en haut du fichier.
- La date et l'auteur de chaque version doivent être indiqués.
- Regrouper les évolutions par type, dans cet ordre :
  - `Added` pour les nouvelles fonctionnalités.
  - `Changed` pour les modifications effectuées sur les fonctionnalités préexistantes.
  - `Deprecated` pour les fonctionnalités prochainement supprimées.
  - `Removed` pour les fonctionnalités supprimées.
  - `Fixed` pour les corrections de bugs et de vulnérabilités.
  - `Security` pour les vulnérabilités détectées.

---

## Unreleased


### Added



### Changed


### Fixed

- `backend/src/routes/activitiesRoutes.ts` : ajout d'un contrôle d'autorisation sur les routes d'administration des activités afin de restreindre leur accès aux utilisateurs ayant le rôle `ADMIN`.

- `backend/src/domain/services/BookingService.ts` : ajout d'un contrôle du propriétaire lors de l'annulation d'une réservation afin d'empêcher un utilisateur d'annuler la réservation d'un autre utilisateur.

- `backend/src/domain/services/ActivityService.ts` : remplacement de la requête SQL construite manuellement par une requête paramétrée avec TypeORM.

- `backend/src/backoffice/views/admin/activities.ejs` : modification de l'affichage du titre des activités afin d'échapper les caractères HTML.

- `backend/src/backoffice/views/admin/bookings.ejs` : modification de l'affichage du nom des clients afin d'échapper les caractères HTML.

### Removed


### Security

- Correction d'un défaut de contrôle d'accès permettant à un utilisateur authentifié avec le rôle `TOURIST` d'accéder à des opérations réservées aux administrateurs.

- Correction d'un défaut de contrôle d'accès permettant à un utilisateur authentifié d'annuler la réservation d'un autre utilisateur.

- Correction d'une vulnérabilité d'injection SQL dans la recherche d'activités.

- Correction d'une vulnérabilité XSS dans le back-office permettant l'interprétation de contenu HTML provenant de données utilisateur.