# Zechior Ocean — version téléphone

Page web autonome (HTML + JS, sans serveur) : choix du lieu, de la date et de l'heure ; météo et mer lues en direct
sur Open-Meteo depuis le navigateur ; marée de Brest pré-calculée (`marees_brest.json`, export de la commande
`python -m zechior_ocean export-marees` du moteur ZechiorOcean) ; lever et coucher du soleil calculés.

- Aucune donnée personnelle. Les seuils sont gardés dans le téléphone (localStorage).
- Mettre à jour la marée : relancer `export-marees --du <date> --jours 430` et remplacer `marees_brest.json` (à faire avant janvier 2028).
- Information indicative : ne garantit jamais qu'une sortie est sûre.
- Sources : Open-Meteo.com (CC BY 4.0) ; observations REFMAR © SHOM (Licence Ouverte 2.0) pour les constantes de marée.
