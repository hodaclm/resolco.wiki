Étiquetage orthographique 

Contexte 


Ce travail d'étiquetage orthographique s'inscrit dans le projet ANR (Agence Nationale de la Recherche) É:Calm ( http://e-calm.huma-num.fr/ ) Celui-ci concerne plus particulièrement la partie du projet visant à structurer et mettre à disposition de la communauté scientifique un vaste corpus d’écrits d’élèves et d’étudiants permettant des analyses quantitatives et des traitements automatiques.
Nous disposons des transcriptions des copies d'élèves au format XML TEI-P5 et des scans de ces copies. 

Vous allez annoter les erreurs orthographiques dans les textes d'élèves (la procédure est détaillée plus avant) via l'outil GLOZZ. 
GLOZZ : 


Glozz  est une plateforme d'annotation, qui compte des fonctionnalités suivantes :
        ◦ Annotation manuelle de textes disposant éventuellement d’annotations préalables
        ◦ Annotation et visualisation de structures simples ou complexes (unités, relations et schémas)
        ◦ Modèle générique pouvant se conformer (par instanciation) à tout paradigme d’annotation
        ◦ Déclaration, en XML, du modèle d’annotation retenu
        ◦ Modes ou vues adaptés au traitement spécifique de la co-référence, des structures du discours…
        ◦ Vues multiples et simultanées (sur le texte lui-même, sous forme de graphes, de prédicats, par des alignements d’annotations)
        ◦ Langage de requêtes intégré GlozzQL, et export SQL, pour l’exploration des annotations
        ◦ Module intégré d’alignement et de mesure d’accord inter-annotateurs 
(Widlöcher A. and  Mathet Y.,  2009) 
Télécharger Glozz 

Pour télécharger le logiciel il faut se rendre sur le site suivant  http://glozz.free.fr/ et remplir les champs proposés dans la section "Download Glozz". 
Il faudra également suivre les indications pour demander une clé d'accès à Glozz, sans laquelle vous ne pourrez pas annoter. 
Si vous avez des difficultés à trouver ces indications sur le site, suivez les informations ci-dessous : 
    • Envoyer un mail à yann.mathet@unicaen.fr  et antoine.widlocher@unicaen.fr  
    • Objet du mail : Glozz 
    • Texte :  vous devez indiquer votre souhait d'effectuer l'accès à Glozz et donner votre username. Pour communiquer l'username que vous avez choisi d'utiliser vous devez indiquer dans le corps du mail : 
    • Login : votre username 
            ▪ Exemple :
                • Bonjour, 
                    ◦ Je voudrais effectuer l'accès à Glozz. 
                    ◦ Login : sfederzoni
                    ◦ Cordialement, 

Pour installer le logiciel suivez les indications présentes sur le site et sur le manuel : http://glozz.free.fr/glozzManual_1_0.pdf
Lancer Glozz 

    • Une fois l'installation terminée, vous pouvez lancer Glozz vous avez plusieurs possibilités : 
        ◦ sous Windows : vous pouvez lancer le logiciel en faisant un double clic sur le fichier «StartGlozz.bat» 
        ◦ vous pouvez lancer Glozz en faisant un double clic sur le fichier  «glozz-platform.jar»
        ◦ vous pouvez lancer le logiciel en utilisant le terminal, via la ligne de commande suivante : 
            ▪ java -jar (chemin pour arriver à votre dossier Glozz)/glozz-platform dist-2.1/glozz-platform.jar

Si vous avez besoin d'ouvrir le logiciel en lui donnant plus de mémoire vous pouvez utiliser la ligne de commande : 
    •      -java -Xmx1G -jar (chemin pour arriver à votre dossier Glozz)/glozz-platform dist-2.1/glozz-platform.jar (à vous de voir si ouvrir avec plus de mémoire).

Paramètres 

    Nous vous conseillons de suivre l'indication suivante pour éviter des problèmes de mémoire lors du démarrage de Glozz, surtout si vous travaillez sur des gros fichiers . 
    Lancez Glozz, ensuite cliquez sur "Options/Préférence" et décochez la case "Load last job automatically on launch".
    
Si vous le souhaitez, vous pouvez régler la taille d'affichage du corpus :  pour ce faire allez sur Option/Préférences, ensuite cliquez sur l'onglet "Viewer"
Réglez la taille de "Main viewer font size (corpus reload requiered)". 
Vous pouvez aussi modifier la taille de l'espacement en modifiant "Main viewer line spacing (corpus reload required)".

En cas de besoin, vous pouvez accéder au manuel d'utilisation de Glozz : http://glozz.free.fr/glozzManual_1_0.pdf
Étiquetage orthographique 

    • 
Procédure d'étiquetage orthographique 

    • 
1.   Télécharger le guide de normalisation orthographique  (fichier Textes - Normalisation.docx)  : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC?path=%2FGuides%2Fnormalisation
 Lisez entièrement le manuel et le Framapad et si nécessaire posez des questions.


2.   Ouvrir Glozz. Il est nécessaire d'importer les fichiers à annoter ainsi que le modèle d'annotation et la feuille de style. 
  Vous trouverez le modèle d'annotation sur MyCore, espace dédié à la normalisation, dans le dossier glozzFiles : https://mycore.core-cloud.net/index.php/s/9XFaMCIwjFx59xP?path=%2FCorpus_normalise%2FGlozzFiles
    • Téléchargez les fichier "ecalm.aam" , téléchargez aussi la feuille de style : fichier "ecalm.as". Sauvegardez les fichiers où vous pouvez les retrouver facilement pour les importer dans Glozz. 
    • 
    • Importer le modèle d'annotation : 
    • Dans l'interface Glozz, en haut, sur la barre des outils vous trouverez l'icone d'un dossier jaune avec un "M" dessus. Cliquez sur cette icone et choisissez le fichier "ecalm.aam".
    • Importer les fichiers d'annotation : 
    • Télécharger les fichiers d'annotation que vous voulez normaliser. Ces fichiers sont disponibles sur MyCore, dossier Orthographe/Fichiers_Annotation :https://mycore.core-cloud.net/index.php/s/9XFaMCIwjFx59xP?path=%2FCorpus_normalise%2FFichiers_annotation_aFaire
    • Ce dossier contient des sous-dossiers correspondant au niveau scolaire, qui à leur fois contiennent de sous-dossier correspondant aux différentes écoles. 
    • Choisissez un lot et téléchargez-le. De plus, sur MyCore renommez ce lot en ajoutant à la fin "(en_cours_Nom de la  personne qui prend en charge le lot).
    •  Sauvegardez les fichiers où vous pouvez les retrouver facilement pour les importer dans Glozz.
    • Sur Glozz, cliquez "File/open" ou bien l'icone en forme de dossier jaune. Dans la fenêtre qui s'ouvre : 
    • a. dans la première case pour l'import sélectionnez le fichier .ac (cliquez sur Browse... et choisissez le fichier)
    • b. dans la deuxième case pour l'import sélectionnez le fichier .aa (cliquez sur Browse... et choisissez le fichier)
    • Importer la feuille de style : 
    • Dans l'interface Glozz, en haut, sur la barre des outils vous trouverez l'icone de trois barres en couleurs (rouge, vert et bleu). Cliquez sur cette icone, ensuite cliquez sur l'icone en forme de dossier jaune et choisissez le fichier "ecalm.as".
    • 
3.   Première étape : une fois que vous avez importé le fichier sur Glozz, la première étape consiste à vérifier que le texte affiché dans Glozz correspond exactement au texte de la copie originale. Pour ce faire, vous devrez  ouvrir les scans des copies et comparer le texte. 

IMPORTANT : rappelez-vous que les passages supprimés (donc indiqués via la balise <mod type="del"> ne s'affichent pas dans Glozz. 
De plus, la mise en page ne correspond pas exactement à celle de la copie originale, mais c'est normal ! Cela ne pose pas de problème. 
Si vous rencontrez un problème vous devrez le signaler à la personne responsable de la gestion des fichiers, en faisant attention à bien expliciter le type de problème rencontré et le nom exact du fichier qui présente le problème. Si vous devez indiquer un passage manquant ou un problème sur une ligne particulière, vous pouvez indiquer le numéro de la ligne de la copie originale.

Éléments à annoter  : 
    
a) Annoter les phrases de la consigne : 
    Si les ne figurent pas en tant que telles dans le fichier que vous êtes en train de traiter, il faudra les annoter en choisissant comme unité "phrase_consigne". Pour bien vérifier si l'annotation est présente nous avons laissé cette unité visible dans la feuille de style. 
    • Si les phrases de la consigne ont été modifiées, il ne faut pas les annoter comme unité "phrase_consigne".
    • Exemple :
    • - Annoter comme phrase consigne :  "Ils se retournèrent en entendant ce grand bruit." 
    • -  Ne pas annoter comme phrase consigne :  "Peter se retourna en entendant ce grand bruit."
    
b) Annotation des erreurs d'orthographe 
Nous adoptons les décisions indiquées dans le guide pour ce qui concerne les cas à traiter et corriger  ; 
des cas particuliers et la façon de les traiter, si différent par rapport aux choix du guide, sont indiqués ici. 

Important :  vous ne devrez pas indiquer la catégorie à laquelle l'erreur appartient. 

Lors de l'annotation, vous pouvez indiquer : 
    - incertitude avec valeurs : 
        - pas d'incertitude
        - incertitude sur la détection 
        - incertitude sur la correction
        - incertitude sur les deux
    - correction impossible : non / oui
    - 6 champs de correction : correction1, correction2...

1. Les erreurs orthographiques sont étiquetées et la correction est indiquée par l'annotateur : 
    Exemple tiré du guide de Ponton : 
        "Il était une foie"  = "foie" sera étiqueté et on propose la correction "fois"
 
 
2. Les erreurs d'accord en genre et nombre sont étiquetées 
Ex :  "Il était une fois 1 enfants qui [...]" 
le mot "enfants" sera étiqueté et l'annotateur indiquera comme correction "enfant" 

Important : si plusieurs solutions sont possibles l'annotateur les indiquera en utilisant les champs "corrections1", "corrections2" etc ; Vous indiquerez en premier la correction qui vous semble la plus appropriée. 

3.  Verbes : 
    • a.   On ne corrigera pas la cohérence des temps. Le temps choisi par l'élève est gardé. 
    • b.    On rétablit l'orthographe erronée, par exemple si l'élève a orthographié un imparfait avec "er" on corrigera en "ait". 
    • Exemple : 
        ◦ - "Elle se nommer  Jeanne" = "nommer" sera étiqueté et l'annotateur indiquera comme correction "nommait"
    • Il est parfois difficile d'établir si l'élève voulait utiliser l'imparfait ou le futur. Pour ne pas prendre de décisions subjectives, lorsque plusieurs solutions sont possibles on les indiquera.
    • 
4. Pour les erreurs de ponctuation, ne traiter que : 
    - si un mot suit un point et n'a pas de majuscule, annoter le mot et corriger avec la majuscule  :
    • Exemple : 
        ◦ - "Elle habitait dans cette maison depuis longtemps. un jour" = "un" sera étiqueté et l'annotateur indiquera comme correction "Un"
        
    - si un mot avec majuscule n'est pas précédé d'un point, annoter le segment couvrant les deux mots entre lesquels il devrait y avoir un point et corriger en recopiant les mots et en insérant un point 
    • Exemple : 
        ◦ - "Elle habitait dans cette maison depuis longtemps Un jour" = "longtemps Un" seront étiquetés et l'annotateur indiquera comme correction "longtemps. Un"
        ◦ 
        Remarque : si un des deux mots est erroné, l'annoter comme erreur à part
    • Exemple : 
        ◦ - "Elle habitait dans cette maison depuis lontemps Un jour" = "lontemps" sera étiqueté et l'annotateur indiquera comme correction "longtemps" ; ensuite "[espace]Un" seront étiqueté et l'annotateur indiquera comme correction ". Un". 
        ◦ Important :  il est important de bien faire attention qu'il y ait pas des annotations sur un même mots. En effet, cela causera des problèmes lors de la génération du texte normalisé. 
    • Exemple : 
    • Annoter : 
        ◦ - "Elle habitait dans cette maison depuis lontemps Un jour" = "lontemps" sera étiqueté et l'annotateur indiquera comme correction "longtemps" ; ensuite "[espace]Un" seront étiqueté et l'annotateur indiquera comme correction ". Un".
    • Ne pas annoter : 
        ◦ - "Elle habitait dans cette maison depuis lontemps Un jour" = "lontemps" =>  "longtemps"  et "lontemps Un" =>  "longtemps. Un".
        ◦ 
    • 
    - si deux mots devraient être séparés d'une virgule (dans une énumération par ex.), annoter le segment couvrant les deux mots et corriger en recopiant les deux mots, en insérant une virgule et en indiquant une incertitude quant à la détection de l'erreur 
    • Annoter : 
        ◦ - "Jean  Marie et moi" = "Jean  Marie" sera étiqueté et l'annotateur indiquera comme correction "Jean,   Marie"  et indiquera une incertitude quant à la détection.
    
    
    - en cas de non ouverture ou non fermeture de citations / dialogue / parenthèses, indiquer une incertitude dans la détection et annoter le mot suivant l'ouverture ou le mot précédant la fermeture et corriger en insérant le guillemet ou la parenthèse
    • Exemple : 
-  il le garçon) dit : " eh oh !  = "le" sera étiqueté et l'annotateur indiquera comme correction "(le"  et indiquera une incertitude quant à la détection.  Dans la même phrase '!'  sera étiqueté et l'annotateur indiquera comme correction  ! "  (avec un espace systématiquement), toujours en indiquant une incertitude quant à la détection.

IMPORTANT : si vous rencontrez des problèmes, qu'ils soient liés à une non-correspondance entre le texte affiché sur Glozz et celui original ou liés à des erreurs dans la transcription xml,  arrêtez la normalisation et communiquez le type d'erreur et le fichier qui pose problème. 

Une fois que vous avez terminé d'annoter les fichiers d'une classe, il faudra les supprimer du dossier en cours et déposer les fichiers annotés dans "Fichiers_normalises_A_finis", tout en respectant la division des niveaux scolaires et ne pas mélanger tout dans un seul dossier. 
Il faut ensuite passer les fichiers normalisés_A dans le script "ECalmtei2glozz.py". Ce script permet la création de fichiers normalisé B qu'il faut maintenant déposer sur MyCore dans "Fichiers_normalises_B_A_verifier". Si le dossier du niveau que vous avez traité n'existe pas, vous pouvez le créer en cliquant sur le symbole "+" et en choisissant "dossier". 

Procédure de vérification d'étiquetage orthographique 

La vérification est effectuée par une personne différente de celle qui a annoté.
Pour  vérifier la correction orthographique, il faut télécharger les scans de la classe à vérifier et également les fichiers .ac de la classe en question  dans le sous-dossier "Fichiers_normalises_B_A_verifier". N'oubliez pas de renommer le nom de votre classe sur MyCore en ajoutant à la fin du dossier "_en_cours_VotreNom".
    • Exemple : 
    • CO-4e-2018-LSPJJRD-D1-R-V1_en_cours_jade
    • 
 Ouvrez le fichier .ac avec Libre Office d'un coté et de l'autre le scan correspondant.

Au cours de votre vérification, si vous rencontrez une erreur quelconque, vous devez analyser d'où vient l'erreur. 
Par exemple une erreur peut provenir de la transcription, d'un oubli d'une faute d'orthographe etc... Notez quelque part l'erreur, le numéro de la copie et le nom de la classe afin d'en garder une trace.
    • - Si l'erreur provient du XML : téléchargez le fichier correspondant, faites la modification et réimporter le sur Mycore. (à voir : soit on modifie soit on le communique à l'ie) 
    • En tout cas il est important de fournir la liste des fichiers modifié et des problèmes rencontré à l'ie responsable pour qu'il/elle soit toujours au jours de toute modification effectué. Il est important qu'il connaisse la toute dernière version des fichiers pour effectuer tout traitement nécessaire sur la dernière version.
    • - Si l'erreur provient d'un oubli lors de la normalisation orthographique, téléchargez le fichier à problème correspondant dans normalisés_A, corrigez la faute et n'oubliez pas de repasser le ou les fichiers dans le script "ECalmtei2glozz.py" et de réimporter les fichiers dans leurs dossiers correspondants (normalisés_A ou B).
    • 
Important : Pour toute modification effectuée, ne pas oublier de déposer le fichier corrigé sur MyCore.
    • 
Une fois toute les vérifications et modifications effectuées, vous devez déplacer le dossier de votre classe de Fichiers_normalises_B_A_verifier vers Fichiers_normalises_B_finis.

Et le remplissage du tableau excel ? 

FAQ 


-- Question liée à la concordance des temps 
-- Fichier R6 (enlever "RXX" et mettre des exemples)
On a une concordance des temps erronée ("il entendit un bruit, il fait comme si..." : passé simple puis présent) - qu'on pourrait d'ailleurs interpréter comme choix stylistique... Selon le guide de transcription que tu m'as envoyé et qu'on avait lu ensemble, il est indiqué à la page 2 qu'on ne corrige pas (on n'étiquète pas) ce genre d'erreurs. Est-ce bien cela ? Je ne l'ai donc pas annoté comme erreur pour le moment.
Exactement on ne corrige pas la concordance des temps erronée 

-- Question liée à la ponctuation et à la majuscule
-- Fichiers concernés : R1, R8, R9 (enlever "RXX" et mettre des exemples)
Le problème est le suivant : parfois, je ne peux pas insérer de point avant un mot écrit avec une majuscule. (Or c'était ce que nous avions convenu par défaut.) 

Rédiger sous  forme de question / réponse + mettre bien en forme les exemples 
En effet, dans R1, on a un problème de majuscule, au premier mot de la première phrase de la consigne ("Elle") car l'élève a fait précéder ce mot d'une virgule et non d'un point. Il n'est dans tous les cas pas possible de couper la phrase à cet endroit par un point (texte : "Quelques années plus tard, Elle habitait..."). 
Quant à R8, c'est le premier mot de la 2e phrase de la consigne ("Il se retourna") qui débute par une majuscule alors qu'on ne peut pas avoir de coupure de phrase juste avant (texte :  "puis Il se retourna..."). 
Même problème pour l'introduction de la 2e phrase de la consigne, au fichier R9. Idem pour l'introduction de la 3e phrase au fichier R10, de la 2e phrase au fichier 13, de la 3e phrase au fichier 14, de la 2e phrase au R18, des 2e et 3e phrases au R19, de la 2e phrase au R21, de la 1ere phrase de la copie R24.
Dans le doute, je n'ai rien annoté, dans tous ces cas. Il me semble en effet qu'on avait convenu de ne pas toucher aux éléments de ponctuation/majuscule qui concernent les phrases de la consigne (je me trompe peut-être ?). Qu'en penses-tu ? y aurait-il une solution homogène facilement applicable ?

2 choses : 
    a. on ajoute le points seulement si un mot commence par majuscule et on n'a pas de ponctuation. S'il y a la virgule on ne touche pas à la ponctuation. Dans les cas que tu illustres ici, je dirai de laisser la virgule, corriger la majuscule en minuscule et indiquer une incertitude dans la détection de l'erreur  et d'appliquer ça à tous les cas. 
    • b. On corrige dans tous les cas, même s'il s'agit de la phrase de la consigne, l'idée étant d'avoir une version normée.


-- Question liée aux noms propres
-- Fichiers concernés :  R9, R10 (mettre des exemple et enlever "RXX")
Le prénom "emse" est introduit sans majuscule ("Il était une fois une femme qui s'appela emse"), je l'ai étiqueté et corrigé en "Emse". En effet, un nom propre débute toujours par une majuscule et cela fait partie de l'orthographe du français. Mais comme on n'avait pas parlé de ce cas, je l'ai tout de même noté "Incertitude sur la détection". Idem pour "fabien" dans le texte du fichier R10, et pour plusieurs occurrences de prénoms au fichier 12. Egalement deux noms propres au R24. Est-ce pertinent que je continue en ce sens ?  
Je crois que les noms propres il faut le corriger et que on peut éviter d'indiquer incertitude dans la détection 


-- Question liée à la réforme de l'orthographe du français
>  Fichiers R8, R23 (mettre des exemples)
Pour prendre en compte le fait que les deux graphies sont désormais correctes, et, j'imagine, faciliter peut-être les processus de traitement automatique pour la suite, j'ai proposé les deux orthographes pour le segment "son bébé naît/nait" (pour la correction du texte initial "neuf mois après son bébé née"). Idem pour R23 : pour corriger "Lisa l'aîné" -> "l'aînée / l'ainée". Est-ce qu'on maintient ces deux propositions orthographiques ?
Dans le guide qu'on avait lu ils indiquent que dans les cas ou les deux sont possibles on respecte le choix de l'élève donc dans Lisa l'aîné on n'ajouterais que le e final, mais je transfère la question aux responsables de la tâche orthographe.

-- Question liée au fichier XML
-- Fichiers R15 et R21 (mettre des exemples)
Certains problèmes de manque d'espace entre, d'une part, les mots et, d'autre part, les éléments de ponctuation, sont visiblement dus au fichier XML lui-même... Dans ce cas, corrigeons-nous à nouveau l'XML ? Pour le moment, j'ai étiqueté les anomalies (en tant qu'erreurs orthographques), en insérant l'espace dans la correction. Voici les cas repérés : les dialogues du fichier R15 : "Mathéo :Bon je..." / "Laurie :Tu veux...", et au fichier R21 : "Soudain;" (il manque un espace entre le mot et le point-virgule).
Est-ce que je continue comme ça, ou on revient à l'XML (ce qui remet en question l'étiquetage ortho des fichiers concernés...) ? Ou bien il se peut que la transcription XML ne soit pas erronée en elle-même, mais que ce soit le passage à Glozz qui produise ce type d'artefact fautif.


A modifier 
    • J'ai vérifié, il s'agit d'un problème de l'xml, il faut que je corrige le xml et que je généré à nouveau les fichiers pour l'annotation. ATTENTION : On avait dit que si tu rencontre des cas comme ça il faut de suite arrêter l'annotation et m'indiquer le fichier qui pose problème parce que en devant tout corriger ton annotation est remise en cause et tu dois la refaire. Donc, pour les prochaines fois, s'il y a des erreurs de ce type il NE FAUT PAS CONTINUER l'annotation, mais tu peux mettre de côté le fichier et me l'indiquer une fois tous les autres terminés ou de suite pour que je puisse vérifier si l'erreur vient du fichier xml ou du passage à glozz. 
    • 
Numéroter  + mettre sous forme de question / réponse + mettre en évidence l'exemple
Question liée à une lettre sortant de nulle part :
    L'élève a écrit une lettre en plein milieu d'une phrase sans qu'il n'y ai aucune cohérence. Exemple : "Il ont du la cassé pour qu'onstruire un xximeble elle etais trisete q quar 1 Elle habitait dans cette maison depuis longtemps."
    Dans ce cas on sélection la lettre (içi "q") et on l'étiquette comme erreur orthographique.


1. Mettre en forme tous les exemples 
2. Numéroter la FAQ 
3. Ajouter des exemples où il y en a pas 
4. Dans la FAQ : expliciter les questions et différencier des réponses 