# Signature Verification Guide

**Version 2, 30.11.2026.** What changed from the previous version: the string is built from the values exactly as they are written in the JSON, only the listed fields are accepted, the checks to make after verification are listed, and there is test data to check your code against.

---

## 1. What is signed

When a payment reaches a final status, MIA POS sends a `POST` to the merchant's `callbackUrl` with a JSON body (`Content-Type: application/json; charset=utf-8`):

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

`signature` is a `SHA256withRSA` signature (RSA, PKCS#1 v1.5 padding, SHA-256), Base64-encoded, of a string built from the `result` object.

Fields of `result`:

| Field | When present | Value |
| --- | --- | --- |
| `amount` | always | decimal with two decimal places: `50.00`, `145.25` |
| `currency` | always | `MDL` |
| `orderId` | always | the merchant's order number |
| `paymentDate` | always | `yyyy-MM-dd'T'HH:mm:ss`, no time-zone offset. For `SUCCESS`, the payment time reported by the bank; for other statuses, the time the payment request was created |
| `paymentId` | always | UUID of the payment request in MIA POS |
| `paymentType` | always | `qr` or `rtp` (lowercase) |
| `status` | always | `SUCCESS`, `EXPIRED` or `FAILED` |
| `swiftMessageId` | when the bank reported it (`SUCCESS`) | |
| `swiftPayerBank` | when the bank reported it (`SUCCESS`) | |
| `terminalId` | always | |

A field without a value is not sent at all: there is no `null` in `result`.

---

## 2. Get the public key

```text
GET https://{ecomm_host}/ecomm/api/v1/public-key
Authorization: Bearer {accessToken}
```

`accessToken` is the token from `POST /ecomm/api/v1/token` (the same one used for `POST /ecomm/api/v1/pay`). Without it the answer is `401`.

```json
{ "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..." }
```

`publicKey` is Base64 of the DER-encoded X.509 `SubjectPublicKeyInfo` of an RSA key, without a PEM header. The key belongs to the MIA POS installation, not to the merchant: the test environment and every bank have their own key. Cache it. If callbacks start failing verification, fetch it again, but at most once every few minutes: a single failed callback is not a reason to replace the cached key. Take the key only from this request, over HTTPS; never from a callback or any other source.

---

## 3. Build the string to verify

1. Take the fields of `result` **as they came in the JSON**. A field that is absent is not part of the string.
2. Sort the fields by name, alphabetically and case-sensitively (as `String.compareTo` in Java or `sorted()` in Python).
3. Join the **values as text** with `;`: numbers exactly as written in the JSON (`50.00`), strings as their decoded JSON value (what your JSON parser returns for the string). Do not convert anything.

The values are joined with `;` without escaping. So:

- do not use `;` in your `orderId`;
- accept only the fields listed in section 1, and reject a body whose `result` has any other field or a value containing `;`. The examples in sections 5 and 6 do this. If MIA POS adds a field to `result`, it will announce it first; until you add it to your list, such callbacks fail verification.

With all fields present, the order is:

```text
amount;currency;orderId;paymentDate;paymentId;paymentType;status;swiftMessageId;swiftPayerBank;terminalId
```

For the JSON above, the string is:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```

For an `EXPIRED` payment the bank fields are absent:

```json
{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1002","paymentId":"0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90","status":"EXPIRED","amount":12.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:10:00"}
```

```text
12.00;MDL;ORD-1002;2026-10-25T09:10:00;0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90;qr;EXPIRED;YOUR_TERMINAL_ID
```

---

## 4. Verify

Verify `signature` (Base64-decoded) over the **UTF-8 bytes** of the string, with `SHA256withRSA` and the public key from section 2.

**Fail closed.** Accept the callback only when verification succeeds. On any failure or exception: do not fulfil the order, answer with a non-`2xx` status (MIA POS repeats the callback, see section 8), log the failure without trusting any field of the body, and check your pending orders with `GET /ecomm/api/v1/payment/{paymentId}`, using the `paymentId` you stored.

A valid signature proves that MIA POS sent this `result`, not that it is about your order: one key signs the callbacks of every merchant of the installation. After verification, and before you fulfil the order, check the verified values:

- `status` is `SUCCESS`; `EXPIRED` and `FAILED` never fulfil an order;
- `paymentId` is the one you received from `POST /ecomm/api/v1/pay` for this order (`orderId` alone is not enough: MIA POS does not check it for uniqueness);
- `amount` and `currency` match the order, `terminalId` is your terminal. Compare `amount` as a decimal (`BigDecimal.compareTo` in Java, `Decimal` in Python), never as a floating-point number.

Find the order by the verified `paymentId`, not by `orderId`. Never drop the `paymentId` and `terminalId` checks.

Take these values only from the verified fields (what the examples below return), never from a second parse of the body. Before you ship goods, confirm the status with `GET /ecomm/api/v1/payment/{paymentId}`: it answers only for your own payments. Check in its answer that `status` is `SUCCESS` and that `amount`, `currency` and `terminalId` match the order.

These checks decide whether you fulfil the order, not how you answer: once the signature is valid, answer `2xx`, also for `EXPIRED`, `FAILED` and repeats. Otherwise MIA POS keeps repeating the callback. A callback that fails verification still gets a non-`2xx` answer.

---

## 5. Java example

Needs only `jackson-core` 2.10 or later (the streaming parser), Java 11 or later. Pass the request body exactly as received: if your framework has already turned it into an object or a `Map`, the original text of `amount` is lost. `verify` returns the verified fields of `result`, or nothing; it never throws.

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

## 6. Python example

Python 3.9 or later, package `cryptography`. `verify_callback` returns the verified fields of `result`, or `None`; it never raises for a bad body, signature or key.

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

## 7. Common mistakes

| Mistake | What happens |
| --- | --- |
| `amount` parsed as a floating-point number (default `json.loads`, Jackson into a `Map`, `JSON.parse` in JavaScript, `json_decode` in PHP) | `50.00` becomes `50.0` or `50`, the string differs, verification fails for every amount ending in `0` |
| `paymentType` left out | the string differs for every callback |
| Time-zone offset added to `paymentDate`, or the date re-formatted | the string differs |
| Absent fields added as empty values (`;;`) | the string differs for `EXPIRED` and `FAILED` callbacks |
| The body re-serialized before verification | field values may change form; always use the body as received |
| Signature checked, but not `status`, `paymentId`, `amount` and `terminalId` against your own order | a genuine callback of another payment, or of another merchant, is accepted for your order |
| Fields outside the list in section 1, or values with `;`, accepted | the rule of section 3 is broken: such a body must be rejected |
| Values read from a second parse of the body, not from the verified fields | a body with a repeated field can verify and still give your code a different value |
| An exception during verification logged and ignored | forged callbacks are accepted; treat any exception as a failed verification |
| Public key requested at `/api/v1/public-key` or without the access token | an error instead of the key (`401` without the token, an error status with it): the address is `/ecomm/api/v1/public-key`, with `Authorization: Bearer` |

---

## 8. Callback delivery, in short

- Sent only with a final status: `SUCCESS`, `EXPIRED`, `FAILED`.
- Any `2xx` answer within 60 seconds accepts the callback. Otherwise it is repeated after 30 s, 2 min, 10 min, 30 min, 2 h, 6 h, 12 h and 24 h (at most 9 attempts) with the **same body and the same signature**.
- A callback can arrive more than once, and it carries no send time (`paymentDate` is the time of the payment, not of the callback): process it idempotently by `paymentId` and `status` (a repeat with the same status changes nothing) and fulfil each order once. `SUCCESS` is final: never move an order away from `SUCCESS` because of a later `EXPIRED` or `FAILED` callback, callbacks can arrive out of order. If a callback brings a status other than the one you processed before, confirm it with `GET /ecomm/api/v1/payment/{paymentId}` before acting on it. If it has not arrived, check the payment with `GET /ecomm/api/v1/payment/{paymentId}`.
- Give the final HTTPS address as `callbackUrl` and do not rely on redirects. Over plain HTTP the callback can be read on the way.
- Starting with the December 2026 release, `callbackUrl` must be a public internet address. If this check is enabled at your bank, callbacks are not sent to private, internal, local, service or reserved addresses, to names that resolve to them, or to such an address behind a redirect. MIA POS calls your address directly, without a proxy.

More in the [Protocol Overview](./protocol-overview.md), section 5, and in the [API documentation](../mia-ecomm-api.html) (sections "Callback delivery" and "Verifying the callback signature").

---

## 9. Test data

**TEST ONLY. Never use this key outside your unit tests.** A test key, made only for this document and used nowhere else. With it, the code from sections 5 and 6 must return the verified fields for the body below (a non-empty `Optional` in Java, a `dict` in Python), and nothing (`Optional.empty()` / `None`) if any character of `result` is changed. Production callbacks are signed with the installation's key from section 2. Never configure this test key in a production or staging system: a callback signed with it must be rejected there.

Public key:

```text
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAg4KwfZRagKequQRYafbzOyzlvdcjJyWdMl/f2wHmC41UJ9hqBoIP61mPViaAaToZsbG1EUlL1Ro9EtvarBVRFm48jf6+uW2+2bu2eH37l+awbUydiS0s4/rTT88Blk5mSMm0Eyv+0Eni/IIhhPJMW9T7fATzlg51RixqxA14hUz3RXhJC25eKvBgjQL/rJlMOMGQm5CyaZA94ymk8K84qz10Y2lA7IPszSk9BWzyBCa9WVvuTa9Cq/bKgLRStOh7r4DglSj+cHF/jOQKcG8IWE9E2CDVupOE0TdesfYn7fU6XsTotirSUYAe5KWcnejTpgx2dtNKI/FiB7Uf22ioIQIDAQAB
```

Callback body (one line, exactly as sent):

```text
{"result":{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1001","paymentId":"5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10","status":"SUCCESS","amount":50.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:00:00","swiftMessageId":"FT26298XYZ01","swiftPayerBank":"AGRNMD2X"},"signature":"P/TaAy92eWHyqrSTLIdNEhQfXn2zi4+nFjrFz4FXPkHulG5hHazNl6CMi03Qm4bNlq3riw8xTRM5O7MuZHgh8OSkiemu6hEVNrDn2SpXNbENJtNqTd3lYUkxygUFNNXnggb4uSURQXtjB79NfD5rusLOxiN5MUTpir5JRNPiPl5ZfK5BawYjiJx8KLj90Lym3LSuh9O4IGZomhmK/j9sPuJEvnnXxnzbs6lH+MoB9HCsZGvG1ae01RDeKCz7wImQyveqr14svanEGXIFqMzgMdMbCAjrPzlSMsB5Ulx1nJZpmBuz3Q+XsX3zqMo6v2HduYjV/tpTJ8ruUhEJmiM4Jg=="}
```

String to verify:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```
