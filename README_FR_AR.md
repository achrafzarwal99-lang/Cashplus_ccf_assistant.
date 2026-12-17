# Cash Plus CCF Assistant — version PWA

## Utilisation
1. Décompressez le ZIP.
2. Publiez le contenu du dossier sur un hébergement HTTPS (par exemple GitHub Pages ou un hébergement web).
3. Ouvrez l'adresse HTTPS avec Chrome sur Android.
4. Choisissez « Installer l'application » ou « Ajouter à l'écran d'accueil ».
5. Ouvrez une première fois l'application avec Internet. Le service worker met ensuite en cache les fichiers pour l'utilisation hors ligne.

> Important : ouvrir directement `index.html` depuis le gestionnaire de fichiers permet un aperçu, mais l'installation PWA et le mode hors ligne nécessitent un hébergement HTTPS ou localhost.

## Fonctionnalités incluses
- Tableau de bord et liste des stagiaires.
- Création et gestion d'un profil stagiaire.
- Évaluation des 10 compétences de la version Android source (notes de 0 à 5).
- Points forts, points à améliorer, observations et statut.
- Journal de suivi.
- Assistant d'analyse locale basé sur les notes saisies (pas de modèle IA distant).
- Rapport imprimable pouvant être enregistré en PDF depuis le navigateur.
- Profil CCF et agence pour identifier les rapports.
- Export et restauration d'une sauvegarde JSON.
- Interface adaptée aux téléphones et mise en cache pour l'utilisation hors ligne.

## Données et confidentialité
Les données sont conservées dans le stockage local du navigateur (`localStorage`) sur cet appareil et ce navigateur. Elles ne sont pas synchronisées avec d'autres CCF ni envoyées à un serveur. Le mode navigation privée, l'effacement des données du navigateur ou la désinstallation/effacement du navigateur peuvent supprimer ces données. Exportez régulièrement une sauvegarde JSON et gardez-la dans un endroit sûr.

Chaque CCF doit utiliser son propre navigateur/profil/appareil ou sauvegarde indépendante. Aucun partage automatique n'est activé.

N'enregistrez pas d'informations personnelles ou confidentielles concernant les clients. Faites valider l'utilisation professionnelle et les règles internes par Cash Plus avant tout déploiement.

## Limites de cette première version
- L'assistant « IA » est un moteur local de règles, pas une IA générative.
- Le rapport PDF utilise la fonction Imprimer / Enregistrer en PDF du navigateur.
- Pas de synchronisation multi-appareils, pas de comptes utilisateurs et pas de serveur.
- Cette version web est une réimplémentation des fonctions présentes dans le projet source Android. Elle ne convertit pas automatiquement le code Kotlin en JavaScript.
