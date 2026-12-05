# Hunter : Le Jugement — Assistant de jeu (5e édition)

Application web autonome en fichier unique destinée à la création de personnages et à l'assistance en partie pour le jeu de rôle **Hunter : Le Jugement** (*Hunter: The Reckoning* — 5e édition, traduction française officielle d'Arkhane Asylum Publishing).

---

## Utilisation

Ouvrez simplement le fichier [`index.html`](index.html) dans n'importe quel navigateur web moderne (Chrome, Firefox, Edge, Safari, etc.).

- **Aucune installation requise** : tout le code (HTML5, CSS3, JavaScript) est contenu dans `index.html`.
- **Sauvegarde locale** : vos fiches sont enregistrées automatiquement dans le `localStorage` du navigateur, avec gestion multi-personnages et import/export au format JSON.
- **Impression** : une feuille de style dédiée (`@media print`) permet d'imprimer la fiche ou de l'exporter en PDF depuis le navigateur.

---

## Fonctionnalités

### 1. Création & fiche de personnage
- **Identité & Concept** : Nom du Chasseur, Concept, Nom de la Cellule, Ambition, Désir et Attache (*Touchstone*).
- **Credo & Pulsion** :
  - Sélection parmi les 5 *credo* officiels : *Entreprenant*, *Croyant*, *Investigateur*, *Martial*, *Clandestin*.
  - Sélection parmi les 7 *Pulsions* officielles : *Curiosité*, *Vengeance*, *Serment*, *Cupidité*, *Orgueil*, *Envie*, *Expiation*, avec affichage de leur condition de *Rédemption*.
- **Attributs & Compétences** :
  - Sélection par points cliquables (`● ● ● ○ ○`) sans saisie manuelle au clavier.
  - Validation en direct de la répartition des Attributs (`1×4`, `3×3`, `4×2`, `1×1`) et des Compétences selon le package choisi (*Touche-à-tout*, *Équilibré*, *Spécialiste*).
  - Sélection des spécialités officielles dès `1+` (avec indication des spécialités automatiques pour *Artisanat*, *Représentation*, *Érudition* et *Sciences*).
- **Ascendants & Extras** : sélection selon la configuration de départ légale (`2 Ascendants + 1 Extra` ou `1 Ascendant + 2 Extras`) parmi les *Dotations*, *Aptitudes* et *Facultés*.
- **Avantages & Handicaps** : sélection parmi les *Atouts*, *Historiques* et *Handicaps* officiels (`7 points` d'Avantages et `2 points` de Handicaps).
- **Modèles rapides** : archétypes préconfigurés conformes aux règles pour démarrer immédiatement.

### 2. Table de jeu & lanceur de dés
- **Suivi interactif** :
  - Jauges de **Santé** (`Vigueur + 3`, ou `-1` avec *Malédiction de vieillesse*) et de **Volonté** (`Sang-froid + Résolution`) avec dégâts superficiels (`/`) et aggravés (`X`), plus indication d'**Affaiblissement** (`-2 dés`).
  - Jauges collectives de **Détresse de la cellule** (`1–5`) et de **Danger de la cellule** (`0–5`), ainsi que suivi de l'état de **Désespoir** et de sa **Rédemption**.
- **Lanceur de dés d10 officiel (Système du Conteur)** :
  - Calcul du groupement (`Attribut + Compétence + modificateurs + Spécialité`) ou armement rapide en cliquant sur un trait de la fiche.
  - Gestion des **dés de Détresse** (liés au niveau de *Détresse* de la cellule), des **victoires critiques** (paires de `10`), de la **Relance de Volonté** (jusqu'à 3 dés ordinaires ratés), de **Viser trop haut** (`+1` Danger par `1` de Détresse) et du **Désespoir**.
  - Journal des jets de la session et effets sonores générés via la Web Audio API.

### 3. Règles officielles
- Onglet aide-mémoire résumant le *Système du Conteur*, les jauges et dégâts, les champs d'action des *credo* et les conditions de *Rédemption* des *Pulsions*.

### 4. Gestion de l'expérience
- Historique des gains selon les exemples de récompenses officiels, avec total acquis, total dépensé et solde disponible.
- Calcul des coûts de progression officiels pour les attributs, compétences, spécialités, Ascendants, Extras et Avantages.
- Les entrées sont sauvegardées avec la fiche dans le navigateur et dans les exports JSON.

---

## Structure du projet

- `index.html` : application complète (interface, styles, données officielles et moteur de règles).
- `AGENTS.md` : consignes techniques, ergonomiques et règles officielles à respecter pour le développement du projet.
- `Hunter V5 - Le Jugement.md` : document de référence des règles et de la traduction française officielle.
