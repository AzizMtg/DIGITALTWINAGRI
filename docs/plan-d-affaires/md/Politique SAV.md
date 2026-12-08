# Politique de service après-vente (SAV) d'AgriTwin

Version de travail du 08/12/2026. Ce document dit ce que nous faisons après la signature d'une
structure cliente pour que le service tienne ses promesses, et comment un client ou un agriculteur
nous signale un problème. Il s'appuie sur les choix déjà faits dans ce dossier ; chaque section cite
le fichier d'où viennent les éléments.

Les informations qui n'existent pas encore dans le dossier sont marquées **[À compléter]**. Elles
ne sont pas inventées : elles demandent une décision de l'équipe ou une vérification.

Retour à l'[accueil du dossier](README.md).

---

## 1. Ce que couvre le SAV

### Le service vendu

AgriTwin vend un **service**, pas un matériel ([Stratégie](Strategie.md), section 1) :
- un survol par drone multispectral (DJI Mavic 3M) **toutes les deux semaines, de mars à
  septembre**, soit 15 vols par an ;
- l'analyse des images par IA et la mise à jour d'un **jumeau numérique** de chaque ferme ;
- des **alertes et recommandations** dans une application : anomalies détectées par le drone,
  alertes météo, mouvements des prix, résumé hebdomadaire
  ([Outils et prototype](Outils%20et%20prototype.md), prototype) ;
- **inclus dans l'abonnement** : la veille et la prise en main ([Marketing](Marketing.md),
  section 6).

Options payantes en plus de l'abonnement :
- **capteurs de sol** (sondes) : environ 9 €/ha/an, soit 69 €/ha/an au total ;
- **coaching** : option payante (décision d'équipe du 08/12/2026, [Marketing](Marketing.md),
  section 6). Le prévisionnel Excel v8 (OneDrive `PA/Matthéo/`) retient 20 €/ha/an.

### Qui est concerné

| Rôle | Qui | Ce que le SAV lui apporte |
|---|---|---|
| Client et payeur | La coopérative ou la CUMA (son directeur ou son conseil) | Suivi du contrat, facturation, bilans, réclamations |
| Utilisateur | Le conseiller technique de la structure | Aide sur l'application, questions sur les recommandations, formation |
| Utilisateur et bénéficiaire | L'agriculteur adhérent | Aide sur l'application, signalement d'un vol manqué ou d'une donnée douteuse |
| Payeur public (sous conditions) | La chambre d'agriculture 87 ou 23 | Comme une structure, avec les règles de la commande publique |

L'agriculteur **ne paie rien** ([Stratégie](Strategie.md), section 4) : il peut demander de l'aide
au SAV, mais toute question de contrat ou de facture passe par sa structure.

Source des rôles : [Marketing](Marketing.md), section 3.

### Ce que le SAV ne couvre pas

- **Une garantie de rendement.** Garantir un rendement relève de l'assurance, activité
  réglementée : nous ne le promettons jamais. Si une structure le demande, c'est un partenariat avec
  un assureur ([Juridique](Juridique.md), section 7).
- **Les décisions de l'agriculteur.** L'outil recommande, il ne décide pas : l'agriculteur garde
  toujours la décision ([Stratégie](Strategie.md), section 3).
- **La pulvérisation.** Nous observons et recommandons, nous ne pulvérisons pas
  ([Juridique](Juridique.md), section 4).

## 2. Les engagements de service

### Les vols

| Engagement | Ce qui est prévu dans le dossier | Source |
|---|---|---|
| Fréquence | Un vol toutes les deux semaines de mars à septembre (15 vols par an) | [Stratégie](Strategie.md) |
| Conditions de vol | Vol de jour et par beau temps, vent sous 12 m/s (limite du Mavic 3M), 120 m d'altitude au plus | [Finance](Finance.md), [Juridique](Juridique.md) |
| Météo | Environ 58 % de jours volables sur la saison (Météo-France, Limoges) : des reports sont normaux | [Finance](Finance.md) |
| Panne de drone | Un drone de secours dès l'année 1 ; assurance casse (DJI Care) | [Stratégie](Strategie.md), section 7 |
| Pointe d'activité | En avril (mois le plus chargé), vols certains samedis, récupérés l'hiver | [Stratégie](Strategie.md), section 4 |

**[À compléter]**
- Délai maximal pour rattraper un vol reporté (météo ou panne) : par exemple « dans les N jours
  ouvrés ».
- Nombre minimal de vols garantis par saison, et ce qui se passe s'il n'est pas atteint (avoir,
  remise, vol supplémentaire, rien).
- Comment l'agriculteur est prévenu d'un vol prévu, reporté ou annulé (application, SMS, appel)
  et combien de temps avant.

### Les résultats dans l'application

- Chaque recommandation indique sa priorité, sa raison, les données utilisées, le moment, le coût
  et un **niveau de confiance**. Les valeurs sont étiquetées **mesuré** (drone, sondes),
  **estimé** (modèle) ou **simulé** ([Outils et prototype](Outils%20et%20prototype.md), section 1).
- L'agriculteur peut valider ou écarter une recommandation (prototype).

**[À compléter]**
- Délai entre un vol et la mise à jour du jumeau et des alertes.
- Disponibilité visée de l'application (taux, plages de maintenance).

## 3. Accompagnement tout au long de l'année

Le calendrier du SAV suit l'année type du dossier ([Stratégie](Strategie.md), section 5).

| Période | Ce que fait AgriTwin pour ses clients |
|---|---|
| Avant la signature | **Analyse d'essai offerte** à chaque nouvelle structure ([Stratégie](Strategie.md), section 4) |
| Démarrage | Prise en main de l'application par le conseiller technique et les agriculteurs (incluse) |
| Mars à septembre | Vols toutes les deux semaines, alertes et recommandations, réponses aux questions |
| Juillet à septembre | Fin des vols sur les céréales : on apprend à l'agriculteur à utiliser l'application seul |
| Octobre à février | **Bilan de campagne** avec chaque structure, formation des techniciens des structures, veille, entretien des drones |

La formation des techniciens des structures est vendue **avec la licence du logiciel, jamais
seule**, pour que les structures ne puissent pas se passer de nous ([Juridique](Juridique.md),
section 7).

**[À compléter]**
- Contenu et durée de la prise en main (nombre de séances, sur place ou à distance).
- Contenu du bilan de campagne et format remis à la structure.
- Contenu exact de l'option coaching (fréquence, durée, sur place ou en visio) : le prévisionnel
  suppose un rendez-vous par mois et une visite sur deux en visio, à confirmer.

> Attention : [Stratégie](Strategie.md) (24/11) dit encore que l'accompagnement est inclus dans
> l'abonnement. La décision du 08/12/2026 en fait une option payante ; la stratégie est à mettre à
> jour.

## 4. Les capteurs de sol (option)

- Sondes de type Weenat, trois par ferme équipée, environ 350 € la sonde, avec un abonnement aux
  données ([Finance](Finance.md), liste des coûts).
- Dans le prévisionnel, AgriTwin achète les sondes : elles restent donc notre matériel.

**[À compléter]**
- Qui installe, entretient et remplace une sonde en panne, et dans quel délai.
- Garantie du fabricant et ce qui se passe en cas de casse par l'agriculteur (par exemple lors des
  travaux du sol).
- Reprise des sondes à la fin du contrat.

## 5. Comment nous contacter

**[À compléter]** : aucun canal n'est encore défini dans le dossier.
- Canaux : adresse e-mail du support, téléphone, formulaire dans l'application.
- Horaires, en saison de vol et hors saison.
- Interlocuteur de chaque structure (un référent AgriTwin par structure ?).
- Délais de réponse visés, par exemple :

| Niveau | Exemple | Délai de première réponse | Délai de résolution |
|---|---|---|---|
| Urgent | Alerte manifestement fausse sur une décision de traitement imminente | [À compléter] | [À compléter] |
| Important | Vol manqué, application inaccessible | [À compléter] | [À compléter] |
| Normal | Question d'utilisation, demande de bilan | [À compléter] | [À compléter] |

## 6. Traitement d'un problème

1. **Signalement** : l'agriculteur, le conseiller ou la structure signale le problème par un des
   canaux de la section 5.
2. **Qualification** : nous classons le problème (vol, donnée, application, capteur, facture) et
   son niveau d'urgence.
3. **Action** :
   - vol manqué : reprogrammation dans la tournée suivante ou un samedi de pointe ;
   - panne de drone : passage sur le drone de secours ;
   - recommandation contestée : revue de l'analyse et des données (mesurées, estimées ou
     simulées), explication à l'agriculteur ; l'agriculteur reste libre de sa décision ;
   - problème de facture : traité avec la structure, jamais avec l'agriculteur.
4. **Clôture** : réponse écrite au demandeur, puis trace dans le bilan de campagne de la structure.

**[À compléter]**
- Outil de suivi des demandes (tableur, logiciel de tickets).
- Qui, parmi les six associés, est responsable du SAV.

## 7. Réclamations, responsabilité et assurances

- **Diagnostic erroné** : une assurance RC aéronautique ne le couvre pas ; la **RC professionnelle**
  non aéronautique est prévue pour ce cas ([Juridique](Juridique.md), section 5).
- **Dommages causés par le drone au sol** : l'exploitant est responsable de plein droit (Code des
  transports, L6131-2). L'assurance RC drone est prévue dans les coûts ; son caractère obligatoire
  aujourd'hui n'est pas confirmé ([Juridique](Juridique.md), section 5).
- **Répartition des responsabilités** : elle s'organise dans le contrat entre donneur d'ordre,
  exploitant et télépilote ([Juridique](Juridique.md), section 3).

**[À compléter]**
- Procédure de réclamation formelle (à qui l'adresser, par écrit, délai de réponse).
- Plafond de responsabilité et exclusions écrits dans le contrat-cadre.
- Recours en cas de désaccord : médiation ou tribunal compétent. Si un agriculteur peut être
  assimilé à un consommateur (question encore ouverte, [Juridique](Juridique.md), section 3), un
  médiateur de la consommation devient obligatoire.

## 8. Données des parcelles

- Les images et les données des parcelles **appartiennent à l'exploitant**. La structure qui paie
  n'y accède qu'avec son accord ; ce qu'elle peut voir est fixé dans le contrat
  ([Juridique](Juridique.md), section 6).
- Données personnelles : **RGPD**, avec un contrat de traitement signé avec la structure.
- Le SAV répond aux demandes de l'agriculteur sur ses données : accès, correction, suppression.

**[À compléter]**
- Durée de conservation des images et du jumeau numérique.
- Format et délai de restitution des données à la fin du contrat.
- Adhésion au code de conduite Data-Agri (à vérifier).

## 9. Contrat, facturation et fin de contrat

- **Contrat-cadre d'un an** avec la coopérative ou la CUMA, payé chaque mois, avec une annexe par
  ferme (surfaces, données, calendrier). L'engagement d'un an payé au mois évite les résiliations
  en hiver ([Juridique](Juridique.md), section 3).
- **Délai de paiement** : 30 jours dans le prévisionnel ; la loi plafonne à 60 jours, ou 45 jours
  fin de mois ([Finance](Finance.md)).
- **Chambres d'agriculture** : commande publique ([Juridique](Juridique.md), section 3) ; délai de
  paiement d'un acheteur public **[À compléter]** (à vérifier dans le Code de la commande publique).
- **CGV** entre professionnels : barème, réductions, conditions de règlement, pénalités de retard et
  indemnité de recouvrement (Code de commerce, L441-1).

**[À compléter]**
- Ajout ou retrait d'une ferme en cours d'année (prorata ?).
- Conditions de résiliation et préavis.
- Renouvellement du contrat (tacite ou non).
- Remise ou avoir en cas de vols non réalisés (voir section 2).

## 10. Mesurer la qualité du SAV

**[À compléter]** : aucun indicateur n'est encore fixé. Pistes cohérentes avec le service :
- part des vols réalisés dans les délais sur la saison ;
- délai moyen de première réponse ;
- satisfaction des structures au bilan de campagne ;
- taux de renouvellement des contrats.

## 11. Récapitulatif des points à compléter

| Sujet | Section |
|---|---|
| Délai de rattrapage d'un vol, nombre de vols garantis, compensation | 2 |
| Prévenance des vols (canal, délai) | 2 |
| Délai de mise à jour après un vol, disponibilité de l'application | 2 |
| Contenu de la prise en main, du bilan et du coaching | 3 |
| Installation, entretien, remplacement et reprise des sondes | 4 |
| Canaux de contact, horaires, référent, délais de réponse | 5 |
| Outil de suivi des demandes, responsable du SAV | 6 |
| Procédure de réclamation, plafond de responsabilité, médiation | 7 |
| Durée de conservation et restitution des données | 8 |
| Changement de fermes, résiliation, renouvellement | 9 |
| Indicateurs de qualité | 10 |
