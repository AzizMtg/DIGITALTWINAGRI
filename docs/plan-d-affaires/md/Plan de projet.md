# Plan de projet : planning directeur, WBS, CBS, risques et budget

Volet **gestion de projet et risques** du plan d'affaires. Il répond aux demandes du 09/12/2026 :
une roadmap, un WBS, un CBS, une analyse des risques refaite sur deux tableaux et un budget.
Il reprend **la méthode et les formats du cours de gestion de projet** (projet PHENIX d'Altermovo) :
cycle de vie à jalons, planning directeur par domaine, WBS et CBS en heures, risques stratégiques
en indices de 1 à 4, risques opérationnels en euros, puis budget avec provisions.

Les montants viennent du prévisionnel **v8 du 08/12/2026** (voir [Finance](Finance.md)). Ils sont
hors taxes et arrondis à la dizaine.

Retour à l'[accueil du dossier](README.md).

---

## 1. Lettre de mission : le projet, son but et ses acteurs

Le cours distingue l'**objectif opérationnel** du projet et le **but** de l'entreprise (objectif
stratégique). Le projet peut réussir sans que l'entreprise atteigne son but : c'est pour cela qu'il
y a deux analyses de risques (section 5).

| | AgriTwin |
|---|---|
| **Objectif opérationnel** (mission du chef de projet) | Lancer le service : créer la SAS, réunir drones et plateforme, les qualifier, puis réussir la **première saison (mars à décembre 2028)** : 20 fermes et 5 structures suivies, 15 vols par ferme dont 12 garantis (au prorata pour une ferme arrivée en cours de saison), jumeau mis à jour sous 72 h, dans le budget de la section 6 |
| **But de l'entreprise** (objectif stratégique) | Une société rentable : point mort à 36 fermes, 48 fermes en 2029, 80 en 2030, ouverture de la Vienne en 2031 |
| **Fin du projet** | Revue de clôture de décembre 2028, avec le retour d'expérience. Ensuite, la société passe en exploitation courante |

| Rôle | Qui | Ce qu'il fait |
|---|---|---|
| Maîtrise d'ouvrage (MOA) | Les 6 associés de la SAS, réunis en comité de pilotage (Copil) | Fixe les objectifs, le budget et les jalons ; décide à chaque revue de passer ou non à la phase suivante |
| Chef de projet | Matthéo | Planning, coordination des lots, suivi des risques et des coûts ; responsable du SAV |
| Maîtrise d'œuvre (MOE) interne | Les 6 associés, tous télépilotes | Font les vols, développent la plateforme, vendent |
| MOE externe (fournisseurs) | Organisme de formation de télépilotes, revendeur DJI, OVHcloud, Weenat (sondes), expert-comptable, assureurs | Livrent une partie du travail ou du matériel |
| Clients | Coopératives et CUMA de Haute-Vienne et de Creuse | Paient le service à 60 €/ha/an |
| Bénéficiaires | Les agriculteurs adhérents | Utilisent le jumeau numérique, ne paient rien |
| Prescripteurs | Chambres d'agriculture 87 et 23, syndicats | Recommandent le service |
| Financeurs | Banque, Bpifrance, investisseurs | Apportent l'argent du démarrage |

**Règle du périmètre.** Toute demande hors périmètre (une culture de plus, une fonction de plus
dans l'application) est refusée pendant le projet, sauf si le Copil vote le budget en plus. C'est
ce qui protège le triangle coût, délai et résultat.

## 2. Cycle de vie et planning directeur

Le projet suit les **4 phases du cours**, séparées par **5 jalons de décision** tenus en comité de
pilotage :

| Jalon | Revue | Date | Condition pour passer |
|---|---|---|---|
| **J0** | Revue de cadrage | sept. 2026 | Le sujet mérite d'être étudié (lancement du module PA) |
| **J1** | Revue d'opportunité | 6-7/01/2027 (soutenance) | Marché, payeurs et modèle économique crédibles ; risques stratégiques analysés |
| **J2** | Revue de faisabilité (**GO / NO GO**) | juin 2027 | Au moins 3 lettres d'intention de structures ; **accords de financement obtenus, dont le remplacement des 48 000 € de prêts d'honneur** (sinon NO GO ou décision reportée) ; budget et risques opérationnels validés |
| **J3** | Lancement commercial | mars 2028 | Premier vol facturé |
| **J4** | Revue de clôture | déc. 2028 | 20 fermes et 5 structures, bilans de campagne, retour d'expérience (REX) |

**Planning directeur** (phases en colonnes, domaines en lignes, comme le planning PHENIX) :

| | **Exploration** (sept. 2026 → janv. 2027) | **Préparation** (janv. → juin 2027) | **Mise en œuvre** (juil. 2027 → févr. 2028) | **Finalisation** (mars → déc. 2028) |
|---|---|---|---|---|
| **Marketing et commercial** | Étude de marché et de la concurrence ; étude des payeurs ; positionnement à 60 €/ha | Enquête auprès de 10 à 15 agriculteurs ; rencontre de 5 structures ; lettres d'intention | Grille de prix ; démarchage ; analyses d'essai offertes ; premiers contrats | Signature d'une structure tous les deux mois ; Sommet de l'élevage (oct.) ; contrats 2029 |
| **Technique** | Choix du drone (Mavic 3M) et des logiciels ; maquette du jumeau | Cahier des charges de la plateforme ; plan des tournées | Formation des 6 télépilotes ; achat des drones ; plateforme v1 ; sondes ; vols d'essai et calibrage | Vols toutes les deux semaines ; mise à jour sous 72 h ; vérification terrain des alertes |
| **Juridique et financier** | Prévisionnel ; statut juridique ; analyse réglementaire (drones, conseil phytosanitaire) | Plan de financement ; dossiers Bourse French Tech et Bpifrance | SAS, pacte d'associés ; assurances ; AlphaTango et MANEX ; contrat, SAV, charte, RGPD | Comptes mensuels ; suivi des réclamations ; bilan financier de la saison |
| **Pilotage** | Lettre de mission ; risques stratégiques | WBS, CBS, risques opérationnels, budget | Planning, coûts et risques suivis en continu, Copil mensuel | Copil mensuel ; **bilan et REX** (déc. 2028) |

**Enchaînement déterminant pour le lancement** : accords de financement → J2 → immatriculation de la
SAS → déblocage des fonds → formation des télépilotes et achat des drones → vols d'essai et
qualification de la plateforme → J3. C'est le chemin critique probable ; il sera confirmé par le
planning détaillé (durées, antériorités, marges). Un retard de la formation ou des drones repousse le
premier vol, et la saison ne se rattrape pas : les vols ne rapportent rien d'octobre à février.

**Roadmap** (vue longue, après le projet) : 48 fermes en 2029, 80 en 2030, ouverture de la Vienne
en 2031 à condition de suivre 80 fermes, offre capteurs et coaching agronomique en option.

## 3. Le WBS (lots de travaux et tâches)

Deux niveaux, comme dans le cours : **8 lots** de travaux, décomposés en **31 tâches**. Les
responsables viennent de la répartition du 18/11/2026. **Proposition, à valider par l'équipe.**

| N° | Lot et tâches | Responsable | Livrable |
|---|---|---|---|
| **1** | **Pilotage du projet** | Matthéo | |
| 1.1 | Planning, jalons, comités de pilotage | Matthéo | Planning directeur à jour, comptes rendus |
| 1.2 | Suivi des risques et du budget | Matthéo | Cartographies des risques, tableau des dépenses |
| 1.3 | Comptabilité, banque, expert-comptable | Aziz | Comptes mensuels |
| 1.4 | Gestion du personnel associé (mutuelle, médecine du travail) | Aziz | Affiliations |
| **2** | **Études et validation** | Yasser et Souhaib | |
| 2.1 | Étude de marché et de la concurrence | Yasser | [Marketing](Marketing.md) |
| 2.2 | Étude des payeurs (budget, décideur, mode d'achat) | Yasser et Souhaib | Fiche par structure |
| 2.3 | Enquête auprès de 10 à 15 agriculteurs | Souhaib | Synthèse de l'enquête |
| 2.4 | Prévisionnel et plan de financement | Aziz et Matthéo | [Finance](Finance.md), Excel v8 |
| 2.5 | Lettres d'intention des structures (jalon J2) | Yasser | Au moins 3 lettres |
| **3** | **Création et cadre juridique** | Noua | |
| 3.1 | Statuts, pacte d'associés, immatriculation | Noua | Kbis |
| 3.2 | Dossiers de financement | Aziz | Accords de financement |
| 3.3 | Assurances (RC drone, RC pro, casse) | Noua | Attestations |
| 3.4 | Contrat, politique SAV, charte éthique, RGPD | Noua et Matthéo | [Contrat](Contrat%20de%20prestation.md), [SAV](Politique%20SAV.md), [Charte](Charte%20ethique.md) |
| **4** | **Moyens de vol** | Yasser | |
| 4.1 | Formation et certificats des 6 télépilotes | Yasser | 6 certificats |
| 4.2 | AlphaTango, manuel d'exploitation (MANEX) | Yasser | Exploitant déclaré |
| 4.3 | Achat de 3 drones Mavic 3M et des batteries | Yasser | Drones reçus |
| 4.4 | Location des utilitaires, plan des tournées | Matthéo | Tournées 87 et 23 |
| **5** | **Plateforme et capteurs** | Aziz | |
| 5.1 | Chaîne de traitement des images | Aziz | Cartes NDVI et NDRE |
| 5.2 | Jumeau numérique et application v1 | Aziz | Application en ligne |
| 5.3 | Sécurité et sauvegardes, hébergement dans l'UE | Aziz | Plan de sauvegarde |
| 5.4 | Pose des sondes de sol | Chaima | Sondes en service |
| **6** | **Qualification** | Aziz et Yasser | |
| 6.1 | Vols d'essai et calibrage | Yasser | Procédure de vol |
| 6.2 | Vérification sur le terrain des premières alertes | Souhaib | Taux d'alertes confirmées |
| 6.3 | Test de l'application avec 2 agriculteurs pilotes | Chaima | Liste des corrections |
| **7** | **Mise en marché** | Chaima et Souhaib | |
| 7.1 | Offre et grille de prix | Chaima | Grille de prix |
| 7.2 | Démarchage, analyses d'essai, signature des contrats | Chaima | Contrats signés |
| 7.3 | Communication, Sommet de l'élevage | Souhaib | Plaquette, stand |
| **8** | **Première saison (mars à décembre 2028)** | Matthéo | |
| 8.1 | Tournées de vol toutes les deux semaines | Les 6 associés | 15 vols par ferme |
| 8.2 | Mise à jour du jumeau sous 72 h, alertes | Aziz | Rapports de vol |
| 8.3 | SAV et réclamations | Matthéo | Tableur du SAV |
| 8.4 | Bilans de campagne et retour d'expérience | Souhaib | Bilans, REX |

## 4. Le CBS (coût sec du projet)

Construit comme la CBS PHENIX : pour chaque tâche, **travail (heures) × taux horaire = coût de
ressource**, plus les **coûts fixes** (achats, prestations externes) ; les coûts des tâches
remontent aux lots, puis au projet (ligne 0). C'est un **coût sec** : il suppose que tout se passe
comme prévu. Les risques et les imprévus sont ajoutés au budget (section 6).

**Le travail des associés n'est pas gratuit**, même quand il n'est pas payé. Taux retenu :
**10 €/h**, le coût réel d'un associé dans la v8 (1 000 € net par mois, charges avec l'ACRE :
79 800 € pour 7 980 heures payées de mars à décembre 2028, soit 1 330 heures par associé). Les
heures faites avant mars 2028 (études, création, formation, plateforme) ne sont pas payées, mais
elles sont **valorisées au même taux**.

| WBS | Tâche | Heures avant mars 2028 | Heures mars à déc. 2028 | Travail (h) | Taux (€/h) | Coût ressource | Coûts fixes | Coût complet |
|---|---|---|---|---|---|---|---|---|
| **0** | **Projet AgriTwin** | **4 130** | **7 980** | **12 110** | | **121 100** | **51 270** | **172 370** |
| **1** | **Pilotage du projet** | **280** | **490** | **770** | | **7 700** | **6 070** | **13 770** |
| 1.1 | Planning, jalons, comités de pilotage | 140 | 210 | 350 | 10 | 3 500 | 0 | 3 500 |
| 1.2 | Suivi des risques et du budget | 70 | 140 | 210 | 10 | 2 100 | 0 | 2 100 |
| 1.3 | Comptabilité, banque, expert-comptable | 70 | 140 | 210 | 10 | 2 100 | 3 790 | 5 890 |
| 1.4 | Gestion du personnel associé | 0 | 0 | 0 | 10 | 0 | 2 280 | 2 280 |
| **2** | **Études et validation** | **910** | **0** | **910** | | **9 100** | **0** | **9 100** |
| 2.1 | Étude de marché et de la concurrence | 210 | 0 | 210 | 10 | 2 100 | 0 | 2 100 |
| 2.2 | Étude des payeurs (budget, décideur, mode d'achat) | 140 | 0 | 140 | 10 | 1 400 | 0 | 1 400 |
| 2.3 | Enquête auprès de 10 à 15 agriculteurs | 210 | 0 | 210 | 10 | 2 100 | 0 | 2 100 |
| 2.4 | Prévisionnel et plan de financement | 210 | 0 | 210 | 10 | 2 100 | 0 | 2 100 |
| 2.5 | Lettres d'intention des structures | 140 | 0 | 140 | 10 | 1 400 | 0 | 1 400 |
| **3** | **Création et cadre juridique** | **420** | **0** | **420** | | **4 200** | **3 360** | **7 560** |
| 3.1 | Statuts, pacte d'associés, immatriculation | 105 | 0 | 105 | 10 | 1 050 | 1 050 | 2 100 |
| 3.2 | Dossiers de financement | 140 | 0 | 140 | 10 | 1 400 | 0 | 1 400 |
| 3.3 | Assurances (RC drone, RC pro, casse) | 35 | 0 | 35 | 10 | 350 | 2 310 | 2 660 |
| 3.4 | Contrat, politique SAV, charte éthique, RGPD | 140 | 0 | 140 | 10 | 1 400 | 0 | 1 400 |
| **4** | **Moyens de vol** | **595** | **0** | **595** | | **5 950** | **20 690** | **26 640** |
| 4.1 | Formation et certificats des 6 télépilotes | 420 | 0 | 420 | 10 | 4 200 | 8 880 | 13 080 |
| 4.2 | AlphaTango, manuel d'exploitation (MANEX) | 70 | 0 | 70 | 10 | 700 | 0 | 700 |
| 4.3 | Achat de 3 drones Mavic 3M et des batteries | 35 | 0 | 35 | 10 | 350 | 11 810 | 12 160 |
| 4.4 | Location des utilitaires, plan des tournées | 70 | 0 | 70 | 10 | 700 | 0 | 700 |
| **5** | **Plateforme et capteurs** | **1 330** | **630** | **1 960** | | **19 600** | **9 040** | **28 640** |
| 5.1 | Chaîne de traitement des images | 280 | 0 | 280 | 10 | 2 800 | 2 290 | 5 090 |
| 5.2 | Jumeau numérique et application v1 | 840 | 560 | 1 400 | 10 | 14 000 | 1 500 | 15 500 |
| 5.3 | Sécurité et sauvegardes, hébergement dans l'UE | 105 | 70 | 175 | 10 | 1 750 | 0 | 1 750 |
| 5.4 | Pose des sondes de sol | 105 | 0 | 105 | 10 | 1 050 | 5 250 | 6 300 |
| **6** | **Qualification** | **175** | **280** | **455** | | **4 550** | **0** | **4 550** |
| 6.1 | Vols d'essai et calibrage | 175 | 0 | 175 | 10 | 1 750 | 0 | 1 750 |
| 6.2 | Vérification sur le terrain des premières alertes | 0 | 210 | 210 | 10 | 2 100 | 0 | 2 100 |
| 6.3 | Test de l'application avec 2 agriculteurs pilotes | 0 | 70 | 70 | 10 | 700 | 0 | 700 |
| **7** | **Mise en marché** | **420** | **1 330** | **1 750** | | **17 500** | **1 650** | **19 150** |
| 7.1 | Offre et grille de prix | 70 | 0 | 70 | 10 | 700 | 0 | 700 |
| 7.2 | Démarchage, analyses d'essai, signature des contrats | 280 | 1 050 | 1 330 | 10 | 13 300 | 150 | 13 450 |
| 7.3 | Communication, Sommet de l'élevage | 70 | 280 | 350 | 10 | 3 500 | 1 500 | 5 000 |
| **8** | **Première saison (mars à décembre 2028)** | **0** | **5 250** | **5 250** | | **52 500** | **10 460** | **62 960** |
| 8.1 | Tournées de vol toutes les deux semaines | 0 | 3 220 | 3 220 | 10 | 32 200 | 10 460 | 42 660 |
| 8.2 | Mise à jour du jumeau sous 72 h, alertes | 0 | 1 260 | 1 260 | 10 | 12 600 | 0 | 12 600 |
| 8.3 | SAV et réclamations | 0 | 560 | 560 | 10 | 5 600 | 0 | 5 600 |
| 8.4 | Bilans de campagne et retour d'expérience | 0 | 210 | 210 | 10 | 2 100 | 0 | 2 100 |

| Lecture du CBS | Montant |
|---|---|
| Travail valorisé : 12 110 heures × 10 €/h | 121 100 € |
| dont travail payé (mars à déc. 2028, 7 980 h) | 79 800 € |
| dont travail non payé, valorisé (4 130 h avant mars 2028) | 41 300 € |
| Coûts fixes (achats et prestations, v8) | 51 270 € |
| **Coût sec du projet** | **172 370 €** |
| dont **décaissé** (travail payé et coûts fixes) | **131 070 €** |

- Contrôle : la partie décaissée (131 070 €) est égale aux besoins de démarrage de la v8 (28 490 €),
  aux charges fixes de l'année 1 (22 300 €), au personnel (79 800 €) et aux intérêts (480 €).
- Le **pilotage** (lot 1) vaut 13 770 €, soit **6,5 % du budget** (section 6), dans la fourchette de 5
  à 10 % donnée en cours. La tâche 1.4 n'a pas d'heures : ce sont des cotisations payées à des tiers.
- Les 7 980 heures payées se répartissent entre la première saison (lot 8, 5 250 h) et les autres
  lots (2 730 h : démarchage, plateforme, vérification terrain, pilotage).
- Au taux d'un ingénieur salarié (60 €/h dans l'exemple du cours), les 12 110 heures vaudraient
  726 600 €. La différence est l'effort des fondateurs, payés 1 000 € net par mois.

## 5. L'analyse des risques : deux tableaux, deux méthodes

Comme dans le cours, **deux analyses** qui ne portent ni sur la même période ni sur le même
objectif :

| | Risques stratégiques | Risques opérationnels |
|---|---|---|
| Période | **Exploitation**, après la clôture (à partir de janvier 2029) | **Projet**, de J0 à J4 (sept. 2026 à déc. 2028) ; chiffrés à J2 pour la mise en œuvre et la finalisation |
| Ce qu'ils menacent | Le but de l'entreprise (rentabilité) | L'objectif opérationnel : coût, délai, résultat |
| Méthode | **Qualitative** : indices P et I de 1 à 4, criticité C = P × I (1 à 16) | **Quantitative** : Pr de 0 à 1, perte potentielle PP en €, exposition Exp = Pr × PP |
| Quand | Phase d'exploration, avant la revue d'opportunité (J1) | Fin de la préparation, avant la revue de faisabilité (J2) |
| Ce qu'elle produit | Des réponses, dont certaines deviennent des tâches du WBS | Le budget risque (coût des réponses) et la provision opérationnelle |

Chaque risque est évalué **deux fois** : avant la réponse (ante) et après (post, le risque
résiduel). Les notes sont des estimations de l'équipe, à revoir en groupe à chaque Copil.

### Tableau 1 : cartographie des risques stratégiques (exploitation)

P : probabilité (1 à 4). I : impact (1 à 4). C : criticité, C = P × I (1 à 16).

| Risques | P ante | I ante | C ante | Réponses | P post | I post | C post |
|---|---|---|---|---|---|---|---|
| **Marché** | | | | | | | |
| Structures lentes à décider ou sans budget | 3 | 4 | 12 | Viser aussi les CUMA, contrats sur 3 ans | 2 | 3 | 6 |
| Prix de 60 €/ha jugé cher face au satellite | 3 | 3 | 9 | Argument chiffré : 4 €/ha par vol, gain de 28 à 60 €/ha | 2 | 3 | 6 |
| Les agriculteurs n'ouvrent pas l'application | 2 | 3 | 6 | Prise en main sur place, alertes par SMS | 1 | 3 | 3 |
| **Concurrence** | | | | | | | |
| Satellite gratuit de plus en plus précis | 3 | 3 | 9 | Intégrer le satellite au jumeau, vendre le suivi | 2 | 2 | 4 |
| Chambres d'agriculture équipées de drones | 2 | 3 | 6 | Les associer comme prescripteurs | 1 | 3 | 3 |
| Arrivée d'un concurrent financé en Limousin | 2 | 3 | 6 | Indépendance vis-à-vis des vendeurs de produits, proximité | 2 | 2 | 4 |
| **Technologie** | | | | | | | |
| Fournisseur unique (DJI) : prix, restrictions d'import | 3 | 3 | 9 | Veille sur les capteurs multispectraux hors DJI | 2 | 3 | 6 |
| Les indices ne nomment pas la maladie : client déçu | 3 | 3 | 9 | Promettre « où aller voir », agronome partenaire | 1 | 3 | 3 |
| Mavic 3M arrêté ou dépassé | 2 | 2 | 4 | Amortissement sur 3 ans, veille technologique | 1 | 2 | 2 |
| **Économie et finance** | | | | | | | |
| Trésorerie sous la réserve en mars 2029 (fin de l'ACRE) | 4 | 3 | 12 | Signer 5 fermes de plus avant mars, 3e utilitaire en mai | 2 | 3 | 6 |
| Coût du SAV sous-estimé | 2 | 2 | 4 | Tableur du SAV, limites écrites au contrat | 1 | 2 | 2 |
| **Réglementation et juridique** | | | | | | | |
| Règles européennes des drones durcies | 2 | 3 | 6 | Veille DGAC, certificats à jour | 1 | 3 | 3 |
| Litige après une fausse alerte | 2 | 3 | 6 | Obligation de moyens, plafond de responsabilité, RC pro | 1 | 2 | 2 |
| Évolution du RGPD ou des données agricoles | 1 | 2 | 2 | Données hébergées dans l'UE, charte éthique | 1 | 1 | 1 |
| **Commerce et réputation** | | | | | | | |
| Une coopérative mécontente nuit au bouche-à-oreille | 2 | 4 | 8 | Mesurer la satisfaction, réclamation traitée sous 15 jours | 1 | 3 | 3 |
| Riverains opposés aux survols | 2 | 2 | 4 | Informer les mairies, horaires fixes | 1 | 2 | 2 |
| **Modèle économique** | | | | | | | |
| Dépendance à 2 ou 3 structures (plus de la moitié du CA) | 3 | 4 | 12 | Au plus 25 % du CA par client | 2 | 3 | 6 |
| Activité saisonnière (vols de mars à septembre) | 2 | 3 | 6 | Facturation mensuelle lissée sur l'année | 1 | 2 | 2 |
| Ouverture de la Vienne trop tôt | 2 | 3 | 6 | Ouverture conditionnée à 80 fermes suivies | 1 | 3 | 3 |
| **Totaux** | | | **136** | | | | **67** |

Les risques les plus critiques avant réponse (C = 12) sont la **lenteur des structures**, la
**dépendance à quelques structures** et la **trésorerie de mars 2029**. Les réponses font baisser la
criticité totale de 136 à 67. Le financement du démarrage (48 000 € de prêts d'honneur à remplacer)
n'est pas un risque d'exploitation : c'est une condition du GO de juin 2027 (J2).

### Tableau 2 : cartographie des risques opérationnels (projet)

Pr : probabilité (0 à 1). PP : perte potentielle (€). Exp : exposition au risque, Exp = Pr × PP (€).
Le coût d'une réponse ne compte que la dépense en plus du CBS (par exemple, des journées de
calibrage en plus sur 2 fermes pilotes). Une ferme perdue en 2028 vaut 2 360 € : c'est l'écart de
résultat de l'année 1 entre le scénario central et le scénario prudent de la v8 (18 880 € pour
8 fermes en moins). Les calculs sont faits sur les valeurs exactes et arrondis à l'affichage.

| Risques opérationnels | Pr ante | PP ante | Exp ante | Réponses | Coût | Pr post | PP post | Exp post |
|---|---|---|---|---|---|---|---|---|
| **Technique** | | | | | | | | |
| Plateforme pas prête pour le premier vol (mars 2028) | 0,3 | 8 000 | 2 400 | Version minimale (cartes et tableau de bord) prête en décembre 2027, testée en janvier | 0 | 0,1 | 8 000 | 800 |
| Casse ou perte d'un drone en pleine saison | 0,3 | 7 120 | 2 140 | Troisième drone gardé en secours ; assurance casse (au CBS) | 0 | 0,3 | 500 | 150 |
| Indices mal calibrés : fausses alertes, structure perdue | 0,3 | 9 440 | 2 830 | Calibrage sur 2 fermes pilotes avant la saison, vérification terrain des premières alertes | 400 | 0,1 | 9 440 | 940 |
| Panne ou piratage de la plateforme | 0,1 | 10 000 | 1 000 | Chiffrement, sauvegarde quotidienne hors site, hébergement dans l'UE | 60 | 0,05 | 10 000 | 500 |
| **Planning** | | | | | | | | |
| Formation ou drones en retard : premier vol après mars | 0,2 | 3 320 | 660 | Formation dès septembre 2027, drones commandés en décembre | 0 | 0,05 | 3 320 | 170 |
| Météo d'avril : vols reportés au-delà du délai garanti | 0,4 | 3 320 | 1 330 | Rattrapage sous 7 jours, samedis en pointe | 0 | 0,2 | 3 320 | 660 |
| Glissement des tâches normales, qui deviennent critiques | 0,5 | 5 000 | 2 500 | Point planning chaque semaine, comité de pilotage mensuel | 0 | 0,1 | 5 000 | 500 |
| **Économie** | | | | | | | | |
| Dépassement du budget (devis, prix, carburant) | 0,5 | 13 110 | 6 560 | Devis avant chaque achat, tableau de bord mensuel des dépenses | 0 | 0,2 | 13 110 | 2 620 |
| 12 fermes signées en 2028 au lieu de 20 | 0,4 | 18 880 | 7 550 | Lettres d'intention avant le GO, analyses d'essai offertes | 300 | 0,2 | 18 880 | 3 780 |
| **Ressources humaines** | | | | | | | | |
| Absence ou départ d'un associé en pleine saison | 0,3 | 5 000 | 1 500 | Binômes sur les tâches clés, 6 télépilotes, pacte d'associés avec clause de sortie | 400 | 0,15 | 5 000 | 750 |
| **Fournisseurs et partenaires** | | | | | | | | |
| Défaillance de l'organisme de formation ou du fournisseur de sondes | 0,1 | 5 250 | 520 | Deux organismes consultés, paiement à la livraison | 0 | 0,05 | 5 250 | 260 |
| **Conformité et sécurité** | | | | | | | | |
| Parcelle en zone interdite de vol : ferme perdue | 0,2 | 2 360 | 470 | Vérifier la carte des zones (Géoportail) avant de signer | 0 | 0,05 | 2 360 | 120 |
| Chute du drone sur une personne ou un véhicule | 0,05 | 50 000 | 2 500 | RC drone (au CBS), MANEX, aucun survol de personnes | 0 | 0,05 | 1 000 | 50 |
| Recommandation prise pour du conseil phytosanitaire | 0,1 | 15 000 | 1 500 | Aucun produit ni dose conseillé, l'agriculteur décide | 0 | 0,02 | 15 000 | 300 |
| **Totaux (€)** | | | **33 460** | | **1 160** | | | **11 600** |

Les réponses coûtent **1 160 €** et font baisser l'exposition de **33 460 €** à **11 600 €**. Les
plus fortes expositions avant réponse sont les fermes non signées en 2028 (7 550 €), le
dépassement du budget (6 560 €) et les fausses alertes (2 830 €). Chaque risque a un **pilote**,
le responsable du lot concerné, qui suit la réponse et alerte le chef de projet.

## 6. Le budget du projet

Le budget suit la règle du cours : **CBS + budget risque + provision opérationnelle + provision
générale**.

| Composante | Comment on la calcule | Montant |
|---|---|---|
| CBS (coût sec) | Section 4 | 172 370 € |
| Budget risque | Coût des réponses aux risques opérationnels | 1 160 € |
| Provision opérationnelle | Exposition résiduelle des risques opérationnels | 11 600 € |
| Provision générale | **15 % du CBS** pour les aléas et imprévus : entreprise nouvelle, sans retour d'expérience | 25 860 € |
| **Budget du projet** | | **210 990 €** |

**Qui décide de quoi.** Le chef de projet engage le CBS et le budget risque. Il peut utiliser la
provision opérationnelle, en surveillant son niveau de consommation. La provision générale ne
s'utilise qu'avec l'accord du Copil, sur une demande justifiée.

**Ce qu'il faut financer.** Le travail non payé (41 300 €) ne sort pas de la trésorerie. La partie
à financer vaut donc **169 690 €** (210 990 € − 41 300 €). Par prudence, on suppose que le budget
risque et les deux provisions (38 620 € en tout) peuvent tous être dépensés.

- Ces 38 620 € ne sont pas prévus dans la v8. Au point bas de l'année 1, la trésorerie est de
  48 750 €, soit 14 990 € au-dessus de la réserve de 3 mois (33 760 €). Si tout était consommé, elle
  tomberait à 10 130 €, **23 630 € sous la réserve**.
- Il faut donc chercher **environ 25 000 € de financement en plus**, en même temps que le
  remplacement des 48 000 € de prêts d'honneur. Les deux sont des conditions du GO de juin 2027.
- Une provision qui n'a pas servi à la fin du projet revient en trésorerie et aide à passer le
  creux de mars 2029.

## 7. À valider par l'équipe

- Les responsables du WBS (section 3) et les heures par tâche (section 4).
- Les notes des deux cartographies : à revoir en groupe, comme le demande le cours.
- Le taux de la provision générale (15 %) et la recherche de 25 000 € de financement en plus.
- La date du GO / NO GO (juin 2027) et sa condition (3 lettres d'intention au moins).
