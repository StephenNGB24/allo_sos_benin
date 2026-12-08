# ALLÔ SOS BÉNIN — version 0.3

Cette version ajoute :
- un formulaire de préparation d'alerte (type, nombre de personnes, repère, détails) ;
- le partage du message via les fonctions natives du téléphone ou le presse-papiers ;
- une carte OpenStreetMap affichant la position GPS après autorisation ;
- un aperçu d'itinéraire à partir de coordonnées de véhicule saisies manuellement.

## Publication GitHub Pages
1. Dans le dépôt `allo_sos_benin`, remplace le contenu du fichier `index.html` par celui fourni ici (ou téléverse ce `index.html` à la racine).
2. Fais `Commit changes`.
3. Attends la fin du workflow Pages puis ouvre `https://stephenngb24.github.io/allo_sos_benin/`.

## Limites importantes
- Cette version est un prototype côté navigateur. Elle n'envoie pas les alertes à un centre de secours.
- Le point du véhicule est saisi manuellement : aucun suivi GPS de flotte en direct n'est connecté.
- Le trajet et la durée sont des estimations indicatives via un service public de routage, soumis à disponibilité et couverture.
- Les cartes et le routage nécessitent Internet ; la géolocalisation nécessite HTTPS et l'autorisation du téléphone.
- Avant tout lancement public, faire vérifier les numéros, sécuriser les données, installer un backend, et signer des accords avec les services de secours et partenaires véhicules.
