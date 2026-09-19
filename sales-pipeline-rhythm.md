# Rituel commercial GreenLoc — pipeline & revue

Document de reprise. Il doit permettre à une session neuve de refaire le travail sans
repartir de zéro : où sont les données, ce qu'elles signifient, ce qui a déjà été tranché.

Portail HubSpot **25012225**. Artefact de revue :
<https://claude.ai/code/artifact/1df63f9a-5954-434f-98b1-3ae61376965c>

---

## 1. Ce que la revue produit

Une page unique, en français, qui sert deux usages :

- **Partie 1 — Actions à prendre.** Les emails du jour (brouillons à relire et envoyer) et
  les chantiers de fond de la semaine, par lots de 10.
- **Partie 2 — Revue des transactions.** Six sections dépliables : vue d'ensemble, deals
  inactifs, devis en cours, devis en double, nouveaux clients & cold call, tâches HubSpot.

Les emails de la partie 1 qui sont des **relances de leads dormants** passent par l'ordre
de §5. Les autres (blocage d'onboarding, réponse à une demande fraîche) n'en relèvent pas.

Julie porte l'opérationnel. Thomas est en congés jusqu'au **25 septembre 2026** : toutes
les tâches lui sont retirées jusqu'à son retour.

---

## 2. Schéma HubSpot — les propriétés qui comptent

Ces noms internes ont été vérifiés sur le portail ; ne pas les deviner à nouveau.

| Propriété | Objet | Sens |
|---|---|---|
| `entity` | COMPANY | Nombre de locations par an. **C'est le critère ICP** : > 100 = compte à travailler. Affiché « #loc » dans HubSpot. |
| `embarque` | COMPANY | « Email connecté » — `true` / `false`. Sans lui, la réponse automatique aux candidats locataires ne part pas. |
| `mise_en_place` | COMPANY | Étape d'onboarding. Valeurs : `Nouveau`, `Bouton`, `RDV programmé`, `Candidatures`, `Essai à lancer`, `Terminé`, `Urgence`. |
| `lots_en_gestion` | COMPANY | Lots gérés. |
| `amount_in_home_currency` | DEAL | **Toujours utiliser celle-ci pour agréger**, jamais `amount` (devises mélangées). Les montants sont du **MRR mensuel**. |
| `notes_last_contacted` | DEAL | Dernier appel, email commercial ou réunion. **C'est la mesure de dormance.** `notes_last_updated` bouge aussi sur une note ou une tâche interne : un deal peut sembler actif sans qu'aucun contact n'ait eu lieu. |
| `notes_next_activity_date` | DEAL | Prochaine activité planifiée. Une date dépassée signifie qu'un rappel demandé est arrivé à échéance. |
| `hs_lead_status` | CONTACT | Options du portail : `IN_PROGRESS` « 1- En cours », `OPEN` « 2- Connecté », `UNQUALIFIED` « 3- Non qualifié », `BAD_TIMING` « 4- Mauvais timing ». |
| `hs_email_optout` | CONTACT | « Désabonné de tous les emails » : suppression immédiate. Ne couvre **que** l'email suivi par HubSpot ; un refus écrit dans un fil Gmail ne l'alimente pas. |
| `hs_email_bad_address`, `hs_email_quarantined`, `hs_email_hard_bounce_reason_enum` | CONTACT | Route invalide. Ni relance, ni bascule vers un autre canal pour contourner. |
| `hs_sales_email_last_replied` | CONTACT | Dernière réponse reçue et loggée. Avec `hs_email_direction = INCOMING_EMAIL` (§8), c'est le seul signal de réponse réel. |

**Piège de vocabulaire :** `mise_en_place = "RDV programmé"` signifie en réalité
**« Connexion mail »** dans le parcours d'onboarding. C'est l'étape bloquante n°1.

**Pipelines :** `default` = « Pipeline des ventes » (le seul qui compte),
`95682257` = « Partenaires » (**exclu de toutes les sections**).

**Étapes du pipeline `default`** (id → libellé) :

| id | libellé |
|---|---|
| `23003113` | 1 – Prospection |
| `presentationscheduled` | 2 – Qualifié pour acheter |
| `qualifiedtobuy` | 3 – Présentation |
| `23003114` | 4 – Négo / espace créé |
| `212669159` | 5 – Essai |
| `124122812` | 7 – Devis envoyé |

Les libellés ne correspondent pas aux noms techniques standard HubSpot — `qualifiedtobuy`
affiche « Présentation ». Ne pas se fier au nom de l'identifiant.

---

## 3. Règles métier

- **Un devis n'est comptabilisé que si son deal n'est pas gagné.** Avant de considérer un
  devis « signé », vérifier que l'opportunité rattachée est bien en `closedwon`.
- **Un deal = un devis.** S'il y en a plusieurs, s'arrêter et demander — ne jamais
  supprimer automatiquement, les devis sont en lecture seule.
- **Les devis expirés ne sont pas suivis.** Seuls les devis en cours sur des prospects.
- **Les tâches HubSpot ne comptent que pour les opportunités de business.** Une entreprise
  avec un `mise_en_place` renseigné est un client premium payant, pas une opportunité.
- **Ne rien modifier dans HubSpot.** La revue est en lecture seule côté CRM.
- **Les emails sont des brouillons.** Julie ou Thomas relit et envoie. Aucun envoi
  automatique. Les brouillons ne sont pas signés, pour que l'un ou l'autre puisse envoyer.
- **Une relance se justifie avant d'être rédigée.** Pas de raison datée et sourcée, pas de
  brouillon. L'ancienneté d'un deal n'est pas une raison. Procédure en §5.

---

## 4. Procédure de rafraîchissement

À refaire avant chaque nouvelle version. Compter trois appels.

### a) Les blocages d'onboarding — le cœur de la revue

```
get_crm_objects COMPANY
  ids: [441942688972, 440656932082, 440756198591,
        419708470460, 436793879783, 61150794955]
  properties: name, embarque, mise_en_place, entity, notes_last_updated
```

(Mirano, Bardon, Keytoko, A&P Thonon, L'AV'Immo, Century 21 Metz.)

Comparer avec le relevé précédent : tout `embarque` passé à `true` ou tout
`mise_en_place` arrivé à `Terminé` est un **blocage levé** — c'est ce qui alimente le
bandeau « Depuis le … » de l'artefact.

**Délai de vérification : deux jours.** HubSpot ne reflète pas une action dans la seconde —
une connexion mail, un changement d'étape, un email loggé mettent un jour ou deux à
remonter. Ne jamais confronter au CRM une tâche cochée depuis moins de **deux jours** :
on lirait un désaccord là où il n'y a qu'un décalage. C'est ce qui s'est produit sur
Keytoko le 2 septembre. Dans l'artefact, une tâche trop récente porte la mention
« à confirmer dans X j » plutôt que d'être présentée comme vérifiée.

**Vérifier ensuite si des emails de la liste sont devenus caducs.** Le 2 septembre,
l'action « Keytoko — connecter l'email » était encore proposée alors que HubSpot indiquait
la connexion faite depuis le 30 août. Sans ce contrôle, on relance un client sur un
problème résolu.

Deux motifs de caducité, à tester tous les deux :

1. **Le blocage est levé** — `embarque` passé à `true`, `mise_en_place` arrivé à `Terminé`.
2. **La tâche justificative est fermée.** Chaque email porte dans son `why` la tâche
   HubSpot qui le motive. Si cette tâche n'est plus ouverte, l'email n'a plus d'objet.
   Le 8 septembre, 8 des 14 emails proposés étaient dans ce cas : le backlog était passé
   de 33 tâches en retard à 4, et personne ne l'avait vu. Contrôle en une requête :

```
search_crm_objects TASK
  filters: hs_task_status IN (NOT_STARTED, WAITING, IN_PROGRESS)
           hs_timestamp < aujourd'hui
  properties: hs_task_subject, hs_timestamp, hs_task_status
```

Le `total` renvoyé suffit à détecter un mouvement de fond ; lire les lignes seulement s'il
a bougé.

### b) Les transactions ouvertes

```
search_crm_objects DEAL
  filters: pipeline = default, hs_is_closed = false
  properties: dealname, dealstage, amount_in_home_currency, closedate, notes_last_updated
  limit: 120
```

Donne le total de deals, le MRR, les clôtures dépassées (`closedate` < aujourd'hui) et
l'ancienneté (`notes_last_updated`).

### c) La répartition par étape

```
query_crm_data
  SELECT dealstage, COUNT(*), SUM(amount_in_home_currency)
  FROM DEAL WHERE pipeline = 'default' AND hs_is_closed = 'false'
  GROUP BY dealstage
```

Renvoie les libellés lisibles. **Sert de contrôle croisé** : la somme des étapes doit
égaler le MRR calculé en (b). C'est ce recoupement qui a fait apparaître la disparition
des 6 000 €/mois d'AJP.

### d) Les envois réellement partis

```
search_crm_objects EMAIL
  filters: hs_timestamp >= <date du relevé précédent>
  properties: hs_email_subject, hs_timestamp, hs_email_to_email, hs_email_direction
```

L'objet `EMAIL` est interrogeable. `hs_email_direction` vaut `EMAIL` pour un envoi sortant
et `INCOMING_EMAIL` pour une réponse reçue.

C'est ce qui permet de distinguer un **« Traité »** — déclaré par Julie dans l'artefact —
d'un **envoi constaté**, en croisant `hs_email_to_email` avec les adresses de la liste
d'actions. Un email marqué traité mais absent d'ici n'est pas parti. Une réponse
(`INCOMING_EMAIL`) sur un compte relancé est le vrai signal d'effet.

Ce croisement dépend du Cci HubSpot (§8) : sans lui, un envoi depuis Gmail n'apparaît pas.

### Budget — ce qui coûte vraiment

Mesuré le 8 septembre. Le rafraîchissement HubSpot lui-même est **négligeable** : quatre
requêtes. Le coût est ailleurs, et il est évitable.

| Poste | Coût | Comment l'éviter |
|---|---|---|
| **Conflit de publication** | Relecture intégrale de l'artefact (200 Ko) au tour suivant | Ne publier qu'une fois par rafraîchissement. **Si rien n'a changé, ne pas publier du tout** — un rafraîchissement sans changement est un résultat valable. |
| **Résultat surdimensionné** | La liste des 166 tickets ouverts dépasse la limite de tokens et doit être déversée dans un fichier | Filtrer par étape et par date, plafonner à 25 lignes par tableau, renvoyer le reste vers HubSpot par un lien « + N autres ». |
| **Page volumineuse** | Chaque lecture et chaque conflit coûtent proportionnellement | **Plafond : 140 Ko.** Au-delà, couper des lignes de tableau — jamais des sections. |
| **Deux artefacts** | Double chaque publication, chaque conflit, chaque fusion | Un seul fichier local, publié aux deux URL à la suite. |
| **Lecture unitaire en boucle** | 50 appels là où un suffit | Une requête agrégée avec `properties` explicite. |

Avant toute publication : `Artifact action:"read"` sur l'URL, puis fusion des blocs d'état.
Publier sans avoir lu se solde par un refus — puis par la relecture complète de toute
façon, en ayant payé deux fois.

### Limites à connaître

- **15 requêtes inter-objets par jour** pour tout le portail. Les requêtes mono-objet ne
  sont pas comptées — les privilégier.
- `query_crm_data` exige le scope `reporting-base-read`. S'il manque, l'autorisation doit
  être donnée manuellement dans les connecteurs claude.ai ; impossible depuis une session.
- La vue enregistrée `23550513` (« nouveaux users ») est un filtre d'interface, **pas une
  liste interrogeable par l'API**. Reconstituer la liste depuis les deals `closedwon`.

---

## 5. Relance des leads dormants (*Lead Revival order*)

Ordre de passage pour relancer un prospect resté sans suite, et ce qui l'interdit. Il ne
couvre que les **demandes dormantes de première main** : un prospect qui a pris contact
lui-même ou avec qui la relation est documentée, et dont le fil s'est arrêté. Une
candidature locataire, un premier contact non traité ou un lead de moins de 14 jours
relèvent du scan quotidien, pas d'ici.

L'invariant, dans cet ordre et sans raccourci : **raison du calage** lue dans la source →
**permission et suppression** vérifiées sur le canal visé → **raison de rappel datée** et
rattachée au blocage précédent → **production bornée** (chez GreenLoc : un brouillon, §3) →
**réponses traitées et alerte au propriétaire**. Sauter une étape invalide les suivantes :
une population mal réconciliée relance des comptes déjà clients, une raison inventée produit
un email que le prospect lit comme du remplissage.

### a) Réconcilier la population

Même requête qu'en §4b, avec les propriétés de dormance :

```
search_crm_objects DEAL
  filters: pipeline = default, hs_is_closed = false
  properties: dealname, dealstage, amount_in_home_currency, closedate,
              notes_last_contacted, notes_last_updated, notes_next_activity_date,
              num_contacted_notes, hubspot_owner_id
  limit: 120
```

Lire toutes les pages ou déclarer la couverture incomplète ; conserver les `total` et les
identifiants ; mettre de côté les enregistrements inexploitables (pas de contact, pas
d'email) plutôt que les deviner.

**Dormance : `notes_last_contacted`, pas `notes_last_updated`** (§2). Seuil proposé :
30 jours sans contact, à trancher (§5f).

Exclure, dans cet ordre :

- le pipeline `95682257` (« Partenaires ») ;
- toute entreprise dont `mise_en_place` est renseigné : client premium payant, pas une
  opportunité. Elle part vers l'onboarding, pas vers la relance commerciale ;
- les deals `closedwon` ;
- les contacts marqués par une séquence sortante (`lemlistlmlststatus`,
  `lemlistemailqualification`, `lemlistlemlistchannel`, `last_campaign_brevo`) sans trace
  entrante : ce sont des prospects démarchés, pas des demandes de première main. Une relance
  manuelle en parallèle d'une séquence encore active double le contact.

Dédoublonner par entreprise + contexte d'affaire, en gardant les projets réellement
distincts (un pilote sur trois agences et un devis ultérieur ne sont pas le même dossier).
Puis attribuer à chaque ligne **une seule** disposition : supprimé, doublon, actif, converti,
non résolu, dormant sans raison, éligible. La suppression se propage d'abord à tous les
contacts liés de la même entreprise : on ne relance pas le collègue de quelqu'un qui s'est
désabonné. La somme des dispositions doit égaler le `total` renvoyé, et rien de « non
résolu » n'entre dans la suite.

### b) Lire pourquoi ça a calé, avant d'écrire

Lire les notes et le fil, pas l'étape du pipeline. Une raison recevable est **datée,
rattachée au blocage précédent, et encore vraie aujourd'hui** :

- **un rappel demandé par le prospect et arrivé à échéance** : `notes_next_activity_date`
  dépassée, ou une tâche ouverte qui le dit (« rappeler mercredi ; choix gl » sur Annonay
  Immobilier, « appel pour confirmer l'intérêt » sur Cabinet Charles Jean) ;
- **une dépendance levée** : changement de logiciel ou d'éditeur effectué (« relance
  prospection suite changement d'éditeur »), migration terminée, arrivée du flux de
  candidatures qui motivait l'attente (« contacter prosp suite à candidat ») ;
- **une capacité devenue disponible**, confirmée et sourcée : intégration livrée,
  fonctionnalité en production. Pas une roadmap, pas un « bientôt » ;
- **un devis expiré** avec une offre nouvelle approuvée et sourcée.

Ne sont pas des raisons : l'ancienneté seule, une remise inventée, un besoin de chiffre, un
changement d'étape sans contenu, et `entity > 100` seul. L'ICP dit qu'un compte **mérite**
d'être travaillé ; il ne dit pas **pourquoi maintenant**.

Les deux contrôles de §4a s'appliquent ici et ne sont pas optionnels : **délai de
vérification de deux jours** avant d'opposer le CRM à une action récente, et **caducité**
(blocage déjà levé, ou tâche justificative fermée ; 8 des 14 emails proposés le 8 septembre
étaient dans ce cas).

**Suppression et permission.** Sortent sans discussion : `hs_email_optout = true`,
`hs_email_bad_address`, `hs_email_quarantined`, `hs_email_hard_bounce_reason_enum`
renseigné, plainte, litige, contact interdit, absence de permission, liste achetée. La
permission est spécifique au **canal** et à la **finalité** : un échange passé n'est pas un
consentement général, et changer de canal pour contourner une restriction est exclu. Un
désabonnement email n'ouvre pas le téléphone ; un rebond dur est un incident technique, et
un rappel téléphonique n'est envisageable que sur un numéro et une relation professionnelle
documentés.

`hs_lead_status = BAD_TIMING` reste éligible **seulement** si le timing annoncé est arrivé ;
`UNQUALIFIED` part en revue, jamais en relance. Un `closed_lost_reason` portant un refus
explicite vaut suppression.

**Limite structurelle :** `hs_email_optout` ne couvre que l'email suivi par HubSpot. Les
envois GreenLoc partent de Gmail avec le Cci (§8), donc un « ne me recontactez plus » écrit
dans un fil n'existe que dans ce fil. **Lire le fil est obligatoire ; le contrôle de
propriété ne suffit pas.**

Une ligne dormante sans raison reste dormante : on ne rédige pas. À l'inverse, chaque lead
éligible porte une preuve de permission, une raison de calage sourcée et une raison de
« pourquoi maintenant » datée.

### c) Rédiger, borné

Le message reprend la demande réelle du prospect et le changement pertinent, puis propose
**un seul** pas suivant à faible pression. Identité d'expéditeur véridique, mention de
désinscription, aucun prix ni disponibilité qui ne soit approuvé et sourcé. Périmètre
incertain : on pose une question, on ne chiffre pas et on ne promet pas de créneau. Les
règles de production ne changent pas : brouillon non signé, Cci obligatoire (§8), aucune
écriture HubSpot (§3).

Recontrôler juste avant de créer le brouillon, puis à nouveau avant l'envoi par Julie ou
Thomas : étape du deal, `hs_lead_status`, suppression, tâche justificative encore ouverte,
délai de deux jours, fraîcheur du fil (le prospect a-t-il répondu entre-temps ?), capacité
réelle à honorer ce qui est proposé.

**Pourquoi l'envoi reste manuel, et pas seulement par prudence.** Une relance automatique
exige une clé d'idempotence partagée entre exécutions concurrentes. Aucun état partagé n'est
disponible sur ce compte (§6) : la clé ne peut pas être réservée, donc un envoi automatique
peut doubler. À défaut, le brouillon lui-même sert de marqueur : avant de rédiger, vérifier
qu'aucun envoi récent (§4d, `hs_email_to_email`) ni brouillon Gmail (`list_drafts`) ne vise
déjà cette adresse. Ce substitut ne tient que tant qu'une seule boîte porte les brouillons.
Un résultat d'envoi inconnu se réconcilie contre les envois constatés et le fil ; on ne
réessaie jamais à l'aveugle.

Journaliser : copie exacte, destinataire, identifiants source, raison retenue, et
identifiant du brouillon ou de l'envoi confirmé. Chaque relance tentée est soit confirmée,
soit en attente de réconciliation, soit clairement non envoyée. Pas de zone grise.

### d) Traiter les réponses et arrêter la séquence

Classer : intéressé, demande de précision, pas maintenant, refus, désabonnement, plainte,
réponse automatique, rebond.

- **Toute réponse arrête la relance planifiée.** Une réponse automatique n'établit aucun
  intérêt.
- Le signal réel est `INCOMING_EMAIL` (§4d) ou `hs_sales_email_last_replied`. Il dépend du
  Cci : sans lui, une réponse reçue dans Gmail reste invisible côté CRM.
- **Au plus une relance de suivi**, et seulement si elle est autorisée, le lead toujours sans
  réponse, l'espacement respecté et la fenêtre ouverte.
- Arrêt aussi sur : annulation par le propriétaire, adresse invalide, conversion, passage en
  client, plafond atteint.
- Désabonnement et plainte suppriment immédiatement. **Trou connu :** la suppression n'est
  pas inscriptible dans HubSpot depuis cette procédure. Sans consignation persistante et
  sans `hs_email_optout` coché à la main, **le lead ressortira éligible au passage suivant**.
  C'est le point le plus coûteux de la chaîne (§5f).

**Alerte** sur intérêt renouvelé : message direct Slack à Thomas (`U02K39YTGMD`), court, à
puces, en français, avec le lien du fil, le blocage précédent, la raison du rappel, **les
mots du prospect** et l'action suivante. Dédoublonner par identifiant de réponse ; les autres
réponses vont à Julie. Jours ouvrés, heures de bureau Paris ; hors fenêtre, programmer la
remise à 9h le jour ouvré suivant. Une alerte dont la remise échoue reste une transmission
non faite : la signaler, ne pas la supposer reçue.

### e) Ce que la relance doit rendre

Totaux de couverture et de disposition réconciliés avec les `total` HubSpot ; registre des
raisons (blocage, raison de rappel, source) ; journal des brouillons, des mises en attente
et des non-envois ; classes de réponses depuis le dernier passage ; alertes émises et leur
statut.

**Zéro lead éligible est un résultat valable**, comme un rafraîchissement sans changement ne
se publie pas. Ne consigner que des faits observés. Aucun chiffre d'affaires récupéré n'est
promis : cet ordre borne le risque d'une relance, il ne prédit pas son rendement. À rouvrir
après un échec de suppression, un changement de schéma, un envoi dupliqué ou un motif de
caducité non détecté.

### f) Points morts à trancher

Aucun ne peut être choisi à la place de Thomas. Propositions à valider ou corriger :

1. **Seuil de dormance** : 30 jours sans `notes_last_contacted` ? 45 ?
2. **Plafond par exécution** : 6 relances, comme la liste ramenée à 6 le 8 septembre ?
3. **Espacement et fenêtre du suivi unique** : 14 jours, fenêtre fermée à 30 jours ?
4. **Nombre de touches par lead et par an**, au-delà duquel le lead est clos.
5. **Signature** : les brouillons ne sont pas signés, l'expéditeur n'est donc connu qu'à
   l'envoi. Acceptable pour une relance nominative ?
6. **Où vit la liste de suppression** tant qu'aucune écriture HubSpot n'est autorisée : un
   fichier de ce dépôt, ou une coche manuelle sur `hs_email_optout` ?
7. **Contacts issus de lemlist et Brevo** : exclus par défaut ici ; confirmer.
8. **Base de permission** pour les demandes de première main : relation commerciale
   documentée suffisante, ou consentement explicite par canal ?
9. **Envoi automatique** : interdit faute d'état partagé et d'autorité écrite. Position
   durable, ou limitation temporaire à lever ?

---

## 6. Deux artefacts, une seule source

Depuis le 7 septembre 2026 la revue existe en deux exemplaires, issus du même fichier :

| | Version équipe | Console Thomas |
|---|---|---|
| URL | `.../artifact/1df63f9a-5954-434f-98b1-3ae61376965c` | `.../artifact/42f39c05-a9ee-492f-8b92-d131c5f65800` |
| Titre | Revue de pipeline GreenLoc | Hubspot pipeline routine >> Thomas |
| Partage | public, pour Julie et Jérôme | privée |
| Connecteur | aucun | Gmail |
| `capabilities` | `{"artifact": {}}` | `{"artifact": {}, "mcp": {"servers": [{"server": "Gmail", "tools": ["create_draft", "update_draft", "list_drafts", "get_draft"]}]}}` |

Le manifeste `mcp` attend des objets `{"server", "tools"}`, pas des noms de serveurs :
`{"servers": ["Gmail"]}` est rejeté.

**Pourquoi deux :** un artefact partagé publiquement ne peut pas déclarer de connecteur. Le
choix a donc été de garder l'accès par lien pour l'équipe et de sortir les actions
d'écriture dans une copie privée.

**Le code est identique.** Les boutons « Créer le brouillon » sont conditionnés à la
présence réelle du connecteur (`use("mcp")` non nul), pas à une variante de fichier : sur
la version équipe ils ne s'affichent tout simplement pas. Ne jamais entretenir deux
sources divergentes — modifier le fichier, puis publier aux deux URL avec les capacités
propres à chacune.

**Les deux ne partagent aucun état.** Pas de base commune disponible sur ce compte, et un
artefact ne peut republier que lui-même. Les coches de Julie ne remontent pas chez Thomas.
Le seul point de synchronisation est HubSpot. En conséquence : **rafraîchir les deux** à
chaque passage, sinon la console dérive.

---

## 7. Mécanique de l'artefact

- **État persistant.** La page se republie elle-même (capacité `artifact`). Les tableaux
  d'état sont réécrits entre des repères `/*<TASKS>*/ … /*</TASKS>*/` et
  `/*<EMAILS>*/ … /*</EMAILS>*/`, localisés par `indexOf`. **Ne jamais revenir à une
  expression régulière sur la forme du tableau** : elle cesse de correspondre dès la
  première sauvegarde depuis la page, et les coches suivantes sont perdues en silence.
- **Lots.** Les tâches portent `batch: 1|2|3`. Le lot actif est *déduit* — le plus petit
  lot ayant encore une tâche ouverte. Aucun compteur n'est stocké, donc rien ne peut se
  désaccorder.
- **Historique.** Les éléments terminés sont groupés par semaine sur le mois en cours, par
  mois sur les deux mois précédents, puis en « Archives ».
- **Rôles.** Sélection à l'ouverture : Julie, Jérôme, Thomas. Thomas demande un code, qui
  révèle « Créer le brouillon » et « Envoyer ». **Ce code est en clair dans la source :
  c'est un garde-fou contre l'erreur, pas une sécurité.**
- **Republier** : toujours relire la version en ligne avant, un co-éditeur a pu sauvegarder
  entre-temps, et fusionner ses changements plutôt que les écraser.

---

## 8. Email

- **Cci obligatoire : `25012225@bcc.eu1.hubspot.com`.** C'est ce qui fait remonter l'envoi
  sur la fiche du contact — et, à terme, ce qui permettra de distinguer un « Traité »
  déclaré par Julie d'un envoi réellement constaté dans HubSpot.
- **Le pré-remplissage de Gmail par URL ne fonctionne pas depuis l'artefact.** Les deux
  formats (`tf=cm` avec `/u/0/`, puis `view=cm`) échouent de la même façon : Gmail s'ouvre
  sur la boîte de réception, sans brouillon. Le clic ne va pas directement sur Gmail, il
  passe par le conteneur claude.ai. Contournement retenu : bouton **« Copier le lien
  Gmail »**, à coller dans la barre d'adresse.
- **`create_draft` fonctionne** (connecteur Gmail). Réponse observée :
  `{id, messageId, threadId}`. Le brouillon arrive dans la boîte de la personne qui
  déclenche l'appel.
- **Blocage connu, tranché :** un artefact partagé publiquement **ne peut pas déclarer de
  connecteur**. Message exact : *« artifacts that use connectors can't be shared publicly.
  Turn off public sharing, then publish again. »* La réponse est la scission du §6 — la
  version équipe reste publique et sans connecteur, la console Thomas reste privée et porte
  Gmail. Ce n'est plus une question ouverte.

---

## 9. État au 9 septembre 2026

- **Le backlog de tâches est vidé.** De **33 tâches en retard le 2 septembre à 4 le 8**.
  Restent : « contacter prosp suite à candidat » (8 mai), « Relance prospection suite
  changement d'éditeur » (4 sept), « rappeler mercredi - choix gl » (Annonay Immobilier),
  « appel pour confirmer l'intérêt » (Cabinet Charles Jean).
- **Liste d'emails ramenée de 14 à 6.** Les 8 retirés étaient motivés par des tâches
  désormais fermées. Restent les 4 blocages d'onboarding, plus Charles Jean et Annonay.
- **Onboarding, vérifié le 9 septembre :** Keytoko débloqué (`embarque = true`,
  *Terminé*, mis à jour le 7 septembre). **Mirano et Bardon restent bloqués** — tous deux
  à `RDV programmé`, c'est-à-dire l'étape « Connexion mail », **sans `embarque`**. Aucun
  mouvement. **A&P Immobilier Thonon toujours en anomalie** : `Terminé` avec
  `embarque = false`. L'AV'Immo est encore à `Bouton`.
- **Anomalie toujours ouverte :** les **6 000 €/mois** d'*AJP Groupe* n'ont pas été
  rétablis.

> **Erreur d'interprétation à ne pas refaire.** Une session a présenté le 8 septembre le
> passage de Mirano et Bardon « de Connexion mail à RDV programmé » comme un progrès. Ces
> deux libellés désignent **la même étape** (§2). Une agence à `RDV programmé` sans
> `embarque = true` est bloquée, pas en cours d'avancement.

---

## 9 bis. État au 2 septembre 2026

- **35 deals ouverts**, **3 799,36 €/mois** de MRR (≈ 45 600 €/an).
- **25 sur 35 ont une date de clôture dépassée** (71%), pour 2 553,71 €/mois.
- **Anomalie ouverte :** le montant de **6 000 €/mois** du deal *Pilot 3 agences – AJP
  Groupe* a été effacé le 29 août. À lui seul il expliquait l'écart entre les 9 799 €/mois
  affichés jusque-là et les 3 799 € réels. À vérifier : volontaire ou fausse manipulation ?
- **Onboarding :** Keytoko débloqué le 30 août (email connecté, *Terminé*), Century 21
  connecté. Restent bloqués **Mirano** et **Bardon** à « Connexion mail ». **A&P Immobilier
  reste en anomalie** — `mise_en_place = Terminé` mais `embarque = false` : l'agence se
  croit opérationnelle alors que la réponse automatique ne part probablement pas. Même
  anomalie chez Key Immo Guadeloupe.
- **Tâches HubSpot :** 55 ouvertes, dont **33 sur de vrais prospects**, 30 en retard,
  18 depuis plus de six mois. Les 22 autres concernent des clients en onboarding.
- **Cold call :** Bras Immobilier (1 000 loc/an) et Figuiere Immobilier (412) — aucun
  contact enregistré.

---

## 10. Cadence

| Quand | Quoi |
|---|---|
| Lundi 8h | Revue de pipeline hebdomadaire — rafraîchissement complet (§4), passe de relance complète (§5), régénération d'un lot |
| Mardi–vendredi 8h | Scan quotidien — briefing court et actionnable, plus la seule partie (d) de §5 : lire les réponses, arrêter les séquences, alerter |

Livraison du scan quotidien : message direct Slack à Thomas (utilisateur `U02K39YTGMD`),
format court, à puces, en français. Ne rien modifier dans HubSpot.

La passe de relance n'est pas une surveillance continue : la cadence détermine **quand** un
changement est vu, elle ne promet aucune réaction immédiate. Elle tient en quatre requêtes
mono-objet, à compter dans la limite quotidienne rappelée en §4.

### La Routine

`trig_011iE6YXugEXT5vY6kV9pZYN` — « Revue GreenLoc — rafraîchissement 8h (jours ouvrés) »,
cron `0 6 * * 1-5`, session neuve à chaque tir.

- **Jours ouvrés seulement.** Elle tournait 7 j/7 : deux exécutions par semaine sans lecteur.
- **Le cron est en UTC.** `0 6` vaut 8h Paris en heure d'été et **7h Paris à partir de fin
  octobre**. À décaler à `0 7` au changement d'heure.
- **Elle n'a aucun connecteur attaché** (`mcp_connections: []`) : elle ne peut donc pas lire
  HubSpot, quel que soit l'état du jeton. L'attachement se fait à la main depuis
  claude.ai → Routines ; le paramètre `connectors` de `create_trigger` est désactivé pour
  cette organisation, aucune session ne peut le faire à la place de Thomas.

D'autres Routines tirent à la même heure et se recouvrent en partie (`GreenLoc commercial
briefing`, `Daily standup Julie`, `Triage boîte mail`). Deux d'entre elles finissent en
`ABANDONED` : elles consomment sans rien produire. À revoir.
