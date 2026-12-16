# Politique de service après-vente (SAV) d'AgriTwin

Version du 09/12/2026 : les engagements chiffrés ont été validés par l'équipe le 09/12/2026
([fiche de validation](Fiche%20de%20validation%20-%20contrat%20et%20SAV.md)) et repris dans le [Contrat de prestation](Contrat%20de%20prestation.md). Ce document dit ce que nous faisons après la signature d'une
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

**Engagements validés (09/12/2026)** :
- vol reporté (météo, interdiction de vol) : rattrapé au premier jour volable, dans les **7 jours
  ouvrés** au plus ;
- vol manqué par notre faute (panne, absence de télépilote) : rattrapé dans les **3 jours ouvrés**
  qui suivent le premier jour volable ;
- **12 vols garantis sur 15** par ferme et par saison ; en dessous, et si l'écart vient de nous,
  avoir de 1/15 du prix annuel de la ferme par vol manquant (la météo ne donne pas droit à avoir) ;
- l'agriculteur est prévenu de chaque vol prévu, reporté ou annulé par l'application et par
  **SMS, 24 h avant**.

### Les résultats dans l'application

- Chaque recommandation indique sa priorité, sa raison, les données utilisées, le moment, le coût
  et un **niveau de confiance**. Les valeurs sont étiquetées **mesuré** (drone, sondes),
  **estimé** (modèle) ou **simulé** ([Outils et prototype](Outils%20et%20prototype.md), section 1).
- L'agriculteur peut valider ou écarter une recommandation (prototype).

**Engagements validés** : jumeau et alertes mis à jour **72 h au plus** après chaque vol ;
application disponible **99 % du temps en saison, 97 % hors saison**, hors maintenance annoncée
48 h à l'avance.

## 3. Accompagnement tout au long de l'année

Le calendrier du SAV suit l'année type du dossier ([Stratégie](Strategie.md), section 5).

| Période | Ce que fait AgriTwin pour ses clients |
|---|---|
| Avant la signature | **Analyse d'essai offerte** à chaque nouvelle structure ([Stratégie](Strategie.md), section 4) |
| Démarrage | Prise en main de l'application par le conseiller technique et les agriculteurs (incluse) |
| Mars à septembre | Vols toutes les deux semaines, alertes et recommandations, réponses aux questions |
| Juillet à septembre | Fin des vols sur les céréales : on apprend à l'agriculteur à utiliser l'application seul |
| Octobre à février | **Bilan de campagne** avec chaque structure, formation de l'équipe, veille, entretien des drones |

**Décision du 09/12/2026** : nous ne vendons pas de formation aux techniciens des structures et
n'embauchons pas de technicien ; l'équipe se forme elle-même. La prise en main reste incluse dans
l'abonnement. ([Juridique](Juridique.md), section 7, proposait de vendre cette formation avec la
licence : piste abandonnée.)

**Validé (09/12/2026)** :
- prise en main : **1 séance de 2 h sur place par structure**, puis **1 séance de 1 h en visio par
  ferme** ;
- bilan de campagne : vols réalisés dans les délais, principales alertes, délai de réponse du SAV,
  disponibilité de l'application, satisfaction de la structure ;
- coaching (option, 20 €/ha/an) : **un rendez-vous par mois, un sur deux en visio**.

## 4. Les capteurs de sol (option)

- Sondes de type Weenat, trois par ferme équipée, environ 350 € la sonde, avec un abonnement aux
  données ([Finance](Finance.md), liste des coûts).
- Dans le prévisionnel, AgriTwin achète les sondes : elles restent donc notre matériel.

**Validé (09/12/2026)** :
- nous installons et entretenons les sondes, et remplaçons une sonde en panne sous **10 jours
  ouvrés** ;
- une sonde cassée par l'agriculteur est facturée **350 € HT** à la structure, sauf si le balisage
  prévu a été respecté ;
- les sondes sont reprises dans les 30 jours qui suivent la fin du contrat ou de l'option.

**[À compléter]** : conditions de la garantie du fabricant (Weenat).

## 5. Comment nous contacter

- **Canaux** : e-mail du support, téléphone, formulaire dans l'application. Adresse et numéro
  **[À compléter]** à la création de la société.
- **Horaires** : jours ouvrés de 8 h à 18 h ; en saison de vol, aussi le samedi de 8 h à 12 h.
- **Interlocuteur** : chaque structure désigne un référent (son conseiller technique) ; côté
  AgriTwin, le responsable du SAV.

| Niveau | Exemple | Délai de première réponse | Délai de résolution |
|---|---|---|---|
| Urgent | Alerte manifestement fausse sur une décision de traitement imminente | 4 h ouvrées | 1 jour ouvré |
| Important | Vol manqué, application inaccessible | 1 jour ouvré | 3 jours ouvrés |
| Normal | Question d'utilisation, demande de bilan | 2 jours ouvrés | 5 jours ouvrés |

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

**Validé (09/12/2026)** : **Matthéo est responsable du SAV** ; les demandes sont suivies dans un
**tableur partagé** la première année.

## 7. Réclamations, responsabilité et assurances

- **Diagnostic erroné** : une assurance RC aéronautique ne le couvre pas ; la **RC professionnelle**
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

**À vérifier** : recours en cas de désaccord avec un agriculteur. Si un agriculteur peut être
  assimilé à un consommateur (question encore ouverte, [Juridique](Juridique.md), section 3), un
  médiateur de la consommation devient obligatoire.

## 8. Données des parcelles

- Les images et les données des parcelles **appartiennent à l'exploitant**. La structure qui paie
  n'y accède qu'avec son accord ; ce qu'elle peut voir est fixé dans le contrat
  ([Juridique](Juridique.md), section 6).
- Données personnelles : **RGPD**, avec un contrat de traitement signé avec la structure.
- Le SAV répond aux demandes de l'agriculteur sur ses données : accès, correction, suppression.

**Validé (09/12/2026)** :
- conservation : images brutes **3 ans** ; jumeau numérique pendant le contrat puis **1 an** ;
- restitution en fin de contrat **sous 30 jours** après la demande, en GeoTIFF et CSV, puis
  suppression ;
- hébergement dans l'**Union européenne** ;
- adhésion à la charte **Data-Agri** : accord **exprès** de l'agriculteur avant tout usage de ses
  données pour améliorer les modèles (case à cocher), retrait possible à tout moment ;
- sécurité : échanges et sauvegardes chiffrés, sauvegarde quotidienne, violation de données
  notifiée sous 48 h.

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

**Validé (09/12/2026)**, détail dans le [Contrat de prestation](Contrat%20de%20prestation.md) :
- 12 mois ferme, **reconduction tacite**, préavis de **3 mois** ;
- ajout d'une ferme à tout moment, facturée au prorata ; retrait à l'échéance, ou en cours d'année
  en cas de cessation d'activité ou de vente des parcelles ;
- l'agriculteur peut arrêter la collecte de ses données à tout moment (charte Data-Agri) : les vols
  cessent sous 7 jours, et la structure reste facturée jusqu'à l'échéance sauf si elle inscrit une
  autre ferme de surface au moins égale ;
- résiliation pour manquement après une mise en demeure restée sans effet 30 jours ;
- avoir de 1/15 du prix annuel par vol manquant sous les 12 vols garantis (section 2).

## 10. Mesurer la qualité du SAV

**Validé (09/12/2026)** : ces indicateurs figurent dans le bilan de campagne de chaque structure.
Ils sont relus chaque hiver par l'équipe pour faire évoluer le service : voir la
[Charte éthique](Charte%20ethique.md), engagement 10.
- part des vols réalisés dans les délais sur la saison ;
- délai moyen de première réponse ;
- satisfaction des structures au bilan de campagne ;
- taux de renouvellement des contrats.

## 11. Ce qui reste à compléter

| Sujet | Section | Quand |
|---|---|---|
| Adresse e-mail et téléphone du support | 5 | À la création de la société |
| Garantie du fabricant des sondes | 4 | Avant la première commande de sondes |
| Délai de paiement d'une chambre d'agriculture (commande publique) | 9 | À vérifier dans le Code de la commande publique |
| Recours si l'agriculteur est assimilé à un consommateur | 7 | Question juridique ouverte |
