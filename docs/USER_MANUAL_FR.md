# BENSBIH PROMPT STUDIO - User Manual (fr) - v1.5.9

## 1. Qu'est-ce que c'est

- BENSBIH PROMPT STUDIO est un atelier pour construire et organiser des prompts. Il fonctionne hors ligne, sans compte.
- Le design est clair et aere : en-tete blanc, fond menthe, cartes arrondies avec icones et boutons verts lisibles.
- Le logo : une tuile menthe a bordure emeraude portant les lettres BPS du nom du programme, avec une etincelle citron. Il apparait dans l'en-tete et comme icone de l'app.
- Toutes vos donnees (prompts, roles, commandes, tests) restent dans votre navigateur et ne sont jamais envoyees a un serveur. Seule exception, facultative : les statistiques anonymes et l'avis que vous choisissez d'envoyer, sans jamais le texte de vos prompts.
- Le fichier html unique contient tout. Vos donnees sont liees a son emplacement et son nom : ne le deplacez ni ne le renommez apres la premiere utilisation.
- Exportez une sauvegarde regulierement depuis l'ecran Donnees. C'est votre seule garantie.

## 2. Le Studio

- Trois modes : auto (l'app ecrit tout a partir de votre description), assiste (elle propose, vous modifiez), manuel (vous remplissez tout).
- Decrivez votre besoin dans le champ prevu. Les categories sont detectees automatiquement.
- Choisissez roles et commandes suggeres en cliquant dessus, ou activez l'affichage complet.
- Insertion des commandes : symbole tel quel, symbole avec explication, ou instruction en langage naturel. Votre choix est conserve.
- Supports joints : collez du texte ou joignez un petit fichier texte (txt/md/json/csv jusqu'a 200 Ko) pour l'ajouter a la section CONTEXT. Les fichiers non texte sont refuses.
- Cliquez sur "Generer", puis "Tout copier" ou "Enregistrer". "Analyser" donne un score de qualite sur 100 avec ce qui manque.
- La barre "Copier le prompt et ouvrir la plateforme" copie le prompt et ouvre le site pour que vous colliez vous-meme.

Examples:
- Exemple : saisissez "Redige une courte pub video pour un parfum homme" et cliquez Generer. Resultat : un prompt pret en 4 sections (ROLE/TASK/CONTEXT/OUTPUT).
- Exemple : passez l'insertion en "instruction en langage naturel" avec /CONCISE. Resultat : le prompt affiche "garde la reponse courte..." au lieu du symbole.
- Exemple variables : "{{nom}} est expert marketing. Ecris un plan pour {{produit}}" avec nom=Khalid, produit=miel. Resultat : une copie remplie.
- Exemple d'analyse : collez "ecris-moi a test@example.com ou 0612345678". Resultat : alerte email et telephone avant partage.
- Exemple de comparaison : choisissez deux versions d'un prompt. Resultat : tableau structurel puis diff ligne a ligne, suppressions barrees en rouge, ajouts en vert.
- Exemple journal : plateforme=ChatGPT, note=4, remarque="bon formatage arabe". Resultat : la ligne apparait et alimente la moyenne des Rapports.

## 3. Bibliotheque et import

- Tous vos prompts : recherche, favoris (etoile), edition, tags et compteurs d'utilisation.
- Modifier un prompt conserve l'ancienne version sous "Versions" ; restauration ou diff coloree possible.
- Les brouillons (tag starter) sont des points de depart ecrits par l'assistant ; modifiez-les librement, vos modifications priment.
- Les prompts du proprietaire (tag owner) sont ses textes originaux tels qu'envoyes, avec des versions ameliorees seulement quand l'amelioration est reelle ; les originaux ne sont jamais touches. Ses codes de commande (tag owner dans l'ecran Commandes) ont ete ajoutes tels quels.
- Import en lot : collez un texte depuis Word ou un fichier txt dans la carte d'import, previsualisez, importez la selection. Les doublons sont signales, rien d'existant n'est touche.

Examples:
- Exemple d'import : collez "1. Redige un plan marketing pour un cafe
2. Resume un chapitre en 5 points" puis Analyser. Resultat : "Trouve 2" ; selectionnez et importez.
- Exemple de restauration : modifiez un prompt, ouvrez "Versions", cliquez Restaurer. Resultat : l'ancien texte revient, votre modification reste une version.

## 4. Outils

- Variables : detecte les variables {{nom}} et les remplit avec vos valeurs.
- Analyse de sensibilite : repere les donnees sensibles (emails, telephones, cles) avant partage.
- Ameliorer : nettoyage conservateur par regles (sans reformulation) avec rapport des changements.
- Fusionner : fusionne plusieurs prompts en signalant doublons et conflits ; les originaux sont preserves.
- Comparer : deux prompts donnent un tableau structurel plus un diff ligne a ligne colore ; trois ou plus donnent le tableau seul.
- Decouper et chainer : decoupe une tache complexe en etapes liees avec criteres de validation.
- Journal de tests : notez vos resultats sur les plateformes (note 0-5 et remarques). L'app ne teste pas les plateformes elle-meme.
- Expliquer : pourquoi un role ou une commande a ete suggere, a deux niveaux (debutant/avance).

Examples:
- Exemple local : collez un long prompt dans Analyse et Compare avec une autre version. Resultat : structure et diff immediats, hors ligne.
- Exemple externe : copiez le brouillon "retro-ingenierie textuelle" vers ChatGPT avec un article. Resultat (de la plateforme, pas de l'app) : carte de structure et modele reutilisable.

## 5. Roles

- 43 roles professionnels integres. Ajoutez, modifiez, copiez ou desactivez les votres.
- La fusion combine des roles proches en un seul en gardant les originaux.

Examples:
- Exemple : ajoutez le role "Traducteur juridique" tague translation. Resultat : il est suggere quand la description parle de traduction juridique.

## 6. Commandes

- 76 commandes suggerees en 24 types fonctionnels. Toutes "Non verifie" tant que vous ne les avez pas confirmees sur les plateformes.
- Ajoutez, modifiez, classez les votres et gerez les alias.
- Le bouton d'import accepte le format : commande — description (une par ligne).
- "Restaurer les commandes par defaut" restaure le jeu initial sans supprimer vos ajouts.

Examples:
- Exemple d'import : collez "/BREF — reponses en 3 lignes" dans l'import de commandes. Resultat : la commande est ajoutee "Non verifie".
- Exemple de verification : apres un test reussi, passez-la a "Verifie". Resultat : le compteur du tableau de bord diminue.

## 7. Modeles

- 9 modeles prets (image, traduction, code...). Choisissez, remplissez les variables, utilisez le resultat.
- Vous pouvez enregistrer tout prompt de la bibliotheque comme modele.
- Editeur de structure : les 4 sections de base (ROLE/TASK/CONTEXT/OUTPUT) sont fixes ; ajoutez et nommez d'autres sections.

Examples:
- Exemple : choisissez le modele "Generation d'image", subject=voiture classique, style=cinematique. Resultat : un prompt image complet.

## 8. Collections

- Regroupez des prompts lies dans une collection (projet, client, sujet).
- Exportez une collection en json pour la partager, et importez de meme.

Examples:
- Exemple : creez la collection "Projet restaurant", ajoutez 3 prompts, exportez. Resultat : un json que vos stagiaires importent de la meme facon.

## 9. Plateformes

- Un repertoire de noms et liens de plateformes IA. Prix et limites marques "Non verifie" car non confirmes.
- Ecrivez et enregistrez vos propres notes par plateforme.

Examples:
- Exemple : sur ChatGPT, enregistrez la note "bon arabe, gratuit limite". Resultat : la note persiste.

## 10. IA avec votre cle (optionnel)

- Desactive par defaut. Si vous voulez, enregistrez votre propre cle API : stockee chiffree sur votre appareil, jamais dans les sauvegardes.
- Avant tout envoi externe, un consentement explicite et un apercu de ce qui sera envoye s'affichent.
- Sans cle, tout fonctionne localement ; la cle n'ajoute que des services cloud optionnels.

Examples:
- Exemple : enregistrez une cle API puis demandez une amelioration. Resultat : ecran de consentement + apercu exact avant tout envoi ; Annuler stoppe tout.

## 11. Donnees et sauvegardes

- Exporter une sauvegarde complete : un fichier json avec toutes vos donnees. L'import fusionne sans jamais ecraser (les conflits sont renommes).
- Sur Chrome/Edge, deux boutons optionnels : enregistrer la sauvegarde directement dans un fichier choisi, et en ouvrir une.
- Sauvegarde Google Drive : construite mais inactive tant que vous n'avez pas cree votre propre ID client Google (etapes dans le guide Drive).
- Le tableau de bord rappelle quand une sauvegarde est en retard.

Examples:
- Exemple : cliquez "Exporter une sauvegarde complete". Resultat : un fichier bps-backup-2026-12-02.json avec toutes vos donnees.
- Exemple de fusion : reimportez le meme fichier. Resultat : "0 ajoute, tout existe" et rien ne change.

## 12. Rapports

- Statistiques issues de vos donnees locales uniquement : prompts, favoris, brouillons, repartition par langue et tag, plus utilises, statut de verification des commandes, resultats de tests et activite recente.

Examples:
- Exemple : apres 45 prompts dont 12 en anglais, ouvrez Rapports. Resultat : la carte langues affiche en - 12 avec sa barre.

## 13. Journal des changements

- Chaque changement de l'app est consigne avec id, raison, statut (fait/ajourne/en attente), statut de test et version.

Examples:
- Exemple : cherchez A-025 dans le journal. Resultat : l'enregistrement "Insertion des commandes + supports" avec motif, statut fait/teste, version 1.5.0-p3.6.

## 14. Tableau de bord

- La page d'accueil : cartes de choix avec icones menant a chaque ecran (Studio, Bibliotheque, Outils...) avec une courte description et un lien "Ouvrir".
- En dessous : chiffres rapides (prompts, roles, commandes non verifiees), derniere sauvegarde et prompts recents.

Examples:
- Exemple : quand une sauvegarde est due, le tableau de bord affiche le rappel avec les jours ecoules.

## 15. Installation et mises a jour

- Depuis le fichier unique : fonctionne immediatement sans installation. Pour mettre a jour, remplacez le fichier par la nouvelle version.
- Cette application est un fichier unique : "Ajouter a l'ecran d'accueil" cree seulement un raccourci, pas une application installable.

Examples:
- Exemple : vous avez recu BENSBIH_PROMPT_STUDIO.txt. Resultat : renommez-le en .html et ouvrez-le dans Chrome, tout marche hors ligne.

## 16. Activation et licence

- Essai : le programme complet est gratuit 30 jours des la premiere utilisation. Ensuite les outils de base (generateur de prompts et bibliotheque) restent gratuits et illimites pour toujours, et les outils avances continuent avec des limites renouvelables : assistant IA 5/jour, suite d’outils 10/jour, retro-ingenierie 5/mois, sauvegarde Drive 2/mois, export de packs 3/mois.
- Activation : un code de l’auteur leve toutes les limites. Le code est lie a votre code appareil : vous le trouvez dans A propos → Version et activation avec un bouton copier ; envoyez-le lui sur WhatsApp et il vous renvoie votre code d’activation.
- Chaque copie du programme accepte l’activation directement : le lien publie et le fichier HTML local portent tous deux la cle de verification automatiquement depuis cette version.
- Reinstaller, effacer les donnees du navigateur ou changer d’appareil change votre code appareil ; il faut alors un nouveau code du vendeur. Vos donnees ne sont jamais supprimees dans ces cas.
- Protection de l’horloge : si l’horloge de l’appareil recule de plus d’un jour, l’activation se met en pause avec un message clair ; corrigez la date et l’heure et l’activation complete revient d’elle-meme, donnees conservees.
- Honnetete : les limites sont appliquees dans l’app sur votre appareil, protection legere et non mur technique ; la licence ecrite (fichier LICENSE) fait foi.

Examples:
- Exemple : ouvrez A propos → Version et activation, copiez le code appareil et envoyez-le au vendeur sur WhatsApp. Resultat attendu : il renvoie un code lie a votre appareil ; apres saisie, « Version activee. Tous les outils sont illimites ».

## 17. Langues

- Interface en 4 langues (arabe, anglais, francais, espagnol) + un brouillon darija a relire.
- Langue d'interface et langue de prompt sont independantes.

Examples:
- Exemple : interface arabe + langue de prompt English. Resultat : menus arabes, prompt genere en anglais, sans melange.

## 18. Retro-ingenierie (nouvelle fonction)

- Choisissez le type de materiau parmi 7 : image, audio, video, site/app, archive zip (sa liste de fichiers seulement), texte/code, document ecrit.
- Pour chaque type, l’app construit un prompt arabe dedie issu de pratiques reelles d’analystes, modifiable avant copie.
- Chaque type a un guide sur mesure : types de plateformes adaptes, comment y executer le materiau, et limites honnetes.
- Copiez le prompt puis collez-le dans la plateforme avec le materiau. « Copier et ouvrir » fait les deux en une etape ; « Envoyer au studio » l’ouvre dans le studio.
- Honnetete : l’app n’envoie ni n’analyse aucun fichier elle-meme ; l’analyse se fait dans la plateforme choisie.
- La voie d’analyse directe dans l’app (avec votre cle API) est une voie ulterieure, concue seulement, inactive, formats non testes avec une vraie cle.

Examples:
- Exemple : pour extraire le prompt d’une video YouTube, ouvrez Retro-ingenierie, choisissez Video, lisez le guide (sous-titres automatiques, fichiers SRT/VTT), modifiez le prompt, copiez-le et collez-le dans la plateforme avec le lien. Attendu : le prompt de generation (hypothese documentee) avec un score de confiance et ses preuves.

## 19. Connecter l’app a internet et aux plateformes IA (detaille)

- L’app ne se connecte jamais d’elle-meme : pas de comptes, pas de pistage, aucun envoi automatique sauf les statistiques anonymes facultatives que vous acceptez une fois (desactivees par defaut, un petit envoi par jour, sans texte de prompt). La connexion se fait de 3 facons, toutes lancees par vous.
- Voie 1 (principale, fonctionne aujourd’hui) : la barre "Copier le prompt et ouvrir la plateforme" du Studio. Elle copie le prompt et ouvre le site dans un nouvel onglet ; vous collez avec votre compte. Entierement testee, fonctionne depuis le fichier local.
- Voie 2 (optionnelle) : l’IA avec votre propre cle API depuis l’ecran AI. La cle est stockee chiffree sur votre appareil, jamais dans les sauvegardes. Avant toute requete, consentement et apercu exact. Note honnete : ce chemin est teste par SIMULATION (mock) uniquement et n’a jamais tourne contre un vrai fournisseur ; considerez la premiere utilisation reelle comme un essai.
- Voie 3 (optionnelle) : sauvegarde Google Drive. Deux etapes hors de l’app : heberger l’app en https (le guide couvre GitHub Pages gratuit), puis creer votre propre ID client Google OAuth et le coller dans l’ecran Donnees. Ensuite, touchez "Connecter le compte Google" une fois et approuvez dans la popup ; les boutons Sauvegarder et Restaurer apparaissent, plus un bouton "Deconnecter" qui revoque l’acces. Connecter sans ID client ouvre la carte de configuration en 5 etapes au lieu d’echouer. Note honnete : le code est construit et teste par SIMULATION uniquement et n’a jamais parle au vrai Google.
- Resume : copier-ouvrir = reellement teste. Cle API = teste par simulation. Drive = teste par simulation, attend votre ID client.
- Regle generale : chaque fonction qui exige une API a une voie interimaire sans cle, un prompt pret dedie a copier et executer soi-meme sur la plateforme. L’ecran IA les propose pour ameliorer, generer, traduire et deduire ; l’ecran Retro-ingenierie pour les 7 types de materiaux.

Examples:
- Exemple copier-ouvrir (reel, teste) : generez un prompt, choisissez ChatGPT, cliquez "Copier le prompt et ouvrir la plateforme". Resultat : chatgpt.com s’ouvre dans un nouvel onglet, le prompt dans le presse-papiers ; collez avec Ctrl+V.
- Exemple cle API (simulation seulement) : collez votre cle dans l’ecran AI et demandez une amelioration. Resultat : ecran de consentement avec le texte exact, Annuler n’envoie rien. Jamais teste sur un vrai fournisseur.
- Exemple Drive (simulation seulement) : apres publication sur GitHub Pages et collage de votre ID client, cliquez "Sauvegarder vers Drive". Resultat : un fichier dans le dossier cache de l’app. Jamais teste avec le vrai Google.
- Exemple sans cle : sur l’ecran IA, carte « Sans cle API » : choisissez Traduire un prompt, copiez le prompt pret, collez-le dans une plateforme avec le prompt, la langue cible et le niveau. Attendu : la traduction, variables, commandes et chiffres preserves.

## 20. Limites honnetes et depannage

- Teste sur Chrome et Firefox bureau ; telephones reels, Safari et Edge pas encore testes.
- Page blanche ? Rouvrez le fichier dans Chrome/Edge. Donnees perdues ? Verifiez que vous ouvrez le meme fichier dans le meme navigateur.
- La restauration fusionne seulement : elle ne supprime ni ne remplace rien.
- L'app ne voit pas internet, ne convertit pas de fichiers et ne lit pas d'images ; toute affirmation contraire est fausse.

Examples:
- Exemple : vous ouvrez le fichier dans un autre navigateur et vos donnees ont disparu. Solution : normal - elles sont dans le premier navigateur ; importez votre sauvegarde pour migrer.

