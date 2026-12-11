---
id: limits-and-versions
title: Limites, versions et changelog
sidebar_position: 4
---

# Limites, versions et changelog

:::warning
La version anglaise est la version faisant foi. Cette page française peut être en retard ;
voir [Limits, versions & changelog](/docs/limits-and-versions).
:::

## Versions

- La version de l'API est dans le chemin : **`/v2`**, que nous maintenons pendant plusieurs
  années.
- Le contrat est versionné en **SemVer** (`2.MINOR.PATCH`) ; `info.version` est **incrémenté à
  chaque entrée de changelog ci-dessous**, et chaque version est archivée de façon immuable à
  `…/openapi-<version>.json` tandis que `…/openapi.json` est toujours la version courante —
  comparez deux relevés ou épinglez-en un. **La version faisant foi est le `info.version` de
  `…/openapi.json`** (actuellement **2.1.27**) ; les autres fichiers `openapi-<version>.json`
  sont d'anciennes versions, pas des alternatives, et tout numéro plus ancien cité dans un guide
  n'est qu'un exemple.
- Les changements **additifs** (nouveaux points, nouveaux champs facultatifs) peuvent sortir à
  tout moment **sans préavis** ; ignorez les champs que vous ne connaissez pas.
- Les changements **cassants** (suppression, renommage ou changement de type d'un champ, ou de
  son sens) sont annoncés dans le changelog ci-dessous et marqués `deprecated` dans la
  spécification, et **l'ancien nom continue de fonctionner au moins 90 jours** — les deux sont
  servis pendant la fenêtre lorsque c'est possible. Rien n'est retiré avant la fin de la
  fenêtre.
- La spécification est générée **au push** depuis le backend : le contrat ne peut donc pas
  changer entre deux versions sans une entrée de changelog.

## Limites

- **Quota par clé.** Chaque clé d'API est limitée à **600 requêtes / minute** (clés
  d'application et de casier : **900**), sur des fenêtres fixes de 60 secondes. Le dépassement
  renvoie **HTTP 429** avec `errorcode RATE_LIMITED` et `retryable: "True"`.
- Chaque réponse porte `X-RateLimit-Limit`, `X-RateLimit-Remaining` et `X-RateLimit-Reset`
  (epoch UTC en secondes) ; un `429` porte aussi `Retry-After` (secondes).
- Aucun autre quota. La latence est variable ; réglez des délais généreux et **rejouez les
  créations avec un `Idempotency-Key`** pour qu'une reprise ne duplique ni colis ni débit (voir
  [Idempotence](./authentication#idempotence)).
- Les listes grandissent avec l'usage. Utilisez `page`/`pagesize` (lorsque disponibles) et le
  `total` de l'enveloppe.

## Observabilité

- Il n'y a pas encore de champ de corrélation. Si vous en avez besoin, envoyez un en-tête
  `X-Request-Id` et citez-le (avec l'horodatage UTC et le point d'accès) dans vos demandes.

## Changelog

Chaque entrée porte la date de livraison du travail ; le nombre entre crochets est la version du contrat produite (`info.version`), qui est la version faisant foi.

### 2026-12-11 (2.1.27)

- **Point de configuration du kiosque.** `POST /kiosk/config/` renvoie la configuration de la boîte liée à la clé d'application appelante : identité de la boîte, intervalles de battement de cœur et de rafraîchissement, canaux de paiement, nom de marque et réglages caméra propres à la boîte. La clé doit être **liée à une boîte** ; une clé réseau renvoie `12` et une clé invalide `98`. Les réglages caméra restent désactivés (`cameraenabled: "False"`) tant que la caméra n'est pas installée et configurée pour cette boîte. La réponse peut contenir le mot de passe caméra ; le kiosque ne doit pas la journaliser.
- **Provisionnement du kiosque et rotation de clé.** `POST /kiosk/provision/` échange un code à usage unique contre une nouvelle clé d'application propre à la boîte. Un Super Administrateur génère le code dans la console, sous **Box provisioning** ; il expire après **24 heures** et ne peut servir **qu'une fois**. Le point d'accès renouvelle la clé kiosque active, renvoie la nouvelle clé **une fois** et invalide immédiatement l'ancienne. Stockez-la sur l'appareil ; elle n'est plus jamais affichée. Un code faux, expiré ou déjà utilisé renvoie `07` ; une boîte sans application kiosque active renvoie `12`. La rotation manuelle d'une clé liée à une boîte est désactivée dans la console ; utilisez le provisionnement.
- **Clés d'application hachées au repos.** Les clés nouvelles et renouvelées stockent un hash SHA-256, un cryptogramme DPAPI et une valeur masquée ; la clé en clair n'est pas stockée. La console n'affiche que la valeur masquée après création ou rotation, et la clé complète n'est affichée qu'une fois. Les clés existantes actives conservent leur clair jusqu'à leur rotation ; la désactivation efface le clair.

### 2026-12-02 (2.1.26)

- **`/track/` renvoie le contexte non sensible du colis.** La réponse de suivi public inclut désormais la référence, le nom et la ville de la consigne, la taille, le type de demande et la **date limite de retrait de 48 h** (`pickupdeadline`, `pickupdeadlineiso`) pour les colis à retirer qui sont en consigne. Les noms, téléphones, adresses, numéros de casier et codes d'ouverture ne sont toujours jamais renvoyés.
- **`parceldetailid` est unique et n'est jamais réutilisé.** Le contrat indique désormais que l'identifiant de détail du colis n'est jamais attribué à deux colis et n'est jamais réutilisé. Les cycles de porte doivent être enregistrés avec le `parceldetailid` et l'opération (dépôt ou retrait).
- **Le rejeu porte sur l'opération en cours.** Sur un `00` rejoué de dépôt ou de retrait, n'ouvrez la porte que si celle de ce colis **pour l'opération en cours (dépôt ou retrait)** n'a pas été vue ouverte puis fermée ; une fois vue ouverte et fermée, ne la rouvrez pas. Une réservation appless compte comme l'opération de dépôt. Cela précise la règle 2.1.25 : un cycle de dépôt n'est pas utilisé pour un rejeu de retrait, et inversement.

### 2026-11-26 (2.1.25)

- **Codes d'ouverture byte-exacts.** `unlockcode` doit faire exactement 4 caractères tel que reçu, sinon `05 INVALID_FIELD` ; il est ensuite comparé byte-exact, sensible à la casse, sans trim ni correspondance partielle ; sinon `07`. Les codes générés sont en majuscules et chiffres ; les minuscules ne sont pas générées. Résultat du test : contrôles API et extrait des journaux de la plateforme (`replayed`, longueur du code, type d'instantané et délais) réussis le 2026-11-26 ; le contrôle d'hygiène de `ErrorLog.txt` est en attente.
- **Rejeu de retrait et porte.** Sur un `00` rejoué, n'ouvrez la porte que si celle de ce colis n'a pas été vue ouverte puis fermée ; une fois vue ouverte et fermée, ne la rouvrez pas.
- **Fenêtre de rejeu en production : 5 minutes**, écrite dans le contrat, pas seulement dans le guide.
- **`BOX_OFFLINE`.** Un casier hors ligne (aucun ping depuis 15 minutes) refuse les réservations client/entreprise avec `09`, `errorcode:"BOX_OFFLINE"`, `errorfield:"boxid"`, `retryable:"True"`. Les appels du casier touchent `DateLastPing` et ne sont pas refusés pour un ping en retard. Dépôt, retrait et récupération restent autorisés.
- **E-mail manquant sur une mise en attente.** `/customer/parcels/hold/` renvoie `04 MISSING_FIELD`, `errorfield:"email"`, `retryable:"False"` sans client et sans e-mail ; avec un `customerid`, l'e-mail du client est utilisé.
- **Précision des appels API.** `SYS_APICalls.RequestDate/ResponseDate` passent à `datetime2(3)`.

### Change list (P7)

| Date | Version | Élément | Statut |
|---|---|---|---|
| 2026-11-25 | 2.1.24 | S3 comparaison sensible à la casse | déployé |
| 2026-11-25 | 2.1.24 | P9a code de dépôt masqué | déployé |
| 2026-11-25 | 2.1.24 | P9c champs de récupération | déployé |
| 2026-11-25 | 2.1.24 | P10 instantané hors réseau `07` | déployé |
| 2026-11-26 | 2.1.25 | S3 byte-exact/sans trim et test API | déployé |
| 2026-11-26 | 2.1.25 | S4 notification et délai de réponse | déployé |
| 2026-11-26 | 2.1.25 | S5 formulation de la porte de retrait | déployé |
| 2026-11-26 | 2.1.25 | S6 résumé `replayed` et longueur du code | déployé |
| 2026-11-26 | 2.1.25 | P1 fenêtre de 5 minutes en production | déployé |
| 2026-11-26 | 2.1.25 | P4 corrections de documentation | déployé |
| 2026-11-26 | 2.1.25 | P5 corrections de documentation | déployé |
| 2026-11-26 | 2.1.25 | P6 corrections de documentation | déployé |
| 2026-11-26 | 2.1.25 | P8 `BOX_OFFLINE` | déployé |
| 2026-11-26 | 2.1.25 | P11 règle e-mail sur la mise en attente | déployé |
| 2026-11-28 | prochaine (correctif console) | C1 création d'utilisateur | déployé |
| 2026-11-28 | prochaine (correctif console) | C2 journal d'erreurs | déployé |
| 2026-11-28 | prochaine (correctif console) | C3 rôles | déployé |
| 2026-12-02 | 2.1.26 | Unicité de ParcelDetailID | déployé |
| 2026-12-02 | 2.1.26 | S5 formulation du rejeu par opération | déployé |
| 2026-12-11 | 2.1.27 | Point de configuration du kiosque | staging |
| 2026-12-11 | 2.1.27 | Provisionnement et rotation de clé | staging |
| 2026-12-11 | 2.1.27 | Hash et affichage masqué des clés | staging |
| à venir | suivant | P9b conception et coût | design |
| à venir | suivant | P1–P3 modèle photo | approuvé avec conditions ; conditions remplies ; mise en œuvre à venir |
| après W4 | suivant | P2 extension du retrait | décision |

2.1.24 a été publié avant que P8 et la règle S3 byte-exact ne soient prêts ; 2.1.25 est la version qui les contient. Les versions publiées ne sont pas antidatées et les deux restent archivées.

2.1.27 a été testé sur le staging ; le déploiement en production est en attente. La spécification 2.1.27 inclut aussi les champs de contexte `/track/` de 2.1.26, déployés avec 2.1.26 mais documentés plus tard.

### 2026-11-28 — Correctif console (P7 C1–C3)

Validé le 26 novembre 2026 et déployé sur staging le 28 novembre 2026.

- **C1 — Les utilisateurs staff peuvent être créés à nouveau.** Les insertions de
  personnel interne envoyaient un `BusinessRole` vide, refusé par
  `CK_SYS_Users_BusinessRole` ; la console envoie désormais `NULL`. La modification
  d'un utilisateur ne force plus RoleID 1.
- **C2 — Les erreurs de la console sont journalisées et le navigateur reçoit un
  message générique.** `App_Logs\ErrorLog.txt` est créé/utilisé, la journalisation
  ne lève jamais d'exception et le détail (y compris les chemins serveur) reste
  dans le journal. Les pages utilisateur affichent le message générique d'échec.
- **C3 — Les rôles du personnel sont assignables.** Les pages d'ajout/modification
  ont un sélecteur de rôle et un sélecteur de réseau pour l'administrateur réseau ;
  la liste affiche tout le personnel console. Seuls les Super Administrateurs
  peuvent attribuer les rôles ; le dernier Super Administrateur actif et le compte
  connecté sont protégés.

### 2026-11-25 (2.1.24)

- **Les codes d'ouverture sont comparés exactement et sont sensibles à la casse.** Les recherches de dépôt/retrait utilisent désormais une collation sensible à la casse ; une variante avec une casse différente ne correspond plus. Toute longueur autre que 4 est toujours refusée avec `05` avant la recherche.
- **La réponse de récupération masque le code de dépôt et expose l'état de récupération.** `/business/parcels/retrieve/` et `/business/parcels/info/` renvoient `dropcode` en `"****"` et ajoutent `retrieverequested`, `retrievecompleted`, `retrievecompleteddate`. Seul le `collectcode`/code de récupération est utilisable.
- **La liste des instantanés est limitée au réseau.** `/parcel/snapshots/` renvoie `07 NOT_FOUND` pour un colis d'un autre réseau ; un `00` avec une liste vide signifie que le colis est dans le réseau mais n'a pas encore de photos.

### 2026-11-23 (2.1.23)

- **Liens photos signés plus courts.** Les liens API/console expirent après **1 heure** ; les liens envoyés une fois par notification expirent après **7 jours**.
- Le lot du 20 novembre (règle hors ligne de 15 minutes, état après l'opération, masquage, guide casier) a été déployé alors que le contrat affichait encore **2.1.22** ; le contrat **2.1.23** a été publié le 23 novembre.

### 2026-11-03 (2.1.12)

- **`/pay/search/` masque les coordonnées de l'expéditeur et du destinataire.** La recherche liée au paiement (colis appless non payés dans le casier) renvoie désormais `"****"` pour le nom, le téléphone et l'email de l'expéditeur et du destinataire, comme `/core/parcels/search/`.
- **Le endpoint appless `/kiosk/parcel/appless/verify/` renvoie `09 BUSINESS_RULE`** pour une taille ou un casier invalide, des frais manquants ou aucun casier libre (auparavant `99`), de la même façon que `/kiosk/parcel/appless/reserve/`.
- **En ligne/hors ligne des casiers selon la règle des 15 minutes.** Un casier sans ping pendant plus de 15 minutes est signalé hors ligne ; le moniteur de casiers du console actualise cela à l'ouverture.

### 2026-10-24 (2.1.11)

- **Les lectures de colis d'entreprise renvoient les codes d'ouverture à l'entreprise propriétaire.**
  `/business/parcels/info/` et `/business/parcels/info/all/` renvoient désormais les vrais
  `dropcode`/`collectcode` lorsque le colis appartient à l'entreprise appelante ; un colis d'une autre
  entreprise renvoie `07` (introuvable). Les listes continuent de les masquer en `"****"`.
- **`/business/parcels/create/` accepte `parceldescription`.** La description est désormais enregistrée et
  renvoyée par `/business/parcels/search/` (elle était auparavant acceptée puis ignorée).
- **Les colis créés en attente de dépôt expirent désormais après 48 heures** (au lieu de 72 ; configurable
  via `Parcel_Dropoff_Expiry_Hours`). L'échéance reste renvoyée dans `expiresat`.
- **Les colis d'entreprise prépayés sont marqués comme payés** dès que les frais de réservation sont prélevés
  du portefeuille ; ils ne s'affichent donc plus comme « Unpaid » après la création.

### 2026-10-23 (2.1.10)

- **`/kiosk/parcel/appless/reserve/` — champs obligatoires documentés corrigés.** Le corps de la requête exige
  `apikey`, `boxid`, `sizeid`, `amount`, `boxlockernumber`, `senderphone`, `recipientphone` et
  `paymentreference` ; `amount`, `boxlockernumber` et les deux numéros de téléphone manquaient dans la liste
  précédente. `senderemail` et `recipientemail` restent **facultatifs** et doivent être des adresses email
  valides lorsqu'ils sont fournis. Les descriptions des champs et le guide kiosque le précisent désormais.
- **Les champs obligatoires manquants sont signalés de façon cohérente.** Un champ absent du corps JSON renvoie
  désormais `04 Missing Field` (certains renvoyaient auparavant `05 Invalid Field` car la valeur manquante était
  nulle plutôt qu'une chaîne vide). Aucun autre comportement ne change.
- **Documentation synchronisée avec le backend déployé.** Les points de session de l'application web entreprise
  `POST /business/login/`, `/business/logout/` et `/business/resetpassword/` figurent désormais dans le contrat,
  les schémas de lecture client/entreprise incluent `sessiontoken`, et `/customer/parcels/cancel/` inclut
  `refundamount` dans sa réponse.

### 2026-10-01 (2.1.9)

- **Remboursements des colis payés annulés.** Un colis payé via Paystack est désormais remboursé
  **via Paystack** sur le moyen de paiement d'origine du client lorsqu'il est annulé — le montant
  complet, au plus une fois par colis. Nouveau `POST /pay/refund/` (clé admin) renvoyant
  `refundstatus`, `refundamount` et `refundreference`. Le client est prévenu par e-mail et par SMS
  au moment de la demande puis lorsque Paystack confirme le remboursement.
- **`/customer/parcels/cancel/` renvoie aussi `refundstatus` et `refundreference`.**
- **Les lectures client acceptent de nouveau `customerid`** lorsqu'aucun `sessiontoken` n'est
  envoyé (la transition promue dans *Authentification*) ; un jeton fourni reste prioritaire.

### 2026-09-30 (2.1.8)


- **Paiement client corrigé et réponse du hold complétée.** `/customer/parcels/hold/` ne
  compilait pas et renvoyait `99 "Request failed"` avant d'atteindre Paystack ; c'est corrigé et
  vérifié de bout en bout (argent mobile → `verify` → colis payé). La réponse du hold porte
  désormais les champs d'enveloppe **`errorcode`**, **`errorfield`** et **`retryable`**.
- **`Envoyer un colis` (type 1) n'est plus bloqué par une grille de frais de service vide.** Si
  `ServiceFee` vaut `0`, le tarif standard par taille s'applique à `/customer/parcels/hold/`,
  `/customer/parcels/new/` et `/core/fees/compute/` — l'aperçu égale le débit.

### 2026-09-25 (2.0.0 → 2.1.7)

#### 2.1.7


- **Cartes enregistrées documentées :** ajouter une carte (`/customer/cards/add/`) est une
  **vérification de carte de 1 XOF** qui la tokenise (`metadata.purpose="AddCard"`) — cela **ne
  débite pas**. Un client peut conserver **3** cartes ; le `token` Paystack n'est **jamais
  renvoyé** (les réponses de cartes portent uniquement `first6digits`, `last4digits`, `type`,
  `expiry`, `isdefault`). Voir *Authentification* → **Cartes enregistrées**.

#### 2.1.6


- **`dispatch` clarifié :** il existe dans le backend mais **ne fait pas encore partie de ce
  contrat** — la livraison par dispatch sera intégrée plus tard par Afribox, et l'API commence
  par le **dépôt/retrait** pour limiter le périmètre au lancement. L'introduction ne le liste
  plus comme domaine et l'indique désormais explicitement.

#### 2.1.5


- **Métadonnées de paiement et `flowtype` documentés.** `flowtype` est un champ de **niveau
  supérieur** de `/pay/initialize/` (recopié dans `metadata.flow`) ; les clés de contexte du flux
  appless sont `boxid`, `sizeid`, `boxlockernumber` (**facultatives**). Une nouvelle section
  *Métadonnées de paiement et `flowtype`* dans *Listes de référence* recense chaque clé
  `metadata` traitée par le serveur (`parcelreference`, `fulfil`, `holdtoken`, `returnurl`,
  `narration`).

#### 2.1.4


- **Les colis de type 6 n'ont plus qu'un seul débit, à l'avance.** Les frais de réservation
  débités à `/business/parcels/create/` sont le **seul** débit ; les frais de durée facturés à
  la collecte (`FEE_BusinessFees` libre/forfait/horaire, narration « Parcel … stayed in locker
  for … ») ont été retirés de `/kiosk/parcel/collect/` (`SQL/AfriboxFixParcelCollectFee.sql`).
  La collecte passe toujours le colis au statut 4 et libère le casier, mais ne débite plus le
  portefeuille. Les types 2/3 (et les autres) sont inchangés — ils facturent au premier
  paiement du client.

#### 2.1.3


- **`/business/parcels/retrieve/` documenté et corrigé :** c'est une **demande de
  récupération** (clé secrète) — elle ne change pas le statut du colis, ne libère **pas** le
  casier et ne rembourse **pas** les frais, et elle est **sans retour arrière**. Elle
  **renvoie désormais le colis** (même contrat que `/business/parcels/info/`, avec le vrai
  `collectcode`), et un colis non récupérable est refusé avec `09 PARCEL_NOT_RETRIEVABLE`. La
  récupération (statut 4, `RetrieveCompleted=1`, casier libéré) s'achève au casier avec le
  `collectcode` du colis.

#### 2.1.2


- **Documentation d'authentification clarifiée :** la page liste désormais **les quatre**
  points à double authentification (`/pay/initialize/`, `/pay/verify/`, `/pay/status/`,
  `/customer/parcels/hold/`), indique que les lectures `business` utilisent la clé **publique**
  et les écritures la clé **secrète**, précise que `/business/boxes/info/` est **limité à
  l'entreprise**, et consigne le contexte d'application codé en dur dans les procédures
  d'authentification d'entreprise comme reliquat connu.

#### 2.1.1


- **Cas limites du transport :** un chemin inconnu renvoie désormais l'enveloppe JSON avec
  **HTTP 404** au lieu d'une page HTML, et un `GET` sur un chemin inconnu est un `404` (seule
  une route `POST` existante répond `405`). Le webhook Paystack renvoie l'enveloppe en cas de
  signature invalide. Confirmé en direct : `Content-Type` JSON, `Strict-Transport-Security`,
  CORS, **port 80 → 301 HTTPS**, aucun `User-Agent` de navigateur requis, et `X-RateLimit-*`
  sur chaque réponse.

#### 2.1.0


- **Quota par clé et en-têtes de limite.** Chaque clé d'API est limitée à **600 requêtes /
  minute** (clés d'application et de casier : **900**), sur des fenêtres fixes de 60 secondes ;
  le dépassement renvoie **HTTP 429** avec `errorcode RATE_LIMITED`. Chaque réponse porte
  désormais `X-RateLimit-Limit`, `X-RateLimit-Remaining` et `X-RateLimit-Reset`, et un `429`
  porte aussi `Retry-After`.
- **Politique de version publiée :** SemVer (`2.MINOR.PATCH`) incrémenté à chaque version, avec
  des archives immuables (`openapi-<version>.json`) ; les changements additifs sortent sans
  préavis, les changements cassants portent un marqueur `deprecated` et une fenêtre de double
  service de **90 jours**. La spécification est générée uniquement au push.

#### Avant SemVer (contrat 2.0.0)

##### Réinitialisation du mot de passe client


- **La réinitialisation du mot de passe client se fait désormais par un code à usage unique
  envoyé par e-mail.** `/customer/forgotpassword/` envoie un **code à 6 chiffres** (expiration
  10 minutes, 5 tentatives max) et renvoie toujours `00` — l'ancien `99 « Email not found »`
  disparaît (aucune divulgation de l'existence du compte). L'ancien comportement qui envoyait un
  **mot de passe en clair** est supprimé.
- **Changement incompatible :** `/customer/resetpassword/` prend désormais
  `{email, otp, newpassword}` — `oldpassword` est **retiré** ; utilisez
  `/customer/changepassword/` pour changer un mot de passe connu en étant connecté.
- `/customer/otp/verify/` reste l'**activation d'inscription** (sans jeton) — connectez-vous via
  `/customer/login/` pour un `sessiontoken`. Le même flux s'applique aux points dispatch.

##### Instantanés et durcissement de la clé publique


- **Identité des instantanés au casier :** sur `/kiosk/parcel/snapshot/`, `parceldetailid` est
  **autoritaire** — le serveur vérifie désormais que `parcelid`, `parcelreferencenumber`,
  `boxid` et `boxlockernumber` concordent (`09 PARCEL_IDENTIFIERS_MISMATCH` en cas de
  discordance, `07` si le colis est inconnu), et rejouer le même `(parceldetailid,
  snapshotevent, snapshotsequence)` est **idempotent** (une clé unique empêche les doublons).

- **Les images d'instantanés se servent uniquement via un lien signé.**
  `/parcel/snapshot/image/` n'accepte plus que le lien signé HMAC et expirant
  (`?snapshotid=…&expires=…&sig=…`, expiration réduite à **30 jours**) ; la récupération par
  `apikey`/POST a été retirée, donc une clé d'application ne peut plus énumérer les preuves par
  identifiant, et le schéma `SnapshotFetch` devenu inutile a été supprimé. Les erreurs sont
  renvoyées en `application/json`.
- **Ajout de `/business/parcels/snapshots/`** — une entreprise liste les instantanés de **ses
  propres** colis avec sa **clé publique** (contrôle de propriété), avec les mêmes
  `snapshoturl` signées.
- Le secret de signature des instantanés a été **renouvelé**.
- **Durcissement de la clé publique d'entreprise :** les codes d'ouverture de casier
  (`dropcode`/`collectcode`) sont désormais masqués en `"****"` aussi sur
  `/business/parcels/info/` et `/business/parcels/info/all/` (ils l'étaient déjà sur les cinq
  listes). Les vrais codes ne reviennent que sous la **clé secrète**. La clé publique reste
  réservée au côté serveur.
- **`/core/parcels/search/`** (clé d'application) ne renvoie plus les coordonnées
  destinataire/expéditeur — elles sont masquées ; seuls les champs de suivi sont renvoyés.
- **Les lectures client exigent désormais `sessiontoken` :** `/customer/parcels/*` (et lectures
  associées) n'acceptent plus un `customerid` seul ; un jeton absent/invalide renvoie
  `98 Authentication Failed`. Cela ferme la faille « n'importe qui avec un identifiant client
  (non secret) peut lire codes/OTP/données personnelles ».
- **Corrections `x-readonly` :** `/business/pendingdropoffs/` et `/parcel/snapshots/` sont des
  **lectures** (ce sont des listes) et `/kiosk/ping/` est une **écriture** (il enregistre le
  ping). Ils sont désormais triés dans la bonne barre latérale, et la console interactive n'est
  activée que là où c'est sûr.
- **Variation de forme `boxes` / `fees` documentée** comme stable et intentionnelle : `boxes`
  est un tableau sur les listes de boîtes mais une chaîne (nombre) sur `/business/dashboard/` ;
  `fees` est un objet sur `/core/fees/compute/`, un tableau sur les autres points
  `/core/fees/*`, et une chaîne sur `/core/sizes/fees/` et `/pay/verify/`. Aucun renommage.

##### Vide vs. erreur, et l'enveloppe


- **Vide ou erreur :** chaque point d'accès de **liste** renvoie désormais `00` avec un tableau
  vide (`[]`) lorsque la requête est valide et le résultat vide ; les points de **détail**
  renvoient `07` (introuvable) pour une ressource absente. `99` est réservé à un échec
  inattendu.
- **Nouvelles significations** pour `05`–`11` (voir *Réponses et erreurs*) : `04` champ
  manquant, `05` valeur invalide, `06` valeur non autorisée, `07` introuvable, `08` conflit,
  `09` refus métier, `10` solde insuffisant, `11` réservé.
- **Chaque réponse porte désormais `errorcode`, `errorfield` et `retryable`** — un identifiant
  stable et indépendant de la langue, le champ concerné, et si une nouvelle tentative peut
  aider.
- Les refus métier ne sont plus `99` : « Payment already used » → `09` +
  `errorcode PAYMENT_ALREADY_USED` ; aucun casier disponible → `09 LOCKER_NOT_AVAILABLE` ;
  solde insuffisant → `10 INSUFFICIENT_BALANCE` ; crédit entreprise → `09 CREDIT_ADMIN_ONLY`.
- Validation des écritures de portefeuille normalisée (`04` manquant, `05`/`06` invalide).

##### NIPOST supprimé


- **NIPOST supprimé** (type de demande 5 et ses procédures/tables/vues héritées) ; il n'opère
  pas en Côte d'Ivoire.
- `/customer/parcels/new/` n'accepte désormais que `requesttypeid` **1, 2 ou 3** (les autres
  sont refusés).
- `/business/parcels/create/` est documenté comme fixé au type de demande **6**.
- `/business/draft/parceltypes/` et `/business/draft/deliveryareas/` sont **obsolètes** ;
  utilisez `/core/requesttypes/list/` et `/core/deliveryareas/list/`.
- Les libellés des types de demande sont servis sans espaces superflus (plus de CRLF).

##### Écritures portefeuille, frais et expiration des réservations


- Écritures de portefeuille : `createdby` est désormais **facultatif** (`SYS_Users.UserID`
  numérique ; défaut : utilisateur principal de l'entreprise) ; `wallettransactiontypeid` et
  `walletfundmodeid` sont validés avec des erreurs de champ claires ; **Credit réservé à
  l'admin** sur `/business/wallettransaction/new/`.
- Ajout de `/business/users/list/` (utilisateurs du personnel, pour découvrir `createdby`).
- `/parcel/snapshots/` est désormais trié par `DateCreated` puis `SnapshotSequence`
  (séquence 1 avant 2 au sein d'un événement) ; `snapshotevent`/`snapshotsequence` documentés
  sur la page des listes de référence.
- Barème des frais de réservation (appless) publié par taille, en vigueur le **23 septembre
  2026** : Petit 500, Moyen 750, Grand 1250, XGrand 2000 (remplace le barème 250/600/1000).
  Les types de demande **4 et 6** le renvoient tous deux ; `/core/fees/compute/` et
  `/core/sizes/fees/` ne renvoient plus d'erreur pour le type 4.
- Le refus pour solde insuffisant de `/business/parcels/create/` porte désormais
  `errorcode: "INSUFFICIENT_BALANCE"`.
- Les colis créés en attente de dépôt expirent désormais après **72 h** (configurable) ;
  l'échéance est renvoyée dans `expiresat` sur `/business/parcels/create/` et
  `/customer/parcels/new/`. Un balayage d'expiration les passe au statut de colis **8
  (Reservation expired)**, libère le casier et perd les frais ; l'annulation avant l'échéance
  rembourse toujours.

##### Vocabulaires fermés publiés


- Le vocabulaire des statuts de colis inclut désormais **7 — Dispatch collected parcel from
  locker** ; `parcelstatus` sur les réponses de colis n'est jamais vide (repli sur
  `"Status <id>"`).
- Ajout de `/core/lockerstatuses/list/` (1 Vacant, 2 Reserved, 3 Occupied).
- `transactionstatus` documenté comme vocabulaire fermé (`initialized` + les 8 statuts Paystack)
  avec valeurs terminales/non terminales et consignes de sondage.
- `transactions[].type` déclaré `Credit`/`Debit` (ensemble complet).
- Nouvelle page **Listes de référence** énumérant chaque vocabulaire fermé.

### 2026-09-24


- Prise en charge de `Idempotency-Key` sur les points de création.
- `POST /customer/login/` renvoie désormais un `sessiontoken` révocable ; les points de lecture
  `customer` l'acceptent à la place de `customerid`.
- Les résultats vides renvoient désormais `00` avec `[]` (ni `99` ni `null`) sur les listes de
  colis, de transactions et de cartes.
- `page`/`pagesize`/`total` facultatifs ajoutés aux listes de colis et de transactions.
- Ajout de `/core/parcelstatuses/list/`, `/core/wallettransactiontypes/list/`,
  `/core/walletfundmodes/list/`, `/core/billingtypes/list/`, `/business/parcels/search/`,
  `/customer/parcels/cancel/`.
- `boxid` renvoyé sur les réponses de colis ; `lockers[]` et date/réseau/en ligne de la boîte
  ajoutés à `/core/boxes/info/` ; `lockersizes` (minuscule) ajouté à côté de `lockerSizes`.
- Les écritures `business` (`cancel`, `retrieve`, `wallettransaction/new`) exigent désormais la
  clé secrète ; `/admin/*` exige une clé d'administration dédiée.
