# Guide développeur `$Hsm.execute` : les 17 opérations HSM (payShield 10K)

**Créé le :** 2026-12-12
**Dernière mise à jour :** 2026-12-15
**Version :** v4 — remplace la v3 (2026-12-14). La v4 applique le retour de sec sur le runtime 2.11.0 (2026-12-15) : `BU` sous LMK Key Block avec le type réservé `;FFF` (C1), raison `INVALID_BODY` et champ `invalidField` pour un `body` refusé (C2), connexion fermée par le HSM remplacée avant l'envoi (C3), `$Hsm.keyBlockHeader`, `$Hsm.rebind`, `$Hsm.watch` et `$Hsm.status` (C4), `hsmResult` nommé pour les codes `15`, `26`, `27`, `28`, `68` (C5). La v3 appliquait la relecture de sec du 2026-12-14 ([analyse et décisions](hsm-sec-review-analysis-v3-2026-12-14.md)).
**Statut :** décrit le code actuel de `payos` (`HsmBinding`, `HsmExecutionGateway`) et de `payos-hsm-payshield` (`PayShieldHsm`, `PayShieldMessageCodec`). Les noms et les champs suivent le contrat de sec `hsm-functions-for-sec.md` v1 (2026-12-10, brouillon, pas encore approuvé par l'architecte de sec). Les messages payShield viennent du manuel *payShield 10K Core Host Commands* (PUGD0537-007 v1.4a) et des trames acceptées par le HSM de test du client. **Rien n'a encore été testé sur un vrai payShield.**

Ce guide s'adresse au développeur qui écrit un script PayOS (application `sec-tenant-api` ou `sec-platform-api`) et qui appelle le HSM. Pour chaque opération, il donne l'appel `$Hsm.execute(...)` complet, les champs du `body` avec leur format exact, les `bindings` à fournir, la réponse, et le message payShield que le driver envoie. Le détail des champs payShield est dans [hsm-payshield-fields-v5-2026-12-15.md](hsm-payshield-fields-v5-2026-12-15.md).

## 1. Principe

Le script envoie un **nom de commande neutre** (`generate-key`, `verify-mac`...) et des **champs nommés** (`keyType: 'BDK'`, `ksn`, `data`...). Il n'envoie jamais un code payShield (`A0`, `609`, `U`...). Le driver configuré (`hsm-service.configuration.type` = `payshield`) traduit la demande en commande payShield, l'envoie, puis traduit la réponse en champs nommés. Changer de marque de HSM ne change donc que le jar du driver, pas les scripts.

`$Hsm.execute` est synchrone : il rend la réponse quand le HSM a répondu, quand le délai est écoulé, ou tout de suite si la demande est refusée avant l'envoi. Une erreur HSM est **rendue dans la réponse, jamais levée**.

## 2. Configuration côté serveur (rappel)

Le script ne voit pas cette configuration, mais elle conditionne ce qu'il peut envoyer.

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "payshield",
      "allowedApps": ["sec-tenant-api", "sec-platform-api"],
      "parameters": {
        "tls": {
          "clientCertificate": "/opt/payos/hsm/client-cert.pem",
          "clientKey": "/opt/payos/hsm/client-key.pem",
          "trustStore": "/opt/payos/hsm/truststore.jks",
          "trustStorePassword": "${file:/run/secrets/hsm_truststore_password}"
        },
        "connections": {
          "hsm-1-main": { "host": "10.0.0.21", "port": 1501 }
        },
        "lmks": {
          "lmk-1": { "scheme": "VARIANT", "id": "00" },
          "lmk-2": { "scheme": "KEY_BLOCK", "id": "01" }
        },
        "defaultLmk": "lmk-1",
        "headerLength": 4,
        "connectTimeoutMs": 2000,
        "maxConnectionsPerHost": 8
      }
    }
  }
}
```

| Paramètre | Effet pour le script |
|---|---|
| `allowedApps` | Seules ces applications peuvent appeler `$Hsm`. Les autres reçoivent l'exception `HsmAccessDeniedException` |
| `tls` | Certificats de la connexion TLS au HSM. `"tls": { "enabled": false }` passe en TCP simple, **pour un HSM de test seulement** (le HSM de test du client n'a pas TLS sur ses ports hôte) : le serveur écrit alors un avertissement au démarrage et à chaque connexion. Jamais en production |
| `connections` | Les clés de cette table sont les valeurs possibles de `target.connectionReference`. Une valeur inconnue donne `NOT_SUBMITTED` / `CONNECTION` |
| `lmks` | Obligatoire. Les LMK du HSM ; les clés de cette table sont les valeurs possibles de `target.lmkContextId`. `scheme` : `VARIANT` ou `KEY_BLOCK`. `id` : identifiant de LMK payShield sur 2 chiffres (`00` à `19`), facultatif ; sans lui, le HSM prend son LMK par défaut. Un payShield peut porter jusqu'à 20 LMK, Variant et Key Block mélangés. Un `lmkContextId` absent de la table donne `NOT_SUBMITTED` / `UNMAPPED_COMMAND` |
| `defaultLmk` | Facultatif. L'entrée de `lmks` utilisée quand `target` n'a pas de `lmkContextId`. Sans lui, une table d'une seule entrée sert de défaut ; avec plusieurs entrées, chaque appel doit donner son `lmkContextId` |
| `headerLength` | Longueur de l'en-tête payShield, rempli avec les premiers caractères de `requestRef` |
| `connectTimeoutMs` | Délai utilisé quand l'appel n'a pas de `deadlineMs` |

## 3. L'appel

### 3.1 Forme générale

```js
const TARGET = {
    hsmId: 'hsm-1',
    connectionReference: 'hsm-1-main',
    connectionLimit: 4,
    parallelLimit: 8,
    lmkContextId: 'lmk-1'
};

const result = $Hsm.execute({
    command: 'generate-mac',                               // un des 17 noms (section 5)
    body: { /* champs de la commande */ },
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'pos-000123',
    requestInstanceId: '5b0c6c1e-6f0e-4b52-9c55-0d8f2a1f7a11',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ /* ... */ ], sign: [ /* ... */ ] }
});
```

### 3.2 Les arguments

| Argument | Type | Obligatoire | Sens |
|---|---|---|---|
| `command` | texte | oui | Un des 17 noms de la section 5. Un autre nom : rien n'est envoyé, réponse `NOT_SUBMITTED` / `UNMAPPED_COMMAND` |
| `body` | objet | oui | Les champs de la commande (section 5), et eux seuls : un champ que la commande ne connaît pas est refusé (`NOT_SUBMITTED` / `INVALID_BODY`, `invalidField` donne son nom). `{}` pour `diagnostics` et `command-support` |
| `target` | objet | oui | Le HSM à utiliser (tableau suivant) |
| `deadlineMs` | nombre | conseillé | Temps restant, en millisecondes, pour obtenir la réponse. Absent : `connectTimeoutMs` de la configuration. `0` ou moins : rien n'est envoyé, réponse `NOT_SUBMITTED` / `DEADLINE` |
| `requestRef` | texte | oui | Référence de la demande métier (par exemple la référence de la transaction). Une nouvelle demande (autre `requestInstanceId`) avec la même référence est refusée : `DUPLICATE` |
| `requestInstanceId` | UUID | oui | Identifie une demande. Même valeur pour toutes ses tentatives et toutes ses commandes |
| `commandIndex` | nombre | non (défaut 1) | Position de la commande dans la demande, à partir de 1 |
| `attempt` | nombre | non (défaut 1) | Numéro de tentative, à partir de 1. Le même `requestInstanceId` + `commandIndex` + `attempt` déjà envoyé est refusé (`DUPLICATE`) : un renvoi doit être un choix explicite, avec `attempt` + 1 |
| `bindings` | objet | oui dès qu'une clé est envoyée ou créée | Protection des clés stockées (section 4). Absent ou `null` : aucune entrée, donc `BINDING_MISMATCH` pour toute commande qui envoie une clé |

| Champ de `target` | Sens |
|---|---|
| `hsmId` | Nom du HSM, rendu dans la réponse et utilisé dans les logs |
| `connectionReference` | Clé d'une entrée de `parameters.connections` (hôte et port) |
| `connectionLimit` | Nombre maximal de connexions vers ce HSM (contrat sec ; le driver actuel utilise `maxConnectionsPerHost`) |
| `parallelLimit` | Nombre maximal de commandes en parallèle (contrat sec ; pas encore utilisé par le driver) |
| `lmkContextId` | Le LMK de cet appel, une clé de `parameters.lmks`. **C'est lui qui décide Variant ou Key Block** : `generate-key` crée la clé dans le schéma de ce LMK, et toute clé sous LMK du `body` doit avoir le préfixe de ce schéma (`S` pour Key Block, `U`/`T`/`Z`/`X`/`Y` ou hexa sans préfixe pour Variant), sinon `NOT_SUBMITTED` / `INVALID_BODY` sans envoi. Les entrées de `bindings` portent le LMK de leur clé ; c'est le même, sauf pour `reprotect-key` (section 5.8) |

### 3.3 La réponse

```js
{
    submissionOutcome: 'RESPONSE_RECEIVED',   // NOT_SUBMITTED | RESPONSE_RECEIVED | UNCERTAIN
    notSubmittedReason: null,                 // si NOT_SUBMITTED : CONNECTION | CAPACITY | DEADLINE | DUPLICATE | BINDING_MISMATCH | UNMAPPED_COMMAND | INVALID_BODY | CLOSING
    invalidField: null,                       // si INVALID_BODY : le nom du champ refusé (jamais sa valeur) ; null sinon
    hsmResult: 'SUCCESS',                     // SUCCESS | MAC_INVALID | PIN_BLOCK_INVALID | PADDING_INVALID | INPUT_DATA_INVALID | KEY_SCHEME_INVALID | KEY_LENGTH_INCOMPATIBLE | KEY_TYPE_INVALID | COMMAND_DISABLED | UNKNOWN ; null si pas de réponse du HSM
    hsmErrorCode: '00',                       // code brut du HSM, pour les logs et les statistiques seulement
    response: { mac: '1A2B3C4D5E6F7081' },    // champs nommés de la commande ; null si hsmResult n'est pas SUCCESS
    hsmId: 'hsm-1',
    durationMs: 12,
    journalRef: 'e3c1...',                    // référence du journal (aujourd'hui une ligne de log HSM_JOURNAL)
    tags: null                                // une entrée signée par clé créée (section 4) ; null si rien n'est signé
}
```

| `submissionOutcome` | Ce qui s'est passé | Que faire |
|---|---|---|
| `NOT_SUBMITTED` | Rien n'a été envoyé au HSM. `notSubmittedReason` donne la raison | On peut réessayer : même `requestRef`, même `requestInstanceId`, `attempt` + 1. Pour `BINDING_MISMATCH`, `UNMAPPED_COMMAND` et `INVALID_BODY`, réessayer ne sert à rien : la demande est fausse |
| `RESPONSE_RECEIVED` | Le HSM a répondu. Regarder `hsmResult` | `SUCCESS` : lire `response`. Autre valeur : la commande a été traitée et refusée par le HSM |
| `UNCERTAIN` | La commande a été écrite en entier vers le HSM, sans réponse à temps | Considérer que la commande a **peut-être été faite**. Ne pas la renvoyer à l'aveugle pour un paiement |

| `hsmResult` | Sens |
|---|---|
| `SUCCESS` | Code HSM `00`, et lui seul |
| `MAC_INVALID` | `verify-mac` seulement : code HSM `01`, le MAC est faux |
| `PIN_BLOCK_INVALID` | `translate-pin-dukpt` et `translate-pin-zpk` : code HSM `20`, le PIN block ne contient pas de valeurs valides |
| `PADDING_INVALID` | Jamais produit par le driver : c'est le script qui le produit, s'il trouve un bourrage faux dans `decryptedData` (5.12) |
| `INPUT_DATA_INVALID` | Code HSM `15`, toutes commandes : donnée d'entrée invalide (format, caractères, longueur) |
| `KEY_SCHEME_INVALID` | Code HSM `26`, toutes commandes : schéma de clé invalide |
| `KEY_LENGTH_INCOMPATIBLE` | Code HSM `27`, toutes commandes : longueur de clé incompatible |
| `KEY_TYPE_INVALID` | Code HSM `28`, toutes commandes : type de clé invalide |
| `COMMAND_DISABLED` | Code HSM `68`, toutes commandes : commande désactivée dans la configuration du HSM |
| `UNKNOWN` | Tout autre code HSM (voir `hsmErrorCode`), ou réponse illisible (`hsmErrorCode` = `null`). Le code `01` d'`import-key` et d'`import-transport-key` (erreur de parité sur la clé reçue) en fait partie : c'est un signal à remonter, la clé n'est pas rendue |

`response` vaut `null` dès que `hsmResult` n'est pas `SUCCESS` (et quand rien n'a été envoyé ou reçu) : tester `null`, jamais un objet vide.

### 3.4 Les exceptions

Deux cas seulement lèvent une exception au lieu de rendre une réponse :

| Exception | Cause |
|---|---|
| `HsmAccessDeniedException` | L'application du script n'est pas dans `allowedApps` |
| `IllegalStateException("HSM is not initialized")` | Aucun `hsm-service` n'est configuré ou activé |

Un champ manquant, mal formé, inconnu ou refusé par une règle ne lève pas d'exception : la réponse est `NOT_SUBMITTED` / `INVALID_BODY`, et `invalidField` donne le nom du champ (par exemple `exportFormat`, `pan`, `components[0]`), jamais sa valeur. Ce champ est celui qui enfreint la règle, pas toujours celui que le script a changé : `sourceFormat` `ISO_0` sans `pan` donne `invalidField` = `pan`. La ligne de log du serveur donne en plus la règle. `UNMAPPED_COMMAND` reste réservé à un nom de commande inconnu et à un `target.lmkContextId` absent de `lmks`.

`$Hsm.keyBlockHeader` lève une exception si la valeur n'est pas un key block (section 3.7).

### 3.5 Modèle de traitement conseillé

```js
function hsm(command, body, bindings, ctx) {
    const r = $Hsm.execute({
        command, body, bindings,
        target: TARGET,
        deadlineMs: ctx.deadlineMs,
        requestRef: ctx.requestRef,
        requestInstanceId: ctx.requestInstanceId,
        commandIndex: ctx.commandIndex,
        attempt: ctx.attempt
    });
    if (r.submissionOutcome === 'NOT_SUBMITTED') {
        // Réessayer avec attempt + 1 (et un nouveau délai pour DEADLINE).
        return { ok: false, retryable: !['BINDING_MISMATCH', 'UNMAPPED_COMMAND', 'INVALID_BODY', 'DUPLICATE'].includes(r.notSubmittedReason), r };
    }
    if (r.submissionOutcome === 'UNCERTAIN') {
        return { ok: false, uncertain: true, r };           // peut-être fait : ne pas renvoyer à l'aveugle
    }
    return { ok: r.hsmResult === 'SUCCESS', r };            // r.hsmResult = MAC_INVALID, UNKNOWN...
}
```

Ne jamais écrire dans un log une clé, un PIN block, un numéro de carte, une donnée déchiffrée ou un message HSM complet. Logger seulement `command`, `submissionOutcome`, `notSubmittedReason`, `invalidField`, `hsmResult`, `hsmErrorCode`, `hsmId`, `durationMs` et `journalRef`.

### 3.6 `$Hsm.bindingKeyVersion()`

Rend la version de la clé de signature des tags que le runtime utilise pour signer les nouvelles clés, sans appeler le HSM : `{ bindingKeyVersion: 'hsm-binding-v1' }`. Sert au contrôle d'installation de sec (vérifier que le runtime signe avec la version attendue). Même contrôle d'accès que `execute` (`allowedApps`).

```js
const { bindingKeyVersion } = $Hsm.bindingKeyVersion();
```

Les fonctions des sections 3.6 à 3.9 suivent le document de sec `hsm-runtime-missing-functions.md`. Leurs arguments et leurs champs détaillés sont dans `hsm-functions-for-sec.md`, que nous n'avons pas : les choix faits ici sont à confirmer avec sec.

### 3.7 `$Hsm.keyBlockHeader(protectedValue)`

Lit le type et l'algorithme d'une clé dans l'en-tête en clair de son key block, sans appeler le HSM. Accepte un key block Thales (`S…`) ou TR-31 (`R…`).

```js
const { keyType, algorithmFamily } = $Hsm.keyBlockHeader(storedKey.protectedValue);
// { keyType: 'ZPK', algorithmFamily: 'TDES' }
```

| Champ | Valeurs |
|---|---|
| `keyType` | `BDK` (usage `41` ou `B0`), `ZPK` (`P0`), `ZMK` (`K0`) ; `null` pour un autre usage |
| `algorithmFamily` | `TDES`, `DES`, `AES`, `HMAC`, `RSA` |

Une clé Variant (`U…`, `T…`, `Z…`, hexa sans préfixe) n'a pas d'en-tête : la fonction lève une exception (`protectedValue is not a key block`).

### 3.8 `$Hsm.rebind(entry)`

Signe à nouveau une entrée `bindings` avec la version courante de la clé de binding (par exemple après un passage de `hsm-binding-v1` à `hsm-binding-v2`), sans appeler le HSM. `entry` est une entrée `verify` complète, telle qu'elle est stockée (section 4).

```js
const r = $Hsm.rebind(storedKey.binding);
// { tag: '<64 hexa>', bindingKeyVersion: 'hsm-binding-v2', refusedReason: null }
if (r.refusedReason === null) {
    storedKey.binding.tag = r.tag;
    storedKey.binding.bindingKeyVersion = r.bindingKeyVersion;
}
```

| `refusedReason` | Cas | `tag`, `bindingKeyVersion` |
|---|---|---|
| `null` | Le tag de l'entrée est valide sous la version qu'il porte : l'entrée est signée sous la version courante | Le nouveau tag et la version courante |
| `INCOMPLETE_ENTRY` | `protectedValueDigest`, `tag` ou `bindingKeyVersion` manque | `null` |
| `BINDING_MISMATCH` | Le tag ne correspond pas à l'entrée (un champ a changé, ou la version citée n'existe pas) | `null` |

Le runtime vérifie l'ancien tag avant de signer : `rebind` ne peut pas servir à faire signer une entrée modifiée. Chaque appel est audité (`HSM_REBIND` : `keyReference`, versions de départ et d'arrivée, `refusedReason`), sans tag.

### 3.9 `$Hsm.watch(targets, cycle)` et `$Hsm.status(target)`

`watch` donne la liste des HSM à surveiller ; le runtime appelle `checkHealth` sur chacun toutes les `cycle` millisecondes, en tâche de fond. `status` rend tout de suite le dernier état connu, sans appeler le HSM.

```js
$Hsm.watch([ TARGET_HSM_1, TARGET_HSM_2 ], 5000);   // { accepted: 2 }
const s = $Hsm.status(TARGET_HSM_1);
// { hsmId: 'hsm-1', local: { state: 'HEALTHY', lastCheck: '2026-12-15T09:46:17.897Z' }, nodes: [] }
```

| Point | Comportement |
|---|---|
| `targets` | Les mêmes objets `target` que pour `execute`. Un `target` sans `hsmId` ou sans `connectionReference` n'est pas accepté |
| `cycle` | En millisecondes ; `5000` par défaut, `1000` au minimum (en dessous : exception) |
| `accepted` | Le nombre de `targets` acceptés |
| Appels successifs | Chaque `watch` remplace la liste précédente du tenant ; `watch([])` arrête la surveillance |
| `state` | `HEALTHY`, `DEGRADED`, `UNREACHABLE` ou `UNKNOWN`. `UNKNOWN` et `lastCheck` = `null` avant le premier contrôle, ou pour un HSM qui n'a pas été donné à `watch` |
| `lastCheck` | Date du dernier contrôle, ISO 8601 en UTC |
| `nodes` | Toujours `[]` pour l'instant : chaque serveur runtime surveille les HSM lui-même et ne connaît que son propre état (`local`). Partager l'état des autres serveurs demande un stockage commun |
| Portée | Par tenant, en mémoire du serveur : un redémarrage efface la liste, il faut rappeler `watch` |

## 4. `bindings` : la protection des clés stockées

Chaque clé que sec garde en base porte un **tag** (HMAC-SHA256 calculé par le runtime). Avant d'envoyer une clé au HSM, `$Hsm` vérifie son tag : cela prouve que la valeur n'a pas été changée en base. Quand le HSM crée une clé, `$Hsm` la signe et rend son tag, que sec stocke avec la clé.

| Liste | Quand | Champs d'une entrée |
|---|---|---|
| `verify` | Une entrée par clé envoyée au HSM, **dans n'importe quel ordre** : chaque entrée est rapprochée de son champ du `body` par `protectedValueDigest` | `keyReference`, `keyVersionReference`, `environment`, `usage`, `lmkContextId`, `protectedValueDigest`, `tag`, `bindingKeyVersion` |
| `sign` | Une entrée pour la clé à signer | `keyReference`, `keyVersionReference`, `environment`, `usage`, `lmkContextId` |

```js
// Une clé stockée par sec (exemple de forme ; les valeurs viennent de la base de sec).
const storedBdk = {
    protectedValue: '<BDK sous LMK, telle que le HSM l\'a écrite>',
    keyReference: 'bdk-acquirer-1',
    keyVersionReference: 'v1',
    environment: 'PROD',
    usage: 'BDK',
    lmkContextId: 'lmk-1',
    protectedValueDigest: '<SHA-256 de protectedValue, hexa minuscule>',
    tag: '<tag rendu par $Hsm à la création>',
    bindingKeyVersion: 'hsm-binding-v1'
};

function verifyEntry(k) {
    return {
        keyReference: k.keyReference, keyVersionReference: k.keyVersionReference,
        environment: k.environment, usage: k.usage, lmkContextId: k.lmkContextId,
        protectedValueDigest: k.protectedValueDigest, tag: k.tag, bindingKeyVersion: k.bindingKeyVersion
    };
}

// lmkContextId : le LMK sous lequel la nouvelle clé est créée (celui de target, par défaut).
function signEntry(keyReference, keyVersionReference, usage, lmkContextId = TARGET.lmkContextId) {
    return { keyReference, keyVersionReference, environment: 'PROD', usage, lmkContextId };
}
```

| Commande | `verify` (champs couverts, ordre libre) | `sign` |
|---|---|---|
| `diagnostics`, `command-support` | aucune | aucune |
| `verify-mac`, `generate-mac`, `decrypt-data`, `calculate-kcv`, `check-health-key` | `keyUnderLmk` | aucune |
| `translate-pin-dukpt`, `translate-pin-zpk` | `keyUnderLmk` et `destinationKeyUnderLmk` | aucune |
| `export-key` | `keyUnderLmk` et `zmkUnderLmk` | aucune |
| `derive-export-terminal-key` | `bdkUnderLmk` et `zmkUnderLmk` | aucune |
| `generate-key`, `form-key` | aucune | 1 : la clé rendue par le HSM |
| `register-kcv` | aucune | 1 : la clé envoyée dans `body.keyUnderLmk` |
| `import-key` | `zmkUnderLmk` | 1 : la clé rendue par le HSM |
| `import-transport-key` | `zmkUnderLmk` | 1 : la ZMK rendue par le HSM |
| `reprotect-key` | `keyUnderLmk` | 1 : la clé rendue par le HSM |

Règles :

- Le nombre d'entrées `verify` doit être **exactement** celui du tableau. Une entrée en trop ou en moins donne `BINDING_MISMATCH`, sans envoi.
- `protectedValueDigest` de chaque entrée doit être le SHA-256 (hexa minuscule) de la valeur d'un des champs couverts du `body`, et chaque champ n'est couvert qu'une fois : deux entrées pour la même clé donnent `BINDING_MISMATCH`.
- Le tag couvre aussi le tenant et l'application, que `$Hsm` lit dans le contexte de la requête, jamais dans les arguments.
- La signature n'a lieu que si `hsmResult` = `SUCCESS`. `result.tags` contient alors une entrée complète (avec `protectedValueDigest`, `tag` et `bindingKeyVersion`) à stocker avec la nouvelle clé. Sans signature, `tags` vaut `null`.

## 5. Les 17 opérations

### Formats communs

| Champ | Format |
|---|---|
| `keyUnderLmk`, `destinationKeyUnderLmk`, `zmkUnderLmk`, `bdkUnderLmk`, chaque élément de `components` | Clé sous LMK, **exactement comme le HSM l'a écrite**, avec son préfixe de schéma. Variant : `U` + 32 hexa, `T` + 48 hexa, `Z` + 16 hexa (`X`/`Y` acceptés), ou 16/32 hexa sans préfixe. Key block : `S` + en-tête de 16 caractères + reste du bloc (la longueur est lue dans les caractères 2 à 5 de l'en-tête). `R` (TR-31) et `V` sont acceptés en entrée |
| `keyUnderZmk` | Clé sous ZMK, exactement comme reçue (même règle de préfixe) |
| `ksn` | 20 hexa (contrat). Le driver accepte aussi 12 à 19 hexa avec `ksnDescriptor`, et 24 hexa (KSN AES) |
| `data`, `encryptedData` | Hexa ; deux chiffres = un octet ; nombre pair de chiffres. Majuscules ou minuscules |
| `mac` | 16 hexa (MAC de 8 octets) ; 8 hexa est refusé |
| `iv`, `pinBlock` | 16 ou 32 hexa |
| `sourceFormat`, `destinationFormat` | `ISO_0`, `ISO_1`, `ISO_3`, `ISO_4` |
| `keyType` | `BDK`, `ZPK`, `ZMK` |
| `algorithm` | `TDES_2KEY`, `TDES_3KEY`, `AES_128`, `AES_192`, `AES_256`. AES seulement sous LMK Key Block. Pour une BDK : `TDES_DUKPT_2009` (conseillé, préréglage TDES DUKPT 2009 de sec) ou `TDES_2KEY`, qui donnent la même BDK-2 ; pas de BDK AES. `TDES_DUKPT_2009` est refusé pour un autre type de clé |
| `exportFormat` (**extension driver**) | Sous LMK Key Block seulement : `TR31` (défaut, clé exportée en TR-31 `R`) ou `THALES` (key block Thales `S`). Refusé sous LMK Variant |
| `kcv` (réponse) | 6 hexa |

Les champs marqués **extension driver** ne sont pas dans le contrat de sec : le driver payShield les accepte pour couvrir un cas que le contrat ne couvre pas encore. Ils peuvent changer quand sec aura tranché. Tout autre champ absent des tableaux d'une commande est refusé.

Les exemples ci-dessous utilisent `TARGET`, `verifyEntry` et `signEntry` (sections 3 et 4). Les valeurs entre `<...>` sont à remplacer par des valeurs réelles.

---

### 5.1 `generate-key` — créer une clé

Le HSM génère une clé aléatoire et la rend chiffrée sous le LMK.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyType` | oui | `BDK`, `ZPK` ou `ZMK` |
| `algorithm` | oui | BDK : `TDES_DUKPT_2009` (ou `TDES_2KEY`). Autres : `TDES_2KEY`, `TDES_3KEY` ; `AES_128`/`AES_192`/`AES_256` seulement si `target.lmkContextId` désigne un LMK Key Block |

Bindings : `verify` aucune, `sign` 1.

```js
const r = $Hsm.execute({
    command: 'generate-key',
    body: { keyType: 'BDK', algorithm: 'TDES_DUKPT_2009' },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'keygen-bdk-acquirer-1',
    requestInstanceId: '0f6e2a4c-3b1d-4d7e-9a51-2c8b7e0d4f10',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [], sign: [ signEntry('bdk-acquirer-1', 'v1', 'BDK') ] }
});
// r.response = { keyUnderLmk: '<clé sous LMK>', kcv: '<6 hexa>' }
// r.tags[0]   = entrée signée à stocker avec la clé
```

| Réponse (`SUCCESS`) | Sens |
|---|---|
| `keyUnderLmk` | La nouvelle clé sous LMK, à stocker telle quelle |
| `kcv` | Valeur de contrôle (6 hexa) |

Message payShield (`A0` mode `0`) :

| LMK | `keyType` / `algorithm` | Envoyé après l'en-tête |
|---|---|---|
| Variant | `BDK` / `TDES_DUKPT_2009` | `A0` `0` `609` `U` (BDK-2, la trame validée par le client) |
| Variant | `ZPK` / `TDES_2KEY` | `A0` `0` `001` `U` |
| Variant | `ZMK` / `TDES_3KEY` | `A0` `0` `000` `T` |
| Key Block | `BDK` / `TDES_DUKPT_2009` | `A0` `0` `FFF` `S` `#` `41` `T2` `X` `00` `E` `00` (BDK-2) |
| Key Block | `ZPK` / `TDES_2KEY` | `A0` `0` `FFF` `S` `#` `P0` `T2` `B` `00` `E` `00` |

> **Type de BDK.** Une BDK est toujours une **BDK-2** (choix de sec : préréglage TDES DUKPT 2009) : `609` sous LMK Variant, usage `41` sous LMK Key Block. Pas de champ `bdkType`. Exportabilité `E` (exportable seulement dans un key block de confiance) pour toute clé générée.

---

### 5.2 `import-key` — importer une clé reçue sous ZMK

Une clé arrive chiffrée sous une ZMK (échange avec un partenaire). Le HSM la déchiffre et la rend chiffrée sous le LMK.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyType` | oui | `BDK`, `ZPK` ou `ZMK` : le type de la clé importée. Sous LMK Key Block, `ZMK` est refusé : une ZMK s'importe avec `import-transport-key` (5.2 bis) |
| `algorithm` | oui | Algorithme de la clé importée (`TDES_DUKPT_2009` ou `TDES_2KEY` pour une BDK) |
| `keyUnderZmk` | oui | La clé reçue, sous ZMK |
| `zmkUnderLmk` | oui | La ZMK, sous LMK |

Bindings : `verify` 1 (`zmkUnderLmk`), `sign` 1.

```js
const r = $Hsm.execute({
    command: 'import-key',
    body: {
        keyType: 'ZPK',
        algorithm: 'TDES_2KEY',
        keyUnderZmk: '<ZPK sous ZMK, reçue du partenaire>',
        zmkUnderLmk: storedZmk.protectedValue
    },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'import-zpk-partner-7',
    requestInstanceId: '7a3e9c10-52b4-4f0e-8e21-6d9c0b1a2f33',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedZmk) ], sign: [ signEntry('zpk-partner-7', 'v1', 'ZPK') ] }
});
// r.response = { keyUnderLmk: '<ZPK sous LMK>', kcv: '<6 hexa>' }
```

Comparer `r.response.kcv` avec le KCV donné par le partenaire avant de stocker la clé. Le code HSM `01` (erreur de parité sur la clé reçue) donne `hsmResult` = `UNKNOWN`, `hsmErrorCode` = `01` et `response` = `null` : la clé n'est pas rendue, l'erreur est à remonter.

Message payShield (`A6`) :

| LMK | Clé reçue | Envoyé après l'en-tête |
|---|---|---|
| Variant | toute forme | `A6` `<code type>` `<ZMK>` `<clé sous ZMK>` `U` (ou `T`) |
| Key Block | `U` / `T` (hors key block) | `A6` `FFF` `<ZMK>` `<clé sous ZMK>` `S` `#` `<usage>` `<mode d'usage>` `00` `N` `00`, par exemple `#P0B00N00` (ZPK) ou `#41X00N00` (BDK) : exportabilité `N`, non exportable |
| Key Block | BDK en TR-31 (`R…`) | `A6` `FFF` `<ZMK>` `<clé>` `S` `#4100` : usage modifié `41`, pour la garder en BDK-2 (TR-31 n'a qu'un usage `B0` pour toutes les BDK) |
| Key Block | autre key block (`S…`, `R…`) | `A6` `FFF` `<ZMK>` `<clé>` `S`, sans section `#` : l'en-tête reçu est gardé |

---

### 5.2 bis `import-transport-key` — importer une ZMK reçue sous une ZMK

Une ZMK (clé de transport) arrive chiffrée sous une autre ZMK déjà connue. Le HSM la rend sous le LMK. Sous LMK Key Block, c'est la seule façon d'importer une ZMK ; sous LMK Variant, elle marche aussi.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `algorithm` | oui | `TDES_2KEY` pour une ZMK reçue `U` + 32 hexa, `TDES_3KEY` pour `T` + 48 hexa |
| `keyUnderZmk` | oui | La ZMK reçue, sous ZMK : `U` + 32 hexa, `T` + 48 hexa, ou (sous LMK Key Block seulement) un key block `S…`/`R…`. Toute autre forme est refusée |
| `zmkUnderLmk` | oui | La ZMK déjà connue, sous LMK |

Pas de `keyType` (refusé) : la clé est une ZMK. Bindings : `verify` 1 (`zmkUnderLmk`), `sign` 1.

```js
const r = $Hsm.execute({
    command: 'import-transport-key',
    body: {
        algorithm: 'TDES_2KEY',
        keyUnderZmk: '<ZMK du partenaire, sous la ZMK de cérémonie>',
        zmkUnderLmk: storedCeremonyZmk.protectedValue
    },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'import-zmk-partner-7',
    requestInstanceId: '3b7e1f20-9c4d-4e8a-b1f2-6a0d9c3e7b21',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedCeremonyZmk) ], sign: [ signEntry('zmk-partner-7', 'v1', 'ZMK') ] }
});
// r.response = { keyUnderLmk: '<ZMK sous LMK>', kcv: '<6 hexa>' }
```

Comparer `r.response.kcv` avec le KCV du partenaire. Le code `01` (parité) donne `UNKNOWN`, comme pour `import-key`.

Message payShield (`BY`, manuel p. 65-67) : Key Block `BY` `<ZMK>` `<ZMK reçue>` `;` `0` `S` `1` [`%` `<id du LMK>`], suivi de `#K0B00N00` si la ZMK reçue est `U`/`T` (rien si c'est déjà un key block) ; Variant `BY` `<ZMK>` `<ZMK reçue>` `;` `0` `U` (ou `T`) `1`. Réponse `BZ` : la ZMK sous LMK et son KCV.

---

### 5.3 `form-key` — former une clé à partir de composants

Les composants (saisis en cérémonie de clés et déjà chiffrés sous le LMK) sont combinés par XOR dans le HSM.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyType` | oui | `BDK`, `ZPK` ou `ZMK` |
| `algorithm` | oui | Algorithme de la clé formée |
| `components` | oui | Liste de 2 à 9 composants, chacun sous LMK, avec son préfixe (`U...`, `S...`) |

Bindings : `verify` aucune, `sign` 1.

```js
const r = $Hsm.execute({
    command: 'form-key',
    body: {
        keyType: 'ZMK',
        algorithm: 'TDES_2KEY',
        components: [ '<composant 1 sous LMK>', '<composant 2 sous LMK>', '<composant 3 sous LMK>' ]
    },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'form-zmk-partner-7',
    requestInstanceId: '1c9d7e22-8a4f-4b6c-a0d3-5e7f9b2c1d44',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [], sign: [ signEntry('zmk-partner-7', 'v1', 'ZMK') ] }
});
// r.response = { keyUnderLmk: '<ZMK sous LMK>', kcv: '<6 hexa>' }
```

Message payShield (`A4`) : nombre de composants, puis le code du type et le schéma (Variant, par exemple `000` `U` pour une ZMK double) ou `FFF` `S` (key block), les composants tels quels, et `#0000` pour un key block. Le schéma (Variant ou Key Block) est celui du LMK de `target.lmkContextId` ; chaque composant doit être dans ce schéma.

---

### 5.4 `export-key` — exporter une clé sous ZMK

Le HSM rechiffre une clé du LMK vers une ZMK, pour l'envoyer à un partenaire.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La clé à exporter, sous LMK |
| `zmkUnderLmk` | oui | La ZMK, sous LMK |
| `keyType` | **extension driver** ; obligatoire si `keyUnderLmk` est une clé Variant | `BDK`, `ZPK` ou `ZMK`. Une clé Variant ne contient pas son type, le HSM en a besoin |
| `exportFormat` | **extension driver**, non ; LMK Key Block seulement | `TR31` (défaut) ou `THALES` |

Bindings : `verify` 2 (`keyUnderLmk` et `zmkUnderLmk`, ordre libre), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'export-key',
    body: {
        keyUnderLmk: storedZpk.protectedValue,
        zmkUnderLmk: storedZmk.protectedValue,
        keyType: 'ZPK'
    },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'export-zpk-partner-7',
    requestInstanceId: '9e2b4d61-0c7a-4e3f-b8d2-3a1f6c9e0b55',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedZpk), verifyEntry(storedZmk) ], sign: [] }
});
// r.response = { keyUnderZmk: '<ZPK sous ZMK, à envoyer>', kcv: '<6 hexa>' }
```

Sous LMK Key Block, `keyUnderZmk` est un bloc TR-31 (`R…`) par défaut : c'est le format standard qu'attend un partenaire, et le seul permis pour une clé exportable `E`. `exportFormat: 'THALES'` donne un key block Thales (`S…`).

Message payShield (`A8`) : key block `A8` `FFF` `<ZMK>` `<clé>` `R` (ou `S`) ; Variant `A8` `001` `<ZMK>` `<clé>` `U` (ou `T` pour une clé triple).

---

### 5.5 `calculate-kcv` — calculer la valeur de contrôle d'une clé

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La clé, sous LMK |
| `method` | non | `ZERO_BLOCK` pour une clé TDES, `CMAC` pour une clé AES ; l'autre valeur est refusée. Pas envoyé : le payShield choisit la méthode selon l'algorithme de la clé |
| `keyType` | **extension driver** ; obligatoire pour une clé Variant | `BDK`, `ZPK` ou `ZMK` |

Bindings : `verify` 1 (`keyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'calculate-kcv',
    body: { method: 'ZERO_BLOCK', keyUnderLmk: storedBdk.protectedValue, keyType: 'BDK' },
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'kcv-bdk-acquirer-1-20261212',
    requestInstanceId: '3f8a1b2c-4d5e-4f60-8a7b-9c0d1e2f3a66',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk) ], sign: [] }
});
// r.response = { kcv: '<6 hexa>' }
```

Message payShield (`BU`) : `BU` `FF` `<indicateur de longueur>` `<clé>` `;` `<type de clé>` `;00` `1`. L'indicateur vaut `F` pour un key block, `0`/`1`/`2` pour une clé Variant simple/double/triple. Le type de clé vaut `FFF` (réservé) pour un key block, et le code Variant à 3 chiffres (`609`, `001`, `000`) pour une clé Variant. Sans le `;FFF`, un payShield sous LMK Key Block lit `001` comme type de clé et répond `28` (vu par sec le 2026-12-15, manuel p. 460). Le `;001` demande un KCV de 6 chiffres : sans lui, sous LMK Key Block, le HSM rend 16 caractères dont les 10 premiers sont `0` (manuel p. 460).

---

### 5.6 `check-health-key` — vérifier qu'une clé fonctionne

Même opération que `calculate-kcv`, utilisée pour un contrôle de santé : le script compare le KCV rendu avec le KCV stocké.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La clé de contrôle, sous LMK |
| `keyType` | **extension driver** ; obligatoire pour une clé Variant | `BDK`, `ZPK` ou `ZMK` |

Bindings : `verify` 1 (`keyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'check-health-key',
    body: { keyUnderLmk: storedHealthKey.protectedValue, keyType: 'ZPK' },
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'health-hsm-1-20261212T101500Z',
    requestInstanceId: '6b0c2d3e-4f5a-4b6c-9d7e-8f9a0b1c2d77',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedHealthKey) ], sign: [] }
});
const healthy = r.hsmResult === 'SUCCESS' && r.response.kcv === storedHealthKey.kcv;
```

Message payShield : `BU`, comme 5.5.

---

### 5.7 `register-kcv` — enregistrer une clé existante et son KCV

Sert à faire entrer dans sec une clé déjà sous LMK (par exemple créée avant PayOS) : le HSM calcule son KCV et `$Hsm` signe la clé envoyée.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La clé à enregistrer, sous LMK |
| `keyType` | **extension driver** ; obligatoire pour une clé Variant | `BDK`, `ZPK` ou `ZMK` |

Bindings : `verify` aucune, `sign` 1 (la clé du `body`).

```js
const r = $Hsm.execute({
    command: 'register-kcv',
    body: { keyUnderLmk: '<clé existante sous LMK>', keyType: 'BDK' },
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'register-bdk-legacy-1',
    requestInstanceId: '8d1e2f3a-4b5c-4d6e-8f70-1a2b3c4d5e88',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [], sign: [ signEntry('bdk-legacy-1', 'v1', 'BDK') ] }
});
// r.response = { kcv: '<6 hexa>' } ; r.tags[0] = tag de la clé envoyée
```

Message payShield : `BU`, comme 5.5.

---

### 5.8 `reprotect-key` — passer une clé sous un (autre) LMK Key Block

Le HSM rechiffre une clé vers un LMK Key Block. Deux cas :

- **clé Variant** (`U…`, `T…`) : migration d'un LMK Variant vers un LMK Key Block ;
- **clé key block** (`S…`) : changement d'un LMK Key Block vers un autre (cas d'usage de sec) ; l'en-tête de la clé est gardé.

`target.lmkContextId` désigne le LMK **d'arrivée**, qui doit être Key Block (sinon `NOT_SUBMITTED` / `INVALID_BODY`, `invalidField` = `protectionType`). La clé envoyée est sous l'ancien LMK : le driver ne vérifie pas son préfixe. Son entrée `verify` garde l'ancien `lmkContextId`, l'entrée `sign` de la nouvelle clé porte le nouveau.

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyType` | oui | `BDK`, `ZPK` ou `ZMK` |
| `algorithm` | oui | Algorithme de la clé |
| `protectionType` | oui | `KEY_BLOCK` (seule valeur possible) |
| `keyUnderLmk` | oui | La clé actuelle, sous l'ancien LMK |
| `kcv` | oui (contrat) | KCV connu de la clé. Le driver ne l'envoie pas ; comparer avec le KCV rendu |

Bindings : `verify` 1 (`keyUnderLmk`), `sign` 1.

```js
const r = $Hsm.execute({
    command: 'reprotect-key',
    body: {
        keyType: 'ZPK',
        algorithm: 'TDES_2KEY',
        protectionType: 'KEY_BLOCK',
        keyUnderLmk: storedZpk.protectedValue,
        kcv: storedZpk.kcv
    },
    target: { ...TARGET, lmkContextId: 'lmk-2' },          // le LMK Key Block d'arrivée
    deadlineMs: 2000,
    requestRef: 'reprotect-zpk-partner-7',
    requestInstanceId: '2a3b4c5d-6e7f-4a8b-9c0d-1e2f3a4b5c99',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedZpk) ], sign: [ signEntry('zpk-partner-7', 'v2', 'ZPK', 'lmk-2') ] }
});
// r.response = { keyUnderLmk: '<ZPK en key block>', kcv: '<6 hexa>' } ; vérifier r.response.kcv === storedZpk.kcv
```

Message payShield (`BW`) :

| Clé envoyée | Envoyé après l'en-tête |
|---|---|
| Variant | `BW` `FF` `<indicateur>` `<clé>` `;` `<code type>` `;0S0` [`%` `<id du LMK>`] `#` `<usage>` `<mode d'usage>` `00` `E` `00` `!11` : exportabilité `E` (en attente de l'avis de sec) |
| Key block `S…` | `BW` `FF` `F` `<clé>` [`%` `<id du LMK>`] `!11` : ni `;0S0` (facultatif) ni section `#` |

> **Identifiant de LMK dans les trames.** Quand l'entrée de `lmks` a un `id`, le driver ajoute `%` + cet identifiant à chaque commande, à la place prévue par le manuel : juste avant la section `#` dans `A0`, `A4`, `A6`, `BY` et `BW` (avant `!` dans `BW` sans section `#`), à la fin de la trame pour les autres. Les exemples de trames de ce guide sont montrés sans ce suffixe. La place en fin de `BU` est conforme au manuel (p. 460) ; les autres seront vérifiées sur le HSM de test avec le LMK `01`.

---

### 5.9 `derive-export-terminal-key` — dériver la clé initiale d'un terminal (IPEK) et l'exporter

Le HSM dérive la clé initiale DUKPT (IPEK) d'un terminal à partir de la BDK-2 et de l'identifiant initial, puis la rend sous ZMK (pour l'injection dans le terminal). L'IPEK sous LMK n'est jamais rendue (règle AD-18 de sec : sec ne la stocke jamais).

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `bdkUnderLmk` | oui | La BDK, sous LMK |
| `initialIdentification` | oui | 15 hexa (KSN initial sans le compteur, par exemple `FFFF9876543210E`). Envoyé tel quel. Une BDK AES est refusée |
| `zmkUnderLmk` | oui | La ZMK de transport, sous LMK |
| `exportFormat` | **extension driver**, non ; LMK Key Block seulement | `TR31` (défaut) ou `THALES`, comme 5.4 |

Bindings : `verify` 2 (`bdkUnderLmk` et `zmkUnderLmk`, ordre libre), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'derive-export-terminal-key',
    body: {
        bdkUnderLmk: storedBdk.protectedValue,
        initialIdentification: 'FFFF9876543210E',
        zmkUnderLmk: storedTransportZmk.protectedValue
    },
    target: TARGET,
    deadlineMs: 2000,
    requestRef: 'ipek-terminal-T0001234',
    requestInstanceId: '4c5d6e7f-8a9b-4c0d-8e1f-2a3b4c5d6eaa',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk), verifyEntry(storedTransportZmk) ], sign: [] }
});
// r.response = { keyUnderZmk: '<IPEK sous ZMK : TR-31 R… sous LMK Key Block>', kcv: '<6 hexa>' }
```

Message payShield (`A0` mode `B`, type de BDK maître `2` = BDK-2, sans `;0` qui est la valeur par défaut) : Variant `A0` `B` `302` `U` `0` `2` `<BDK>` `<id initial>` `<ZMK>` `U` ; Key Block `A0` `B` `FFF` `S` `0` `2` `<BDK>` `<id initial>` `<ZMK>` `R` (ou `S`) `#B1T2X00E00`.

---

### 5.10 `generate-mac` — calculer un MAC DUKPT

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La BDK, sous LMK |
| `ksn` | oui | KSN du terminal, 20 hexa |
| `data` | oui | Les données à envoyer au HSM, **préparées par le script** : SHA-256 du message (32 octets) puis bourrage ISO 9797-1 méthode 2 (`80` et sept `00`), soit **40 octets** (80 hexa). Le driver les envoie tels quels ; il exige un multiple de 8 octets, 9999 octets au plus |
| `ksnDescriptor` | **extension driver**, non | 3 hexa ; nécessaire seulement si `ksn` n'a ni 20 ni 24 hexa |

Le MAC rendu fait toujours 16 hexa (8 octets).

Bindings : `verify` 1 (`keyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'generate-mac',
    body: {
        keyUnderLmk: storedBdk.protectedValue,
        ksn: 'FFFF9876543210E00001',
        data: macData(messageHex)                                    // 40 octets : SHA-256 + bourrage méthode 2
    },
    target: TARGET,
    deadlineMs: 500,
    requestRef: 'pos-000123',
    requestInstanceId: '5b0c6c1e-6f0e-4b52-9c55-0d8f2a1f7a11',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk) ], sign: [] }
});
// r.response = { mac: '<16 hexa>' }
```

Préparation des données (spec sec §6.2.1.1 et §6.2.1.2, méthode Nexo MCCS, *Retail MAC on SHA-256*) ; `sha256Hex` est la fonction SHA-256 dont dispose le script :

```js
function macData(messageHex) {
    return sha256Hex(messageHex) + '80' + '00'.repeat(7);   // 32 + 8 = 40 octets
}
```

Message payShield (`GW`) : mode MAC `D` (générer un MAC de 8 octets avec une BDK-2, sous les deux LMK), méthode `1` (ANSI X9.19), BDK, descripteur de KSN `A05`, KSN, longueur `0040`, puis les 40 octets **en binaire** (le seul champ binaire du driver). Trame acceptée par le HSM de test le 11/12 (BDK-2 Variant).

---

### 5.11 `verify-mac` — vérifier un MAC DUKPT

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La BDK, sous LMK |
| `ksn` | oui | KSN du terminal, 20 hexa |
| `data` | oui | Mêmes 40 octets préparés que pour la génération (5.10) |
| `mac` | oui | MAC reçu : 16 hexa (8 octets). 8 hexa est refusé |
| `ksnDescriptor` | **extension driver**, non | Comme 5.10 |

Bindings : `verify` 1 (`keyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'verify-mac',
    body: {
        keyUnderLmk: storedBdk.protectedValue,
        ksn: 'FFFF9876543210E00001',
        data: macData(messageHex),
        mac: '<MAC reçu, 16 hexa>'
    },
    target: TARGET,
    deadlineMs: 500,
    requestRef: 'pos-000124',
    requestInstanceId: '6c1d7f2e-7a1f-4c63-8d66-1e9a3b2c4d12',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk) ], sign: [] }
});
```

| Code HSM | `hsmResult` | `response` |
|---|---|---|
| `00` | `SUCCESS` | `{ verification: 'VALID' }` |
| `01` | `MAC_INVALID` | `null` |
| autre (par exemple `15`) | `UNKNOWN` | `null` : le MAC **n'a pas été vérifié** |

Un `UNKNOWN` n'est pas un MAC faux : c'est une erreur de la demande ou du HSM. Ne pas le traiter comme `MAC_INVALID`.

Message payShield (`GW`) : comme 5.10, avec le mode `A` (vérifier un MAC de 8 octets avec une BDK-2, sous les deux LMK) et le MAC reçu avant la longueur. Trame acceptée par le HSM de test (MAC faux → `01`).

---

### 5.12 `decrypt-data` — déchiffrer une donnée DUKPT

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La BDK, sous LMK |
| `ksn` | oui | KSN du terminal, 20 hexa |
| `iv` | non | 16 hexa (TDES) ou 32 hexa (AES). Présent : mode CBC. Absent : mode ECB |
| `encryptedData` | oui | Donnée chiffrée, en hexa, 1 à 16 000 octets |
| `ksnDescriptor` | **extension driver**, non | Comme 5.10 |

Bindings : `verify` 1 (`keyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'decrypt-data',
    body: {
        keyUnderLmk: storedBdk.protectedValue,
        ksn: 'FFFF9876543210E00001',
        iv: '0000000000000000',
        encryptedData: '<donnée chiffrée par le terminal, hexa>'
    },
    target: TARGET,
    deadlineMs: 500,
    requestRef: 'pos-000125',
    requestInstanceId: '7d2e8a3f-8b2a-4d74-9e77-2fab4c3d5e23',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk) ], sign: [] }
});
// r.response = { iv: '<IV suivant, même longueur que l'IV envoyé>', decryptedData: '<donnée en clair, hexa>' }
```

Le driver rend `decryptedData` brut (hexa), sans l'interpréter. C'est une structure Nexo `PlainCardData` (XML) suivie du bourrage ISO 9797-1 méthode 2 (spec Nexo *Card Payment Protocols Security* 3.0, §4.4). Le script retire le bourrage, lit le PAN et la piste 2, et produit `PADDING_INVALID` si le bourrage est faux. Ne jamais logger `decryptedData`. sec envoie toujours un `iv` (mode CBC).

Message payShield (`M2`) : `M2` `01` (ou `00` sans IV) `1` `1` `609` (Variant) ou `FFF` (key block), la BDK, `A05`, le KSN, [l'IV], la longueur en **chiffres hexa** sur 4 hexa, la donnée. Exemple validé par le client : `M2 01 1 1 609 U<clé> A05 <KSN> <IV> 0020 <donnée>`.

---

### 5.13 `translate-pin-dukpt` — traduire un PIN block DUKPT vers une ZPK

Le PIN block arrive du terminal chiffré par une clé DUKPT ; le HSM le rechiffre sous la ZPK de destination (réseau, émetteur).

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La BDK, sous LMK |
| `destinationKeyUnderLmk` | oui | La ZPK de destination, sous LMK |
| `ksn` | oui | KSN du terminal, 20 hexa |
| `pinBlock` | oui | PIN block chiffré, 16 hexa (32 pour ISO 4) |
| `sourceFormat` | oui | Format du PIN block reçu |
| `destinationFormat` | oui | Format voulu en sortie |
| `pan` | **extension driver** ; obligatoire sauf si les deux formats sont `ISO_1` | Le PAN complet (12 à 19 chiffres). Ne jamais le logger |
| `ksnDescriptor` | **extension driver**, non | Comme 5.10 |

Bindings : `verify` 2 (`keyUnderLmk`, puis `destinationKeyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'translate-pin-dukpt',
    body: {
        keyUnderLmk: storedBdk.protectedValue,
        destinationKeyUnderLmk: storedZpkNetwork.protectedValue,
        ksn: 'FFFF9876543210E00001',
        pinBlock: '<PIN block chiffré, 16 hexa>',
        sourceFormat: 'ISO_0',
        destinationFormat: 'ISO_0',
        pan: card.pan
    },
    target: TARGET,
    deadlineMs: 500,
    requestRef: 'pos-000126',
    requestInstanceId: '8e3f9b4a-9c3b-4e85-8f88-3abc5d4e6f34',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedBdk), verifyEntry(storedZpkNetwork) ], sign: [] }
});
// r.response = { pinLength: '<2 chiffres>', pinBlock: '<PIN block sous la ZPK, 16 hexa>' }
```

`pinLength` est rendu en plus du contrat (le payShield le donne toujours). Le code HSM `20` donne `hsmResult` = `PIN_BLOCK_INVALID`.

Pour un test sur un vrai HSM, n'utiliser qu'un vrai PIN block venu d'un terminal : des erreurs de PIN répétées sur un PIN block inventé peuvent effacer le LMK.

Message payShield (`G0`) : [`~` pour une BDK-2 Variant ; sous LMK Key Block la BDK-2 est reconnue à son usage `41`], BDK, ZPK, `A05`, KSN, PIN block, codes de format (`ISO_0`→`01`, `ISO_1`→`05`, `ISO_3`→`47`, `ISO_4`→`48`), champ PAN (les 12 chiffres à gauche du chiffre de contrôle ; le PAN complet suivi de `;` pour `ISO_4` ; `000000000000` si les deux formats sont `ISO_1`).

---

### 5.14 `translate-pin-zpk` — traduire un PIN block d'une ZPK vers une autre

| Champ du `body` | Obligatoire | Valeur |
|---|---|---|
| `keyUnderLmk` | oui | La ZPK source, sous LMK |
| `destinationKeyUnderLmk` | oui | La ZPK de destination, sous LMK |
| `pinBlock` | oui | PIN block chiffré sous la ZPK source |
| `sourceFormat` | oui | Format du PIN block reçu |
| `destinationFormat` | oui | Format voulu en sortie |
| `pan` | **extension driver** ; obligatoire sauf si les deux formats sont `ISO_1` | Le PAN complet |

Bindings : `verify` 2 (`keyUnderLmk`, puis `destinationKeyUnderLmk`), `sign` aucune.

```js
const r = $Hsm.execute({
    command: 'translate-pin-zpk',
    body: {
        keyUnderLmk: storedZpkAcquirer.protectedValue,
        destinationKeyUnderLmk: storedZpkIssuer.protectedValue,
        pinBlock: '<PIN block chiffré, 16 hexa>',
        sourceFormat: 'ISO_1',
        destinationFormat: 'ISO_1'
    },
    target: TARGET,
    deadlineMs: 500,
    requestRef: 'pos-000127',
    requestInstanceId: '9f4a0c5b-0d4c-4f96-9a99-4bcd6e5f7a45',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [ verifyEntry(storedZpkAcquirer), verifyEntry(storedZpkIssuer) ], sign: [] }
});
// r.response = { pinLength: '<2 chiffres>', pinBlock: '<PIN block sous la ZPK de destination>' }
```

Le code HSM `20` donne `hsmResult` = `PIN_BLOCK_INVALID`.

Message payShield (`CC`) : ZPK source, ZPK destination, longueur maximale du PIN `12`, PIN block, codes de format, champ PAN (même règle que 5.13). Trame acceptée par le HSM de test (deux ZPK Variant, `ISO_1` vers `ISO_1`).

---

### 5.15 `diagnostics` — vérifier que le HSM répond

| Champ du `body` | Obligatoire |
|---|---|
| aucun | `body: {}` |

Bindings : aucune.

```js
const r = $Hsm.execute({
    command: 'diagnostics',
    body: {},
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'diag-hsm-1-20261212T101500Z',
    requestInstanceId: 'a05b1d6c-1e5d-4a07-8baa-5cde7f6a8b56',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [], sign: [] }
});
// r.response = { status: 'OK', lmkCheckValue: '<16 caractères>', firmwareNumber: '<9 caractères>' }
```

`lmkCheckValue` permet de vérifier que le HSM a bien le LMK attendu par `lmkContextId`. `lmkCheckValue` et `firmwareNumber` sont rendus en plus du contrat.

Message payShield (`NC`) : `NC`, sans champ.

---

### 5.16 `command-support` — lister les commandes utilisables

| Champ du `body` | Obligatoire |
|---|---|
| aucun | `body: {}` |

Bindings : aucune.

```js
const r = $Hsm.execute({
    command: 'command-support',
    body: {},
    target: TARGET,
    deadlineMs: 1000,
    requestRef: 'support-hsm-1-20261212',
    requestInstanceId: 'b16c2e7d-2f6e-4b18-9cbb-6def8a7b9c67',
    commandIndex: 1,
    attempt: 1,
    bindings: { verify: [], sign: [] }
});
// r.response = { commands: ['calculate-kcv', 'check-health-key', ..., 'verify-mac'] }
```

Le driver envoie `NC` pour vérifier que le HSM répond, mais la liste rendue est celle que **le driver** sait traduire (les 17 noms) : `NC` ne dit pas quelles commandes sont activées ou sous licence sur le HSM. Une commande désactivée se verra à l'appel, avec `hsmErrorCode` = `68` (désactivée) ou `67` (pas de licence).

## 6. Codes d'erreur payShield utiles

`hsmErrorCode` sert au diagnostic et aux statistiques, jamais à la logique métier (sauf à travers `hsmResult`). Extrait du chapitre 12 du manuel :

| Code | Sens |
|---|---|
| `00` | Pas d'erreur |
| `01` | Vérification fausse (MAC), ou avertissement de parité à l'import |
| `02` | Longueur de clé inadaptée à l'algorithme |
| `04` | Code de type de clé invalide |
| `10` | Erreur de parité de la clé source |
| `11` | Erreur de parité de la clé destination, ou clé à zéro |
| `13` | Identifiant de LMK invalide |
| `15` | Donnée d'entrée invalide (format, caractères, longueur) ; `hsmResult` = `INPUT_DATA_INVALID` |
| `17` | HSM non autorisé, ou opération interdite par la configuration de sécurité |
| `20` | Le PIN block ne contient pas de valeurs valides (`PIN_BLOCK_INVALID` pour `translate-pin-dukpt` et `translate-pin-zpk`) |
| `23` | Code de format de PIN block invalide (ou format interdit par la configuration PCI) |
| `24` | PIN de moins de 4 ou plus de 12 chiffres |
| `26` | Schéma de clé invalide ; `hsmResult` = `KEY_SCHEME_INVALID` |
| `27` | Longueur de clé incompatible ; `hsmResult` = `KEY_LENGTH_INCOMPATIBLE` |
| `28` | Type de clé invalide ; `hsmResult` = `KEY_TYPE_INVALID` |
| `29` | Fonction de la clé non autorisée |
| `67` | Commande sans licence |
| `68` | Commande désactivée ; `hsmResult` = `COMMAND_DISABLED` |
| `69` | Format de PIN block désactivé |
| `80` | Erreur de longueur de données |
| `A1`..`A9` | Erreurs de key block : LMK incompatible, authentification du bloc, usage, algorithme, mode d'usage, version |

Codes vus sur le HSM de test avec le driver 2.0.0 d'avant ce guide : `26` (`A0`), `27` et `04` (`BU`), `15` (`M6`, `M8`, `M2`) ; les messages de ce guide les corrigent. Avec le runtime 2.11.0, `28` sur `BU` sous LMK Key Block (le `;FFF` manquait) ; corrigé dans cette version.

## 7. Limites connues et points ouverts

| Sujet | État | Conséquence pour le script |
|---|---|---|
| PAN des formats `ISO_0`, `ISO_3`, `ISO_4` | Pas de champ dans le contrat ; sec n'envoie que `ISO_1` pour l'instant | Le driver accepte `pan` (extension), gardé pour plus tard. Sans lui, seul `ISO_1` vers `ISO_1` marche |
| Connexion fermée par le HSM | Corrigé : avant de réutiliser une connexion, le driver vérifie en 1 ms au plus qu'elle est encore ouverte, et en ouvre une nouvelle sinon. Si l'écriture de la trame échoue, la réponse est `NOT_SUBMITTED` / `CONNECTION` (le HSM n'a pas reçu de trame complète). `UNCERTAIN` ne reste que si la trame a été écrite en entier sans réponse à temps | `UNCERTAIN` veut toujours dire « peut-être fait » |
| Doublons | Le contrôle `DUPLICATE` est en mémoire seulement (perdu au redémarrage, non partagé entre serveurs, gardé 24 h) | Ne jamais rappeler avec exactement les mêmes valeurs ; incrémenter `attempt` |
| Journal | Une ligne de log `HSM_JOURNAL`, pas encore enregistrée | `orphans` et `stats` n'existent pas encore |
| Autres fonctions de `$Hsm` | `execute`, `checkHealth`, `bindingKeyVersion`, `keyBlockHeader`, `rebind`, `watch` et `status` existent. `stats` et `orphans` manquent : ils attendent le journal enregistré. `status.nodes` est toujours `[]` | Ne pas appeler `stats` ni `orphans` pour l'instant |
| Exportabilité des key blocks | `E` pour une clé générée (`A0`, IKEY de `derive`) ; `N` pour une clé importée hors key block (`A6`, `BY`) ; `E` pour une clé Variant passée sous LMK Key Block (`BW`), en attente de l'avis de sec | Une clé importée `N` ne peut pas être réexportée |
| Commandes sous LMK Key Block | Validées par sec sur le HSM de test sous le LMK `01` (2026-12-15) : `diagnostics`, `generate-key`, `generate-mac`, `verify-mac`, `decrypt-data`. `BU` (`calculate-kcv`, `check-health-key`, `register-kcv`) corrigé dans cette version, à retester. Pas encore testées : `import-key`, `import-transport-key`, `form-key`, `export-key`, `derive-export-terminal-key`, `translate-pin-*`, `reprotect-key` | Les trames suivent le manuel et les messages de sec ; à confirmer |
| `connectionLimit`, `parallelLimit` | Lus mais pas encore appliqués par le driver | Le pool suit `maxConnectionsPerHost` |
| LMK du HSM de test du client | Connus : `00` = Variant 3DES (LMK par défaut des ports hôte 1501 et 1502), `01` = Key Block AES ; l'usage du `01` attend l'accord des administrateurs du HSM | `lmks` : `{ "id": "00", "scheme": "VARIANT" }` et `{ "id": "01", "scheme": "KEY_BLOCK" }` |
| TLS | Le HSM de test n'a pas TLS sur ses ports hôte | `"tls": { "enabled": false }` pour ce HSM seulement (section 2) |
