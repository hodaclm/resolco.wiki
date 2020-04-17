Le guide (encore en cours de modif) est dispo. depuis sharedoc : 
[Guide de transcription E:Calm](https://sharedocs.huma-num.fr/wl/?id=GmgNMPLZMGMc7AFi9OFHMUblONEj3VR0)
Pour l'éditer, se connecter à [sharedocs.huma-num.fr](sharedocs.huma-num.fr), le guide de transcription est dans le dossier de la tâche 1, dans le sous-dossier Guide. 

Pour ResolCo, un framapad est également disponible pour noter toutes les questions et décisions qui ont été prises au fur et à mesure des transcriptions ResolCo.
Au final, les éléments du framapad devront être intégrés dans le guide, dans le document lui même ou en annexe.

Ci-dessous une sauvegarde du FramaPad au 15 avril 2020 ([lien vers le framapad pour la transcription](https://semestriel.framapad.org/p/eCalm)): 
Des sauvegardes régulières sont déposés sur MyCore dans le dossier Trnascription

# Contexte 

Ce travail de transcription s'inscrit dans le projet ANR (Agence Nationale de la Recherche) é:Calm ( http://e-calm.huma-num.fr/ ) Celui-ci concerne plus particulièrement la partie du projet visant à structurer et mettre à disposition de la communauté scientifique un vaste corpus d’écrits d’élèves et d’étudiants permettant des analyses quantitatives et des traitements automatiques.
Nous disposons pour l'instant de copies d'élèves scannées. Afin de transformer ces copies en une ressource exploitable par la communauté scientifique, en y appliquant notamment des méthodes de  linguistique de corpus et de TAL, il est nécessaire de passer par une étape de transcription de ces scans de copies. 
Le format choisi pour la transcription est le format XML (les caractéristiques de ce format sont expliquées en section 2 XML ("Extensible Markup Language")).

Vous allez transcrire des textes d'élèves (la procédure est détaillée en section 3: Procédure de transcription des copies) produits selon la consigne appelée "ResolCo":

Racontez une histoire dans laquelle vous insérerez séparément et dans l’ordre donné les trois phrases suivantes :                                       

    Elle habitait dans cette maison depuis long-temps. (Pa)

    Il se retourna en entendant ce grand bruit. (Pb)

    Depuis cette aventure, les enfants ne sortent plus la nuit. (Pc)

                                    
Pour éviter que des modifications soient apportées aux phrases imposées, celles-ci sont inscrites sur des bandelettes de papier que les élèves collent là où ils le souhaitent dans le texte en cours d’écriture. Ce dispositif a été choisi pour éviter d’induire la rédaction d’une longueur donnée de texte si ces phrases avaient été séparées par des pointillés.
    
Cette consigne a pour but d'amener le scripteur à organiser son discours et à gérer la cohérence de son texte. 
Plus de détails  dans l'article : http://journals.openedition.org/corpus/2783
    

XML: « Extensible Markup Language » 

XML est un langage informatique permettant l'annotation "markup". Par "annotation", on entend l'ajout d'une couche d'information sur un document initial.
Une annotation consiste généralement à délimiter une zone et à associer une étiquette (i.e.une annotation) à cette  zone. 
L'annotation de données langagières consiste ainsi à délimiter des zones de texte et à y associer une étiquette. 

Exemple, dans la phrase ci-dessous, le pronom personnel "Je" est annoté : 
    
    <pronom>Je</pronom> n'ai pas vraiment faim.

L'annotation illustrée dans l'exemple ci-dessus suit la syntaxe du langage XML qui consiste à encadrer les éléments à annoter par des balises (i.e. <...>).


Syntaxe des balises :
    
Deux balises sont à distinguer :

        les balises ouvrantes constituées de deux "chevrons" < > à l'intérieur desquels apparaît l'étiquette de l'annotation


Exemple:
    
    <p>     (qui ouvre un nouveau paragraphe)
    <mod> (qui ouvre une modification)
    

        les balises fermantes constituées d'un chevron suivi d'un slash </, puis de l'étiquette, puis du chevron fermant >


Exemple:
    
    </p>  (qui ferme un paragraphe)
    </mod>  (qui indique la fin d'une modification)

Ces balises peuvent contenir plus d'information comme dans l'exemple ci-dessous où l'élément "pronom" est associé à deux attributs : l'attribut "personne" qui a ici la valeur "1" et l'attribut nombre qui a ici la valeur "singulier".

Exemple:
    

    <pronom personne="1" nombre="singulier">Je</pronom> n'ai pas vraiment faim.


Comme illustré, seules les balises ouvrantes contiennent des attributs (i.e. il ne faut pas répéter les attributs dans la balise fermante).

Pour associer des attributs à un élément dans une balise XML, il faut impérativement suivre la syntaxe suivante :
    
<element attribut1="valeur" attribut2="valeur"> (i.e. chevron ouvrant+nom de l'élément+espace+nom de l'attribut1+signe égale+guillemet+valeur+guillemet+espace+nom de l'attribut+signe égale+guillemet+valeur+guillemet+[etc]+chevron fermant)

Cette syntaxe implique que:
   - il ne faut pas utiliser l'espace dans les noms d'éléments ou d’attributs
   - il ne faut pas utiliser le signe égale dans les noms d'éléments ou d'attributs
   - il ne faut pas utiliser de guillemets dans les valeurs des attributs

NOTE: pour des raisons d'économie, vous pouvez avoir des "balises autofermantes" qui s'ouvrent et se ferment simultanément et s'écrivent avec un slash à la fin : <balise/>. 
Par exemple, les balises indiquant les débuts de lignes : <lb/>

Exemple:
    (...)
    Puis un jour ils onteu peurent parce que ils avait
<lb/>entendu un bruit.



Syntaxe d'un document XML:

En plus des règles de syntaxe des balises XML, 3 autres règles sont à suivre pour la construction d'un document XML (toute infraction à une de ces trois règles entraînera l'impossibilité de lire le document).

Règle n°1 - Les poupées russes: Cette règle stipule que les éléments XML doivent s'emboîter les uns dans les autres à la façon des poupées russes. Il ne peuvent pas se chevaucher.

Règle n°2 - La racine: Cette règle stipule qu'il doit y avoir un élément XML unique qui englobe tous les éléments d'un document.

Règle n°3  - La déclaration: Cette règle stipule qu'il faut nécessairement que la première ligne d'un document XML soit une ligne qui déclare que le document est un document XML et qui indique l'encodage du document (pour nous, UTF8).


Manipulation d'un document XML :

Les fichiers écrits en XML portent l'extension .xml
Ces fichiers peuvent se lire avec un éditeur de texte brut (e.g. notepad++), un navigateur web (e.g. firefox) ou un logiciel dédié au langage XML.



Transcription des copies

Procédure de transcription

1) Télécharger le guide mis à disposition sur le dossier partagé su MyCore : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC; chemin : guides > transcription > Guide de transcription v1.3.docx    

Ce guide indique comment: 

    nommer les fichiers contenant les transcriptions (1 fichier par copie)

    transcrire les données langagière

    "annoter" la mise en forme, les ratures etc.

  
2) Ouvrir un éditeur de texte brut:
    

    Windows : NotePad++, version 7.3.3 (téléchargeable gratuitement : https://notepad-plus-plus.org/download/v7.3.3.html)

    lors de l'installation, cocher la case autorisant les plugins (dernière fenêtre de dialogue lors de l'installation, 2e case à cocher)

    lors de la première ouverture : 

    aller dans "Compléments > Plugin Manager", ce qui ouvre une fenêtre avec une liste de modules complémentaires, aller vers la fin de la liste est sélectionner "XMLtools"

    cliquer sur Installer et suivre les instructions


    Mac : TextWrangler (https://textwrangler.fr.uptodown.com/mac)


3) Sélectionner dans le dossier "transcriptionsEnCours", sous-dossier "_T à faire" un dossier de fichiers pré-remplis d'une copie à transcrire (les fichiers sont classés par niveaux scolaire) et télécharger le fichier. Notez ensuite, à la suite du nom du dossier, le travail que vous êtes en train d'effectuer.

Exemple:
    
EC-CE2-2017-TBZX-D1-R-V1_T_en_cours_astrid

ou

EC-CE2-2016-SGLEB-D1-R-V1_T_en_cours_silvia


S'il n'y a aucun fichier de transcription pré-rempli :

- Télécharger le canevas mis à disposition sur le dossier partagé sur MyCore : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC; chemin : Transcriptions > XX-XXX-20XX-XXX-RX-VX.xml
Vous devrez alors choisir une classe à transcrire dans le dossier "scans" et télécharger les fichiers. Auparavant, afin de ne pas refaire une transcription déjà faite, assurez-vous que la classe que vous avez choisie n'a pas été transcrite (toutes les copies transcrites sont listées en section 7 de ce document) ou n'est pas en cours de transcription/vérification (cf. dossier "transcriptionsEn Cours"). 
Il est préférable de ne télécharger que le dossier contenant les scans à transcrire (puis ensuite de le supprimer une fois la transcription finie et déposée sur l'espace MyCore).

-Enregistrer le fichier sous le nom correspondant en suivant les consignes indiquées ci-dessous:
  
"le nom devra respecter la norme de nommage suivante : ETAB-NIV-ANNEE-CLASSE-DEVOIR-ELEVE-VERSION
Où :

    ETAB : désigne le type d’établissement EC (école), CO (collège), LY (lycée), UN (université)

    NIV : le niveau scolaire : CP, CE1…

    ANNEE : l’année scolaire de production (un texte écrit le 3 mars 2015 compte pour l’année scolaire 2014)

    CLASSE : l’identifiant de la classe (XX si pas d’identifiant de classe)  et/ou de l’établissement

    DEVOIR : identifiant du devoir : D1, D2….

    ELEVE : identifiant élève précédé d’une indication sur la provenance du corpus (E : Ecriscol, S : Scoledit…). Par exemple, S138 désigne l’élève 138 du corpus Scoledit.

    VERSION : V1, V2… (cf. Guide de transcription téléchargé).


Pour le champ  "ELEVE", la provenance est "R" (pour corpus ResolCo) suivie du numéro élève. Ce numéro est défini en fonction:

    de l'ordre du fichier de scan dans le dossier selon l'ordre alphabétique

    du numéro de la page de la copie dans le fichier pdf (si plusieurs copies réunies en 1)

    
Exemple:  9 signifie que la copie scannée correspond à la page 9 du fichier contenant l'ensemble d'un lot  de  copies données.  

 + ajouter le type de document dont il s'agit i.e. _T (pour transcription)
 
+ ajouter l'extension .xml (champ "Type"). 

Exemple:
    
    EC-CE2-2015-PBOX-D1-R9-V1_T.xml
    

Code des écoles (ville + établissement): 
    

    Monclar de Quercy - Ecole élémentaire La Rose des Vents -- MQRV

    Pechbonnieu - Ecole élémentaire L'Olivier-- PBO

    Tournefeuille - Ecole élémentaire Georges Lapierre -- TFGL

    Balma-Ecole élémentaire Marie Laurencin -- BML

    Villemur sur Tarn - Collège Albert Camus --VTAC

    St Germain -en-Laye - Ecole élémentaire Les Ecuyers --SGLE

    Bruniquel - Ecole élémentaire de Bruniquel --BR

    Toulouse - Ecole d'application Bénezet -- TBZ

    Varennes -Ecole élémentaire publique de Varennes -- VR

    Toulouse - Ecole Calandreta Costa Pavada --TCCP

    Toulouse - Collège Calandreta Del País Tolosan -- TCPT

    Pamiers - Collège Joseph-Paul Rambaud -- PJPR

    Toulouse - Université de Toulouse Jean Jaurès -- TUTJ

    Labastide Saint Pierre - Collège Jean-Jaques Rousseau -- LSPJJR

    Fontenay sous Bois - Collège Juliot Curie -- FSBJC 

    Sevran - École Émile Zola -- SEZ 

    Tournefeuille - École élémentaire publique Pablo Picasso -- TFPP

    L'Isle Jourdain - Collège Louise Michel -- IJLM


Note:  Prendre garde à vérifier que l'encodage de votre document soit "UTF-8" (indiqué en bas de la fenêtre normalement).


4) Ouvrir le fichier transcription avec Notepad++ (clic droit sur le fichier, "edit with NotePad")

5) Faire la transcription (cf. Détail des champs à remplir 3.3)

Note: Tout problème rencontré ou modification apportées par rapport au guide, doit être renseignée en section 6 de ce document.
 
 
6) Vérifier la transcription en réalisant une transformation XSLT qui vous donnera un aperçu "lisible" de la transcription:

SOLUTION 1:

    Aller chercher la feuille de transformation xslt mis à disposition sur le dossier partagé su MyCore : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC; chemin : Transcriptions > resolco.xsl

     Faire un clic droit et l'enregistrer au même endroit (dans le même dossier) que le fichier .xml à vérifier

    Ouvrir le fichier xml dans un navigateur web (ex : clic droit sur le fichier XML, ouvrir avec Firefox)


SOLUTION 2 AVEC NOTEPAD++:

    Installer sur NotePad++ le nouveau (plugin)  Preview HTML (Compléments > plugin Manager > Show Plugin Manager, sélectionner "Preview HTML" et cliquer sur installer)

    Aller chercher le fichier Resolco.xsl ( mis à disposition sur le dossier partagé su MyCore : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC; chemin : Transcriptions > resolco.xsl). Faire un clic droit et l'enregistrer au même endroit (dans le même dossier) que le fichier .xml à vérifier

    Lancer l'outil de transformation XSL de NotePad ++ (Compléments > XML tools > XSL Transformation)

    Sélectionner en feuille de style à appliquer le fichier Resolco.xsl (laisser les options vides)

    Cliquer sur "Transform"

    Le résultat de la transformation génère un nouveau fichier


Note: Il est nécessaire d'effectuer la visualisation "lisible" de votre transcription en parallèle de votre travail de transcription afin de vérifier qu'il n'y a pas d'erreur (notamment au niveau des espaces, des retours à la ligne...etc). 


7) Enregistrer le document sur l'espace MyCore, dans le dossier "transcriptions", sous-dossiers "transcriptionEnCours" si la transcription est inachevée, non vérifiée et/ou n'est pas valide (transformation XSLT impossible). 

Adresse de dépôt des documents  sur MyCore : https://mycore.core-cloud.net/index.php/s/Zld1ro9IZRfseAC
chemin : Transcriptions > transcriptionEnCours
Des sous-dossiers sont proposés pour organiser les copies par niveau. 
Les pdf contenant des copies de plusieurs niveaux sont déposés directement dans le dossier "scans de copies". Les autres sont normalement rangées dans le dossier correspondant. Attention tout de même à vérifier les informations présentes dans les fichiers.

Si vous n'arrivez pas à déposer sur l'espace  MyCore, envoyer le fichier par mail : hodac@univ-tlse2.fr

8) Vérifier la transcription

Sélectionner un fichier à vérifier dans le dossier "transcriptionEnCours", sous-dossier "_T à vérifier".

    N'oubliez pas de modifier le nom de la classe que vous êtes en train de vérifier en ajoutant "en_cours_prénom" à la suite du dossier.


Exemple :
EC-CE2-2017-TBZX-D1-R-V1_T_en_cours_astrid

Chaque transcription doit être impérativement vérifiée par un autre transcripteur  qui indiquera son nom dans le fichier transcription.

Exemple: 
    <respStmt>
          <resp>transcription et encodage au format XML - TEIP5</resp>
          <name>Yassine Amri</name>
          <name>Silvia Federzoni</name>
    </respStmt>
    
La vérification doit être effectuée en ouvrant le scan correspondant au fichier (à télécharger dans le dossier "Scans" de MyCore).

9) Lorsque la transcription a été vérifiée par un second transcripteur,  enregistrez-la dans le sous-dossier "transcriptionFinies" et indiquez au bas de la page du présent document :
    
Votre nom + le nom du fichier xml transcrit ou en cours de transcription + le prénom de l'élève qui a produit la copie +  indiquer les documents dont on dispose pour cet élève: T pour "Transcription", S pour "Scan de la copie originale" et A pour "Autorisation".
    
Exemple: 
      
Mathilde | EC-CE2-2015-PBOX-D1-R2-V1_T.xml | Alban | TSA

ATTENTION, on ne transcrit que les copies pour lesquelles on a l'autorisation signée.


Conseils/mises en garde/rappels avant de transcrire:
    
-Il est important de réaliser vos transcriptions en gardant à l'esprit que l'objectif principal de ce travail est de restituer le plus fidèlement possible les ratures, ajouts et suppressions effectuées par les élèves. Si vous avez des doutes sur d'autres éléments, nous vous invitons à utiliser le champ <metamark> afin de consigner vos commentaires relatifs à la transcription ou toute information qui ne rentrerait pas dans la grille de transcription afin de ne pas rester bloqué trop longtemps sur un (ou plusieurs) éléments de transcription. Le travail de transcription nécessite de trouver un juste milieu entre la qualité de restitution du texte original et la quantité de textes transcrits.
    
- Bien vérifier que l'on dispose de l'autorisation parentale signée avant d'effectuer la transcription + vérifier que le prénom indiqué dans le fichier _T pré-rempli correspond au prénom indiqué sur l'autorisation.

- Attention à ne pas ne pas corriger par mégarde les fautes effectuées par l'élève, qu'il s'agisse de fautes de ponctuation, d'orthographe, de grammaire.

-Attention à ne pas normaliser la segmentation des mots effectuée par l'élève (e.g. "sendormir" sera transcrit tel quel et non "s endormir").

- Vérifier que le fichier autorisation (_A) et le fichier scan de la copie originale de l'élève (_S) portent le même nom (+ Une fois votre travail de transcription effectué, vérifier que le nom du fichier transcrit (_T) soit également le même que ceux de l'autorisation et du scan).

-Attention à certains caractères tel que le œ dans "sœur" par exemple qui, sur Notepad++ n'apparaîtront pas collés (i.e. oe). Cela ne rend alors pas fidèlement compte de la production de l'élève. Vous pouvez copier/coller dans votre transcription ce caractère via ce document (cf. Section 5-FAQ, question 1) ou bien le réaliser sur un document Word et le copier/coller de la même manière.
                 
-En cas de doute, toujours l'indiquer soit grâce aux balises <unclear>....<unclear/> soit dans le champ <metamark>, selon les cas (cf. sections FAQ correspondantes).

-L'espacement relatif aux marques de ponctuation sera normalisé selon la norme suivante:

    - Virgule, point et points de suspension : pas d'espace avant, espace après.
    - Point virgule, point d'interrogation, point d'exclamation, deux points, tirets -...-, guillemets à la française « ... » et guillemets et droit classiques " ... " :  espace avant, espace après
    - Apostrophe, trait d'union: aucun espace
    - Parenthèses, crochets : espace extérieur,  pas d'espace "intérieur".
    


Détail des champs à remplir pour votre transcription (cf. Fichier canevas de transcription : XX-XXX-20XX-XXX-RX-VX)

Note: Les champs à remplir sont présentés en suivant leur ordre d'apparition dans le fichier canevas de transcription.

1-    Champ <title> : <title><!-- Indiquer ici le nom du fichier --></title>

Inscrivez dans ce champ le nom de votre fichier de transcription.

Exemple : <title>EC-CE2-2015-PBOX-D1-R1-V1</title>   

Note : Modifié le 07/11/2018 = il faut indiquer seulement le le nom du fichier sans " _T.xml "


2-    Champ <name> dans la zone « responsable de la collecte et des scans de copies »: 
    
    <respStmt>          
    <resp>collecte et scan de la copie</resp>         
    <name><!-- Indiquer ici le nom de la personne ayant récolté le fichier .xml. --></name> 
    </respStmt>
    
Inscrivez ici le nom du chercheur ou de l'enseignant-chercheur qui a collecté le fichier (i.e. le nom du membre du projet qui a eu l'accès aux copies) .
    
Exemple :
        
    <respStmt>          
    <resp>collecte et scan de la copie</resp>          
    <name>Claudine Garcia-Debanc</name>        
    </respStmt> 
    
        
 3-    Champ <name> dans la zone « responsable de la transcription et de l’encodage au format XML – TEIP5 » :
        
    <respStmt>          
    <resp>transcription et encodage au format XML - TEIP5</resp>          
    <name><!-- Indiquer ici le nom de la personne ayant réalisé la transcription du scan au format XML --></name> 
    </respStmt>
    
 Inscrivez ici le nom des personnes ayant réalisé la transcription et la vérification du scan au format XML.
 
    Exemple :
        
    <respStmt>          
    <resp>transcription et encodage au format XML - TEIP5</resp>          
    <name>Andréane Roques</name>     
    <name>Silvia Federzoni</name>   
    </respStmt>
    
        
4-    Champ <auteur> :
    
    <auteur><!-- Indiquer ici le prénom, le genre et la date de naissance; Ex : martin-G-2010-03-23 pour un garçon né le 23 mars 2010. En cas de manque d'info, mettre X. Ex : X-2000-XX-XX. Si aucune information ne rien mettre --></auteur>

Indiquez ici le prénom, le sexe et la date de naissance de l’élève (au format "année-mois-jour") qui a produit le texte que vous transcrivez.

  Exemple : pour une fille nommée Lola, née le 12 mai 2007.
  
  <auteur>lola-F-2007-05-12</auteur>
  
  Note : En cas de manque d'informations, mettre X. Exemple : X-X-2007-05-XX. Si aucune information n’est donnée, ne rien mettre dans ce champ. 
  

5-  Champ <extent> :  
    
    <extent>1<!-- modifier le nombre de feuilles de la copie si supérieur à 1 --></extent>
    
Modifier ici le nombre de pages que contient la copie de l’élève si celle-ci contient plus d’une page (note : un recto = une page, un verso = une autre page).

Exemple :<extent>2</extent> 


6-    Champ <settingDesc> : 
    
    <settingDesc>                          
    <setting>                                  
    <name type="city"><!-- Indiquer ici la ville, quartier de l'école --></name>  
    <name type="region">Occitanie<!-- Modifier si nécessaire --></name>                                   
    <date><!-- Indiquer ici la date de production --></date>                                  
    <locale><!-- Indiquer ici le nom de l'école --></locale>                                  
    <activity>Rédaction</activity>                                   
    <p><!-- indiquer ici toute information complémentaire sur la situation de production --></p>                         
    </setting>                        
    </settingDesc>
    
Indiquez entre les balises <name type="city"> le nom de la ville où est situé l’établissement auquel appartient l’élève (et du quartier si vous le connaissez), modifiez entre les balises <name type="region">  la région si l’établissement n’est pas situé en Occitanie, indiquez ensuite entre les balises <date> la date de production de l’exercice sous la forme "année-mois-jour", indiquez entre les balises <locale> le nom de l'école, et enfin, renseignez toute information complémentaire sur la situation de production si vous en avez, entre les balises <p>.

Exemple :
    
<settingDesc>                          
<setting>                                  
<name type="city">Pechbonnieu</name>                                   
<name type="region">Occitanie<!-- Modifier si nécessaire --></name> 
<date>2016-06-27</date>                                   
<locale>Ecole élémentaire L’Olivier</locale>                                   
<activity>Rédaction </activity> 
<p>L'exercice a été réalisé individuellement</p>                        
</setting>                        
</settingDesc>

7-    Champ <front> : 
    
    <front>             
     <!-- Si des éléments ont été insérés avant le début à proprement parlé du texte (ex : la consigne, la date, etc.), les insérer ici -->
     </front>
     
Indiquez entre les balises <front> d’éventuels éléments ajoutés par l’élève avant le début de son texte (e.g. consigne, date…etc). Si l'élève a indiqué son nom on indiquera "Nom de l'élève" comme dans l'exemple.

Exemples :
    
    <front>

        <p>Nom de l'élève</p>

        <p>27 juin 2016</p>

    </front>
    
    <front>

        <p>Production écrite</p>

    </front> 

Notes : 
    
    Les éléments "Production écrite" ou "texte" apparaissant avant le début du récit sont indiqués entre les balises <front> au lieu des balises <head> depuis le 05/10/18. 
    
    Si la consigne ResolCo a été copiée ou collée en haut de la copie, l’indiquer comme suit :
    
<front> 

    <p>Consigne ResolCo collée / copiée en en-tête</p>

 </front>

 IMPORTANT : Tout texte indiqué dans la balise <front> doit être inséré entre la balise <p></p> comme dans l'exemple ci dessus (modifié le 07/11/2018)
     
     
 8-  Champ <head> : 
 
<head><!-- Si un titre a été donné au texte, l'indiquer ici --></head>

Si l’élève a donné un titre à sa production, l’indiquer ici.

Exemple :
    
<head>La maison dans la forêt</head>

9-    Champ <text> : 
    
<text>
<head><!-- Si un titre a été donné au texte, l'indiquer ici --></head>

</text>

Inscrivez ici votre transcription du texte de l’élève (après les balises <head>).

Exemple de transcription sans titre:
    
<text>
<head><!-- Si un titre a été donné au texte, l'indiquer ici --></head>
<p>Il était une fois une maison une persone
<lb/>non identifiée habitait dans cette maison .
<lb/><surface attachment="glued"><zone>Elle habitait dans cette maison depuis longtemps. </zone></surface></p>
<p>Un jour trois enfants qui s'appelai<unclear>e</unclear>nt Martin,
<lb/>N<mod type="del"><del><unclear>oan</unclear></del></mod> N<mod type="del"><del><unclear>o</unclear>am</del></mod> Noam et Emma.</p>
<p>.Martin marcher vers la maison .</p>
<p><surface attachment="glued"><zone>Il se retourna en entendant ce grand bruit. </zone></surface> </p>
<p>"Uuiuuiuuuui" il eut peur et il parti ver<unclear>s</unclear> son<lb/>frère et sa sœur .</p>
<p><surface attachment="glued"><zone>Depuis cette aventure, les enfants ne sortent plus la nuit. </zone></surface></p>
</text>  

10'-Champ <mod> : 
    
    permet d'encoder les traces de révisions en cours d'écriture : des substitutions (effacement + ajout), des ajouts (insertion de texte sans trace d'effacement) ou des effacements (ratures sans ajout).
    Le type de révision est à indiquer dans l'attribut "type" et les bouts de textes ajoutés ou effacés sont à indiquer dans des balises <add> ou <del> à l'intérieur de la balise <mod>. Voici les schémas à suivre : 
        <mod type="subst"><del>texte effacé</del><add>texte ajouté</add></mod> (veillez à bien respecter cet ordre pour les substitutions : d'abord indiquer le texte effacé puis le texte ajouté) 
        <mod type="add"><add>texte ajouté</add></mod>
        <mod type="del"><del>texte effacé</del></mod>
        
Si le texte effacé n'est plus lisible, utiliser l'élément <gap/> (ex : <mod type="subst"><del><gap/></del><add>texte ajouté</add></mod>)

ATTENTION : si certains passages ont été supprimés via un effaceur/correcteur blanc, on ne l'indique pas entre les balises <mod > mais on l'indiquera uniquement dans les metamark (voir FAQ, question 21). (modifié le 30/08/2019). 

10-Champ <back> : 

<back>            
<!-- Si des éléments ont été insérés après le texte, les insérer ici --></back>

Notez ici d’éventuels éléments qui apparaîtraient après le corps du texte.

Ce champ sera utile si l'enseignant et/ou l'élève a rédigé un commentaire au bas de la copie par exemple.

Note: Lorsque la feuille contenant la consigne ResolCo apparaît à la suite du texte, nous le noterons dans ce champ comme suit:
    
Exemples:
    
<back>

     <p>Consigne ResolCo collée et/ou scannée à la suite du texte</p>

</back>


<back>

    <p>-Utilisé des substituts</p>

    <p>-Mettre du suspens</p>

    <p>-Insisté sur les émotions des personnages</p>

</back>

11- Champ <metamark who= "transripteur"> :  
   
<back>                        

<metamark who="transcripteur"><!-- indiquer ici tout commentaire relatif à la transcription (ex : "les trois ajouts ont été rédigés dans la marge avec un renvoi *") --></metamark>         
<metamark who="transcripteur"><!-- autant d'élément metamark que de commentaire --></metamark>
</back>

Indiquez ici vos commentaires relatifs à la transcription en ajoutant autant de champs <metamark> que vous avez de commentaires à effectuer.

Exemple :
    
<back>                       
<metamark who="transcripteur"> les trois ajouts ont été rédigés dans la marge avec un renvoi *</metamark>
</back>   


Note: N'hésitez pas à utiliser le champ <metamark> pour y inscrire vos doutes/commentaires relatifs à la transcription (i.e. relatif au texte de l'élève) ou toute information qui ne rentrerait pas dans la grille de transcription. Cela vous permettra de consigner tout ce qui vous paraît important sans pour autant rester bloqué trop longtemps sur un (ou plusieurs) éléments de transcription. Nous rappelons que le travail de transcription nécessite de trouver un juste milieu entre la qualité de restitution du texte original et la quantité de textes transcrits.





FAQ
    
1-
Question : Comment insère-t-on des caractères spéciaux sur notepad++ ?
Réponse : Effectuez-les ou recherchez-les avec Word puis copiez/collez-les  dans vos transcriptions.

Voici une liste de quelques caractères rencontrés dans les copies d’élèves que vous pouvez directement copier/coller dans vos transcriptions (n’hésitez pas à compléter cette liste afin de faciliter le travail de tout le monde): 
      
À 

œ

Ç   (Alt+128)

É

« ... » (les guillemets français)



2-
Question : Quand il n’y a pas d'espace entre un point et la majuscule, est-ce qu'on transcrit en collant le point au mot en majuscule? (Si oui cela risque de poser un problème pour le traitement automatique ?)
Réponse : Dans ce cas, il faut mettre l’espace entre le point et la majuscule. Vous pourrez indiquer dans le champ <metamark> (cf. exemple ci-dessous) les endroits où le point et la majuscule du mot suivant sont collés si cela vous paraît pertinent.
 
Exemple :
 
<back>
            <!-- Si des éléments ont été insérés après le texte, les insérer ici -->
            <metamark who="transcripteur">Le point et la majuscule du mot X à la ligne X apparaissent collés l’un à l’autre. </metamark>
            <metamark who="transcripteur"><!-- autant d'élément metamark que de commentaire --></metamark>
</back>
 
3-
Question : Lorsqu’un titre a été donné par un élève à sa production, comment l’annote-t-on dans notre transcription?
Réponse : Si un titre a été donné au texte par l’auteur, l’indiquer entre les balises <head>…</head> situées dans le texte (i.e. <text>…</text>)

Exemple : Le titre La maison dans la forêt sera annoté comme ci-dessous.

<text>
<head>La maison dans la forêt</head>
 
</text>
 
4- 
Question : Si la consigne a été copiée ou collée en en-tête de la copie, comment l’indique-t-on ?
Réponse : Il faudra l’indiquer précisément comme suit dans la zone <front>…</front> (située avant le texte en lui-même).

Exemple :
    
<front> Consigne ResolCo collée / copiée en en-tête </front>
 
Note : les informations supplémentaires apparaissant sur la feuille  contenant la consigne sont renseignées dans d’autres champs (i.e. Genre, date de production de l’exercice, date de naissance, prénom)

5-
Question : Si une date ou un autre élément a été rédigé en en-tête de la copie, comment l’indique-t-on ?
Réponse :Il faudra l’indiquer (comme pour la consigne cf. question 4 ci-dessus) dans la zone <front>…</front>.

Exemple : <front>27/06/2016</front>
 
Note : Transcrire exactement ce que l’élève a rédigé. Exemple : <front>27 juin 2016</front>
 
 
6-
Question : Si l’élève a indiqué son prénom, son sexe, sa date de naissance, où l’indique-t-on ?
Réponse : Il faudra indiquer ces informations précisément comme suit entre les balises <auteur>….</auteur>
 
Exemple : 
 
Si l’élève a indiqué qu’il s’appelle Martin, que c’est un garçon et qu’il est né le 23 mars 2010, il faudra l’indiquer ainsi :
 
<auteur> martin-G-2010-03-23 </auteur>
 
Note : Si certaines informations ne sont pas renseignées, mettre X. 
 
Exemple : X-2000-XX-XX.  
 
En revanche, si aucune information n’est renseignée, ne rien mettre du tout dans cette zone.
 
 
7-  (mise à jour le 05/10/2018) 
Question : Si le transcripteur a besoin de préciser quelque chose qu’il aurait vu dans la copie originale mais qu’il n’aurait pas jugé essentiel de transcrire, peut-il l’indiquer ?
Réponse : Oui, le transcripteur peut ajouter des commentaires relatifs à sa transcription dans les champs <metamark who= « transcripteur »>.

Exemple : <metamark who="transcripteur">L'élève a signé la copie en bas de page.</metamark>

 
 Note : On indiquera également dans le champ <metamark> les ajouts effectués par l'élève.
 
Si plusieurs ajouts ont été effectués sur la même ligne et de la même manière, ne pas citer le passage ajouté et n'utiliser qu'un seul champ <metamark>.

    Exemple :  <metamark who="transcripteur">Ligne 12 : Les ajouts ont  été effectués au dessus de la ligne à l'aide d'une étoile. </metamark>


En revanche, si les ajouts ont été effectués de manière différente, mais toujours sur la même ligne, on citera le passage ajouté dans le même champ <metamark>.

    Exemple :  <metamark who="transcripteur">Ligne 12 : L'ajout de "fille"  a été effectué au dessous de la ligne ; l'ajout de "maison" a été effectué dans la marge.</metamark>


 Si des ajouts figurent sur plusieurs lignes et qu'ils ont été effectués de la même manière nous l'indiquerons dans un seul champ <metamark>.
 

     Exemple : 


En revanche s'ils n'ont pas été effectués de la même manière nous utiliserons autant de champs <metamark> que d'ajouts.

    Exemple : <metamark who="transcripteur">Ligne 2 : l'ajout a été effectué dans la marge à l'aide d'une flèche. </metamark>

                <lb/><metamark who="transcripteur">Ligne 5 : l'ajout a été effectué au dessus de la ligne à l'aide d'une  étoile. </metamark></back>


Si la copie a été rédigée sur plusieurs page, spécifier la page et la ligne où l'ajout a été effectué.

    Exemple : <metamark who="transcripteur">Première page, ligne 9: l'ajout a été effectué dans la marge à l'aide d'une flèche. </metamark>

                <lb/><metamark who="transcripteur">Deuxième page, ligne 3 : l'ajout a été effectué au dessus de la ligne à l'aide d'une *. </metamark>


8-
Question: Si les phrases de la consigne  ResolCo (bandelettes) ont été collées sur la copie de l'élève, comment l'indique-t-on?
Réponse: On l'indiquera de la manière suivante (ne rien indiquer si elles ont été recopiées par l'élève): 
                           
<surface attachment="glued"><zone>Elle habitait dans cette maison depuis longtemps.</zone></surface>
<surface attachment="glued"><zone>Il se retourna en entendant ce grand bruit.</zone></surface>
<surface attachment="glued"><zone>Depuis cette aventure, les enfants ne sortent plus la nuit.</zone></surface>

9-
Question: Si des éléments apparaissent dans la marge, comment l'indique-t-on?
Réponse: Vous pouvez le noter dans le champ <metamark who= "transcripteur">.

Exemple:
    
</text>
<back> 
<metamark who="transcripteur">L'une des bandelettes contenant les phrases de la consigne a été collée dans la marge.</metamark></back>
</body>

Toutefois, il arrive que des éléments apparaissant dans la marge correspondent très vraisemblablement à des ajouts de la part de l'élève. Dans ce cas, il faudra les transcrire comme tel i.e. à l'aide des balises <mod type="add"><add>......</add></mod>

Exemple:
    
(...)
<lb/><mod type="add"><add>nomait Enzo</add></mod> achetait la maison car Marion avais du allait en
<lb/>Allemagne:à Berlin pour son travaille de stiliste.


Note: En cas de doute, ne pas hésiter à l'indiquer dans le champ <metamark who="transcripteur">


Exemple:
     
<back> 

<metamark who="transcripteur">Le segment textuel "nomait Enzo" apparaît en décalage dans la marge. Il semble très probable qu'il constitue un ajout de la part de l'élève. Toutefois, on ne peut en avoir la certitude.</metamark></back>
 </body>
 
 
IMPORTANT :  quand vous utilisez la balise <mod type="XXX"> et que le passage modifié s'étend sur plusieurs lignes, il faut faire attention à ne pas fermer la balise <mod> à chaque ligne. 
Exemples :
    Ne pas transcrire : 
        

    <lb/>dans sa vie <mod type="del"><del>et <gap/> fit redécouvrir à nouveau.</del></mod>

    <lb/><mod type="del"><del>s'installa avec elle dans sa grande, ancienne</del></mod>

    <lb/><mod type="del"><del>maison, qui devint leur maison.</del></mod>

   Mais :
       

    <lb/>dans sa vie <mod type="del"><del>et <gap/> fit redécouvrir à nouveau.

    <lb/>s'installa avec elle dans sa grande, ancienne

    <lb/>maison, qui devint leur maison.</del></mod>


    (décision prise à partir du 02/09/2019)

  
   
10-
Question: Si une partie du texte est décalée de la marge, l'indique-t-on? Et, si oui, comment?
Réponse: Si ce décalage vous interpelle en tant que transcripteur et/ou que vous jugez intéressant de le mentionner, vous pouvez le transcrire en utilisant les balises <space quantity="X" unit="square"/> en remplaçant X par le nombre de carreaux de décalage par rapport à la marge. 
Dans l'exemple ci-dessous, on voit que chacune des 3 lignes de texte est décalée de 4 carreaux par rapport à la marge (cf. <space quantity="4" unit="square"/>)

Exemple:
    
<p><space quantity="4" unit="square"/> Ils avait déménagé de Toulouse pour aller
<lb/><space quantity="4" unit="square"/>dans cette maison sinystre <gap/>uelque jour plus tard
<lb/><space quantity="4" unit="square"/>elle appela ces cop</p>

11-
Question: Si l'on n'arrive pas à déterminer s'il y a un accent et/ou quel type d'accent a été utilisé par l'élève, que transcrit-on?
Réponse: Lorsqu’il est difficile de déterminer s’il s’agit d’un accent aigu, grave ou circonflexe, ou bien s'il n'y a qu'une trace d'accent, on l'indique (on n'enlève rien). Il faut alors entourer la lettre concernée des balises <unclear>... </unclear> et on choisira l'accent qui semble apparaître sur la copie à première vue. Si l'on ne parvient pas à déterminer le type d'accent utilisé par l'élève, on choisira celui qui se rapproche le plus de la prononciation (e.g. « déménager », ici on choisira l'accent aigu).
 
Exemple:

    <lb/>or.Il on perdu leur <unclear>é</unclear>cole leur amis...</p>
    <p>Un soir ils voul<unclear>é</unclear>r alle voir leur ensienne
    
12-
Question: Lorsque l'on trouve une superposition de lettres c'est-à-dire une lettre minuscule et une lettre majuscule superposées, on va soit inférer que c'est la majuscule qui a remplacé la minuscule soit l'inverse, selon l'endroit où apparaît cette superposition par exemple. e.g. Si la superposition de ces lettres apparaît après un point, on va inférer que l'élève a d'abord écrit la lettre en minuscule puis, s'étant aperçu que celle-ci vient juste après un point, il aura rectifié son erreur en écrivant cette même lettre en majuscule. Toutefois, notre inférence peut être fausse, on n'a en effet aucune certitude quant au fait de savoir quelle lettre a remplacé l'autre. Dans ce cas, comment transcrit-on cette incertitude?
Réponse: Cette incertitude sera annotée entre les balises <mod> en ajoutant l'attribut @cert  et en indiquant comme valeur "low" (<mod type="subst" cert="low">). Ainsi, on indiquera  que c'est l'action décrite par les balises qui n’est pas claire (i.e. c’est l’acte de substitution qui n’est pas clair étant donné que l'on ne sait pas avec certitude quel est l'élément qui a remplacé l’autre). (décision prise à partir du 03/09/2019)

Exemples: 
 
(...)
<lb/>le grenier et ils entendérent un autre <unclear>bu</unclear>it.<mod type="subst" cert="low"><del>e</del><add>E</add></mod>t ils


 <p>Matilde et ses amis sortir de la maison
<lb/>quand les parent de <mod type="subst" cert="low"><del>m</del><add>M</add></mod>atilde leur demand<unclear>ere</unclear>  

Dans le cas où on a une incertitude qui concerne aussi bien le type de modification que la compréhension des lettre écrites on indiquera l'incertitude à l'aide de l'attribut cert="low". Donc : 
      <mod type="subst" cert="low"><del>m</del><add>M</add></mod>
       
Par contre si on une incertitude sur la lettre supprimé ou ajouté on n' indiquera l'incertitude que pour ces éléments-ci. Donc : <mod type="subst"><del><unclear>m</unclear></del><add>M</add></mod>
 (modifié le 05 décembre) (modifié le 06/09/2019)


13-
Question: Il arrive que l'on ne soit pas sûr de déchiffrer correctement un passage supprimé ou ajouté par un élève. Comment transcrit-on ce doute?
Réponse: On utilisera dans ce cas (comme pour le cas de la question 12)  les balises <unclear>...</unclear> après les balises de type suppression (<mod type="del">) ou ajout (<mod type="add">) afin d'indiquer que nous ne sommes pas sûrs que la transcription du segment qui a été supprimé ou ajouté corresponde bien à ce qu'a voulu écrire l'élève.

Exemple:
    
<lb/><mod type="del"><del><unclear>en</unclear></del></mod> etait  h<mod type="subst"><del><gap/></del><add><unclear>en</unclear></add></mod>tait ,

IMPORTANT :  quand vous utilisez la balise <mod type="XXX"> et que le passage modifié s'étend sur plusieurs lignes, il faut faire attention à  ne pas fermer la balise <mod> à chaque ligne. 
Exemples :
    Ne pas transcrire : 
        

    <lb/>dans sa vie <mod type="del"><del>et <gap/> fit redécouvrir à nouveau.</del></mod>

    <lb/><mod type="del"><del>s'installa avec elle dans sa grande, ancienne</del></mod>

    <lb/><mod type="del"><del>maison, qui devint leur maison.</del></mod>


   Mais :
       

    <lb/>dans sa vie <mod type="del"><del>et <gap/> fit redécouvrir à nouveau.

    <lb/>s'installa avec elle dans sa grande, ancienne

    <lb/>maison, qui devint leur maison.</del></mod>

    (Décision prise à partir du 03/09/2019)


14-
Question: Si la copie que je souhaite transcrire se trouve dans un lot de copies scannées, comment dois-je procéder ?
Réponse: Deux possibilités s'offrent à vous. Nous vous invitons toutefois à privilégier  autant que possible la première solution.


Solution 1: Vous envoyez votre lot de scan et les autorisations correspondantes à l'adresse mail mathilde.lala@univ-tlse2.fr  afin que l'on dissocie, nomme et dépose sur Mycore vos fichiers. On vous enverra alors le nom de votre fichier renommé. Vous n'aurez ainsi plus qu'à vous rendre  sur Mycore (https://mycore.core-cloud.net/index.php/s/9XFaMCIwjFx59xP?path=%2Fscanspour) afin de transcrire  les copies qui vous intéressent.
 
Solution 2: Vous choisissez de dissocier et renommer vous-mêmes les copies (et autorisations correspondantes) qui vous intéressent ou l'ensemble du lot. Dans ce cas, suivre la procédure ci-dessous :
-Télécharger votre lot de copies. 
-Avec Adobe (version XI PRO): cliquer sur l’onglet « vignettes de page » (cf. icône représentant 2 pages superposées) à gauche de l’écran. Faites un clic de droit sur la page que vous souhaitez dissocier et cliquer sur 
«extraire des pages » > « extraire les pages sous forme de fichiers distincts » > « ok »  > choisissez l’emplacement où vous souhaitez enregistrer votre fichier (ex : le bureau). Récupérez ensuite votre fichier dans cet emplacement et renommez-le de manière appropriée. 
- Avec Adobe Acrobat Reader DC : cliquer sur « imprimer des pages » > « imprimer » > « enregistrer l’impression sous » > nommer alors votre fichier  puis cliquer sur « enregistrer ». 

 Notes : 
  
-Procédez de la même manière pour les autorisations correspondant aux fichiers que vous souhaitez transcrire.
 
-Le type de document doit apparaître dans le nom de votre fichier i.e. _S pour le scan de la copie, _A pour l’autorisation.
 
Exemple :
 
  EC-CE2-2015-PBOX-D1-R2-V1_S
  EC-CE2-2015-PBOX-D1-R2-V1_A
  
-Si le scan d’une copie d’élève comporte plusieurs pages,  il sera nécessaire de créer autant de fichiers que de pages rédigés par l'élève en mentionnant dans le nom de chaque fichier le numéro de la page (ne rien indiquer si la copie ne comporte qu’une seule page). 
 
Exemple :
 
EC-CM1-2015-TFGLX-D1-R1-V1-P1_S
EC-CM1-2015-TFGLX-D1-R1-V1-P2_S
 
 
Enfin, vous déposerez sur Mycore vos trois fichiers renommés: l'autorisation (dans le dossier "autorisations" qui se trouve dans le dossier "scans") et le scan dissociés (dans le dossier correspondant qui se trouve dans le dossier "scans" également) ainsi que  votre transcription lorsque vous l'aurez réalisée.

Note: Si, dans votre lot, apparaît une ou plusieurs pages concernant des métadonnées recueillies, il faudra également dissocier ce fichier en indiquant dans le nom de celui-ci le type de document dont il s'agit en ajoutant _MT à la fin du nom. Vous pourrez ensuite l'enregistrer dans mycore dans le dossier correspondant (scans>métadonnées)

Exemple:
  
CO-6e-2016-VTAC603-D1-V1_MT  
    

15-
Question: Il arrive que l’espacement entre certains morphèmes soit ambigu ou bien qu'il soit déviant de la norme (e.g. "il yavait" pour "il y avait", "ils onteu" pour "ils ont eu", "alor s" pour "alors"...etc). Doit-on normaliser la segmentation de ces unités?
Réponse: Il faut faire attention à ne pas normaliser la segmentation. La transcription doit rendre fidèlement compte du texte produit par l'élève.


Exemples: 
    sendormirent

-  transcription : sendormirent (et non s'endormirent)
   

16-
Question: Lorsqu'un scan de copie comprend plusieurs pages, faut-il réaliser 2 fichiers transcriptions distincts ou un seul?
Réponse: Si le texte rédigé par l'élève s'étend sur plusieurs pages, il faudra réaliser la totalité de la transcription du texte sur un seul fichier_T.

Exemple:
Ci-dessous, le texte de l'élève s'étend sur 2 pages:
EC-CE2-2017-TBZX-D1-R2-V1-P1_S
EC-CE2-2017-TBZX-D1-R2-V1-P2_S

La transcription des 2 pages sera réalisée sur un seul fichier:
EC-CE2-2017-TBZX-D1-R2-V1_T


17-
Question: Lorsque l'élève fait le choix d'opérer un retour à la ligne, autrement dit, lorsque le retour à la ligne n'est pas contraint par la fin  de la ligne sur la page, l'annote-t-on <lb/> ou <p>...</p>?
Réponse:  Pour les retours à la ligne effectués volontairement alors qu'il reste de l'espace disponible sur la ligne, on utilisera les balises <p>...</p> pour annoter, considérant qu'il s'agit d'un nouveau paragraphe. 
La balise <lb/> ne sera utilisée que pour annoter les retours à la ligne forcés, c'est-à-dire ceux qui sont contraints par l'absence d'espace disponible sur la feuille.

Exemple:
    
On a vu la dame qui faisait peur.
« Je suis sur qu'elle habitait dans cette maison depuis longtemps.» dit Entoine en tranblant. Et quand même il
se retourna en entendant ce grand bruit.,

Le passage ci-dessus sera annoté comme suit:
    
<p>On a vu la dame qui faisait peur.</p>
<p>« Je suis sur qu'elle habitait dans cette maison depuis longtemps.» dit Entoine en tranblant. Et quand même il
<lb/>se retourna en entendant ce grand bruit.,<p>


18-
Question: Lorsqu'un  ou plusieurs éléments du texte sont soulignés ou surlignés, comment l'annote-t-on?
Réponse: Pour annoter des éléments textuels soulignés et surlignés, on utilisera les balises <hi rend="underline">....</hi>

Exemple:
    
        Une nuit effrayante
(...)
Il avait en faite entandu sa mère. Donc
Depuis cette aventure les enfants ne sortent plus la nuit.


Le passage ci-dessus sera annoté comme suit:
    
<p><hi rend="underline">Une nuit effrayante</hi></p>
       
<p>Il avait en faite entandu sa mère. Donc
<lb/><hi rend="underline">Depuis cette aventure les enfants ne sortent plus la nuit.</hi></p>


IMPORTANT :  quand vous utilisez la balise <hi rend="underline"> et que le passage souligné s'étend sur plusieurs lignes, il faut faire attention à ne pas fermer la balise à chaque ligne.
Exemples :
    Ne pas transcrire : 

    <lb/><hi rend="underline">Il se retourna</hi>

    <lb/><hi rend="underline">en entendant ce grand bruit.</hi> C'etait celui d'un coup de fusil.

   Mais :
    <lb/><hi rend="underline">Il se retourna 
    <lb/>en entendant ce grand bruit.</hi> C'etait celui d'un coup de fusil.
(Modifié le 02/04/2019)

19-
Question: Lorsque l'élève n'a pas segmenté deux morphèmes en première intention mais l'a effectué en deuxième intention au moyen d'une barre verticale par exemple, comment l'annote-t-on?
Réponse: Dans ce cas de segmentation "après coup", on transcrira l'espace et on ajoutera une précision en <metamark>.

Exemple:
    
L'enfant prévenasa soeur

La phrase ci-dessus sera transcrite comme suit:
<p>L'enfant prévena sa soeur</p>

et on ajoutera la métamarque suivante:
<metamark who="transcripteur"> au départ, l'élève a écrit "prévenasa soeur", il n'a segmenté qu'en deuxième intention au moyen d'un trait vertical</metamark>


20-
Question : Lorsque l'élève a rédigé son texte sur 2 pages (recto/verso) mais que la copie a été scannée en 3 fois, qu'indique-t-on dans le champ <extent>, 2 ou 3?
Réponse : Lorsque le nombre de pages et le nombre de scans pour une même copie ne correspondent pas, on notera dans le champ <extent> le nombre de pages sur lesquelles s'étend le texte de l'élève et on indiquera en <metamark> le nombre de scans à transcrire pour cette copie afin que le/la transcripteur/trice n'en omette aucun.
 
 Exemple pour un texte rédigé sur 3 pages (recto/verso/recto) et scanné en 5 fois :
    
<extent>3</extent>

<metamark who="transcripteur">L'élève a rédigé son texte sur 3 pages (recto/verso/recto) mais la copie a été scannée en 5 fois. Attention : Il y a donc 5 pages de scans à transcrire.</metamark>

21- (décision prise à partir 05/10/2018)
Question : Lorsque l'élève a utilisé du correcteur blanc ou un effaceur, comment l'indique-t-on ? 
Réponse : Nous indiquerons en metamark comme suit que l'élève a utilisé de l'effaceur et/ou du correcteur dans sa copie. 

Exemple :
     <metamark who="transcripteur">Dans cette copie certains passages ont été supprimés via un effaceur/correcteur blanc.</metamark>
     
22- (décision prise à partir 05/10/2018)
Question : Lorsque un élève a signé sa copie, comment l'indique-t-on ? 
Réponse : Nous indiquerons en metamark comme suit  :
    
    <metamark who="transcripteur">L'élève a signé la copie en bas de page.</metamark>
    
    
23- (décision prise à partir du 03/09/2019) 
Question : Lorsque un élève effectue une césure en allant à la ligne à l'aide d'un tiret, comment l'indique-t-on ? 
Réponse :  Nous transcrirons le mot en entier entre la balise <note> qui prend l'attribut @type avec la valeur "cesure".

Exemple :
    par la fenêtre une horde de zonbie qui travers-
    ait le jardin ils cassèrent la porte
    
    On transcrit : 
         <lb/>par la fenêtre une horde de zonbie qui <note type="cesure">traversait</note>

    <lb/>le jardin ils cassèrent la porte


> revoir en indiquant 
traver<lb type="hyphen"/>sait

Problèmes recensés ou remarques pour l'amélioration du guide  
  
Indiquez ici les problèmes rencontrés : une situation pour laquelle rien n'est indiqué dans le guide ou une situation pour laquelle la proposition du guide n'est pas satisfaisante.
Pour ce faire, notez le nom du fichier concerné et une courte description du problème, ainsi que votre nom.
Si vous transcrivez plusieurs copies et que vous rencontrez certaines difficultés, il serait intéressant d'en indiquer la fréquence e.g. sur 20 fichiers transcrits j'ai rencontré X fois ce type de problème. Cela nous permettra de quantifier les difficultés.


ERREURS FRÉQUENTS DE TRANSCRIPTION :  

XML :  
- non fermeture des balises  : ex: <mod type="subst"><del>s<add>c</add>ette</mod>    au lieu de : <mod type="subst"><del>s</del><add>c</add>ette</mod>  
- balises autofermantes mal fermées ou pas fermée : ex: </lb> au lieu de <lb/> 
- nom des balises et des attributs : on retoruve tpe ou typ ou tpye, sust, subt, susbt...  
- on ne laisse pas d'espace entre le texte et la balise fermante.  
- attention la balise attachement prend en enfant la balise zone, mais cela n'est pas le cas pour la balise <hi rend="underline"> 

TRANSCRIPTION :  
- mots corrigés dans la transcription : il faut vraiment être très attentifs à ne pas corriger pendant la transcription, il faut transcrire les mots tels quels. Également pour les accents il faut faire attention à ne pas en ajouter si l'enfant ne les utilise pas.  
- passages manquants : faire attention à ne pas sauter des lignes et perdre des bouts de textes    
- attention aux copier coller de la phrase de la consigne : si l'enfant à récopié le texte des bandelettes il se peut qu'il y ait des erreurs, dans ce cas il faudra reproduire les passages avec les erreurs, si vous faites des copier coller des phrase de la consigne, faites attention à bien vérifier ces cas.  
- peu de copie (mais on sait jamais) : si vous avez fait beaucoup de transcriptions et vous avez en tête l'ordre précis des bandelettes faites attention : il se peut que l'enfant ne respecte pas cet ordre-là.  
- mots mal tapés : quand vous transcrivez vite, faites attention aux touches, on retrouve des slash au lieu du point, des f au lieu des g ect : relisez-vous une fois la transcription finie !  
- Pas de ponctuation dans les metamark : les phrases doivent terminer par un point. 
- Mauvais spacement entre les mots et les signes de ponctuation : une partie du framapad est dédiée à cela, il faut bien l'avoir en tête. 


  

Liste des copies transcrites et déposées sur MyCore : 
    
Il faut SYSTEMATIQUEMENT les nommer comme suit en séparant les valeurs avec un | (alt Gr+6 sous Windows):  

Transcripteur/trice + Relecteur/trice | nom du fichier transcription xml | prénom de l'enfant (si précisé) | documents dont on dispose i.e. Transcription "T" Scan "S" Autorisation "A"

Exemple:  Mathilde | EC-CE2-2015-PBOX-D1-R1-V1_T.xml | Milan | TSA


Niveau Master 2 :


Niveau 3e :
    
CO-3e-2016-VTAC305-D1-R-V1_T.xml
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R1-V1_T.xml | Tim | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R2-V1_T.xml | Gabriel | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R3-V1_T.xml | Maxence | TSA
Andréane et Silvia  | CO-3e-2016-VTAC305-D1-R4-V1_T.xml | Dylan | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R5-V1_T.xml | Élodie | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R6-V1_T.xml | Lucille | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R7-V1_T.xml | Romane | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R8-V1_T.xml | Romain | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R9-V1_T.xml | Margot | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R10-V1_T.xml | Rayan | TSA
Andréane et Silvia  | CO-3e-2016-VTAC305-D1-R11-V1_T.xml |Ewan | TSA
Andréane et Silvia  | CO-3e-2016-VTAC305-D1-R12-V1_T.xml | Tino | TSA
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R13-V1_T.xml | Lenny | TSA 
Andréane et Silvia  | CO-3e-2016-VTAC305-D1-R14-V1_T.xml | Maelane | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R15-V1_T.xml | Esma | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R16-V1_T.xml | Jade | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R17-V1_T.xml | Valentin | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R18-V1_T.xml | Léa | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R19-V1_T.xml | Flavien | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R20-V1_T.xml | Esteban | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R21-V1_T.xml | Amina |TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R22-V1_T.xml | Geoffroy | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R23-V1_T.xml | Yohann | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R24-V1_T.xml | Ilham | TSA 
Andréane et Silvia | CO-3e-2016-VTAC305-D1-R25-V1_T.xml | Marie | TSA 



Niveau 4e :

CO-4e-2016-TCPTX-D1-R1-V1_T.xml
Silvia et Yassine | CO-4e-2016-TCPTX-D1-R1-V1_T.xml | Baptiste | TSA
Silvia et Yassine | CO-4e-2016-TCPTX-D1-R2-V1_T.xml | Eulalie | TSA
Silvia et Yassine | CO-4e-2016-TCPTX-D1-R3-V1_T.xml | Lila | TSA
Silvia et Yassine | CO-4e-2016-TCPTX-D1-R4-V1_T.xml | Mehdi | TSA
Silvia et Yassine | CO-4e-2016-TCPTX-D1-R5-V1_T.xml | Méril | TSA

CO-4e-2018-LSPJJRD-D1-R-V1_T.xml
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R1-V1_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R2-V1_T.xml |  | TSA 
Inconnu et Carla | CO-4e-2018-LSPJJRD-D1-R3-V1_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R4-V1_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R5-V1_T.xml |  | TSA 
Anastasiia et Jade | CO-4e-2018-LSPJJRD-D1-R6-V1_T.xml |  | TSA 
Anastasiia et Jade | CO-4e-2018-LSPJJRD-D1-R7-V1_T.xml |  | TSA 
Anastasiia et Jade | CO-4e-2018-LSPJJRD-D1-R8-V1_T.xml |  | TSA 
Anastasiia et Jade | CO-4e-2018-LSPJJRD-D1-R9-V1_T.xml |  | TSA 
Anastasiia et Jade | CO-4e-2018-LSPJJRD-D1-R10-V1_T.xml |  | TSA 
Anastasiia et Alexis | CO-4e-2018-LSPJJRD-D1-R11-V1_T.xml |  | TSA 
Anastasiia et Alexis | CO-4e-2018-LSPJJRD-D1-R12-V1_T.xml |  | TSA 
Anastasiia et Alexis | CO-4e-2018-LSPJJRD-D1-R13-V1_T.xml |  | TSA 
Anastasiia et Alexis | CO-4e-2018-LSPJJRD-D1-R14-V1_T.xml |  | TSA 
Anastasiia et Alexis | CO-4e-2018-LSPJJRD-D1-R15-V1_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R1-V16_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R1-V17_T.xml |  | TSA 
Anastasiia et Carla | CO-4e-2018-LSPJJRD-D1-R1-V18_T.xml |  | TSA 

Niveau 6e :
        
CO-6e-2016-VTAC603-D1-R-V1_T.xml
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R1-V1_T.xml | Manon | TSA 
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R2-V1_T.xml | Matteo | TSA 
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R3-V1_T.xml | Noa | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R4-V1_T.xml | Roman | TSA 
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R5-V1_T.xml | Lisa | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R7-V1_T.xml | Enzo | TSA 
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R8-V1_T.xml | Sofiane | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R9-V1_T.xml | Yanis | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R10-V1_T.xml | Maia | TSA 
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R11-V1_T.xml | Lilian | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R12-V1_T.xml | Melissa | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R13-V1_T.xml | Clémence | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R14-V1_T.xml | Nolan | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R15-V1_T.xml | Carina | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R16-V1_T.xml | Eva | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R17-V1_T.xml | Modhis | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R18-V1_T.xml | Enzo | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R19-V1_T.xml | Rafael | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R20-V1_T.xml | Célia | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R21-V1_T.xml | Angie | TSA
Astrid et Silvia | CO-6e-2016-VTAC603-D1-R22-V1_T.xml | Justine | TSA
Andréane et Silvia | CO-6e-2016-VTAC603-D1-R23-V1_T.xml | Elie | TSA

CO-6e-2016-PJPR5-D1-R-V1_T
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R1-V1_T.xml | Laurine | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R2-V1_T.xml | Ambre | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R3-V1_T.xml | Nolan | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R4-V1_T.xml | Enzo | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R5-V1_T.xml | Chloé | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R6-V1_T.xml | Fabrice | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R7-V1_T.xml | Maëlys | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R8-V1_T.xml | Lisa | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R9-V1_T.xml | Tyssandre | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R10-V1_T.xml | Margaux | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R11-V1_T.xml | Abel | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R12-V1_T.xml | Loudivin | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R13-V1_T.xml | Léna | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R14-V1_T.xml | Lola | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R15-V1_T.xml | Louison | TSA
Silvia et Yassine | CO-6e-2016-PJPR5-D1-R16-V1_T.xml | Olivier | TSA

CO-6e-2016-PJPR1-D1-R-V1_T
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R1-V1_T.xml | Flavien |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R2-V1_T.xml | Marie |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R3-V1_T.xml | Célia |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R4-V1_T.xml | Justine |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R5-V1_T.xml | Cloé |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R6-V1_T.xml | Alexis |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R7-V1_T.xml | Jennifer |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R8-V1_T.xml | Alexis |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R9-V1_T.xml | Jad |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R10-V1_T.xml | Giovanni |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R11-V1_T.xml | Célia |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R12-V1_T.xml | Axel |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R13-V1_T.xml | Flavyne |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R14-V1_T.xml | Ben-Karim |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R15-V1_T.xml | Léa |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R16-V1_T.xml | Romane |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R17-V1_T.xml | Titouan |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R18-V1_T.xml | Gabriel |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R19-V1_T.xml | Sondon |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R20-V1_T.xml | Alia |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R21-V1_T.xml | Joachim |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R22-V1_T.xml | Déborah |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R23-V1_T.xml | Luna |TSA
Yassine et Silvia | CO-6e-2016-PJPR1-D1-R24-V1_T.xml | Mathys |TSA

CO-6e-2016-PJPR4-D1-R-V1_T
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R1-V1_T.xml | Martin |TSA
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R2-V1_T.xml | Cedric |TSA
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R3-V1_T.xml | Louise |TSA
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R4-V1_T.xml | Lisie |TSA
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R5-V1_T.xml | Suhèda |TSA
Yassine et Silvia | CO-6e-2016-PJPR4-D1-R6-V1_T.xml | Mariem |TSA

CO-6e-2017-VTAC602-D1-R-V1_T
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R1-V1_T.xml | Léa | TSA
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R2-V1_T.xml | Shany | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R3-V1_T.xml | Nassima | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R4-V1_T.xml | Kenny | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R5-V1_T.xml | Eva | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R6-V1_T.xml | Lucca | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R7-V1_T.xml | Sarah | TSA
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R8-V1_T.xml | Jossef | TSA
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R9-V1_T.xml | Paul | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R10-V1_T.xml | Romane | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R11-V1_T.xml | Mael | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R12-V1_T.xml | Benoît | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R13-V1_T.xml | Luigi | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R14-V1_T.xml | Sergiu | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R15-V1_T.xml | Ema | TSA
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R16-V1_T.xml | Mathis | TSA
Inconnu et Alexis | CO-6e-2017-VTAC602-D1-R17-V1_T.xml | Peadar | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R18-V1_T.xml | Agathe | TSA
Inconnu et Carla | CO-6e-2017-VTAC602-D1-R19-V1_T.xml | Griane | TSA
Inconnu et Inconnu | CO-6e-2017-VTAC602-D1-R20-V1_T.xml | Mehdi | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R21-V1_T.xml | Noa | TSA
Inconnu et Jade | CO-6e-2017-VTAC602-D1-R22-V1_T.xml | Anthony | TSA

CO-6e-2018-VTAC605-D1-R-V1_T
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R1-V1_T.xml | Iris | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R2-V1_T.xml | Anays | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R3-V1_T.xml | Wassim | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R4-V1_T.xml | Manèle | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R5-V1_T.xml | Tao | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R6-V1_T.xml | Bastien | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R7-V1_T.xml | Nathan | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R8-V1_T.xml | Perle | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R9-V1_T.xml | Solène | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R10-V1_T.xml | Florentin | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R11-V1_T.xml | Gabriel | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R12-V1_T.xml | Auxence | TSA
Inconnu et Alexis | CO-6e-2018-VTAC605-D1-R13-V1_T.xml | Rafaela | TSA
Inconnu et Alexis | CO-6e-2018-VTAC605-D1-R14-V1_T.xml | Manon | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R15-V1_T.xml | Emilie | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R16-V1_T.xml | Nathan | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R17-V1_T.xml | Lorenzo | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R18-V1_T.xml | Raphael | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R19-V1_T.xml | Ylann | TSA
Inconnu et Carla | CO-6e-2018-VTAC605-D1-R20-V1_T.xml | Melina | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R21-V1_T.xml | Melina | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R22-V1_T.xml | Alyssya | TSA
Inconnu et Alexis | CO-6e-2018-VTAC605-D1-R24-V1_T.xml | Maely | TSA
Inconnu et Alexis | CO-6e-2018-VTAC605-D1-R25-V1_T.xml | Lola | TSA
Inconnu et Jade | CO-6e-2018-VTAC605-D1-R28-V1_T.xml | Mathis | TSA



Niveau CM2 :
    
EC-CM2-2016-SGLEA-D1-R-V1_T.xml
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R1-V1_T.xml | Sarah | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R2-V1_T.xml | Agathe | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R3-V1_T.xml | Floane | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R4-V1_T.xml | Gaspard | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R5-V1_T.xml | Elise | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R6-V1_T.xml | Antoine | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R7-V1_T.xml | Raphael | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R8-V1_T.xml | Alix | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R9-V1_T.xml | Miguel | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R10-V1_T.xml | Pia | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R11-V1_T.xml | Taika | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R13-V1_T.xml | Alexis | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R14-V1_T.xml | Marianne | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R15-V1_T.xml | Louis | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R16-V1_T.xml | Lila | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R17-V1_T.xml | Jean-Baptiste | TSA 
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R18-V1_T.xml | Marin | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R19-V1_T.xml | Clémence | TSA
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R20-V1_T.xml | Emma | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R21-V1_T.xml | Gabrielle | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R22-V1_T.xml | Juliette | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEA-D1-R23-V1_T.xml | Anais | TSA
Silvia et Yassine | EC-CM2-2016-SGLEA-D1-R24-V1_T.xml | Henri | TSA

EC-CM2-2016-SGLEB-D1-R-V1_T.xml 
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R1-V1_T.xml | Adrien | TSA
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R2-V1_T | Naween | TSA
Andréane et Silvia | EC-CM2-2016-SGLEB-D1-R3-V1_T.xml | Luca | TSA 
Andréane et Silvia | EC-CM2-2016-SGLEB-D1-R4-V1_T.xml | Armence | TSA 
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R5-V1_T | Félix | TSA
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R6-V1_T | Hector | TSA
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R7-V1_T | Nathéo | TSA
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R9-V1_T.xml | Valentin | TSA 
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R10-V1_T | Lili-Jeanne | TSA
Andréane et Silvia | EC-CM2-2016-SGLEB-D1-R12-V1_T.xml | Mathilde | TSA
Andérane et Silvia | EC-CM2-2016-SGLEB-D1-R13-V1_T.xml | Camille | TSA 
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R14-V1_T | Constance | TSA
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R15-V1_T.xml | Jason | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R16-V1_T.xml | Maya | TSA 
Silvia et Astrid | EC-CM2-2016-SGLEB-D1-R17-V1_T | Ninon | TSA
Silvia et Yassine | EC-CM2-2016-SGLEB-D1-R18-V1_T | Blanche | TSA
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R20-V1_T.xml | Wystan | TSA 
Silvia et Yassine | EC-CM2-2016-SGLEB-D1-R21-V1_T.xml | Inès | TSA
Andréane et Silvia | EC-CM2-2016-SGLEB-D1-R23-V1_T.xml | Jules | TSA 
Astrid et Silvia | EC-CM2-2016-SGLEB-D1-R24-V1_T.xml | Lou | TSA 
Andréane et Silvia | EC-CM2-2016-SGLEB-D1-R25-V1_T.xml | Celia | TSA

EC-CM2-2016-BMLX-D1-R-V1_T.xml
Mathilde et Silvia | EC-CM2-2016-BMLX-D1-R1-V1_T.xml | ? |TSA
Mathilde et Silvia | EC-CM2-2016-BMLX-D1-R2-V1_T.xml | Camille |TSA
Mathilde et Silvia | EC-CM2-2016-BMLX-D1-R3-V1_T.xml | Maxime |TSA
Mathilde et Silvia | EC-CM2-2016-BMLX-D1-R4-V1_T.xml | Cintayni |TSA
Mathilde et Silvia | EC-CM2-2016-BMLX-D1-R5-V1_T.xml | Marianne |TSA


EC-CM2-2016-MQRVX-D1-R-V1_T.xml 
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF1-V1_T.xml | RF1 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF3-V1_T.xml | RF3 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF4-V1_T.xml | RF4 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF5-V1_T.xml | RF5 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF6-V1_T.xml | RF6 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF8-V1_T.xml | RF8 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF9-V1_T.xml | RF9 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF10-V1_T.xml | RF10 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF11-V1_T.xml | RF11 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RF14-V1_T.xml | RF14 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG1-V1_T.xml | RG1 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG7-V1_T.xml | RG7 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG12-V1_T.xml | RG12 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG13-V1_T.xml | RG13 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG15-V1_T.xml | RG15 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG16-V1_T.xml | RG16 | TSA
Yassine et Silvia | EC-CM2-2016-MQRVX-D1-RG17-V1_T.xml | RG17 | TSA

EC-CM2-2016-VRX-D1-R1-V1_T.xml
Silvia et Yassine | EC-CM2-2016-VRX-D1-R1-V1_T.xml | Angelina | TSA
Silvia et Yassine | EC-CM2-2016-VRX-D1-R2-V1_T.xml | Camille | TSA
Silvia et Yassine | EC-CM2-2016-VRX-D1-R3-V1_T.xml | Hugo | TSA
Silvia et Yassine | EC-CM2-2016-VRX-D1-R4-V1_T.xml | Maria | TSA

Niveau CM1 :

EC-CM1-2015-TFGLX-D1-R-V1_T.xml
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R1-V1_T.xml | Tony | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R2-V1_T.xml | Meliza | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R3-V1_T.xml | Abdelhadi | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R4-V1_T.xml | Nordine | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R5-V1_T.xml | Aïnhoa | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R6-V1_T.xml | Rayan | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R7-V1_T.xml | Yanis | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R8-V1_T.xml | Lou | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R9-V1_T.xml | Alice | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R10-V1_T.xml | Hugo | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R11-V1_T.xml | Arthur | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R12-V1_T.xml | Ethan | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R13-V1_T.xml | Noa | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R14-V1_T.xml | Maxime | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R15-V1_T.xml | Sérine | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R16-V1_T.xml | Thomas | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R17-V1_T.xml | Tobias | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R18-V1_T.xml | Estelle | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R19-V1_T.xml | Cassandra | TSA
Andréane et Astrid | EC-CM1-2015-TFGLX-D1-R20-V1_T.xml | Elouann | TSA

EC-CM1-2016-BRX-D1-R-V1_T.xml
Silvia et Astrid | EC-CM1-2016-BRX-D1-R1-V1_T | Laurine | TSA
Silvia et Astrid | EC-CM1-2016-BRX-D1-R2-V1_T | Mahel | TSA

EC-CM1-2017-TBZX-D1-R-V1_T.xml
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R1-V1_T.xml | Camille | TSA
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R2-V1_T.xml | Adrien | TSA
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R3-V1_T.xml | Emy | TSA
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R4-V1_T.xml | Naomi | TSA
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R5-V1_T.xml | Rose | TSA
Silvia et Astrid | EC-CM1-2017-TBZX-D1-R6-V1_T.xml | Antoine | TSA

EC-CM1-2016-VRX-D1-R1-V1_T.xml
Silvia et Yassine | EC-CM1-2016-VRX-D1-R1-V1_T.xml | Baptiste | TSA
Silvia et Yassine | EC-CM1-2016-VRX-D1-R2-V1_T.xml | Celian | TSA
Silvia et Yassine | EC-CM1-2016-VRX-D1-R3-V1_T.xml | Gambana | TSA
Silvia et Yassine | EC-CM1-2016-VRX-D1-R4-V1_T.xml | Lali | TSA
Silvia et Yassine | EC-CM1-2016-VRX-D1-R5-V1_T.xml | Nathan | TSA
Silvia et Yassine | EC-CM1-2016-VRX-D1-R6-V1_T.xml | Thomas | TSA

Niveau CE2 :

EC-CE2-2017-TBZX-D1-R-V1_T.xml
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R1-V1_T.xml | Karelle | TSA
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R2-V1_T.xml | Antton | TSA                              
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R3-V1_T.xml | Safiéton | TSA                                
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R4-V1_T.xml | Éléonore | TSA                  
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R5-V1_T.xml | Rémi | TSA                               
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R6-V1_T.xml | Amaury |  TSA                               
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R7-V1_T.xml | Romain | TSA                               
Silvia et Astrid | EC-CE2-2017-TBZX-D1-R8-V1_T.xml | Mohamed | TSA       

EC-CE2-2015-PBOX-D1-R-V1_T.xml
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R1-V1_T.xml | Milan | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R2-V1_T.xml | Alban | TSA 
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R3-V1_T.xml | Julien | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R4-V1_T.xml | Quentin | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R5-V1_T.xml | Mathieu | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R6-V1_T.xml | Ange | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R7-V1_T.xml | Noam | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R8-V1_T.xml | Even | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R9-V1_T.xml | Enzo | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R10-V1_T.xml | Romain | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R11-V1_T.xml | Aurore | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R12-V1_T.xml | Loulie | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R13-V1_T.xml | Emmaëlle | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R14-V1_T.xml | Amélie | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R15-V1_T.xml | Lisa | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R16-V1_T.xml | Noémie | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R17-V1_T.xml | Clémence | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R18-V1_T.xml | Emma | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R19-V1_T.xml | Agathe | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R20-V1_T.xml | Naïla | TSA
Mathilde et Astrid | EC-CE2-2015-PBOX-D1-R21-V1_T.xml | Louise | TSA

EC-CE2-2016-SGLEB-D1-R-V1_T.xml
Silvia et Astrid | EC-CE2-2016-SGLEB-D1-R1-V1_T.xml | Maxime | TSA
Silvia et Astrid | EC-CE2-2016-SGLEB-D1-R2-V1_T.xml | Jules | TSA

EC-CE2-2016-VRX-D1-R-V1_T
Yassine, Silvia, Astrid | EC-CE2-2016-VRX-D1-R1-V1_T.xml | Amendine | TSA
Yassine, Silvia, Astrid | EC-CE2-2016-VRX-D1-R2-V1_T.xml | Ana | TSA
Yassine, Silvia, Astrid | EC-CE2-2016-VRX-D1-R3-V1_T.xml | Quentin | TSA
Yassine, Silvia, Astrid | EC-CE2-2016-VRX-D1-R4-V1_T.xml | Zoé | TSA

Niveau M2 :

UN-M2-2018-TUTJ2-D1-R-V1_T 
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R1-V1_T.xml | Aglaé | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R2-V1_T.xml | Clémentine | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R3-V1_T.xml | Eugenie | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R4-V1_T.xml | Océane | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R5-V1_T.xml | Lucie | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R6-V1_T.xml | Christine | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R7-V1_T.xml | Astrid | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R8-V1_T.xml | Louise | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R9-V1_T.xml | Clamança | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R10-V1_T.xml | Cassiopé | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R11-V1_T.xml | Karla | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R12-V1_T.xml | Kie | TSA
Astrid et Silvia | UN-M2-2018-TUTJ2-D1-R13-V1_T.xml | Chiara | TSA

 
Étudiants allophones B2:

Alexis et Carla | UN-B2-2018-TUTJ2-D1-R1-V1_T.xml | Nari | TSA
Jade et Carla | UN-B2-2018-TUTJ2-D1-R2-V1_T.xml | Vanessa | TSA
Jade et Carla | UN-B2-2018-TUTJ2-D1-R3-V1_T.xml | Nora | TSA
Alexis et Jade | UN-B2-2018-TUTJ2-D1-R4-V1_T.xml | Suzanne | TSA
Jade et Carla | UN-B2-2018-TUTJ2-D1-R5-V1_T.xml | Xue | TSA
Carla et Jade | UN-B2-2018-TUTJ2-D1-R6-V1_T.xml | Yuan | TSA
Alexis et Jade | UN-B2-2018-TUTJ2-D1-R7-V1_T.xml | Thi Thai An | TSA
Jade et Alexis | UN-B2-2018-TUTJ2-D1-R8-V1_T.xml | Jennifer | TSA
Jade et Alexis | UN-B2-2018-TUTJ2-D1-R9-V1_T.xml | Luis | TSA
Carla et Alexis | UN-B2-2018-TUTJ2-D1-R10-V1_T.xml | Asme | TSA
Jade et Carla | UN-B2-2018-TUTJ2-D1-R11-V1_T.xml | Santiago | TSA
Alexis et Jade | UN-B2-2018-TUTJ2-D1-R12-V1_T.xml | Viktoria | TSA
Carla et Alexis | UN-B2-2018-TUTJ2-D1-R13-V1_T.xml | Pinar | TSA
Carla et Jade | UN-B2-2018-TUTJ2-D1-R14-V1_T.xml | Mohamed | TSA
Carla et Alexis | UN-B2-2018-TUTJ2-D1-R15-V1_T.xml | Tenecia | TSA
