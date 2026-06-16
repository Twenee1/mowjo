# Roadmap & Cahier des charges — Mow'Jo

> Ce fichier est mis à jour au fil des sessions. Il fait le lien entre les conversations : à chaque décision validée, on coche la case et on note le choix retenu.

## État d'avancement
**Phase actuelle : 1 — Brainstorming & Road Map**

---

## Phase 1 — Brainstorming & Road Map

### Identité visuelle
- [x] Logo / charte graphique : logo circulaire engrenage gris avec robot de tonte à l'intérieur, texte "Mow'Jo MOTTOCULTURE"
- [x] Couleurs principales : vert (couleur principale, dégradé vert lime → vert foncé/teal) + gris (accent "techno/mécanique")
- [x] Tagline : "redonnez le mojo à votre jardin"
- [x] Concept graphique : dualité lignes vertes (nature / tonte / écologie) + rouages gris (entretien mécanique) — à décliner en séparateurs, icônes, arrière-plans
- [ ] Inspirations / concurrents observés :

### Fonctionnalités indispensables
- [x] Formulaire de contact : formulaire simple (nom, email, message) avec mention "proposez une date de RDV pour un audit" + coordonnées (email + téléphone) affichées à côté
- [x] Zone géographique d'itinérance : triangle Chartres / Dreux / Rambouillet (Eure-et-Loir 28 + Yvelines 78)
- [x] Tarifs : "devis sur demande" (pas de grille publique)
- [x] Avis clients : pas de fiche Google Business Profile encore → à créer en Phase 3, intégration des avis Google à prévoir ensuite
- [x] Galerie photos : visuels libres de droits dans un premier temps, remplacés par photos réelles à venir
- [x] Vidéos : intégration via embed YouTube (pas d'hébergement direct), chaîne YouTube à créer

### Priorité des services (ordre validé)
1. Vente, installation et entretien de robots de tonte
2. Réparation et entretien hivernal de matériel de motoculture de plaisance (batterie et thermique — pas forcément des robots)

### SEO local
- [x] Zone de chalandise : Chartres, Dreux, Rambouillet + communes alentours (28 + 78)
- [ ] Fiche Google Business Profile prévue
- [ ] Balisage schema.org `LocalBusiness` à intégrer
- [ ] Cohérence des infos (nom / adresse / téléphone) sur le web

### Stack technique
- [x] Choix retenu : HTML/CSS/JS pur
- [x] Justification : site vitrine simple, faible trafic, maîtrise totale, compatible tout hébergeur

### Hébergement & domaine
- [x] Hébergeur pressenti : o2switch ou Infomaniak (pack tout-en-un domaine + hébergement + email)
- [x] Nom de domaine visé : mowjo.fr (disponibilité à vérifier à la souscription)
- [x] Email pro souhaité : @mowjo.fr (ex: contact@mowjo.fr)

### Budget / Délai
- [x] Budget envisagé : domaine ~15-30€/an + hébergement ~5-7€/mois (tout inclus email)
- [x] Délai souhaité : mise en ligne pour septembre 2026

---

## Phase 2 — Architecture & Codage (VS Code)

### Structure du site (one-pager validé)
- [ ] **#accueil** — hero : logo, tagline, bouton ancre vers #contact
- [ ] **#services** — 3 services dans l'ordre de priorité, icônes rouages/nature
- [ ] **#zone** — zone d'intervention Chartres / Dreux / Rambouillet
- [ ] **#galerie** — photos (libres de droits en attendant les vraies) + vidéos YouTube embed
- [ ] **#contact** — formulaire (nom, email, message + mention RDV audit) + email + téléphone

### Technique
- [x] Structure des dossiers définie
- [x] Fichiers créés : index.html, style.css, script.js, assets/images/
- [x] Composants/sections codés :
  - [x] Navbar fixe (logo + slogan + menu hamburger mobile)
  - [x] Hero (fond vert dégradé, logo, tagline, bouton contact)
  - [x] Services (2 cartes avec icônes Font Awesome, survol animé)
  - [x] Zone d'intervention (liste communes + badges dép. + carte Google Maps)
  - [x] Galerie (grille 6 photos + placeholder vidéo YouTube)
  - [x] Contact (formulaire + coordonnées — envoi à brancher en Phase 3)
  - [x] Footer

### À finaliser avant Phase 3
- [ ] Remplacer le numéro de téléphone (actuellement XX XX XX XX XX)
- [ ] Remplacer les photos placeholder par les vraies photos
- [ ] Ajouter les vidéos YouTube quand disponibles
- [ ] Brancher le formulaire de contact (PHP ou Formspree)

---

## Phase 3 — Déploiement & Mise en ligne
- [ ] Hébergement configuré
- [ ] Nom de domaine lié
- [ ] Site testé responsive (mobile / tablette / desktop)
- [ ] SEO local finalisé (Google Business Profile, schema.org, NAP cohérent)

---

## Journal des décisions validées
*(à compléter au fil de l'avancement — date + décision)*
- 2026-06-16 : Identité visuelle validée (logo, couleurs vert+gris, tagline, concept lignes/rouages)
- 2026-06-16 : Services validés (2 services : 1. robots de tonte vente/install/entretien ; 2. réparation & entretien hivernal motoculture de plaisance batterie+thermique)
- 2026-06-16 : Zone géographique validée (triangle Chartres / Dreux / Rambouillet, dép. 28 + 78)
- 2026-06-16 : Hébergement validé (o2switch ou Infomaniak, pack tout-en-un, domaine mowjo.fr + email @mowjo.fr)
- 2026-06-16 : Stack technique validée (HTML/CSS/JS pur), délai septembre 2026
