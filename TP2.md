\-- 1. **Obtenir la liste des 10 villes les plus peuplées en 2012**



SELECT ville\_nom\_reel, ville\_population\_2012

FROM   villes\_france\_free

ORDER BY ville\_population\_2012 DESC NULLS LAST

FETCH FIRST 10 ROWS ONLY;



*Résultat :*



Paris		2211000

Marseille	851400

Lyon		474900

Toulouse	439600

Nice		344900

Nantes		283300

Strasbourg	272100

Montpellier	253000

Bordeaux	235900

Lille		225800



\-- 2. **Obtenir la liste des 50 villes ayant la plus faible superficie**



SELECT ville\_nom\_reel, ville\_surface

FROM   villes\_france\_free

ORDER BY ville\_surface ASC

FETCH FIRST 50 ROWS ONLY;



*Résultat :*



Castelmoron-d'Albret	0.04

Plessix-Balisson	0.08

Vaudherland		0.09

Lannoy			0.18

Saint-Antoine		0.2

Mallièvre		0.2

La Ferrière-sur-Risle	0.24

Sainte-Marie		0.28

Bourg-le-Roi		0.36

Mont-Louis		0.39

Le Catelet		0.41

Riverie			0.42

La Roche-Bernard	0.43

Châtelaudren		0.46

Moncontour		0.48

Sainte-Foy-la-Grande	0.51

Saint-Laurent-sur-Saône	0.53

Sassis			0.53

Thuy			0.53

Monpazier		0.53

Vieux-Port		0.57

Bécherel		0.57

Mont-Dauphin		0.58

Saint-Jean-de-Losne	0.58

Fays-la-Chapelle	0.58

Île-de-Sein		0.6

Barfleur		0.6

Saint-Thiébault		0.61

Neufvillage		0.61

Le Mêle-sur-Sarthe	0.62

Schirrhoffen		0.63

La Loge			0.68

La Walck		0.68

Le Pré-Saint-Gervais	0.7

Couptrain		0.71

Armenteule		0.71

Sainte-Ruffine		0.71

Margency		0.72

Noës-près-Troyes	0.73

Île-Molène		0.75

Lugagnan		0.75

Chêne-Sec		0.76

Gouzangrez		0.77

Saint-Pantaléon		0.78

Piazzali		0.78

Château-Verdun		0.79

Estarvielle		0.82

Trébons-de-Luchon	0.83

Bourg-sous-Châtelet	0.84

Locquénolé		0.85



\-- 3. **Obtenir la liste des départements d’outres-mer, c’est-à-dire ceux dont le numéro de département commencent par “97”**



SELECT departement\_code, departement\_nom

FROM   departement

WHERE  departement\_code LIKE '97%';



*Résultat :*



976	Mayotte

971	Guadeloupe

973	Guyane

972	Martinique

974	Réunion



\-- 4. **Obtenir le nom des 10 villes les plus peuplées en 2012, ainsi que le nom du département associé**



SELECT v.ville\_nom\_reel, v.ville\_population\_2012, d.departement\_nom

FROM   villes\_france\_free v

JOIN   departement d ON UPPER(d.departement\_code) = v.ville\_departement

ORDER BY v.ville\_population\_2012 DESC NULLS LAST

FETCH FIRST 10 ROWS ONLY;



*Résultat :*



Paris		2211000	Paris

Marseille	851400	Bouches-du-Rhône

Lyon		474900	Rhône

Toulouse	439600	Haute-Garonne

Nice	        344900	Alpes-Maritimes

Nantes	        283300	Loire-Atlantique

Strasbourg	272100	Bas-Rhin

Montpellier	253000	Hérault

Bordeaux	235900	Gironde

Lille	        225800	Nord



\--5. **Obtenir la liste du nom de chaque département, associé à son code et du nombre de commune au sein de ces département, en triant afin d’obtenir en priorité les départements qui possèdent  le plus de communes**



SELECT d.departement\_nom, d.departement\_code, COUNT(\*) AS nb\_communes

FROM   departement d

JOIN   villes\_france\_free v ON v.ville\_departement = UPPER(d.departement\_code)

GROUP BY d.departement\_nom, d.departement\_code

ORDER BY nb\_communes DESC;



\-- 6. **Obtenir la liste des 10 plus grands départements, en terme de superficie**



SELECT d.departement\_nom, d.departement\_code, SUM(v.ville\_surface) AS superficie

FROM   departement d

JOIN   villes\_france\_free v ON v.ville\_departement = UPPER(d.departement\_code)

GROUP BY d.departement\_nom, d.departement\_code

ORDER BY superficie DESC

FETCH FIRST 10 ROWS ONLY;



\-- 7. **Compter le nombre de villes dont le nom commence par “Saint”**



SELECT COUNT(\*) AS nb\_villes\_saint

FROM   villes\_france\_free

WHERE  ville\_nom\_reel LIKE 'Saint%';



*Résultat :*



4260



\-- 8. **Obtenir la liste des villes qui ont un nom existants plusieurs fois, et trier afin d’obtenir en premier celles dont le nom est le plus souvent utilisé par plusieurs communes**



SELECT ville\_nom, COUNT(\*) AS nb\_communes

FROM   villes\_france\_free

GROUP BY ville\_nom

HAVING COUNT(\*) > 1

ORDER BY nb\_communes DESC;



*Résultat :*



SAINTE-COLOMBE	14

SAINT-SAUVEUR	12

BEAULIEU	11

SAINTE-MARIE	11

SAINT-AUBIN	10

SAINT-LOUP	10

SAINT-SULPICE	10

LE PIN		10

SAINT-REMY	10

SAINT-MEDARD	9

SAINT-MICHEL	9

SAINT-HILAIRE	9

SAINT-CHRISTOPHE9

BEAUMONT	9

SAINT-PAUL	9

SAINT-MARCEL	9

SAINT-CLEMENT	8

SAINT-HIPPOLYTE	8

BRION		8

SAINTE-RADEGONDE8

SAINT-LEGER	8

SAINT-GEORGES	8

SAINTE-CROIX	8

SAINT-PIERRE	8

SAINT-JUST	8

VERRIERES	8

FLEURY		7

SAINT-SYMPHORIEN7

MONTAUT		7

SAINTE-GEMME	7

FERRIERES	7

SAINT-JULIEN	7

SAINT-SATURNIN	7

SAINT-AVIT	7

MONS		7

CAUMONT		7

SAINT-LAURENT	7

FRANCHEVILLE	7

BUSSIERES	7

VARENNES	7

BELMONT		7

FAVEROLLES	7

SAINT-FELIX	6

SAINT-BARTHELEMY6

FONTENAY	6

SAINT-GILLES	6

SAINT-BRICE	6

MAZEROLLES	6

COURCELLES	6

SAINT-MARTIN	6

SAINT-MARTIAL	6

BRIE		6



(…)



\-- 9. **Obtenir en une seule requête SQL la liste des villes dont la superficie est supérieur à la superficie moyenne**



SELECT ville\_nom\_reel, ville\_surface

FROM   villes\_france\_free

WHERE  ville\_surface > (SELECT AVG(ville\_surface) FROM villes\_france\_free)

ORDER BY ville\_surface DESC;



\-- 10. **Obtenir la liste des départements qui possèdent plus de 2 millions d’habitants**



SELECT d.departement\_nom, d.departement\_code, SUM(v.ville\_population\_2012) AS population

FROM   departement d

JOIN   villes\_france\_free v ON v.ville\_departement = UPPER(d.departement\_code)

GROUP BY d.departement\_nom, d.departement\_code

HAVING SUM(v.ville\_population\_2012) > 2000000

ORDER BY population DESC;





\-- 11. **Remplacez les tirets par un espace vide, pour toutes les villes commençant par “SAINT-” (dans la colonne qui contient les noms en majuscule)**



UPDATE villes\_france\_free

SET    ville\_nom = REPLACE(ville\_nom, '-', ' ')

WHERE  ville\_nom LIKE 'SAINT-%';



COMMIT;







