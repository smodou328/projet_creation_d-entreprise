# JàngConnect

> **« Apprendre, partager, économiser. »**  
> Application web étudiante pour vendre, acheter et échanger du matériel d'études (livres, calculatrices, ordinateurs/accessoires, anciens sujets et documents pédagogiques autorisés).

📖 **Architecture détaillée & règles de la charte :** consultez [ARCHITECTURE.md](./ARCHITECTURE.md).  
📋 **Plan de travail des 6 membres (semaines 1 à 4) :** consultez [PLAN_DE_TRAVAIL.md](./PLAN_DE_TRAVAIL.md).

---

## 1. Prérequis (coût 0 FCFA)

* **Windows + Laragon** (usage gratuit pour projet d'école)
* **PHP 8.3+** (`php -v`)
* **MySQL 9.6** (archive Windows décompressée dans `bin/mysql` de Laragon et sélectionnée dans le menu MySQL)
* **Composer** & **Node.js / npm**
* **Git**

---

## 2. Installation du projet (sur chaque PC de l'équipe)

1. **Cloner le dépôt et se placer dans le dossier :**
   ```powershell
   git clone <URL_DU_DEPOT_GITHUB>
   cd jangconnect
   ```

2. **Installer les dépendances PHP et JavaScript :**
   ```powershell
   composer install
   npm install
   ```

3. **Configurer l'environnement (`.env`) :**
   ```powershell
   Copy-Item .env.example .env
   php artisan key:generate
   ```
   > **Important :** ne jamais pousser le fichier `.env` sur GitHub.

   Ouvrez `.env` et configurez la base MySQL `jangconnect` (préalablement créée dans Laragon) :
   ```env
   APP_NAME="JàngConnect"
   APP_LOCALE=fr

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=jangconnect
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. **Lier le stockage public et initialiser la base de données :**
   ```powershell
   php artisan storage:link
   php artisan migrate --seed
   ```
   *(Pour réinitialiser complètement la base de démo avant une soutenance : `php artisan migrate:fresh --seed`).*

---

## 3. Lancement en local et démo sur téléphone

### Développement sur PC (2 terminaux)
* **Terminal 1 (Tailwind CSS / Vite) :**
  ```powershell
  npm run dev
  ```
* **Terminal 2 (Serveur Laravel) :**
  ```powershell
  php artisan serve
  ```
L'application est accessible sur `http://127.0.0.1:8000`.

### Démo sur téléphone (via partage de connexion + QR code)
```powershell
npm run build
php artisan serve --host=0.0.0.0
```
Ouvrez `http://<ADRESSE_IP_DU_PC>:8000` sur le téléphone (ou via `ngrok` en option).

---

## 4. Organisation de l'équipe (6 Lots & Binômes)

| Lot | Périmètre | Branche Git | Binôme de secours |
| :---: | :--- | :--- | :---: |
| **Lot 1** | Coordination, charte & maquettes Figma, slides | *(Figma / Trello / Canva)* | Lot 5 |
| **Lot 2** | Socle Laravel, MySQL, auth, profils, layout & composants Blade | `lot-2-socle` | Lot 6 |
| **Lot 3** | Publication, compression photos (`PhotoService`), PDF, mes annonces | `lot-3-annonces` | Lot 4 |
| **Lot 4** | Accueil, recherche/filtres Livewire, fiche produit, WhatsApp, favoris | `lot-4-catalogue` | Lot 3 |
| **Lot 5** | Paiement simulé, commission 5 %, échanges, boosts, avis | `lot-5-transactions` | Lot 1 |
| **Lot 6** | Admin (`/admin`), modération, signalements, seeders, démo téléphone | `lot-6-admin` | Lot 2 |

### Règles Git
* **Branches principales :** `main` (version stable pour la démo) et `dev` (intégration).
* **Messages de commit :** courts, en français, préfixés par le lot :  
  `Lot 3 : compression des photos à l'envoi`
* **Après chaque `git pull` :**
  ```powershell
  composer install
  npm install
  php artisan migrate
  ```

---

## 5. RÈGLES OBLIGATOIRES — Respect de la charte & Définition de « Terminé »

**Tout membre de l'équipe doit impérativement respecter la charte graphique** définie dans la section 3 de [ARCHITECTURE.md](./ARCHITECTURE.md).

### Checklist obligatoire avant toute Pull Request vers `dev`

Le relecteur **doit refuser la PR** si l'un de ces points n'est pas respecté :

- [ ] **Zéro couleur codée en dur** dans les vues Blade/Livewire : utiliser uniquement les tokens Tailwind du bloc `@theme` (`bg-jang-bleu`, `text-jang-bleu-clair`, `bg-jang-orange`, `bg-jang-fond`, `text-jang-texte`, `font-titre`, `font-texte`).
- [ ] **Règle de l'orange (`#FF6B2C`) :** **un seul élément orange maximum par écran** ; jamais de texte orange sur fond clair ; jamais de texte blanc sur fond orange (toujours `text-jang-texte` `#172B4D`).
- [ ] **Polices et hiérarchie :** `Poppins` (600/700) pour titres/boutons/prix et `Inter` (400/500) pour les textes/formulaires/tableaux (`14 px` minimum).
- [ ] **Vagues décoratives :** présentes uniquement sur l'accueil, le pied de page et la connexion — **absentes** du catalogue et des formulaires.
- [ ] **Mobile-first & Accessibilité :** écran testé en `360 px` de large sur téléphone, boutons d'au moins `44 px` de hauteur, `alt` sur chaque photo.
- [ ] **Langue et formats :** 100 % en français (validation incluse), montants affichés en FCFA (`12 500 FCFA`), dates au format `06/12/2026`.
- [ ] **Sécurité & données :** pas de `.env` poussé, validation par `FormRequest`, autorisations par middleware/policy, numéro WhatsApp visible uniquement aux connectés.
- [ ] **Tests croisés :** testé par un autre membre + carte Trello déplacée dans **Fait**.
