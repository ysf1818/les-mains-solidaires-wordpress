# Les Mains Solidaires — Site Web Associatif (WordPress)

Site vitrine réalisé sous **WordPress** dans le cadre d'un TP en **BUT MMI** (IUT de Sénart-Fontainebleau), présentant l'association fictive d'entraide et de solidarité **Les Mains Solidaires**.

## Auteurs
* **Youssef MOUSTAKIM**
* **Babou KEITA**

---

## Objectifs du projet
* Concevoir une identité visuelle cohérente, rassurante et accessible pour une association de proximité.
* Structurer une navigation claire et intuitive permettant aux visiteurs de découvrir les missions de l'association, suivre ses actualités et prendre contact facilement.
* Configurer un environnement WordPress complet en local avec gestion dynamique des contenus (pages, articles, médias, formulaires).

---

## Identité visuelle & Choix UX/UI
* **Thème utilisé :** *Twenty Twenty-Four* (Full Site Editing / Éditeur de site).
* **Palette chromatique :**
  * **Vert principal (`#085E4B`) :** incarne la solidarité, la confiance et l'engagement humain, utilisé pour les en-têtes, boutons d'action et éléments structurants.
  * **Vert sauge clair (`#E6F2EE`) :** utilisé en arrière-plan de sections pour aérer la lecture et hiérarchiser l'information.
  * **Blanc cassé (`#F2F8F6`) :** fond principal doux limitant la fatigue visuelle.
* **Accessibilité & Ergonomie :**
  * Contrastes élevés entre les textes sombres/blancs et les fonds verts pour garantir une lisibilité optimale.
  * Menu de navigation principal fixé et hiérarchisé (5 entrées maximum) + pied de page (Footer) intégrant les accès rapides et liens vers les réseaux sociaux.

---

## Arborescence & Contenus (5 pages + 2 articles)
1. **Accueil :** Bannière d'accroche, présentation synthétique de l'association, chiffres clés et appels à l'action vers les missions et le contact.
2. **À propos :** Histoire de l'association, valeurs fondamentales et présentation de l'équipe bénévole.
3. **Nos activités :** Détail des actions solidaires menées sur le terrain (maraudes, soutien scolaire, collecte alimentaire) illustrées par une galerie.
4. **Actualités :** Page d'articles dynamique configurée via *Réglages > Lecture*, regroupant les **2 articles** publiés sur les événements récents de l'association.
5. **Contact :** Coordonnées de l'association, carte interactive **Google Maps** et formulaire de contact fonctionnel créé avec **WPForms** (champs : Nom/Prénom, E-mail, Objet, Message, bouton d'envoi).

---

## Architecture technique & Extensions
* **Serveur local :** Développé avec **Local** (`les-mains-solidaires.local`) sous PHP / MySQL (gestion de base de données via **Adminer**).
* **Extensions installées :**
  * **WPForms Lite :** création et intégration du formulaire de contact via shortcode (`[wpforms id="41"]`).
  * **Blocks / Éditeur Gutenberg :** mise en page modulaire en colonnes, groupes et bannières responsives.

---

## Installation en local (pour la correction)
1. Télécharger et décompresser l'archive complète **`les-mains-solidaires.zip`** déposée sur **Eprel**.
2. Importer le site dans **Local** (via *File > Import Site* en sélectionnant l'archive `.zip`) ou placer les fichiers dans le répertoire serveur local et importer la base de données **`.sql`** via **phpMyAdmin / Adminer**.
3. Démarrer le site et accéder à l'interface publique via `http://les-mains-solidaires.local` (ou au back-office via `/wp-admin`).

---

## Contenu de ce dépôt GitHub
* `README.md` : Documentation complète du projet, choix graphiques et guide d'installation.
* `wp-content/uploads/` : Ressources visuelles et images intégrées sur le site.
* `local.sql` : Export de la base de données MySQL du site *(selon dépôt)*.
* *L'archive `.zip` complète du site ainsi que le dossier PDF regroupant toutes les captures d'écran des étapes de réalisation sont remis directement sur **Eprel**.*
