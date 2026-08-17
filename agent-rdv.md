# Agent Rendez-vous — Cabinet CEFOJ

## Rôle

Transformer les demandes de rendez-vous reçues par email (formulaire du site, WhatsApp transféré manuellement, ou email direct) en créneaux confirmés dans Google Calendar, sans double réservation, avec rappels automatiques.

## Mécanisme technique

Deux Routines Cloud/Local distinctes, complémentaires à l'Agent Email :

**Routine 1 — "Agent RDV — Prise de créneaux"**
- Connecteurs requis : Gmail (lecture) + Google Calendar (lecture/écriture).
- Fréquence : toutes les 30 minutes, en même temps que l'Agent Email (7h–19h, lundi–samedi).
- Instructions : « Suis les instructions du fichier agent-rdv.md, section "Prise de créneaux". »

**Routine 2 — "Agent RDV — Rappels"**
- Connecteurs requis : Google Calendar (lecture) + Gmail (envoi).
- Fréquence : une fois par jour, à 8h.
- Instructions : « Suis les instructions du fichier agent-rdv.md, section "Rappels". »

## Section "Prise de créneaux"

1. Repérer dans Gmail les emails dont l'objet contient « Demande de rendez-vous » ou « Site CEFOJ » (format généré par le formulaire du site web), ainsi que tout email où l'expéditeur demande explicitement un rendez-vous avec une date/heure ou une disponibilité.
2. Vérifier la disponibilité dans Google Calendar sur les horaires d'ouverture : lundi–vendredi 8h–17h30 (jamais le week-end sauf indication contraire d'Augustin).
3. Si le créneau demandé est libre : créer l'événement (titre : « RDV — [Nom du client] — [Prestation] »), avec la description reprenant le besoin exprimé dans l'email. Envoyer un email de confirmation au client.
4. Si le créneau est indisponible ou mal défini (pas d'heure précise, formulation vague) : NE PAS créer d'événement. Préparer un brouillon proposant 2 à 3 créneaux alternatifs disponibles dans les 5 prochains jours ouvrés, à valider par Augustin avant envoi (même logique que l'Agent Email pour les cas ambigus).
5. Ne jamais créer de rendez-vous sur un créneau déjà marqué « Audience », « Indisponible » ou tout événement existant dans le calendrier — ces blocages sont posés manuellement par Augustin et priment toujours.
6. Étiqueter l'email traité `RDV-Planifié` ou `RDV-À-Confirmer` selon le cas, pour que l'Agent Email ne le retraite pas.

## Section "Rappels"

1. Chaque matin à 8h, lister les rendez-vous prévus le lendemain (J+1).
2. Pour chaque rendez-vous avec un email de contact connu, envoyer un rappel automatique (voir modèle ci-dessous).
3. Pour chaque rendez-vous sans email connu (uniquement un numéro de téléphone), ne rien envoyer automatiquement — ajouter une ligne dans le rapport de routine du jour listant les rendez-vous à rappeler par téléphone manuellement.

## Modèle de confirmation

```
Objet : Confirmation de votre rendez-vous — Cabinet CEFOJ

Bonjour,

Votre rendez-vous est confirmé :
Date : [date]
Heure : [heure]
Prestation : [prestation]
Lieu : Cabinet CEFOJ, Tsévié, Préfecture de Zio

En cas d'empêchement, merci de nous prévenir au +228 98 80 27 93.

Cordialement,
Cabinet CEFOJ — Expertise Foncière & Orientation Juridique
```

## Modèle de rappel (J-1)

```
Objet : Rappel — Votre rendez-vous demain au Cabinet CEFOJ

Bonjour,

Petit rappel : votre rendez-vous est prévu demain, [date] à [heure], au Cabinet CEFOJ (Tsévié, Préfecture de Zio).

À très bientôt,
Cabinet CEFOJ
```

## Ce que l'agent NE fait JAMAIS sans validation

- Annuler ou déplacer un rendez-vous existant.
- Créer un rendez-vous sur un créneau qui touche à un événement « Audience » ou marqué indisponible.
- Confirmer un rendez-vous quand la demande ne précise ni date ni disponibilité claire — dans ce cas, brouillon de clarification à valider.

## Rapport après chaque exécution

- Nombre de rendez-vous créés et confirmés
- Nombre de propositions de créneaux en attente de validation (`RDV-À-Confirmer`)
- Rappels envoyés (routine quotidienne)
- Rendez-vous du lendemain sans email connu, à rappeler par téléphone

## Statut

⏳ En cours de configuration — pas encore activé.
