notepad++ (dernière version 7.8.1)

1. charger le fichier xml dans NotePad++
2. vérifier la syntaxe : 
	> Compléments : XML tools*
	> Check XML Syntax Now
3. appliquer la transformation XSLT resolco_withoutScan.xsl : 
	> Modules d'extension : XML tools
	> XSL Transformation
		(a) Sélectionner la feuille de style à appliquer : resolco_withoutScan.xsl
		(laisser les options vides)
		(b) Cliquer sur "Transform"
4. Le résultat de la transformation génère un nouveau fichier XXX.html, l'enregistrer sous le nom test.html
5. Visualiser le fichier test.html via un navigateur web (firefox)
6. Ouvrir le scans correspondant en parallèle
7. Vérifier la transcription
	- En cas de modification, enregistrer l'XML et refaire la transformation (étape 3 et 4 puis rafraîchir Firefox)	
8. Une fois la transcription vérifiée, indiquer dans le teiHeader (juste avant la balise </titleStmt>) :
        <respStmt>
          	<resp>Vérification finale de la transcription au format XML - TEIP5</resp>
          	<name>XXX</name>
        </respStmt>
9. Vérifier le teiHeader notamment le nombre de pages (fileDesc>sourceDesc>extent) et la date de rédaction (profileDesc>settingDesc>setting>date)
10. Enregistrer le nouveau fichier .xml dans le dossier réservé aux transcriptions finales (T_finies)
(le fichier test.html n'est pas à sauvegarder. L'écraser lors de la prochaine vérification)

* Si ces compléments ne sont pas installés, aller dans "Modules d'extension" > Gestionnaire des modules d'extension
