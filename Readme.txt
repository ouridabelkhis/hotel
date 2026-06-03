================================================================================
                        ÉLYSÉE GRAND HÔTEL — README
================================================================================

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  DESCRIPTION DU SITE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Élysée Grand Hôtel est un site web de réservation hôtelière fictif 5 étoiles,
développé en HTML, CSS et JavaScript pur (sans framework ni bibliothèque externe).

Le site propose une expérience complète de réservation en ligne pour un hôtel
de luxe ALGERIENNE  fondé en 1990. Il inclut la présentation des chambres et suites,
un système d'authentification utilisateur, un formulaire de réservation avec
calcul automatique du prix, ainsi qu'un espace personnel pour consulter et
gérer ses réservations.

Le design s'inspire des codes visuels de l'hôtellerie de luxe : palette
sombre dorée, typographie Playfair Display et Lato, animations fluides et
interface épurée.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  STRUCTURE DES FICHIERS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  index.html          — Page d'accueil (hero, services, avis)
  chambres.html       — Catalogue des chambres (filtres, vue grille / liste)
  reservation.html    — Formulaire de réservation avec calcul de prix en temps réel
  connexion.html      — Page de connexion au compte client
  inscription.html    — Page de création de compte avec indicateur de sécurité
  
   index.css           — Styles spécifiques à la page d'accueil
  chambres.css        — Styles spécifiques à la page des chambres
  reservation.css     — Styles spécifiques à la page de réservation
  connexion.css       — Styles spécifiques à la page de connexion
  inscription.css     — Styles spécifiques à la page d'inscription


  README.txt          — Ce fichier


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  INSTRUCTIONS D'UTILISATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  PRÉREQUIS
  ---------
  Aucun serveur ni installation nécessaire. Le projet fonctionne entièrement
  dans le navigateur. Il suffit d'un navigateur moderne (Chrome, Firefox, Edge,
  Safari) avec JavaScript activé.

  LANCEMENT
  ---------
  1. Télécharger ou décompresser tous les fichiers dans un même dossier.
  2. Ouvrir le fichier "index.html" dans un navigateur web.
  3. Naviguer librement entre les pages via le menu de navigation.

  IMPORTANT : tous les fichiers (HTML, CSS, JS) doivent se trouver dans le
  même répertoire pour que les liens entre pages fonctionnent correctement.

  FONCTIONNALITÉS DISPONIBLES
  ---------------------------
  1. ACCUEIL
              - Cliquer sur une chambre ou "Réserver" pour accéder au formulaire.

  2. CHAMBRES
     - Filtrer les chambres par catégorie (Économique, Confort, Luxe).
     - Basculer entre la vue grille (⊞) et la vue liste (☰).
     - Cliquer sur "Réserver cette chambre" pour pré-sélectionner la chambre
       dans le formulaire de réservation.

  3. RÉSERVATION
     - Remplir les champs obligatoires marqués d'un astérisque (*).
     - Le prix total se calcule automatiquement selon la chambre et les dates.
     - Confirmer la réservation pour recevoir un numéro de référence (ex: EG-XXXXX).
     - Si connecté, les informations personnelles sont pré-remplies automatiquement.

  4. INSCRIPTION
     - Créer un compte via "S'inscrire" dans la barre de navigation.
     - Renseigner prénom, nom, email, téléphone (optionnel) et mot de passe.
     - Le mot de passe doit contenir au minimum 6 caractères.
     - Un indicateur de force du mot de passe s'affiche en temps réel.

  5. CONNEXION
     - Se connecter avec l'email et le mot de passe utilisés lors de l'inscription.
     - Après connexion, le nom de l'utilisateur apparaît dans la barre de navigation.
     - La session reste active jusqu'à la fermeture de l'onglet ou la déconnexion.

  
  STOCKAGE DES DONNÉES
  --------------------
  Toutes les données (comptes utilisateurs, réservations) sont stockées
  localement dans le navigateur via localStorage et sessionStorage.
  Elles sont propres à chaque navigateur et ne sont pas envoyées à un serveur.
  Vider le cache / localStorage du navigateur efface toutes les données.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  MEMBRES DU GROUPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Veuillez remplacer les lignes ci-dessous par les noms réels des membres :

    1. BELKHIS OURIDA 
    2. HADID ALYCIA 
    3. AIT YOUCEF ANAIS 
    4. TOUAT FARAH 
    5. HAMDOUS SARAH 




━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TECHNOLOGIES UTILISÉES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  - HTML5
  - CSS3 (variables CSS, Grid, Flexbox, animations, media queries)
  - JavaScript ES6+ (localStorage, sessionStorage, URLSearchParams)
  - Google Fonts : Playfair Display, Lato (chargées via CDN)

================================================================================
                         © 2026 Élysée Grand Hôtel
================================================================================