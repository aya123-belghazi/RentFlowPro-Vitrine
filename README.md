# RentFlow Pro — Plateforme SaaS de gestion de location de voitures

> Solution web dédiée aux agences de location : site vitrine, espace de gestion sécurisé par rôles, gestion des collaborateurs, contrats de location et éditeur visuel de contrats (**Contract Builder**) avec signature électronique.
> **Projet de stage** réalisé au sein de l'agence digitale **Crafters** (Tanger), du 27 avril au 27 mai 2026.

🔒 **Le code source est privé** et appartient à l'entreprise. Ce dépôt présente le projet (fonctionnalités, architecture, captures d'écran) et ma contribution. Une démonstration peut être organisée sur demande : voir la section [Contact](#contact).

> ℹ️ Les données affichées sont des **données de test**. Les noms et adresses e-mail visibles dans les captures ont été masqués.

---

## Aperçu

Les agences de location utilisent souvent des outils dispersés : fichiers Excel, logiciels de facturation indépendants, contrats papier. RentFlow Pro centralise ces opérations dans une application **API-First** : une interface **React** (Single Page Application) qui communique avec une **API REST Laravel** et une base de données **MySQL**.

## Captures d'écran

<table>
  <tr>
    <td><img src="screenshots/01-accueil.png" alt="Site vitrine : page d'accueil" width="400"></td>
    <td><img src="screenshots/04-dashboard-super-admin.png" alt="Tableau de bord du super administrateur" width="400"></td>
  </tr>
  <tr>
    <td align="center">Site vitrine public</td>
    <td align="center">Tableau de bord du super administrateur</td>
  </tr>
  <tr>
    <td><img src="screenshots/06-collaborateurs.png" alt="Gestion des collaborateurs" width="400"></td>
    <td><img src="screenshots/08-roles-privileges.png" alt="Gestion des rôles et privilèges" width="400"></td>
  </tr>
  <tr>
    <td align="center">Gestion des collaborateurs</td>
    <td align="center">Rôles et privilèges</td>
  </tr>
  <tr>
    <td><img src="screenshots/09-contract-builder.png" alt="Contract Builder" width="400"></td>
    <td><img src="screenshots/10-contrats-location.png" alt="Contrats de location" width="400"></td>
  </tr>
  <tr>
    <td align="center">Contract Builder (éditeur glisser-déposer)</td>
    <td align="center">Contrats de location</td>
  </tr>
</table>

<details>
<summary><b>Voir plus de captures (7)</b></summary>
<br>

<table>
  <tr>
    <td><img src="screenshots/02-avantages.png" alt="Avantages de l'agence" width="400"></td>
    <td><img src="screenshots/03-connexion.png" alt="Connexion" width="400"></td>
  </tr>
  <tr>
    <td align="center">Avantages de l'agence</td>
    <td align="center">Connexion</td>
  </tr>
  <tr>
    <td><img src="screenshots/05-dashboard-agent-commercial.png" alt="Espace de l'agent commercial" width="400"></td>
    <td><img src="screenshots/07-actions-collaborateur.png" alt="Actions rapides sur un collaborateur" width="400"></td>
  </tr>
  <tr>
    <td align="center">Espace de l'agent commercial (menu réduit selon le rôle)</td>
    <td align="center">Actions rapides sur un collaborateur</td>
  </tr>
  <tr>
    <td><img src="screenshots/11-detail-contrat.png" alt="Détail d'un contrat" width="400"></td>
    <td><img src="screenshots/12-signature-electronique.png" alt="Signature électronique" width="400"></td>
  </tr>
  <tr>
    <td align="center">Détail d'un contrat</td>
    <td align="center">Signature électronique</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/13-contrat-pdf.png" alt="Contrat généré en PDF" width="400"><br>Contrat de location généré en PDF</td>
  </tr>
</table>

</details>

## Fonctionnalités

### 🌐 Site vitrine public
- Page d'accueil avec message fort, boutons d'action et accès à la réservation
- Présentation des avantages : flotte, sérénité, flexibilité, livraison, support 24/7, tarifs transparents
- Formulaire de contact et pied de page complet

### 🔐 Authentification et rôles
- Inscription et connexion, avec jetons d'accès sécurisés (**Laravel Sanctum**)
- Contrôle d'accès par rôles et permissions (**RBAC**, Spatie Laravel Permission)
- **Menu latéral généré selon les droits** : chaque profil ne voit que les modules autorisés
- Interface d'administration des rôles : cartes de synthèse, **audit complet** des privilèges, création et édition de rôles sur mesure
- Routes de l'API protégées par middlewares

### 👥 Gestion des collaborateurs
- Indicateurs en temps réel : total, actifs, suspendus, inactifs
- Recherche instantanée, filtres par rôle et par statut, onglet d'archives
- Ajout, modification, changement de rôle et de statut, suppression
- Fiche détaillée avec **documents numérisés** téléchargeables (CIN, CV, contrat de travail)

### 📄 Contrats de location
- Cartes de contrats filtrables par type (courte durée, longue durée, entreprise) et par statut (brouillon, envoyé, signé, annulé)
- Détail du contrat : locataire, véhicule et location
- **Génération du PDF** officiel, envoi par **e-mail** ou **WhatsApp**
- **Signature électronique** sur écran tactile (zone de signature)

### 🧱 Contract Builder
- Éditeur visuel en **glisser-déposer** pour créer ses propres modèles de contrat
- Éléments : paragraphes, tableaux, images, zone de signature, cachet, saut de page
- **Variables dynamiques** (nom du client, immatriculation, dates, montant) fusionnées avec les données de la réservation lors de la génération du PDF

## Architecture et technologies

| Couche | Technologies |
|---|---|
| Front-end | React.js (SPA), Tailwind CSS, Shadcn UI, React Router, dnd-kit (glisser-déposer), react-signature-canvas, lucide-react, Sonner |
| Back-end | Laravel (API REST, architecture MVC, Eloquent), Laravel Sanctum, Spatie Laravel Permission |
| Base de données | MySQL, 31 tables gérées par les migrations Laravel |
| Gestion de projet | Trello, Git et GitHub (branches et pull requests) |

## Ma contribution

Projet réalisé en équipe, avec une organisation par tâches sur Trello et une branche de développement dédiée. Mes réalisations :

**Front-end (React)**
- Site vitrine public : accueil, à propos, contact et section des avantages
- Gestion des collaborateurs : liste, ajout, modification, archivage et fiche détaillée
- Interface de gestion des rôles et des privilèges (attribution aux employés)
- Gestion des contrats : liste, détail et modification
- **Contract Builder** : interface d'édition en glisser-déposer

**Back-end (Laravel)**
- Rôles et permissions : installation et configuration de **Spatie**, migrations, création des rôles, API de gestion des rôles, des permissions et de leur attribution aux utilisateurs
- Protection des routes de l'API selon les rôles
- API de génération des contrats en **PDF**, envoi par e-mail et historique
- Modèles de contrats : migration, API CRUD et sauvegarde de la structure du Contract Builder

## Perspectives d'évolution

- Paiement en ligne (CMI, Stripe) et gestion des cautions
- Application mobile pour les états des lieux et la capture de photos
- Notifications automatisées par e-mail et SMS
- Analyse de données et tarification dynamique par intelligence artificielle

## Contact

**BELGHAZI Aya** — Développeuse Full Stack

- LinkedIn : [linkedin.com/in/aya-belghazi](https://linkedin.com/in/aya-belghazi/)
- E-mail :  ayabelghazi263@gmail.com

---

© 2026 — Tous droits réservés. Le contenu de ce dépôt (textes et images) ne peut pas être réutilisé sans autorisation.