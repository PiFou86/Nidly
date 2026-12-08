# Nidly — Architecture

> Proposition, à valider. Elle s'appuie sur le plan fonctionnel (`docs/PLAN.md`, PR #1) :
> backend .NET 10, frontend React + TypeScript, PostgreSQL, sécurité maximale.
>
> Dernière mise à jour : 2026-12-08 (réponses aux questions 1 à 34)

---

## 1. En bref

- **Quatre couches** : présentation, application, domaine, infrastructure.
- **Les dépendances vont vers le domaine.** Le domaine ne dépend de rien; l'infrastructure implémente des interfaces définies par l'application.
- **Plusieurs garderies sur une même plateforme** (multi-locataire). Une garderie a plusieurs installations; un employé peut travailler dans plusieurs installations, avec un rôle dans chacune (section 4).
- **Un monolithe modulaire** : une seule API déployée, découpée à l'intérieur par fonctionnalité (F1 à F8 du plan). Pas de microservices.
- **Deux points d'entrée** dans la couche présentation : l'API web (`Nidly.Api`) et un processus de tâches de fond (`Nidly.Worker`) qui traite les médias à part, avec le moins de droits possible.
- **Des droits fixes, des rôles configurables.** La liste des droits est fixée dans le code (un droit par action). Les rôles sont des données : l'administrateur de la solution les crée et leur attribue des droits dans une page, comme dans un CRM (section 5). Des garde-fous codés empêchent qu'un rôle de parent reçoive un droit interne, même par erreur.
- **L'autorisation se décide dans la couche application**, puis elle est renforcée par la base de données. Toute requête est **refusée par défaut**.
- **PostgreSQL derrière une abstraction** : l'application ne connaît que des interfaces; tout ce qui est propre à PostgreSQL vit dans un seul projet de l'infrastructure (section 8).
- **Hors ligne dès le départ** : la tablette de l'éducatrice continue de fonctionner sans réseau; les actions sont mises en file et synchronisées au retour de la connexion (section 9).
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
| `Nidly.Infrastructure.PostgreSql` | `Nidly.Infrastructure` (et lui seul référence Npgsql) |
| `Nidly.Api`, `Nidly.Worker` | `Nidly.Application`; les projets d'infrastructure **seulement** dans `Program.cs` pour l'injection de dépendances (racine de composition) |

Ces règles sont vérifiées par des **tests d'architecture** (ArchUnitNET ou NetArchTest), qui vérifient aussi que :

- les types de `Nidly.Domain` n'utilisent ni EF Core, ni ASP.NET Core, ni `System.Net.Http`;
- aucun point de terminaison n'utilise directement un `DbContext` ou un dépôt;
- aucun projet hors de `Nidly.Infrastructure*` ne référence EF Core, et aucun hors de `Nidly.Infrastructure.PostgreSql` ne référence Npgsql (section 8);
- toute requête de l'application déclare un droit (section 5);
- toute méthode d'un port qui touche des données d'une garderie reçoit un `GarderieId` en premier paramètre (section 8.3);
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
│   │   ├── Plateforme/          # Garderie, Compte, Affectation, Role, Droit, Portee (+ garde-fous)
│   │   ├── Structure/           # F1 : Installation, Groupe, GroupeEphemere
│   │   ├── Enfants/             # F1-F2 : Enfant, Tuteur, LienTuteur, PersonneAutorisee, Allergie, Consentement
│   │   ├── Presences/           # F3 : Prevision, Presence, JourneeValidee
│   │   ├── Journal/             # F4 : Critere, Observation, MotDuPersonnel
│   │   ├── Messagerie/          # F5 : Conversation, Message, Destinataire, Annonce
│   │   ├── Medias/              # F6 : Media, DiffusionGroupe, EtatAnalyse
│   │   ├── Documents/           # DemandeDocument (flux de validation), DemandeAutorisation, Signature
│   │   ├── Incidents/           # F7
│   │   └── NotesDossier/        # F8 : agrégat séparé, jamais lié aux modèles parents
│   ├── Nidly.Application/
│   │   ├── Commun/
│   │   │   ├── Autorisation/    # ExigeDroit, IPorteeResolver, décorateur d'autorisation, cache des droits
│   │   │   ├── Validation/      # décorateur de validation
│   │   │   ├── Audit/           # décorateur d'audit (consultations et modifications)
│   │   │   └── Ports/           # IHorloge, IUtilisateurCourant, IStockageFichiers, IAntivirus, IEnvoiCourriel…
│   │   ├── Plateforme/          # page des rôles et des droits, création des garderies, garderie active
│   │   ├── Presences/           # PointerArrivee, ValiderJournee, ConsulterTableauGroupe…
│   │   ├── Journal/
│   │   ├── Messagerie/
│   │   ├── Medias/
│   │   └── …                    # un dossier par fonctionnalité, même découpage que le domaine
│   ├── Nidly.Infrastructure/
│   │   ├── Persistance/         # NidlyDbContext, configurations, dépôts, intercepteurs (garderie, audit), sans rien de propre à PostgreSQL
│   │   ├── Lectures/            # implémentations des requêtes de lecture (projections EF)
│   │   ├── Stockage/            # Azure Blob ou S3 compatible, liens signés temporaires
│   │   ├── Antivirus/           # client ClamAV
│   │   ├── Medias/              # réencodage d'images et de vidéos, retrait des métadonnées
│   │   ├── Courriel/
│   │   ├── Identite/            # ASP.NET Core Identity, passkeys, 2FA, fournisseurs OpenID Connect dynamiques, coffre de secrets
│   │   └── Taches/              # boîte d'envoi (outbox), planification
│   ├── Nidly.Infrastructure.PostgreSql/  # Npgsql, migrations, sécurité par ligne : le seul projet propre à PostgreSQL
│   ├── Nidly.Api/               # présentation HTTP
│   │   ├── Points/              # groupes de points de terminaison par fonctionnalité
│   │   ├── Hubs/                # SignalR (présences, messagerie)
│   │   ├── Securite/            # CSP, HSTS, anti-CSRF, limitation de débit
│   │   └── Program.cs           # racine de composition
│   ├── Nidly.Worker/            # présentation « tâches de fond » : analyse, réencodage, purge, notifications
│   ├── Nidly.AppHost/           # .NET Aspire : lance API, Worker, PostgreSQL, stockage, ClamAV en local
│   └── Nidly.ServiceDefaults/   # télémétrie, vérifications de santé, résilience
├── deploy/
│   ├── compose/                 # docker-compose.yml : API, Worker, web, PostgreSQL, stockage S3 compatible, ClamAV
│   └── k8s/                     # manifestes Kubernetes (Kustomize : base + surcouches), maintenus au cas où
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
    ├── Nidly.Api.Tests/              # WebApplicationFactory, droits rejoués par HTTP
    ├── Nidly.Architecture.Tests/
    └── e2e/                          # Playwright, un parcours par rôle
```

Les noms de code sont en **français** pour coller au vocabulaire du plan (groupe d'attache, mot du personnel, note au dossier). Les termes techniques de .NET gardent leur nom anglais (`DbContext`, `Program`).

### 3.1 Ranger les API minimales

Pas de contrôleurs, mais rien dans `Program.cs` non plus :

- **un fichier par fonctionnalité** dans `Nidly.Api/Points/` (ex. `PointsPresences.cs`), qui déclare un groupe de routes (`/api/presences`) avec ses règles communes (authentification, limite de débit, étiquette OpenAPI);
- chaque fichier implémente une petite interface `IPointsFonctionnalite`; `Program.cs` se limite à `app.MapPointsNidly()`, qui les trouve tous;
- **un point de terminaison = un cas d'utilisation** : il lit la requête, appelle le cas d'utilisation et traduit le résultat en réponse HTTP. Rien d'autre;
- un test d'architecture vérifie qu'aucune route n'est déclarée dans `Program.cs` et qu'aucun point de terminaison ne contient de logique métier ni d'accès aux données.

```csharp
public sealed class PointsPresences : IPointsFonctionnalite
{
    public void Map(IEndpointRouteBuilder app)
    {
        var groupe = app.MapGroup("/api/groupes/{groupeId}/presences")
            .RequireAuthorization()
            .WithTags("Présences");

        groupe.MapPost("/arrivees", (PointerArrivee commande, IRepartiteur r, CancellationToken ct)
            => r.EnvoyerAsync(commande, ct).VersReponseHttp());
    }
}
```

---

## 4. Plusieurs garderies

### 4.1 Le modèle

Nidly sert **plusieurs garderies** sur la même plateforme. Une **garderie** est l'entité juridique (un CPE, une entreprise; « organisation » dans le plan). Elle a une ou plusieurs **installations**, qui ont chacune leurs **groupes**.

```mermaid
erDiagram
    GARDERIE ||--o{ INSTALLATION : possede
    INSTALLATION ||--o{ GROUPE : contient
    COMPTE ||--o{ AFFECTATION : a
    AFFECTATION }o--|| INSTALLATION : "dans"
    AFFECTATION }o--|| ROLE : "avec le role"
    AFFECTATION }o--o{ GROUPE : "assigne a"
    COMPTE ||--o{ LIEN_TUTEUR : a
    LIEN_TUTEUR }o--|| ENFANT : "pour"
    ENFANT }o--|| GROUPE : "groupe d'attache"
```

- **La garderie est le locataire.** Toute donnée métier (enfant, présence, message, média…) appartient à une seule garderie et porte une colonne `garderie_id`.
- **Le compte est global.** Une personne a un seul compte de connexion, même si elle a des liens dans deux garderies (un parent dont les enfants fréquentent deux garderies, une éducatrice qui fait des remplacements dans deux CPE).
- **L'affectation relie un employé à une installation, avec un rôle.** Un employé a une affectation par installation, et peut avoir un rôle différent dans chacune (éducatrice dans l'une, direction dans l'autre). Une affectation au niveau de la garderie couvre toutes ses installations. Les affectations sont datées, pour garder l'historique. Un **remplacement** se fait par une **affectation temporaire** (date de début et de fin) au groupe remplacé : une éducatrice ne voit jamais les autres groupes sans affectation (décidé le 2026-12-08).
- **Le tuteur tient son accès de ses liens avec ses enfants**, dans la garderie de chaque enfant.

### 4.2 La garderie active

Quand un compte a des liens dans plusieurs garderies, il choisit la **garderie active** (un sélecteur, comme pour changer d'espace de travail). Chaque requête travaille dans **une seule garderie à la fois**. La garderie active est gardée dans la session côté serveur et vérifiée contre les affectations du compte; elle n'est jamais acceptée telle quelle depuis l'URL ou le corps de la requête.

### 4.3 L'administrateur de la solution

C'est l'exploitant de la plateforme (l'équipe Nidly). Il crée les garderies, gère les **modèles de rôles** proposés aux nouvelles garderies (section 5) et fait le soutien. Il n'a **aucun accès direct aux données des enfants** : ses tables (garderies, modèles de rôles) sont hors des garderies, et aucun rôle de plateforme ne peut recevoir un droit sur les données d'un enfant (garde-fou, section 5.3). Pour le soutien, il passe par un accès « en tant que », en lecture seule, temporaire et journalisé (section 6.5).

---

## 5. Droits et rôles

### 5.1 Principe : droits fixes, rôles configurables

- **Un droit** correspond à une action de l'application (ex. « Journal · saisir »). La liste des droits est **fixée dans le code** : chaque cas d'utilisation exige exactement un droit. Ajouter une fonctionnalité, c'est ajouter ses droits.
- **Un rôle** est une **donnée** : un nom, un **type** (Famille, Personnel ou Plateforme) et, pour chaque droit, une **portée**. Les rôles se gèrent dans une page, un peu comme dans un CRM : une grille avec les rôles en lignes, les droits en colonnes, et dans chaque case une liste déroulante de portées.
- **Chaque garderie a ses propres rôles.** À sa création, elle reçoit une copie des **modèles** gérés par l'administrateur de la solution (section 5.2). Ensuite, **seul l'administrateur de la garderie** peut modifier les rôles de sa garderie : en créer, les renommer, changer leurs droits. Une modification n'a aucun effet sur les autres garderies, ni sur les modèles.
- **Une portée** dit jusqu'où le droit s'applique :

| Code | Portée | Exemple |
|:-:|---|---|
| **E** | Ses enfants (liens de tuteur) | Un parent lit le journal de ses enfants. |
| **G** | Ses groupes (groupes de ses affectations, groupe éphémère compris) | Une éducatrice saisit le journal de son groupe. |
| **I** | Ses installations (installations de ses affectations) | La direction valide les présences de son installation. |
| **T** | Toute la garderie | L'administration consulte le journal d'audit de la garderie. |
| **D** | Seulement ce qu'il a lui-même déposé ou créé | Une éducatrice retire une photo qu'elle a publiée. |
| **P** | Plateforme (hors des garderies) | L'administrateur de la solution crée une garderie. |
| — | Aucun accès | (valeur par défaut) |
| 🔒 | Interdit par un garde-fou : la page ne permet pas de l'accorder | Un rôle de type Famille ne peut pas lire les notes au dossier. |

### 5.2 Modèles de rôles (rôles par défaut)

Ces rôles sont copiés dans chaque nouvelle garderie, qui peut ensuite les ajuster. Ils reprennent la matrice de la section 3.3 du plan, avec les **rôles en lignes et les droits en colonnes**. Le tableau est découpé en cinq pour rester lisible. ❓ = question encore ouverte dans le plan.

**Enfants et présences**

| Rôle (type) | Fiche · lire | Fiche · modifier | Personnes autorisées · voir les coordonnées | Prévisions · déclarer | Présences · pointer | Présences · valider | Allergies des présents · voir (vue cuisine) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Tuteur (Famille) | E | 🔒 | 🔒 | E (dates futures) | 🔒 | 🔒 | 🔒 |
| Ancien tuteur (Famille) | — | — | 🔒 | — | — | — | 🔒 |
| Éducatrice (Personnel) | G | — | — (la gestion peut l'accorder) | — | G | G | G |
| Direction d'installation (Personnel) | I | I | I | I | I | I | I |
| Administration de la garderie (Personnel) | T | T | T | T | T | T | T |
| Cuisine (Personnel) | — | — | — | — | — | — | I |
| Administrateur de la solution (Plateforme) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |

Décidé le 2026-12-08 : un parent **ne modifie pas la fiche** de son enfant. Il **inscrit les prévisions de présence**, mais ne touche **jamais aux présences passées** ni aux présences réelles. C'est un garde-fou (🔒) et une règle du domaine : une prévision ne peut viser qu'une date à venir (par défaut la veille à 18 h, section 12.1), et une présence passée ne se corrige que par le personnel, avec une trace.

**Vue cuisine** (décidé le 2026-12-08) : un rôle **Cuisine** voit la liste des enfants **présents** de son installation avec leurs **allergies** et la conduite à tenir, et rien d'autre (aucun autre droit dans les autres tableaux). Les éducatrices ont la même vue pour leurs groupes. Le format de lecture de cette vue ne contient que le prénom, le groupe, la photo et les allergies.

**Journal, messagerie et incidents**

| Rôle (type) | Journal · saisir | Journal · lire | Messages · écrire | Incidents · déclarer | Incidents · lire |
|---|:-:|:-:|:-:|:-:|:-:|
| Tuteur (Famille) | 🔒 | E | E | 🔒 | E |
| Ancien tuteur (Famille) | 🔒 | E | — | 🔒 | — |
| Éducatrice (Personnel) | G | G | G | G | G |
| Direction d'installation (Personnel) | I | I | I | I | I |
| Administration de la garderie (Personnel) | — | T | — | — | T |
| Administrateur de la solution (Plateforme) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |

**Médias et notes au dossier**

| Rôle (type) | Média d'un enfant · déposer | Média de groupe · déposer | Médias · voir | Média · retirer | Notes au dossier · créer | Notes au dossier · lire |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Tuteur (Famille) | E (via un message) | 🔒 | E | — | 🔒 | 🔒 |
| Ancien tuteur (Famille) | — | 🔒 | E | — | 🔒 | 🔒 |
| Éducatrice (Personnel) | G | G | G | D | G | G |
| Direction d'installation (Personnel) | I | I | I | I | I | I |
| Administration de la garderie (Personnel) | — | — | T | T | — | T |
| Administrateur de la solution (Plateforme) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |

**Documents et autorisations**

| Rôle (type) | Documents · déposer | Demandes de documents · ouvrir et valider | Demandes de documents · répondre | Autorisations · demander | Autorisations · signer |
|---|:-:|:-:|:-:|:-:|:-:|
| Tuteur (Famille) | 🔒 | 🔒 | E | 🔒 | E |
| Ancien tuteur (Famille) | 🔒 | 🔒 | — | 🔒 | — |
| Éducatrice (Personnel) | — | — | 🔒 | G (proposition, acceptée par la gestion) | 🔒 |
| Direction d'installation (Personnel) | I | I | 🔒 | I | 🔒 |
| Administration de la garderie (Personnel) | T | T | 🔒 | T | 🔒 |
| Administrateur de la solution (Plateforme) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |

**Administration**

| Rôle (type) | Paramètres (critères, conservation, quotas) | Groupes et affectations | Installations · gérer | Journal d'audit · lire | Garderies · gérer | Rôles et droits · gérer | Soutien · voir en tant que personnel | Soutien · voir en tant que famille |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Tuteur (Famille) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |
| Ancien tuteur (Famille) | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 | 🔒 |
| Éducatrice (Personnel) | — | — | — | — | 🔒 | 🔒 | 🔒 | 🔒 |
| Direction d'installation (Personnel) | I | I | — | I | 🔒 | 🔒 | 🔒 | 🔒 |
| Administration de la garderie (Personnel) | T | T | T | T | 🔒 | T | 🔒 | 🔒 |
| Administrateur de la solution (Plateforme) | — | — | — | — | P | P (modèles) | P | P |
| Soutien technique (Plateforme) | — | — | — | — | — | — | P | — |
| Soutien de premier niveau (Plateforme) | — | — | — | — | — | — | — | — |

### 5.3 Garde-fous codés

La page des rôles est puissante : une erreur de configuration pourrait montrer des notes au dossier à des parents. Le code impose donc des limites que la page ne peut pas contourner :

- **Chaque droit déclare les types de rôle et les portées permis.** Un rôle de type **Famille** n'a que la portée E, et ne peut jamais recevoir les droits internes (notes au dossier, saisie du journal, audit, paramètres, gestion). Un rôle de type **Plateforme** ne peut recevoir aucun droit sur les données d'un enfant. Ce sont les 🔒 des tableaux.
- Ces règles sont des **invariants du domaine** : `role.Accorder(droit, portee)` refuse une combinaison interdite, peu importe d'où vient la demande. Une contrainte en base les double.
- Toute modification d'un rôle exige une **réauthentification récente avec 2FA**, est **journalisée** (avant et après), et invalide immédiatement le cache des droits.
- **Seul le rôle « Administration de la garderie » peut avoir le droit « Rôles et droits · gérer »**, et seulement pour sa garderie. Ce rôle est protégé : il ne peut être ni supprimé, ni privé de ce droit, ni copié dans un autre rôle. Personne ne peut donc se fabriquer un rôle qui gère la sécurité.
- Un administrateur de garderie ne peut pas créer de rôle de type Plateforme, ni toucher aux rôles d'une autre garderie ou aux modèles.
- On ne peut pas supprimer un rôle encore attribué, ni retirer le dernier administrateur d'une garderie.

### 5.4 Comment un droit est vérifié

```csharp
[ExigeDroit(Droit.JournalSaisir)]
public sealed record SaisirObservation(EnfantId Enfant, CritereId Critere, string Valeur)
    : ICommande, IViseEnfant;
```

1. Le cas d'utilisation déclare le droit qu'il exige et la ressource visée (ici, un enfant). Sans droit déclaré, il ne peut pas entrer dans le pipeline (contrainte de type), et un test d'architecture le vérifie aussi.
2. Le **décorateur d'autorisation** charge les affectations de l'utilisateur **dans la garderie active**. Il évalue **chaque affectation séparément** : une personne qui est direction dans l'installation A et éducatrice dans l'installation B a la portée « I » pour un enfant de A, mais seulement « G » pour un enfant de B.
3. Un `IPorteeResolver` (implémenté dans l'infrastructure) vérifie le lien réel en base : tuteur ↔ enfant, éducatrice ↔ groupe à la date du jour, groupe éphémère compris.
4. Aucune affectation ne donne le droit avec la bonne portée : la requête est refusée.

---

## 6. Autorisation : où et comment

C'est le point le plus sensible du projet (données d'enfants, santé, garde partagée). L'autorisation est vérifiée **à plusieurs niveaux**, chacun avec un rôle précis.

| Niveau | Ce qu'il vérifie |
|---|---|
| **Présentation** | L'utilisateur est authentifié; jeton anti-CSRF valide; limitation de débit; taille maximale des requêtes. Rien de plus fin. |
| **Application** (décision principale) | Le **droit** exigé par le cas d'utilisation et sa **portée** selon les rôles de l'utilisateur dans la garderie active (section 5.4). |
| **Domaine** | Les règles qui ne dépendent pas de l'utilisateur : une note au dossier ne se supprime pas, une journée validée ne se modifie que par une correction tracée, un rôle Famille ne reçoit pas de droit interne. |
| **Infrastructure** (défense en profondeur) | Filtre EF Core et **sécurité par ligne** PostgreSQL sur `garderie_id` : même avec un bogue dans le code, une requête ne peut pas lire une autre garderie (section 8.2). |

### 6.1 Hors de portée = « introuvable »

Une ressource hors de la portée de l'utilisateur répond **404** et non 403, pour ne pas révéler qu'un enfant ou un message existe.

### 6.2 Ce que chaque public peut recevoir

L'isolation ne repose pas seulement sur des vérifications, mais aussi sur la **forme des données** :

- **Modèles de lecture séparés par public** : `JourneeEnfantPourParent` ne contient tout simplement pas de champ pour les notes au dossier; `TuteurPublic` (ce qu'un tuteur voit d'un autre, s'il en voit quelque chose) n'a ni adresse, ni téléphone, ni courriel.
- **Notes au dossier dans un agrégat et une table à part**, jamais chargées par une requête destinée à un parent. Un test d'architecture interdit la référence.
- **Destinataires d'un message** : la liste des destinataires n'est jamais renvoyée à un tuteur; il voit seulement « l'équipe » ou le nom de l'éducatrice.
- Les entités du domaine ne sortent **jamais** de la couche application.

### 6.3 Garde avec restrictions et messagerie

- **Garde avec restrictions** (décidé le 2026-12-08) : chaque **lien tuteur ↔ enfant** porte ses propres **restrictions** (ex. `PeutVoirMedias`, `PeutVoirPresences`, `PeutRecevoirMessages`), gérées par la **direction**. Le `IPorteeResolver` les applique à chaque requête, en plus des droits du rôle; toute modification est journalisée. Par défaut : aucune restriction.
- **Destinataires côté tuteur** (décidé le 2026-12-08) : un tuteur écrit soit à **une éducatrice précise** de l'enfant, soit à **toutes les éducatrices du groupe** de l'enfant. Le serveur vérifie que l'éducatrice choisie est bien affectée au groupe de cet enfant; le tuteur ne reçoit jamais la liste des autres destinataires.
- **Conversation privée au tuteur** (décidé le 2026-12-08) : la conversation qu'un tuteur ouvre avec l'équipe appartient **à ce tuteur**; les autres tuteurs du même enfant ne la voient pas. Dans le domaine, chaque `Conversation` a une liste explicite de tuteurs participants, et la lecture filtre sur cette liste.
- **Côté personnel** : l'éducatrice écrit à **un tuteur précis**, à **plusieurs tuteurs choisis** de l'enfant, à **tous ses tuteurs** ou au groupe. Chaque tuteur destinataire ne voit jamais les coordonnées des autres.
- **Pas de notification au personnel hors des heures d'ouverture** (décidé le 2026-12-08) : les heures d'ouverture sont un paramètre de l'installation (section 12.1). Un message reçu en dehors est livré normalement, mais sa notification au personnel attend l'ouverture.

### 6.4 Personnes autorisées à venir chercher l'enfant

Décidé le 2026-12-08 : les personnes autorisées sont définies **pour chaque enfant**, pas pour la famille, parce que les familles recomposées n'ont pas toutes les mêmes personnes autorisées pour chaque enfant.

- Dans le domaine, une `PersonneAutorisee` appartient à un `Enfant` : nom, lien avec l'enfant, téléphone, photo facultative, période de validité facultative. Deux frères et sœurs peuvent donc avoir des listes différentes.
- Elle fait partie de la **fiche** : seuls la direction et l'administration la modifient (droit « Fiche · modifier »), puisqu'un parent ne modifie pas la fiche.
- **Facultatif** : le parent peut indiquer **qui viendra chercher l'enfant** un jour donné, en choisissant parmi les personnes autorisées de cet enfant. Ce choix accompagne la prévision du jour.
- L'éducatrice voit la liste sur la tablette au moment du départ, même hors ligne (section 9.4).
- **Ce que voient les tuteurs** (décidé le 2026-12-08) : seulement le **nom** et le **lien avec l'enfant** de chaque personne autorisée. Les coordonnées sont des informations personnelles **réservées à la gestion** (direction et administration). Le format de lecture des tuteurs n'a pas de champ pour les coordonnées.
- **Éducatrices** : par défaut, elles voient le nom, le lien et la photo, sans les coordonnées; au besoin, elles passent par la gestion. C'est un droit à part, « Personnes autorisées · voir les coordonnées », que l'administrateur de la garderie peut accorder au rôle Éducatrice dans la page des rôles. Un rôle Famille ne peut jamais le recevoir (🔒).

### 6.5 Accès de soutien « en tant que »

Décidé le 2026-12-08. Pour aider un utilisateur, l'administrateur de la solution peut **voir l'application en tant que** cet utilisateur (« XYZ »).

- **Lecture seule.** Le décorateur d'autorisation refuse toute commande pendant une session de soutien, et la transaction de base de données est ouverte en `READ ONLY` : même un bogue ne pourrait rien modifier.
- **Temporaire.** La session de soutien se termine d'elle-même après **5 minutes d'inactivité**, et au plus tard après une durée maximale absolue (1 heure, réglable), même si elle est active. Elle exige une réauthentification avec 2FA et un **motif** écrit.
- **Sans autorisation préalable de la garderie**, mais toujours journalisée (décidé le 2026-12-08).
- **Droits séparés selon le type de personne de soutien.** Deux droits de plateforme distincts : « Soutien · voir en tant que personnel » et « Soutien · voir en tant que famille ». Ils ne sont donnés qu'aux rôles de soutien qui en ont besoin (ex. un soutien technique peut voir en tant qu'éducatrice, mais pas en tant que parent; un soutien de premier niveau n'a aucun des deux). Ce sont les seuls droits de plateforme qui touchent indirectement aux données des enfants, toujours en lecture seule.
- **Visible.** Un **bandeau rouge** en haut de chaque écran indique « Vous voyez Nidly en tant que XYZ », avec un bouton **Revenir à mon compte**.
- **Mêmes limites que XYZ.** Le soutien voit exactement ce que XYZ voit, ni plus ni moins : les mêmes droits, la même garderie, les mêmes portées. Les notes au dossier restent invisibles si XYZ est un parent.
- **Journalisé.** Le début, la fin et **chaque consultation** sont écrits dans le journal d'audit, avec le compte réel du soutien et le compte de XYZ, le motif, la date et l'heure, l'adresse IP, le type d'appareil et le navigateur. La garderie voit ces entrées dans son journal d'audit.

Dans le code, l'utilisateur courant porte deux identités : l'**acteur réel** (le soutien) et l'**identité vue** (XYZ). Les droits se calculent sur l'identité vue; l'audit enregistre les deux.

### 6.6 Détection des actions automatisées

Objectif : reconnaître un script ou un robot qui utilise un compte (compte volé, aspiration de données) à partir du **rythme des actions**.

- **Signaux** mesurés par session, sur une fenêtre glissante : délai entre deux actions (trop court pour un humain), **régularité** des délais (un humain est irrégulier, un script est presque constant), volume d'actions, parcours inhabituel (appels d'API dans un ordre qu'aucun écran ne produit), en-têtes et agent utilisateur.
- **Où** : la présentation mesure (middleware qui note l'heure de chaque requête par session); un `IDetecteurAutomatisation` calcule un **score** par session; l'application décide de la réaction.
- **Réaction progressive** selon le score : journaliser → ralentir (limite de débit plus basse) → exiger une **réauthentification** → suspendre la session et **alerter** la direction et l'administrateur de la solution. Toutes les détections vont au journal d'audit.
- **Faux positifs** : la saisie de groupe (« appliquer à tous ») envoie une seule requête, donc une éducatrice rapide n'est pas pénalisée. Les seuils démarrent en **mode observation** (journalisation seulement) pour être ajustés sur des données réelles avant de bloquer quoi que ce soit.
- **Tests** : un script qui rejoue des actions à intervalle fixe doit être détecté; un parcours e2e Playwright avec des délais humains variables ne doit pas l'être.

### 6.7 Connexion : comptes internes et fournisseurs externes

Décidé le 2026-12-08 : **ASP.NET Core Identity** pour les comptes internes (mot de passe, passkeys, 2FA), et la possibilité d'**ajouter des fournisseurs externes par configuration dans l'application**, au minimum **Microsoft** (Entra ID et comptes Microsoft, en OpenID Connect).

- **Configurer un fournisseur** : une page d'administration permet d'ajouter un fournisseur OpenID Connect (Microsoft d'abord, d'autres plus tard) sans redéployer : identifiant du client, locataire Entra permis, domaines permis. Le **secret** est envoyé une seule fois, puis rangé dans un coffre de secrets (ex. Azure Key Vault) ou chiffré en base; il n'est jamais réaffiché. Les schémas d'authentification sont chargés dynamiquement par l'API. Droit : « Fournisseurs d'identité · gérer », réservé à l'administrateur de la solution. Une garderie qui veut un fournisseur pour son personnel (ex. son locataire Microsoft) en fait la **demande au soutien**; l'administrateur de la solution le configure, restreint à ce locataire.
- **Lier à un compte interne** : le compte Nidly existe toujours d'abord (invitation). Une fois connecté avec son compte interne et sa 2FA, l'utilisateur clique « Lier mon compte Microsoft ». Nidly enregistre l'**identifiant immuable** du compte Microsoft (locataire + objet), jamais le courriel : on ne lie **jamais automatiquement** un compte externe à partir d'un courriel identique, ce qui empêcherait une prise de contrôle par un courriel usurpé. Un compte Microsoft inconnu ne crée pas de compte.
- **Délier** exige une réauthentification. Un administrateur de la garderie peut délier le compte d'un employé (ex. départ). Liaison, déliaison et chaque connexion externe vont au journal d'audit.
- **2FA, réglable par garderie** (décidé le 2026-12-08) : par défaut, la 2FA est **obligatoire pour tout le personnel**. La configuration de la garderie permet de choisir, pour chaque catégorie de comptes (personnel, familles), entre « obligatoire » et « au choix de l'utilisateur ». Garde-fou : elle reste toujours obligatoire pour la direction, l'administration de la garderie et les rôles de plateforme. Tout changement de ce réglage est journalisé.
- **2FA et Microsoft** : pour le personnel, une connexion Microsoft compte comme 2FA seulement si Microsoft confirme une authentification multifacteur (revendication `amr`); sinon Nidly demande sa propre 2FA.
- **Couches** : le domaine porte les connexions externes du `Compte`; l'application a les cas d'utilisation (`ConfigurerFournisseur`, `LierConnexionExterne`, `DelierConnexionExterne`); l'infrastructure a les gestionnaires OpenID Connect et le coffre de secrets.
- **Tests** : la liaison exige une session interne authentifiée; un courriel identique ne lie rien; un compte externe d'un locataire non permis est refusé; le secret n'apparaît dans aucune réponse ni aucun journal.

---

## 7. Validation : où et comment

| Niveau | Ce qu'il valide | Outil |
|---|---|---|
| **Présentation** | La forme : JSON bien formé, types, tailles maximales, en-têtes. Fichiers : taille et type déclaré, refus rapide. | Validation intégrée des API minimales (.NET 10), limites Kestrel. |
| **Application** | Les entrées d'un cas d'utilisation : champs obligatoires, longueurs, formats, cohérence entre champs, références existantes. | FluentValidation, exécuté par un décorateur avant le cas d'utilisation. Erreurs renvoyées en `ProblemDetails` (400). |
| **Domaine** | Les **invariants** : un objet du domaine est toujours valide. Ex. une sieste finit après son début, un enfant a toujours un groupe d'attache, un média n'est visible qu'après une analyse réussie. | Constructeurs et méthodes du domaine; erreur métier (409 ou 422). |
| **Infrastructure** | Le **contenu réel des fichiers** : signature du format (pas l'extension), antivirus, réencodage, retrait des métadonnées. Contraintes de la base (clés, unicité). | ClamAV, bibliothèques d'images et de vidéos, contraintes PostgreSQL. |

Le frontend valide aussi les formulaires, mais **seulement pour le confort** de l'utilisateur. Il ne décide jamais de la sécurité.

---

## 8. Base de données : PostgreSQL derrière une abstraction

### 8.1 Pouvoir changer de base

PostgreSQL est retenu, mais l'application ne doit pas en dépendre. Deux niveaux d'abstraction :

1. **Des ports dans la couche application.** L'application ne connaît que des interfaces : un dépôt par agrégat pour les écritures (`IEnfantDepot`), des requêtes de lecture par écran (`IJournalLectures`) et une unité de travail (`IUniteDeTravail`). Ni EF Core ni Npgsql ne sont référencés par l'application ou le domaine (test d'architecture).
2. **Le spécifique à PostgreSQL isolé dans un seul projet.**
   - `Nidly.Infrastructure` : le `DbContext`, les configurations EF Core, les dépôts et les lectures, écrits en LINQ neutre; plus les services non liés à la base (stockage, antivirus, courriel).
   - `Nidly.Infrastructure.PostgreSql` : le fournisseur Npgsql, les **migrations**, les politiques de sécurité par ligne, et tout SQL propre à PostgreSQL. C'est le seul projet qui sait qu'on utilise PostgreSQL.

Changer de base (ex. SQL Server) voudrait dire écrire un projet `Nidly.Infrastructure.SqlServer` (fournisseur, migrations, politiques de sécurité équivalentes) et changer une ligne de configuration. Le reste du code ne bouge pas.

Règles pour garder cette porte ouverte :

- aucun SQL brut hors du projet du fournisseur;
- les réponses aux critères configurables du journal (F4) dans des **colonnes JSON gérées par EF Core**, offertes sur PostgreSQL comme sur SQL Server, plutôt que des opérateurs propres à JSONB;
- pas de type propre à PostgreSQL dans le modèle (tableaux, énumérations natives), ou alors derrière un convertisseur;
- une **suite de tests de contrat** des dépôts et des lectures, qu'on peut rejouer contre n'importe quel fournisseur.

Soyons honnêtes : changer de base n'est jamais gratuit (migrations à refaire, performances à revoir, données à transférer). L'abstraction garantit que ce travail reste confiné à un projet, et que les tests disent si le nouveau fournisseur se comporte pareil.

### 8.2 Isolation des garderies dans la base

**Décidé le 2026-12-08 : une base partagée par toutes les garderies.** Pour une très grosse garderie, on pourra plus tard faire une **installation dédiée** (sa propre application et sa propre base) avec le même code : c'est une question de déploiement et de configuration, pas de développement.

Pour mémoire, les trois modèles comparés :

| Modèle | Isolation | Coût et exploitation |
|---|---|---|
| **Base partagée**, colonne `garderie_id` + sécurité par ligne | Logique, mais forte si la sécurité par ligne est en place | Une seule base et une seule migration; le moins cher |
| **Un schéma par garderie** (dans PostgreSQL, un schéma est un espace de noms à l'intérieur d'une même base, comme un dossier de tables : chaque garderie aurait sa copie des tables, sur le même serveur) | Plus forte | Migrations multipliées par le nombre de garderies; se complique au-delà de quelques dizaines |
| **Une base par garderie** | La plus forte; sauvegarde et suppression par garderie très simples | Coût et exploitation multipliés par le nombre de garderies |

La base partagée est protégée par **trois barrières indépendantes**. Une seule ne suffit pas, mais il faudrait que les trois échouent en même temps pour qu'une garderie voie les données d'une autre.

1. **Application** : la garderie active vient de la session serveur (section 4.2); chaque cas d'utilisation travaille dans cette garderie.
2. **EF Core** : un filtre global `garderie_id = garderie active` sur chaque entité qui appartient à une garderie, et `garderie_id` rempli automatiquement à l'écriture (le client ne peut jamais le fournir). Un test d'architecture vérifie que chaque entité a ce filtre, ou figure sur une liste explicite de tables globales (comptes, garderies, rôles).
3. **PostgreSQL, sécurité par ligne (Row-Level Security)** :
   - `FORCE ROW LEVEL SECURITY` sur toutes les tables des garderies, avec la politique `garderie_id = current_setting('app.garderie_id', true)::uuid`;
   - la valeur est fixée au début de **chaque transaction** avec `SET LOCAL` (ou `set_config(..., true)`), indispensable avec un pool de connexions pour qu'elle ne passe jamais à la requête suivante;
   - **sans garderie fixée, aucune ligne** n'est visible : l'oubli bloque au lieu d'exposer;
   - l'application se connecte avec un rôle de base de données **qui n'est pas propriétaire des tables** et n'a pas `BYPASSRLS`; les migrations et le Worker ont chacun leur propre rôle;
   - les **clés étrangères incluent `garderie_id`** (ex. `(garderie_id, enfant_id)`) : une ligne ne peut pas pointer vers celle d'une autre garderie, même par erreur.

La suppression d'une garderie entière (fin de contrat, Loi 25) reste une opération simple et testée.

SQL Server offre aussi une sécurité par ligne (politiques de sécurité), donc la barrière 3 a un équivalent si on change de base.

### 8.3 Règle : toujours passer l'identifiant de la garderie

**Règle validée** : aucune lecture ni écriture de données d'une garderie ne se fait sans son identifiant, passé explicitement.

- Toute méthode d'un dépôt ou d'une requête de lecture qui touche des données d'une garderie reçoit un **`GarderieId` en premier paramètre** : `IEnfantDepot.ObtenirAsync(GarderieId garderie, EnfantId enfant)`. Les identifiants sont **typés** : on ne peut pas passer un `InstallationId` ou un `Guid` à la place, le code ne compile pas.
- L'identifiant vient toujours de la garderie active de la session (section 4.2), jamais d'une donnée envoyée par le client.
- Chaque requête SQL générée filtre sur `garderie_id` (barrière 2), et PostgreSQL vérifie que cet identifiant est bien celui fixé pour la transaction (barrière 3). Un identifiant qui ne correspond pas à la garderie de la transaction lève une erreur et une **alerte de sécurité**, au lieu de renvoyer des données.
- **Vérifications automatiques** : un test d'architecture refuse toute méthode de port sans `GarderieId` (sauf les tables globales listées explicitement), et des tests d'intégration vérifient qu'une requête sans garderie, ou avec une autre garderie, ne renvoie rien.

---

## 9. Mode hors ligne et synchronisation

Décidé le 2026-12-08 : le mode hors ligne est **prévu dès le départ**, parce qu'il touche toutes les couches. Le Wi-Fi d'une garderie est souvent instable, et l'éducatrice doit pouvoir continuer à travailler.

### 9.1 Ce qui fonctionne hors ligne

| Public | Hors ligne | Explication |
|---|---|---|
| **Personnel** (tablette) | Pointer les arrivées et départs, saisir le journal, rédiger un incident, prendre des photos et des vidéos (envoyées plus tard). Consulter la liste du jour de ses groupes avec les **allergies** et les personnes autorisées. | C'est la saisie de la journée, celle qui ne doit jamais bloquer. |
| **Parents** (téléphone) | Lecture seulement de ce qui a déjà été chargé (la dernière journée vue). | Les prévisions ont un délai limite vérifié par le serveur : elles se font en ligne. |
| **Tout le monde** | L'application s'ouvre et affiche clairement « Hors ligne · N actions en attente ». | |

Le reste (administration, rôles, paramètres, messagerie) demande une connexion.

### 9.2 Principe : une file de commandes

```mermaid
sequenceDiagram
    participant UI as Écran (tablette)
    participant F as File locale (IndexedDB)
    participant API as Nidly.Api /api/synchro
    participant APP as Application
    UI->>F: commande (identifiant unique, heure de l'action, appareil)
    Note over UI,F: l'écran se met à jour tout de suite (affichage optimiste)
    F-->>API: à la reconnexion, envoi par lots, dans l'ordre
    API->>APP: chaque commande passe par le pipeline habituel
    APP-->>API: acceptée · déjà reçue · conflit · refusée
    API-->>F: résultat par commande
    F-->>UI: retire les commandes traitées, signale conflits et refus
```

- **Côté client** : le service worker garde l'application disponible sans réseau; les commandes en attente et les données du jour sont dans **IndexedDB**. L'envoi se fait à la reconnexion, à l'ouverture de l'application et, quand le navigateur le permet, en arrière-plan. L'application demande un stockage **persistant** au navigateur pour éviter qu'il efface la file.
- **Côté serveur** : un point d'entrée `POST /api/synchro/commandes` reçoit un lot. Chaque commande repasse par **exactement le même pipeline** qu'en ligne : autorisation avec les droits **actuels** (un droit retiré pendant la déconnexion fait refuser la commande), validation, règles du domaine, audit.
- **Idempotence** : chaque commande a un identifiant unique créé par l'appareil. Le serveur garde ceux qu'il a déjà traités : une commande envoyée deux fois n'est appliquée qu'une fois.
- **Récupérer les changements** : `GET /api/synchro/changements?depuis=<jeton>` renvoie seulement ce qui a changé dans la portée de l'utilisateur depuis sa dernière synchronisation, dans les mêmes formats de lecture qu'en ligne. Chaque table synchronisée a une colonne de **version** croissante (une séquence, portable d'une base à l'autre).

### 9.3 Conséquences sur le domaine et l'application

- **Deux heures pour chaque action** : l'**heure de l'action** (sur la tablette) et l'**heure de réception** (au serveur). Les règles métier utilisent l'heure de l'action; l'audit garde les deux. Une heure dans le futur, ou trop ancienne (ex. plus de 72 heures), est mise en révision au lieu d'être appliquée.
- **Des faits plutôt que des écrasements** : « arrivée de Léa à 8 h 02 » est un fait ajouté, pas un champ « présent = vrai » qu'on écrase. Deux tablettes qui pointent la même arrivée ne s'annulent pas : le domaine garde la première et signale l'écart.
- **Conflits** : jamais de « le dernier qui écrit gagne » sur une donnée sensible. Un conflit (ex. observation saisie sur une journée validée entre-temps) devient une **correction à confirmer** dans une liste « À résoudre » de l'éducatrice ou de la direction.
- **Contrat** : toute commande utilisable hors ligne implémente `ICommandeSynchronisable` (identifiant unique, heure de l'action, appareil). Un test d'architecture le vérifie.

### 9.4 Sécurité des données sur l'appareil

Des données d'enfants stockées sur une tablette, c'est un risque. On le réduit :

- **minimum de données** : seulement les groupes du jour de l'utilisateur, et seulement les champs utiles (nom, photo, allergies, personnes autorisées);
- **durée limitée** : les données locales expirent à la fin de la journée et sont effacées à la déconnexion; un mode **tablette partagée** efface tout au changement d'utilisateur;
- **chiffrement local** avec une clé non exportable du navigateur (Web Crypto). Soyons clairs : ça protège contre la copie des fichiers de l'appareil, pas contre un script qui tournerait dans l'application elle-même. D'où l'importance de la CSP stricte;
- **session** : on peut continuer à saisir hors ligne dans une session déjà ouverte, mais l'envoi exige une session valide; si elle a expiré, l'utilisateur se reconnecte et la file est conservée;
- la synchronisation par lots n'est pas comptée comme un comportement de robot (section 6.6) : on mesure le rythme sur les heures d'action, pas sur la rafale d'envoi.

### 9.5 Tests

- Playwright avec le réseau coupé (`setOffline`) : saisir, recharger la page, reconnecter, vérifier que tout est arrivé une seule fois.
- Rejouer deux fois le même lot : aucun doublon.
- Droit retiré pendant la déconnexion : la commande est refusée et signalée.
- Conflits : journée validée pendant la déconnexion, double pointage depuis deux tablettes.
- Expiration et effacement des données locales, changement d'utilisateur sur une tablette partagée.

---

## 10. Parcours typiques

### 10.1 Une requête simple : l'éducatrice pointe une arrivée

1. `POST /api/groupes/{id}/presences/arrivees` : l'API vérifie l'authentification, le jeton anti-CSRF et la limite de débit, puis appelle le cas d'utilisation `PointerArrivee`.
2. Décorateurs de l'application, dans l'ordre : **journalisation** → **autorisation** (droit « Présences · pointer », l'enfant est-il dans un groupe de l'éducatrice aujourd'hui?) → **validation** → **transaction** → **audit**.
3. Le cas d'utilisation charge l'agrégat `Presence`, appelle `enfant.PointerArrivee(heure)`; le domaine vérifie ses règles et émet `ArriveePointee`.
4. L'infrastructure enregistre tout en une transaction, avec l'événement dans la **boîte d'envoi** (outbox).
5. Le Worker publie l'événement : mise à jour du tableau du groupe en temps réel (SignalR), notification au tuteur si configurée.

### 10.2 Un dépôt de média (F6)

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

#### Vidéos, quotas et rétention

Décidé le 2026-12-08 :

- **Vidéos de 5 minutes au maximum.** La durée est vérifiée deux fois : dans le navigateur avant l'envoi (refus rapide) et par le Worker sur le fichier réel. Le réencodage d'une vidéo de 5 minutes est long : il se fait dans le Worker, une vidéo à la fois par conteneur, avec une limite de temps et de mémoire.
- **Quota de stockage** et **délai de rétention des médias** : deux paramètres en cascade (section 12.1), réglables par garderie puis par installation. Le quota est vérifié avant d'accepter l'envoi (taille annoncée) et après le réencodage (taille réelle). La direction voit l'espace utilisé et reçoit une alerte à 80 %.
- **Après la fin de l'accès des anciens parents**, la garderie garde les médias pendant un **nombre de jours qu'elle règle** (paramètre de la garderie), puis le Worker les supprime.
- À la fin du délai de rétention, le Worker supprime les médias (fichiers et métadonnées) et le journalise. Les médias liés à un incident ou à une note au dossier suivent leur propre règle de conservation.

#### Documents internes

Décidé le 2026-12-08 : des **documents internes** peuvent être rattachés aux **notes au dossier**. Ils suivent exactement les droits des notes au dossier (personnel seulement, jamais les parents) : ils sont dans un espace de stockage et une table à part, et aucun format de lecture destiné aux parents ne peut les référencer (test d'architecture). Le dépôt passe par le même pipeline de sécurité que les autres fichiers.

#### Consentement photo et masquage d'un visage

Décidé le 2026-12-08 :

- Au dépôt d'un média de groupe, l'application liste les enfants du groupe **sans consentement photo**. L'éducatrice doit confirmer qu'aucun d'eux n'apparaît. Sinon, la photo **ne peut pas être publiée** : elle est retirée, ou l'éducatrice masque le visage.
- **Outil de masquage** : l'éducatrice recouvre un visage d'un aplat opaque, **dans le navigateur, avant l'envoi**. L'original non masqué ne quitte donc jamais la tablette. Le Worker réencode ensuite l'image comme d'habitude, ce qui garantit une image aplatie, sans calque ni métadonnée permettant de retrouver l'original. Un flou est exclu : il peut parfois être inversé.
- Si une photo déjà publiée pose problème (ex. consentement révoqué), la direction la retire; une version masquée peut être republiée comme un nouveau média.
- Chaque confirmation de l'éducatrice (« aucun enfant sans consentement n'apparaît ») est journalisée avec le média.
- **Photo prise en groupe éphémère** : elle est diffusée par défaut aux **enfants présents** dans le groupe éphémère, et l'éducatrice peut ajuster la liste avant de publier. La vérification du consentement porte alors sur cette liste.

### 10.3 Incident impliquant plusieurs enfants

Décidé le 2026-12-08 : chaque famille reçoit le rapport **sans le nom de l'autre enfant**, et il n'y a **pas de photo** dans un incident au départ.

- Dans le domaine, un `Incident` a une liste d'**enfants impliqués**, chacun avec son rôle dans l'incident et sa **description destinée à sa famille**.
- Le format de lecture `IncidentPourTuteur` ne contient que l'enfant du tuteur et sa description; les autres enfants y apparaissent seulement comme « un autre enfant ».
- Risque : l'éducatrice écrit le nom de l'autre enfant dans le texte libre. À l'enregistrement, l'application cherche les prénoms et noms des autres enfants impliqués dans la description destinée à chaque famille et **bloque l'envoi** tant qu'ils y figurent. Un test le vérifie.
- La version interne de l'incident, avec tous les enfants, reste visible seulement par le personnel autorisé.

### 10.4 Documents, demandes de documents et signatures

Décidé le 2026-12-08 : les **documents** du dossier sont déposés par la **gestion**. Un parent ne dépose un document que **sur demande**, et la gestion le valide. Les **autorisations** (ex. une sortie) peuvent être **signées électroniquement** par le parent.

Nouveau module `Documents/` dans chaque couche (domaine, application, infrastructure, API, frontend).

#### Demande de document : un flux de validation

```mermaid
stateDiagram-v2
    [*] --> Ouverte : la gestion ouvre une demande
    Ouverte --> EnAnalyse : le parent dépose le fichier
    EnAnalyse --> AValider : analyse réussie (format, antivirus)
    EnAnalyse --> Ouverte : fichier rejeté, le parent est avisé
    AValider --> Acceptee : la gestion valide
    AValider --> Ouverte : la gestion refuse (motif), nouveau dépôt possible
    Ouverte --> Annulee : la gestion annule
    Ouverte --> Expiree : échéance dépassée
    Acceptee --> [*]
```

- La **gestion** ouvre une demande pour un enfant : type de document (ex. « attestation médicale »), description, formats acceptés (ex. PDF seulement), échéance facultative.
- Le **tuteur** voit les demandes de ses enfants et y répond en déposant le fichier. Le dépôt passe par le **même pipeline de sécurité** que les médias (quarantaine, signature du format, antivirus, aplatissement ou aperçu du PDF).
- La **gestion** accepte (le document entre dans le dossier) ou refuse avec un motif (le tuteur peut déposer de nouveau).
- Les transitions sont des **règles du domaine** (agrégat `DemandeDocument`) : impossible d'accepter un fichier encore en analyse, de déposer sur une demande annulée, etc. Le Worker envoie les rappels avant l'échéance. Chaque étape est journalisée.
- Les restrictions du lien tuteur ↔ enfant (section 6.3) s'appliquent : un tuteur restreint peut ne pas voir certaines demandes.

#### Autorisation signée électroniquement

- La **gestion** crée une **demande d'autorisation** : texte, date, enfants concernés (ex. tout le groupe pour une sortie). Les tuteurs la reçoivent par notification.
- Une **éducatrice** peut **proposer** une autorisation pour son groupe. La proposition suit un flux d'acceptation (décidé le 2026-12-08) : Proposée → Acceptée par la gestion (envoyée aux tuteurs) ou Refusée avec un motif (l'éducatrice peut la corriger et la soumettre de nouveau). Rien n'est envoyé aux parents avant l'acceptation.
- **Une seule signature suffit** par défaut (un tuteur de l'enfant). Le réglage peut exiger tous les tuteurs pour un type d'autorisation donné.
- **Signer** : le tuteur lit le texte, coche « J'autorise » ou « Je n'autorise pas », puis confirme par une **réauthentification** (2FA si elle est activée pour lui).
- **Preuve conservée** : le texte exact signé (version figée et son empreinte SHA-256), le compte, la date et l'heure, l'adresse IP, l'appareil, et la réponse. Un **PDF de preuve** est généré et rangé dans le dossier de l'enfant. Le texte d'une demande ne peut plus changer une fois qu'une signature existe : il faut en créer une nouvelle version.
- **Révocation** : le tuteur peut retirer son autorisation avant la date de l'activité; c'est un nouveau fait, journalisé, qui n'efface pas le premier.
- **Vue de l'équipe** : la liste des enfants avec autorisation, refus ou sans réponse, aussi disponible hors ligne le jour de la sortie.
- Les signatures passent par un port `ISignatureElectronique` : on commence par une signature électronique simple faite dans Nidly, et on pourra brancher un service spécialisé plus tard si une garderie l'exige. ❓ Valeur juridique au Québec (Loi concernant le cadre juridique des technologies de l'information) à confirmer avec la garderie pilote.

---

## 11. Stratégie de tests par couche

Objectif du plan : **plus de 80 %** de couverture (lignes et branches), mesurée à part pour le backend et le frontend.

| Couche | Type de tests | Outils | Cible |
|---|---|---|---|
| **Domaine** | Tests unitaires purs; tests par propriétés pour les règles délicates (diffusion d'un média de groupe, groupes éphémères, validation de journée). | xUnit, FsCheck | ≥ 95 % |
| **Application** | Tests unitaires des cas d'utilisation avec des ports simulés; **tests de droits générés depuis les rôles par défaut** (chaque droit × chaque rôle × dans la portée / hors portée / autre garderie / autre tuteur); employé avec des rôles différents dans deux installations; **garde-fous testés par propriétés** (aucune suite de modifications ne donne un droit interne à un rôle Famille); tests des validateurs. | xUnit, NSubstitute | ≥ 90 % |
| **Infrastructure** | Tests d'intégration sur un **vrai PostgreSQL** : migrations, requêtes de lecture, **sécurité par ligne** (sans garderie fixée, aucune ligne; une requête SQL brute ne voit rien d'une autre garderie; une clé étrangère vers une autre garderie est refusée), **tests de contrat** des dépôts rejouables contre un autre fournisseur, stockage, ClamAV avec le fichier EICAR. | Testcontainers | ≥ 80 % |
| **Présentation (API)** | Tests HTTP de bout en bout dans le processus : codes 401/403/404, droits rejoués par HTTP, en-têtes de sécurité, limitation de débit, contrat OpenAPI figé (tout changement est visible en revue). | WebApplicationFactory, Testcontainers | ≥ 80 % |
| **Architecture** | Règles de dépendance et interdictions de la section 2.1. | ArchUnitNET ou NetArchTest | — |
| **Frontend** | Composants et écrans, avec l'API simulée; accessibilité. | Vitest, Testing Library, MSW, axe | ≥ 80 % |
| **Bout en bout** | Parcours réels par rôle (pointage, journal, messagerie, dépôt de média, consultation parent, ancien parent). | Playwright | parcours essentiels |
| **Sécurité** | SAST, dépendances, secrets, DAST, fichiers malveillants (voir plan, section 6.5). | CodeQL ou Semgrep, Dependabot, ZAP | à chaque PR |

Option à considérer plus tard : **tests de mutation** (Stryker.NET) sur le domaine et l'autorisation, pour vérifier que les tests détectent vraiment les erreurs et pas seulement qu'ils couvrent les lignes.

---

## 12. Autres choix structurants

- **Authentification du frontend** : modèle **BFF** (le frontend est servi par la même origine que l'API). Cookie de session `HttpOnly`, `Secure`, `SameSite=Strict`, aucun jeton dans le stockage du navigateur. Protection anti-CSRF.
- **Audit (Loi 25)** : un décorateur de l'application écrit les consultations et modifications dans une table d'audit **en ajout seulement** (le rôle de l'application ne peut ni la modifier ni la supprimer). Chaque entrée contient : date et heure (UTC, affichées dans le fuseau de l'installation), garderie, compte réel, compte vu « en tant que » s'il y a lieu, droit utilisé, ressource visée, description, résultat (permis ou refusé), adresse IP, type d'appareil et navigateur (agent utilisateur), identifiant de session et identifiant de corrélation de la requête.
- **Événements et notifications** : événements de domaine enregistrés dans une boîte d'envoi (outbox) dans la même transaction, puis traités par le Worker. Aucune notification perdue si un service externe tombe.
- **Temps** : une interface `IHorloge` partout (jamais `DateTime.Now`), avec le fuseau de l'installation. Indispensable pour tester les règles « la veille à 18 h » ou « groupe d'attache à la date de publication ».
- **Erreurs** : `ProblemDetails` partout, jamais de trace de pile ni de détail interne dans une réponse.

### 12.1 Paramètres en cascade

Plusieurs réglages existent à plusieurs niveaux (délai des prévisions, langue, 2FA, heure de publication du journal…). Un seul mécanisme les gère : **plateforme → garderie → installation**. On prend la valeur du niveau le plus précis qui en a une.

Exemple décidé le 2026-12-08 : le **délai limite des prévisions** vaut par défaut **la veille à 18 h**. La garderie peut changer sa valeur par défaut, et chaque installation peut avoir la sienne.

Autre exemple décidé le 2026-12-08 : la **publication du journal de bord** est au choix de la garderie (en continu ou à heure fixe). Par défaut : **à heure fixe**, avec une heure par défaut au niveau de la garderie que chaque installation peut régler. La couche application filtre les observations non encore publiées dans les lectures destinées aux parents, selon ce paramètre et l'heure de l'installation.

Chaque paramètre déclare dans le code les niveaux où il peut être changé et ses bornes (ex. la 2FA de la direction ne peut être désactivée à aucun niveau). Les changements sont journalisés.

### 12.2 Plusieurs langues

Décidé le 2026-12-08 : l'application est **multilingue**. Langues prévues : **français** (Québec, `fr-CA`, langue de référence), **anglais** (`en-CA`), **espagnol** et **portugais**. Variantes retenues : espagnol d'Amérique latine (`es-419`) et portugais du Brésil (`pt-BR`). Ajouter une langue ne demande que ses fichiers de traduction et son activation dans la configuration.

- **Choix de la langue**, dans cet ordre : la **préférence de l'utilisateur** (réglable dans ses préférences), sinon la **langue par défaut de la garderie** (réglée dans sa configuration), sinon le français.
- **Frontend** : tous les textes viennent de fichiers de traduction (ex. react-i18next), un par langue et par fonctionnalité. Dates, heures et nombres sont formatés selon la langue (API `Intl` du navigateur).
- **Backend** : les messages d'erreur (`ProblemDetails`), les courriels et les notifications sont traduits dans la langue du **destinataire**, pas de celui qui déclenche l'action (fichiers de ressources .NET, `IStringLocalizer`).
- **Contenu configurable** : les libellés que la garderie crée elle-même (critères du journal, catégories, noms de rôles) sont stockés avec une traduction par langue; à défaut, on affiche la langue par défaut de la garderie.
- **Ce qui n'est pas traduit** : les textes écrits par les gens (messages, mots du personnel, notes au dossier) restent dans leur langue d'origine.
- **Contrôles** : la CI refuse une clé de traduction manquante dans une langue active, et un test en **pseudo-langue** (textes allongés et accentués) repère les textes écrits en dur et les mises en page qui débordent.

### 12.3 Hébergement et déploiement

Décidé le 2026-12-08 : **en local avec Docker Compose** pour le moment, et des **manifestes Kubernetes maintenus** au cas où.

- **Développement** : .NET Aspire lance tout sur le poste du développeur.
- **Exécution** : `deploy/compose/docker-compose.yml` lance l'API, le Worker, le frontend, PostgreSQL, un stockage objet compatible S3 (ex. MinIO, à valider selon sa licence) et ClamAV. Le stockage objet passe par l'interface `IStockageFichiers` : passer plus tard à Azure Blob ou à S3 ne change que l'infrastructure.
- **Kubernetes** : `deploy/k8s/` reprend les mêmes services (Kustomize, avec une base et des surcouches). Pour qu'il ne prenne pas de retard sur Compose, la CI valide les deux à chaque PR (`docker compose config`, kubeconform et kube-linter), et les tests e2e et ZAP tournent sur la pile Compose.
- **Conteneurs durcis** : images minimales, utilisateur non root, système de fichiers en lecture seule, aucune capacité Linux superflue; Hadolint dans la CI.
- **Réseaux séparés** : PostgreSQL et ClamAV ne sont pas exposés à l'extérieur; le Worker n'a pas d'accès Internet.
- **Secrets** : jamais dans le dépôt; fichiers de secrets Docker (et `Secret` Kubernetes) fournis au démarrage.
- **Sauvegardes** : sauvegarde chiffrée et testée de la base et du stockage, même en local, puisqu'il s'agit de données d'enfants (Loi 25).

---

## 13. Choix ouverts et recommandations

| # | Question | Options | Recommandation |
|---|---|---|---|
| 1 | ✅ **Isolation des garderies** | Décidé : base partagée, installation dédiée possible plus tard pour une très grosse garderie (section 8.2). | — |
| 2 | ✅ **Qui configure les rôles** | Décidé : chaque garderie, seulement par son administrateur (section 5). | — |
| 3 | ✅ **Accès de soutien** | Décidé : « en tant que », lecture seule, fin après 5 minutes d'inactivité, sans autorisation préalable de la garderie mais journalisé, droits séparés selon le type de soutien (section 6.5). | Garder aussi une durée maximale absolue (1 heure, réglable). |
| 4 | ✅ **Forme de la couche application** | Décidé : un gestionnaire par cas d'utilisation, regroupés par fonctionnalité, avec décorateurs (autorisation, validation, audit). Sans MediatR (licence commerciale depuis 2025) : un petit répartiteur maison. | — |
| 5 | ✅ **Style d'API** | Décidé : API minimales, **bien rangées** (section 3.1). | — |
| 6 | **Lectures** | Tout passer par les dépôts · des classes de lecture dédiées aux écrans | **Écritures par les dépôts, lectures par des classes dédiées.** Pour modifier, on charge l'objet métier complet (ex. un `Enfant` avec ses règles) par son dépôt. Pour afficher un écran, une classe de lecture (ex. `IJournalLectures.JourneePourParentAsync`) va chercher seulement les colonnes affichées, directement dans le format de l'écran. Plus rapide, et chaque public a son format : celui du parent n'a même pas de champ pour les notes au dossier. Les **formats de lecture (DTO) et les interfaces des classes de lecture sont définis dans la couche application**; leurs implémentations (requêtes EF Core) sont dans l'infrastructure. L'API renvoie ces DTO tels quels. |
| 7 | ✅ **Identité** | Décidé : ASP.NET Core Identity (passkeys, 2FA), plus des fournisseurs externes configurables dans l'application, au minimum Microsoft, liés à un compte interne (section 6.7). | — |
| 8 | ✅ **Tâches de fond** | Décidé : processus `Nidly.Worker` séparé dès le départ. | — |
| 9 | ✅ **Dépôt** | Décidé pour le moment : un seul dépôt (backend, frontend, e2e). | — |
| 10 | ✅ **Projets par couche** | Décidé : un projet par couche, avec un dossier par fonctionnalité (plus le projet propre à PostgreSQL, section 8.1). Une couche sera découpée par domaine métier seulement si elle devient trop grosse. | — |
| 11 | **Réaction aux actions automatisées** | Journaliser seulement · ralentir · bloquer | **Réaction progressive** (section 6.6) : journaliser, puis ralentir, puis réauthentifier, puis suspendre la session avec alerte. Seuils réglés d'abord en mode observation, pour éviter de bloquer une éducatrice rapide. |
| 12 | ✅ **Hébergement** | Décidé : en local avec Docker Compose pour le moment; manifestes Kubernetes maintenus au cas où (section 12.3). | — |
| 13 | ✅ **2FA** | Décidé : obligatoire par défaut pour le personnel, réglable par garderie, toujours obligatoire pour la direction et l'administration (section 6.7). | — |
| 14 | ✅ **Langues** | Décidé : multilingue, langue par défaut par garderie, préférence de langue par utilisateur (section 12.2). | — |
| 15 | ✅ **Mode hors ligne** | Décidé : prévu dès le départ, avec file de commandes et synchronisation (section 9). | — |
| 16 | ✅ **Délai des prévisions** | Décidé : la veille à 18 h par défaut, réglable par garderie puis par installation (section 12.1). | — |

---

## 14. Prochaines étapes proposées

1. Valider cette proposition et les choix de la section 13. Les questions à valider sur le terrain sont dans `docs/QUESTIONS_GARDERIE_PILOTE.md`.
2. Créer le squelette : solution, projets vides, `Directory.Build.props` avec les analyseurs stricts, Aspire, tests d'architecture, CI (build, linters, tests, couverture, CodeQL).
3. Implémenter les garderies, les affectations, les droits, les rôles par défaut avec leurs garde-fous et le pipeline de décorateurs, puis un premier cas d'utilisation complet (F1 : inviter un tuteur et le lier à un enfant), de la base jusqu'à l'écran, avec tous les types de tests. Ce premier parcours sert de modèle pour les suivants.
