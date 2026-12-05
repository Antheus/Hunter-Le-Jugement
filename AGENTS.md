# Consignes du projet — Assistant *Hunter : Le Jugement* (5e édition)

## 1. Contraintes techniques & architecture

- **Fichier unique autonome** : tout le code (HTML5, CSS3, JavaScript) doit être contenu dans un seul fichier (`index.html`) afin de permettre une utilisation directe en local sans serveur ni installation.
- **Design & ergonomie** : interface moderne, soignée et *responsive* (ordinateur, tablette, mobile), dans l'esthétique du *Monde des Ténèbres* / *Hunter*.
- **Ressources externes & CDN** : les liens externes sur internet sont autorisés, notamment vers des **CDN publics** (comme https://cdnjs.com/) pour des bibliothèques, des polices (ex. Google Fonts) ou des images.
- **Persistance** : sauvegarde automatique locale dans le navigateur (`localStorage`), gestion multi-personnages et import/export de fiches au format JSON.

---

## 2. Règles d'ergonomie & de saisie

- **Aucune saisie manuelle au clavier pour les valeurs prédéfinies** (qu'il s'agisse de nombres ou de chaînes de caractères comme les spécialités) :
  - **Scores (Attributs & Compétences)** : sélection par **points cliquables** (`● ● ● ○ ○`), sans liste déroulante redondante.
  - **Éléments prédéfinis** (*credo*, *Pulsions*, *packages de compétences*, *spécialités*, *Ascendants*, *Extras*, *Avantages*, *Handicaps*) : sélection uniquement via **cartes cliquables, listes déroulantes ou cases à cocher**.
- **Saisie libre autorisée uniquement lorsque les règles n'imposent rien** : *Nom du Chasseur*, *Nom de la Cellule*, *Attache*, ou option personnalisée pour *Concept*, *Ambition* et *Désir*.

---

## 3. Fonctionnalités attendues

1. **Création & fiche de personnage** :
   - Identité (*Nom*, *Concept*, *Cellule*, *Ambition*, *Désir*, *Attaches*).
   - Choix du *credo* et de la *Pulsion* (avec sa condition de *Rédemption*).
   - Répartition des *Attributs* et des *Compétences* (+ *spécialités*) avec vérification en direct de la conformité aux règles.
   - Sélection des *Ascendants* et *Extras*, ainsi que des *Avantages* et *Handicaps*.
   - Modèles rapides conformes aux règles pour démarrer rapidement.
2. **Table de jeu & lanceur de dés** :
   - Suivi interactif de la *Santé*, de la *Volonté*, de la *Détresse de la cellule*, du *Danger de la cellule* et de l'état de *Désespoir*.
   - Lanceur de dés d10 officiel gérant le *groupement de dés*, la *difficulté*, la *spécialité*, les *dés de Détresse*, la *relance de Volonté*, *Viser trop haut* et le *Désespoir*, avec journal de session.
3. **Aide-mémoire des règles officielles** :
   - Onglet dédié résumant les mécaniques du *Système du Conteur*, les champs d'action des *credo* et les conditions de *Rédemption* des *Pulsions*.

---

## 4. Règles officielles & traduction française

- **Source de référence** : suivre strictement les règles officielles de *Hunter : The Reckoning* (5e édition) et la traduction française officielle d'Arkhane Asylum Publishing (`Hunter V5 - Le Jugement.md`).
- **Terminologie officielle** :
  - **Credo (5)** : *Entreprenant*, *Croyant*, *Investigateur*, *Martial*, *Clandestin*.
  - **Pulsion (7)** *(et non « Motivation »)* : *Curiosité*, *Vengeance*, *Serment*, *Cupidité*, *Orgueil*, *Envie*, *Expiation*, chacune accompagnée de sa condition de **Rédemption**.
  - **Attributs (9)** :
    - Physiques : *Force*, *Dextérité*, *Vigueur*.
    - Sociaux : *Charisme*, *Manipulation*, *Sang-froid*.
    - Mentaux : *Intelligence*, *Astuce*, *Résolution*.
  - **Compétences (27)** :
    - Physiques : *Armes à feu*, *Artisanat*, *Athlétisme*, *Bagarre*, *Conduite*, *Furtivité*, *Larcin*, *Mêlée*, *Survie*.
    - Sociales : *Animaux*, *Commandement*, *Empathie*, *Étiquette*, *Expérience de la rue*, *Intimidation*, *Persuasion*, *Représentation*, *Subterfuge*.
    - Mentales : *Érudition*, *Finances*, *Investigation*, *Médecine*, *Occultisme*, *Politique*, *Sciences*, *Technologie*, *Vigilance*.
  - **Ascendants & Extras** : classés en *Dotations*, *Aptitudes* et *Facultés*.
  - **Avantages** (*Atouts* & *Historiques*) et **Handicaps** officiels.
  - **Système du Conteur** : *Groupement de dés*, *Dés ordinaires*, *Dés de Détresse*, *Marge*, *Victoire critique*, *Viser trop haut*, *Désespoir*, *Affaiblissement*, *Attaches*.
- **Quotas de création de personnage** :
  - **Attributs** : `1×4`, `3×3`, `4×2`, `1×1`.
  - **Compétences** : choix d'un package (*Touche-à-tout*, *Équilibré*, *Spécialiste*) + spécialités dès `1+` (1 gratuite au choix + 1 gratuite automatique pour *Artisanat*, *Représentation*, *Érudition*, *Sciences*).
  - **Ascendants** : `2 Ascendants + 1 Extra` ou `1 Ascendant + 2 Extras`.
  - **Avantages & Handicaps** : `7 points` d'Avantages et `2 points` de Handicaps.
  - **Jauges dérivées** : `Santé = Vigueur + 3` (`-1` avec le handicap *Malédiction de vieillesse*) et `Volonté = Sang-froid + Résolution`.
- **Mécaniques de jeu** :
  - **Succès** sur `6+` ; chaque paire de `10` accorde `+2` réussites supplémentaires (`4` réussites au total par paire).
  - **Détresse (1–5)** : détermine le nombre de **dés de Détresse** ajoutés lors d'un appel à la *Pulsion* (dans le champ d'action du *credo*).
  - **Danger (0–5)** : revient à `0` en début de scénario ; augmente de `+1` par « 1 » sur dé de Détresse si le joueur choisit de **Viser trop haut** sur une victoire.
  - **Désespoir** : déclenché sur un « 1 » de Détresse en cas d'échec (ou si le joueur renonce à la victoire pour ne pas *Viser trop haut*), bloquant l'usage de la *Pulsion* jusqu'à la **Rédemption**.
  - **Relance de Volonté** : cocher 1 dégât superficiel de *Volonté* (ou convertir un `/` en `X` si la jauge est déjà pleine de superficiels) pour relancer jusqu'à 3 dés ordinaires ratés, avant de résoudre les « 1 » de Détresse.
  - **Affaiblissement** : jauge pleine $\rightarrow$ `-2 dés` aux groupements concernés.
