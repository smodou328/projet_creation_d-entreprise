# Plan de travail des 6 membres — JàngConnect

> **Durée :** 4 semaines (gel des fonctionnalités en fin de **Semaine 3**).  
> **Règle d'or :** Chaque membre porte un lot complet (de l'écran jusqu'aux données) et **respecte strictement la charte graphique** définie dans [ARCHITECTURE.md](./ARCHITECTURE.md).  
> **Suivi :** Tableau **Trello** (`À faire` / `En cours` / `Fait`) + **2 points d'équipe de 15 min/semaine** + groupe **WhatsApp** pour les blocages.

---

## 1. Vue d'ensemble sur 4 semaines (4 jalons)

| Membre / Lot | Semaine 1 | Semaine 2 | Semaine 3 *(Gel des fonctionnalités)* | Semaine 4 *(Corrections & Soutenance)* |
| :--- | :--- | :--- | :--- | :--- |
| **Membre 1 — Lot 1**<br>Coordination & Design | Charte, composants & maquettes Figma | Prototype cliquable Figma | Scénario de démo & slides Canva | Répétitions générales chronométrées |
| **Membre 2 — Lot 2**<br>Socle & Comptes | Laravel, MySQL 9.6, 21 routes, comptes, `@theme` | Profils, page vendeur, rôle admin | Composants partagés, aide aux autres lots | Corrections & tests |
| **Membre 3 — Lot 3**<br>Annonces | Stockage, `PhotoService` (< 300 Ko) | Formulaire « Publier » + PDF | « Mes annonces », modification, suppression, `AnnoncePolicy` | Corrections & tests |
| **Membre 4 — Lot 4**<br>Catalogue | `x-carte-annonce` & données fictives | Accueil `/` et fiche produit | Recherche/filtres Livewire, tri, favoris | Corrections & tests |
| **Membre 5 — Lot 5**<br>Transactions | Calcul commission (5 %) | Paiement simulé & commandes | Échanges, boosts (3j/7j), avis vendeur | Corrections & tests |
| **Membre 6 — Lot 6**<br>Admin & Mise en ligne | Seeders & données de démo | Tableau de bord `/admin` (Chart.js) | Modération, signalements, tests croisés | Mise en ligne locale, QR code, PC & vidéo de secours |
| **Jalon de fin de semaine** | **Maquettes validées & socle prêt** | **Achat simulé de bout en bout** | **Gel des fonctionnalités** | **Soutenance** |

> **En cas de retard du Lot 2 en Semaine 1 :** les Lots 3 à 6 avancent leurs vues Blade/Livewire avec des **données fictives écrites en dur**, puis branchent la base MySQL dès que `lot-2-socle` est fusionné dans `dev`.

---

## 2. Plan détaillé par membre

### Membre 1 — Lot 1 : Coordination, design UX/UI et démo
* **Responsable :** `À compléter`
* **Outils :** Figma, Canva, Trello, GitHub
* **Dépend de :** Aucun *(doit livrer dès la Semaine 1 pour débloquer l'équipe)*
* **Binôme de secours :** Membre 5 (Lot 5)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Créer le tableau Trello (`À faire` / `En cours` / `Fait`) et le dépôt GitHub, inviter les 6 membres.
  - [ ] Décliner la charte graphique dans Figma (boutons, cartes, badges, barre de navigation mobile).
  - [ ] Exporter le logo en SVG et PNG (logo principal, logo carré sur fond bleu et fond blanc, favicon) et les remettre au Lot 2 (`public/images/brand/`).
  - [ ] Maquetter dans Figma tous les écrans mobiles (accueil, recherche, fiche produit, publier, paiement, mes annonces, échanges, profil, administration) et les faire valider en point d'équipe.
* **Semaine 2 :**
  - [ ] Monter le prototype cliquable dans Figma (sert aussi de plan B pendant la soutenance).
  - [ ] Animer les 2 points d'équipe de 15 min/semaine et maintenir Trello à jour.
* **Semaine 3 :**
  - [ ] Rédiger le scénario de démonstration (acheteur Moussa, vendeuse Awa, administrateur) et préparer les comptes de démo avec le Lot 6.
  - [ ] Réaliser les slides dans Canva (problème, solution, démo, modèle économique, technologies, équipe).
* **Semaine 4 :**
  - [ ] Organiser 2 répétitions générales chronométrées pour tenir dans le temps imparti.

**Critères de validation :** chaque page des 21 routes a sa maquette mobile ; maquettes validées fin S1 ; répétition générale dans les temps.

---

### Membre 2 — Lot 2 : Socle technique, authentification et profils
* **Responsable :** `À compléter`
* **Branche Git :** `lot-2-socle`
* **Dépend de :** Lot 1 (charte & logos) — **prioritaire en Semaine 1**
* **Binôme de secours :** Membre 6 (Lot 6)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Vérifier PHP 8.3+, Laragon et MySQL 9.6 sur les postes ; configurer `.env` (MySQL `jangconnect`, français) et `.env.example`.
  - [ ] Créer les 9 migrations (section 6) et les 9 modèles Eloquent avec leurs relations (`$table` explicite pour `avis` et `favoris`).
  - [ ] Déclarer le bloc `@theme` dans `resources/css/app.css`, charger Poppins & Inter et installer le favicon.
  - [ ] Créer `config/jangconnect.php` (catégories, taux de commission `0.05`, prix boosts `500`/`1000`) et les Enums PHP dans `app/Enums/`.
  - [ ] Déclarer les **21 routes** dans `routes/web.php` avec des vues vides pour débloquer les autres lots.
  - [ ] Compléter les pages `/register`, `/login` (kit Fortify) avec `telephone`, `universite`, `filiere`, `niveau`, `photo`, `role`, `verifie`, et tout traduire en français.
* **Semaine 2 :**
  - [ ] Finaliser `/settings/profile` et la mise en page commune Blade (en-tête, barre de navigation en bas sur mobile, pied de page).
  - [ ] Créer `AdminMiddleware` pour `/admin/*` et protéger les routes étudiantes via `auth`.
  - [ ] Créer la page publique `/vendeurs/{user}` (annonces, avis, badge « Étudiant vérifié ») et `resources/views/errors/404.blade.php`.
* **Semaine 3 :**
  - [ ] Finaliser les composants Blade partagés (`bouton`, `champ`, `carte`, `badge`, `x-prix` affichant `12 500 FCFA`) et appuyer les autres lots.
* **Semaine 4 :**
  - [ ] Corrections issues des tests croisés et vérification de l'installation sur le PC de secours.

**Critères de validation :** inscription/connexion/profil OK ; `/admin` redirige un étudiant vers l'accueil ; tous les membres lancent le projet en suivant le `README.md`.

---

### Membre 3 — Lot 3 : Publication et gestion des annonces
* **Responsable :** `À compléter`
* **Branche Git :** `lot-3-annonces`
* **Dépend de :** Lot 2
* **Binôme de secours :** Membre 4 (Lot 4)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Installer `intervention/image` et exécuter `php artisan storage:link`.
  - [ ] Écrire `app/Services/PhotoService.php` (max `1 200 px` de large, compressé à `< 300 Ko`, enregistré sur disque `public` ; réutilisable par le Lot 2 pour la photo de profil).
* **Semaine 2 :**
  - [ ] Créer la page `/publier` : titre, catégorie, type (`vente`/`echange`/`les_deux`), prix, état, description, université, filière, 1 à 4 photos.
  - [ ] Ajouter la validation `StoreAnnonceRequest` (champs obligatoires, prix > 0 pour vente, images ≤ 5 Mo, PDF ≤ 10 Mo).
  - [ ] Intégrer l'aperçu des photos avant envoi avec Livewire (et possibilité d'en retirer une).
  - [ ] Gérer la catégorie « Documents pédagogiques » (PDF optionnel, case à cocher de certification, statut `en_attente_validation`).
* **Semaine 3 :**
  - [ ] Créer `/mes-annonces` avec onglets (`En attente`, `Disponibles`, `Réservées`, `Vendues`, `Masquées`).
  - [ ] Écrire `AnnoncePolicy` (seul le propriétaire modifie/supprime → erreur `403` sinon).
  - [ ] Créer `/annonces/{annonce}/modifier`, la suppression avec confirmation (et suppression des photos du disque), le passage en `vendue`/remise en ligne, et le bouton « Booster » vers le Lot 5.
* **Semaine 4 :**
  - [ ] Corrections et tests croisés (vérifier compression < 300 Ko et blocage 403).

**Critères de validation :** photo 4 Mo compressée < 300 Ko ; document pédagogique invisible avant validation admin ; modification par un tiers renvoie `403`.

---

### Membre 4 — Lot 4 : Catalogue, recherche et fiche produit
* **Responsable :** `À compléter`
* **Branche Git :** `lot-4-catalogue`
* **Dépend de :** Lots 2 et 3
* **Binôme de secours :** Membre 3 (Lot 3)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Créer le composant Blade partagé `x-carte-annonce` (photo, titre, prix en FCFA, état, université, badge orange « Sponsorisée ») avec des données fictives.
* **Semaine 2 :**
  - [ ] Construire l'accueil `/` (barre de recherche, 4 catégories, annonces sponsorisées actives en tête, annonces récentes).
  - [ ] Construire la fiche produit `/annonces/{annonce}` : galerie photos, description, état, vendeur (nom, badge, note moyenne), date de publication, compteur de vues.
  - [ ] Ajouter sur la fiche produit le bouton **Contacter sur WhatsApp** (`wa.me/221XXXXXXXXX` avec message prérempli, visible uniquement si connecté), les boutons **Acheter** / **Proposer un échange** (vers Lot 5) et **Signaler** (enregistrement dans `signalements`).
* **Semaine 3 :**
  - [ ] Créer `/recherche` en Livewire : mot-clé SQL `LIKE` (titre + description), filtres combinables en scopes Eloquent (catégorie, type, université, filière, état, prix min/max), tri (récentes, prix croissant/décroissant), annonces boostées en tête, pagination par 20.
  - [ ] Gérer les états vides (« Aucune annonce ne correspond à ta recherche ») et l'indicateur de chargement Livewire.
  - [ ] Implémenter l'ajout/retrait des favoris et la page `/favoris`.
* **Semaine 4 :**
  - [ ] Corrections, vérification mobile `360 px` et tests croisés.

**Critères de validation :** filtres combinés + tri sans erreur ; annonce boostée toujours en tête jusqu'à sa date de fin ; lien WhatsApp fonctionnel ; annonces `en_attente_validation` ou `masquee` jamais affichées.

---

### Membre 5 — Lot 5 : Transactions, paiement simulé, commission et boosts
* **Responsable :** `À compléter`
* **Branche Git :** `lot-5-transactions`
* **Dépend de :** Lots 3 et 4
* **Binôme de secours :** Membre 1 (Lot 1)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Préparer la logique de calcul de commission (`arrondi(prix * taux_commission)`) et de `montant_vendeur` en lisant `config/jangconnect.php`.
* **Semaine 2 :**
  - [ ] Créer `/paiement/{annonce}` (Livewire) : récapitulatif transparent (article, prix, commission 5 %, montant vendeur), mention claire **« Paiement simulé – démonstration »**, choix Wave / Orange Money / Free Money + téléphone.
  - [ ] Simuler l'écran « Paiement en cours » (2 s) puis écran de succès (`JC-2026-XXXX`).
  - [ ] Dans `DB::transaction` : créer la commande (`payee`) et passer l'annonce en `reservee` (bloquer l'achat si déjà réservée/vendue).
  - [ ] Créer `/mes-achats` et `/mes-ventes` (statut, date, prix, commission, montant vendeur) + bouton « J'ai reçu l'article » (`remise_confirmee` + annonce `vendue`).
* **Semaine 3 :**
  - [ ] Implémenter le système d'avis (1 à 5 étoiles après confirmation de réception, recalcul `note_moyenne` et `nb_avis` du vendeur).
  - [ ] Implémenter les échanges (`/echanges`) : proposer une de ses annonces + message, accepter/refuser ; si accepté, les 2 annonces passent en `reservee`.
  - [ ] Implémenter `/booster/{annonce}` : choix `3j` (500 FCFA) ou `7j` (1 000 FCFA), paiement simulé, ligne dans `boosts` et mise à jour de `sponsorisee_jusqu_au`.
* **Semaine 4 :**
  - [ ] Corrections et tests croisés sur tout le tunnel d'achat, d'échange et de boost.

**Critères de validation :** achat 4 000 FCFA → 200 FCFA commission / 3 800 FCFA vendeur ; impossible d'acheter une annonce réservée/vendue ; boost remonte l'annonce en tête immédiatement.

---

### Membre 6 — Lot 6 : Administration, modération, démo et mise en ligne
* **Responsable :** `À compléter`
* **Branche Git :** `lot-6-admin`
* **Dépend de :** Lots 2 à 5
* **Binôme de secours :** Membre 2 (Lot 2)

**Plan par semaine :**
* **Semaine 1 :**
  - [ ] Préparer les factories et `DatabaseSeeder` : 8 étudiants fictifs, 30 annonces réparties dans les 4 catégories (avec photos libres de droits ou prises par l'équipe), ventes, échanges, boosts, signalements + **3 comptes de démo** (acheteur Moussa, vendeuse Awa, administrateur).
* **Semaine 2 :**
  - [ ] Créer le tableau de bord `/admin` avec graphiques **Chart.js** (nombre d'utilisateurs, annonces par catégorie, ventes, total des commissions et des boosts).
* **Semaine 3 :**
  - [ ] Créer `/admin/moderation` (documents pédagogiques en attente avec aperçu PDF, Valider / Refuser avec motif, masquer/remettre en ligne toute annonce).
  - [ ] Créer `/admin/signalements` (liste des signalements ouverts, lien vers annonce, « Masquer l'annonce » / « Classer sans suite »).
  - [ ] Créer `/admin/utilisateurs` (liste, attribution badge « Étudiant vérifié », passage d'un compte en admin).
  - [ ] Organiser les **tests croisés** (chaque lot testé par un autre membre avec la liste de recette de la section 12 du cahier des charges).
* **Semaine 4 :**
  - [ ] Préparer la démo téléphone (`npm run build`, `php artisan serve --host=0.0.0.0`, partage de connexion, QR code vers IP du PC, `ngrok` en option).
  - [ ] Installer le projet complet sur un **second PC de secours** + exporter la base en `.sql`.
  - [ ] Enregistrer la veille une **vidéo de secours** (2 à 3 min) et lancer `php artisan migrate:fresh --seed` la veille au soir.

**Critères de validation :** document refusé invisible ; chiffres `/admin` exacts ; démo fonctionnelle via QR code ; `php artisan migrate:fresh --seed` opérationnel en 1 commande.

---

## 3. Définition de « Terminé » pour chaque tâche

Une tâche (carte Trello) passe dans la colonne **Fait** uniquement si :
1. Le code est fusionné dans `dev` après relecture d'un autre membre.
2. La fonctionnalité respecte **100 % la charte graphique** ([ARCHITECTURE.md](./ARCHITECTURE.md)).
3. L'écran a été testé sur **téléphone** (`360 px` de large).
4. La fonctionnalité a été testée par **un autre membre** de l'équipe (test croisé).
