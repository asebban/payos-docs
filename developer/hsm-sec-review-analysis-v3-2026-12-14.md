# Analyse de la relecture sec du guide `$Hsm.execute` v2 : changements prévus et points à trancher

- **Créé :** 2026-12-14
- **Dernière mise à jour :** 2026-12-14
- **Version :** 3 (toutes les questions tranchées le 2026-12-14 ; implémentation faite, voir section 7). La v2 expliquait Q3 à Q6 et corrigeait la définition de l'exportabilité `S`
- **Document analysé :** `guide-hsm-execute-v2-corrections-sec.md` (relecture sec du 2026-12-14 de [hsm-execute-developer-guide-v2-2026-12-13.md](hsm-execute-developer-guide-v2-2026-12-13.md))
- **Statut :** validé et implémenté. Rien n'est encore commité.

## 1. Comment lire ce document

Chaque bloc de remarque de la relecture de sec est repris dans la section 3, dans l'ordre du guide, avec trois rubriques : ce que sec dit, ce que fait le code aujourd'hui, et ce qui changera (fichier, méthode, comportement). Les étiquettes de sec sont gardées : ✅ OK, 🔴 Manuel, 🟠 Choix sec, 🔵 Proposition, ⚪ Non vérifié. Il n'y a aucune remarque 🔴 : sec ne relève aucune erreur au regard du manuel payShield.

Les changements touchent trois dépôts et **aucune nouvelle classe** :

| Dépôt | Classe | Changements |
|---|---|---|
| `payos-foundation` | `HsmCommand` | Ajout de `IMPORT_TRANSPORT_KEY("import-transport-key")` (montée de version de foundation) |
| `payos` | `HsmExecutionGateway` | `verify` par digest, `import-transport-key`, `deadlineMs <= 0`, doublons par `attempt` |
| `payos` | `HsmBinding` | `response: null`, `tags: null`, nouvelle fonction `bindingKeyVersion()` |
| `payos-hsm-payshield` | `PayShieldMessageCodec` | `BY`, BDK-2 en key block, TR-31 `R` en sortie, MAC 16 hexa, exportabilité `N`, `reprotect-key` S → S, `derive` sans `keyUnderLmk` |
| `payos-hsm-payshield` | `PayShieldHsm` | `PIN_BLOCK_INVALID`, option TCP sans TLS (Q1 = a) |
| `payos-hsm-payshield` | `simulator/PayShieldSimulator` | Suivre les nouvelles trames (déjà prêt pour `BY` et `R`) |

## 2. Questions à trancher

### 2.1 Vocabulaire utile

- **`A0`, `A6`, `BY`, `A8`, `BW`, `GW`…** : codes à deux lettres des commandes hôte du payShield 10K. Chaque opération de `$Hsm.execute` est traduite en une de ces commandes : `generate-key` → `A0`, `import-key` → `A6` (« Import Key » : une clé reçue chiffrée sous une ZMK est rechiffrée sous le LMK), `import-transport-key` → `BY` (« Translate ZMK from ZMK to LMK » : même chose, mais pour une ZMK), `export-key` → `A8`, `reprotect-key` → `BW`, `generate-mac`/`verify-mac` → `GW`.
- **Exportabilité** : un caractère de l'en-tête d'un key block qui dit si la clé peut sortir du HSM. Valeurs du manuel : **`E`** = exportable seulement dans un format de confiance (key block TR-31 ou Thales, sous une clé elle-même de confiance) ; **`N`** = jamais exportable ; **`S`** (« Sensitive ») = toutes les autres exportations sont permises, y compris dans les anciens formats non key block (Variant, X9.17), si le HSM les autorise. `S` est donc la valeur la **plus permissive**, `N` la plus stricte. (La v1 de ce document décrivait `S` comme « exportable sous key block seulement » : c'était faux, c'est la définition de `E`.)
- Quand une clé reçue n'est pas un key block (format `U` ou `T`), le HSM doit lui fabriquer un en-tête : c'est la « section `#` » de la trame, où le driver choisit l'exportabilité.

### 2.2 Décisions

| # | Question | Décision |
|---|---|---|
| Q1 | TCP sans TLS pour les tests | ✅ **(a)** : option `tls.enabled: false` dans `hsm-service.json`, avec un avertissement au démarrage et à chaque connexion (3.2) |
| Q2 | Code `01` à l'import : `UNKNOWN`, `response: null`, la clé n'est pas rendue | ✅ **D'accord avec sec** |
| Q3 | Les 5 propositions « à valider avec l'architecte de sec » | ✅ **Implémentées maintenant** (voir 2.3) |
| Q4 | BDK avec `algorithm: 'TDES_2KEY'` | ✅ **Les deux acceptés** : `TDES_DUKPT_2009` et `TDES_2KEY` donnent la même BDK-2 (voir 2.4) |
| Q5 | Exportabilité d'une clé importée hors key block (`A6`, `BY`) | ✅ **`N`** |
| Q6 | Exportabilité dans `reprotect-key` Variant → Key Block | ✅ **`E`**, en attendant l'avis de sec (question à lui poser) |
| Q7 | Format d'export sous LMK Key Block | ✅ **(b)** : champ facultatif `exportFormat: 'TR31' \| 'THALES'` dans le `body`, `TR31` (`R`) par défaut ; refusé sous LMK Variant (3.12, 3.17) |
| Q8 | `import-transport-key` sous LMK Variant | ✅ **(a)** : `BY` accepté sous les deux LMK ; `A6` avec `keyType: 'ZMK'` refusé sous LMK Key Block, avec un message qui renvoie vers `import-transport-key` (3.10) |
| Q9 | Écarts du test de conformité hors relecture | ✅ **(a)** : corrigés dans la même livraison (section 5) |

### 2.3 Q3 expliquée

Dans sa relecture, sec étiquette certaines remarques 🔵 **Proposition** : c'est la personne qui a relu qui les propose, mais l'architecte de sec ne les a pas encore approuvées. Il y en a cinq :

| Proposition | Ce que ça change pour un script | Changement dans le driver | Si l'architecte de sec dit non |
|---|---|---|---|
| Entrées `verify` associées par digest (4) | Aujourd'hui, les entrées de `bindings.verify` doivent être dans l'ordre exact des champs (pour `export-key` : d'abord la clé, puis la ZMK). Dans le mauvais ordre, la commande est refusée (`BINDING_MISMATCH`) alors que les deux entrées sont valides. Après : l'ordre ne compte plus, le driver retrouve chaque clé par son empreinte | Oui, dans `HsmExecutionGateway.checkBindings` | Rien à défaire : un script qui respecte l'ordre marche dans les deux cas |
| `reprotect-key` d'une clé `S` vers une clé `S` (5.8) | Changer une clé d'un LMK Key Block vers un autre LMK Key Block. C'est déjà accepté ; seule la trame change un peu (sans `;0S0`) | Oui, petit, dans le codec | Remettre `;0S0` (une ligne) |
| `derive-export-terminal-key` sans `keyUnderLmk` (5.9) | La réponse ne contient plus l'IPEK sous LMK, seulement l'IPEK sous ZMK et son KCV | Oui, dans le décodage | Remettre le champ (une ligne). C'est le seul retrait de champ : un script qui le lirait casserait, mais sec dit ne jamais le lire |
| Données MAC préparées par sec (5.10) | Le script envoie les 40 octets (SHA-256 + bourrage) | **Aucun** : le driver envoie déjà `data` tel quel. Seul le guide change | Rien |
| `decryptedData` brut (5.12) | Le script lit la donnée déchiffrée et retire lui-même le bourrage | **Aucun** : c'est déjà le comportement. Seul le guide change | Rien |

La question est donc seulement : **les implémenter maintenant**, ou **attendre** que sec confirme ? Ma recommandation est de les implémenter maintenant : les trois changements de code sont petits et faciles à défaire, et attendre retarde la livraison des autres points.

### 2.4 Q4 expliquée : refuser `TDES_2KEY` pour une BDK, est-ce un inconvénient ?

Oui, il y en a un. Aujourd'hui, `generate-key` avec `keyType: 'BDK'` et `algorithm: 'TDES_2KEY'` donne déjà une BDK-2 sous LMK Variant (`609`). Refuser `TDES_2KEY` casserait :

- les scripts déjà écrits avec `TDES_2KEY` (le bundle `hsm-bundle`, et ceux d'éventuels autres clients que sec) ;
- `import-key` et `form-key` d'une BDK avec `TDES_2KEY`.

Ce que le refus apporterait : une seule écriture pour une BDK, comme le document de signatures de sec. C'est peu, car c'est `keyType: 'BDK'` qui fait une BDK-2, pas l'algorithme : `TDES_2KEY` et `TDES_DUKPT_2009` donnent exactement la même clé (`609` sous Variant, usage `41` et algorithme `T2` sous Key Block).

**Recommandation révisée : (b), accepter les deux** pour une BDK, avec le même résultat. `TDES_DUKPT_2009` reste refusé pour un autre type de clé, et l'AES reste refusé pour une BDK. Le guide v3 indiquera `TDES_DUKPT_2009` comme valeur conseillée.

## 3. Analyse remarque par remarque

### 3.0 En-tête de la relecture

**sec :** les écarts viennent de trois choix de sec absents du document d'accord : (1) BDK-2 partout, (2) MAC sur le SHA-256 du message avec bourrage ISO 9797-1 méthode 2, (3) export TR-31 `R` et une 17e commande `import-transport-key` (`BY`). Le contrat passe à **17 commandes**. La v2 de `hsm-functions-for-sec.md` a les mêmes fonctions que la v1.

**Changement :** les trois choix sont traités en 3.10 (BDK-2), 3.12 (MAC) et 3.6/3.9 (TR-31, `BY`). Tous les textes « 16 opérations » / « 16 noms » deviennent « 17 » : titre du guide, section 5, `command-support`, index de `payos-docs/developer`, fiche des champs, README du bundle.

### 3.1 Section 2 : table `lmks` (✅ OK)

**sec :** la table `lmks` avec `%` règle le problème du HSM de test.

**Changement :** aucun.

### 3.2 Section 2 : TLS seulement (🔵 Proposition)

**sec :** le driver n'accepte que TLS ; le HSM de test n'a pas TLS. Il faudrait une option TCP simple, désactivée en production.

**Aujourd'hui :** `PayShieldHsm.Config` exige `tls` (certificats) ; le pool ouvre toujours une `SSLSocket`.

**Changement (Q1 = a) :** dans `PayShieldHsm.parseConfig`, lire `tls.enabled` (défaut `true`). Si `false`, ouvrir une `Socket` simple au lieu d'une `SSLSocket`, et écrire un `WARN` au démarrage du service et à chaque nouvelle connexion (`payShield connection '<ref>' is NOT encrypted (tls.enabled=false)`). Les autres paramètres `tls` sont alors facultatifs. Le simulateur reçoit une option `--plain` pour tester ce mode. Documenter l'option dans le guide v3 et la fiche des champs v4, avec l'avertissement « jamais en production ».

### 3.3 Section 3.3 : code `01` à l'import (🟠 Choix sec, à trancher)

**sec :** une erreur de parité sur une clé reçue doit remonter : `hsmResult: 'UNKNOWN'`, `hsmErrorCode: '01'`.

**Aujourd'hui :** `PayShieldHsm.execute` donne déjà `UNKNOWN` pour tout code autre que `00` (sauf `01` de `verify-mac`). Mais `response` contient encore la clé décodée, et le guide v2 disait à tort `SUCCESS`.

**Changement (si Q2 = a) :** aucun dans le mapping ; la clé disparaît avec `response: null` (3.5). Corriger le tableau `hsmResult` du guide : `SUCCESS` = code `00` seulement. Ajouter un test unitaire `importWithParityWarningIsNotASuccess`. Même règle pour `import-transport-key`.

### 3.4 Section 3.3 : `PIN_BLOCK_INVALID` et `PADDING_INVALID` (🔵 Proposition)

**sec :** `PIN_BLOCK_INVALID` = code `20` de `G0` et `CC`. `PADDING_INVALID` est produit par sec, pas par le driver.

**Changement :** dans `PayShieldHsm.execute`, ajouter au calcul de `hsmResult` : commande `TRANSLATE_PIN_DUKPT` ou `TRANSLATE_PIN_ZPK` et code `20` → `HsmResult.PIN_BLOCK_INVALID`. Rien pour `PADDING_INVALID`. Guide : la ligne « pas encore produits par le driver » devient « `PIN_BLOCK_INVALID` : code `20` de `translate-pin-dukpt` et `translate-pin-zpk` ; `PADDING_INVALID` : produit par le script après `decrypt-data` ». Test unitaire sur les deux commandes.

### 3.5 Section 3.3 : `response: null` et `tags: null` (🔵 Proposition)

**sec :** rendre `null` comme le contrat ; sec teste `null`, pas un objet vide.

**Aujourd'hui :** `HsmBinding.toMap` rend `response` tel quel (objet vide ou partiel, par exemple `diagnostics` rend `status: 'ERROR'`) et `tags` = liste vide quand rien n'est signé.

**Changement :** dans `HsmBinding.toMap` (un seul endroit, valable pour toutes les commandes et tout driver) : `response` = `null` si `hsmResult != SUCCESS` (donc aussi pour `NOT_SUBMITTED`, `UNCERTAIN`, `MAC_INVALID`, `PIN_BLOCK_INVALID`, `UNKNOWN`) ; `tags` = `null` si aucune entrée n'a été signée. La forme d'une entrée de `tags` ne change pas. Tests dans `HsmBindingTest`. Le bundle `hsm-bundle` (`execute-command.js`, `conformance.js`) est adapté pour lire `null`.

### 3.6 Section 4 : ordre des entrées `verify` (🔵 Proposition)

**sec :** associer chaque entrée à sa clé par `protectedValueDigest`, pas par la position ; garder le nombre exact d'entrées.

**Aujourd'hui :** `HsmExecutionGateway.checkBindings` compare l'entrée `i` au champ `VERIFY_FIELDS[i]`. Une erreur d'ordre donne un faux `BINDING_MISMATCH`.

**Changement (si Q3 = a) :** dans `checkBindings`, calculer le digest de chaque champ attendu du `body`, puis pour chaque entrée chercher un champ **non encore pris** de même digest ; si aucun, ou si la signature de l'entrée est fausse (`HsmKeyBindingSigner.verify`), `BINDING_MISMATCH`. Le nombre d'entrées doit toujours être égal au nombre de champs. Le cas de deux champs de même valeur (même clé passée deux fois) reste correct, car chaque champ n'est pris qu'une fois. Tests : ordre inversé pour `export-key`, `translate-pin-*`, `derive` → accepté ; entrée en double → refusée.

### 3.7 Section 4 : ligne `import-transport-key` (🟠 Choix sec)

**sec :** `verify` 1 (`zmkUnderLmk`), `sign` 1 (la ZMK rendue par le HSM).

**Changement :** `HsmExecutionGateway` : `VERIFY_FIELDS` reçoit `IMPORT_TRANSPORT_KEY → ["zmkUnderLmk"]` et `SIGN_TARGETS` reçoit `IMPORT_TRANSPORT_KEY → ("keyUnderLmk", depuis la réponse)`. Tableau de la section 4 du guide complété.

### 3.8 Formats communs (🟠 Choix sec)

**sec :** (1) `algorithm` d'une BDK = `TDES_DUKPT_2009`, pour `BDK` seulement, pas de BDK AES ; (2) `mac` de 16 hexa seulement ; (3) sec n'envoie que `ISO_1`, l'extension `pan` est gardée pour plus tard.

**Changement :**

- `PayShieldMessageCodec.Body.algorithm()` : accepter `TDES_DUKPT_2009` seulement si `keyType` = `BDK` ; pour `BDK`, accepter `TDES_DUKPT_2009` et `TDES_2KEY` (même BDK-2, si Q4 = b) et refuser les autres, dont `AES_*`. Le reste de la table des algorithmes ne change pas.
- `mac` : voir 3.12.
- Formats de PIN et `pan` : aucun changement.

### 3.9 Section 5.1 `generate-key` (✅ OK et 🟠 Choix sec)

**sec :** `A0 0 609 U` et `A0 0 001 U` acceptés par le HSM de test. En key block, la BDK est une **BDK-2** : `A0 0 FFF S # 41 T2 X 00 E 00`. Pas de champ `bdkType`.

**Aujourd'hui :** `KEY_TYPES` donne `BDK → {"609", "B0", "X"}` : BDK-2 sous Variant, BDK-1 sous Key Block.

**Changement :** `KEY_TYPES` : `BDK → {"609", "41", "X"}`. L'algorithme `T2` vient de `TDES_DUKPT_2009`. Exportabilité `E` pour `A0` : inchangée. Le point « Type de BDK » de la section 7 du guide est fermé : BDK-2 partout, pas de `bdkType`. Conséquence à noter : les BDK key block déjà créées en test par le driver v2 (usage `B0`) ne marcheront plus avec `GW` en modes `A`/`D` ; il faut les recréer.

### 3.10 Section 5.2 `import-key` et nouvelle commande `import-transport-key` (🟠 Choix sec, ⚪ Non vérifié)

**sec :**

1. Sous LMK Key Block, une ZMK s'importe par **`import-transport-key`** (`BY`, manuel p. 65). Body `{ algorithm, keyUnderZmk, zmkUnderLmk }`, sans `keyType`. Trame : `BY <ZMK sous LMK> <ZMK sous ZMK> ;0 S 1`, puis `#K0B00N00` si la ZMK reçue est `U` + 32 hexa ou `T` + 48 hexa (rien si elle est déjà `S` ou `R`). Réponse `BZ` : `{ keyUnderLmk, kcv }`.
2. Section `#` d'une clé reçue hors key block : usage de la clé, mode, `00`, exportabilité **`N`**, `00` (par exemple `#P0B00N00`). `S` est permis, à trancher.
3. BDK reçue en TR-31 (`R…`) : ajouter `#4100` pour la garder comme BDK-2.

**Aujourd'hui :** `encodeImportKey` envoie `#<usage><mode>00S00` pour une clé hors key block, et rien pour `S` ou `R`. `BY` n'existe pas (le simulateur le sait déjà).

**Changement :**

- `HsmCommand` (foundation) : `IMPORT_TRANSPORT_KEY("import-transport-key")`. Le nom apparaît automatiquement dans `command-support`.
- `PayShieldMessageCodec` : nouvelle méthode `encodeImportTransportKey` et décodage `BZ` (`keyUnderLmk` : `S`/`U`/`T` selon le LMK, `kcv` : 6 hexa). Sous LMK Key Block : `BY <zmkUnderLmk> <keyUnderZmk> ;0 S 1 [%id] [#K0B00N00]`. Sous LMK Variant (Q8 = a) : `BY <zmkUnderLmk> <keyUnderZmk> ;0 <U|T> 1 [%id]`. Contrôles : `algorithm` = `TDES_2KEY` pour `U` + 32 hexa, `TDES_3KEY` pour `T` + 48 hexa ; une ZMK en clair (sans préfixe) ou d'un autre format est refusée ; champ `keyType` refusé.
- `encodeImportKey` : exportabilité `N` au lieu de `S` (Q5 = a), donc `#P0B00N00`, `#41X00N00` pour une BDK ; clé `R` + `keyType: 'BDK'` → `#4100` (vérifié dans le manuel : usage modifié sur 2 caractères + nombre de blocs facultatifs) ; `keyType: 'ZMK'` sous LMK Key Block → refusé avec « use import-transport-key » (Q8 = a).
- Code `01` : pas un succès (3.3).
- Tests : trames `BY` sous les deux LMK, avec et sans section `#`, refus d'algorithme incohérent, décodage `BZ`, `#4100`, refus de `A6` ZMK sous Key Block.

### 3.11 Section 5.3 `form-key` (✅ OK, ⚪ Non vérifié)

**Changement :** aucun.

### 3.12 Section 5.4 `export-key` (🟠 Choix sec, ⚪ Non vérifié)

**sec :** en key block, export en **TR-31** : `A8 FFF <ZMK> <clé> R`, `keyUnderZmk` lu comme `R` + bloc TR-31. Proposition : un champ ou un paramètre pour choisir `S` ou `R`, `R` pour sec.

**Aujourd'hui :** `encodeExportKey` envoie `S` ; le décodage accepte déjà `R`.

**Changement (Q7 = b) :** `encodeExportKey` lit le champ facultatif `exportFormat` (`TR31` par défaut → `R`, `THALES` → `S`) quand la clé est un key block ; sous LMK Variant, le champ est refusé et l'export reste `U`/`T`. Même champ pour `derive-export-terminal-key` (3.15). Tests sur les deux valeurs et le refus sous Variant.

### 3.13 Section 5.5 `calculate-kcv` (✅ OK, 🔵 Proposition)

**sec :** `;001` est juste et plus exact que le code de sec (son bug 8.37). `keyType` obligatoire pour une clé Variant : d'accord, sec ne l'utilise pas pour l'instant.

**Changement :** aucun (voir Q9 pour `method: 'CMAC'` sur une clé TDES).

### 3.14 Sections 5.6 `check-health-key` et 5.7 `register-kcv` (✅ OK)

**Changement :** aucun.

### 3.15 Section 5.8 `reprotect-key` (🔵 Proposition, ⚪ Non vérifié)

**sec :** sec l'utilise pour passer d'un LMK Key Block à un autre : clé `S` en entrée, trame `BW FF F <clé S> !11`, **sans section `#`**. Le cas Variant → Key Block est aussi valable. Proposition : accepter les deux.

**Aujourd'hui :** le codec accepte déjà une clé `S` (sans section `#`) mais envoie `;0S0` après la clé.

**Changement (si Q3 = a) :** dans l'encodeur `BW`, ne plus envoyer `;0S0` quand la clé d'entrée est `S` (le manuel le dit facultatif), pour avoir exactement la trame de sec : `BW FF F <S…> [%id] !11`. Clé Variant en entrée : inchangé (`;0S0`, puis `#` avec exportabilité selon Q6). Tests sur les deux trames. Le guide décrit les deux cas d'usage.

### 3.16 Section 5.8 : identifiant de LMK dans les trames (⚪ Non vérifié)

**sec :** la place de `%` en fin de `BU` est conforme (p. 460) ; les autres places seront testées avec le LMK `01`.

**Changement :** aucun. Ajouter `BY` à la liste « juste avant la section `#` » du guide.

### 3.17 Section 5.9 `derive-export-terminal-key` (🟠 Choix sec, 🔵 Proposition, ⚪ Non vérifié)

**sec :** type de BDK maître **`2`** ; schéma sous ZMK **`R`** ; `;0` facultatif (la trame sans `;0` est juste) ; ne pas rendre `keyUnderLmk` (règle AD-18 de sec).

**Aujourd'hui :** key block : type maître `1`, schéma `S`, chemin AES (`A1`) prévu, `keyUnderLmk` rendu.

**Changement :** `encodeDeriveExportTerminalKey` : type maître `2` sous les deux LMK ; schéma ZMK selon `exportFormat` (3.12), `R` par défaut ; BDK AES refusée (pas de BDK AES, 3.8) ; `;0` toujours omis. Décodage : `keyUnderLmk` n'est plus rendu, seulement `keyUnderZmk` et `kcv` (si Q3 = a). Tests de trame et de réponse.

### 3.18 Section 5.10 `generate-mac` (🟠 Choix sec, 🔵 Proposition, ✅ OK)

**sec :** les données sont le SHA-256 du message + bourrage ISO 9797-1 méthode 2 = 40 octets, **préparés par sec** ; le driver envoie `data` tel quel, rien à changer ; `padZero` à retirer du guide. Mode **`D`**, méthode **`1`**, MAC de 16 hexa. La trame `GW D 1` (BDK-2 Variant, `0040`) a été acceptée par le HSM de test.

**Aujourd'hui :** modes Variant `D`/`E`, key block `4`/`5` (BDK-1) ; extension `macLength: '8'`.

**Changement :** dans `encodeDukptMac`, mode `D` sous les deux LMK (BDK-2 en key block aussi, 3.9) ; supprimer `macLength` et les modes courts `E`/`5` ; méthode `1` toujours (le chemin CMAC/AES disparaît avec les BDK AES). Envoi de `data` inchangé (multiple de 8, au plus 9999 octets). Guide : retirer `padZero` et l'exemple de bourrage à zéro ; décrire les 40 octets préparés par le script. `conformance.js` du bundle : `data` = 40 octets préparés par l'appelant (c'est déjà ce que fait sa fonction `macMessage`).

### 3.19 Section 5.11 `verify-mac` (✅ OK, 🟠 Choix sec)

**sec :** tableau des codes juste ; `GW A 1` accepté par le HSM de test (MAC faux → `01`). Même `data` que 5.10, mode **`A`** sous les deux LMK, MAC de 16 hexa.

**Changement :** `encodeDukptMac` : mode `A` sous les deux LMK ; `mac` = 16 hexa exactement (8 hexa refusé) ; modes `B`/`2` supprimés.

### 3.20 Section 5.12 `decrypt-data` (✅ OK, 🔵 Proposition)

**sec :** trame juste (`609`, longueur en hexa), toujours un IV. D'accord pour `decryptedData` brut : la donnée est un `PlainCardData` Nexo suivi du bourrage méthode 2 ; sec retire le bourrage, lit PAN et piste 2, et produit `PADDING_INVALID`.

**Changement :** aucun dans le code. Guide : remplacer « le script analyse la donnée déchiffrée » par la description de sec (structure `PlainCardData`, bourrage méthode 2, `PADDING_INVALID` produit par le script). `conformance.js` : ne plus attendre `pan`/`track2`. Le changement de contrat est du côté de sec.

### 3.21 Sections 5.13 `translate-pin-dukpt` et 5.14 `translate-pin-zpk` (✅ OK, ⚪ Non vérifié)

**sec :** `~` avant une BDK-2 Variant est conforme ; `CC` accepté par le HSM de test. Ne jamais envoyer un PIN block inventé à un vrai HSM.

**Changement :** code `20` → `PIN_BLOCK_INVALID` (3.4). Sous LMK Key Block, la BDK-2 est reconnue par son en-tête (usage `41`) : pas de `~`, conforme au manuel. Ajouter l'avertissement de sec sur les PIN blocks inventés au guide.

### 3.22 Sections 5.15 `diagnostics` et 5.16 `command-support` (✅ OK)

**Changement :** aucun, sauf la liste à 17 noms (automatique avec `HsmCommand`) et `response: null` en cas d'échec (3.5).

### 3.23 Section 6 : codes d'erreur (✅ OK)

**sec :** codes vus avec le driver 2.0.0 : `26` (`A0`), `27` et `04` (`BU`), `15` (`M6`, `M8`, `M2`) ; le nouveau guide corrige ces messages.

**Changement :** aucun. Ajouter `20` → `PIN_BLOCK_INVALID` au tableau.

## 4. Section 7 : réponses de sec aux points ouverts

| Point | Réponse de sec | Changement |
|---|---|---|
| Type de BDK | BDK-2 partout, pas de `bdkType` | 3.9 |
| PAN des formats | `ISO_1` seulement, `pan` gardé | Aucun |
| Bourrage MAC | 40 octets préparés par sec | 3.18 |
| Longueur du MAC | 16 hexa | 3.18, 3.19 |
| `decrypt-data` | `decryptedData` lu par sec | 3.20 |
| `deadlineMs: 0` | `NOT_SUBMITTED` / `DEADLINE`, sans envoi | `HsmExecutionGateway.execute` : si `request.deadline()` est ≤ 0, rendre `notSubmitted(DEADLINE)` avant tout contrôle et tout envoi (le journal `intent`/`outcome` est gardé). `PayShieldHsm` garde son `Math.max(1, …)` comme filet. Test dans `HsmExecutionGatewayTest` |
| Doublons | Même `attempt` → `DUPLICATE` ; un renvoi doit être un choix explicite (`attempt` + 1) | `checkDuplicate` : en plus du contrôle actuel (même `requestRef`, autre `requestInstanceId` → `DUPLICATE`), garder l'ensemble des triplets (`requestInstanceId`, `commandIndex`, `attempt`) déjà vus pour une même clé `tenant:requestRef` ; un triplet déjà vu → `DUPLICATE`. Même rétention (24 h, en mémoire). La limite « perdu au redémarrage, non partagé entre serveurs » reste dans le guide |
| Autres fonctions | Priorité à `bindingKeyVersion()` | `HsmBinding.bindingKeyVersion()` → `{ bindingKeyVersion: HsmKeyBindingSigner.currentVersion() }`. Rien d'autre (`watch`, `status`, `keyBlockHeader`, `rebind`, `stats`, `orphans`) dans cette livraison |
| Exportabilité | `E` pour `A0`, `N` pour `A6` et `BY` | 3.9, 3.10 (Q5) ; `BW` selon Q6 |
| LMK du HSM de test | `00` = Variant 3DES (défaut des ports 1501 et 1502), `01` = Key Block AES, usage de `01` en attente des administrateurs | `hsm-service.json` du bundle a déjà `lmk-variant` (`00`) et `lmk-kb` (`01`). Guide : remplacer « pas connus » par ces valeurs et l'attente d'accord |

Les points du guide sans réponse de sec restent tels quels : raison `UNMAPPED_COMMAND` pour un `body` invalide, connexion fermée par le HSM, journal, `connectionLimit`/`parallelLimit`.

## 5. Écarts du test de conformité hors relecture (Q9)

Le test `/conformance` du bundle (17 commandes du document de signatures de sec) a trouvé, en plus des points ci-dessus, deux écarts que la relecture ne mentionne pas :

1. **Champ inconnu dans le `body`** : accepté sans erreur aujourd'hui. Changement : `PayShieldMessageCodec.Body` garde la liste des champs lus ; après l'encodage, tout champ non lu donne `NOT_SUBMITTED` / `UNMAPPED_COMMAND` avec le nom du champ dans le log. Les extensions documentées (`pan`, `keyType` de `BU`, `exportFormat`) sont des champs lus, donc acceptées.
2. **`calculate-kcv` avec `method: 'CMAC'` sur une clé TDES** : accepté aujourd'hui. Changement : `CMAC` seulement pour une clé AES, `ZERO_BLOCK` seulement pour une clé TDES.

Les autres écarts du test (`TDES_DUKPT_2009`, `import-transport-key`, `GW` à 21 octets, `R` en sortie, `keyUnderLmk` de `derive`, `pan`/`track2` de `decrypt-data`, `;001` de `BU`) sont réglés par la relecture : `conformance.js` sera aligné sur elle (40 octets pour `GW`, `decryptedData` brut, `;001` attendu).

## 6. Livrables après validation

1. Code : `payos-foundation` (`HsmCommand`), `payos` (`HsmExecutionGateway`, `HsmBinding`), `payos-hsm-payshield` (`PayShieldMessageCodec`, `PayShieldHsm`, simulateur), avec leurs tests unitaires. Montée de version des trois dépôts avec les scripts `build-all`.
2. Documents : guide développeur **v3** et fiche des champs **v4** dans `payos-docs/developer`, index mis à jour.
3. Bundle `hsm-bundle` : jar du driver, `execute-command.js` (17 commandes, `null`), `conformance.js` (aligné sur la relecture), README.
4. Vérification de bout en bout sur le simulateur, sous `lmk-variant` et `lmk-kb`, avec `/conformance` attendu à 17/17.
5. Une réponse à sec qui reprend ses points « à valider avec l'architecte » et la question Q6.

## 7. Implémentation (2026-12-14)

| Dépôt | Fichier | Fait |
|---|---|---|
| `payos-foundation` | `HsmCommand` | `IMPORT_TRANSPORT_KEY("import-transport-key")` ; livré dans la version de plateforme `2.11.0-RELEASE` (alignement du 2026-12-14) |
| `payos` | `HsmExecutionGateway` | `deadlineMs <= 0` → `DEADLINE` sans envoi ; `DUPLICATE` pour un triplet (`requestInstanceId`, `commandIndex`, `attempt`) déjà vu ; `verify` rapproché par digest, chaque champ une seule fois ; `import-transport-key` dans `VERIFY_FIELDS` et `SIGN_TARGETS` |
| `payos` | `HsmBinding` | `response: null` sauf `SUCCESS` ; `tags: null` si rien n'est signé ; `bindingKeyVersion()` |
| `payos` | `HsmBindingTest` (nouveau test) | 10 tests |
| `payos-hsm-payshield` | `PayShieldMessageCodec` | `BY`/`BZ` ; BDK-2 (`41`) ; `TDES_DUKPT_2009` ; `GW` modes `A`/`D`, MAC 16 hexa, `macLength` retiré, BDK AES refusée ; `A6` exportabilité `N`, `#4100`, ZMK refusée sous Key Block ; `A8` et `derive` en `R` par défaut (`exportFormat`) ; `derive` type maître `2`, sans `keyUnderLmk` ; `BW` sans `;0S0` pour un key block, exportabilité `E` pour une clé Variant ; `BU` `method` selon l'algorithme ; champs inconnus refusés ; seul `00` est décodé |
| `payos-hsm-payshield` | `PayShieldHsm`, `PayShieldConnection` | `PIN_BLOCK_INVALID` (code `20` de `G0`/`CC`) ; `tls.enabled: false` (TCP simple, avertissements) |
| `payos-hsm-payshield` | `simulator/PayShieldSimulator` | `--plain` ; `BY` sous LMK Variant ; `A6` d'un key block avec usage modifié |
| `payos-hsm-payshield` | tests | 77 tests (codec 64, HSM 7, configuration 6), 0 échec |
| `hsm-bundle` | jar du driver, `execute-command.js`, `conformance.js`, README | 17 commandes ; données MAC préparées ; `/conformance` : **17/17 conformes** sous `lmk-kb` et sous `lmk-variant` (simulateur) |
| `payos-docs/developer` | guide v3, fiche des champs v4 | [hsm-execute-developer-guide-v3-2026-12-14.md](hsm-execute-developer-guide-v3-2026-12-14.md), [hsm-payshield-fields-v4-2026-12-14.md](hsm-payshield-fields-v4-2026-12-14.md) |

Suite de tests complète de `payos` : 708 tests, 0 échec. Ces changements sont livrés dans la version de plateforme `2.11.0-RELEASE` : `payos-runtime-2.11.0-RELEASE.jar` et `payos-hsm-payshield-2.11.0-RELEASE.jar` rendent 17/17 conformes sous les deux LMK.

Restent à faire avec sec : la question Q6 (exportabilité d'une clé migrée), la confirmation de l'architecte de sec pour les propositions de Q3, et le passage sur le LMK `01` du HSM de test dès l'accord de ses administrateurs.
