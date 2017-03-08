#Bienvenue dans ce tutoriel intitulé "Distances-Domiciles-ecoles".

Cette page présente les différentes étapes qui amènent à la réalisation d'un calcul de distance et de temps entre les adresses des élèves résidents dans le Nord de Paris intra-muros et les établissements scolaires suivants : ANTOINE COYSEVOX (18e), HECTOR BERLIOZ (18e), MARIE CURIE (18e), GERARD PHILIPE (18e), HENRI BERGSON (19e) et EDOUARD PAILLERON (19e). L'objectif est donc de calculer la distance le long du filaire de voirie de chaque élève du fichier aux deux collèges du secteur multi-collèges auquel il appartient.

Pour pouvoir suivre pas à pas cette présentation, il vous faudra vous munir du logiciel de système d'informations géographiques QGIS. Vous pouvez le télécharger ici : https://www.qgis.org/fr/site/forusers/download.html.

##I-Modélisation des différentes addresses via QGIS

Dans un premier temps, il vous faut récupérer le fichiers adresses des élèves et des collèges. Vous pouvez cliquer [[ici|adresses_smc]] pour récupérer ce fichier en format .csv. Une fois enregistré, lancez QGIS. Ajoutez la couche des points du fichier en mode vecteur. Vous obtenez ceci : (+impression écran). Ensuite, afin d'avoir le filaire de voirie et la représentation schématique et agrégé par nom de voies du réseau des voies publiques et privées de Paris, vous devez importer des jeux de données que vous trouverez en cliquant [[ici|http://cassini-apur.opendata.arcgis.com/datasets?q=apur_bd_reference&page=2&sort_by=name&sort_order=asc]]. Vous trouverez les voies ainsi que les voies ferrées pour le réseau de métro, tramway et RER.

##II-Calculs des distances les plus courtes