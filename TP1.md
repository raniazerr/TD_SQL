\-- **1. Vendeurs de Paris ou de Rome**



SELECT salesman\_id, name, city, commission

FROM   salesman

WHERE  city IN ('Paris', 'Rome');



*Résultat :*



5002	Nail Knite	Paris	0.13

5006	Mc Lyon	Paris	        0.14

5007	Paul Adam	Rome	0.13



\-- **2. Commandes entre 500 et 4000, sauf 948.50 et 1983.43**



SELECT ord\_no, purch\_amt, ord\_date, customer\_id, salesman\_id

FROM   orders

WHERE  purch\_amt BETWEEN 500 AND 4000

AND    purch\_amt NOT IN (948.50, 1983.43);



*Résultat :*



70005	2400.6	  7/27/2012, 12:00:00 AM  	3007	5001

70003	2480.4	  10/10/2012, 12:00:00 AM	3009	5003

70013	3045.6	  4/25/2012, 12:00:00 AM	3002	5001



\-- **3. Vendeurs qui n'habitent pas la ville de leur client et touchent plus de 12 %**



SELECT c.cust\_name  AS client,

&#x20;      c.city       AS ville\_client,

&#x20;      s.name       AS vendeur,

&#x20;      s.city       AS ville\_vendeur,

&#x20;      s.commission

FROM   customer c

JOIN   salesman s ON s.salesman\_id = c.salesman\_id

WHERE  c.city <> s.city

AND    s.commission > 0.12; 



*Résultat :*



Graham Zusi	California	Nail Knite	Paris	        0.13

Julian Green	London	        Nail Knite	Paris	        0.13

Jozy Altidor	Moscow	        Paul Adam	Rome	        0.13



\-- **4. Détails de chaque commande avec son client et son vendeur**



SELECT o.ord\_no,

&#x20;      o.ord\_date,

&#x20;      o.purch\_amt,

&#x20;      c.cust\_name  AS client,

&#x20;      c.grade,

&#x20;      s.name       AS vendeur,

&#x20;      s.commission

FROM   orders o

JOIN   customer c ON c.customer\_id = o.customer\_id

JOIN   salesman s ON s.salesman\_id = o.salesman\_id;



*Résultat :*



70002	10/5/2012, 12:00:00 AM	65.26	Nick Rimando	100	James Hoog	0.15

70008	9/10/2012, 12:00:00 AM	5760	Nick Rimando	100	James Hoog	0.15

70013	4/25/2012, 12:00:00 AM	3045.6	Nick Rimando	100	James Hoog	0.15

70005	7/27/2012, 12:00:00 AM	2400.6	Brad Davis	200	James Hoog	0.15

70001	10/5/2012, 12:00:00 AM	150.5	Graham Zusi	200	Nail Knite	0.13

70007	9/10/2012, 12:00:00 AM	948.5	Graham Zusi	200	Nail Knite	0.13

70012	6/27/2012, 12:00:00 AM	250.45	Julian Green	300	Nail Knite	0.13

70010	10/10/2012, 12:00:00 AM	1983.43	Fabian Johnson	300	Mc Lyon	0.14

70004	8/17/2012, 12:00:00 AM	110.5	Geoff Cameron	100	Lauson Hen	0.12

70003	10/10/2012, 12:00:00 AM	2480.4	Geoff Cameron	100	Lauson Hen	0.12

70011	8/17/2012, 12:00:00 AM	75.29	Jozy Altidor	200	Paul Adam	0.13

70009	9/10/2012, 12:00:00 AM	270.65	Brad Guzan		Pit Alex	0.11



\-- **5. Jointure des 3 tables**



SELECT \*

FROM   orders

NATURAL JOIN customer

NATURAL JOIN salesman;



*Résultat :*



5005  London	3001	70009	270.65	9/10/2012, 12:00:00 AM	Brad Guzan		Pit Alex	0.11

5001  New York	3002	70002	65.26	10/5/2012, 12:00:00 AM	Nick Rimando	100	James Hoog	0.15

5001  New York	3007	70005	2400.6	7/27/2012, 12:00:00 AM	Brad Davis	200	James Hoog	0.15

5001  New York	3002	70008	5760	9/10/2012, 12:00:00 AM	Nick Rimando	100	James Hoog	0.15

5006  Paris	3004	70010	1983.43	10/10/2012, 12:00:00 AM	Fabian Johnson	300	Mc Lyon	0.14

5001  New York	3002	70013	3045.6	4/25/2012, 12:00:00 AM	Nick Rimando	100	James Hoog	0.15



\-- **6. Rapport clients / commandes trié par date de commande**



SELECT c.cust\_name,

&#x20;      c.city,

&#x20;      o.ord\_no,

&#x20;      TO\_CHAR(o.ord\_date, 'YYYY-MM-DD') AS ord\_date,

&#x20;      o.purch\_amt

FROM   customer c

LEFT JOIN orders o ON o.customer\_id = c.customer\_id

ORDER BY o.ord\_date;



*Résultat :*



Nick Rimando	New York	70013	2012-04-25	3045.6

Julian Green	London	        70012	2012-06-27	250.45

Brad Davis	New York	70005	2012-07-27	2400.6

Geoff Cameron	Berlin	        70004	2012-08-17	110.5

Jozy Altidor	Moscow	        70011	2012-08-17	75.29

Brad Guzan	London	        70009	2012-09-10	270.65

Graham Zusi	California	70007	2012-09-10	948.5

Nick Rimando	New York	70008	2012-09-10	5760

Nick Rimando	New York	70002	2012-10-05	65.26

Graham Zusi	California	70001	2012-10-05	150.5

Geoff Cameron	Berlin	        70003	2012-10-10	2480.4

Fabian Johnson	Paris	        70010	2012-10-10	1983.43





