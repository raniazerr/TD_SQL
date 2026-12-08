**-- 1. Obtenir l’utilisateur ayant le prénom “Muriel” et le mot de passe “test11”, sachant que l’encodage du mot de passe est effectué avec l’algorithme Sha1.**



SELECT \*

FROM   client

WHERE  prenom = 'Muriel'

AND    password = LOWER(RAWTOHEX(STANDARD\_HASH('test11', 'SHA1')));



*Résultat :*



11	Muriel	Dupuis	muriel@example.com	Paris	100c4e57374fc998e57164d4c0453bd3a4876a58



**-- 2. Obtenir la liste de tous les produits qui sont présent sur plusieurs commandes.**



SELECT nom, COUNT(DISTINCT commande\_id) AS nb\_commandes

FROM   commande\_ligne

GROUP BY nom

HAVING COUNT(DISTINCT commande\_id) > 1

ORDER BY nb\_commandes DESC, nom;



*Résultat :*



Produit 6D	4

Produit 67	3

Produit 00	2

Produit 07	2

Produit 12	2

Produit 2E	2

Produit 3C	2

Produit 52	2

Produit 78	2

Produit 8A	2

Produit 93	2

Produit 95	2

Produit C4	2

Produit D6	2

Produit D9	2

Produit DD	2

Produit DE	2

Produit E1	2

Produit FC	2



**-- 3. Obtenir la liste de tous les produits qui sont présent sur plusieurs commandes et y ajouter une colonne qui liste les identifiants des commandes associées.**



SELECT nom,

&#x20;      COUNT(DISTINCT commande\_id) AS nb\_commandes,

&#x20;      LISTAGG(DISTINCT commande\_id, ', ') WITHIN GROUP (ORDER BY commande\_id) AS liste\_commandes

FROM   commande\_ligne

GROUP BY nom

HAVING COUNT(DISTINCT commande\_id) > 1

ORDER BY nb\_commandes DESC, nom;



*Résultat :*



Produit 6D	4	23, 29, 40, 41

Produit 67	3	15, 17, 26

Produit 00	2	5, 14

Produit 07	2	4, 10

Produit 12	2	12, 18

Produit 2E	2	16, 46

Produit 3C	2	31, 36

Produit 52	2	15, 42

Produit 78	2	2, 4

Produit 8A	2	23, 41

Produit 93	2	28, 47

Produit 95	2	22, 32

Produit C4	2	20, 46

Produit D6	2	7, 33

Produit D9	2	3, 7

Produit DD	2	20, 25

Produit DE	2	32, 48

Produit E1	2	6, 22

Produit FC	2	10, 21



**-- 4. Enregistrer le prix total à l’intérieur de chaque ligne des commandes, en fonction du prix unitaire et de la quantité**



UPDATE commande\_ligne

SET    prix\_total = quantite \* prix\_unitaire;



COMMIT;



*Résultat :*



1	1	Produit 19	3	49.57	148.71

2	1	Produit 92	4	81.24	324.96

3	1	Produit 68	2	17.48	34.96

4	2	Produit 53	4	83.69	334.76

5	2	Produit 78	6	5.99	35.94

6	3	Produit D9	7	18.91	132.37

7	4	Produit A3	8	76.57	612.56

8	4	Produit BB	10	86.14	861.4

9	4	Produit 7C	4	80.96	323.84

10	4	Produit 78	9	26.4	237.6



**-- 5. Obtenir le montant total pour chaque commande et y voir facilement la date associée à cette commande ainsi que le prénom et nom du client associé**



SELECT co.id          AS commande\_id,

&#x20;      co.date\_achat,

&#x20;      cl.prenom,

&#x20;      cl.nom,

&#x20;      SUM(li.prix\_total) AS montant\_total

FROM   commande co

JOIN   client cl         ON cl.id = co.client\_id

JOIN   commande\_ligne li ON li.commande\_id = co.id

GROUP BY co.id, co.date\_achat, cl.prenom, cl.nom

ORDER BY co.id;



*Résultat :*



1	1/1/2019, 12:00:00 AM	Arnaude	Vallee	508.63

2	1/3/2019, 12:00:00 AM	Gustave	Collin	370.7

3	1/4/2019, 12:00:00 AM	Muriel	Dupuis	132.37

4	1/7/2019, 12:00:00 AM	Olivier	Riou	2090.18

5	1/8/2019, 12:00:00 AM	Patrick	Saunier	954.22

6	1/9/2019, 12:00:00 AM	Lucas	Jung	764.37

7	1/10/2019, 12:00:00 AM	Valentin Vespasien 1111.64

8	1/11/2019, 12:00:00 AM	Lucas	Jung	1000.08

9	1/11/2019, 12:00:00 AM	Christiane Riou	1129.3

10	1/13/2019, 12:00:00 AM	Fabrice	Foucher	1063.17

11	1/14/2019, 12:00:00 AM	Emilien	Camus	97

12	1/15/2019, 12:00:00 AM	Manon	Durand	482.45

13	1/16/2019, 12:00:00 AM	Amaury	Payet	451.94

14	1/16/2019, 12:00:00 AM	Olivier	Riou	1223.32

15	1/17/2019, 12:00:00 AM	Gustave	Collin	1646.31

16	1/18/2019, 12:00:00 AM	Maris	Buisson	136.4

17	1/19/2019, 12:00:00 AM	Manon	Durand	1285.81

18	1/20/2019, 12:00:00 AM	Patrick	Saunier	1061.92

19	1/21/2019, 12:00:00 AM	Gustave	Collin	907.2

20	1/22/2019, 12:00:00 AM	Patrick	Saunier	1169.15

21	1/23/2019, 12:00:00 AM	Patrick	Saunier	510.07

22	1/25/2019, 12:00:00 AM	Maris	Buisson	1928.59

23	1/27/2019, 12:00:00 AM	Emilien	Camus	995.76

24	1/29/2019, 12:00:00 AM	Christiane Riou	238.99

25	2/1/2019, 12:00:00 AM	Manon	Durand	472.82

26	2/2/2019, 12:00:00 AM	Maurice	Huet	784

27	2/2/2019, 12:00:00 AM	Muriel	Dupuis	362.81

28	2/3/2019, 12:00:00 AM	Muriel	Dupuis	673.65

29	2/4/2019, 12:00:00 AM	Arnaude	Vallee	1255.08

30	2/5/2019, 12:00:00 AM	Joachim	Leon	114.4

31	2/5/2019, 12:00:00 AM	Lucas	Jung	751.64

32	2/6/2019, 12:00:00 AM	Gustave	Collin	700.96

33	2/7/2019, 12:00:00 AM	Amaury	Payet	441.85

34	2/8/2019, 12:00:00 AM	Valentin Vespasien 810.2

35	2/8/2019, 12:00:00 AM	Firmin	Marais	93.68

36	2/9/2019, 12:00:00 AM	Fabrice	Foucher	554.7

37	2/9/2019, 12:00:00 AM	Joachim	Leon	185.28

38	2/10/2019, 12:00:00 AM	Armel	Vigneron 567.13

39	2/11/2019, 12:00:00 AM	Maurice	Huet	1398.06

40	2/12/2019, 12:00:00 AM	Valentin Vespasien 856.14

41	2/12/2019, 12:00:00 AM	Valentin Vespasien 573.02

42	2/13/2019, 12:00:00 AM	Emilien	Camus	719.54

43	2/14/2019, 12:00:00 AM	Jacinthe Langlois 620.68

44	2/15/2019, 12:00:00 AM	Jacinthe Langlois 1321.91

45	2/16/2019, 12:00:00 AM	Lucas	Jung	592.32

46	2/17/2019, 12:00:00 AM	Christiane Riou	1518.11

47	2/18/2019, 12:00:00 AM	Armel	Vigneron 611.52

48	2/19/2019, 12:00:00 AM	Valentin Vespasien 2637.18



**-- 6. Enregistrer le montant total de chaque commande dans le champ intitulé “cache\_prix\_total”**



UPDATE commande co

SET    cache\_prix\_total = (SELECT NVL(SUM(li.prix\_total), 0)

&#x20;                          FROM   commande\_ligne li

&#x20;                          WHERE  li.commande\_id = co.id);



COMMIT;



\-- Vérification

SELECT id, date\_achat, cache\_prix\_total

FROM   commande

ORDER BY id;



*Résultat :*



1	1/1/2019, 12:00:00 AM	508.63

2	1/3/2019, 12:00:00 AM	370.7

3	1/4/2019, 12:00:00 AM	132.37

4	1/7/2019, 12:00:00 AM	2090.18

5	1/8/2019, 12:00:00 AM	954.22

6	1/9/2019, 12:00:00 AM	764.37

7	1/10/2019, 12:00:00 AM	1111.64

8	1/11/2019, 12:00:00 AM	1000.08

9	1/11/2019, 12:00:00 AM	1129.3

10	1/13/2019, 12:00:00 AM	1063.17

11	1/14/2019, 12:00:00 AM	97

12	1/15/2019, 12:00:00 AM	482.45

13	1/16/2019, 12:00:00 AM	451.94

14	1/16/2019, 12:00:00 AM	1223.32

15	1/17/2019, 12:00:00 AM	1646.31

16	1/18/2019, 12:00:00 AM	136.4

17	1/19/2019, 12:00:00 AM	1285.81

18	1/20/2019, 12:00:00 AM	1061.92

19	1/21/2019, 12:00:00 AM	907.2

20	1/22/2019, 12:00:00 AM	1169.15

21	1/23/2019, 12:00:00 AM	510.07

22	1/25/2019, 12:00:00 AM	1928.59

23	1/27/2019, 12:00:00 AM	995.76

24	1/29/2019, 12:00:00 AM	238.99

25	2/1/2019, 12:00:00 AM	472.82

26	2/2/2019, 12:00:00 AM	784

27	2/2/2019, 12:00:00 AM	362.81

28	2/3/2019, 12:00:00 AM	673.65

29	2/4/2019, 12:00:00 AM	1255.08

30	2/5/2019, 12:00:00 AM	114.4

31	2/5/2019, 12:00:00 AM	751.64

32	2/6/2019, 12:00:00 AM	700.96

33	2/7/2019, 12:00:00 AM	441.85

34	2/8/2019, 12:00:00 AM	810.2

35	2/8/2019, 12:00:00 AM	93.68

36	2/9/2019, 12:00:00 AM	554.7

37	2/9/2019, 12:00:00 AM	185.28

38	2/10/2019, 12:00:00 AM	567.13

39	2/11/2019, 12:00:00 AM	1398.06

40	2/12/2019, 12:00:00 AM	856.14

41	2/12/2019, 12:00:00 AM	573.02

42	2/13/2019, 12:00:00 AM	719.54

43	2/14/2019, 12:00:00 AM	620.68

44	2/15/2019, 12:00:00 AM	1321.91

45	2/16/2019, 12:00:00 AM	592.32

46	2/17/2019, 12:00:00 AM	1518.11

47	2/18/2019, 12:00:00 AM	611.52

48	2/19/2019, 12:00:00 AM	2637.18



**-- 7. Obtenir le montant global de toutes les commandes, pour chaque mois**



SELECT TO\_CHAR(date\_achat, 'YYYY-MM') AS mois,

&#x20;      SUM(cache\_prix\_total)          AS montant\_mois

FROM   commande

GROUP BY TO\_CHAR(date\_achat, 'YYYY-MM')

ORDER BY mois;



*Résultat :*



2019-01	21259.57

2019-02	18616.68



**-- 8. Obtenir la liste des 10 clients qui ont effectué le plus grand montant de commandes, et obtenir ce montant total pour chaque client.**



SELECT cl.id, cl.prenom, cl.nom,

&#x20;      SUM(co.cache\_prix\_total) AS montant\_total

FROM   client cl

JOIN   commande co ON co.client\_id = cl.id

GROUP BY cl.id, cl.prenom, cl.nom

ORDER BY montant\_total DESC

FETCH FIRST 10 ROWS ONLY;



*Résultat :*



2	Valentin	Vespasien	5988.18

17	Patrick		Saunier		3695.36

3	Gustave		Collin		3625.17

6	Olivier		Riou		3313.5

7	Lucas		Jung		3108.41

12	Christiane	Riou		2886.4

9	Manon		Durand		2241.08

8	Maurice		Huet		2182.06

15	Maris		Buisson		2064.99

13	Jacinthe	Langlois	1942.59



**-- 9. Obtenir le montant total des commandes pour chaque date**



SELECT TO\_CHAR(date\_achat, 'YYYY-MM-DD') AS date\_achat,

&#x20;      SUM(cache\_prix\_total)             AS montant\_jour

FROM   commande

GROUP BY date\_achat

ORDER BY date\_achat;



*Résultat :*



2019-01-01	508.63

2019-01-03	370.7

2019-01-04	132.37

2019-01-07	2090.18

2019-01-08	954.22

2019-01-09	764.37

2019-01-10	1111.64

2019-01-11	2129.38

2019-01-13	1063.17

2019-01-14	97

2019-01-15	482.45

2019-01-16	1675.26

2019-01-17	1646.31

2019-01-18	136.4

2019-01-19	1285.81

2019-01-20	1061.92

2019-01-21	907.2

2019-01-22	1169.15

2019-01-23	510.07

2019-01-25	1928.59

2019-01-27	995.76

2019-01-29	238.99

2019-02-01	472.82

2019-02-02	1146.81

2019-02-03	673.65

2019-02-04	1255.08

2019-02-05	866.04

2019-02-06	700.96

2019-02-07	441.85

2019-02-08	903.88

2019-02-09	739.98

2019-02-10	567.13

2019-02-11	1398.06

2019-02-12	1429.16

2019-02-13	719.54

2019-02-14	620.68

2019-02-15	1321.91

2019-02-16	592.32

2019-02-17	1518.11

2019-02-18	611.52

2019-02-19	2637.18



**-- 10. Ajouter une colonne intitulée “category” à la table contenant les commandes. Cette colonne contiendra une valeur numérique**



ALTER TABLE commande ADD category NUMBER(1);



**-- 11. Enregistrer la valeur de la catégorie, en suivant les règles suivantes :**

&#x20;   **- “1” pour les commandes de moins de 200€**

&#x20;   **- “2” pour les commandes entre 200€ et 500€**

&#x20;   **- “3” pour les commandes entre 500€ et 1.000€**

&#x20;   **- “4” pour les commandes supérieures à 1.000€**



UPDATE commande

SET    category = CASE

&#x20;                   WHEN cache\_prix\_total < 200   THEN 1

&#x20;                   WHEN cache\_prix\_total < 500   THEN 2

&#x20;                   WHEN cache\_prix\_total <= 1000 THEN 3

&#x20;                   ELSE 4

&#x20;                 END;



COMMIT;



*Résultat :*



1	6	93.68	185.28

2	7	238.99	482.45

3	19	508.63	995.76

4	16	1000.08	2637.18



**-- 12. Créer une table intitulée “commande\_category” qui contiendra le descriptif de ces catégories**



CREATE TABLE commande\_category (

&#x20; id          NUMBER(1)          NOT NULL,

&#x20; descriptif  VARCHAR2(255 CHAR) NOT NULL,

&#x20; CONSTRAINT pk\_commande\_category PRIMARY KEY (id)

);



&#x20;

**-- 13. Insérer les 4 descriptifs de chaque catégorie au sein de la table précédemment créée**



INSERT INTO commande\_category (id, descriptif) VALUES (1, 'Commandes de moins de 200 €');

INSERT INTO commande\_category (id, descriptif) VALUES (2, 'Commandes entre 200 € et 500 €');

INSERT INTO commande\_category (id, descriptif) VALUES (3, 'Commandes entre 500 € et 1 000 €');

INSERT INTO commande\_category (id, descriptif) VALUES (4, 'Commandes supérieures à 1 000 €');



COMMIT;



*Résultat :*



1	Commandes de moins de 200 €

2	Commandes entre 200 € et 500 €

3	Commandes entre 500 € et 1 000 €

4	Commandes supérieures à 1 000 €



**-- 14. Supprimer toutes les commandes (et les lignes des commandes) inférieur au 1er février 2019. Cela doit être effectué en 2 requêtes maximum**



\-- Requête 1 : d'abord les lignes de ces commandes

DELETE FROM commande\_ligne

WHERE  commande\_id IN (SELECT id FROM commande WHERE date\_achat < DATE '2019-02-01');



\-- Requête 2 : puis les commandes elles-mêmes

DELETE FROM commande

WHERE  date\_achat < DATE '2019-02-01';



COMMIT;



SELECT COUNT(\*) FROM commande WHERE date\_achat < DATE '2019-02-01';



*Résultat :*



0

