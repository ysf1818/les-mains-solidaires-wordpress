# Les Mains Solidaires — Site Web Associatif (WordPress)

> **Projet réalisé dans le cadre d'un Travail Pratique — BUT Métiers du Multimédia et de l'Internet (MMI)**  
> **Établissement :** IUT de Sénart-Fontainebleau (Université Paris-Est Créteil)  
> **Année universitaire :** 2026–2027

Site vitrine complet développé sous **WordPress** en environnement local, conçu pour présenter les missions, les actions de terrain et les actualités de l'association fictive d'entraide et de proximité **Les Mains Solidaires**.

---

## Équipe & Répartition du projet
* **Youssef MOUSTAKIM** — Configuration de l'environnement local, personnalisation du thème et des styles globaux, intégration des pages et du formulaire WPForms, export de la base de données et gestion du dépôt GitHub.
* **Babou KEITA** — Conception éditoriale, structuration de l'arborescence, rédaction des contenus (pages et articles), sélection des visuels et tests d'ergonomie / responsive.

---

## 1. Contexte & Objectifs pédagogiques
L'objectif de ce TP est de maîtriser la création d'un site web complet avec le CMS **WordPress** sans recourir à un constructeur externe lourd, en exploitant nativement l'éditeur de blocs (**Gutenberg**) et l'éditeur de site complet (**Full Site Editing**) :
* **Identité associative :** concevoir un univers graphique chaleureux, crédible et rassurant pour inciter les visiteurs au bénévolat et aux dons.
* **Expérience utilisateur (UX) :** offrir une navigation claire et directe permettant d'accéder à n'importe quelle information en moins de deux clics.
* **Administration & Dynamisme :** séparer les contenus statiques (pages institutionnelles) des contenus dynamiques (flux d'actualités par articles) et intégrer un formulaire de contact fonctionnel.

---

## 2. Identité visuelle, Typographie & UX/UI
* **Thème de base :** *Twenty Twenty-Four* personnalisé intégralement via **Apparence > Éditeur > Styles**.
* **Palette chromatique :**

| Rôle | Couleur | Code Hexadécimal | Intention graphique |
| :--- | :--- | :--- | :--- |
| **Couleur principale** | Vert forêt profond | `#085E4B` | Évoque la solidarité, l'engagement humain, la confiance et la proximité. Utilisée pour l'en-tête, les boutons d'action (CTA) et les titres clés. |
| **Couleur secondaire** | Vert sauge doux | `#E6F2EE` | Utilisée pour rythmer la mise en page (sections alternées, encadrés de mise en valeur) sans surcharger l'écran. |
| **Arrière-plan** | Blanc cassé apaisant | `#F2F8F6` | Fond principal offrant un confort de lecture supérieur au blanc pur. |

* **Typographie & Hiérarchie :**
  * Association d'une police serif élégante pour les titres (`H1`, `H2`) afin d'apporter une dimension humaine et institutionnelle, couplée à une police sans-serif moderne et très lisible pour les paragraphes et boutons.
* **Accessibilité & Responsive Design :**
  * Respect des ratios de contraste (texte blanc sur `#085E4B` et texte sombre sur `#F2F8F6` / `#E6F2EE`).
  * Adaptation native sur ordinateur, tablette et mobile grâce aux blocs natifs en colonnes et groupes flexibles de Gutenberg.

---

## 3. Architecture & Arborescence du site

Le site s'articule autour de **5 pages principales** accessibles depuis le menu de navigation supérieur (ainsi que des rappels et liens réseaux sociaux dans le pied de page) et de **2 articles** dynamiques :

### Pages statiques
1. **Accueil (`/`)**
   * Section héroïque avec message d'accroche et bouton d'appel à l'action (*Découvrir nos actions* / *Nous contacter*).
   * Présentation synthétique de la mission de l'association et chiffres clés de l'engagement bénévole.
   * Aperçu des domaines d'intervention et accès rapide aux dernières actualités.
2. **À propos (`/a-propos`)**
   * Genèse de l'association *Les Mains Solidaires*, vision et valeurs fondamentales (entraide, écoute, inclusion, transparence).
   * Présentation de l'équipe dirigeante et des bénévoles engagés au quotidien.
3. **Nos activités (`/nos-activites`)**
   * Présentation détaillée des pôles d'action sur le terrain : distribution alimentaire et maraudes, accompagnement scolaire et ateliers numériques, soutien administratif.
   * Galerie visuelle illustrant les actions solidaires.
4. **Actualités (`/actualites`)**
   * Page dédiée aux publications dynamiques (configurée comme *Page des articles* dans **Réglages > Lecture**).
   * Affiche automatiquement les **2 articles** rédigés sur la vie de l'association (événements solidaires, campagnes de collecte).
5. **Contact (`/contact`)**
   * Coordonnées complètes de l'association (adresse, horaires d'accueil, téléphone, e-mail).
   * Carte interactive **Google Maps** intégrée pour faciliter la localisation du local associatif.
   * Formulaire de contact complet réalisé avec **WPForms** (`[wpforms id="41"]`) comprenant les champs : *Nom et prénom*, *Adresse e-mail*, *Objet du message*, *Message* et bouton d'envoi avec message de confirmation.

---

## 4. Stack technique & Configuration WordPress
* **Environnement serveur local :** Application **Local** (`les-mains-solidaires.local`) avec serveur web
