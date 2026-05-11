# # Description :

La webapp va récupérer des logs qui viennent du serveur relié aux détecteurs de mouvement et pourra les traiter de manière dynamique.

# # Choix techniques :

* Utilisation DB pour le stockage des logs et des utilisateurs

* Langage de programmation principalement utilisé: **_Typescript_**, **_CSS_**

* Utilisation de **_Argon2id_** pour la sécurité des mots de passe

# # Fonctionnalités :

* Affichage de logs et triage de logs en fonctions de l'emplacement, du jour, de l'heure, des minutes, des secondes et du contexte spatio-temporelle _(Nous n'aurons qu'une seule zone et un seul capteur dans le cadre de notre projet mais nous allons mettre en place la possibilité d'en avoir plusieurs)_.

* Allumer/éteindre et ajouter/enlever les capteurs sélectionnés à partir d'un menu. _(Communication avec le pico)_

* Supporte plusieurs dispositifs simultanément

* Système de compte et de login _(La création/suppression/modification d'un compte admin se fera via les PCs IT).