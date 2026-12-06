# Architecture du projet — JàngConnect

> **Slogan :** « Apprendre, partager, économiser. »  
> **Signature :** « JàngConnect, la plateforme des étudiants malins ! »  
> **Référence :** Cahier des charges – JàngConnect (prototype à coût 0 FCFA, équipe de 6 membres, 4 semaines).

---

## 1. Choix d'architecture : Monolithe modulaire Laravel

Le projet rassemble **le backend et le frontend dans une seule application Laravel** (sans API REST ni frontend SPA séparé) :

* **Backend :** Laravel (PHP), Eloquent ORM, Form Requests, Policies, Middlewares, Services, MySQL 9.6.
* **Frontend :** Vues Blade + composants **Livewire** (Volt / Flux) + Tailwind CSS + Chart.js (tableau de bord admin).
* **Pourquoi ce choix :**
  * Un seul dépôt GitHub et un déploiement local instantané sur le PC de démo (`Laragon` + `php artisan serve`).
  * Chaque membre porte un lot fonctionnel complet, de l'interface jusqu'à la base de données.
  * Livewire assure la réactivité sans rechargement de page (filtres de recherche, aperçu de photos, paiement simulé) sans multiplier les projets.
* **Évolution future (hors périmètre du prototype) :** une future application mobile native Android ou un paiement réel par API Wave/agrégateur (après immatriculation NINEA/RCCM) pourra exposer `routes/api.php` tout en réutilisant les mêmes Modèles, Services et Policies.

---

## 2. Architecture globale en couches

```text
+-----------------------------------------------------------------------+
|  CLIENTS (Mobile-first 360 px Android / Chrome & Edge Desktop)        |
|  Accès démo sur téléphone : QR code -> http://<IP-PC>:8000 (ou ngrok) |
+-----------------------------------+-----------------------------------+
                                    | HTTP / HTTPS (Blade + Livewire)
                                    v
+-----------------------------------------------------------------------+
|  APPLICATION LARAVEL (Laragon / PC de démo)                           |
|                                                                       |
|  1. Routage & Sécurité                                                |
|     - routes/web.php (21 routes déclarées dès le Lot 2)               |
|     - Middlewares : auth (étudiants), admin (/admin/*), CSRF          |
|     - Policies : AnnoncePolicy (erreur 403 si non-propriétaire)       |
|     - Form Requests : StoreAnnonceRequest, etc.                       |
|                                                                       |
|  2. Présentation (Frontend intégré)                                   |
|     - Blade + Livewire (Volt / Flux) + Tailwind CSS (@theme app.css)  |
|     - Composants partagés : layout, x-carte-annonce, x-prix, badge... |
|     - Chart.js pour /admin                                            |
|                                                                       |
|  3. Logique Métier                                                    |
|     - Contrôleurs (app/Http/Controllers) & Livewire (app/Livewire)    |
|     - app/Services/PhotoService.php (Intervention Image < 300 Ko)     |
|     - DB::transaction pour paiement simulé, boosts et échanges        |
|     - config/jangconnect.php (catégories, commission 5 %, boosts)     |
|     - app/Enums/ (statuts annonces, commandes, échanges, rôles...)    |
|                                                                       |
|  4. Accès aux Données                                                 |
|     - Modèles Eloquent (9 modèles + scopes de filtres et recherche)   |
+------------------+--------------------------------+-------------------+
                   | SQL                            | Disque public
                   v                                v
+----------------------------------+   +--------------------------------+
|  MySQL 9.6 (base jangconnect)    |   |  storage/app/public            |
|  9 tables, migrations, seeders   |   |  (lié via public/storage)      |
+----------------------------------+   +--------------------------------+

  Sortie externe : Lien WhatsApp wa.me/221XXXXXXXXX (message prérempli)
```

---

## 3. RÈGLE OBLIGATOIRE : Respect strict de la charte graphique

> **ATTENTION — RÈGLE IMPOSÉE À TOUS LES MEMBRES (LOTS 1 À 6) :**  
> Aucune Pull Request vers `dev` ne doit être validée si elle ne respecte pas **à 100 %** la charte graphique de la section 4 du cahier des charges.

### 3.1 Palette et polices centralisées (`resources/css/app.css`)

Toutes les couleurs et polices sont déclarées **une seule fois** dans le bloc `@theme` de `resources/css/app.css` (Lot 2) :

```css
@theme {
    --color-jang-bleu: #003B7A;
    --color-jang-bleu-clair: #2563EB;
    --color-jang-orange: #FF6B2C;
    --color-jang-fond: #F5F8FC;
    --color-jang-texte: #172B4D;
    --font-titre: "Poppins", sans-serif;
    --font-texte: "Inter", sans-serif;
}
```

* **Interdiction absolue de coder des couleurs en dur** dans les vues Blade ou composants Livewire (pas de `#003B7A`, `bg-blue-600`, `text-orange-500`, etc.). Utiliser uniquement les classes utilitaires de la charte : `bg-jang-bleu`, `text-jang-bleu-clair`, `bg-jang-orange`, `bg-jang-fond`, `text-jang-texte`, `font-titre`, `font-texte`.

### 3.2 Règles de couleurs et seuils de contraste WCAG (minimum 4,5 : 1)

| Rôle | Token / Code | Usage autorisé | Texte posé dessus |
| :--- | :--- | :--- | :--- |
| **Bleu principal** | `jang-bleu` (`#003B7A`) | En-tête, boutons principaux, titres, « Jàng » du logo | Blanc (`11 : 1`) |
| **Bleu clair** | `jang-bleu-clair` (`#2563EB`) | Liens, onglet actif, icônes, « Connect » du logo | Blanc (`5,2 : 1`) ou sur fond clair (`4,9 : 1`) |
| **Orange (accent)** | `jang-orange` (`#FF6B2C`) | Badge « Sponsorisée », bouton « Acheter », compteur de notifications | **Texte foncé `#172B4D` (`5 : 1`) uniquement** |
| **Fond clair** | `jang-fond` (`#F5F8FC`) | Fond des pages et des cartes | Texte foncé `#172B4D` (`13 : 1`) |
| **Texte** | `jang-texte` (`#172B4D`) | Titres et textes courants | — |

**Interdictions strictes sur l'orange (`#FF6B2C`) :**
1. **Un seul élément orange par écran** (l'orange signale une action ou une mise en avant importante, jamais une décoration).
2. **Ne jamais écrire en texte orange sur le fond clair** (`2,7 : 1`, illisible).
3. **Ne jamais poser de texte blanc sur un fond orange** (`2,8 : 1`, illisible) : toujours utiliser `text-jang-texte` (`#172B4D`).

### 3.3 Typographies, icônes et éléments graphiques

* **Polices (chargées gratuitement via Google Fonts ou Bunny Fonts) :**
  * `Poppins` (graisses `600` et `700`) : titres, boutons, prix — mobile : titre de page `24 px`, titre de section `18 px`, bouton `16 px`.
  * `Inter` (graisses `400` et `500`) : textes courants, formulaires, tableaux — mobile : texte `16 px`, petits textes `14 px` minimum.
* **Icônes :** au trait, coins arrondis, en bleu clair (`Achat`, `Vente`, `Échange`, `Études` + Heroicons fournies avec Flux).
* **Vagues décoratives :** deux bandes ondulées (bleu principal et bleu clair) réservées au bandeau d'accueil, au pied de page, à l'écran de connexion et aux slides — **jamais** sur les pages de contenu (catalogue, formulaires).
* **Logo & favicon :** exports SVG/PNG du Lot 1 rangés dans `public/images/brand/` (logo principal, logo carré fond bleu/blanc, favicon).

### 3.4 Ergonomie mobile-first, accessibilité et formats

* **Mobile d'abord :** conçu pour `360 px` de large, utilisable aussi sur ordinateur (Chrome Android, Chrome & Edge Desktop).
* **Accessibilité :** boutons d'au moins `44 px` de haut (`min-h-[44px]`), attribut `alt` descriptif sur chaque photo.
* **Langue et formats :** 100 % en français (y compris les messages de validation), prix en FCFA avec séparateur de milliers (`12 500 FCFA`), dates au format `06/12/2026`.

---

## 4. Arborescence du projet et répartition par Lots

```text
jangconnect/
├── config/
│   └── jangconnect.php                 # [Lot 2] Catégories, taux commission (0.05), prix boosts (500 / 1000)
├── app/
│   ├── Enums/                          # [Lot 2] Statuts (annonces, commandes, échanges), types, rôles
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/                   # [Lot 2] Kit de démarrage / Fortify
│   │   │   └── Admin/                  # [Lot 6] Dashboard, modération, signalements, utilisateurs
│   │   ├── Middleware/                 # [Lot 2] AdminMiddleware (protection /admin/*)
│   │   └── Requests/                   # [Lot 3] Form Requests (ex: StoreAnnonceRequest)
│   ├── Livewire/
│   │   └── Actions/                    # [Lot 2+] Actions et composants Livewire (Lots 2 à 6)
│   ├── Models/                         # [Lot 2] 9 modèles Eloquent (+ scopes au Lot 4)
│   ├── Policies/                       # [Lot 3] AnnoncePolicy (propriétaire uniquement)
│   └── Services/                       # [Lot 3, réutilisé Lot 2] PhotoService (max 1200 px, < 300 Ko)
├── database/
│   ├── factories/                      # [Lot 6] Factories pour données de démo
│   ├── migrations/                     # [Lot 2] 9 tables MySQL 9.6 (snake_case sans accents)
│   └── seeders/                        # [Lot 6] DatabaseSeeder (8 étudiants, 30 annonces, 3 comptes démo)
├── public/
│   └── images/brand/                   # [Lot 1 -> Lot 2] Logos SVG/PNG et favicon
├── resources/
│   ├── css/app.css                     # [Lot 2] Bloc @theme de la charte graphique
│   └── views/
│       ├── components/                 # [Lot 2 & 4] Layout commun, x-carte-annonce, bouton, badge, x-prix
│       ├── errors/                     # [Lot 2] 404.blade.php
│       ├── flux/                       # [Lot 2] Composants Flux UI du kit
│       ├── livewire/
│       │   ├── auth/                   # [Lot 2] Traduits en français et mis à la charte
│       │   ├── settings/               # [Lot 2] Profil étudiant complété & traduit
│       │   ├── annonces/               # [Lot 3] Aperçu photos avant envoi
│       │   ├── catalogue/              # [Lot 4] Recherche & filtres sans rechargement
│       │   ├── transactions/           # [Lot 5] Paiement simulé & boost
│       │   └── admin/                  # [Lot 6] Composants admin
│       ├── partials/                   # [Lot 2] Head (Poppins/Inter, favicon), navigation
│       ├── vendeurs/                   # [Lot 2] Profil public vendeur (/vendeurs/{user})
│       ├── annonces/                   # [Lot 3 & 4] Publier, modifier, mes-annonces, catalogue, fiche, favoris
│       ├── transactions/               # [Lot 5] Paiement, mes-achats, mes-ventes, échanges, booster
│       └── admin/                      # [Lot 6] Tableau de bord, modération, signalements, utilisateurs
└── routes/
    └── web.php                         # [Lot 2] Déclaration des 21 routes dès la semaine 1
```

---

## 5. Cartographie des 21 pages et routes

| Route | Page | Accès | Lot |
| :--- | :--- | :--- | :---: |
| `/` | Accueil : catégories, annonces sponsorisées, annonces récentes | Tous | 4 |
| `/recherche` | Résultats, filtres combinables et tri (pagination 20) | Tous | 4 |
| `/annonces/{annonce}` | Fiche produit (galerie, vendeur, WhatsApp, acheter/échanger/signaler) | Tous | 4 |
| `/favoris` | Mes favoris | Étudiant (`auth`) | 4 |
| `/register` | Création de compte (kit complété : téléphone, université, filière, niveau) | Visiteur | 2 |
| `/login` | Connexion (kit de démarrage en français) | Visiteur | 2 |
| `/settings/profile` | Mon profil (kit complété avec champs étudiant + photo) | Étudiant (`auth`) | 2 |
| `/vendeurs/{user}` | Profil public d'un vendeur : annonces, avis, badge « Étudiant vérifié » | Tous | 2 |
| `404` | Page introuvable (`resources/views/errors/404.blade.php`) | Tous | 2 |
| `/publier` | Créer une annonce (+ PDF si document pédagogique) | Étudiant (`auth`) | 3 |
| `/annonces/{annonce}/modifier` | Modifier une annonce | Propriétaire (`AnnoncePolicy`) | 3 |
| `/mes-annonces` | Mes annonces classées par statut | Étudiant (`auth`) | 3 |
| `/paiement/{annonce}` | Paiement simulé (Wave, Orange Money, Free Money) + 5 % commission | Étudiant (`auth`) | 5 |
| `/mes-achats` | Historique des achats + confirmation de réception + note vendeur | Étudiant (`auth`) | 5 |
| `/mes-ventes` | Historique des ventes et montants reçus | Étudiant (`auth`) | 5 |
| `/echanges` | Propositions d'échange reçues et envoyées | Étudiant (`auth`) | 5 |
| `/booster/{annonce}` | Choix de formule (3j / 7j) et paiement simulé | Propriétaire | 5 |
| `/admin` | Tableau de bord et statistiques (Chart.js) | Admin (`admin`) | 6 |
| `/admin/moderation` | Validation des documents pédagogiques (aperçu PDF), annonces masquées | Admin (`admin`) | 6 |
| `/admin/signalements` | Traitement des signalements | Admin (`admin`) | 6 |
| `/admin/utilisateurs` | Liste des utilisateurs, badge « Étudiant vérifié », promotion admin | Admin (`admin`) | 6 |

---

## 6. Modèle de données (9 tables MySQL 9.6)

Conventions : noms de tables au pluriel `snake_case` sans accents, montants en FCFA **entiers**, horodatage `created_at` / `updated_at` sur chaque table.

1. **`users`** : étudiant ou admin (`telephone` format `221XXXXXXXXX`, `universite`, `filiere`, `niveau` L1–M2, `photo`, `role` `etudiant`/`admin`, `verifie`, `note_moyenne`, `nb_avis`).
2. **`annonces`** : article (`user_id`, `titre`, `description`, `categorie`, `type` `vente`/`echange`/`les_deux`, `prix`, `etat` `neuf`/`tres_bon`/`bon`/`use`, `universite`, `filiere`, `pdf`, `statut`, `sponsorisee_jusqu_au`, `nb_vues`).
   * Cycle de statut : `en_attente_validation` (documents pédagogiques uniquement) → `disponible` → `reservee` → `vendue` (ou `masquee` par un admin).
3. **`annonce_photos`** : photos d'une annonce (`annonce_id`, `chemin`, `ordre` de 1 à 4).
4. **`favoris`** *(préciser `protected $table = 'favoris';` dans le modèle)* : pivot (`user_id`, `annonce_id`).
5. **`commandes`** : achat (`annonce_id`, `acheteur_id`, `vendeur_id`, `prix`, `commission`, `montant_vendeur`, `moyen_paiement`, `reference` ex. `JC-2026-0001`, `statut` `payee`/`remise_confirmee`/`annulee`, `confirmee_le`).
   * Règle : `commission = arrondi(prix * taux_commission)` et `montant_vendeur = prix - commission`.
6. **`echanges`** : troc (`annonce_demandee_id`, `annonce_proposee_id`, `demandeur_id`, `proprietaire_id`, `message`, `statut` `en_attente`/`acceptee`/`refusee`).
7. **`boosts`** : sponsorisation (`annonce_id`, `user_id`, `formule` `3j`/`7j`, `prix`, `moyen_paiement`, `debut`, `fin`).
8. **`signalements`** : modération (`annonce_id`, `user_id`, `motif` `arnaque`/`contenu_interdit`/`doublon`/`autre`, `commentaire`, `statut` `ouvert`/`traite`).
9. **`avis`** *(préciser `protected $table = 'avis';` dans le modèle)* : note après achat (`commande_id`, `vendeur_id`, `auteur_id`, `note` 1 à 5, `commentaire`).

---

## 7. Règles d'ingénierie, sécurité et Git

* **Secrets :** ne jamais commiter `.env`. Partir de `.env.example`.
* **Validation & fichiers :** toute soumission passe par une `FormRequest` (photos ≤ 5 Mo avant compression, PDF ≤ 10 Mo) puis `PhotoService` (`< 300 Ko`, max `1 200 px` de large).
* **Données personnelles :** le numéro WhatsApp d'un vendeur n'est affiché qu'aux utilisateurs connectés (`@auth`). Aucune vraie donnée personnelle dans les seeders.
* **Base de données :** toute modification passe par une **nouvelle migration** validée en point d'équipe (jamais de modification manuelle dans HeidiSQL/phpMyAdmin).
* **Branches Git :** `main` (démo stable) ← `dev` (intégration) ← `lot-2-socle`, `lot-3-annonces`, `lot-4-catalogue`, `lot-5-transactions`, `lot-6-admin`.
* **Binômes de secours :** Lots `1 ↔ 5`, Lots `2 ↔ 6`, Lots `3 ↔ 4`.
