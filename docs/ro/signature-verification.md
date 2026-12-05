# Ghid de verificare a semnăturii

**Versiunea 2, 30.11.2026.** Ce s-a schimbat față de versiunea anterioară: șirul se construiește din valori exact așa cum sunt scrise în JSON, se acceptă doar câmpurile din listă, sunt descrise verificările care se fac după verificarea semnăturii și sunt date date de test pentru a vă verifica codul.

---

## 1. Ce se semnează

Când plata ajunge într-un status final, MIA POS trimite un `POST` la `callbackUrl` al comerciantului, cu un corp JSON (`Content-Type: application/json; charset=utf-8`):

```json
{
  "result": {
    "terminalId": "YOUR_TERMINAL_ID",
    "orderId": "ORD-1001",
    "paymentId": "5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10",
    "status": "SUCCESS",
    "amount": 50.00,
    "currency": "MDL",
    "paymentType": "qr",
    "paymentDate": "2026-10-25T09:00:00",
    "swiftMessageId": "FT26298XYZ01",
    "swiftPayerBank": "AGRNMD2X"
  },
  "signature": "BASE64_SIGNATURE"
}
```

`signature` este o semnătură `SHA256withRSA` (RSA, padding PKCS#1 v1.5, SHA-256), codificată Base64, a unui șir construit din obiectul `result`.

Câmpurile din `result`:

| Câmp | Când este prezent | Valoare |
| --- | --- | --- |
| `amount` | întotdeauna | număr zecimal cu două zecimale: `50.00`, `145.25` |
| `currency` | întotdeauna | `MDL` |
| `orderId` | întotdeauna | numărul comenzii comerciantului |
| `paymentDate` | întotdeauna | `yyyy-MM-dd'T'HH:mm:ss`, fără fus orar. Pentru `SUCCESS`, ora plății raportată de bancă; pentru celelalte statusuri, ora la care a fost creată cererea de plată |
| `paymentId` | întotdeauna | UUID-ul cererii de plată în MIA POS |
| `paymentType` | întotdeauna | `qr` sau `rtp` (litere mici) |
| `status` | întotdeauna | `SUCCESS`, `EXPIRED` sau `FAILED` |
| `swiftMessageId` | când l-a raportat banca (`SUCCESS`) | |
| `swiftPayerBank` | când l-a raportat banca (`SUCCESS`) | |
| `terminalId` | întotdeauna | |

Un câmp fără valoare nu se trimite deloc: în `result` nu există `null`.

---

## 2. Obținerea cheii publice

```text
GET https://{ecomm_host}/ecomm/api/v1/public-key
Authorization: Bearer {accessToken}
```

`accessToken` este tokenul obținut prin `POST /ecomm/api/v1/token` (același care se folosește pentru `POST /ecomm/api/v1/pay`). Fără el răspunsul este `401`.

```json
{ "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..." }
```

`publicKey` este Base64 al structurii X.509 `SubjectPublicKeyInfo` a unei chei RSA, codificată DER, fără antet PEM. Cheia aparține instalării MIA POS, nu comerciantului: mediul de test și fiecare bancă au cheia lor. Păstrați-o în cache. Dacă semnăturile callback-urilor încep să nu se mai verifice, cereți cheia din nou, dar cel mult o dată la câteva minute: un singur callback neverificat nu este un motiv să înlocuiți cheia. Luați cheia doar prin această cerere, prin HTTPS; niciodată dintr-un callback sau din altă sursă.

---

## 3. Construirea șirului pentru verificare

1. Luați câmpurile din `result` **așa cum au venit în JSON**. Un câmp care lipsește nu intră în șir.
2. Sortați câmpurile după nume, alfabetic, ținând cont de majuscule (ca `String.compareTo` în Java sau `sorted()` în Python).
3. Uniți **valorile ca text** cu `;`: numerele exact cum sunt scrise în JSON (`50.00`), șirurile ca valoarea lor JSON decodificată (ce întoarce parserul JSON pentru șir). Nu convertiți nimic.

Valorile se unesc cu `;` fără escapare. De aceea:

- nu folosiți `;` în `orderId`;
- acceptați doar câmpurile din lista de la secțiunea 1 și respingeți corpul în care `result` are orice alt câmp sau o valoare care conține `;`. Exemplele din secțiunile 5 și 6 fac această verificare. Dacă MIA POS adaugă un câmp în `result`, îl va anunța înainte; până îl adăugați în lista dvs., astfel de callback-uri nu trec verificarea.

Cu toate câmpurile prezente, ordinea este:

```text
amount;currency;orderId;paymentDate;paymentId;paymentType;status;swiftMessageId;swiftPayerBank;terminalId
```

Pentru JSON-ul de mai sus, șirul este:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```

Pentru o plată `EXPIRED` câmpurile băncii lipsesc:

```json
{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1002","paymentId":"0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90","status":"EXPIRED","amount":12.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:10:00"}
```

```text
12.00;MDL;ORD-1002;2026-10-25T09:10:00;0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90;qr;EXPIRED;YOUR_TERMINAL_ID
```

---

## 4. Verificarea

Verificați `signature` (decodificată din Base64) pe **octeții UTF-8** ai șirului, cu `SHA256withRSA` și cheia publică de la secțiunea 2.

**Refuz la orice eroare.** Acceptați callback-ul doar dacă verificarea reușește. La orice eșec sau excepție: nu onorați comanda, răspundeți cu un cod diferit de `2xx` (MIA POS repetă callback-ul, vezi secțiunea 8), înregistrați eșecul fără a vă baza pe vreun câmp din corp și verificați comenzile în așteptare cu `GET /ecomm/api/v1/payment/{paymentId}`, folosind `paymentId` pe care l-ați salvat.

O semnătură validă dovedește că MIA POS a trimis acest `result`, nu că este vorba de comanda dvs.: aceeași cheie semnează callback-urile tuturor comercianților instalării. După verificare și înainte de a onora comanda, verificați valorile verificate:

- `status` este `SUCCESS`; la `EXPIRED` și `FAILED` comanda nu se onorează niciodată;
- `paymentId` este cel primit de la `POST /ecomm/api/v1/pay` pentru această comandă (`orderId` singur nu ajunge: MIA POS nu verifică dacă este unic);
- `amount` și `currency` corespund comenzii, `terminalId` este terminalul dvs. Comparați `amount` ca număr zecimal (`BigDecimal.compareTo` în Java, `Decimal` în Python), niciodată ca număr în virgulă mobilă.

Căutați comanda după `paymentId` verificat, nu după `orderId`. Nu renunțați niciodată la verificarea `paymentId` și `terminalId`.

Luați aceste valori doar din câmpurile verificate (ce întorc exemplele de mai jos), niciodată dintr-o a doua parsare a corpului. Înainte de a livra marfa, confirmați statusul cu `GET /ecomm/api/v1/payment/{paymentId}`: acesta răspunde doar pentru plățile dvs. Verificați în răspunsul lui că `status` este `SUCCESS` și că `amount`, `currency` și `terminalId` corespund comenzii.

Aceste verificări decid dacă onorați comanda, nu ce răspundeți: dacă semnătura este validă, răspundeți `2xx`, și pentru `EXPIRED`, `FAILED` și pentru reîncercări. Altfel MIA POS repetă callback-ul. Un callback care nu trece verificarea primește în continuare un răspuns diferit de `2xx`.

---

## 5. Exemplu în Java

Are nevoie doar de `jackson-core` 2.10 sau mai nou (parserul streaming), Java 11 sau mai nou. Transmiteți corpul cererii exact cum a venit: dacă framework-ul l-a transformat deja într-un obiect sau într-un `Map`, textul original al lui `amount` s-a pierdut. `verify` întoarce câmpurile verificate din `result` sau nimic; nu aruncă excepții.

```java
import com.fasterxml.jackson.core.JsonFactory;
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.core.JsonToken;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.KeyFactory;
import java.security.PublicKey;
import java.security.Signature;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;
import java.util.Collections;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.TreeMap;

/** Verifies the signature of a MIA POS ecomm callback. Needs only jackson-core 2.10+ (streaming API). */
public final class MiaCallbackSignature {

    /** The fields MIA POS signs. Any other field name is rejected. */
    private static final Set<String> SIGNED_FIELDS = Set.of("amount", "currency", "orderId", "paymentDate",
            "paymentId", "paymentType", "status", "swiftMessageId", "swiftPayerBank", "terminalId");

    private MiaCallbackSignature() {
    }

    /**
     * @param rawBody         the callback request body exactly as received, decoded as UTF-8
     * @param publicKeyBase64 the publicKey from GET /ecomm/api/v1/public-key
     * @return the fields of result, as text, when the signature is valid; empty otherwise (fail closed).
     *         Read orderId, paymentId, status, amount, currency and terminalId only from this map.
     */
    public static Optional<Map<String, String>> verify(String rawBody, String publicKeyBase64) {
        try {
            Map<String, String> result = null;
            String signature = null;
            try (JsonParser parser = new JsonFactory().createParser(rawBody)) {
                if (parser.nextToken() != JsonToken.START_OBJECT) {
                    return Optional.empty();
                }
                while (parser.nextToken() == JsonToken.FIELD_NAME) {
                    String name = parser.currentName();
                    JsonToken value = parser.nextToken();
                    if ("result".equals(name)) {
                        if (result != null || value != JsonToken.START_OBJECT) {
                            return Optional.empty(); // result sent twice or not an object
                        }
                        result = readResult(parser);
                        if (result == null) {
                            return Optional.empty();
                        }
                    } else if ("signature".equals(name)) {
                        if (signature != null || value != JsonToken.VALUE_STRING) {
                            return Optional.empty(); // signature sent twice or not a string
                        }
                        signature = parser.getText();
                    } else {
                        parser.skipChildren(); // a top-level field this code does not know: not signed, not used
                    }
                }
                if (parser.nextToken() != null) {
                    return Optional.empty(); // something after the JSON object
                }
            }
            if (result == null || result.isEmpty() || signature == null) {
                return Optional.empty();
            }

            String signString = String.join(";", result.values());

            PublicKey publicKey = KeyFactory.getInstance("RSA")
                    .generatePublic(new X509EncodedKeySpec(Base64.getDecoder().decode(publicKeyBase64)));
            Signature verifier = Signature.getInstance("SHA256withRSA");
            verifier.initVerify(publicKey);
            verifier.update(signString.getBytes(StandardCharsets.UTF_8));
            return verifier.verify(Base64.getDecoder().decode(signature))
                    ? Optional.of(Collections.unmodifiableMap(result))
                    : Optional.empty();
        } catch (IOException | GeneralSecurityException | RuntimeException e) {
            return Optional.empty(); // malformed or missing body, signature or key: not verified
        }
    }

    /**
     * The fields of result as written in the JSON, sorted by name; null if a field is unknown, repeated, not a plain
     * value or contains ';'.
     */
    private static Map<String, String> readResult(JsonParser parser) throws IOException {
        Map<String, String> result = new TreeMap<>(); // sorted by field name, as String.compareTo
        while (parser.nextToken() == JsonToken.FIELD_NAME) {
            String field = parser.currentName();
            JsonToken value = parser.nextToken();
            // MIA POS sends only plain values: an object, an array or null is not its body
            if (!SIGNED_FIELDS.contains(field) || !value.isScalarValue() || value == JsonToken.VALUE_NULL) {
                return null;
            }
            String text = parser.getText(); // the value as written in the JSON: 50.00 stays "50.00"
            if (text.contains(";") || result.put(field, text) != null) {
                return null;
            }
        }
        return result;
    }
}
```

---

## 6. Exemplu în Python

Python 3.9 sau mai nou, pachetul `cryptography`. `verify_callback` întoarce câmpurile verificate din `result` sau `None`; nu aruncă excepții pentru un corp, o semnătură sau o cheie greșită.

```python
import base64
import json
from typing import Dict, Optional

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding

# The fields MIA POS signs. Any other field name is rejected.
SIGNED_FIELDS = frozenset({"amount", "currency", "orderId", "paymentDate", "paymentId", "paymentType", "status",
                           "swiftMessageId", "swiftPayerBank", "terminalId"})


def _reject_duplicates(pairs):
    names = [name for name, _ in pairs]
    if len(names) != len(set(names)):
        raise ValueError("a field is sent twice: MIA POS never sends such a body")
    return dict(pairs)


def _as_text(value) -> str:
    if isinstance(value, bool):
        return "true" if value else "false"
    return value  # strings, and numbers kept as text by parse_float/parse_int


def verify_callback(raw_body: str, public_key_base64: str) -> Optional[Dict[str, str]]:
    """Returns the fields of result, as text, when the signature is valid; None otherwise (fail closed).

    raw_body: the request body exactly as received (bytes decoded as UTF-8).
    Read orderId, paymentId, status, amount, currency and terminalId only from the returned dict.
    """
    try:
        # parse_float/parse_int keep numbers as the text written in the JSON: "50.00" stays "50.00"
        data = json.loads(raw_body, parse_float=str, parse_int=str, object_pairs_hook=_reject_duplicates)
        result, signature = data["result"], data["signature"]
        if not isinstance(result, dict) or not result or not isinstance(signature, str):
            return None
        # MIA POS sends only plain values: an object, a list or null in result is not its body
        if any(value is None or isinstance(value, (dict, list)) for value in result.values()):
            return None
        fields = {name: _as_text(value) for name, value in result.items()}
        # accept only the listed fields, with values without ';'
        if not fields.keys() <= SIGNED_FIELDS or any(";" in value for value in fields.values()):
            return None
        sign_string = ";".join(fields[name] for name in sorted(fields))
        public_key = serialization.load_der_public_key(base64.b64decode(public_key_base64, validate=True))
        public_key.verify(base64.b64decode(signature, validate=True), sign_string.encode("utf-8"),
                          padding.PKCS1v15(), hashes.SHA256())
        return fields
    except Exception:  # noqa: BLE001 - fail closed: any error means not verified
        return None  # malformed body, signature or key, or InvalidSignature
```

---

## 7. Greșeli frecvente

| Greșeală | Ce se întâmplă |
| --- | --- |
| `amount` parsat ca număr în virgulă mobilă (`json.loads` implicit, Jackson într-un `Map`, `JSON.parse` în JavaScript, `json_decode` în PHP) | `50.00` devine `50.0` sau `50`, șirul diferă, verificarea eșuează pentru orice sumă care se termină cu `0` |
| `paymentType` omis | șirul diferă la fiecare callback |
| Fus orar adăugat la `paymentDate` sau data reformatată | șirul diferă |
| Câmpurile lipsă adăugate ca valori goale (`;;`) | șirul diferă pentru callback-urile `EXPIRED` și `FAILED` |
| Corpul re-serializat înainte de verificare | valorile pot să-și schimbe forma; folosiți întotdeauna corpul exact cum a venit |
| Semnătura verificată, dar nu și `status`, `paymentId`, `amount` și `terminalId` față de comanda dvs. | un callback autentic al altei plăți sau al altui comerciant este acceptat pentru comanda dvs. |
| Acceptate câmpuri din afara listei de la secțiunea 1 sau valori cu `;` | regula de la secțiunea 3 este încălcată: un astfel de corp trebuie respins |
| Valori citite dintr-o a doua parsare a corpului, nu din câmpurile verificate | un corp cu un câmp repetat poate trece verificarea și totuși să dea codului dvs. altă valoare |
| O excepție la verificare înregistrată și ignorată | callback-urile falsificate sunt acceptate; tratați orice excepție ca verificare eșuată |
| Cheia publică cerută la `/api/v1/public-key` sau fără token de acces | o eroare în loc de cheie (`401` fără token, un cod de eroare cu el): adresa este `/ecomm/api/v1/public-key`, cu `Authorization: Bearer` |

---

## 8. Livrarea callback-ului, pe scurt

- Se trimite doar cu un status final: `SUCCESS`, `EXPIRED`, `FAILED`.
- Orice răspuns `2xx` în 60 de secunde acceptă callback-ul. Altfel se repetă după 30 s, 2 min, 10 min, 30 min, 2 h, 6 h, 12 h și 24 h (cel mult 9 încercări) cu **același corp și aceeași semnătură**.
- Un callback poate veni de mai multe ori și nu poartă ora trimiterii (`paymentDate` este ora plății, nu a callback-ului): procesați-l idempotent după `paymentId` și `status` (o reîncercare cu același status nu schimbă nimic) și onorați fiecare comandă o singură dată. `SUCCESS` este final: nu mutați niciodată o comandă din `SUCCESS` din cauza unui callback `EXPIRED` sau `FAILED` venit mai târziu, callback-urile pot veni în altă ordine. Dacă un callback aduce alt status decât cel procesat înainte, confirmați-l cu `GET /ecomm/api/v1/payment/{paymentId}` înainte de a acționa. Dacă callback-ul nu a venit, verificați plata cu `GET /ecomm/api/v1/payment/{paymentId}`.
- Dați ca `callbackUrl` adresa HTTPS finală și nu vă bazați pe redirecționări. Prin HTTP simplu callback-ul poate fi citit pe drum.
- Începând cu versiunea din decembrie 2026, `callbackUrl` trebuie să fie o adresă publică din internet. Dacă această verificare este activată la banca dvs., callback-urile nu se trimit către adrese private, interne, locale, de serviciu sau rezervate, către nume care se rezolvă în ele sau către o astfel de adresă după o redirecționare. MIA POS apelează adresa dvs. direct, fără proxy.

Mai multe în [Prezentarea protocolului](./protocol-overview.md), secțiunea 5, și în [documentația API](../mia-ecomm-api.html) (secțiunile „Callback delivery” și „Verifying the callback signature”).

---

## 9. Date de test

**DOAR PENTRU TESTE. Nu folosiți această cheie în afara testelor unitare.** O cheie de test, făcută doar pentru acest document și nefolosită nicăieri altundeva. Cu ea, codul din secțiunile 5 și 6 trebuie să întoarcă câmpurile verificate pentru corpul de mai jos (un `Optional` nevid în Java, un `dict` în Python) și nimic (`Optional.empty()` / `None`) dacă se schimbă orice caracter din `result`. Callback-urile reale sunt semnate cu cheia instalării de la secțiunea 2. Nu configurați niciodată această cheie de test într-un sistem de producție sau de staging: acolo un callback semnat cu ea trebuie respins.

Cheia publică:

```text
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAg4KwfZRagKequQRYafbzOyzlvdcjJyWdMl/f2wHmC41UJ9hqBoIP61mPViaAaToZsbG1EUlL1Ro9EtvarBVRFm48jf6+uW2+2bu2eH37l+awbUydiS0s4/rTT88Blk5mSMm0Eyv+0Eni/IIhhPJMW9T7fATzlg51RixqxA14hUz3RXhJC25eKvBgjQL/rJlMOMGQm5CyaZA94ymk8K84qz10Y2lA7IPszSk9BWzyBCa9WVvuTa9Cq/bKgLRStOh7r4DglSj+cHF/jOQKcG8IWE9E2CDVupOE0TdesfYn7fU6XsTotirSUYAe5KWcnejTpgx2dtNKI/FiB7Uf22ioIQIDAQAB
```

Corpul callback-ului (o singură linie, exact cum se trimite):

```text
{"result":{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1001","paymentId":"5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10","status":"SUCCESS","amount":50.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:00:00","swiftMessageId":"FT26298XYZ01","swiftPayerBank":"AGRNMD2X"},"signature":"P/TaAy92eWHyqrSTLIdNEhQfXn2zi4+nFjrFz4FXPkHulG5hHazNl6CMi03Qm4bNlq3riw8xTRM5O7MuZHgh8OSkiemu6hEVNrDn2SpXNbENJtNqTd3lYUkxygUFNNXnggb4uSURQXtjB79NfD5rusLOxiN5MUTpir5JRNPiPl5ZfK5BawYjiJx8KLj90Lym3LSuh9O4IGZomhmK/j9sPuJEvnnXxnzbs6lH+MoB9HCsZGvG1ae01RDeKCz7wImQyveqr14svanEGXIFqMzgMdMbCAjrPzlSMsB5Ulx1nJZpmBuz3Q+XsX3zqMo6v2HduYjV/tpTJ8ruUhEJmiM4Jg=="}
```

Șirul pentru verificare:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```
