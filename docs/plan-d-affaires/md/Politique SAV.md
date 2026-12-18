# Politique de service après-vente (SAV) d'AgriTwin

Version du 09/12/2026, adaptée à la vigne de l'Hérault le 18/12/2026 : les engagements chiffrés ont été validés par l'équipe le 09/12/2026
([fiche de validation](Fiche%20de%20validation%20-%20contrat%20et%20SAV.md)) et repris dans le [Contrat de prestation](Contrat%20de%20prestation.md). Les valeurs changées pour la vigne (passages, prix, options) sont à revalider avec la fiche. Ce document dit ce que nous faisons après la signature d'une
cave cliente pour que le service tienne ses promesses, et comment une cave ou un vigneron
nous signale un problème. Il s'appuie sur les choix déjà faits dans ce dossier ; chaque section cite
le fichier d'où viennent les éléments.

Les informations qui n'existent pas encore dans le dossier sont marquées **[À compléter]**. Elles
ne sont pas inventées : elles demandent une décision de l'équipe ou une vérification.

Retour à l'[accueil du dossier](README.md).

---

## 1. Ce que couvre le SAV

### Le service vendu

AgriTwin vend un **service**, pas un matériel ([Stratégie](Strategie.md), section 1) :
- un passage par drone multispectral (DJI Mavic 3M) **deux fois par mois, d'avril à
  septembre**, soit 12 passages prévus par campagne, dont 10 garantis ;
- l'analyse des images (règles simples, relecture humaine avant publication) et la mise à jour d'un
  **jumeau numérique** de chaque exploitation ;
- des **alertes** dans une application : zones dont la vigueur s'écarte ou baisse, à vérifier sur
  place, alertes météo, résumé hebdomadaire
  ([Outils et prototype](Outils%20et%20prototype.md), prototype) ;
- **inclus dans l'abonnement** : la veille et la prise en main ([Marketing](Marketing.md),
  section 6).

Option, **sur devis, hors abonnement et hors scénario central** :
- **sondes de sol** : elles peuvent compléter le drone pour l'humidité du sol, que le Mavic 3M ne
  mesure pas. Aucun prix au catalogue : tout est fixé au devis (voir section 4).

### Qui est concerné

| Rôle | Qui | Ce que le SAV lui apporte |
|---|---|---|
| Client et payeur | La cave coopérative (et, en direct, les caves particulières et domaines) | Suivi du contrat, facturation, bilans, réclamations |
| Utilisateur | Le technicien viticole de la cave | Aide sur l'application, questions sur les alertes, prise en main |
| Utilisateur et bénéficiaire | Le vigneron adhérent | Aide sur l'application, signalement d'un passage manqué ou d'une donnée douteuse |
| Payeur public (sous conditions) | La chambre d'agriculture de l'Hérault | Comme une cave, avec les règles de la commande publique |

Le vigneron adhérent **ne paie rien** lorsque sa cave finance le service ([Stratégie](Strategie.md), section 4) : il peut demander de l'aide
au SAV, mais toute question de contrat ou de facture passe par sa cave.

Source des rôles : [Marketing](Marketing.md), section 3.

### Ce que le SAV ne couvre pas

- **Une garantie de rendement.** Garantir un rendement relève de l'assurance, activité
  réglementée : nous ne le promettons jamais. Si une cave le demande, c'est un partenariat avec
  un assureur ([Juridique](Juridique.md), section 7).
- **Un diagnostic de maladie.** Le drone repère une zone dont la vigueur s'écarte ou baisse ; il ne
  nomme pas la maladie.
- **Une recommandation de produit ou de dose.** Le conseil phytosanitaire est soumis à agrément :
  nous ne le faisons pas.
- **Une mesure directe du manque d'eau.** Le Mavic 3M n'a ni bande SWIR ni capteur thermique.
- **Les décisions du vigneron.** L'outil alerte, il ne décide pas : le vigneron garde
  toujours la décision ([Stratégie](Strategie.md), section 3).
- **La pulvérisation.** Nous observons et alertons, nous ne pulvérisons pas
  ([Juridique](Juridique.md), section 4).

## 2. Les engagements de service

### Les vols

| Engagement | Ce qui est prévu dans le dossier | Source |
|---|---|---|
| Fréquence | Deux passages par mois d'avril à septembre : 12 passages prévus par campagne, dont 10 garantis | [Stratégie](Strategie.md) |
| Conditions de vol | Vol de jour, vent sous 12 m/s (limite du Mavic 3M), pluie inférieure à 1 mm, bonne visibilité, 120 m d'altitude au plus | [Finance](Finance.md), [Juridique](Juridique.md) |
| Météo | Environ 70 % de jours volables dans l'Hérault (hypothèse à confirmer avec Météo-France) : des reports sont normaux, l'écart entre 12 prévus et 10 garantis sert à les absorber | [Finance](Finance.md) |
| Panne de drone | Un drone de secours dès l'année 1 ; assurance casse (DJI Care) | [Stratégie](Strategie.md), section 7 |
| Pointe d'activité | En cas de rattrapage après un épisode de mauvais temps, passages certains samedis, récupérés l'hiver | [Stratégie](Strategie.md), section 4 |

**Engagements (validés le 09/12/2026, repris pour la vigne le 18/12/2026, à revalider)** :
- passage reporté (météo, interdiction de vol) : rattrapé au premier jour volable, dans les **7 jours
  ouvrés** au plus ;
- passage manqué par notre faute (panne, absence de télépilote) : rattrapé dans les **3 jours ouvrés**
  qui suivent le premier jour volable ;
- **10 passages exploitables garantis sur 12** par campagne. Un passage est exploitable si les
  images sont utilisables et le résultat transmis. Si, au **30 septembre**, moins de 10 passages
  exploitables ont été réalisés, la cave reçoit en octobre un **avoir de 1/12 du prix annuel** par
  hectare et par passage manquant sous ce seuil. Cet avoir n'est pas dû en cas de force majeure,
  d'interdiction de vol décidée par une autorité ou de fait du client. **Une météo défavorable
  ordinaire ne libère pas AgriTwin** : l'écart entre 12 prévus et 10 garantis sert à l'absorber. En
  campagne partielle, la garantie porte sur 10/12 des passages restants, arrondi à l'entier
  inférieur ;
- le vigneron est prévenu de chaque passage prévu, reporté ou annulé par l'application et par
  **SMS, 24 h avant**.

### Les résultats dans l'application

- Chaque alerte indique sa priorité, sa raison (la zone dont la vigueur s'écarte ou baisse), les
  données utilisées, le moment et un **niveau de confiance**. Les valeurs sont étiquetées
  **mesuré** (drone, et sondes si l'option est prise), **estimé** (analyse) ou **simulé**
  ([Outils et prototype](Outils%20et%20prototype.md), section 1).
- Chaque alerte est relue par une personne avant publication. La vérification sur place est faite
  par le technicien de la cave, payé par la cave.
- Le technicien et le vigneron peuvent valider ou écarter une alerte (prototype).

**Engagements validés** : jumeau et alertes mis à jour **72 h au plus** après chaque passage ;
application disponible **99 % du temps en saison, 97 % hors saison**, hors maintenance annoncée
48 h à l'avance.

## 3. Accompagnement tout au long de l'année

Le calendrier du SAV suit l'année type du dossier ([Stratégie](Strategie.md), section 5).

| Période | Ce que fait AgriTwin pour ses clients |
|---|---|
| Avant la signature | **Analyse d'essai offerte** à chaque nouvelle cave ; au printemps 2027, l'essai est fait avec un prestataire de drone déjà équipé et assuré ([Stratégie](Strategie.md), section 4) |
| Démarrage | Prise en main de l'application par le technicien viticole et les vignerons (incluse) |
| Avril à septembre | Deux passages par mois, alertes, réponses aux questions |
| Septembre | Dernier passage de la campagne, contrôle de la garantie au 30 septembre ; on apprend au vigneron à utiliser l'application seul |
| Octobre à mars | Avoir éventuel (octobre), **bilan de campagne** avec chaque cave, formation de l'équipe, veille, entretien des drones ; préinscription gratuite des signatures d'automne et d'hiver (facturation à partir d'avril) |

**Décision du 09/12/2026** : nous ne vendons pas de formation aux techniciens des caves et
n'embauchons pas de technicien ; l'équipe se forme elle-même. La prise en main reste incluse dans
l'abonnement. ([Juridique](Juridique.md), section 7, proposait de vendre cette formation avec la
licence : piste abandonnée.)

**Validé (09/12/2026)** :
- prise en main : **1 séance de 2 h sur place par cave**, puis **1 séance de 1 h en visio par
  exploitation** ;
- bilan de campagne : passages réalisés dans les délais, principales alertes, délai de réponse du SAV,
  disponibilité de l'application, satisfaction de la cave.

## 4. Les sondes de sol (option sur devis)

- Option **hors abonnement et hors scénario central** : elle n'entre pas dans le prix de 100 € HT
  par hectare. Une cave qui la demande reçoit un devis.
- Les sondes peuvent compléter le drone pour l'humidité du sol, que le Mavic 3M ne mesure pas. Sans
  elles, le service ne mesure pas l'humidité du sol.
- Sondes de type Weenat, environ 350 € la sonde (base du devis), avec un abonnement aux
  données ([Finance](Finance.md), liste des coûts). Le nombre de sondes par exploitation et la
  propriété du matériel sont fixés au devis.

**Engagements proposés si une cave prend l'option** (validés le 09/12/2026 pour l'ancien périmètre, à revalider) :
- nous installons et entretenons les sondes, et remplaçons une sonde en panne sous **10 jours
  ouvrés** ;
- une sonde cassée par le vigneron est facturée **350 € HT** à la cave, sauf si le balisage
  prévu a été respecté ;
- les sondes sont reprises dans les 30 jours qui suivent la fin du contrat ou de l'option.

**[À compléter]** : conditions de la garantie du fabricant (Weenat).

## 5. Comment nous contacter

- **Canaux** : e-mail du support, téléphone, formulaire dans l'application. Adresse et numéro
  **[À compléter]** à la création de la société.
- **Horaires** : jours ouvrés de 8 h à 18 h ; en saison de vol, aussi le samedi de 8 h à 12 h.
- **Interlocuteur** : chaque cave désigne un référent (son technicien viticole) ; côté
  AgriTwin, le responsable du SAV.

| Niveau | Exemple | Délai de première réponse | Délai de résolution |
|---|---|---|---|
| Urgent | Alerte manifestement fausse, avant une intervention prévue sur la parcelle | 4 h ouvrées | 1 jour ouvré |
| Important | Passage manqué, application inaccessible | 1 jour ouvré | 3 jours ouvrés |
| Normal | Question d'utilisation, demande de bilan | 2 jours ouvrés | 5 jours ouvrés |

## 6. Traitement d'un problème

1. **Signalement** : le vigneron, le technicien ou la cave signale le problème par un des
   canaux de la section 5.
2. **Qualification** : nous classons le problème (passage, donnée, application, capteur, facture) et
   son niveau d'urgence.
3. **Action** :

    - passage manqué : reprogrammation dans la tournée suivante ou un samedi de pointe ;
    - panne de drone : passage sur le drone de secours ;
    - alerte contestée : revue de l'analyse et des données (mesurées, estimées ou
      simulées), explication au vigneron ; le vigneron reste libre de sa décision ;
    - problème de facture : traité avec la cave, jamais avec le vigneron.
4. **Clôture** : réponse écrite au demandeur, puis trace dans le bilan de campagne de la cave.

**Validé (09/12/2026)** : **Matthéo est responsable du SAV** ; les demandes sont suivies dans un
**tableur partagé** la première année.

## 7. Réclamations, responsabilité et assurances

- **Analyse erronée** (alerte fausse ou manquée) : une assurance RC aéronautique ne la couvre pas ; la **RC professionnelle**
  non aéronautique est prévue pour ce cas ([Juridique](Juridique.md), section 5).
- **Dommages causés par le drone au sol** : l'exploitant est responsable de plein droit (Code des
  transports, L6131-2). L'assurance RC drone est prévue dans les coûts ; son caractère obligatoire
  aujourd'hui n'est pas confirmé ([Juridique](Juridique.md), section 5).
- **Répartition des responsabilités** : elle s'organise dans le contrat entre donneur d'ordre,
  exploitant et télépilote ([Juridique](Juridique.md), section 3).

**Validé (09/12/2026)** :
- réclamation formelle : **par écrit au responsable du SAV**, réponse écrite **sous 15 jours** ;
- responsabilité plafonnée au **prix annuel HT dû pour la campagne en cours** (corrigé le 16/12),
  sous réserve de toutes les exceptions de l'article 12 du contrat (drone au sol, dol, faute
  lourde, dommages corporels, obligation essentielle) ;
- désaccord : 30 jours de recherche d'une solution amiable, éventuellement avec un médiateur, puis
  la juridiction compétente selon les règles de droit commun (article 23 du contrat, corrigé le
  16/12).

**À vérifier** : recours en cas de désaccord avec un vigneron. Si un vigneron peut être
  assimilé à un consommateur (question encore ouverte, [Juridique](Juridique.md), section 3), un
  médiateur de la consommation devient obligatoire.

## 8. Données des parcelles

- Les images et les données des parcelles **appartiennent à l'exploitant**. La cave qui paie
  n'y accède qu'avec son accord ; ce qu'elle peut voir est fixé dans le contrat
  ([Juridique](Juridique.md), section 6).
- Données personnelles : **RGPD**, avec un contrat de traitement signé avec la cave.
- Le SAV répond aux demandes du vigneron sur ses données : accès, correction, suppression.

**Validé (09/12/2026)** :
- conservation : images brutes **3 ans** ; jumeau numérique pendant le contrat puis **1 an** ;
- restitution en fin de contrat **sous 30 jours** après la demande, en GeoTIFF et CSV, puis
  suppression ;
- hébergement dans l'**Union européenne** ;
- adhésion à la charte **Data-Agri** : accord **exprès** du vigneron avant tout usage de ses
  données pour améliorer l'analyse des images (case à cocher), retrait possible à tout moment ;
- sécurité : échanges et sauvegardes chiffrés, sauvegarde quotidienne, violation de données
  notifiée sous 48 h.

## 9. Contrat, facturation et fin de contrat

- **Contrat-cadre d'un an** avec la cave coopérative (ou, en direct, la cave particulière ou le
  domaine), avec une annexe par exploitation (surfaces, données, calendrier). Prix : **100 € HT par
  hectare suivi et par an**, tarif unique, **minimum 50 ha par contrat** (le minimum porte sur le
  contrat de la cave, pas sur chaque exploitation), parcelles d'au moins 1 ha. Facturation en **six
  mensualités égales d'avril à septembre** (arrondies, la dernière ajustée). L'engagement d'un an
  évite les résiliations en hiver ([Juridique](Juridique.md), section 3).
- **Délai de paiement** : 30 jours dans le prévisionnel ; la loi plafonne à 60 jours, ou 45 jours
  fin de mois ([Finance](Finance.md)).
- **Chambres d'agriculture** : commande publique ([Juridique](Juridique.md), section 3) ; délai de
  paiement d'un acheteur public **[À compléter]** (à vérifier dans le Code de la commande publique).
- **CGV** entre professionnels : barème, réductions, conditions de règlement, pénalités de retard et
  indemnité de recouvrement (Code de commerce, L441-1).

**Validé (09/12/2026), repris pour la vigne le 18/12/2026**, détail dans le [Contrat de prestation](Contrat%20de%20prestation.md) :
- 12 mois ferme, **reconduction tacite**, préavis de **3 mois** ;
- ajout d'une exploitation : entrée en avril, campagne complète ; de mai à septembre, 1/12 du prix
  annuel par passage restant, en mensualités jusqu'en septembre ; signature d'octobre à mars,
  préinscription gratuite et facturation à partir d'avril. Retrait à l'échéance, ou en cours d'année
  en cas de cessation d'activité ou de vente des parcelles ;
- le vigneron peut arrêter la collecte de ses données à tout moment (charte Data-Agri) : les passages
  cessent sous 7 jours, et la cave reste facturée jusqu'à l'échéance sauf si elle inscrit une
  autre exploitation de surface au moins égale ;
- résiliation pour manquement après une mise en demeure restée sans effet 30 jours ;
- avoir de 1/12 du prix annuel par hectare et par passage manquant sous les 10 passages garantis (section 2).

## 10. Mesurer la qualité du SAV

**Validé (09/12/2026)** : ces indicateurs figurent dans le bilan de campagne de chaque cave.
Ils sont relus chaque hiver par l'équipe pour faire évoluer le service : voir la
[Charte éthique](Charte%20ethique.md), engagement 10.
- part des passages réalisés dans les délais sur la campagne ;
- délai moyen de première réponse ;
- satisfaction des caves au bilan de campagne ;
- taux de renouvellement des contrats.

## 11. Ce qui reste à compléter

| Sujet | Section | Quand |
|---|---|---|
| Adresse e-mail et téléphone du support | 5 | À la création de la société |
| Garantie du fabricant des sondes (option) | 4 | Avant le premier devis de sondes |
| Délai de paiement d'une chambre d'agriculture (commande publique) | 9 | À vérifier dans le Code de la commande publique |
| Recours si le vigneron est assimilé à un consommateur | 7 | Question juridique ouverte |
