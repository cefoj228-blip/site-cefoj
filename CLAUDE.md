# Site web — Cabinet CEFOJ

## Le cabinet

CEFOJ = Cabinet d'Expertise Foncière et d'Orientation Juridique.
Basé à Tsévié, Préfecture de Zio, Région Maritime, Togo.
Dirigé par Augustin GUEBOAMAME Koumah Yendougou, Juriste-Politiste (Juriste-Conseil au Cabinet, Conseiller Juridique de la Préfecture de Zio).

Slogan officiel : « Vous donner ce que vous méritez ! »

**Coordonnées**
- Téléphones : +228 98 80 27 93 · +228 92 42 22 01 · +228 92 92 41 97 (Gérant)
- Email : cefoj228@gmail.com
- Zone d'intervention : tout le territoire togolais et, selon les dossiers, la sous-région (siège à Tsévié, Région Maritime)

**Réseaux sociaux**
- LinkedIn (actif) : https://www.linkedin.com/company/cabinet-cefoj/
- Facebook : pas encore de lien fourni — icône désactivée ("Bientôt") dans le footer, ne pas inventer d'URL.
- TikTok : pas encore de lien fourni — icône désactivée ("Bientôt") dans le footer, ne pas inventer d'identifiant.
- Dès que le client fournit ces liens, remplacer les `<span class="pending">` correspondants par des `<a href="...">` dans `cefoj-site.html`.

## Les 9 prestations (ne pas inventer, ne pas reformuler le fond)

1. Achat sécurisé de terrain
2. Immatriculation foncière
3. Expertise topographique
4. Rédaction d'actes
5. Consultation juridique
6. Audit juridique et sociale
7. Représentation devant les tribunaux
8. Émission d'avis et conseils juridiques
9. Évaluation foncière et immobilière

## TerraCert (application mobile)

- Application mobile du cabinet, **en développement, pas encore de fichier .apk/.exe ni de lien de store**.
- Objectif prévu : suivi de dossier d'immatriculation, vérification préliminaire de parcelle, prise de RDV, notifications.
- Sur le site : garder les boutons de téléchargement **désactivés** ("bientôt") tant qu'aucun lien réel n'est fourni. Ne jamais inventer un lien de téléchargement.
- Dès qu'un lien Play Store / App Store / APK existe, l'indiquer ici et activer les boutons correspondants dans `cefoj-site.html`.

## Identité visuelle (déjà choisie, à respecter)

- **Couleurs** : encre `#18130F` / `#2A231C`, papier `#FAF6EF` / `#F0E9DA`, ambre `#EF8F1E` / `#C96E12`, bronze `#B9832F`, ligne `#DFD4BC`.
- **Typographies** : Fraunces (titres, serif), IBM Plex Sans (texte courant), IBM Plex Mono (labels, références type "TF·01").
- **Signature graphique** : les prestations sont numérotées comme des références de titre foncier (TF/OJ/RT · 0X) — ne pas remplacer par un style générique 01/02/03.
- Logo officiel du cabinet : fichier fourni par le client, actuellement intégré en base64 dans le HTML.

## État actuel du projet

- `cefoj-site.html` : prototype une-page autonome (HTML/CSS/JS, aucune dépendance de build), généré par Claude sur claude.ai.
- Structure inspirée (organisation, pas design visuel) du site du Cabinet d'Avocats Ali NEYA (cabinetneya.com) : section Cabinet/Valeurs/Informations légales, Prestations, Actualités (état vide honnête), Contact — au lieu d'un site à une seule longue section.
- Sections dans l'ordre : Nav (avec menu burger fonctionnel en mobile) → Hero → Cabinet/Mission → Valeurs + carte légale (RCCM, NIF, régime fiscal, CNSS — données réelles issues de la carte CFE du cabinet) → Prestations → TerraCert → Actualités (placeholder "en préparation", pas de faux articles) → Formulaire RDV/devis → Contact → Footer.
- Informations légales affichées (vérifiées sur la Carte Unique de Création d'Entreprise) : RCCM TG-LFW-01-2022-B12-00876, NIF 1001801003, Régime fiscal réel avec TVA, CNSS 155028, forme juridique SARL, création 2022.
- Ne pas ajouter de section "Équipe" avec des noms de collaborateurs sans confirmation explicite du client — la carte CFE mentionne un "Responsable" et un "Directeur" dont les rôles n'ont pas été confirmés par le client.
- Le formulaire de RDV est connecté à **Formspree** (endpoint `https://formspree.io/f/xgawndrb`, compte du client) : soumission en AJAX (fetch), un seul bouton "Envoyer la demande", réponse transmise par email au cabinet. Un champ honeypot (`_gotcha`) filtre les soumissions de bots. Les boutons WhatsApp/mailto de secours ont été retirés du formulaire (le bouton WhatsApp flottant du site reste disponible pour le contact spontané).
- Le formulaire d'alerte TerraCert (email) est encore un placeholder JS non connecté — ne fait qu'afficher un message de confirmation, n'envoie rien réellement. Candidat pour une future connexion Formspree/EmailJS.

## Prochaines étapes possibles (à faire seulement si demandé)

- Éclater en site multipage ou garder en une page selon préférence du client.
- Connecter l'alerte TerraCert à un vrai service (ex. Formspree, EmailJS).
- Préparer le déploiement (Netlify, Vercel, ou hébergeur togolais) et le nom de domaine.
- Activer les boutons de téléchargement TerraCert dès qu'un lien réel existe.
- Ajouter une section Équipe / Références clients si le client le souhaite.

## Agents Claude (automatisation)

Le cabinet met en place des agents autonomes via les **Routines Cloud de Claude Code Desktop** (pas des subagents classiques — voir chaque fichier `agent-*.md` pour le détail technique). Fichiers de spécification, un par agent :

- `agent-email.md` — tri et traitement de la boîte cefoj228@gmail.com. **Statut : configuré (routine Local), en test.**
- `agent-rdv.md` — gestion du calendrier et des rendez-vous (2 routines : prise de créneaux + rappels J-1). **Statut : à configurer dans Claude Code Desktop.**
- `agent-marketing.md` — contenu réseaux sociaux hebdomadaire, mode brouillon+validation (LinkedIn actif ; Facebook/TikTok en attente de liens). **Statut : à configurer dans Claude Code Desktop.**
- Agents suggérés mais pas encore spécifiés : veille juridique togolaise (alimenterait la section Actualités du site), rapport hebdomadaire d'activité vers Augustin.

**Règle transversale d'autonomie** : autonomie complète sur les tâches administratives (accusés de réception, confirmations, rappels). Validation humaine obligatoire avant tout envoi engageant le cabinet sur le fond (avis juridique, document, devis, relance client) — l'agent prépare un brouillon, ne l'envoie jamais seul. Ce curseur est ajustable par le client à tout moment.

## Règles de contenu

- Ne jamais inventer de coordonnées, de liens, de témoignages clients ou de chiffres qui ne sont pas fournis par le client.
- Rester dans un registre professionnel, sobre, en français.
- Toujours demander confirmation avant de publier des informations sensibles (noms de clients du cabinet, détails de dossiers en cours).
