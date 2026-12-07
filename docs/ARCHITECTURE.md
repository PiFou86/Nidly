# Nidly — Architecture

> Proposition, à valider. Elle s'appuie sur le plan fonctionnel (`docs/PLAN.md`, PR #1) :
> backend .NET 10, frontend React + TypeScript, PostgreSQL recommandé, sécurité maximale.
>
> Dernière mise à jour : 2026-12-07

---

## 1. En bref

- **Quatre couches** : présentation, application, domaine, infrastructure.
- **Les dépendances vont vers le domaine.** Le domaine ne dépend de rien; l'infrastructure implémente des interfaces définies par l'application.
- **Un monolithe modulaire** : une seule API déployée, découpée à l'intérieur par fonctionnalité (F1 à F8 du plan). Pas de microservices.
- **Deux points d'entrée** dans la couche présentation : l'API web (`Nidly.Api`) et un processus de tâches de fond (`Nidly.Worker`) qui traite les médias à part, avec le moins de droits possible.
- **L'autorisation se décide dans la couche application**, à partir d'une matrice de permissions écrite une seule fois dans le code, puis renforcée par la base de données (Row-Level Security). Toute requête est **refusée par défaut**.
- **Chaque public a ses propres modèles de lecture** : un parent ne reçoit jamais un objet qui pourrait contenir une note au dossier ou les coordonnées d'un autre tuteur.
- **Des tests d'architecture** font échouer la CI si une couche viole les règles de dépendance.

---

## 2. Les quatre couches

```mermaid
flowchart TB
    subgraph P["Présentation"]
        WEB["web/ (React + TypeScript, PWA)"]
        API["Nidly.Api (REST, SignalR)"]
        WRK["Nidly.Worker (tâches de fond)"]
    end
    subgraph A["Application"]
        APP["Nidly.Application<br/>cas d'utilisation, autorisation,<br/>validation, ports"]
    end
    subgraph D["Domaine"]
        DOM["Nidly.Domain<br/>entités, règles métier, événements"]
    end
    subgraph I["Infrastructure"]
        INF["Nidly.Infrastructure<br/>EF Core / PostgreSQL, stockage,<br/>ClamAV, courriel, identité"]
    end
    WEB -- "HTTPS (client généré OpenAPI)" --> API
    API --> APP
    WRK --> APP
    APP --> DOM
    INF -- "implémente les ports" --> APP
    INF --> DOM
```

| Couche | Rôle | Contient | Ne contient jamais |
|---|---|---|---|
| **Présentation** | Parler au monde extérieur : HTTP, temps réel, tâches planifiées, interface. | Points de terminaison REST, hubs SignalR, authentification HTTP, limitation de débit, en-têtes de sécurité, OpenAPI, application React. | Règles métier, requêtes à la base, décisions d'autorisation fines. |
| **Application** | Orchestrer les cas d'utilisation (« pointer l'arrivée d'un enfant », « publier une photo de groupe »). | Services et gestionnaires de cas d'utilisation, autorisation, validation des entrées, modèles de lecture (DTO), interfaces vers l'extérieur (« ports »), audit. | Code EF Core, SQL, appels HTTP, détails de stockage. |
| **Domaine** | Le métier de la garderie et ses règles. | Entités, objets-valeurs, agrégats, invariants, événements de domaine, erreurs métier. | Aucune dépendance externe (pas d'EF, pas d'ASP.NET, pas de journalisation). |
| **Infrastructure** | Brancher l'application sur les services réels. | `DbContext`, configurations et migrations EF Core, dépôts, requêtes de lecture, stockage objet, antivirus, courriel, notifications, identité, file de tâches. | Règles métier. |

### 2.1 Règles de dépendance

| Projet | Peut référencer |
|---|---|
| `Nidly.Domain` | rien (seulement la bibliothèque standard .NET) |
| `Nidly.Application` | `Nidly.Domain` |
| `Nidly.Infrastructure` | `Nidly.Application`, `Nidly.Domain` |
| `Nidly.Api`, `Nidly.Worker` | `Nidly.Application`; `Nidly.Infrastructure` **seulement** dans `Program.cs` pour l'injection de dépendances (racine de composition) |

Ces règles sont vérifiées par des **tests d'architecture** (ArchUnitNET ou NetArchTest), qui vérifient aussi que :

- les types de `Nidly.Domain` n'utilisent ni EF Core, ni ASP.NET Core, ni `System.Net.Http`;
- aucun point de terminaison n'utilise directement un `DbContext` ou un dépôt;
- toute requête de l'application déclare une permission (section 4);
- aucun modèle de lecture destiné aux parents ne référence `NoteDossier` ni les coordonnées d'un tuteur.

---

## 3. Structure de la solution

```text
Nidly/
├── Nidly.slnx
├── Directory.Build.props        # .NET 10, nullable, analyseurs stricts, TreatWarningsAsErrors
├── Directory.Packages.props     # versions centralisées des paquets NuGet
├── .editorconfig
├── src/
│   ├── Nidly.Domain/
│   │   ├── Commun/              # Entite, ObjetValeur, EvenementDomaine, Resultat, Identifiants typés
│   │   ├── Structure/           # F1 : Organisation, Installation, Groupe, GroupeEphemere, Membre du personnel
│   │   ├── Enfants/             # F1-F2 : Enfant, Tuteur, LienTuteur, Allergie, Consentement
│   │   ├── Presences/           # F3 : Prevision, Presence, JourneeValidee
│   │   ├── Journal/             # F4 : Critere, Observation, MotDuPersonnel
│   │   ├── Messagerie/          # F5 : Conversation, Message, Destinataire, Annonce
│   │   ├── Medias/              # F6 : Media, DiffusionGroupe, EtatAnalyse
│   │   ├── Incidents/           # F7
│   │   └── NotesDossier/        # F8 : agrégat séparé, jamais lié aux modèles parents
│   ├── Nidly.Application/
│   │   ├── Commun/
│   │   │   ├── Autorisation/    # Permission, MatricePermissions, IPorteeResolver, décorateur d'autorisation
│   │   │   ├── Validation/      # décorateur de validation
│   │   │   ├── Audit/           # décorateur d'audit (consultations et modifications)
│   │   │   └── Ports/           # IHorloge, IUtilisateurCourant, IStockageFichiers, IAntivirus, IEnvoiCourriel…
│   │   ├── Presences/           # PointerArrivee, ValiderJournee, ConsulterTableauGroupe…
│   │   ├── Journal/
│   │   ├── Messagerie/
│   │   ├── Medias/
│   │   └── …                    # un dossier par fonctionnalité, même découpage que le domaine
│   ├── Nidly.Infrastructure/
│   │   ├── Persistance/         # NidlyDbContext, configurations, migrations, intercepteurs (locataire, audit)
│   │   ├── Lectures/            # implémentations des requêtes de lecture (projections EF)
│   │   ├── Stockage/            # Azure Blob ou S3 compatible, liens signés temporaires
│   │   ├── Antivirus/           # client ClamAV
│   │   ├── Medias/              # réencodage d'images et de vidéos, retrait des métadonnées
│   │   ├── Courriel/
│   │   ├── Identite/            # ASP.NET Core Identity, clés passkeys, 2FA
│   │   └── Taches/              # boîte d'envoi (outbox), planification
│   ├── Nidly.Api/               # présentation HTTP
│   │   ├── Points/              # groupes de points de terminaison par fonctionnalité
│   │   ├── Hubs/                # SignalR (présences, messagerie)
│   │   ├── Securite/            # CSP, HSTS, anti-CSRF, limitation de débit
│   │   └── Program.cs           # racine de composition
│   ├── Nidly.Worker/            # présentation « tâches de fond » : analyse, réencodage, purge, notifications
│   ├── Nidly.AppHost/           # .NET Aspire : lance API, Worker, PostgreSQL, stockage, ClamAV en local
│   └── Nidly.ServiceDefaults/   # télémétrie, vérifications de santé, résilience
├── web/                         # React + TypeScript (Vite), PWA
│   └── src/
│       ├── api/                 # client généré depuis OpenAPI (ne pas modifier à la main)
│       ├── features/            # presences/, journal/, messagerie/, medias/… (même découpage)
│       ├── roles/               # coquilles par rôle : educatrice (tablette), parent (téléphone), direction
│       └── commun/              # composants accessibles, mise en page, i18n
└── tests/
    ├── Nidly.Domain.Tests/
    ├── Nidly.Application.Tests/
    ├── Nidly.Infrastructure.Tests/   # Testcontainers : PostgreSQL, stockage, ClamAV
    ├── Nidly.Api.Tests/              # WebApplicationFactory, matrice de permissions par HTTP
    ├── Nidly.Architecture.Tests/
    └── e2e/                          # Playwright, un parcours par rôle
```

Les noms de code sont en **français** pour coller au vocabulaire du plan (groupe d'attache, mot du personnel, note au dossier). Les termes techniques de .NET gardent leur nom anglais (`DbContext`, `Program`).

---

## 4. Autorisation : où et comment

C'est le point le plus sensible du projet (données d'enfants, santé, garde partagée). L'autorisation est vérifiée **à plusieurs niveaux**, chacun avec un rôle précis.

| Niveau | Ce qu'il vérifie |
|---|---|
| **Présentation** | L'utilisateur est authentifié; jeton anti-CSRF valide; limitation de débit; taille maximale des requêtes. Rien de plus fin. |
| **Application** (décision principale) | La **permission** (l'action de la matrice, ex. `Journal.Saisir`) et la **portée** (cet enfant fait-il partie des groupes de cette éducatrice? ce tuteur est-il lié à cet enfant?). |
| **Domaine** | Les règles qui ne dépendent pas de l'utilisateur : une note au dossier ne se supprime pas, une journée validée ne se modifie que par une correction tracée. |
| **Infrastructure** (défense en profondeur) | **Row-Level Security** PostgreSQL sur `organisation_id` : même avec un bogue dans le code, une requête ne peut pas lire une autre organisation. Filtres globaux EF Core en plus. |

### 4.1 La matrice comme code

La matrice de la section 3.3 du plan devient **une seule source de vérité** dans `Nidly.Application/Commun/Autorisation/MatricePermissions.cs` :

```csharp
public static class MatricePermissions
{
    public static readonly Regle[] Regles =
    [
        new(Permission.JournalSaisir,   Role.Educatrice, Portee.SesGroupes),
        new(Permission.JournalSaisir,   Role.Direction,  Portee.SonInstallation),
        new(Permission.JournalLire,     Role.Tuteur,     Portee.SesEnfants),
        new(Permission.NotesDossierLire, Role.AdminOrganisation, Portee.SonOrganisation, LectureSeule: true),
        // … aucune règle = refusé
    ];
}
```

- Chaque cas d'utilisation déclare la permission qu'il exige et la ressource visée (ex. l'identifiant de l'enfant).
- Un **décorateur d'autorisation** s'exécute avant chaque cas d'utilisation : il consulte la matrice, puis un `IPorteeResolver` (implémenté dans l'infrastructure) qui vérifie le lien réel en base (tuteur ↔ enfant, éducatrice ↔ groupe à la date du jour, groupe éphémère compris).
- Un cas d'utilisation sans permission déclarée **ne compile pas** dans le pipeline (contrainte de type) et un test d'architecture le vérifie aussi.
- Les **tests de permissions sont générés** à partir de cette même matrice (section 7).

### 4.2 Hors de portée = « introuvable »

Une ressource hors de la portée de l'utilisateur répond **404** et non 403, pour ne pas révéler qu'un enfant ou un message existe.

### 4.3 Ce que chaque public peut recevoir

L'isolation ne repose pas seulement sur des vérifications, mais aussi sur la **forme des données** :

- **Modèles de lecture séparés par public** : `JourneeEnfantPourParent` ne contient tout simplement pas de champ pour les notes au dossier; `TuteurPublic` (ce qu'un tuteur voit d'un autre, s'il en voit quelque chose) n'a ni adresse, ni téléphone, ni courriel.
- **Notes au dossier dans un agrégat et une table à part**, jamais chargées par une requête destinée à un parent. Un test d'architecture interdit la référence.
- **Destinataires d'un message** : la liste des destinataires n'est jamais renvoyée à un tuteur; il voit seulement « l'équipe » ou le nom de l'éducatrice.
- Les entités du domaine ne sortent **jamais** de la couche application.

### 4.4 Questions ouvertes du plan qui touchent l'autorisation

La garde avec restrictions (ordonnance du tribunal) et la visibilité des conversations entre tuteurs ne sont pas tranchées. L'architecture les prévoit : le lien tuteur ↔ enfant porte des **restrictions** (ex. `PeutVoirMedias`, `PeutVoirPresences`), lues par le `IPorteeResolver`. On commence avec « aucune restriction » et la règle s'ajoutera sans changer la structure.

---

## 5. Validation : où et comment

| Niveau | Ce qu'il valide | Outil |
|---|---|---|
| **Présentation** | La forme : JSON bien formé, types, tailles maximales, en-têtes. Fichiers : taille et type déclaré, refus rapide. | Validation intégrée des API minimales (.NET 10), limites Kestrel. |
| **Application** | Les entrées d'un cas d'utilisation : champs obligatoires, longueurs, formats, cohérence entre champs, références existantes. | FluentValidation, exécuté par un décorateur avant le cas d'utilisation. Erreurs renvoyées en `ProblemDetails` (400). |
| **Domaine** | Les **invariants** : un objet du domaine est toujours valide. Ex. une sieste finit après son début, un enfant a toujours un groupe d'attache, un média n'est visible qu'après une analyse réussie. | Constructeurs et méthodes du domaine; erreur métier (409 ou 422). |
| **Infrastructure** | Le **contenu réel des fichiers** : signature du format (pas l'extension), antivirus, réencodage, retrait des métadonnées. Contraintes de la base (clés, unicité). | ClamAV, bibliothèques d'images et de vidéos, contraintes PostgreSQL. |

Le frontend valide aussi les formulaires, mais **seulement pour le confort** de l'utilisateur. Il ne décide jamais de la sécurité.

---

## 6. Parcours typiques

### 6.1 Une requête simple : l'éducatrice pointe une arrivée

1. `POST /api/groupes/{id}/presences/arrivees` : l'API vérifie l'authentification, le jeton anti-CSRF et la limite de débit, puis appelle le cas d'utilisation `PointerArrivee`.
2. Décorateurs de l'application, dans l'ordre : **journalisation** → **autorisation** (permission `Presence.Saisir`, l'enfant est-il dans un groupe de l'éducatrice aujourd'hui?) → **validation** → **transaction** → **audit**.
3. Le cas d'utilisation charge l'agrégat `Presence`, appelle `enfant.PointerArrivee(heure)`; le domaine vérifie ses règles et émet `ArriveePointee`.
4. L'infrastructure enregistre tout en une transaction, avec l'événement dans la **boîte d'envoi** (outbox).
5. Le Worker publie l'événement : mise à jour du tableau du groupe en temps réel (SignalR), notification au tuteur si configurée.

### 6.2 Un dépôt de média (F6)

```mermaid
sequenceDiagram
    participant E as Éducatrice (web)
    participant API as Nidly.Api
    participant APP as Application
    participant Q as Stockage quarantaine
    participant W as Nidly.Worker
    participant S as Stockage privé
    E->>API: POST média (flux, taille limitée)
    API->>APP: DeposerMediaGroupe
    APP->>APP: autorisation, consentements, quota
    APP->>Q: écrire le fichier brut
    APP-->>E: 202 Accepté (en analyse)
    W->>Q: lire le fichier
    W->>W: signature du format, ClamAV, réencodage, retrait des métadonnées
    alt fichier sain
        W->>S: écrire la version nettoyée
        W->>APP: MarquerMediaPublie (diffusion au groupe d'attache)
    else suspect
        W->>APP: RejeterMedia (alerte à la direction)
    end
```

- Le Worker tourne dans un conteneur à part, **sans accès réseau sortant** autre que ClamAV, le stockage et la base, et avec un compte de base de données limité aux tables des médias.
- Les fichiers ne sont jamais servis par l'API : le parent reçoit un **lien signé valide quelques minutes**, après vérification de sa portée.

---

## 7. Stratégie de tests par couche

Objectif du plan : **plus de 80 %** de couverture (lignes et branches), mesurée à part pour le backend et le frontend.

| Couche | Type de tests | Outils | Cible |
|---|---|---|---|
| **Domaine** | Tests unitaires purs; tests par propriétés pour les règles délicates (diffusion d'un média de groupe, groupes éphémères, validation de journée). | xUnit, FsCheck | ≥ 95 % |
| **Application** | Tests unitaires des cas d'utilisation avec des ports simulés; **tests de permissions générés depuis la matrice** (chaque permission × chaque rôle × dans la portée / hors portée / autre organisation / autre tuteur); tests des validateurs. | xUnit, NSubstitute | ≥ 90 % |
| **Infrastructure** | Tests d'intégration sur un **vrai PostgreSQL** : migrations, requêtes de lecture, **Row-Level Security** (une requête SQL brute d'une organisation ne voit rien d'une autre), stockage, ClamAV avec le fichier EICAR. | Testcontainers | ≥ 80 % |
| **Présentation (API)** | Tests HTTP de bout en bout dans le processus : codes 401/403/404, matrice rejouée par HTTP, en-têtes de sécurité, limitation de débit, contrat OpenAPI figé (tout changement est visible en revue). | WebApplicationFactory, Testcontainers | ≥ 80 % |
| **Architecture** | Règles de dépendance et interdictions de la section 2.1. | ArchUnitNET ou NetArchTest | — |
| **Frontend** | Composants et écrans, avec l'API simulée; accessibilité. | Vitest, Testing Library, MSW, axe | ≥ 80 % |
| **Bout en bout** | Parcours réels par rôle (pointage, journal, messagerie, dépôt de média, consultation parent, ancien parent). | Playwright | parcours essentiels |
| **Sécurité** | SAST, dépendances, secrets, DAST, fichiers malveillants (voir plan, section 6.5). | CodeQL ou Semgrep, Dependabot, ZAP | à chaque PR |

Option à considérer plus tard : **tests de mutation** (Stryker.NET) sur le domaine et l'autorisation, pour vérifier que les tests détectent vraiment les erreurs et pas seulement qu'ils couvrent les lignes.

---

## 8. Autres choix structurants

- **Multi-locataire** : une seule base, une colonne `organisation_id` sur chaque table, Row-Level Security PostgreSQL alimentée par un intercepteur EF Core qui fixe l'organisation courante pour chaque transaction. L'application se connecte avec un rôle **qui n'est pas propriétaire** des tables (sinon la RLS ne s'applique pas); les migrations utilisent un autre rôle.
- **Authentification du frontend** : modèle **BFF** (le frontend est servi par la même origine que l'API). Cookie de session `HttpOnly`, `Secure`, `SameSite=Strict`, aucun jeton dans le stockage du navigateur. Protection anti-CSRF.
- **Audit (Loi 25)** : un décorateur de l'application écrit les consultations et modifications dans une table d'audit **en ajout seulement** (le rôle de l'application ne peut ni la modifier ni la supprimer).
- **Événements et notifications** : événements de domaine enregistrés dans une boîte d'envoi (outbox) dans la même transaction, puis traités par le Worker. Aucune notification perdue si un service externe tombe.
- **Temps** : une interface `IHorloge` partout (jamais `DateTime.Now`), avec le fuseau de l'installation. Indispensable pour tester les règles « la veille à 18 h » ou « groupe d'attache à la date de publication ».
- **Erreurs** : `ProblemDetails` partout, jamais de trace de pile ni de détail interne dans une réponse.

---

## 9. Choix ouverts et recommandations

| # | Question | Options | Recommandation |
|---|---|---|---|
| 1 | **Base de données** | PostgreSQL · SQL Server | **PostgreSQL** : la Row-Level Security est au cœur de l'isolation entre organisations (section 4). |
| 2 | **Forme de la couche application** | Services par fonctionnalité (`PresenceService` avec plusieurs méthodes) · un gestionnaire par cas d'utilisation | **Un gestionnaire par cas d'utilisation**, regroupés par fonctionnalité. L'autorisation, la validation et l'audit s'appliquent alors automatiquement par décorateurs, sans risque d'oubli dans une méthode. Sans MediatR (licence commerciale depuis 2025) : un petit répartiteur maison, quelques dizaines de lignes. |
| 3 | **Style d'API** | API minimales · contrôleurs MVC | **API minimales** avec un groupe de points de terminaison par fonctionnalité : plus légères, validation intégrée en .NET 10, et la couche reste mince par construction. |
| 4 | **Lectures** | Dépôts pour tout · requêtes de lecture dédiées | **Dépôts pour les écritures** (agrégats du domaine) et **requêtes de lecture dédiées** (projections EF Core directement vers les modèles de lecture) pour les écrans. Plus rapide, et chaque public a sa projection. |
| 5 | **Identité** | ASP.NET Core Identity dans l'application · fournisseur externe (Keycloak, Entra External ID, Auth0) | **ASP.NET Core Identity** au départ, avec passkeys et 2FA pour le personnel, derrière une interface pour pouvoir passer à un fournisseur OpenID Connect si un client l'exige. |
| 6 | **Tâches de fond** | Services hébergés dans l'API · processus Worker séparé | **Worker séparé** dès le départ, surtout pour isoler l'analyse et le réencodage des fichiers déposés. |
| 7 | **Dépôt** | Un seul dépôt · un dépôt backend et un frontend | **Un seul dépôt** (backend, frontend, e2e) : une PR change l'API, le client généré et les tests e2e ensemble. |
| 8 | **Projets par module** | 4 projets découpés en dossiers · un projet par fonctionnalité et par couche | **4 projets avec un dossier par fonctionnalité** pour commencer. Les tests d'architecture peuvent aussi interdire les références croisées entre fonctionnalités; on découpera en projets seulement si le besoin apparaît. |

---

## 10. Prochaines étapes proposées

1. Valider cette proposition et les choix de la section 9.
2. Créer le squelette : solution, projets vides, `Directory.Build.props` avec les analyseurs stricts, Aspire, tests d'architecture, CI (build, linters, tests, couverture, CodeQL).
3. Implémenter la matrice de permissions et le pipeline de décorateurs avec un premier cas d'utilisation complet (F1 : inviter un tuteur et le lier à un enfant), de la base jusqu'à l'écran, avec tous les types de tests. Ce premier parcours sert de modèle pour les suivants.
