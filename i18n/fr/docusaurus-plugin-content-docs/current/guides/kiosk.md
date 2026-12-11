---
id: kiosk
title: Flux kiosque et casier
sidebar_position: 3
---

# Flux kiosque et casier

L'appareil casier utilise les points `kiosk` avec la **clé d'application**.

## Mise en service d'une machine

- `POST /kiosk/setup/` — `{ apikey, boxcode }` ; renvoie la fiche complète de la boîte. À
  appeler une fois pour établir l'identité d'une machine à partir de son code de boîte. C'est
  une **écriture**.
- `POST /kiosk/ping/` — `{ apikey, boxid }` ; battement de cœur. Renvoie seulement
  `statuscode`/`statusmessage` ; le serveur enregistre l'heure de dernière activité (visible
  sur la boîte via `datelastping`).

## Provisionnement et rotation de clé

- Un nouveau kiosque est provisionné une fois avec un code à usage unique. La même APK peut servir
  sur toutes les boîtes ; la clé est délivrée par boîte.
- Dans la console, un Super Administrateur ouvre **Box provisioning**, sélectionne la boîte et
  génère un code. Le code expire après **24 heures** et ne peut servir **qu'une fois**.
- Sur le kiosque, ouvrez l'écran de provisionnement et saisissez le code de la boîte et le code à
  usage unique. La réponse renvoie la nouvelle clé propre à la boîte **une seule fois** ; stockez-la
  sur l'appareil.
- L'ancienne clé cesse immédiatement de fonctionner. Si le kiosque ne reçoit pas la réponse,
  générez un nouveau code et réessayez ; le premier code ne peut pas être réutilisé.
- La rotation manuelle d'une clé liée à une boîte dans **Applications** est désactivée. Utilisez
  **Box provisioning** pour que le kiosque reçoive la nouvelle clé.

## Configuration de la boîte

- `POST /kiosk/config/` — `{ apikey }` ; renvoie la configuration de la boîte liée à la clé. La clé
  doit être **liée à une boîte** : une clé réseau renvoie `12` et une clé invalide `98`.
- La réponse contient `boxid`, `boxcode`, `heartbeatseconds`, `configrefreshseconds`,
  `paymentchannels`, `brandname`, `configversion` et les réglages caméra propres à la boîte.
- `cameraenabled` reste `"False"` tant que la caméra n'est pas installée et configurée pour cette
  boîte. La réponse peut contenir le mot de passe caméra ; **ne la journalisez pas**.
- Appliquez les valeurs de battement de cœur, de rafraîchissement et de caméra après chaque
  rafraîchissement ; le kiosque conserve les dernières valeurs et continue avec elles si l'API est
  injoignable.

## Réservation appless (visiteurs sans application)

1. `POST /kiosk/parcel/appless/verify` — prend un **`sizename`** et renvoie **une** taille/frais
   /colis pour cette taille. Pour un menu complet, combinez `/core/fees/appless/` (prix par
   taille) et `/core/boxes/availability/` (casiers libres par taille).
2. Collectez le paiement pour la durée choisie :
   - `POST /pay/initialize` avec **`flowtype: "appless"` au niveau supérieur** (pas dans
     `metadata`) et un objet `metadata` avec le contexte du casier. Les clés de contexte
     envoyées par l'application casier sont **`boxid`**, **`sizeid`** et **`boxlockernumber`** ;
     elles sont recommandées mais **facultatives** — la réservation s'achève à partir de
     `paymentreference`, pas de `metadata` (le serveur ajoute lui-même `applicationid` et
     `flow`). Envoyer un **`phone`** fait envoyer le lien de paiement par SMS.
   - Affichez `authorizationurl` en QR ; le client paie.
   - Sondez `POST /pay/status` jusqu'à `transactionstatus == "success"`.
3. `POST /kiosk/parcel/appless/reserve` avec le corps complet : **`apikey`**, **`boxid`**,
   **`sizeid`**, **`amount`** (doit correspondre au paiement), **`boxlockernumber`**,
   **`senderphone`**, **`recipientphone`** et **`paymentreference`**. `senderemail` /
   `recipientemail` sont **facultatifs** — envoyez-les si le client souhaite une confirmation
   par email.

### La réservation est adossée à un paiement

`appless/reserve` valide `paymentreference` :

- le paiement existe et `Status = success`,
- il appartient à l'application appelante,
- le montant correspond,
- puis il le **consomme** de façon atomique.

Une référence ne peut financer **qu'une seule** réservation. Les rejeux sont rejetés
(`"Payment already used"`).

## Dépôt / retrait

- `POST /kiosk/parcel/drop/` — déposer un colis. Corps : `{ apikey, boxid, unlockcode }`, où
  `unlockcode` est le **`dropcode`** du colis.
- `POST /kiosk/parcel/collect/` — retirer un colis. Même corps ; `unlockcode` est le
  **`collectcode`** du colis.

Les codes sont renvoyés par les points de colis sous `dropcode` / `collectcode` ; les points
kiosque les lisent sous le nom unique `unlockcode`.

Pour un **colis entreprise**, l'entreprise reçoit le **code de dépôt** à la réservation (réponse
et tableau de bord) et dépose avec celui-ci, tandis que le **destinataire** n'est notifié — SMS,
e-mail et WhatsApp, avec le code de retrait — qu'au dépôt du colis dans la boîte.

## Instantanés

- `POST /kiosk/parcel/snapshot/` — téléverser une image de preuve de livraison. Champs clés :
  - `snapshotevent` — **`dropoff`** (au dépôt) ou **`pickup`** (au retrait).
  - `snapshotsequence` — **`1`** quand le casier est déverrouillé, **`2`** après fermeture.
  - `image` — la charge de l'image ; fournissez le type média produit par votre caméra.
  - plusieurs identifiants de colis sont acceptés ; `parceldetailid` fait foi.
- `POST /parcel/snapshots/` — lister les instantanés d'un colis (`snapshoturl` par instantané).
- `GET /parcel/snapshot/image/` — récupérer une image uniquement avec un lien signé
  (`?snapshotid=..&expires=..&sig=..`). Il n'y a pas de récupération par `apikey`.
