# Lead Revival order (GreenLoc) — ordre de relance des leads dormants

Procédure de reprise. Elle décrit **dans quel ordre** relancer un prospect GreenLoc resté
sans suite, et ce qui interdit de le relancer. Elle complète `sales-pipeline-rhythm.md`
(schéma HubSpot, règles métier, cadence) ; en cas de contradiction, c'est ce dernier qui
tranche sur le CRM.

Portail HubSpot **25012225**. Pipeline `default` uniquement.

## 0. Périmètre et invariant

Cet ordre ne traite que les **demandes dormantes de première main** : un prospect qui a
lui-même pris contact ou avec qui GreenLoc a déjà une relation documentée, et dont le fil
s'est arrêté. Il ne traite pas les demandes fraîches : une candidature locataire, un
premier contact non encore traité ou un lead de moins de 14 jours relèvent du scan
quotidien et du triage boîte mail, pas d'ici.

L'invariant, dans cet ordre et sans raccourci :

1. **raison du calage** lue dans la source, jamais supposée ;
2. **permission et suppression** vérifiées sur le canal visé ;
3. **relance justifiée** par un fait daté et rattaché au blocage précédent ;
4. **production bornée** : chez GreenLoc, un brouillon non envoyé (§3) ;
5. **traitement des réponses et alerte au propriétaire**.

Sauter une étape invalide les suivantes. Une population mal réconciliée produit des
relances sur des comptes déjà clients ; une raison inventée produit un email que le
prospect reconnaît comme du remplissage.

## 1. Entrées et autorité

Entrées nécessaires, toutes en lecture :

- `DEAL` du pipeline `default` : `dealname`, `dealstage`, `amount_in_home_currency`,
  `closedate`, `notes_last_contacted`, `notes_last_updated`, `notes_next_activity_date`,
  `num_contacted_notes`, `hubspot_owner_id`, `closed_lost_reason`.
- `COMPANY` rattachée : `name`, `entity` (nombre de locations par an, critère ICP),
  `mise_en_place`, `embarque`, `lots_en_gestion`.
- `CONTACT` rattaché : `email`, `hs_lead_status`, `hs_email_optout`, `hs_email_bad_address`,
  `hs_email_quarantined`, `hs_email_hard_bounce_reason_enum`, `hs_sales_email_last_replied`.
- `TASK` ouvertes et en retard (c'est là que vivent les rappels datés).
- `EMAIL` depuis le dernier passage, pour distinguer un envoi constaté d'un envoi déclaré.
- Le **contenu réel du fil** : notes et emails, pas seulement les propriétés.

Sans accès à l'historique, à la permission ou à la suppression, il n'y a pas de relance :
la sortie est un constat de couverture incomplète, pas un brouillon.

**Autorité par défaut : brouillon interne non envoyé.** C'est déjà la règle GreenLoc
(« les emails sont des brouillons », `sales-pipeline-rhythm.md` §3) et rien dans cet ordre
ne l'élargit. Une autorité permanente d'envoi automatique supposerait que soient écrits et
datés : comptes et canaux autorisés, types de déclencheurs admis, bornes de message et
d'offre, plafond de destinataires, fenêtre horaire, espacement, expiration, destination
des alertes. Aucun de ces points n'est tranché aujourd'hui (§8).

**Deux blocages factuels, pas des précautions de style :**

- Aucun état partagé n'est disponible sur ce compte : un artefact ne peut republier que
  lui-même, et les deux exemplaires de la revue ne partagent rien
  (`sales-pipeline-rhythm.md` §5). Impossible donc de réserver une clé d'idempotence
  partagée entre deux exécutions concurrentes. Un envoi automatique sans cette clé peut
  doubler ; il reste donc interdit tant que l'état partagé manque.
- Aucune écriture HubSpot n'est autorisée. Une autorité d'envoi ne créerait pas une
  autorité d'écriture : elles se demandent séparément.

Le scan est périodique, pas événementiel. La cadence détermine **quand** un changement est
vu, elle ne promet aucune réaction immédiate.

## 2. Étape 1 : réconcilier la population surveillée

Lire toutes les pages ou déclarer la couverture incomplète. Conserver les `total` renvoyés
et les identifiants source. Mettre de côté les enregistrements inexploitables (pas de
contact, pas d'email, entreprise absente) plutôt que les deviner.

```
search_crm_objects DEAL
  filters: pipeline = default, hs_is_closed = false
  properties: dealname, dealstage, amount_in_home_currency, closedate,
              notes_last_contacted, notes_last_updated, notes_next_activity_date,
              num_contacted_notes, hubspot_owner_id
  limit: 120
```

**Dormance : mesurer avec `notes_last_contacted`, pas `notes_last_updated`.** La seconde
bouge dès qu'une note ou une tâche interne est loggée ; un deal « actif » à l'affichage
peut n'avoir reçu aucun contact depuis six mois. `notes_last_contacted` ne compte que les
appels, emails commerciaux et réunions. Seuil proposé : **30 jours** sans contact
(à trancher, §8). `notes_last_updated` sert seulement à répondre à « y a-t-il eu du
mouvement depuis le dernier relevé ».

Exclure ensuite, dans cet ordre :

- pipeline `95682257` (« Partenaires »), exclu de toutes les sections ;
- toute entreprise dont `mise_en_place` est renseigné : c'est un client premium payant, pas
  une opportunité. Elle part vers Julie et l'onboarding, pas vers la relance commerciale ;
- les deals `closedwon` : même traitement, ce sont des clients ;
- les contacts marqués par une séquence sortante (`lemlistlmlststatus`,
  `lemlistemailqualification`, `lemlistlemlistchannel`, `last_campaign_brevo`) sans trace
  entrante : ce sont des prospects démarchés, pas des demandes de première main. Ils sortent
  du périmètre, et une relance manuelle en parallèle d'une séquence encore active double le
  contact.

Dédoublonner par couple entreprise + contexte d'affaire, en gardant les projets réellement
distincts (un pilote sur trois agences et un devis ultérieur ne sont pas le même dossier)
et en rattachant chaque fil à l'opportunité canonique. Rappel de règle : **un deal = un
devis** ; s'il y en a plusieurs, s'arrêter et demander.

Attribuer à chaque ligne une disposition unique : **supprimé** (opt-out, plainte, adresse
invalide), **doublon**, **actif** (contacté récemment ou activité future planifiée),
**converti**, **non résolu** (identité ou permission illisible), **dormant sans raison**,
**éligible**. La suppression se propage d'abord à tous les contacts liés de la même
entreprise : on ne relance pas le collègue de quelqu'un qui s'est désabonné.

Critère de fin d'étape : chaque ligne est affectée, la somme des dispositions égale le
`total` renvoyé, et rien de « non résolu » n'entre dans la suite.

## 3. Étape 2 : lire pourquoi ça a calé avant d'écrire

Lire les notes et le fil, pas l'étape du pipeline. Une raison de rappel valable est
**datée, rattachée au blocage précédent, et vérifiée comme encore vraie**.

Chez GreenLoc, les raisons recevables observées :

- **un rappel demandé par le prospect et arrivé à échéance** : `notes_next_activity_date`
  dépassée, ou une tâche ouverte qui le dit (« rappeler mercredi ; choix gl » sur Annonay
  Immobilier, « appel pour confirmer l'intérêt » sur Cabinet Charles Jean) ;
- **une dépendance levée** : changement de logiciel ou d'éditeur effectué (« relance
  prospection suite changement d'éditeur »), migration terminée, arrivée du flux de
  candidatures qui motivait l'attente (« contacter prosp suite à candidat ») ;
- **une capacité devenue disponible**, confirmée par Thomas et sourcée : intégration livrée,
  fonctionnalité en production. Pas une roadmap, pas un « bientôt » ;
- **un devis expiré** accompagné d'une offre nouvelle approuvée et sourcée.

Ne sont pas des raisons : l'ancienneté seule, une remise inventée, un besoin de chiffre, un
changement d'étape sans contenu, et `entity > 100` seul. L'ICP dit qu'un compte **mérite**
d'être travaillé ; il ne dit pas **pourquoi maintenant**.

**Deux contrôles GreenLoc obligatoires avant de retenir une raison** (ils ont déjà coûté des
relances à vide, `sales-pipeline-rhythm.md` §4a) :

1. **Délai de vérification de deux jours.** HubSpot ne reflète pas une action dans la
   seconde. Ne jamais opposer le CRM à une tâche cochée depuis moins de deux jours ; porter
   la mention « à confirmer dans X j ».
2. **Caducité.** Le blocage est-il déjà levé (`embarque = true`, `mise_en_place = Terminé`) ?
   La tâche qui justifie la relance est-elle encore ouverte ? Le 8 septembre, 8 des 14 emails
   proposés étaient motivés par des tâches fermées.

```
search_crm_objects TASK
  filters: hs_task_status IN (NOT_STARTED, WAITING, IN_PROGRESS)
           hs_timestamp < aujourd'hui
  properties: hs_task_subject, hs_timestamp, hs_task_status
```

**Suppression et permission.** Sortir sans discussion : `hs_email_optout = true`
(« désabonné de tous les emails »), `hs_email_bad_address`, `hs_email_quarantined`,
`hs_email_hard_bounce_reason_enum` renseigné, plainte, litige, contact interdit, absence de
permission, liste achetée. La permission est spécifique au **canal** et à la **finalité** :
un échange passé n'est pas un consentement général, et changer de canal pour contourner une
restriction est exclu (un désabonnement email n'ouvre pas le téléphone ; un rebond dur est
un incident technique, et un rappel téléphonique n'est envisageable que sur un numéro et une
relation professionnelle documentés).

`hs_lead_status` du portail se lit ainsi : `BAD_TIMING` (« 4- Mauvais timing ») reste
éligible **seulement** si le timing annoncé est arrivé ; `UNQUALIFIED` (« 3- Non qualifié »)
part en revue propriétaire, jamais en relance automatique. Un `closed_lost_reason` portant
un refus explicite vaut suppression.

**Limite à connaître, elle est structurelle.** `hs_email_optout` ne couvre que l'email suivi
par HubSpot. Un « ne me recontactez plus » écrit dans un fil Gmail ne l'alimente pas, et les
envois GreenLoc partent de Gmail avec le Cci HubSpot : le refus n'existe alors que dans le
fil. **Lire le fil est donc obligatoire ; le contrôle de propriété ne suffit pas.**

Une ligne dormante sans raison reste dormante. On ne rédige pas.

Critère de fin d'étape : chaque lead éligible porte une preuve de permission, une raison de
calage rattachée à sa source, et une raison de « pourquoi maintenant » datée.

## 4. Étape 3 : produire une relance précise et bornée

Le message reprend **la demande réelle du prospect** et **le changement pertinent**, puis
propose **un seul pas suivant à faible pression**. Identité d'expéditeur véridique
(GreenLoc), mention de désinscription, aucun prix, aucune offre et aucune disponibilité qui
ne soit approuvée et sourcée. Périmètre incertain : on pose une question, on ne chiffre pas
et on ne promet pas de créneau.

Règles de production GreenLoc, inchangées :

- **brouillon uniquement**, jamais d'envoi automatique ;
- **brouillon non signé**, pour que Julie ou Thomas puisse l'envoyer ;
- **Cci obligatoire `25012225@bcc.eu1.hubspot.com`** ; sans lui, l'envoi ne remonte pas sur
  la fiche et l'étape 4 devient aveugle ;
- **aucune écriture HubSpot**.

Recontrôler juste avant de créer le brouillon, et à nouveau avant que la personne envoie :
étape du deal, `hs_lead_status`, suppression, tâche justificative encore ouverte, délai de
deux jours, fraîcheur du fil (le prospect a-t-il répondu entre-temps ?), capacité réelle à
honorer ce qui est proposé.

**Idempotence en l'absence d'état partagé.** Le brouillon lui-même sert de marqueur : avant
de rédiger, vérifier qu'aucun envoi récent ni brouillon existant ne vise déjà cette adresse.

```
search_crm_objects EMAIL
  filters: hs_timestamp >= <date du relevé précédent>
  properties: hs_email_subject, hs_timestamp, hs_email_to_email, hs_email_direction
```

`hs_email_direction` vaut `EMAIL` en sortant et `INCOMING_EMAIL` en entrant. Côté Gmail,
`list_drafts` dit si un brouillon attend déjà. Ce substitut ne tient que tant qu'une seule
boîte porte les brouillons ; il ne remplace pas une clé partagée et ne suffirait pas à
autoriser un envoi automatique. Un résultat d'envoi inconnu se réconcilie contre les envois
constatés et le fil ; on ne réessaie jamais à l'aveugle.

Journaliser pour chaque relance : copie exacte, destinataire, identifiants source, raison
retenue, autorité invoquée, et identifiant du brouillon ou de l'envoi confirmé.

Critère de fin d'étape : chaque relance tentée est soit confirmée, soit en attente de
réconciliation, soit clairement non envoyée. Pas de zone grise.

## 5. Étape 4 : traiter les réponses et arrêter la séquence

Classer chaque réponse : intéressé, demande de précision, pas maintenant, refus,
désabonnement, plainte, réponse automatique, rebond.

- **Toute réponse arrête la relance planifiée.** Une réponse automatique n'établit aucun
  intérêt et n'arrête rien d'autre que le compteur de relance.
- Le signal réel de réponse est `INCOMING_EMAIL` dans l'objet `EMAIL`, ou
  `hs_sales_email_last_replied` sur le contact. Il dépend du Cci : sans lui, une réponse
  reçue dans Gmail reste invisible côté CRM.
- Désabonnement et plainte suppriment immédiatement. **Attention au trou :** la suppression
  ne peut pas être écrite dans HubSpot depuis cet ordre. Elle doit donc être consignée dans
  un endroit persistant et demandée à Julie ou Thomas (`hs_email_optout` à cocher à la
  main), sinon le lead ressortira éligible au passage suivant.
- **Au plus une relance de suivi**, et seulement si elle est explicitement autorisée, le
  lead toujours sans réponse, l'espacement respecté et la fenêtre ouverte.
- Arrêt également sur : annulation par le propriétaire, adresse invalide, conversion,
  passage en client, plafond atteint.

**Alerte propriétaire** sur intérêt renouvelé : message direct Slack à Thomas (utilisateur
`U02K39YTGMD`), court, à puces, en français, avec le lien du fil, le blocage précédent, la
raison du rappel, **les mots du prospect** et l'action suivante. Dédoublonner les alertes
par identifiant de réponse. Les autres réponses vont à Julie pour l'opérationnel. Une alerte
dont la remise échoue reste une transmission interne non faite : la signaler, ne pas la
supposer reçue.

Fenêtre d'envoi des alertes : jours ouvrés, heures de bureau Paris. Hors fenêtre, programmer
la remise à 9h le jour ouvré suivant.

## 6. Définition du terminé

La sortie d'une exécution comporte :

- les totaux de couverture et de disposition, réconciliés avec les `total` HubSpot ;
- le registre des raisons : pour chaque lead éligible, blocage, raison de rappel, source ;
- le journal des brouillons produits, des mises en attente et des non-envois ;
- les classes de réponses observées depuis le dernier passage ;
- les alertes propriétaire émises, avec leur statut de remise.

**Zéro lead éligible est un résultat valable**, exactement comme un rafraîchissement sans
changement ne se publie pas. Ne consigner que des faits observés. Aucun chiffre d'affaires
récupéré n'est promis : cet ordre borne le risque d'une relance, il ne prédit pas son
rendement.

À rouvrir après : un échec de suppression, un changement de schéma HubSpot, un envoi
dupliqué, une modification des règles de permission, ou un motif de caducité non détecté.

## 7. Cadence et contraintes d'exécution

- Rattacher au rythme existant : passage complet le lundi avec la revue de pipeline, lecture
  courte du mardi au vendredi. Pas de surveillance continue.
- **Limite de 15 requêtes inter-objets par jour** pour tout le portail ; les requêtes
  mono-objet ne sont pas comptées, les privilégier. Cet ordre tient en quatre requêtes
  (deals, tâches, emails, contacts par lot d'identifiants).
- Le cron des Routines est en **UTC** : `0 6` vaut 8h Paris en heure d'été et 7h à partir de
  fin octobre.
- La Routine `trig_011iE6YXugEXT5vY6kV9pZYN` n'a **aucun connecteur attaché** : elle ne peut
  pas lire HubSpot. L'attachement se fait à la main depuis claude.ai, le paramètre
  `connectors` est désactivé pour cette organisation. Tant que ce n'est pas fait, cet ordre
  ne tourne qu'en session interactive.

## 8. Points morts à trancher

Ces valeurs manquent et aucune ne peut être choisie à la place de Thomas. Elles sont posées
avec une proposition, pour être validées ou corrigées :

1. **Seuil de dormance** : 30 jours sans `notes_last_contacted` ? 45 ?
2. **Plafond par exécution** : 6 relances, comme la liste d'actions ramenée à 6 le
   8 septembre ?
3. **Espacement et fenêtre du suivi unique** : 14 jours, fenêtre fermée à 30 jours ?
4. **Nombre de touches de relance par lead et par an**, au-delà duquel le lead est clos.
5. **Signature** : les brouillons restent non signés, donc l'expéditeur n'est connu qu'à
   l'envoi. Est-ce acceptable pour une relance nominative ?
6. **Où vit la liste de suppression** tant qu'aucune écriture HubSpot n'est autorisée :
   un fichier de ce dépôt, ou une coche manuelle de Julie sur `hs_email_optout` ?
7. **Périmètre des contacts issus de lemlist et Brevo** : exclus par défaut ici ; confirmer.
8. **Base de permission** pour les demandes de première main : relation commerciale
   documentée suffisante, ou consentement explicite exigé par canal ?
9. **Envoi automatique** : reste interdit faute d'état partagé et d'autorité écrite. À
   confirmer comme position durable plutôt que comme limitation temporaire.
