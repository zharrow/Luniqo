# Migration de la v1 vers la v2 : ce qui reste à faire

> Inventaire du 2026-12-08 `[RÉEL]`, fait par lecture du code, sans exécution :
> pages de la v1 (`app/`), services (`lib/services/`), routes de l'API v2
> (`api/app/*/router.py`), écrans du front v2 (`front/src/`), table de navigation
> (`front/src/features/shell/navigation.ts`) et tickets Jira du projet `LUN`, lus
> le même jour. Les priorités et l'ordre des lots sont des **propositions de
> l'assistant, à valider par Florent**. Document rédigé par l'assistant
> (LUN-165).

**Décision de Florent du 2026-12-08 `[RÉEL]` : tous les modules de la v1 sont
indispensables.** Aucun n'est abandonné ni réduit, le temps de tout faire est
prévu. La bascule vers la v2 se fera en une fois, quand **chaque** module de la
section 3 aura été porté ([ADR-002](../../M2/decisions/ADR-002-front-v2.md)).
Cette décision remplace la formule « les autres modules suivent s'il reste du
temps » d'[ADR-001](../../M2/decisions/ADR-001-reecriture-backend.md) (amendée
le même jour) et d'AGENTS.md.

La v1 est gelée : seuls les correctifs de sécurité y entrent. Ce document liste
ce qui manque pour la bascule, dans quel ordre et ce qu'il faut décider avant.

**C'est la liste de suivi de la migration.** Chaque ticket terminé la met à jour
dans sa propre PR : le module passe en section 1 quand ses écrans et son API
sont faits, sinon sa ligne est corrigée là où elle se trouve.

## En chiffres

| | v1 | v2 |
|---|---|---|
| Pages ou écrans | 141 pages Next.js | 17 fichiers de routes, les modules manquants affichent une page « bientôt » |
| Accès aux données | 54 services, 120 tables lues dans le navigateur | 88 routes d'API, 24 tables |

Le nombre de lignes des services v1 donne un ordre de grandeur de la taille de
chaque module. Ce n'est pas une estimation de charge : la v1 n'a ni tests ni
règles côté serveur, et la v2 doit écrire les deux.

## 1. Déjà migré (API et écrans)

| Module | Tickets |
|---|---|
| Connexion, second facteur (TOTP), codes de secours | LUN-61, LUN-75 |
| Tablettes de la crèche, PIN des employés | LUN-87, LUN-88, LUN-119 |
| Pointage des enfants sur la tablette | LUN-89 |
| Présences du jour, historique, export CSV, corrections | LUN-91, LUN-92, LUN-93, LUN-120, LUN-121, LUN-122 |
| Transmissions de la journée | LUN-146 |
| « À traiter » sur l'accueil, mise en route d'une crèche | LUN-152, LUN-128 |

## 2. API faite, écrans manquants

Ces écrans ont tous leur ticket dans Jira.

| Module | Écrans à faire | Reste côté API |
|---|---|---|
| Ménage : pièces, tâches, coches sur la tablette, historique | LUN-101, LUN-103, LUN-105 | — |
| Crèches : création, modification, fermeture | LUN-83 | — |
| Personnel par crèche : accès, déblocage du PIN | LUN-85 | Recherche d'un employé (LUN-86) |
| Familles, enfants, responsables, autorisations | LUN-94, LUN-95 | Recherche d'un enfant (LUN-96) |
| Portail des parents : invitation, enfants, présences | LUN-97, LUN-98 | Invitation par e-mail (LUN-99) |
| Passkeys | LUN-80, LUN-81 | — |
| Pointage groupé d'une fratrie | — | LUN-90 |

## 3. Encore uniquement dans la v1

Chaque bloc a son épic Jira, créé le 2026-12-08 (LUN-156 à LUN-164, voir la
section 8). Tous sont indispensables à la bascule.

### 3.1 Fondations, nécessaires à plusieurs modules

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **Inscription d'une entreprise et abonnement** | Assistant `/setup` (entreprise et première crèche), abonnement Stripe, modules payants activés par crèche (`stripe`, `stripe-webhook`, `modules`, routes `api/stripe/*`). En v2, une entreprise et sa direction ne sont créées que par le seed | 5 pages, 1 697 lignes | LUN-156 |
| **Envoi d'e-mails** | Resend (`email`). En v2, les invitations ne sont qu'un lien à copier | 157 lignes | LUN-59 (épic LUN-35) |
| **Stockage de fichiers et PDF** | Bucket Supabase `documents` (`storage`), export PDF avec jsPDF (`pdf-export`). Utilisés par les documents des enfants, du personnel, de l'HACCP, du portail, ainsi que par les factures et attestations | 1 452 lignes | LUN-157 |

### 3.2 Enfants et accueil

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **Santé de l'enfant** | Allergies, régimes, PAI, vaccinations, médecin (`allergies-dietary`, tables `child_health`, `child_allergy`, `child_diet`, `child_vaccination`, `pai_document`, `child_doctor`) | 452 lignes, plus une partie de `child` (851) | LUN-159 ; analyse RGPD et HDS : LUN-57. Son statut Jira est « Intégré », mais aucun module de santé n'existe dans le code : à vérifier |
| **Dossier complet de l'enfant** | Photo, contacts d'urgence, documents (`child_photo`, `child_emergency_contact`, `child_document`). La v2 ne garde que l'identité, le statut et les dates | partie de `child` | LUN-159 |
| **Planning d'accueil et absences des enfants** | Jours et heures prévus, absences (`child_planned_schedule`, `absence`). La v2 ne connaît que le statut « peut venir » | partie de `attendance` (589) | LUN-160 |
| **Inscriptions** | Candidatures, admissions, liste d'attente (`application`, `admission`, `waiting-list`) | 9 pages, 1 329 lignes | LUN-160 |
| **Sections** | Groupes d'enfants (`section`) | 360 lignes | LUN-160 |

### 3.3 Cuisine

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **HACCP et traçabilité alimentaire** | Températures, repas et menus, biberons, produits et lots (OpenFoodFacts), fournisseurs, équipements, non-conformités, documents ; repas et températures sur la tablette ; allergènes d'un repas (`haccp`, `openfoodfacts`) | 13 pages, 1 942 lignes | LUN-158 |

C'est le deuxième besoin réel de Bee a Baby, après le ménage (voir AGENTS.md).

### 3.4 Argent

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **Contrats et tarifs** | Contrats, avenants, plannings contractuels, résiliation, grilles tarifaires par tranche de revenus (`contract`, `rate-grid`) | 9 pages, 1 132 lignes | LUN-161 |
| **Facturation et comptabilité** | Factures, périodes, avoirs, paiements, relances, grand livre, exports comptables, attestations fiscales, documents CAF (`invoicing`, `billing-period`, `credit-note`, `payment`, `debt-collection`, `ledger`, `accounting-export`, `tax-certificate`, `caf-document`) | 18 pages, 5 096 lignes | LUN-161 |

C'est le plus gros bloc de la v1.

### 3.5 Personnel

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **RH et planning des équipes** | Qualifications, documents, autorisations ; horaires, absences et congés, disponibilités, affectations ; accès par pièce (`staff-hr`, `staff-planning`, `employee_room_access`) | 10 pages, 1 419 lignes | LUN-162 |
| **Conformité** | Taux d'encadrement, rapports réglementaires (`compliance`) | 3 pages, 633 lignes | LUN-162 |

### 3.6 Vie de la crèche et familles

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **Journal de la journée** | Repas, siestes, changes (`daily-logs`), observations, activités | 1 657 lignes | LUN-163 |
| **Fil d'actualité des parents** | Publications, commentaires des parents (`timeline`) | 588 lignes | LUN-163 |
| **Messagerie et documents du portail** | Messages parents ↔ crèche, conversation de support, partage de documents avec accusé de lecture (`parent-messaging`, `messaging`, `parent-documents`, `parent-portal`). La messagerie repose sur le temps réel de Supabase | 9 pages, 2 403 lignes | LUN-163 |

### 3.7 Pilotage et plateforme

| Bloc | Dans la v1 | Taille v1 | Épic Jira |
|---|---|---|---|
| **Statistiques et tableaux de bord** | Statistiques des enfants, finances, HACCP, parents et personnel ; 18 fonctions SQL de calcul ; widgets ; rapports personnalisés (`analytics`, `metrics`, `dashboard`, `reports`) | 10 pages, 3 105 lignes | LUN-164 |
| **Espace éditeur** | Entreprises, permissions de modules, annonces (popups), métriques de la plateforme (`developer/*`, `popup-events`) | 5 pages, 480 lignes plus `modules` | LUN-164 ; routes d'administration : LUN-56 |
| **Modèles de démarrage** | Pièces, sections et tâches proposées à la création d'une crèche (`starter-templates`) | 410 lignes | LUN-164 |

### 3.8 Remplacé, rien à porter

Le ménage de la v1 (`sessions`, `rooms`, `tasks`, `assigned-tasks`,
`task-categories`, `calendar`) est remplacé par le module `cleaning` de la v2,
dont le modèle diffère : pas de sessions, une coche par tâche et par jour.

## 4. Pour la bascule elle-même

| Besoin | Tickets |
|---|---|
| VPS, domaine et HTTPS (nécessaires aux passkeys) | LUN-109 |
| Images publiées et taguées, déploiement de `staging` et de `main` | LUN-110, LUN-73 |
| Retour arrière par tag, démontré | LUN-111 |
| Purge RGPD planifiée chaque jour sur le VPS | LUN-54 |
| Supervision, sondes, alertes, sauvegardes PostgreSQL | aucun |
| `SESSION_COOKIE_SECURE` transmis par le compose (Safari en local) | aucun |
| Arrêt du front v1 sur Vercel et de Supabase Cloud | aucun |

**Reprise des données** : la base v1 ne contient pas de données réelles
(confirmé le 2026-10-08). Aucune reprise n'est donc prévue, à condition que cela
reste vrai d'ici la bascule.

## 5. Dépendances

Une flèche se lit « doit exister avant ».

```mermaid
flowchart LR
  stockage["Stockage et PDF"] --> dossier["Dossier complet de l'enfant"]
  stockage --> rh["RH et planning"]
  stockage --> haccp["HACCP"]
  stockage --> portail["Messagerie et documents du portail"]
  stockage --> factu["Facturation"]
  hds{{"Décision HDS"}} --> sante["Santé de l'enfant"]
  sante --> haccp
  mails["E-mails"] --> portail
  mails --> factu
  inscr["Inscriptions"] --> contrats["Contrats et tarifs"]
  planning["Planning d'accueil"] --> contrats
  contrats --> factu
  sections["Sections"] --> journal["Journal de la journée"]
  rh --> conf["Conformité"]
  sections --> conf
  factu --> stats["Statistiques"]
  haccp --> stats
  conf --> stats
  setup["Inscription d'entreprise et abonnement"] --> vente(("Mise en vente"))
```

Exemples : les allergènes d'un repas (HACCP) lisent les allergies des enfants ;
une facture se calcule à partir du contrat, qui dépend du planning d'accueil ;
le taux d'encadrement compare les présences aux qualifications du personnel.

## 6. Décisions

**Tranchée le 2026-12-08 (Florent `[RÉEL]`) : périmètre de la bascule.** Tous
les modules de la section 3 sont indispensables, y compris ceux qui pouvaient
sembler secondaires (widgets du tableau de bord, rapports personnalisés,
annonces de l'éditeur, modèles de démarrage). Aucun n'est abandonné ni réduit.
Les décisions qui restent portent sur la **manière** de porter un module, jamais
sur sa présence.

Encore à prendre :

1. **Hébergement des données de santé (HDS)**, qui conditionne la santé, les PAI
   et les allergènes de l'HACCP (LUN-57). Le module sera porté dans tous les cas ;
   la décision fixe l'hébergeur et les mesures de protection.
2. **Transmissions et journal de la journée.** Le journal de la v1 (repas,
   siestes, changes) sera porté : l'ajouter aux transmissions de la v2 (LUN-146)
   ou en faire un journal structuré à part ?
3. **Offres de l'abonnement.** L'activation des modules payants par crèche est
   portée ; reste à fixer les offres et leurs prix.
4. **Temps réel de la messagerie.** Supabase Realtime disparaît : choisir entre
   rafraîchissement régulier, Server-Sent Events et WebSocket.
5. **Stockage des fichiers.** Disque du VPS ou service compatible S3, chiffrement,
   durée de conservation.

## 7. Ordre proposé

Proposition de l'assistant, à valider.

| Lot | Contenu | Pourquoi à ce rang |
|---|---|---|
| 1 | Écrans manquants du MVP (section 2), e-mails (LUN-59), VPS et déploiement (section 4) | L'API est déjà faite ; le VPS est nécessaire aux passkeys et à toute recette |
| 2 | Inscription d'entreprise, stockage et PDF, décision HDS | Fondations dont dépendent presque tous les blocs suivants |
| 3 | HACCP et traçabilité alimentaire, avec les allergies si la décision HDS le permet | Deuxième besoin réel de la crèche, et action principale de la [fiche projet](../produit/FICHE-PROJET.md) |
| 4 | Dossier complet de l'enfant, sections, planning d'accueil | Prérequis des contrats et de la vie de la crèche |
| 5 | Inscriptions, contrats et tarifs, facturation | Le plus gros bloc, qui dépend du lot 4 |
| 6 | RH et planning des équipes, conformité | Dépend du stockage et des sections |
| 7 | Journal de la journée, fil d'actualité, messagerie et documents du portail | Dépend des décisions 2 et 4 |
| 8 | Statistiques, espace éditeur, modèles de démarrage | Lisent les données de tous les autres modules |

## 8. Épics Jira

Les épics LUN-32 à LUN-38 couvrent le MVP. Les 9 épics suivants, créés par
l'assistant le 2026-12-08 à la demande de Florent, couvrent tout le reste de la
v1. Ils sont tous « À faire », étiquetés `bc02`, et rappellent dans leur
description que la bascule les attend tous.

| Épic | Blocs (section 3) | Lot |
|---|---|---|
| LUN-156 Inscription d'une entreprise et abonnement | 3.1 | 2 |
| LUN-157 Stockage de fichiers, documents et PDF | 3.1 | 2 |
| LUN-158 Cuisine : HACCP et traçabilité alimentaire | 3.3 | 3 |
| LUN-159 Santé et dossier complet de l'enfant | 3.2 | 3 et 4 |
| LUN-160 Accueil des enfants : inscriptions, planning d'accueil et sections | 3.2 | 4 et 5 |
| LUN-161 Contrats et facturation | 3.4 | 5 |
| LUN-162 Personnel : RH, planning des équipes et conformité | 3.5 | 6 |
| LUN-163 Vie de la crèche et portail des parents | 3.6 | 7 |
| LUN-164 Statistiques et plateforme | 3.7 | 8 |

Les stories déjà existantes restent dans leur épic d'origine : e-mails (LUN-59)
et santé (LUN-57) dans LUN-35, routes de l'éditeur (LUN-56) dans LUN-33. Les
stories de chaque nouvel épic restent à écrire, en partant des pages et services
v1 cités en section 3.
